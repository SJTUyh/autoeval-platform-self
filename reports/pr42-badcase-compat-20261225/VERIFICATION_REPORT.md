# PR #42 验证报告：Badcase 历史结果兼容与多子任务对比增强

> 关联 RFC：#43「[RFC]: Badcase 分析历史结果兼容与多子任务对比增强」

| 项目 | 内容 |
| --- | --- |
| PR | #42（`feat/badcase-history-compat` → `main`） |
| 验证提交 | `3b62c04` feat(reporting): 兼容历史结果并增强多子任务 badcase 对比；`21f5b13` fix(reporting): 修复历史报告单 case 详情回退 |
| 验证日期 | 2026-12-25 |
| 真实平台 | https://179.181.1.2:24443/（已部署本次提交，仅只读使用既有历史结果） |
| 本地报告 | `reports/pr42-badcase-compat-20261225/`（含 evidence.json 与本报告截图） |

## 一、验证结论

- **后端**：`uv run ruff check .` 通过；`uv run pytest -q` **341 passed, 55 skipped**。新增 `backend/tests/reporting/test_badcase_compatibility.py` 覆盖历史多子任务拆分、旧快照配置匹配、pending 历史参与、多子任务摘要/重复元数据、历史单 case 回退、待审核排除、多子任务导出目录与 manifest。
- **前端**：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 全部通过；前端版本更新为 `1.2.2`。
- **浏览器回归**：`AE_BROWSER_TEST=1` 执行 `backend/tests/browser_checks` **27 passed, 2 skipped**；新增 `test_badcase_subtasks.py` 验证多子任务对比卡片、点击筛选、历史回答 diff 与待审核历史标识。
- **真实平台历史兼容**：部署后 GPQA / MMMU-Pro / Harbor DeepSWE / Pier DeepSWE 四个数据集报告分别有效利用 **4 / 3 / 2 / 4** 份历史结果（历史报告均为 `pending`，`revoked` 不参与），每个样本历史覆盖均为 100%。
- **真实平台多子任务**：历史多子任务报告 `998454e7…`（report `ebb3f3af…`）正确拆分为 **GPQA-Diamond / MMMU-Pro / DeepSWE** 3 个子任务，真实浏览器 Badcase 页展示子任务对比卡片、分布条与筛选联动。
- **真实平台详情与导出**：历史 GPQA `badcase-case` 返回 200（包含 4 份 pending 历史推理内容）；`badcase-export` 返回包含 36 个文件的有效 ZIP；多子任务报告导出生成 27 个文件、3 个不冲突的 case 目录与 3 条 `manifest.subtasks`。

## 二、变更与验收范围

1. **历史测试结果兼容与利用**：支持 `task-report.v2` 与历史 `gpqa-report.v1`、`planned-report.v1`、`planned-run.v1`；旧快照按冻结 `inputs.tasks` 拆分为独立子任务；历史纳入 `approved` 与 `pending`（`revoked` 排除）、仅当前版本/真实执行/完整报告；缺失统一归档时回退 `case_execution_record`；审核接口允许待审核报告执行“排除历史对比”。
2. **多子任务可视化比较**：按子任务返回 `report_summary`、`history_coverage`、重复元数据与历史审核统计；前端提供子任务对比卡片（准确率/有效性/样本数/历史报告与待审核数/历史覆盖率/可疑度分布条）并支持点击筛选。
3. **导出与详情兼容**：多子任务 case 目录带子任务前缀避免重名；`manifest.json` 增加 `subtasks`、`history_policy`；历史条目带 `review_status`；修复历史单 case 详情/导出回退 `KeyError: sample_id`。

## 三、自动化验证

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
