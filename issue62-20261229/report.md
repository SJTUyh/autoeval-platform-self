# Issue #62 验证报告

- 验证日期：2026-12-29（Asia/Shanghai）
- 关联 PR：[#65](https://github.com/AISBench/autoeval-platform/pull/65)
- 分支 / 提交：`SJTUyh:fix/issue-62` / `bd20c0a`（含检视意见修复；功能提交 `ace570f`）
- 验证环境：服务器 A `179.181.1.2`（autoeval 平台 API + 真实 PostgreSQL/S3）+ 服务器 B `179.214.5.2`（真实 SSH 节点、Docker、AISBench 镜像 `sha256:8dba7b0e...`）
- 主仓同步：`upstream/main` 最新提交 `7335591`（已合并 PR #59），本分支已同步（`git merge upstream/main`：Already up to date），同步后重新执行全部自动化与真实环境验证

## 1. 结论

- **修复**：`IsolatedPlanningContainer` 新增 `_aisbench_shm_size()`，通过节点 `docker info --format '{{.MemTotal}}'` 读取真实总内存，按 `max(1 GiB, MemTotal / 8)` 动态为 `family == "aisbench"` 容器注入 `--shm-size`；无法读取/解析节点内存时以 `environment_memory_unavailable` 阻塞预检，不静默回退 64 MiB。
- **真实环境结果**：
  - 服务器 B `MemTotal = 506,523,324,416 B (471.74 GiB)`，动态期望 `/dev/shm = 63,315,415,552 B (58.97 GiB)`；
  - 平台代码真实创建 AISBench 执行容器：`HostConfig.ShmSize = 63,315,415,552 B`，与期望完全一致；容器内 `/dev/shm` 容量约 **59 GiB**；
  - 在容器内真实通过 `multiprocessing.shared_memory.SharedMemory` 分配并写满 **900 MiB**（MMMU-Pro 约需 877 MiB）成功，验证 shm 可用；
  - **对照组**：同一镜像、默认 64 MiB `/dev/shm` 的容器执行相同脚本被 SIGBUS 杀死（exit code **135**），复现 issue 根因；
  - 平台真实 UI：选择 MMMU-Pro `全量 · 2 个样本` 执行环境检查，**预检通过 1/1**（`execution_ready=true`、`planner_ready=true`，无阻塞原因）。
- **清理**：真实验证容器、输出目录已回收；测试平台部署了本分支用于验证。

## 2. 自动化测试

- `uv run ruff check .`：通过
- `uv run pytest -q`：**689 passed, 69 skipped**（含检视意见新增超时回归）
- 回归用例（`backend/tests/test_aisbench_container_creation.py`）：
  - AISBench 容器创建包含 `--shm-size`，值为节点内存 `1/8`（样例 `1,622,134,824,960 B -> 202,766,853,120 B`）；
  - 小内存节点使用 **1 GiB 下限**；
  - `docker info` 失败、空输出、非数字、0、负数、非法编码均返回 `NodeEnvironmentUnavailable("environment_memory_unavailable")`；
  - 非 AISBench 容器不调用 `docker info` 且不注入 `--shm-size`；
  - `docker info` 超时（`TimeoutError`）转为 `environment_memory_unavailable` 并保留异常链，当前数据集返回阻塞且后续数据集仍可继续预检。

### 2.1 PR #65 检视意见处理

- **review 5083654568（`docker info` 超时未转为预检阻塞）— 采纳**：`_aisbench_shm_size()` 同时捕获 `(RuntimeError, TimeoutError)`，统一抛出 `NodeEnvironmentUnavailable("environment_memory_unavailable")` 并保留原始异常链；新增 `control.command` 超时用例及多数据集预检回归（当前 MMMU-Pro 数据集返回 `environment_memory_unavailable` 阻塞，后续 GPQA 数据集仍继续预检通过）。提交 `bd20c0a`。

## 3. 真实环境直接验证（服务器 B）

原始输出：[real_infra_result.json](real_infra_result.json)。

```json
{
  "status": "passed",
  "target_host": "179.214.5.2",
  "container_id": "3c923f5badaf6ebccf84bb7f2642ca383a3bdcae244c590f47e18f28a86bcca5",
  "image_id": "sha256:8dba7b0e129be02490651bf54e80253232c56dc6bca976307020305b6a07c5cb",
  "mem_total_bytes": 506523324416,
  "mem_total_gib": 471.74,
  "expected_shm_bytes": 63315415552,
  "expected_shm_gib": 58.97,
  "hostconfig_shm_bytes": 63315415552,
  "hostconfig_matches_expected": true,
  "container_shm_capacity_bytes": 63315419136,
  "container_shm_matches_expected": true,
  "df_shm": "Filesystem 1B-blocks Used Available Use% Mounted on\nshm 63315419136 0 63315419136 0% /dev/shm",
  "shm_900mib_allocated_and_touched": 900.0,
  "shm_test_passed": true,
  "default_64mib_container_exit_code": 135,
  "default_64mib_container_failed": true,
  "cleanup_removed": true
}
```

说明：容器内 `df`/`statvfs` 显示容量比 `--shm-size` 多 3,584 B，为 tmpfs 挂载的页/元数据开销；`HostConfig.ShmSize` 与动态计算值完全一致，且 900 MiB 实际分配写入成功。

## 4. autoeval 平台真实 UI 操作截图

环境检查作业 `cfbd12a7-d236-4fe4-8c46-dc999008eddb` 状态 `completed`：MMMU-Pro `execution_ready=true`、`planner_ready=true`、`blocking_reasons=[]`；同步主仓后重新部署 `bd20c0a` 并刷新截图，页面显示 MMMU-Pro 预检通过（预检容器 `62b0c31ebb56` 已回收），明细见 [platform_ui_result.json](platform_ui_result.json)。

### 4.1 控制台 MMMU-Pro 环境检查通过

![MMMU-Pro 环境检查通过](images/01-platform-mmmu-pro-preflight.png)

### 4.2 环境检查详情

预检详情显示「准备临时容器 → 校验工具与数据 → 回收临时容器 → MMMU-Pro · 预检通过」（临时预检容器 `62b0c31ebb56` 已回收）。

![MMMU-Pro 环境检查详情](images/02-platform-mmmu-pro-preflight-detail.png)

## 5. 说明

- 本次改动只涉及平台代码（AISBench 容器创建参数、预检错误提示、文档与测试），不涉及 OBS 评测镜像/资产刷新。
- 未重新执行完整 MMMU-Pro 1730 样本 × 3 repeats 业务任务；已通过真实节点创建同配置 AISBench 执行容器、核对 `HostConfig.ShmSize` 与容器内 `/dev/shm` 容量，并真实分配并写满 900 MiB 共享内存，同时以默认 64 MiB 对照容器复现 SIGBUS（exit 135）。
