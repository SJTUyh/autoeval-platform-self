# Issue #54 ~ #58 验证报告

- 验证日期：2026-12-28 ~ 2026-12-29（Asia/Shanghai）
- 关联 PR：[#59](https://github.com/AISBench/autoeval-platform/pull/59)
- 分支：`SJTUyh:fix/issues-54-57`
- 提交：`d797ab0`（最新检视意见修复；前序提交 `41474f9` / `eab6c14`）
- 验证环境：服务器 A `179.181.1.2`（autoeval 平台 API、真实 PostgreSQL、真实临时数据库、真实 S3/OBS）+ 服务器 B `179.214.5.2`（真实 SSH 节点、固定规划容器、mock 模型服务）

## 1. 结论

| Issue | 真实基础设施直接验证 | 平台 UI 验证 |
| --- | --- | --- |
| #54 MMMU-Pro 逐文件 SSH sha256 过慢 + 清理日志遮蔽异常 | 2016 个文件批量校验，**8 次 SSH 连接**（每块 256 个），批量校验 **6.550s**，完整组件 **8.396s**，第二次走标记跳过；缺失文件摘要返回 `None`；含**制表符/换行**路径摘要正确；清理日志不再遮蔽原始异常 | — |
| #55 DeepSWE 全量 manifest 排序 + MMMU Profile 错误复用 | 真实 PostgreSQL（alembic 0062）+ 真实 OBS 发布索引：`deepswe` 返回 `['0b9fabb']`；旧错误 scorer Profile 不复用，创建 `mmmu_pro.py` 新 Profile `manifest-3333333333333333-1411fb2f`，`resolve_profile()` 优先选中新 Profile，第二次复用同一新 Profile | — |
| #56 资源重建后 planning container 配置缺失 | 真实 SSH 校验生产绑定；缺失/容器身份不符/镜像不符分别返回 `planning_container_missing` / `planning_container_identity_mismatch` / `planning_container_image_mismatch`；真实创建并登记 `autoeval-planning-d6821105`；**镜像不一致时真实重建**（`c2e8…` → `8dba…`，`recreated=true`）并登记新容器 ID/镜像 ID；部署不再误删其他资源条目，显式对账清理失效条目通过；真实多进程配置锁（首次创建 5/5、替换 6/6）通过 | 移除资源绑定后环境检查明确阻塞并展示「固定规划容器未登记」及修复建议；恢复绑定后预检通过（检视修复后复跑 `execution_ready=true`、`max_probe_concurrency=576`） |
| #57 规划历史加载完整 RunSnapshot 导致 OOM | 临时 PostgreSQL 中 169 个 1 MiB `canonical_body` 快照 + 11,741 条 case 历史：旧查询峰值 **11,790.93 MiB**（64.587s）；新 `planning_worker.execute_job` 峰值 **15.33 MiB**（9.849s），下降 **11,775.6 MiB**，历史 11,741 行完整加载，作业 `completed` | 平台库写入同样的 169 快照 / 11,741 case 后，真实 UI 环境检查→探测→自动规划全部完成并自动应用最优 task plan（历史唯一 case 11744），规划容器 `RestartCount=0` |
| #58 探测并发上限固定为 8 | 协议上限 `1024`；服务器 B 固定规划容器真实预检 `cpu=72, mem≈449 GB, process_limit=-1`，`max_probe_concurrency=576`（与 `probe_concurrency_limit()` 一致）；`ProbeInput` 与 `validate_spec()` 接受 64 及以上档位 | 平台 UI 填写并发档位 `8,16,32,64`，环境检查 `execution_ready=true`、`max_probe_concurrency=576`；真实探测 **4/4 档完成** |

## 2. 自动化测试

- `uv run ruff check .`：通过
- `uv run pytest -q`：**677 passed, 69 skipped**（Windows 本地；2 个 POSIX `flock` 多进程用例本地跳过，已在 Linux 服务器容器真实执行通过；对应 CI Linux 环境会完整执行）
- 前端 `npm run check:boundaries`：通过；`npm run build`：通过（前端未受检视修复影响）
- 新增回归用例：
  - `backend/tests/resources/test_deployment_execution.py`：批量文件校验、`remote_sha256_many()` 分块/缺失摘要、含制表符/换行路径 NUL 解析、清理异常不遮蔽原始错误
  - `backend/tests/resources/test_dataset_catalog.py`：按 manifest 登记时间选择 DeepSWE 全量版本、Profile contract 匹配与错误 scorer 不复用
  - `backend/tests/resources/test_planning_containers.py`：绑定校验、三类 planning container 阻塞原因、自动创建/登记、**同名容器旧镜像 -> Runtime 新镜像重建**、EXDEV 回退锁内原地写入与删除、部署乱序不误删其他绑定、显式对账清理、POSIX 多进程首次创建与替换锁回归、只读配置失败保留身份
  - `backend/tests/planning/test_planning_worker_plan.py`：规划历史 SQL 不选择 `canonical_body` 并在 SQL 中过滤 `execution_origin`
  - `backend/tests/planning/test_probe_concurrency.py`：动态并发上限、环境变量上限、`ProbeInput` 与 `validate_spec()` 支持 1024

### 2.1 PR #59 检视意见处理

- **review 5080859781（EXDEV 回退原子性）— 采纳**：`_mutate_config()` 在读写前对目标文件本身持有 `fcntl.flock(LOCK_EX)` 跨进程排他锁；EXDEV 回退通过已加锁 fd 原地截断写入并 `fsync`，更新/删除共用该路径；注释明确说明锁保证并发互斥、单文件 bind mount 下崩溃原子性弱于同目录 rename；新增 `test_config_update_and_remove_fall_back_in_place_on_exdev`。
- **review 5080906239 / 5080960036（同名旧镜像容器复用）— 按用户确认重建**：`ensure_planning_container()` 复用前比较现有容器 `Image` 与本次部署 Runtime 镜像；不一致时 `docker rm -f` 旧容器后按新镜像重建并登记新 `container_id`/`image_id`；结果增加 `recreated` 标记；新增 `test_ensure_planning_container_recreates_existing_container_with_old_image`，并在服务器 B 真实完成 `c2e8… -> 8dba…` 重建验证。
- **review 5080946540（路径含制表符破坏解析）— 采纳**：`remote_sha256_many()` 改为 `sha256sum -z` 取摘要 + NUL 分隔路径/摘要记录，Python 使用 NUL 解析，兼容制表符、换行等特殊路径；新增单元用例并在服务器 B 真实创建 `tab\tname.png` / `newline\nname.png` 校验通过。
- **review 5082855179（无标签同名容器重建前归属校验）— 按用户决定拒绝**：保持现有设计，同名容器是当前资源 UUID 对应的固定规划容器，镜像不一致时自动重建；不引入额外归属标签/绑定前置约束，以兼容历史未打标签规划容器（已有显式归属标签不匹配时仍拒绝）。
- **review 5082855188（部署启动时旧 `active_resource_ids` 快照清理误删新绑定）— 采纳**：`run_deployment()`/`ensure_planning_container()` 不再按启动时快照清理其他资源，部署只更新本资源条目；新增显式 `prune_planning_container_bindings()` 供资源注销/独立对账在重新核实失效后调用；补充部署乱序/显式清理回归用例，并在真实服务器验证部署保留其他条目、显式清理仅删除确认失效条目。
- **review 5082855196（`flock` 在 `os.replace` 后锁旧 inode / 首次创建无锁）— 采纳**：普通目录写入改为锁定目录内永不参与替换的稳定锁文件 `.<name>.lock`，覆盖首次创建与 `os.replace` 导致的 inode 变化；单文件 bind mount 继续额外锁定目标文件以覆盖跨容器并发；新增首次创建与替换等待者多进程回归用例，并在 Linux 服务器容器真实执行 5 进程首次创建（5/5 条目保留）、5 进程替换（6/6 条目保留，锁文件 inode 不变）。

## 3. 真实基础设施直接验证

运行于服务器 A 平台 API 容器（真实 PostgreSQL / OBS / SSH 到服务器 B），原始输出：[real_infra_result.json](real_infra_result.json)。

### 3.1 Issue #54

```json
{
  "file_count": 2016,
  "chunk_size": 256,
  "expected_chunks": 8,
  "batch_ssh_connections": 8,
  "batch_seconds": 6.55,
  "full_component_seconds": 8.396,
  "files_verified": 2016,
  "second_run_state": "skipped",
  "missing_digest_is_none": true,
  "special_paths_ok": true,
  "special_paths": ["tab\tname.png", "newline\nname.png"],
  "marker_written": true
}
```

### 3.2 Issue #55

```json
{
  "deep_manifest_versions": {"deepswe": ["0b9fabb"]},
  "published_selection": {
    "tool": "ais_bench",
    "scenario": "harbor_agent",
    "dataset_version": "0b9fabb"
  },
  "legacy_scorer": "ais_bench/benchmark/datasets/gpqa.py",
  "new_scorer": "ais_bench/benchmark/datasets/mmmu_pro.py",
  "new_profile_version": "manifest-3333333333333333-1411fb2f",
  "resolved_profile_id": "new_profile_id",
  "second_ensure_reused_id": "new_profile_id",
  "profile_count": 2
}
```

### 3.3 Issue #56

```json
{
  "production_binding_valid": true,
  "missing_code": "planning_container_missing",
  "identity_code": "planning_container_identity_mismatch",
  "image_code": "planning_container_image_mismatch",
  "auto_created_container_name": "autoeval-planning-d6821105",
  "auto_created_container_id": "45b099188c0445880de82a7342a5e737a2b71955a290089c1f3f0d52d8a0bfb2",
  "auto_registered": true,
  "restart_policy_inspect": "unless-stopped true d6821105-9981-489d-9e9a-b10fbfb2b1b2",
  "stale_entry_preserved_on_deploy": true,
  "explicit_prune_removed": true,
  "existing_fields_preserved": true,
  "post_register_identity_check_passed": true,
  "recreated_from_image": "sha256:c2e8ce405e9721aa5a4e4ec075d6c333ed29ab7f304df8cf98e5582662708eb7",
  "recreated_to_image": "sha256:8dba7b0e129be02490651bf54e80253232c56dc6bca976307020305b6a07c5cb",
  "recreated_flag": true,
  "recreated_container_id": "537f51adc649728eb37f03c4ff5d0ae620ddf69d34a41e14d887c10d1163480f",
  "recreated_registered": true,
  "recreated_identity_verified": true,
  "config_lock_concurrency": {
    "first_creation_processes": 5,
    "first_creation_entries": 5,
    "replace_processes": 5,
    "replace_entries": 6,
    "stable_lock_file_exists": true,
    "lock_inode_stable": true
  },
  "remove_binding_cleaned": true
}
```

### 3.4 Issue #57

```json
{
  "snapshot_count": 169,
  "canonical_body_mib_each": 1,
  "case_count": 11741,
  "old_query_peak_mib": 11790.93,
  "old_query_seconds": 64.587,
  "new_worker_peak_mib": 15.33,
  "new_worker_seconds": 9.849,
  "memory_reduction_mib": 11775.6,
  "history_rows_loaded": 11741,
  "worker_job_state": "completed"
}
```

### 3.5 Issue #58

```json
{
  "protocol_max_concurrency": 1024,
  "cpu_cores": 72,
  "mem_mb": 449038,
  "process_limit": -1,
  "max_probe_concurrency": 576,
  "expected_formula": 576,
  "probe_input_concurrency": [8, 16, 32, 64],
  "probe_levels_above_8_accepted": true
}
```

## 4. autoeval 平台真实 UI 操作截图

浏览器通过 SSH 隧道访问服务器 A 测试平台网关；平台后端、PostgreSQL、Temporal、S3、规划 Worker 与服务器 B 固定规划容器均为真实运行组件。UI 结果明细：[platform_ui_result.json](platform_ui_result.json)。

### 4.1 Issue #56：固定规划容器缺失时预检明确阻塞

临时移除资源 `381f33f2...` 的 planning config 绑定后，在平台控制台选择 `mock-4char-key`、`server-b-pr11`、GPQA 全量 2 样本执行环境检查，页面明确展示阻塞项「所选节点未登记固定规划容器，请重新部署资源或修复 planning config」。预检作业 `6197d46d-d3d7-49b4-b8a4-9a63e6e0e419` 返回 `execution_ready=false`、`blocking_reasons=["planning_container_missing"]`。

![Issue #56 固定规划容器未登记阻塞](images/01-preflight-planning-container-missing.png)

恢复绑定后相同配置环境检查通过；检视修复后重新部署 `41474f9` 复跑，预检作业 `6d32268a-7117-4a06-9b2d-b65be2df43cf` 返回 `execution_ready=true`、`max_probe_concurrency=576`：

![Issue #56 修复后预检通过](images/02-preflight-passed-planning-binding.png)

### 4.2 Issue #58：并发档位 8/16/32/64 真实探测完成

在平台控制台高级设置中填写并发档位 `8,16,32,64`，环境检查通过后自动发起真实吞吐探测（目标为服务器 B mock 模型服务）。检视修复后复跑探测作业 `f734f65b-7ec1-488f-9e10-b0c2f8e85dd7` 状态 `completed`，4/4 档完成，生成吞吐曲线 `1dbca3ce-42d2-4443-a814-864979571117`。

![Issue #58 并发档位 8-64 探测完成](images/03-probe-concurrency-8-64-completed.png)

### 4.3 Issue #57：大数据量规划历史下自动最优 task plan 完成

在平台 PostgreSQL 中写入 169 个 1 MiB `RunSnapshot`（`execution_origin=real`）与 11,741 条 GPQA case 历史后，通过平台 UI 发起环境检查、探测与自动规划。预检作业 `fc8ef861-a0a8-47ba-bd9c-c86e8aee7ed5`、探测 `15b08bea-b2b6-45b2-9672-52c61597eedc`、规划 `15862b67-132a-49d1-b037-97569cad04d0` 均 `completed`，规划耗时约 18 秒，页面显示「最优 task plan 已自动应用」，规划报告说明按历史唯一 case 数 11744 重采样，应用样本并发 GPQA=2；规划容器 `RestartCount=0`、`OOMKilled=false`。

![Issue #57 大数据量规划历史自动 plan 应用](images/04-plan-completed-with-large-history.png)

## 5. 清理与说明

- 直接验证使用的临时 PostgreSQL 数据库 `autoeval_verify_54_57` 已在验证后删除；服务器 B 上临时创建的规划容器（含检视修复重建验证容器）与测试目录已清理；平台 UI 验证期间临时写入的 169 个验证 run / snapshot 与 11,741 条 case 历史已从平台数据库清理；planning config 已恢复验证前内容（并清理临时锁文件）。
- 测试平台已重新部署 `41474f9` 用于复验，planning config 保持只读挂载；生产部署时若 planning config 保持只读，平台不会丢失已创建的规划容器身份，但登记失败会记录明确告警，并由预检以 `planning_container_missing` 阻塞提示管理员补齐配置。
- 本次验证模型服务为可控 mock，用于验证探测并发与平台链路，不代表真实模型质量或吞吐性能结论。
