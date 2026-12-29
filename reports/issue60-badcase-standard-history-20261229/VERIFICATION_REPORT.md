# PR #61 验证报告：Badcase 历史按标准配置匹配且仅使用已审核结果

| 项目 | 内容 |
| --- | --- |
| Issue | #60「[bug] Badcase 历史匹配按标准配置判定；旧标准历史不可直接比较」 |
| PR | #61（`fix/issue-60-badcase-standard-history` → `main`） |
| 验证提交 | `d3bdc41` fix(reporting): badcase 历史按标准配置匹配且仅使用已审核结果；`00d56a8` fix(reporting): 按报告版本取已审核历史分数并优化候选缓存；`95cf823` Merge upstream/main (`7335591`) 同步主仓最新代码 |
| 验证日期 | 2026-12-29 |
| 真实平台 | https://179.181.1.2:24443/（已部署 `d3bdc41`，验证后已还原临时审核状态） |
| 本地报告 | `reports/issue60-badcase-standard-history-20261229/`（含 evidence.json 与截图） |

## 一、变更摘要

- **标准配置身份匹配**：从任务 `compilation.input_id` 查询 `StandardInputVersion`，按 `standard_config.json` SHA-256、`source_model`、`benchmark` 判定历史是否可比较；不再比较 `target_id`、服务器地址与 `concurrency`。
- **仅已审核历史参与**：历史只纳入 `approved` 状态（子任务级审核优先，旧报告回退报告级状态）；`pending` 需先确认有效历史，`revoked` 不参与；同一报告中已审核的重复测评作为独立测量分别计入样本历史。
- **历史候选与性能**：历史候选直接从 `RunSnapshot.canonical_body` 构建，不再先读取全部历史报告正文；只有匹配候选读取分数；approved 历史使用 `case_execution_record` 读取分数；增加历史 section、section case 与标准配置身份的有界 LRU 缓存；当前报告校验与历史查询/索引构建并行执行。
- **兼容性**：保持 `task-report.v2` 与历史 `gpqa-report.v1` / `planned-report.v1` / `planned-run.v1` 报告兼容；保持 `history_policy` 与 `history.approved_reports` / `pending_reports` 等响应字段结构，`review_statuses` 更新为 `["approved"]`、`excluded_review_statuses` 为 `["pending","revoked"]`；旧报告无子任务审核记录仍回退报告级状态。

## 二、自动化验证

| 层级 | 命令 | 结果 |
| --- | --- | --- |
| 后端静态检查 | `cd backend && uv run ruff check .` | 通过 |
| 后端全量测试 | `cd backend && uv run pytest -q` | **689 passed, 69 skipped**（同步主仓后最新） |
| 前端类型检查 | `cd frontend && npm run typecheck` | 通过 |
| 前端模块边界 | `cd frontend && npm run check:boundaries` | 通过 |
| 前端构建 | `cd frontend && npm run build` | 通过（版本 `1.2.2`） |
| 浏览器回归 | `AE_BROWSER_TEST=1 AE_BROWSER_URL=http://127.0.0.1:5176 AE_CHROME_PATH=... uv run pytest -q tests/browser_checks -rs` | **38 passed, 2 skipped** |

新增/更新的后端回归：

- `test_approved_legacy_history_uses_standard_identity_and_db_records`：标准配置身份匹配、target/concurrency 不同仍匹配、历史分数来自 `case_execution_record`、`history_policy` 为仅 approved；
- `test_pending_history_is_excluded_without_reading_scores`：pending 历史不读取分数且不计入；
- `test_history_reads_subtask_review_status_over_report_level`：子任务级 approved/revoked 优先于报告级状态；
- `test_history_counts_approved_repeats_as_separate_measurements`：同一报告 approved 重复测量独立计入、标准配置不一致与 pending/revoked 排除，且不读取历史报告正文；
- `test_standard_identity_reads_standard_config_and_caches`：标准配置身份读取与缓存；
- `test_section_cases_cache_reuses_archive_reads`、`test_history_section_cache_reuses_snapshot_projection`：section case 与历史 section 缓存复用；
- `test_legacy_snapshot_config_matches_current_task_context`：`same_config` 忽略 target_id 与 concurrency。

> 第二轮检视意见修复后新增/更新回归见第八章。

## 三、真实平台验证

部署提交 `d3bdc41` 后端与前端到 `https://179.181.1.2:24443/`，使用平台既有真实报告数据（验证过程中仅临时修改报告审核状态，结束后已还原为全部 `pending`）。

### 3.1 全部 pending 时不参与历史

- 当前报告：GPQA `746cfcfd-b691-421d-abc0-823750f73fb4`（run `9587771b-7e32-4252-be7e-163cd1c2cbc4`，`validity=complete`，`evidence_status=verified`）。
- `GET /runs/9587771b…/badcase-comparison?report_id=746cfcfd…` 返回 `200`，耗时约 `0.58s`：
  - `history_policy.review_statuses = ["approved"]`
  - `history_policy.excluded_review_statuses = ["pending", "revoked"]`
  - `history.total_reports = 0`，`approved_reports = 0`，`pending_reports = 0`
  - 样本 `gpqa_diamond:0`、`gpqa_diamond:1` 的历史 `n = 0`
- 页面“有效历史报告”显示 0（见 图 1）。

### 3.2 标准配置一致但 target 不同的已审核历史参与

- 临时将以下两份历史报告标记为 `approved`（其余保持 `pending`）：
  - `c2f6eb73-3cf8-49e0-bd82-9e6aa832a21f`（run `230cd61c…`，`target_id=ca5a43e7…`）
  - `1b1ed488-8d16-43eb-a7b6-6fac3134b329`（run `ae5ea99c…`，`target_id=ca5a43e7…`）
- 当前报告 `target_id=95b96515…`，与上述两份历史 target 不同；三者标准输入均为 `53425c1c-e66b-40ea-b9e4-e41998ece51a`：
  - `source_model = DeepSeek-V4.1-Flash-1017`
  - `benchmark = GPQA_Diamond`
  - `standard_config.json sha256 = 777a9b1b79515286e29c4349566ca3d943d9cfc2f3c8fc62e55c3481869d1caf`
- 仍为 `pending` 的同配置历史 `7ff6cff9…` 不参与。
- 重新请求对比接口返回 `200`，耗时约 `0.19s`：
  - `history.approved_reports = 2`，`approved_report_ids = ["1b1ed488…", "c2f6eb73…"]`
  - `pending_reports = 0`，`total_reports = 2`
  - 样本 `gpqa_diamond:0` 历史 `n = 2`、`mean = 1.0`，历史条目 `review_status = "approved"`
  - `history_coverage = 0.5`（当前报告 2 个样本中 1 个有同样本历史）
- 页面“有效历史报告”显示 2、“已审核 2 · 待审核 0”，样本行显示历史平均 1.00、历史测评次数 2（见 图 2）。

### 3.3 标准配置不一致的已审核历史被排除

- 当前报告：DeepSWE `0cf6fb82-4dc2-437d-be4a-3ec687b58fc1`（run `703aec9b-301a-45b7-922e-1104c02f86c1`），标准输入 `6795dbc7-4a08-403a-90c7-252592506798`，`standard_config.json sha256 = e8e3322dd7c6372a11b01936c5a13bd94bdd641a502e74b61847d88719a53786`。
- 临时将两份 DeepSWE 历史报告标记为 `approved`：
  - `210149ce-6136-4e5f-971b-21350b93e76f`：标准输入 `6795dbc7…`，标准配置摘要 `e8e3322d…`（与当前一致）
  - `b207323d-d066-4a8a-be59-00fc11de6c8b`：标准输入 `06fc1154-8078-49be-8851-7175a419c2d2`，标准配置摘要 `8946d1330a84f162f48906a05ce3e7fc0c696d65656dedbabbcbf94ec1f08366`（与当前不同）
- 请求对比接口返回 `200`，耗时约 `0.04s`：
  - `history.approved_reports = 1`，`approved_report_ids = ["210149ce…"]`
  - `b207323d…` 虽同模型、同数据集且已 approved，但标准配置摘要不同，被正确排除
  - 样本 `abs-module-cache-flags` 历史 `n = 1`、`mean = 1.0`、`review_status = "approved"`，`history_coverage = 1.0`
- 页面“有效历史报告”显示 1、“已审核 1 · 待审核 0”，样本行显示历史平均 1.00、历史测评次数 1（见 图 3）。

### 3.4 验证后数据还原

- 将 `c2f6eb73…`、`1b1ed488…`、`210149ce…`、`b207323d…` 四份报告恢复为 `review_status=pending`、`reviewed_by/reviewed_at/review_note` 为空；平台 75 份报告全部恢复为 `pending`。
- 还原后再次打开当前 GPQA 报告 `746cfcfd…`，页面“有效历史报告”恢复为 0（见 图 1）。

## 四、真实平台截图

### 图 1：历史全部 pending 时有效历史报告为 0（pending 不参与）

![pending 不参与历史](images/issue60-gpqa-pending-excluded.png)

### 图 2：GPQA 当前报告匹配 2 份已审核历史（标准配置一致、target 不同）

![GPQA 已审核历史](images/issue60-gpqa-badcase-history.png)

### 图 3：DeepSWE 当前报告仅匹配标准配置一致的 1 份已审核历史

![DeepSWE 已审核历史](images/issue60-deepswe-badcase-history.png)

## 五、限制与未覆盖范围

- 真实平台 `179.181.1.2:24443` 当前没有多 repeat 且已审核的历史报告，因此“approved 重复测量作为独立测量计入”由后端回归 `test_history_counts_approved_repeats_as_separate_measurements` 覆盖；真实平台已验证标准配置匹配、target 忽略、pending/revoked 排除、标准配置不一致排除与 `case_execution_record` 分数读取。
- Issue #60 中提到的两份旧 DeepSWE 历史报告数据归一化（`4aafa12c…`、`94a75469…`）属于线上数据修复，不在本 PR 代码内；本 PR 只实现标准配置身份匹配逻辑，使归一化后的历史可被正确匹配。
- 缓存为进程内缓存，多进程部署下各进程独立缓存。

## 六、复现命令

```powershell
# 后端
cd backend
uv run ruff check .
uv run pytest -q

# 前端
cd frontend
npm run typecheck
npm run check:boundaries
npm run build

# 浏览器回归
cd backend
$env:AE_BROWSER_TEST='1'
$env:AE_BROWSER_URL='http://127.0.0.1:5176'
$env:AE_CHROME_PATH='C:\Program Files\Google\Chrome\Application\chrome.exe'
uv run pytest -q tests/browser_checks -rs
```

## 七、证据文件

- `evidence.json`：真实平台 API 返回的历史匹配结果、标准配置摘要与数据还原记录。
- `images/issue60-gpqa-pending-excluded.png`
- `images/issue60-gpqa-badcase-history.png`
- `images/issue60-deepswe-badcase-history.png`

## 八、PR 检视意见处理与第二轮验证（`00d56a8`）

### 8.1 检视意见处理结果

| 检视意见 | 来源 | 处理决定与实现 |
| --- | --- | --- |
| `r5081705872` 已审核历史取分应使用报告版本 archive/case_index，而非固定首轮记录 | Libotry | **采纳**：匹配的已审核历史优先按报告版本 `archive` / `case_index` 取分与 attempt（`verified_report_body(verify_case_evidence=False)` + 版本 archive cases），仅无归档或归档不可用旧格式回退 `case_execution_record` 首轮记录；补充 `test_approved_history_prefers_archive_score_and_attempt`、`test_approved_history_falls_back_when_archive_unavailable` |
| `r5081705876` 旧快照有 `repeat_index` 无 `repeat_count` 时分数条目丢失序号 | Libotry | **已修复**：历史条目在任务/小节显式提供 `repeat_index` 时始终保留解析后的 `history_repeat`，不依赖 `repeat_count`；补充 `test_old_snapshot_repeat_without_repeat_count_keeps_repeat_index`，详情/导出按该序号读取证据与目录 |
| `r5081705881` 命中的已审核历史应按版本校验归档，校验失败排除 | Libotry | **未采纳（按用户兼容性决策）**：新增归档校验并排除校验失败报告属于收紧校验，会使归档暂不可用的已审核历史退出历史对比，破坏当前兼容性。保留快照预筛选 + 已审核判断；仅清理不可达的 `approved_only`/旧校验分支，归档可用时优先用于取分，不可用时回退数据库记录并保留历史 |
| `r5081705886` 摘要缺失时两个空摘要会被当成同一标准 | Libotry | **已修复**：`standard_config.json` 缺少 `sha256` 时按 `discover()` 规则对 UTF-8 `raw` 原文计算 SHA-256；仍无法取得可靠摘要时返回 `None` 不参与匹配；补充真实 raw-only 形状回归 `test_standard_identity_raw_only_standard_config_hashes_content` |
| `r5081705890` 历史条目缺少当次 `remote_model`，导出历史推理写成了当前模型别名 | Libotry | **已修复**：历史分数条目携带历史快照 `remote_model`；导出历史 `inference.json` 与 `/badcase-case` 历史条目使用该值（缺失为空串）；补充 `serving-green` 历史模型导出回归 |
| `r5081705898` 历史匹配放开 repeat 后缓存键仍含 `repeat_index` 导致重复查询，且存在未使用 trace 查询 | Libotry | **已修复**：请求内历史缓存键改为 `(dataset_key, 标准身份签名)`；历史记录回退只查 `case_execution_record` 分数与 attempt，不再调用 `trace_statuses`；补充 10×10 重复测评回归，断言历史结果复用且 `session.scalars()` 为 10 次（原 200 次） |
| `r5081705902` section case 缓存保留完整 `raw`（推理/轨迹）导致内存放大 | Libotry | **已修复**：对比缓存仅保存剔除 `raw` 的轻量字段，增加 64 MiB 总预算与单条 4 MiB 上限，超大归档跳过缓存；详情/导出按需读取完整原文（`report_case` 直接读取 full cases）；补充 `test_section_cases_cache_strips_raw_and_skips_oversized`、`test_report_case_reads_full_raw_payload` |
| `r5082593127` 历史按 `sample_id` 匹配时核对冻结样本 `sha256` | hustjcg | **未采纳（按用户兼容性决策）**：增加样本摘要比对属于新增匹配约束，可能排除同 ID 但摘要不同或旧历史缺少摘要的记录；保持既有 `sample_id` 匹配规则 |
| `r5082599765` 冷启动应先按当前数据集/审核状态筛选候选，再批量查询未缓存标准身份 | hustjcg | **已修复**：`_history_entries` 先按当前报告数据集与子任务 `approved` 状态筛选，再对未缓存 `input_id` 去重后一次批量查询；补充 `test_history_entries_prefilters_dataset_review_and_batches_identities` |

### 8.2 第二轮自动化验证（`00d56a8`）

- 后端：`uv run ruff check .` 通过；`uv run pytest -q` **666 passed, 67 skipped**（较 `d3bdc41` 的 658 项新增 8 项回归）。
- 前端：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 通过。
- 浏览器：`AE_BROWSER_TEST=1` 运行 `backend/tests/browser_checks` **38 passed, 2 skipped**。

### 8.3 第二轮真实平台复验

- 部署 `00d56a8` 至 `https://179.181.1.2:24443/`。
- 临时恢复审核状态后再次请求对比接口（验证后已还原全部 75 份报告为 `pending`）：
  - GPQA 当前报告 `746cfcfd…` 返回 `200`（约 `0.76s`），历史报告 2 份（`1b1ed488…`、`c2f6eb73…`），样本 `gpqa_diamond:0` 历史 `n=2`、`mean=1.0`，历史条目携带 `review_status=approved`、`remote_model=deepseek-flash`、`attempt_no=1`；
  - DeepSWE 当前报告 `0cf6fb82…` 返回 `200`（约 `0.26s`），仅匹配同标准配置历史 `210149ce…` 1 份，`b207323d…` 因标准配置摘要不同被排除；
  - 重新采集图 1~图 3 页面截图，确认页面展示与数据还原状态一致：图 1 全部 pending 时有效历史报告为 0，图 2 GPQA 2 份已审核历史，图 3 DeepSWE 1 份已审核历史。

## 九、同步主仓最新代码与复验（`95cf823`）

- 已将最新 `upstream/main`（`7335591`，含 PR #59 规划/资源相关修复）合入 `fix/issue-60-badcase-standard-history`，生成合并提交 `95cf823`，无冲突；分支已包含主仓最新代码。
- 自动化复验（`95cf823`）：
  - 后端：`uv run ruff check .` 通过；`uv run pytest -q` **689 passed, 69 skipped**（较同步前 666 passed / 67 skipped，新增主仓 PR #59 的规划与资源回归）。
  - 前端：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 通过。
  - 浏览器：`AE_BROWSER_TEST=1` 运行 `backend/tests/browser_checks` **38 passed, 2 skipped**。
  - CI：提交 `95cf823` 的 `Backend (Ruff and pytest)` 与 `Frontend (boundaries and build)` 均成功。
- 真实平台复验（部署 `95cf823` 到 `https://179.181.1.2:24443/`）：
  - 基础接口 `/auth/me`、`/system/capabilities`、`/planning/options` 均返回 200；
  - 临时批准历史报告后再次请求 Badcase 对比（验证后已还原全部 75 份报告为 `pending`）：
    - GPQA 当前报告 `746cfcfd…` 返回 200（约 0.46s），匹配 2 份已审核历史（`1b1ed488…`、`c2f6eb73…`），历史分数携带 `review_status=approved`、`remote_model=deepseek-flash`、`attempt_no=1`；
    - DeepSWE 当前报告 `0cf6fb82…` 返回 200（约 0.25s），仅匹配标准配置一致的 `210149ce…` 1 份历史，标准配置不同的 `b207323d…` 被排除。
