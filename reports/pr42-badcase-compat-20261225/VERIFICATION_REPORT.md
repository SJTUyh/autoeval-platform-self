# PR #42 验证报告：Badcase 历史结果兼容与多子任务对比增强

> 关联 RFC：#43「[RFC]: Badcase 分析历史结果兼容与多子任务对比增强」

| 项目 | 内容 |
| --- | --- |
| PR | #42（`feat/badcase-history-compat` → `main`） |
| 验证提交 | `3b62c04` 兼容历史结果并增强多子任务 badcase 对比；`21f5b13` 修复历史报告单 case 详情回退；`8aef1f3` 历史审核改为按子任务粒度；`27c6c6f` 修复首轮 PR 检视意见；`1921d57` 合并上游 main 并解决冲突；`63a09b0` 修复第二轮 PR 检视意见 |
| 验证日期 | 2026-12-25 |
| 真实平台 | https://179.181.1.2:24443/（已部署本次提交，仅只读使用既有历史结果） |
| 本地报告 | `reports/pr42-badcase-compat-20261225/`（含 evidence.json 与本报告截图） |

## 一、验证结论

- **后端**：`uv run ruff check .` 通过；最新提交 `63a09b0` 全量 `uv run pytest -q` **360 passed, 58 skipped**（`1921d57` 为 358 passed, 57 skipped；`27c6c6f` 为 345 passed, 57 skipped；基础提交 `3b62c04` 为 341 passed, 55 skipped）。覆盖历史多子任务拆分、旧快照配置匹配、pending 历史参与、多子任务摘要/重复元数据、历史单 case 回退、待审核排除、多子任务导出目录与 manifest、同重复序号匹配、多目标缺定位字段拒绝、兄弟子任务状态保持，以及旧快照缺少 `repeat_count` 时的重复摘要匹配与快照投影优化回归。
- **前端**：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 全部通过；前端版本更新为 `1.2.2`。
- **浏览器回归**：`AE_BROWSER_TEST=1` 执行 `backend/tests/browser_checks` 最新 **30 passed, 2 skipped**（基础提交为 27 passed, 2 skipped）；覆盖多子任务对比卡片、点击筛选、历史回答 diff、待审核历史标识、单子任务审核后头部与配置区同步、多子任务归档不可读时逐子任务撤销入口，以及嵌入页子任务卡片审核后 ReportView 头部面板状态同步。
- **PR 检视意见**：第一轮 5 条行内意见与 1 条汇总意见、第二轮 3 条行内意见与 1 条汇总意见均为有效正确性/可用性/性能问题，未偏离设计意图且未引入破坏兼容性的新约束，已全部修复并完成回归（详见第十章、第十二章）。
- **PR 冲突处理**：已合并上游 main（含 PR #41），唯一冲突在 `reports.py` 的审核实时校验调用，已保留上游 `use_cache=False` 实时校验并继续使用返回的报告体校验子任务目标，无功能回退（详见第十一章）。
- **真实平台历史兼容**：部署后 GPQA / MMMU-Pro / Harbor DeepSWE / Pier DeepSWE 四个数据集报告分别有效利用 **4 / 3 / 2 / 4** 份历史结果（历史报告均为 `pending`，`revoked` 不参与），每个样本历史覆盖均为 100%。
- **真实平台多子任务**：历史多子任务报告 `998454e7…`（report `ebb3f3af…`）正确拆分为 **GPQA-Diamond / MMMU-Pro / DeepSWE** 3 个子任务，真实浏览器 Badcase 页展示子任务对比卡片、分布条与筛选联动。
- **真实平台详情与导出**：历史 GPQA `badcase-case` 返回 200（包含 4 份 pending 历史推理内容）；`badcase-export` 返回包含 36 个文件的有效 ZIP；多子任务报告导出生成 27 个文件、3 个不冲突的 case 目录与 3 条 `manifest.subtasks`。

## 二、变更与验收范围

1. **历史测试结果兼容与利用**：支持 `task-report.v2` 与历史 `gpqa-report.v1`、`planned-report.v1`、`planned-run.v1`；旧快照按冻结 `inputs.tasks` 拆分为独立子任务；历史纳入 `approved` 与 `pending`（`revoked` 排除）、仅当前版本/真实执行/完整报告；缺失统一归档时回退 `case_execution_record`；审核接口允许待审核报告执行“排除历史对比”。
2. **多子任务可视化比较**：按子任务返回 `report_summary`、`history_coverage`、重复元数据与历史审核统计；前端提供子任务对比卡片（准确率/有效性/样本数/历史报告与待审核数/历史覆盖率/可疑度分布条）并支持点击筛选。
3. **导出与详情兼容**：多子任务 case 目录带子任务前缀避免重名；`manifest.json` 增加 `subtasks`、`history_policy`；历史条目带 `review_status`；修复历史单 case 详情/导出回退 `KeyError: sample_id`。

## 三、自动化验证（基础提交 `3b62c04` / `21f5b13`）

| 层级 | 命令 | 结果 |
| --- | --- | --- |
| 后端静态检查 | `cd backend && uv run ruff check .` | 通过 |
| 后端全量测试 | `cd backend && uv run pytest -q` | **341 passed, 55 skipped** |
| 前端类型检查 | `cd frontend && npm run typecheck` | 通过 |
| 前端模块边界 | `cd frontend && npm run check:boundaries` | 通过 |
| 前端构建 | `cd frontend && npm run build` | 通过（版本 `1.2.2`） |
| 浏览器回归 | `AE_BROWSER_TEST=1 AE_BROWSER_URL=http://127.0.0.1:5175 AE_CHROME_PATH=... uv run pytest -q tests/browser_checks -rs` | **27 passed, 2 skipped** |

新增后端回归 `tests/reporting/test_badcase_compatibility.py`（8 项）：

- 历史多子任务快照拆分与 `dataset_results` 摘要匹配；
- 旧单子任务快照无 `dataset_key` 时识别 `MMMU-Pro`；
- 旧 `planned-run.v1` 参数配置与当前任务上下文 `same_config` 匹配；
- pending 历史报告参与对比、历史查询条件（`is_current` / `review_status IN` / 触发范围）与 `review_status` 暴露；
- 多子任务摘要、重复元数据与历史统计；
- 历史报告单 case 回退 `report_case`；
- 待审核报告 `revoke` 排除历史对比；
- 多子任务导出目录唯一性、manifest `subtasks` 与 README 历史口径。

## 四、真实平台验证

### 4.1 四个数据集历史结果利用

| 数据集 | 当前运行 / 报告 | 准确率 | 样本 | 有效历史报告 | 已审核 / 待审核 | 历史覆盖 | 样本历史得分 | 结论 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GPQA | `230cd61c…` / `c2f6eb73…` | 100% | 1 | 4 | 0 / 4 | 100% | `gpqa_diamond:0` = 4 次 1.0 | 历史 pending 结果已生效 |
| MMMU-Pro | `04a1bd93…` / `d5a6ca86…` | 100% | 1 | 3 | 0 / 3 | 100% | `mmmu-pro-0` = 3 次 1.0 | 历史 pending 结果已生效 |
| Harbor DeepSWE | `99c463a2…` / `b207323d…` | 100% | 1 | 2 | 0 / 2 | 100% | `abs-module-cache-flags` = 2 次 1.0 | 历史 pending 结果已生效 |
| Pier DeepSWE | `703aec9b…` / `0cf6fb82…` | 100% | 1 | 4 | 0 / 4 | 100% | `abs-module-cache-flags` = 4 次 1.0 | 历史 pending 结果已生效 |

四个报告均返回 `200`，`history_policy.review_statuses=["approved","pending"]`，`revoked` 被排除；当前样本均为 `non_badcase`。

### 4.2 历史多子任务报告拆分与可视化

| 字段 | 值 |
| --- | --- |
| 运行 / 报告 | `998454e7-e235-4f95-8300-3f610de13891` / `ebb3f3af-289f-4430-a988-40180482988b` |
| 拆分结果 | 3 个子任务：`GPQA-Diamond`（complete / 100%）、`MMMU-Pro`（failed / — / 缺测 1）、`DeepSWE`（complete / 100%） |
| API | `GET /runs/998454e7…/badcase-comparison` 返回 200，`datasets` 长度 3 |
| 浏览器 | Badcase 分析页显示 3 张子任务对比卡片；点击 `MMMU-Pro` 卡片后下方子任务筛选变为 `MMMU-Pro`，明细仅剩 `mmmu-pro-0000` |

### 4.3 历史详情与导出

- 历史 GPQA 详情 `GET /runs/230cd61c…/badcase-case?sample_id=gpqa_diamond:0&dataset_key=GPQA-Diamond&report_id=c2f6eb73…`：返回 `200`，4 条历史回答均 `review_status=pending`、`score=1.0`、`available=true`，页面显示“待审核历史”及历史回答 diff。
- GPQA `POST /runs/230cd61c…/badcase-export`：返回有效 ZIP，共 **36** 个条目；`manifest.subtasks` 1 条，`history.total_reports=4`、`history.pending_reports=4`；`README` 明确“已审核优先、待审核默认参与、已撤销排除”。
- 多子任务 `POST /runs/998454e7…/badcase-export`（`dataset_key=null`、`scope=all`）：返回有效 ZIP，共 **27** 个条目；case 目录为 `GPQA-Diamond-gpqa_diamond_0`、`MMMU-Pro-mmmu-pro-0000`、`DeepSWE-abs-module-cache-flags`（互不冲突）；`manifest.subtasks` 3 条，顺序与子任务一致。

## 五、真实浏览器截图

### 图 1：真实历史多子任务报告子任务对比总览

![多子任务对比总览](images/pr42-real-multi-subtask-overview.png)

### 图 2：点击 MMMU-Pro 子任务卡片筛选明细

![子任务卡片筛选](images/pr42-real-multi-subtask-filter.png)

### 图 3：真实 GPQA 报告历史结果汇总（4 份 pending 历史）

![GPQA 历史汇总](images/pr42-real-gpqa-history-summary.png)

### 图 4：GPQA 历史回答详情（含 4 份待审核历史推理）

![GPQA 历史详情](images/pr42-real-gpqa-history-detail.png)

## 六、兼容性与边界说明

- **历史纳入策略**：只纳入 `is_current=true`、`execution_origin=real`、`validity=complete`、有效触发范围且 `review_status ∈ {approved, pending}` 的同配置报告；`revoked` 不参与；同报告各重复测评分别计入样本历史，报告数按报告 ID 去重。
- **旧格式兼容**：`task-report.v2` 与历史 `gpqa-report.v1` / `planned-report.v1` / `planned-run.v1` 均支持；旧快照缺少 `dataset_key` 时按 `inputs.tasks[].dataset` 识别数据集；旧多任务快照按 task 拆分。
- **无历史/无归档降级**：历史证据校验失败降级为空历史；旧报告无统一归档时回退 `case_execution_record`。
- **非目标**：未引入 IRT/邻居投票/跨配置匹配；未新增数据库迁移字段；性能报告不参与精度历史审核。
- **导出目录兼容**：单子任务保持原目录名，重复测评保持 `<dataset_key>-<repeat_index>-<sample_id>`；多子任务使用 `<dataset_key>-<sample_id>` 前缀并在 `manifest.subtasks` 声明。

## 七、复现命令

```bash
# 后端
cd backend && uv run ruff check . && uv run pytest -q

# 前端
cd frontend && npm run typecheck && npm run check:boundaries && npm run build

# 浏览器回归
cd backend && AE_BROWSER_TEST=1 AE_BROWSER_URL=http://127.0.0.1:5175 \
  AE_CHROME_PATH="C:\Program Files\Google\Chrome\Application\chrome.exe" \
  uv run pytest -q tests/browser_checks -rs

# 真实平台只读验证（示例）
curl -sk --noproxy '*' \
  "https://179.181.1.2:24443/api/autoeval/v1/runs/230cd61c-1732-4d2b-bef9-94beaff39059/badcase-comparison?report_id=c2f6eb73-3cf8-49e0-bd82-9e6aa832a21f"
```

## 八、证据文件

- `evidence.json`：真实平台 API 返回的四个数据集历史统计、多子任务子任务摘要、详情/导出 ZIP 校验数据。
- `images/pr42-real-multi-subtask-overview.png`
- `images/pr42-real-multi-subtask-filter.png`
- `images/pr42-real-gpqa-history-summary.png`
- `images/pr42-real-gpqa-history-detail.png`
- `images/pr42-review-directory-history-eligibility.png`
- `images/pr42-review-subtask-panel.png`
- `images/pr42-review-badcase-pending-label.png`

## 九、子任务粒度历史审核补充验证（`8aef1f3`）

> 背景：历史有效历史的录入与读取已改为按子任务粒度（`evaluation_report.subtask_reviews`，键为 `dataset_key::repeat_index`），不再允许把多子任务报告作为一个整体大粒度任务一次性审核。

### 9.1 自动化验证（提交 `8aef1f3`）

- 后端：`uv run ruff check .` 通过；`uv run pytest -q` **343 passed, 55 skipped**。
  - 新增回归：多子任务整体 revoke 返回 409；指定子任务 revoke/approve 只改变目标子任务；历史读取按子任务状态过滤（GPQA approved 参与、MMMU-Pro revoked 排除）；旧报告无子任务记录时回退报告级状态。
- 前端：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 通过。
- 浏览器：`AE_BROWSER_TEST=1` 运行 `backend/tests/browser_checks` **27 passed, 2 skipped**；新增子任务卡片“确认有效历史”点击与请求体 `{decision, dataset_key, repeat_index}` 断言。

### 9.2 真实平台验证

- 完成迁移 `0061_report_subtask_reviews` 并部署后端/前端到 `179.181.1.2:24443`。
- 多子任务报告 `998454e7…`（report `ebb3f3af…`）无目标 revoke：返回 **409** `多子任务报告请按子任务审核（需要 dataset_key 和 repeat_index）`。
- 指定 `MMMU-Pro` repeat 1 revoke：返回 200；对比接口子任务状态为 `GPQA-Diamond=pending`、`MMMU-Pro=revoked`、`DeepSWE=pending`，报告级聚合仍为 `pending`；验证后已还原测试数据。
- 真实浏览器：报告头部显示“历史对比 · 按子任务审核（见 Badcase 分析）”；Badcase 页 3 张子任务卡片分别展示审核状态与“确认有效历史 / 排除历史对比”操作，点击 `MMMU-Pro` 卡片后子任务筛选联动为 `MMMU-Pro`。

### 图 5：多子任务报告头部按子任务审核提示

![报告头部按子任务审核](images/pr42-subtask-review-report-header.png)

### 图 6：多子任务卡片逐项审核操作

![子任务审核操作](images/pr42-subtask-review-actions.png)

### 图 7：多子任务 Badcase 总览（含子任务审核状态与操作）

![子任务审核总览](images/pr42-subtask-review-overview.png)

### 图 8：点击子任务卡片筛选后明细

![子任务筛选](images/pr42-subtask-review-filter.png)

## 十、PR 检视意见处理与补充验证（`27c6c6f`）

> 处理范围：PR #42 新增 5 条行内检视意见与 1 条汇总检视意见。逐条评估后均为有效正确性/可用性问题，未偏离既有设计意图，也不需要引入破坏当前兼容性的新约束，全部按正常问题修复；无需征询或拒绝的检视意见。

### 10.1 检视意见与处理结果

| 检视意见 | 问题 | 处理 |
| --- | --- | --- |
| `r5053446025`（`badcases.py`） | 历史匹配未比较历史子任务 `repeat_index` 与当前子任务序号，缓存键未包含重复序号 | 历史匹配同时比较 `repeat_index`，缓存键改为 `(dataset_key, config_signature, repeat_index)`；回归覆盖历史 repeat1 revoked / repeat2 pending 时当前 repeat1 不命中、repeat2 命中 |
| `r5053446031`（`BadcaseComparison.tsx`） | 独立页单子任务顶部审核后只更新 `report.review_status`，下方配置区 `item.review` 未同步 | 审核成功后按响应 `subtask.dataset_key/repeat_index` 同步匹配子任务；嵌入报告详情时通过 props 同步报告级与子任务级状态 |
| `r5053446034`（`ReportView.tsx`） | 多子任务只能在 Badcase 页审核，归档不可读时无法撤销；目录没有撤销入口 | 报告详情基于 `subtask_review_targets`（来自摘要/快照，不依赖归档）提供逐子任务审核面板；撤销/排除不依赖归档，确认有效历史仍校验证据 |
| `r5053446036`（`RealReports.tsx`） | pending 徽标对 partial 报告也写“参与历史”，与历史查询 `validity=complete` 冲突 | pending 仅显示“待审核”，另按真实/完整/证据条件显示“完整真实报告 · 符合历史参与条件”或“当前不满足历史参与条件”；多子任务仍显示“按子任务审核” |
| `r5053747031`（`reports.py`） | 按 `repeat_index` 过滤后覆盖目标集合，导致只保存/聚合部分目标，旧报告多 repeat 报告级 approved 时局部撤销影响其他子任务 | 多子任务必须同时传 `dataset_key` 与 `repeat_index`，否则 409 且不写入；始终用完整目标集合保存和聚合状态，兄弟子任务不因局部撤销丢失原状态 |
| 汇总 `6505880630` | 补多子任务缺定位字段拒绝与局部撤销不影响兄弟子任务的回归 | 新增 `test_history_matches_same_repeat_index_and_separates_cache`、`test_review_rejects_partial_multi_target_and_preserves_sibling_status` 等回归，并更新重复证据测试为新匹配语义 |

### 10.2 自动化验证（提交 `27c6c6f`）

- 后端：`uv run ruff check .` 通过；`uv run pytest -q` **345 passed, 57 skipped**。
- 前端：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 全部通过。
- 浏览器：`AE_BROWSER_TEST=1` 运行 `backend/tests/browser_checks` **29 passed, 2 skipped**（2 个跳过项仍为需要显式 opt-in 的 fixture 提交与 live 只读检查）。
  - 新增 `test_badcase_review_flows.py`：单子任务确认有效历史后头部与 Badcase 配置区同步为“已审核有效历史”；多子任务归档不可读时详情仍展示逐子任务审核面板，撤销请求体包含 `dataset_key/repeat_index`，恢复参与历史因无证据禁用且兄弟子任务保持已审核。

### 10.3 真实平台验证

- 部署 `27c6c6f` 后端与前端到 `179.181.1.2:24443`（迁移保持 `0061_report_subtask_reviews`，无需新增迁移）。
- 多子任务报告 `998454e7…`（report `ebb3f3af…`）审核 API：
  - 仅传 `dataset_key=MMMU-Pro` 缺 `repeat_index`：返回 **409** `多子任务报告请按子任务审核（需要 dataset_key 和 repeat_index）`，未写入；
  - 仅传 `repeat_index=1` 缺 `dataset_key`：返回 **409**，未写入；
  - 同时传 `dataset_key=MMMU-Pro, repeat_index=1, decision=revoke`：返回 200，`subtask_reviews` 仅 `MMMU-Pro=revoked`，`GPQA-Diamond`、`DeepSWE` 仍为 `pending`，报告级聚合保持 `pending`；
  - `GET /reports/{id}` 返回 `subtask_review_targets` 含 3 个子任务及有效状态（`source=subtask`），不依赖归档逐 case 读取；
  - 验证后已通过数据库还原该报告 `subtask_reviews='{}'`、`review_status='pending'` 与审核时间字段。
- 真实浏览器：
  - 报告详情头部“历史对比 · 按子任务审核”面板逐个列出 `GPQA-Diamond / MMMU-Pro / DeepSWE` 的待审核状态与操作；该报告 `partial`，确认有效历史按规则禁用，排除历史对比可用；
  - 报告目录中完整 pending 报告显示“待审核 / 完整真实报告 · 符合历史参与条件”，partial 报告显示“待审核 / 当前不满足历史参与条件”，多子任务报告显示“按子任务审核”；
  - 单子任务 GPQA Badcase 页顶部显示“历史对比 · 待审核”，摘要卡显示“已审核 0 · 待审核 4”，与配置区状态一致。

### 图 9：报告目录区分 pending 与历史参与条件

![报告目录历史参与条件](images/pr42-review-directory-history-eligibility.png)

### 图 10：多子任务报告详情逐子任务审核面板（不依赖归档可读）

![多子任务审核面板](images/pr42-review-subtask-panel.png)

### 图 11：单子任务 GPQA Badcase 页 pending 状态与配置区一致

![GPQA pending 状态](images/pr42-review-badcase-pending-label.png)

## 十一、合并上游 main 与冲突解决验证（`1921d57`）

### 11.1 冲突与解决方式

- 上游 main 合入 PR #41（`6d2573f`，报告校验与读取性能优化）后，本 PR 与 main 在 `backend/src/autoeval/reporting/reports.py` 的审核接口产生 1 处内容冲突。
- 上游改动将 `verified_report_body(...)` 调用改为 `use_cache=False` 并忽略返回报告体；本 PR 需要返回的报告体继续校验按子任务目标。
- 解决结果：保留上游实时校验语义并接收报告体：
  `status, report_body = await verified_report_body(request.app.state.settings, row, run, snapshot, use_cache=False)`。
  既满足上游“审核路径不使用缓存、实时读取归档”的要求，也保留本 PR 多子任务目标校验、缺定位字段 409 与完整目标集合聚合逻辑；未引入新的兼容性约束。

### 11.2 合并后重新验证

- 后端：`uv run ruff check .` 通过；`uv run pytest -q` **358 passed, 57 skipped**（包含上游 PR #41 新增回归与 PR #42 全部回归）。
- 前端：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 全部通过。
- 浏览器回归：`AE_BROWSER_TEST=1` 运行 `backend/tests/browser_checks` **29 passed, 2 skipped**（首次冷启动 Vite 时 `test_accuracy_to_review` 出现 15s `page.goto` 超时，单独重跑通过，随后完整套件再次全部通过；非代码失败）。
- CI：提交 `1921d57` 的 `Backend (Ruff and pytest)` 与 `Frontend (boundaries and build)` 均成功；PR mergeable 状态为可合并（无冲突）。
- 真实平台：已部署 `1921d57` 后端与前端到 `179.181.1.2:24443` 并重新验证：
  - 多子任务报告 `ebb3f3af…` 缺 `dataset_key` 或 `repeat_index` 审核返回 409；
  - 传 `MMMU-Pro` + repeat 1 revoke 返回 200，仅 `MMMU-Pro=revoked`、`GPQA-Diamond/DeepSWE=pending`，报告级聚合 `pending`；
  - `GET /reports/{id}` 返回 3 个 `subtask_review_targets`；
  - `badcase-comparison` 对 GPQA 单子任务与多子任务报告均返回 200，恢复测试数据后三个子任务审核状态均为 `pending`。

## 十二、第二轮 PR 检视意见处理与补充验证（`63a09b0`）

> 处理范围：PR #42 第二轮新增 3 条行内检视意见（`r5054152796`、`r5058219191`、`r5058223559`）与 1 条汇总检视意见（review `6506400029`，另含代码格式小项）。逐条评估后均为有效正确性/可用性/性能问题，未偏离设计意图，也不需要引入破坏当前兼容性的新约束，全部按正常问题修复；无拒绝项、无需征询兼容性意见。

### 12.1 检视意见与处理结果

| 检视意见 | 问题 | 处理 |
| --- | --- | --- |
| `r5054152796`（`ReportView.tsx` / `BadcaseComparison.tsx`） | 嵌入报告详情时，Badcase 子任务卡片的审核操作只更新组件自身状态，未回传 ReportView，头部逐子任务面板与报告级状态停留在旧值 | `BadcaseComparison` 新增 `onReviewed(result)` 回调，审核成功后回传 `review_status`/`subtask`/`subtask_reviews`；`ReportView` 统一用 `applyReviewResult()` 合并头部目标、报告级状态与 Badcase 状态，头部操作与 Badcase 卡片操作共用同一套合并逻辑；补齐 `BadcaseComparison.tsx` 换行格式。新增浏览器回归 `test_embedded_subtask_card_review_syncs_report_header`：在嵌入页子任务卡片点击“确认有效历史”后，头部面板对应行变为“已审核有效历史”、出现“撤销有效历史”且不再出现“待审核 / 排除历史对比”，兄弟子任务保持“待审核” |
| `r5058219191`（`badcases.py:518`） | 旧快照有 `repeat_index` 但缺 `repeat_count` 时默认次数为 1，会跳过序号比较，第 2 次执行会拿到第 1 次的 accuracy/validity | `legacy_task_summary()` 不再依赖 `repeat_count > 1`，直接比较 `section_repeat(item)` 与 `section_repeat(task)`。新增 `test_legacy_multi_subtask_repeat_index_without_repeat_count_matches_summary`：两次 GPQA 分别 `repeat_index=1/2` 且均无 `repeat_count`，断言分别匹配 accuracy 100/0 与 validity complete/partial |
| `r5058223559`（`badcases.py:493`） | 每提取一个子任务都深拷贝整份 `frozen`，`legacy_task_summary()` 有 `dataset_results` 时又做一次同样投影，含样本时复制量 O(N²) | `legacy_task_context()` 改为浅拷贝外层字典与 `inputs`，只 `deepcopy` 当前任务（`samples` 复用已复制任务中的列表）；`report_sections()` 计算一次 `dataset_key` 并传给 `legacy_task_summary()`，避免二次投影整份快照。新增 `test_legacy_task_context_only_copies_task_and_reuses_dataset_key` 验证外层/非任务对象共享、任务被复制且冻结任务列表未被修改，以及传入 `dataset_key` 后不再调用快照投影 |
| 汇总 `6506400029` | 嵌入页状态同步（P2）、`BadcaseComparison.tsx:257` 两语句同行格式、基线落后 main #41 | 嵌入页同步与格式已修复；main #41 已在 `1921d57` 合并并完成冲突解决与回归（详见第十一章） |

### 12.2 自动化验证（提交 `63a09b0`）

- 后端：`uv run ruff check .` 通过；`uv run pytest -q` **360 passed, 58 skipped**（较上一轮新增 2 项回归；跳过数随环境可选依赖波动）。
- 前端：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 全部通过。
- 浏览器：`AE_BROWSER_TEST=1` 运行 `backend/tests/browser_checks` **30 passed, 2 skipped**；定向 `test_badcase_review_flows.py` 3 passed。
- CI：提交 `63a09b0` 的 `Backend (Ruff and pytest)` 与 `Frontend (boundaries and build)` 均成功。
- 真实平台：尝试将 `63a09b0` 部署到 `179.181.1.2:24443` 时，SSH 22 与 HTTPS 24443 均连接超时（环境暂不可达），因此本轮未更新真实平台部署；上一轮 `1921d57` 已在真实平台验证审核 API 与 `badcase-comparison`，本轮新增改动（嵌入页状态同步、旧快照缺 `repeat_count` 的摘要匹配、投影优化）由本地后端与浏览器回归覆盖。待平台恢复后可补做部署复验。
