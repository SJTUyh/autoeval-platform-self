# PR #61 验证报告：Badcase 历史按标准配置匹配且仅使用已审核结果

| 项目 | 内容 |
| --- | --- |
| Issue | #60「[bug] Badcase 历史匹配按标准配置判定；旧标准历史不可直接比较」 |
| PR | #61（`fix/issue-60-badcase-standard-history` → `main`） |
| 验证提交 | `d3bdc41` fix(reporting): badcase 历史按标准配置匹配且仅使用已审核结果 |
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
| 后端全量测试 | `cd backend && uv run pytest -q` | **658 passed, 67 skipped** |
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
