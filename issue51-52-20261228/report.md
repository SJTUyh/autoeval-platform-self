# Issue #51 / #52 验证报告

- 验证日期：2026-12-28（Asia/Shanghai）
- 关联 PR：[#53](https://github.com/AISBench/autoeval-platform/pull/53)
- 服务器 A：`179.181.1.2`（真实 PostgreSQL + MinIO/S3 + autoeval 平台服务）
- 分支：`fix/issues-51-52`（已同步主仓 `upstream/main` `05d8146`；检视修复提交 `673cccc`）

![验证摘要](images/01-verification-summary.png)

## 1. 结论

- **Issue #51：** follow-up 报告读取与解析上限从 16 MB 提高到 64 MB，平台真实 UI 流程中生成的 **17,500,604 B**（超过原 16 MB 限制）follow-up 报告对象可正常解析和回读；超过 64 MB 仍拒绝。
- **Issue #52：** 短凭证（4 字符）出现在 `path`、`sha256`、`preview_sha256`、`digest` 等生成元数据时不再误报；平台真实 UI 使用 4 字符凭证模型服务完成 GPQA 2/2 样本任务、结果归档与报告生成；长凭证（8 字符及以上）出现在实际证据正文时仍被拒绝。
- 自动化测试、真实 PostgreSQL/S3 直接验证与 autoeval 平台 UI 端到端流程均通过；平台重启后 `/health/live` 与 `/health/ready` 正常。
- 已同步主仓最新 `upstream/main`（`05d8146`）并重新验证：`ruff` 通过、`pytest` **654 passed, 67 skipped**，真实 PostgreSQL/S3 直接复验通过（见 4.1、4.2）。
- 已处理 PR #53 检视意见：采纳并修复 `file_sha256` 摘要字段遗漏；对短凭证新增显式字段拒绝约束的检视意见，按设计意图拒绝，保持当前兼容行为（见 4.2）。
- 验证使用独立临时 PostgreSQL 数据库（直接基础设施验证）及真实平台数据库/S3（UI 流程验证）；直接验证的临时数据库、测试对象与测试归档记录已清理，平台 UI 验证任务 `84c7dd1a`、`a6ff70fe` 及对应报告保留作为验证证据。

## 2. 问题与修复

| Issue | 根因 | 修复 |
| --- | --- | --- |
| #51 | DeepSWE follow-up 合并 70 + 43 个样本后超过 16 MB；`unified_outputs.parse_output()`、`read_raw_output()` 与 `catalog.datasets.read_manifest()` 固定 16 MB 限制。 | `MAX_UNIFIED_OUTPUT_BYTES = 64 MB` 用于读取/解析 Unified 输出；`MAX_MANIFEST_BYTES = 64 MB` 用于读取/校验 manifest；保留 SHA-256 校验与 64 MB 上限。 |
| #52 | `archive_native_bundle()` 对完整 JSON 做 `secret.encode() in raw` 子串检查；4 字符凭证容易命中生成的摘要或路径元数据，导致误报 `Credential found in native evidence`。 | 递归检查证据正文，跳过 `sha256` / `preview_sha256` / `digest` 纯摘要字段；长度小于 8 的短凭证跳过全文子串检查；长度 >= 8 仍检查实际证据正文。证据与分数不修改。 |

## 3. 自动化测试

- `uv run ruff check .`：通过
- `uv run pytest -q`：`654 passed, 67 skipped`（同步主仓 `upstream/main` `05d8146` 并处理检视意见后）
- PR checks：Backend（Ruff and pytest）、Frontend（boundaries and build）均成功
- 新增回归用例：
  - `tests/reporting/test_archive_limits.py`：17 MB 以上 `parse_output` / `read_raw_output` / `read_manifest` 可读取；超过 64 MB 或 SHA-256 不匹配仍拒绝。
  - `tests/planning/test_planning_observations.py`：短凭证出现在路径、摘要字段和元数据时不阻塞归档且证据原样保留；长凭证出现在摘要字段时不误报；新增大文件 `file_sha256` 单独命中时不阻塞归档的回归用例；长凭证出现在嵌套证据正文时仍拒绝。

## 4. 真实基础设施验证（修复前后直接验证）

服务器 A 当前部署代码上先运行验证脚本复现基线问题，再应用本次修复，随后在独立临时 PostgreSQL 数据库（`alembic upgrade head`，版本 `0055_target_versions`）与真实 S3 桶 `autoeval-pr11-6a9586b` 上重新运行。

| Issue | 修复前基线 | 修复后真实基础设施结果 |
| --- | --- | --- |
| #51 | 失败：`ValueError: Unified result exceeds 16 MB` | 通过：`parse_output` 解析 **17,825,970 B**；`read_raw_output` 读取 **17,825,792 B**；完整 `build_follow_up_report` 生成并回读 **17,825,990 B** 合并报告，`validity=complete`、`accuracy=100.0`、`expected_samples=1`。 |
| #52 | 失败：`ValueError: Credential found in native evidence` | 通过：4 字符凭证 `abcd` 在 `path` / `sha256` / `preview_sha256` / `digest` 中命中时 `archive_native_bundle` 成功写入并回读，证据 `files` 与输入完全一致；8 字符凭证 `abcdef12` 出现在正文时仍抛出 `Credential found in native evidence`，未写入归档记录。 |

### 4.1 主仓同步后复验（upstream/main 05d8146）

- 合并主仓最新 `upstream/main`（`05d8146`）到 `fix/issues-51-52`，合并提交 `3a9766a`；执行 `uv sync --group dev --reinstall-package autoeval-backend` 刷新本地 editable 安装（内置 `autoeval_planner` 包），随后重新运行 `uv run ruff check .` 与 `uv run pytest -q`。
- 自动化结果：`ruff` 通过；`pytest` **653 passed, 67 skipped**。
- 真实基础设施复验：将合并后分支源码通过 `PYTHONPATH` 覆盖到服务器 A `autoeval-taskplan-api-1` 容器内执行验证脚本，使用独立临时 PostgreSQL 数据库（迁移至最新 head）与真实 S3 桶 `autoeval-pr11-6a9586b`：
  - #51：`read_raw_output` 读取 **17,825,792 B**、`parse_output` 解析 **17,825,970 B**、完整 follow-up 构建/回读 **17,825,990 B** 均通过，`validity=complete`、`accuracy=100.0`、`expected_samples=1`。
  - #52：4 字符凭证在摘要/路径元数据中归档成功且证据原样保留；8 字符凭证出现在正文时仍被拒绝。
  - 验证输出见 [resync_direct_result.json](resync_direct_result.json)；临时数据库与测试对象已清理。

### 4.2 PR #53 检视意见处理与复验（673cccc）

- **采纳并修复（review 5073327186）**：`_NON_CONTENT_KEYS` 补充平台生成的大文件摘要字段 `file_sha256`。文件超过 64 KiB 时 `archive_output_previews()` 会将该字段并入文件条目，旧逻辑会因长凭证出现在该摘要中误报；修复后仅 `file_sha256` 命中、正文干净时归档成功。已新增回归用例 `test_long_secret_only_in_file_sha256_does_not_block_archive`。
- **按设计拒绝（review 5073327170）**：该意见主张对短凭证新增 `api_key` 等明确凭证字段的精确匹配拒绝约束。此约束超出 issue #52 的设计意图（短凭证只跳过全文子串检查），且会改变原生预测包含短凭证显式字段时的当前兼容行为，已按用户意见拒绝并在 PR 上回复说明。
- **复验结果**：`ruff` 通过；`pytest` **654 passed, 67 skipped**；在服务器 A 使用 `673cccc` 源码覆盖执行真实 PostgreSQL/S3 验证，`issue_51` 与 `issue_52` 均通过，并新增断言 `long_secret_file_sha256_digest_allowed=true`；验证输出见 [review_followup_result.json](review_followup_result.json)。临时数据库与测试对象已清理。

## 5. autoeval 平台具体过程截图（真实服务链路）

浏览器通过 SSH 隧道访问服务器 A 内部 HTTP 网关（`127.0.0.1:28080 -> 服务器 A 127.0.0.1:20880`），使用 Playwright + Chrome headless 驱动真实 autoeval 平台 UI。平台后端、Temporal、PostgreSQL、S3 与服务器 B 执行节点/模型服务均为真实运行组件。以下平台 UI 流程截图记录了本次修复的端到端验证过程；同步主仓后已通过第 3 节与 4.1 节的自动化及真实 PostgreSQL/S3 直接复验确认最新代码行为一致。

### 5.1 Issue #52：4 字符凭证在平台中的完整测评流程

1. 在平台登记 4 字符访问密钥（`abcd`），创建本地模型服务 `mock-4char-key`（目标 `http://179.214.5.2:18181/v1`，`mock-model`，target `3f9d5190-02f2-474d-b5e8-85139ea245d1`）。
2. 在控制台选择 `mock-4char-key` 与候选节点 `server-b-pr11`，启用 GPQA 全量 2 样本清单，点击“环境检查”；预检通过（预检容器 `a6c3fab4d44`，`1/1 通过`）。

   ![Issue #52 平台控制台配置与预检通过](images/02-platform-console-short-key-preflight.png)

3. 提交测评，创建任务 `84c7dd1a-cb41-4f57-8e52-9b1c0e03b8ad`；任务进入“已接收 / 提交与排队”阶段。

   ![Issue #52 任务已受理](images/03-platform-task-submitted.png)

4. 等待真实执行节点完成 2 个样本；任务状态 `completed`，样本进度 `2 / 2 · 100%`，执行成功 2、执行异常 0，结果归档完整，报告有效性“所选清单完整”。

   ![Issue #52 任务完成 2/2](images/04-platform-task-completed.png)

5. 打开最新测评报告 `7a62d442-da46-4374-bd9f-3c4b81430ab5`：`validity=complete`、`scoring_status=succeeded`、`expected_samples=2`、`successful_samples=2`、`failed_samples=0`，平台页面显示报告“所选清单完整 / 已校验”。（准确率 `0.00%` 由 mock 模型固定回复导致，不是平台缺陷。）

   ![Issue #52 报告有效](images/05-platform-report.png)

### 5.2 Issue #51：> 16 MB follow-up 报告在平台中的完整流程

为在不执行数十分钟 DeepSWE Agent 样本的前提下确定性复现“合并样本超过 16 MB”条件，从已完成验证任务 `84c7dd1a` 克隆验证任务 `a6ff70fe-677d-4126-92f3-761b4e8231c3`，将两个 case evidence 对象分别填充为 **17,500,570 B**（`verification_large_evidence` 17,500,000 字符）。随后全部通过平台 UI 与真实 worker 完成重试、follow-up 报告构建与查看：

1. 打开验证任务 `a6ff70fe` 的任务详情，确认第 1 轮已完成（2/2，报告有效）。

   ![Issue #51 任务详情（重试前）](images/06-platform-issue51-before-retry.png)

2. 在样本行点击“重试此 Case”，确认弹窗显示将重新执行 `GPQA · gpqa_diamond:1`，点击“确认重试此 Case”。

   ![Issue #51 确认单 Case 重试](images/07-platform-issue51-retry-confirm.png)

3. 平台受理第 2 轮请求，任务进入排队/执行阶段（`执行请求已受理`）。

   ![Issue #51 第 2 轮排队](images/08-platform-issue51-retry-queued.png)

4. 等待第 2 轮完成；平台生成 follow-up 报告 `87cc5525-5b27-4970-b2bc-ad2a8c316466`，任务完成 `2 / 2 · 100%`，新报告有效性“所选清单完整”，历史第 1 次尝试保留，`gpqa_diamond:1` 新增第 2 次成功尝试。

   ![Issue #51 follow-up 报告已生成](images/09-platform-issue51-followup-completed.png)

5. 打开新报告页面：`validity=complete`、`scoring_status=succeeded`、`metric_scope=selected_manifest`、`expected_samples=2`、`executed_attempts=2`、`successful_samples=2`、`failed_samples=0`。

   ![Issue #51 follow-up 报告页面](images/10-platform-issue51-followup-report.png)

平台 S3 回读实测：follow-up 报告归档对象 `reports/a6ff70fe-677d-4126-92f3-761b4e8231c3/datasets/5e4c3b0357fc8ea78ed85449da8371634fbf80cffed04df516c0365414f7597a.json` 大小 **17,500,604 B（> 16 MB）**，`case_count=2`；`read_manifest` 与 `parse_output` 在平台真实构建/查看链路中均成功。

## 6. 平台重启与健康检查

已重启服务器 A 平台后端容器：`api`、`planning`、`planning-execution`、`result`、`workflow`、`dispatcher`、`reconciler`、`io`、`probe`。

- `GET /health/live`：`{"status":"alive"}`
- `GET /health/ready`：`{"checks":{"database":"ready","temporal":"ready","storage":"ready"}}`
- API 启动日志无异常，服务已重新监听 8000 端口。

（UI 流程验证时测试环境额外使用了已存在的 HTTP mock 模型端点放行与 job_runtime 调试输出补丁，验证后已恢复；本 PR 代码未包含这些临时环境补丁。）

## 7. 证据文件

- [platform_e2e_result.json](platform_e2e_result.json)：autoeval 平台 UI 真实流程任务/报告 ID、S3 回读大小与截图清单。
- [resync_direct_result.json](resync_direct_result.json)：同步主仓 `upstream/main` 后使用合并分支源码重新执行的真实 PostgreSQL/S3 验证输出。
- [review_followup_result.json](review_followup_result.json)：处理 PR 检视意见后（`673cccc`）的自动化与真实 PostgreSQL/S3 复验输出。
- [after_result.json](after_result.json)：修复后真实 PostgreSQL + S3 直接验证输出。
- [baseline_result.json](baseline_result.json)：修复前基线异常输出。
- [server_health.json](server_health.json)：重启后服务与健康检查结果。
- [report.html](report.html)：HTML 版本报告。
- `images/`：本报告引用的全部平台过程截图。

> 本次验证覆盖报告大小上限、follow-up 报告构建回读、归档凭证检查、平台 UI 真实任务流程与平台服务健康；模型服务使用可控 mock 以保证结果可复现。
