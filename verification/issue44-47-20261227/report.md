# AutoEval issues #44–#47 真实服务端到端验证报告

- 验证日期：2026-12-27（初始验证）；2026-12-28（检视意见修复后刷新验证）
- 验证对象：PR [#48](https://github.com/AISBench/autoeval-platform/pull/48)，分支 `fix/issues-44-47`，初始提交 `3b43863398a2d981357c476404bd64aa6288bf32`，检视意见修复提交 `6f349ba`
- 验证方式：在测试服务器部署 PR #48 的后端与前端构建产物，启动真实服务栈，通过 Playwright 驱动 Chrome 在浏览器中操作 AutoEval 平台完成端到端流程并截图。

## 结论摘要

| Issue | 验证场景 | 关键结果 | 结论 |
| --- | --- | --- | --- |
| #44 | 公网明文 HTTP endpoint 配置与提交 GPQA 任务 | 预检 `1/1 通过`；任务 `1bdb7a78` 完成 2/2；报告 `edd8ea91` 有效性“所选清单完整”；无 Plain HTTP 拦截 | 通过 |
| #45 | MMMU-Pro 生成超过 12MB 的 native prediction 文件 | native 文件 `mmmu_pro.jsonl` 13,201,359 bytes、`mmmu_pro.json` 13,202,387 bytes；任务 `72c9f4ae` 完成 2/2；报告 `f8a2bf5f` 有效；无 `controlled_job_failed` | 通过 |
| #46 | Pier（`pier_agent`）任务触发 follow-up report 构建 | 重试 DeepSWE 样本后取消以触发收尾；成功生成 round 2 报告 `6ea537fb` 并正常渲染；未出现 `Unsupported unified output contract` | 通过 |
| #47 | 部分 Case 重试时继承历史 blocked 结论 | 构造历史失败/blocked 状态后，在浏览器重试 `gpqa_diamond:0`；任务由“执行失败”变为“已完成”，未触碰的 `gpqa_diamond:1` 从 blocked 清除；报告 `91d25e42` 有效 | 通过 |

## 1. 验证环境

- 平台服务部署：测试服务器 `179.181.1.2`，目录 `/home/yanhe/autoeval-taskplan-test`，部署 PR #48 的 `backend` 与 `frontend/dist`，重建 api、planning、planning-execution、probe、gateway 等服务。
- 浏览器访问：本机 Playwright + Chrome headless，通过 SSH 隧道访问服务器网关 `127.0.0.1:20880`（直连 `https://179.181.1.2:24443/` 返回 403）。
- 执行节点：服务器 `179.214.5.2`，AISBench 真实容器执行，输出归档到 `/data/autoeval/outputs/<run_id>/<job_id>/<timestamp>/`。
- 模型服务：服务器 `179.214.5.2:18181` 上的 OpenAI 兼容 mock 模型服务（`/v1/models`、`/v1/chat/completions`），用于稳定复现大响应与失败状态；模型请求确实经过平台、AISBench 与执行节点。
- 数据集：
  - GPQA 全量 2 个样本（`gpqa_diamond:0`、`gpqa_diamond:1`）。
  - MMMU-Pro 全量 2 个样本（`mmmu-pro-0`、`mmmu-pro-1`）。
  - DeepSWE Lite 1 个样本（`abs-module-cache-flags`），用于 Pier follow-up 报告验证。

## 2. Issue #44：公网明文 HTTP endpoint

### 修复点

`planning_runtime.py` 对公网明文 HTTP endpoint 做归一化比较：两侧均去除末尾 `/` 与 `/v1` 后再判断是否为已批准的 endpoint，避免显式批准的公网 HTTP 服务被误判拦截；私网 IP 快速通过逻辑保持不变。

### 浏览器验证过程

1. 在控制台选择模型服务 `mock-model`（目标 `base_url=http://179.214.5.2:18181/v1`，公网 IP 明文 HTTP）。
2. 选择 GPQA 数据集与全量 2 样本清单，执行配置为 `snapshot:3970dc4f-3744-47d5-9eee-b460e2af050e`，样本范围为 `89401b09-2dec-405f-acd7-76e62d8d5b54`。
3. 点击“环境检查”，预检通过后提交测评。
4. 等待任务完成，打开任务详情与报告页面。

### 结果与证据

- 任务 ID：`1bdb7a78-708c-488e-866f-15c9c9dd0b40`
- 报告 ID：`edd8ea91-ef19-4731-8b8e-2c41ed66a553`
- 任务状态：`completed`，`expected_cases=2`，`case_error_count=0`
- 冻结配置中的模型 URL：`http://179.214.5.2:18181`
- 任务详情：样本进度 `2 / 2 · 100%`，执行成功 2，执行异常 0，报告有效性“所选清单完整”。
- mock 模型请求日志存在来自 AISBench 的实际 `/v1/chat/completions` 请求。

![#44 控制台配置公网明文 HTTP 模型服务](images/44-01-console-public-http-gpqa.png)

![#44 环境检查通过](images/44-02-preflight.png)

![#44 GPQA 任务完成 2/2](images/44-04-task-result.png)

![#44 测评报告有效](images/44-05-report.png)

结论：**通过**。公网明文 HTTP endpoint 不再被误拦截，任务与报告正常完成。

## 3. Issue #45：native prediction 超过 12MB 预算

### 修复点

`_collect_native_files()` 仅捕获 `ValueError("Native prediction evidence exceeds budget")` 并返回空 native 文件列表；其他异常继续抛出。保留 adaptor 生成的受限 `unified_result.json`，不修改 `native_predictions.py` 的 12MB 上限。

### 浏览器验证过程

1. 在控制台选择 `mock-model` 与 MMMU-Pro 数据集，配置 mock 模型返回大内容，使 AISBench native 预测文件超过 12MB。
2. 选择 MMMU-Pro 全量 2 样本，执行配置 `snapshot:b8109901-53fa-41cb-8b8a-3fa1b1eba3fa`，样本范围 `8ef15074-f7f1-41f2-850d-2bb07e11eca6`。
3. 环境检查通过后提交测评，等待任务结束并查看报告。

### 结果与证据

- 任务 ID：`72c9f4ae-2233-4546-b2da-e9a237a17c61`
- 报告 ID：`f8a2bf5f-f9ec-4e60-8f00-60c074a9558f`
- 任务状态：`completed`，样本进度 `2 / 2 · 100%`，执行成功 2，执行异常 0，准确率 `50.00%`，报告有效性“所选清单完整”。
- 服务器 B 输出文件实测：

```text
-rw------- 1 yanhe yanhe 13201359 ... predictions/e512e4b1-e8e3-4e19-92da-706297ecafc9/mmmu_pro.jsonl
-rw------- 1 yanhe yanhe 13202387 ... results/e512e4b1-e8e3-4e19-92da-706297ecafc9/mmmu_pro.json
26550714 /data/autoeval/outputs/72c9f4ae-2233-4546-b2da-e9a237a17c61/c790e48b-fd41-4e54-aa30-efa294a015b6/20261227_033547
```

- 12MB 预算为 `12 * 1024 * 1024 = 12,582,912 bytes`；两个 native 文件分别为 13,201,359 bytes 与 13,202,387 bytes，输出目录总计 26,550,714 bytes，均超过预算。
- 任务未出现 `controlled_job_failed`，报告页面正常展示 MMMU-Pro 50.00%（2/2）。

![#45 控制台配置 MMMU-Pro 大 native 输出](images/45-01-console-mmmu-large-native.png)

![#45 环境检查通过](images/45-02-preflight.png)

![#45 MMMU-Pro 任务完成 2/2](images/45-04-task-result.png)

![#45 MMMU-Pro 报告 50%](images/45-05-report-mmmu-large-native.png)

结论：**通过**。native prediction 超过 12MB 时平台不再失败，任务成功完成并生成有效报告。

## 4. Issue #46：ToolDispatch 工具注册表与 Pier follow-up 报告

### 修复点

- `ToolDispatch` 增加 `unified_tool`，`TOOLS` 集中维护工具映射：`llm_accuracy` / `harbor_agent -> ais_bench`，`pier_agent -> pier`，`peir` / `llm_perf` / `agentx -> None`。
- 新增 `_subcommand_for()`、`tool_for()`、`unified_tool_for()`。
- `follow_up_reports.py` 与 `unified_outputs.parse_output()` 改用注册表判断 unified 输出契约与工具名，`agent_case = dispatch.uses_trials`。

### 浏览器验证过程

1. 打开已有 Pier 完成任务 `703aec9b-301a-45b7-922e-1104c02f86c1`（DeepSWE Lite，1 个样本 `abs-module-cache-flags`，原报告 `0cf6fb82-4dc2-437d-be4a-3ec687b58fc1`，版本 1，状态完成）。
2. 在样本行点击“重试此 Case”并确认“确认重试此 Case”，创建 round 2（状态 `queued`）。
3. 为避免等待完整 Pier 样本执行（原任务耗时约 14 分钟），在浏览器点击“取消测评”，触发本轮收尾与 follow-up 报告构建。
4. 等待任务终态后打开任务详情与报告页面。

### 结果与证据

- 任务状态：`cancelled`，轮次 2。
- 数据库报告记录：

```text
0cf6fb82-4dc2-437d-be4a-3ec687b58fc1 | v1 | round 1 | complete  | DeepSWE succeeded
6ea537fb-c324-4ca1-85bc-3926d44a12df | v2 | round 2 | partial   | DeepSWE cancelled, blocked=["abs-module-cache-flags"]
```

- follow-up 报告成功构建、持久化为版本 2 并成为当前报告，页面正常渲染“部分有效 / DeepSWE 0/1”，未出现 `Unsupported unified output contract` 或 500 错误。
- 页面保留历史成功尝试 `abs-module-cache-flags 第 1 次 执行成功 1.00`。

![#46 Pier 任务重试前](images/46-01-pier-run-before-retry.png)

![#46 Pier 重试轮次运行中](images/46-03-pier-retry-running.png)

![#46 Pier follow-up 报告已生成](images/46-04-pier-followup-report-ready.png)

![#46 Pier follow-up 报告页面](images/46-05-report-pier-followup.png)

结论：**通过**。`pier_agent` 的 follow-up 报告能够正常构建和展示。

## 5. Issue #47：部分 Case 重试清除历史 blocked 结论

### 修复点

`resume_finish.finish_round()` 在 `case_retry` / `job_retry` 分支中，对上一版报告继承的 selected 样本里证据记录全部为 `succeeded` 的未触碰样本加入 `reusable`（支持 `section_key` 的 `#repeat_index` 解析）；`execution_projection()` 据此清除上一版历史 blocked 状态，随后再叠加本轮重试样本结果。

### 确定性复现方式

为稳定复现“上一版报告 blocked 中包含已成功且本轮未触碰样本”的历史状态，在 run `9587771b-7e32-4252-be7e-163cd1c2cbc4` 上通过数据库将当前报告 `e4d30550-7581-4be2-b938-0e36e0f95242` 的 `execution_outcome` 置为 `task=failed`、`GPQA.blocked=["gpqa_diamond:1"]`，并将 run 状态置为 `failed`。该 run 的两条 Case 证据记录均为 `succeeded`，报告对象本身保持完整以通过报告证据校验。随后所有重试操作均在浏览器中执行，并真实派发 round 3 作业。

### 浏览器验证过程

1. 打开任务 `9587771b`，确认页面显示“执行失败”，GPQA 显示“执行失败 · 缺少作业成功或完整尝试组的归档记录”，样本列表中存在 `gpqa_diamond:1` 成功记录与 `gpqa_diamond:0` 历史成功记录。
2. 确认 mock 模型恢复正常响应后，在 `gpqa_diamond:0` 行点击“重试此 Case”，在确认弹窗点击“确认重试此 Case”。
3. 等待 round 3 真实执行结束，刷新任务详情并打开新报告。

### 结果与证据

- 重试前：run 状态 `failed`，`execution_outcome` 中 `GPQA.blocked=["gpqa_diamond:1"]`，页面显示“执行失败”。
- 重试后：任务状态 `completed`，`execution_outcome` 为 `task=completed`、`expected_cases=2`、`case_error_count=0`，`GPQA.blocked=[]`、`diagnostic=null`。
- 新报告：`91d25e42-c717-48ac-946a-65289b2d2a3f`，版本 3，`validity=complete`。
- 页面显示“已完成”，样本进度 `2 / 2 · 100%`，`gpqa_diamond:0` 新增第 3 次成功尝试，`gpqa_diamond:1` 保持第 1 次成功且不再处于 blocked 状态。
- 数据库报告版本变化：

```text
v1 | round 1 | complete | completed
v2 | round 2 | complete | failed, blocked=["gpqa_diamond:1"]  （验证前构造的历史异常结论）
v3 | round 3 | complete | completed, blocked=[]
```

![#47 重试前历史失败/blocked 状态](images/47-01-history-failed-blocked.png)

![#47 浏览器触发单 Case 重试](images/47-02-retry-dispatched.png)

![#47 重试后任务完成且 blocked 清除](images/47-03-task-after-retry-completed.png)

![#47 重试后新报告有效](images/47-05-report-after-retry.png)

结论：**通过**。部分 Case 重试后，上一版报告中未触碰且已成功的样本不再残留 blocked，任务与报告结论恢复正确。

## 6. 证据文件

所有证据位于本报告同级目录：

- 报告：[report.md](report.md)、[report.html](report.html)
- 截图：`images/44-*.png`、`images/45-*.png`、`images/46-*.png`、`images/47-*.png`
- 任务接口快照：`run44_api.json`、`run45_api.json`、`run46_before.json`、`run46_after.json`、`run47_before.json`、`run47_after.json`
- 页面文本快照：`run46_before_page.txt`、`run46_after_page.txt`、`run47_before_page.txt`、`run47_after_page.txt`、`report45_page.txt`、`report46_page.txt`、`report47_page.txt`
- 服务器文件证据：`evidence45_server_b_files.txt`
- mock 请求日志摘录：`evidence_mock_requests_tail.txt`

## 7. 说明与限制

- 本次 E2E 使用真实平台服务、真实 PostgreSQL、真实容器执行、真实 AISBench adaptor 与真实归档路径；模型服务使用可控 mock，以稳定构造大响应和成功/失败状态，因此 GPQA 准确率为 0%、MMMU-Pro 准确率为 50% 属于 mock 回复导致，不是平台缺陷。
- #46 的 Pier 重试轮次在派发后通过浏览器主动取消，以快速触发 follow-up 报告构建路径；验证重点是 `pier_agent` 契约映射与报告生成，不等待完整 Pier 样本执行结束。
- #47 的历史 blocked 结论通过数据库种子构造，用于确定性复现旧逻辑的残留 blocked 场景；浏览器重试、round 3 调度、真实模型请求、归档与报告发布均为真实执行。
- PR #48 的本地静态检查与单元测试此前已通过：`ruff check .` 通过，`pytest -q -rs` 为 377 passed / 54 skipped；PR CI 前端与后端检查通过。
- 检视意见修复后（提交 `6f349ba`）：`ruff check .` 通过，`pytest -q -rs` 为 **383 passed / 54 skipped**（新增 6 个回归用例）；已重新部署测试服务器并完成下方第 8 节的真实验证。

## 8. 检视意见处理与刷新验证（2026-12-28，提交 `6f349ba`）

### 8.1 检视意见处理结果

| 检视意见 | 处理 | 说明 |
| --- | --- | --- |
| `resume_finish.py`：仅 `all(succeeded)` 不能证明尝试组完整 | 已修复 | 抽出 `retry_reusable()`，同时校验 `terminal_attempt_group(refs, expected_attempts)` 与全部记录成功；新增“缺少一次尝试”和“原生编号 1/3”仍保持 blocked 的回归测试 |
| `outcome_backfill.rebuild_through()` 未使用新的重试复用判定 | 已修复 | 在线收尾与历史回放共用 `retry_reusable()`；回放按轮次维护继承的 selected 尝试组，只纳入当轮 shard 记录，避免混入后续轮次证据；新增在线收尾与历史重建结论一致的回归测试 |
| `follow_up_reports.py` 直接索引 `config["subcommand"]` 导致旧快照 KeyError | 已修复 | 新增 `unified_contract_for(task)` 一次解析有效 subcommand 与 unified tool；旧快照 DeepSWE/GPQA 分别写入 `harbor_agent` / `llm_accuracy` 和 `ais_bench`；新增旧快照实际构建报告测试 |
| `scored_summary()` 多 trial 聚合仍硬编码工具名 | 已修复 | 计分层改为读取 `TOOLS` 注册表的 `uses_trials` 能力（缺少 subcommand 的旧快照保持原兼容行为）；新增 `future_agent`（`uses_trials=True`）两次得分 0/1 聚合为 50% 且报告 complete 的测试 |

### 8.2 修复后真实服务刷新验证

已将提交 `6f349ba` 的后端重新部署到测试服务器 `/home/yanhe/autoeval-taskplan-test`，重建服务后 `/health/ready` 正常，重新执行浏览器端到端验证。

| Issue | 刷新验证结果 | 任务 / 报告 | 截图 |
| --- | --- | --- | --- |
| #44 | 公网明文 HTTP 模型服务预检 `1/1 通过`；GPQA 完成 2/2，报告有效，无 Plain HTTP 拦截 | 任务 `e856b15a-6657-46a3-b8cd-b1a7a0764b4d`；报告 `7ff6cff9-c406-4e0e-8e1f-f7105e1abf4c` | `images/rev-44-*.png` |
| #45 | MMMU-Pro 完成 2/2、准确率 50%；native 文件 `mmmu_pro.jsonl` 13,201,359 bytes、`mmmu_pro.json` 13,202,387 bytes，输出目录 26,827,030 bytes 超过 12MB 预算；无 `controlled_job_failed` | 任务 `8fb8b1ca-9134-4460-aaf3-586b257a60b7`；报告 `0142cf30-afa1-4654-be56-e1a9204fe324` | `images/rev-45-*.png` |
| #46 | Pier 任务再次重试并取消触发 follow-up 报告：成功生成 round 3 报告并渲染“部分有效 / DeepSWE 0/1”，未出现 `Unsupported unified output contract` | 任务 `703aec9b-301a-45b7-922e-1104c02f86c1`；报告 v3 `ef90c70e-b13c-43f9-b4cb-9bcb60ef7878` | `images/rev-46-*.png` |
| #47 | 构造历史失败/blocked 状态后在浏览器重试 `gpqa_diamond:0`（round 4）：任务由失败变为已完成，`GPQA.blocked=[]`，新报告有效；`rebuild_through()` 对 4 个历史版本回放结果均为 completed，与在线收尾一致 | 任务 `9587771b-7e32-4252-be7e-163cd1c2cbc4`；报告 v4 `746cfcfd-b691-421d-abc0-823750f73fb4` | `images/rev-47-*.png` |

新增/刷新证据文件：`run44_rev_api.json`、`run45_rev_api.json`、`run46_rev_before.json`、`run46_rev_after.json`、`run47_rev_before.json`、`run47_rev_after.json`、`db_rev_evidence.txt`、`evidence45_rev_server_b_files.txt`、`backfill47_rev.txt`、`report46_rev_page.txt`、`run47_rev_report_page.txt`。

![#44 刷新验证：任务完成 2/2](images/rev-44-04-task-result.png)

![#45 刷新验证：MMMU-Pro 完成 2/2](images/rev-45-04-task-result.png)

![#46 刷新验证：Pier follow-up 报告生成](images/rev-46-05-pier-report.png)

![#47 刷新验证：重试后任务完成](images/rev-47-03-task-after-retry-completed.png)
