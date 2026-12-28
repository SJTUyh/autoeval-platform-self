# Issue #54 ~ #58 验证报告

- 验证日期：2026-12-28（Asia/Shanghai）
- 关联 PR：[#59](https://github.com/AISBench/autoeval-platform/pull/59)
- 分支 / 提交：`SJTUyh:fix/issues-54-57` / `eab6c14`
- 验证环境：服务器 A `179.181.1.2`（autoeval 平台 API、真实 PostgreSQL、真实临时数据库、真实 S3/OBS）+ 服务器 B `179.214.5.2`（真实 SSH 节点、固定规划容器、mock 模型服务）

## 1. 结论

| Issue | 真实基础设施直接验证 | 平台 UI 验证 |
| --- | --- | --- |
| #54 MMMU-Pro 逐文件 SSH sha256 过慢 + 清理日志遮蔽异常 | 2016 个文件批量校验，**8 次 SSH 连接**（每块 256 个），批量校验 **6.001s**，完整组件 **7.185s**，第二次走标记跳过；缺失文件摘要返回 `None` | — |
| #55 DeepSWE 全量 manifest 排序 + MMMU Profile 错误复用 | 真实 PostgreSQL（alembic 0062）+ 真实 OBS 发布索引：`deepswe` 返回 `['0b9fabb']`；旧错误 scorer Profile 不复用，创建 `mmmu_pro.py` 新 Profile，`resolve_profile()` 优先选中新 Profile，第二次复用同一新 Profile | — |
| #56 资源重建后 planning container 配置缺失 | 真实 SSH 校验生产绑定；缺失/容器身份不符/镜像不符分别返回 `planning_container_missing` / `planning_container_identity_mismatch` / `planning_container_image_mismatch`；真实创建并登记 `autoeval-planning-75e5bb34`（`unless-stopped`，读取实际容器 ID/镜像 ID），清理失效资源条目，移除条目 | 移除资源绑定后环境检查明确阻塞并展示「固定规划容器未登记」及修复建议；恢复绑定后预检通过 |
| #57 规划历史加载完整 RunSnapshot 导致 OOM | 临时 PostgreSQL 中 169 个 1 MiB `canonical_body` 快照 + 11,741 条 case 历史：旧查询峰值 **11,790.93 MiB**（64.975s）；新 `planning_worker.execute_job` 峰值 **15.24 MiB**（9.893s），下降 **11,775.7 MiB**，历史 11,741 行完整加载，作业 `completed` | 平台库写入同样的 169 快照 / 11,741 case 后，真实 UI 环境检查→探测→自动规划全部完成并自动应用最优 task plan（历史唯一 case 11744），规划容器 `RestartCount=0` |
| #58 探测并发上限固定为 8 | 协议上限 `1024`；服务器 B 固定规划容器真实预检 `cpu=72, mem≈449 GB, process_limit=-1`，`max_probe_concurrency=576`（与 `probe_concurrency_limit()` 一致）；`ProbeInput` 与 `validate_spec()` 接受 64 及以上档位 | 平台 UI 填写并发档位 `8,16,32,64`，环境检查 `execution_ready=true`、`max_probe_concurrency=576`；真实探测 **4/4 档完成**，耗时 **1.133s**，生成吞吐曲线 `ce5b0f3d-3c5a-41f2-bae8-b9f7ee06d8a8` |

## 2. 自动化测试

- `uv run ruff check .`：通过
- `uv run pytest -q`：**673 passed, 67 skipped**
- 前端 `npm run check:boundaries`：通过；`npm run build`：通过
- 新增回归用例：
  - `backend/tests/resources/test_deployment_execution.py`：批量文件校验、`remote_sha256_many()` 分块/缺失摘要、清理异常不遮蔽原始错误
  - `backend/tests/resources/test_dataset_catalog.py`：按 manifest 登记时间选择 DeepSWE 全量版本、Profile contract 匹配与错误 scorer 不复用
  - `backend/tests/resources/test_planning_containers.py`：绑定校验、三类 planning container 阻塞原因、自动创建/登记、失效条目清理、只读配置失败保留身份
  - `backend/tests/planning/test_planning_worker_plan.py`：规划历史 SQL 不选择 `canonical_body` 并在 SQL 中过滤 `execution_origin`
  - `backend/tests/planning/test_probe_concurrency.py`：动态并发上限、环境变量上限、`ProbeInput` 与 `validate_spec()` 支持 1024

## 3. 真实基础设施直接验证

运行于服务器 A 平台 API 容器（真实 PostgreSQL / OBS / SSH 到服务器 B），原始输出：[real_infra_result.json](real_infra_result.json)。

### 3.1 Issue #54

```json
{
  "file_count": 2016,
  "chunk_size": 256,
  "expected_chunks": 8,
  "batch_ssh_connections": 8,
  "batch_seconds": 6.001,
  "full_component_seconds": 7.185,
  "files_verified": 2016,
  "second_run_state": "skipped",
  "missing_digest_is_none": true,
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
  "auto_created_container_name": "autoeval-planning-75e5bb34",
  "auto_created_container_id": "954a1e21c56a902b2a988ba055b5cc98c73877416029824090d5557ee7244737",
  "auto_registered": true,
  "restart_policy_inspect": "unless-stopped true 75e5bb34-d82b-48f6-aad6-02cc83ffe321",
  "stale_entry_pruned": true,
  "existing_fields_preserved": true,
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
  "old_query_seconds": 64.975,
  "new_worker_peak_mib": 15.24,
  "new_worker_seconds": 9.893,
  "memory_reduction_mib": 11775.7,
  "history_rows_loaded": 11741,
  "worker_job_state": "completed"
}
```

### 3.5 Issue #58

```json
{
  "protocol_max_concurrency": 1024,
  "cpu_cores": 72,
  "mem_mb": 449015,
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

临时移除资源 `381f33f2...` 的 planning config 绑定后，在平台控制台选择 `mock-4char-key`、`server-b-pr11`、GPQA 全量 2 样本执行环境检查，页面明确展示阻塞项「所选节点未登记固定规划容器，请重新部署资源或修复 planning config」。预检作业 `6197d46d-d3d7-49b4-b8a4-9a63e6e0e419` 返回 `execution_ready=false`、`blocking_reasons=["planning_container_missing"]`，阻塞详情标题「固定规划容器未登记」。

![Issue #56 固定规划容器未登记阻塞](images/01-preflight-planning-container-missing.png)

恢复绑定后相同配置环境检查通过（`execution_ready=true`、`max_probe_concurrency=576`）：

![Issue #56 修复后预检通过](images/02-preflight-passed-planning-binding.png)

### 4.2 Issue #58：并发档位 8/16/32/64 真实探测完成

在平台控制台高级设置中填写并发档位 `8,16,32,64`，环境检查通过后自动发起真实吞吐探测（目标为服务器 B mock 模型服务）。探测作业 `235a8cbe-a59b-4085-895f-fa6bc5f197a4` 状态 `completed`，4/4 档完成，耗时 1.133s，返回吞吐曲线 `ce5b0f3d-3c5a-41f2-bae8-b9f7ee06d8a8`。

![Issue #58 并发档位 8-64 探测完成](images/03-probe-concurrency-8-64-completed.png)

### 4.3 Issue #57：大数据量规划历史下自动最优 task plan 完成

在平台 PostgreSQL 中写入 169 个 1 MiB `RunSnapshot`（`execution_origin=real`）与 11,741 条 GPQA case 历史后，通过平台 UI 发起环境检查、探测与自动规划。预检作业 `fc8ef861-a0a8-47ba-bd9c-c86e8aee7ed5`、探测 `15b08bea-b2b6-45b2-9672-52c61597eedc`、规划 `15862b67-132a-49d1-b037-97569cad04d0` 均 `completed`，规划耗时约 18 秒，页面显示「最优 task plan 已自动应用」，规划报告说明按历史唯一 case 数 11744 重采样，应用样本并发 GPQA=2；规划容器 `RestartCount=0`、`OOMKilled=false`。

![Issue #57 大数据量规划历史自动 plan 应用](images/04-plan-completed-with-large-history.png)

## 5. 清理与说明

- 直接验证使用的临时 PostgreSQL 数据库 `autoeval_verify_54_57` 已在验证后删除；服务器 B 上临时创建的 `autoeval-planning-75e5bb34` 容器与测试目录已清理；平台 UI 验证期间临时写入的 169 个验证 run / snapshot 与 11,741 条 case 历史已从平台数据库清理；planning config 已恢复验证前内容。
- 测试平台部署了本分支用于真实 UI 验证；生产部署时若 `planning config` 保持只读挂载，平台不会丢失已创建的规划容器身份，但登记失败会记录明确告警，并由预检以 `planning_container_missing` 阻塞提示管理员补齐配置。
- 本次验证模型服务为可控 mock，用于验证探测并发与平台链路，不代表真实模型质量或吞吐性能结论。
