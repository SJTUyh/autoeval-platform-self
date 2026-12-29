# Issue #63 / PR #66 真实验证报告：Task Plan 综合优化与检视修复

> 关联 PR：[#66 fix(planning): Task Plan 综合优化：预设总并发、全局并发上限、自动探测进度与估算加速 (#63)](https://github.com/AISBench/autoeval-platform/pull/66)  
> 关联 Issue：[#63](https://github.com/AISBench/autoeval-platform/issues/63) · RFC：[#30](https://github.com/AISBench/autoeval-platform/issues/30)

| 项目 | 内容 |
| --- | --- |
| 验证提交 | `71f6c8b`（已确认包含 `upstream/main` 最新 `4a7400e`；含 `537179a` 首轮实现与 `0f9cb57` 检视修复，分支 `fix/issue-63-taskplan-consolidated`） |
| 验证日期 | 2026-12-29（Asia/Shanghai） |
| 真实平台 | https://179.181.1.2:24443/（已部署 `0f9cb57` 后端/前端，前端版本 1.2.3，资源 `index-CB20DqIR.js` / `index-DsELglxb.css`） |
| 评测节点 | 服务器 B `179.214.5.2`，SSH 资源 `381f33f2-098d-48ee-beb5-b65b4410af13` |
| 锚定容器 | `autoeval-taskplan-planning-anchor`，ID `8b1c19c352acafd5452ee493a2e72abb95a551a16b7d75c38a359ee09a41770a`，镜像 `sha256:c2e8ce405e9721aa5a4e4ec075d6c333ed29ab7f304df8cf98e5582662708eb7` |
| 模型服务 | 平台已登记本地模型服务 `mock-4char-key`（`mock-model`，`http://179.214.5.2:18181/v1`，target `3f9d5190-02f2-474d-b5e8-85139ea245d1`） |
| 部署备份 | `backend.bak.before-issue63-20261229183954`、`dist.bak.before-issue63-20261229183954`、数据库 dump `autoeval-issue63-20261229183954.dump` |
| 归档证据 | `evidence.json` + `images/`（9 张真实页面截图） |

## 一、检视意见处理

| 检视意见 | 处理方式 | 实现与回归 |
| --- | --- | --- |
| #1 `probe.py:123` adaptive 探测未计入请求预算 | **按用户决定仅修正预算登记**：不新增请求拦截/限流，保持 adaptive 实际行为兼容；接口登记覆盖扩档、二分路径与每档整档非流式回退的最坏预算 | `probe_request_budget()` 统一计算固定档位与 adaptive 最坏请求数（`max_concurrency` 可达协议上限 1024）；`routes.probe()` 使用该函数写 `request_budget/max_output_token_budget`；新增单测：`[8] adaptive=True max=32 rpl=2` 最坏注册预算 292（全健康 64 次 + 二分中点 + 回退） |
| #2 `planning_engine.py:492` Harbor/Pier 资源 cap > 总并发时无候选 | **正常修复**：生成 Agent 候选前就把资源 cap 收紧到全局上限 | `optimize()` 将 `resource_caps(max_case_concurrency=min(MAX_CASE_CONCURRENCY, capacity.max_case_concurrency))`；保留多任务 `in_flight` 合计检查；新增 Pier 资源 cap≈32、总并发 8 的推荐成功回归 |
| #3 `TaskPlanning.tsx:401` 手动估算/提交未受总并发限制 | **按用户决定拒绝**：保持手动参数仅作估算参考，提交沿用现有执行语义，不新增手动校验阻断或执行端限流，避免引入新约束破坏兼容性 | 未改动手动估算/提交路径；在 PR 行内回复说明设计边界 |
| #4 `planning_worker.py:557` 本地计算 running 中断后误走远端 JobRef | **正常修复**：进入 running 时原子记录本地执行标识；重新领取本地计划先检查取消，幂等重算；仅旧版远端计划走 JobRef 查证 | 本地计划 `set_job(state="running", result={"execution_mode":"local"})`；`local_plan` 判断 `previous=="pending"` 或 `execution_mode=="local"`；running 本地取消直接 cancelled；新增 2 个重启恢复/取消回归，断言不调用远端 `status()` |
| #5 `TaskPlanning.tsx:680` 自动探测失败后编辑总并发会再次触发付费探测 | **正常修复**：授权绑定点击环境检查时的总并发值，启动探测后消费授权；修改总并发只失效旧结果，不自动重发 | `autoProbeGrantRef` 记录 `totalConcurrency`；`startAutoProbe` 校验并置空授权；新增浏览器回归：失败后改总并发 8→16 仍只有 1 次 `/planning/probes` |

## 二、自动化与本地验证（提交 `0f9cb57`）

| 项目 | 命令 | 结果 |
| --- | --- | --- |
| 后端静态检查 | `cd backend && uv run ruff check .` | 通过 |
| 后端全量测试 | `cd backend && uv run pytest -q` | **701 passed, 71 skipped** |
| 规划专项 | `cd backend && uv run pytest -q tests/planning` | **254 passed, 1 skipped** |
| 前端类型检查/构建/边界 | `npm run typecheck`、`npm run build`、`npm run check:boundaries` | 通过（1.2.3） |
| 浏览器回归（模拟接口） | `AE_BROWSER_TEST=1 uv run pytest -q tests/browser_checks` | **40 passed, 2 skipped** |
| CI PR checks | PR #66 Backend / Frontend | 待本轮推送后确认（最终状态见 PR 评论/检查页） |

新增/更新覆盖：

- adaptive 预算登记：固定档位保持原公式；adaptive 按 2 的幂桩位 + 所有二分路径 + 整档回退计算最坏预算；不改变 `run_probe` 实际执行与兼容性。
- Agent 总并发候选：Pier/Harbor 任务资源上限大于 `total_concurrency` 时，候选生成使用收紧后的 cap，不再无可行方案报错。
- 本地计划重启恢复：`execution_mode=local` 持久化、重领本地重算、取消跳过计算与远端、旧远端计划仍走 JobRef。
- 自动探测授权：绑定点击时总并发并消费；失败后编辑总并发不触发新探测。
- 既有关键覆盖：总并发全局上限与 repeat 展开、30,000 模拟预算、`PlanInput`/`ProbeInput` 校验、adaptive 探测与进度、runtime 代理绕过与进度回调、Worker 本地计算、AISBench `--shm-size`、前端总并发/ProbeProgress。

## 三、真实平台验证结果（部署 `0f9cb57`）

### 3.1 部署与代码路径核对

- `alembic upgrade head` 通过；compose 服务全部启动；`http://127.0.0.1:8000/health/ready` 返回 `database/temporal/storage = ready`。
- `planning-containers.json` 宿主机、api、planning 三处 sha256 一致（`14b9d0b0134987785265bb0b0a8dee8695acfb921bad80fc1d465e7759a5e7d4`）；API 容器 `autoeval_planner.__version__=0.1.0`。
- 合并 `upstream/main` `4a7400e`（PR #65）：`planning_transport.py` 的 `/dev/shm` 实现以主分支版本为准（额外捕获 `TimeoutError`），`planning_runtime.py` 补充 `environment_memory_unavailable` 阻塞说明；合并后后端全量 `701 passed, 71 skipped`，规划专项 `254 passed, 1 skipped`。
- 容器内代码核对（`/pr11/src`）：
  - `planning_runtime.py:1934`：`build_opener(NoRedirect(), urllib.request.ProxyHandler({}))`
  - `planning_transport.py:878/959`：`_aisbench_shm_size` 与 `--shm-size`
  - `planning_worker.py:244/555/566/1011`：`execution_mode=="local"` 判断/写入、`asyncio.to_thread(calculate, ...)`、`min(settings.poll_seconds, 0.5)`
  - `routes.py:605/611` 与 `probe.py:44`：`probe_request_budget` 预算登记
  - `optimize.py:77`：`min(MAX_CASE_CONCURRENCY, capacity.max_case_concurrency)`
- 网关已加载新资源 `index-CB20DqIR.js` / `index-DsELglxb.css`。

### 3.2 真实浏览器流程 1：已有曲线 + 总并发校验 + MMMU-Pro repeat=3

配置：MMMU-Pro 全量 2 样本清单 `8ef15074-f7f1-41f2-850d-2bb07e11eca6` × repeat=3；已有曲线 `1dbca3ce-42d2-4443-a814-864979571117`（健康上限 64）；预设总并发 3。

| 检查项 | 真实结果 |
| --- | --- |
| 总并发默认/校验 | 默认 `8`；填 `0` 显示「总并发数须为 1 至 1024 的整数。」并禁用环境检查 |
| 自动规划载荷 | `total_concurrency=3`、`recommend=true`、`repeat_count=3`、`manifest_id=8ef15074…` |
| 预检与页面 | 预检 `1/1 通过`；自动应用最优 task plan：作业并行 1、MMMU-Pro 样本并发 2（总在途 2 ≤ 3）；无告警、未发探测、未提交测评 |
| 服务端真实计划作业 | `0fd33321-bac4-4c1e-a17a-6739d56d7198` completed；报告 `dataset_concurrency=1`、`case_concurrency={"MMMU_Pro":2,"repeat_1_1":2,"repeat_1_2":2,"repeat_1_3":2}` |
| 页面耗时 | 点击到自动应用 34.99s，其中包含新完成的环境预检约 31s；计划计算在预检完成后约 1s 内完成 |

截图：`images/01-total-concurrency-validation.png`、`02-flow1-config-mmmu-repeat3-total3.png`、`03-flow1-auto-plan-applied.png`、`04-flow1-summary-applied.png`

### 3.3 真实浏览器流程 2：无曲线自动探测（预设总并发 2）+ 自动规划

配置：MMMU-Pro 全量 2 样本×3；未选吞吐曲线；预设总并发 2。

| 检查项 | 真实结果 |
| --- | --- |
| 自动探测请求 | `{"concurrency":[2],"adaptive":false,"prompt_tokens":512,"max_tokens":512,...}` |
| ProbeProgress | 点击后任务摘要立即出现 pending 卡片；完成后展开高级设置显示「探测完成 · 已完成 1/1 档」 |
| 探测作业 | `4b29e53a-f8bf-4da7-adb6-f815a58b965a` completed；结果 `throughput_profile_id=5c8032ca-8673-445a-be58-eef015d035c3`、`progress={"stage":"archiving","total_levels":1,"completed_levels":1,"current_concurrency":null}`；新曲线仅含档位 `[2]` |
| 自动规划 | 载荷 `total_concurrency=2`；作业 `a686434f-2247-463e-b3cf-6e635c791609` completed，服务端耗时 **0.266s**；应用作业并行 1、样本并发 2（总在途 2 ≤ 2）；页面提示「自动吞吐探测完成」，无告警、未提交测评 |

截图：`images/05-flow2-config-no-curve-total2.png`、`06-flow2-auto-probe-summary-progress.png`、`07-flow2-auto-probe-plan-applied.png`、`08-flow2-summary-applied.png`、`09-flow2-probe-progress-card.png`

### 3.4 直连规划 API：总并发对比与延迟（真实服务器计算）

复用有效预检快照（MMMU 1730 预检 `d012282f-8c23-4f4b-83ee-3dbce301f877`，服务器 B 仅挂载 smoke 2 样本数据，因此 `execution_ready=false`、`planner_ready=true`，规划计算真实执行）：

**MMMU 全量 1730 样本×repeat=3（Issue #63 样例，曲线健康上限 64）：**

| total_concurrency | 服务端耗时 (created→updated) | dataset_concurrency | 每任务并发 | 最大在途 | simulation.runs | plan 作业 |
| --- | --- | --- | --- | --- | --- | --- |
| 未传（无上限） | 1.746s | 3 | 64 / 64 / 64 | **192** | 5 | `1b1a317d-7700-4351-a3be-2231c2b87309` |
| 64 | 1.172s | 1 | 64 / 64 / 64 | **64** | 5 | `bf59d96f-608c-47ed-8d82-b765d91bd26f` |
| 2 | 1.483s | 1 | 2 / 2 / 2 | **2** | 5 | `6dfd257b-e0f4-4204-9e18-342768dbc4a0` |

**MMMU 全量 2 样本×repeat=3（页面可完整预检通过输入）：**

| total_concurrency | 服务端耗时 | dataset_concurrency | 每任务并发 | 最大在途 | plan 作业 |
| --- | --- | --- | --- | --- | --- |
| 未传（无上限） | 0.502s | 3 | 2 / 2 / 2 | **6** | `4ced4819-cca5-4455-b411-2540f5d57472` |
| 4 | 0.559s | 2 | 2 / 2 / 2 | **4** | `dd844a46-684c-4e62-b744-03e362bab796` |
| 2 | 0.329s | 1 | 2 / 2 / 2 | **2** | `c19f28ce-3bc2-405c-b8c5-22e189b395fa` |

6 个真实 plan 作业服务端耗时 **0.329–1.746s，均 <5s**；流程 2 真实自动计划作业 **0.266s**；1730×3 的 `simulation.runs` 自动降为 5。

### 3.5 AISBench `/dev/shm` 与代理绕过

- 服务器 B `MemTotal=506523324416`，按 1/8 设置 `--shm-size=63315415552` 字节（约 58.97 GiB，容量上限非预留）；真实 AISBench 预检容器创建路径通过。
- 容器内 `planning_runtime.py:1934` 已部署 `ProxyHandler({})`；真实私网 endpoint `http://179.214.5.2:18181/v1` 自动探测成功，未产生外部付费模型调用；评测容器既有 `NO_PROXY` 逻辑未改动。

## 四、真实页面截图（关键步骤）

| 截图 | 说明 |
| --- | --- |
| ![总并发校验](images/01-total-concurrency-validation.png) | 总并发数输入 0 时校验拦截并禁用环境检查 |
| ![流程1配置](images/02-flow1-config-mmmu-repeat3-total3.png) | MMMU-Pro repeat=3、已有曲线、预设总并发 3 |
| ![流程1自动应用](images/03-flow1-auto-plan-applied.png) | 自动应用 task plan，作业并行 1、样本并行 2、总在途 2≤3 |
| ![流程1摘要](images/04-flow1-summary-applied.png) | 任务摘要与自动应用方案（1/1 通过） |
| ![流程2配置](images/05-flow2-config-no-curve-total2.png) | 无曲线，预设总并发 2，MMMU-Pro repeat=3 |
| ![流程2探测进度](images/06-flow2-auto-probe-summary-progress.png) | 自动探测中任务摘要显示 ProbeProgress 卡片 |
| ![流程2自动应用](images/07-flow2-auto-probe-plan-applied.png) | 探测成功、自动选新曲线并应用 total_concurrency=2 方案 |
| ![流程2摘要](images/08-flow2-summary-applied.png) | 自动探测与自动规划后的任务摘要 |
| ![流程2探测完成卡片](images/09-flow2-probe-progress-card.png) | 展开高级设置查看 ProbeProgress 完成态 1/1 档 |

## 五、限制与未覆盖

- 真实平台未点击「提交测评」，未执行完整 AISBench 任务；`--shm-size` 由真实 AISBench 预检容器创建路径 + 容器创建单测覆盖，未在完整 877 MiB MMMU 共享内存数据集上运行推理。
- 服务器 B 仅挂载 MMMU/GPQA smoke 2 样本数据；MMMU 1730 样本清单真实预检为 `execution_ready=false`（`dataset_mount_content_mismatch`）、`planner_ready=true`，因此 1730 样例通过真实 API 在 `planner_ready` 快照下验证规划计算；页面自动回填流程使用 2 样本清单完整预检通过验证。
- 真实探测使用服务器 B 本地 mock 模型服务，无外部付费模型调用；mock 探测完成过快（archiving 0.01s），真实页面捕获 pending 与完成态卡片；带 `current_concurrency` 的中间进度消息由本地模拟接口浏览器回归覆盖，真实结果中 `progress` 字段齐全。
- 检视意见 #1 按用户决定仅修正 adaptive 最坏预算登记，不新增请求拦截；#3 按用户决定拒绝新增手动校验/执行端限流，保持现有手动提交兼容语义。
- 后端 71 skipped、浏览器 2 skipped 为需要显式基础设施/环境条件的用例，不计为通过。
