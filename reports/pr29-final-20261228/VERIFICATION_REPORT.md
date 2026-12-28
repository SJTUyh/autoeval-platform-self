# PR #29 最终验证报告：Task Planner 第二轮检视意见修复与 main 合并

> 关联 PR：[#29 feat(planning): 迁入内置 Task Planner 并接入环境检查自动寻优](https://github.com/AISBench/autoeval-platform/pull/29)

| 项目 | 内容 |
| --- | --- |
| PR | #29（`feat/autoeval-task-planner` → `main`） |
| 验证提交 | `ce04478`（基于 `07437d9` 第二轮检视修复、`d8cb5da` 健康档位修正、`27d8b30` 合并 main `79b209f`、`f23c8e7/ce04478` 0062 合并迁移） |
| 验证日期 | 2026-12-28（Asia/Shanghai） |
| 真实平台 | https://179.181.1.2:24443/（已部署 `ce04478` 后端/前端） |
| 本地报告 | `reports/pr29-final-20261228/`（`report.html`、`evidence.json`、17 张截图） |

## 一、验证结论

- **后端**：`uv run ruff check .` 通过；本地全量 `uv run pytest -q` **605 passed, 67 skipped**；规划与重复执行 `tests/planning` + `test_repeat_planning.py` **239 passed, 1 skipped**。
- **前端**：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 通过（版本 1.2.2）；`AE_BROWSER_TEST=1` 浏览器回归 **34 passed, 2 skipped**。
- **CI PR checks**：最新提交 `ce04478` 的 **Backend (Ruff and pytest)**（含 PostgreSQL 迁移至 `0062_merge_asset_report_heads`）与 **Frontend (boundaries and build)** 均 **success**。
- **PR 检视意见**：本轮 12 条未解行内意见中 11 条有效问题已修复并补充回归；1 条（自动探测前增加预算确认/仅预检）按设计意图拒绝新增确认约束，同时修复“清空曲线误触发探测”缺陷。
- **main 合并**：合并最新 `upstream/main` `79b209f`（含 PR #42/#50）无冲突；main 上两个 `0061` 迁移 head 通过新增 `0062_merge_asset_report_heads` 恢复单一 head（`alembic heads` 唯一，CI 迁移通过）。
- **真实平台**：部署 `ce04478` 后端/前端到服务器 A，5 个端到端场景全部通过，17 张截图；本轮 7 个规划/探测作业均在服务器 B 锚定容器执行。

## 二、检视意见处理

| 检视意见 | 处理结果 |
| --- | --- |
| 自动探测费用确认（TaskPlanning.tsx:804）：清空曲线也会触发探测，建议增加预算确认/仅预检 | 按设计意图（点击环境检查且未选曲线时自动探测一次，不额外确认；手动探测保留预算确认）**拒绝**新增确认/仅预检开关；修复清空/切换曲线误触发：探测授权绑定显式检查代次与曲线版本，清空/切换曲线不再触发；新增浏览器回归。 |
| clearAutoPlan 保留 autoPlanIntentRef，失败后重查复用旧幂等键 | 修复：clearAutoPlan 重置幂等键并按检查代次/预检 ID 生成新键；响应校验 attemptId；新增“首次失败后原样重查成功且两次 key 不同”浏览器回归。 |
| 迟到探测结果覆盖用户已选曲线（TaskPlanning.tsx:438） | 修复：记录探测所属检查代次与曲线选择版本，仅检查有效且用户未另选/导入曲线时自动选用；新增延迟返回 A 保留 B 与 B 方案回归。 |
| planning_worker.py:352 已提交/未知作业取消未走远端查证 | 修复：仅 pending 本地取消；running/unresolved 按原 JobRef 调 adapter.cancel/status 核实，无法确认保留 unresolved；新增两状态回归。 |
| planning_worker.py:380 预检在两次查询间完成被误判失败 | 修复：无活跃预检时重读匹配快照，并按完成作业 resource_snapshot_id 核实快照；新增回归。 |
| routes.py:851 开启归一化开关后 plan→apply→runs 返回 409 | 修复：create_run 比较复用 planning_idempotency_payload 忽略内部归一化字段；新增开关开启成功与真实输入变化仍 409 回归。 |
| capabilities.py:98 Pier 资源画像与执行 demand_for 不一致（P2） | 修复：ResourceDefaults/资源画像传递 disk_gb_per_case，Pier 对齐 0.5/256 基础 + 0.75 核/2048 MiB/4 GiB/网段，Harbor 补齐 20 GiB 磁盘默认值；更新 16 组黄金报告；新增推荐并发通过 fits 回归。 |
| TaskPlanning.tsx:756 多节点方案未按任务所属节点约束（P3） | 修复：Planner 支持按 task_resources 每节点容量分别约束候选并在返回前校验推荐方案（超限时 conditional 并提示保留原值）；apply_plan 同步按 resource_for_task 校验；新增多节点回归。 |
| simulate.py:261 基础资源占满后仿真死锁 | 修复：整作业启动要求基础资源 + 至少一个 case 可容纳，否则推迟启动；无活跃任务仍不可行时报错，optimize 跳过不可行候选；新增 2.5 核场景串行方案回归。 |
| probe.py:177 健康档位未使用，高错误率档位仍被推荐 | 修复（`d8cb5da`）：区分最高测试档与 healthy_max_concurrency（先排除高错误率档位，再在健康档位内取接近峰值吞吐的最高并发）；优化按健康上限推荐并告警异常档位；无健康档位时 conditional 并提示保留原值；新增回归。 |
| throughput.py:186 prefill 速率 roundtrip 丢失 | 修复：探测 prefill 写入档位，from_dict 兼容旧曲线 derived.peak_prefill_tps，scaled(1) 等价；新增真实探测数据结构往返与旧曲线恢复回归。 |
| adapters.py:124 Pier 自定义 task_id 无法命中规范历史 | 修复：原始与归一化路径同时登记解析别名与规范数据集别名；新增自定义 task_id + 部分历史回归。 |
| 合并 main 79b209f 后两个 0061 迁移 head | 修复（`f23c8e7/ce04478`）：新增 `0062_merge_asset_report_heads` 合并迁移（revision 适配 varchar(32)），`alembic heads` 单一且 CI 迁移通过。 |

## 三、自动化验证

| 层级 | 命令 | 结果 |
| --- | --- | --- |
| 后端静态检查 | `cd backend && uv run ruff check .` | 通过 |
| 后端全量测试 | `cd backend && uv run pytest -q` | **605 passed, 67 skipped** |
| 规划与重复执行 | `cd backend && uv run pytest -q tests/planning tests/evaluation/test_repeat_planning.py` | **239 passed, 1 skipped** |
| 前端类型检查/边界/构建 | `npm run typecheck`、`check:boundaries`、`build` | 通过（1.2.2） |
| 浏览器回归 | `AE_BROWSER_TEST=1 AE_BROWSER_URL=http://127.0.0.1:5180 AE_CHROME_PATH=... uv run pytest -q tests/browser_checks -rs` | **34 passed, 2 skipped** |
| CI PR checks | 最新提交 `ce04478` Backend + Frontend | **success / success** |

新增/扩展回归：`test_planning_worker_plan.py`（取消查证/预检竞态）、`test_normalized_planning_input.py`（归一化 plan→apply→runs）、`test_auto_plan_flow.py`（Pier/多节点资源约束、健康档位、自定义 task_id）、`test_throughput.py`/`test_probe.py`/`test_optimize.py`/`test_simulate.py`（prefill、健康档位、死锁）、`test_auto_task_plan.py`（清空曲线不探测、重查新 key、迟到探测保护）。

## 四、真实平台验证

部署 `ce04478` 到 `179.181.1.2:24443`（备份 `backend.bak.before-pr29-reviewfix-20261228171235`、`dist.bak.before-pr29-reviewfix-20261228171235` 与数据库 dump `autoeval-pr29-reviewfix-20261228171235.dump`），`/health/ready` 正常，容器内 `/pr11/src/autoeval_planner` 可导入。服务器 A 数据库在确认两个 0061 schema 列已存在后 stamp 至 `0062_merge_asset_report_heads`，随后 `alembic upgrade head` 干净通过。

端到端场景（真实浏览器 + 真实预检 + 真实 DeepSeek 探测）：

1. **已有曲线 + DeepSWE×3**：环境检查通过，自动应用最优 task plan（3 个作业、作业并行 2、样本并发 64，第 1–3 次全部显示）；预检 `d3337b9a-88ac-4514-a2ff-2e5a79eafd36` completed，计划 `a2562f49-460e-4111-a661-e3706a44f8c1` completed。
2. **修改测评次数 3→1 复用预检重算**：预检请求不增加，自动重算 1 个作业（计划 `708c8ad9-9b71-407f-9550-4104e048b098` completed）；手动修改样本并发标记「已手动调整」且不覆盖。
3. **手动重新估算 / 获取优化建议**：重新估算返回「4小时 22分 21秒」（计划 `01b40a31-49a9-490e-9d53-0aab8318b717` completed，`recommend=false`）；获取优化建议显示「优化建议（尚未采纳）」（计划 `82904ea7-ef2b-46f5-85e1-a6d375f2d9e8` completed，`recommend=true`）。
4. **无曲线自动探测成功**：自动发起探测并选用新曲线 `49126d98-8cbd-45d2-b3e0-1d1686327cb3`（探测 `f63961a7-c124-48d0-97f0-a0605ebb8f1f` completed），自动应用 1 个作业最优方案（计划 `3e6440ed-45d5-4a42-82d7-1d538bf70f2f` completed）；预检 `cc3d1e09-eaea-4b10-acee-1a867a39ffd0` completed。
5. **无曲线自动探测失败提醒**：旧模型服务 HTTP 402 触发探测失败（`93c7328f-2803-4a8a-9645-e8f0c437e509` failed，`remote_probe_failed`），页面 `role="alert"` 提示且不发起计划/不自动提交；预检 `02b86ced-71a9-49cc-a6b2-3981c6f9ee8e` completed，「提交测评」保持可用。

7 个规划/探测作业（`a2562f49`、`708c8ad9`、`01b40a31`、`82904ea7`、`f63961a7`、`3e6440ed`、`93c7328f`）均在服务器 B 锚定容器 `autoeval-taskplan-planning-anchor`（`8b1c19c352ac…`）jobs 目录下。

## 五、验证范围与限制

- 所有端到端场景均未点击「提交测评」，不包含完整测评执行与结果报告生成；提交按钮可用性已在场景 5 校验。
- 端到端使用服务器 B 当前可预检通过的 DeepSWE pier 资产；GPQA/MMMU smoke 资产预检沿用既有环境配置，GPQA/llm_accuracy 与双数据集路径由 239 项规划/黄金等价测试覆盖。
- 自动寻优等待期手动调整保护、清空曲线不探测、失败重查新幂等键、迟到探测保护由模拟浏览器回归覆盖；真实平台场景 2 覆盖应用后的手动调整保护。
- 服务器 A 数据库原处于 `0061_asset_scope_targets` 但 `subtask_reviews` 列已由其它部署写入；已核实两个 0061 schema 后 stamp 至 `0062_merge_asset_report_heads` 并验证 upgrade head 无操作通过。
