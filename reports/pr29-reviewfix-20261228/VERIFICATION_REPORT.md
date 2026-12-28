# PR #29 验证报告：Task Planner 检视意见修复与同步 main

> 关联 PR：[#29 feat(planning): 迁入内置 Task Planner 并接入环境检查自动寻优](https://github.com/AISBench/autoeval-platform/pull/29)

| 项目 | 内容 |
| --- | --- |
| PR | #29（`feat/autoeval-task-planner` → `main`） |
| 验证提交 | `2d15d54` 修复本轮 5 条检视意见；`b362344` 合并上游 main `6d2573f` |
| 验证日期 | 2026-12-28（Asia/Shanghai） |
| 真实平台 | https://179.181.1.2:24443/（已部署 `2d15d54` 后端/前端） |
| 本地报告 | `reports/pr29-reviewfix-20261228/`（`report.html`、`evidence.json`、17 张截图） |

## 一、验证结论

- **后端**：`uv run ruff check .` 通过；本地全量 `uv run pytest -q` **562 passed, 60 skipped**（跳过项为需要隔离 PostgreSQL / SSH / 基础设施环境的专项）；规划相关 `tests/planning` + `test_repeat_planning.py` **224 passed, 1 skipped**；CI PR checks **Backend (Ruff and pytest) success**（含 PostgreSQL `alembic upgrade head` 与全量 pytest，新增 PostgreSQL 回归已实际执行）。
- **前端**：`npm run typecheck`、`npm run check:boundaries`、`npm run build` 全部通过；`AE_BROWSER_TEST=1` 浏览器回归 **31 passed, 2 skipped**（新增“自动寻优等待期间手动调整不被覆盖”用例通过）。
- **PR 检视意见**：本轮 5 条新行内意见（统一结果空 cases、统一结果 token/attempt/duration 校验、Harbor 空数据集 P2、`matching_preflight_jobs` 先 limit 后过滤 P3、等待期手动调整被覆盖 P3）均为有效正确性问题，未偏离设计意图、未引入破坏兼容性的新约束，已全部修复并补充回归；小项 `uv.lock` revision 与同步 main 已处理。上一轮“多模型目录”意见维持按设计意图拒绝，未引入新约束。
- **分支同步**：合并 `AISBench/autoeval-platform` 最新 main `6d2573f`（含 PR #36/#38/#41）无冲突；main 最新迁移为 `0060`（`0061` 属未合入的 PR #42 分支）；`backend/uv.lock` revision 恢复为上游 main 的 `5`，`uv lock --check` 通过。
- **真实平台**：部署后浏览器 5 个端到端场景全部通过，17 张截图；本轮 7 个规划/探测作业均在新锚定规划容器内执行。

## 二、检视意见处理（提交 `2d15d54`）

| 检视意见 | 处理结果 |
| --- | --- |
| `importer.py:461` 统一结果空 cases 仍写入 run/dataset/alias；`importer.py:382` Harbor 空 trial 写入空数据集（P2） | 在 `import_source` 写库前对全部读取路径统一剔除空数据集，全空时抛出带跳过/缺失告警细节的 `LibraryError`，不留下空 run/dataset/alias，也不覆盖已有别名；补充统一结果空/全非法、Harbor 全缺失/损坏及混合数据集回归。 |
| `importer.py:445` 统一结果分支直接 `int()`/`float()`，非法 token/attempt/duration 中断导入或计入异常总量 | 复用 `_parse_token_value` 校验 input/output token（字段缺失按 0，存在但非法计入 skipped）；新增 `_parse_attempt`（缺失按 1，非正整数计入 skipped）与 `_parse_duration`（非法/负数按缺失并单次告警）；补充“两条有效夹一条非法（`N/A`、`-1`、`attempt=0/N/A`）”与非法耗时回归。 |
| `artifacts.py:84` `matching_preflight_jobs` 先 `limit(20)` 再按身份过滤，可能漏掉进行中预检（P3） | 将 `resource_id`/`resource_kind`/`target_id` 下推到 SQL 条件并移除先截断 20 条的限制，仍由 `preflight_matches` 做完整 `selection_identity` 比较；新增 PostgreSQL 回归：同节点同目标存在 25 条更新其它选择预检时仍匹配到较早的进行中作业。 |
| `TaskPlanning.tsx:758` 自动寻优等待期间手动调整被静默覆盖且不标记（P3） | 记录手动编辑版本号，方案返回时若期间发生手动调整则保留当前顺序/作业并行/样本并发，标记「已手动调整」并提示「自动寻优完成前已手动调整参数，已保留当前设置」；新增浏览器回归断言样本并发保持 7、作业并行保持 2。 |
| 小项：`uv.lock` revision 5→3；PR head 落后 main 需同步并复跑回归 | `uv.lock` revision 恢复为 `5`；合并上游 main `6d2573f` 无冲突并复跑全部回归。 |

## 三、自动化验证

| 层级 | 命令 | 结果 |
| --- | --- | --- |
| 后端静态检查 | `cd backend && uv run ruff check .` | 通过 |
| 后端全量测试 | `cd backend && uv run pytest -q` | **562 passed, 60 skipped** |
| 规划与重复执行 | `cd backend && uv run pytest -q tests/planning tests/evaluation/test_repeat_planning.py` | **224 passed, 1 skipped** |
| 前端类型检查 | `cd frontend && npm run typecheck` | 通过 |
| 前端模块边界 | `cd frontend && npm run check:boundaries` | 通过 |
| 前端构建 | `cd frontend && npm run build` | 通过 |
| 浏览器回归 | `AE_BROWSER_TEST=1 AE_BROWSER_URL=http://127.0.0.1:5180 AE_CHROME_PATH=... uv run pytest -q tests/browser_checks -rs` | **31 passed, 2 skipped** |
| CI PR checks | GitHub Actions `PR checks`（Backend Ruff+pytest 含 PostgreSQL；Frontend boundaries+build） | **success / success** |

新增回归：

- `backend/tests/planning/test_library.py`：统一结果非法 token/attempt 跳过并单次告警、非法耗时按缺失处理、统一结果空/全非法不写库、Harbor 全部 trial 缺失/损坏不写库、Harbor 混合数据集过滤空数据集。
- `backend/tests/planning/test_auto_plan_flow.py`：`matching_preflight_jobs` 编译 SQL 不含 `LIMIT` 且包含身份下推条件；PostgreSQL 中 25 条更新其它选择预检存在时仍匹配较早进行中作业。
- `backend/tests/browser_checks/test_auto_task_plan.py`：自动寻优等待期间修改 GPQA 样本并发后，方案返回不覆盖并显示「（已手动调整）」与保留提示。

## 四、真实平台验证

部署 `2d15d54` 到 `179.181.1.2:24443`（备份 `backend.bak.before-pr29-reviewfix-20261228115524`、`dist.bak.before-pr29-reviewfix-20261228115524` 与数据库 dump `autoeval-pr29-reviewfix-20261228115524.dump`），`/health/ready` 正常，容器内 `/pr11/src/autoeval_planner` 可导入。服务器 A 数据库当前 revision 为 `0061_asset_scope_targets`（来自其它部署分支），PR 分支基于 main `6d2573f` 最高迁移为 `0060`，本轮无新增迁移，未执行 alembic。

环境处置：

- 服务器 B 原长期锚定容器在 12/27 被清理；按 `evaluation-bootstrap` 规范重新创建 `autoeval-taskplan-planning-anchor`（`8b1c19c352acafd5...`，镜像 `sha256:c2e8ce405e97...`），验证 Python 3.12.3 / git 2.43.0 / `autoeval_adaptor` 可导入 / `/tmp` 可写；保留既有的 GPQA/MMMU `executors.aisbench` 只读挂载与环境，仅更新 `planning-containers.json` 的 `container_id` 并同步到全部消费容器（配置备份 `planning-containers.json.bak-before-anchor-recreate-20261228`）。
- gateway 放行当前 VPN 出口 IP `1.2.3.224`（原配置备份 `gateway.conf.bak-before-allow-20261228`）并重建 gateway 生效。

端到端场景（真实浏览器 + 真实预检 + 真实 DeepSeek 探测）：

1. **已有曲线 + DeepSWE×3**：环境检查 1/1 通过，自动应用最优 task plan（3 个作业、作业并行 3、样本并发 14，DeepSWE 第 1–3 次全部显示）；预检 `6381a998-b76e-4a34-bd52-40315d0667db` completed，计划 `6ad7be73-c6dc-4aee-be9f-fc1acbca9a1f` completed。
2. **修改测评次数 3→1 复用预检重算**：预检请求不增加，自动重算 1 个作业（计划 `721ea40c-24fe-46f2-a57a-8e92aff79d75` completed）；随后手动修改样本并发为 4 标记「已手动调整」且不覆盖。
3. **手动重新估算 / 获取优化建议**：重新估算返回「4小时 22分 21秒」（计划 `cc12b43e-0fbf-4595-9f5e-d5baa83de45d` completed，`recommend=false`）；获取优化建议显示「优化建议（尚未采纳）」（计划 `b75137a8-a21e-4f5a-ac22-7b0b178616ed` completed，`recommend=true`）。
4. **无曲线自动探测成功**：自动发起探测并选用新曲线 `e37e41e0-16a3-44a9-900a-4f0f5c1c272f`（探测 `25138d8c-c1c4-4654-83f5-dd4aa4a30147` completed），自动应用 1 个作业最优方案（计划 `5129c55f-2a7a-4528-afee-4a223509d51d` completed）；预检 `e8aaf5c8-a51d-4010-bf2a-aef532ff1c8e` completed。
5. **无曲线自动探测失败提醒**：旧模型服务 HTTP 402 触发探测失败（`835d82d6-7a09-434c-a841-8b8549f61f78` failed，`remote_probe_failed`），页面 `role="alert"` 提示且不发起计划/不自动提交；预检 `f525411d-d030-4b5a-8083-cbcee03442ed` completed，「提交测评」保持可用。

7 个规划/探测作业（`6ad7be73`、`721ea40c`、`cc12b43e`、`b75137a8`、`25138d8c`、`5129c55f`、`835d82d6`）均可在服务器 B 新锚定容器 `/tmp/autoeval-planning-runtime/dbf1c89e.../jobs/` 下找到；预检由按数据集隔离的临时容器执行。

## 五、验证范围与限制

- 所有端到端场景均未点击「提交测评」，不包含完整测评执行与结果报告生成；提交按钮可用性已在场景 5 校验。
- 端到端使用服务器 B 当前可预检通过的 DeepSWE pier 资产；GPQA/MMMU smoke 资产预检沿用既有环境配置，GPQA/llm_accuracy 与双数据集路径由 224 项规划/黄金等价测试覆盖。
- 自动寻优等待期间手动调整保护由模拟浏览器回归覆盖（真实平台计划通常数秒返回，难以稳定复现等待窗口）；真实平台场景 2 覆盖应用后的手动调整保护。
- 真实平台部署未执行 `alembic`：服务器 A 数据库 revision `0061_asset_scope_targets` 来自其它部署分支，PR 分支无新增迁移。
