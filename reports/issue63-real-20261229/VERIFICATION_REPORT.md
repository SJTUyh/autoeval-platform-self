# Issue #63 真实验证报告：Task Plan 综合优化

> 关联 PR：[#66 fix(planning): Task Plan 综合优化：预设总并发、全局并发上限、自动探测进度与估算加速 (#63)](https://github.com/AISBench/autoeval-platform/pull/66)  
> 关联 Issue：[#63](https://github.com/AISBench/autoeval-platform/issues/63) · RFC：[#30](https://github.com/AISBench/autoeval-platform/issues/30)

| 项目 | 内容 |
| --- | --- |
| 验证提交 | `537179a`（分支 `fix/issue-63-taskplan-consolidated`，基于 `upstream/main` `7335591`） |
| 验证日期 | 2026-12-29（Asia/Shanghai） |
| 真实平台 | https://179.181.1.2:24443/（已部署 `537179a` 后端/前端，前端版本 1.2.3） |
| 评测节点 | 服务器 B `179.214.5.2`，SSH 资源 `381f33f2-098d-48ee-beb5-b65b4410af13` |
| 锚定容器 | `autoeval-taskplan-planning-anchor`，ID `8b1c19c352acafd5452ee493a2e72abb95a551a16b7d75c38a359ee09a41770a`，镜像 `sha256:c2e8ce405e9721aa5a4e4ec075d6c333ed29ab7f304df8cf98e5582662708eb7` |
| 模型服务 | 平台已登记本地模型服务 `mock-4char-key`（`mock-model`，`http://179.214.5.2:18181/v1`，target `3f9d5190-02f2-474d-b5e8-85139ea245d1`） |
| 归档证据 | `evidence.json` + `images/`（9 张真实页面截图） |

## 一、自动化与本地验证

| 项目 | 命令 | 结果 |
| --- | --- | --- |
| 后端静态检查 | `cd backend && uv run ruff check .` | 通过 |
| 后端全量测试 | `cd backend && uv run pytest -q` | **685 passed, 70 skipped** |
| 规划专项 | `cd backend && uv run pytest -q tests/planning` | **250 passed, 1 skipped** |
| 前端类型检查/构建/边界 | `npm run typecheck`、`npm run build`、`npm run check:boundaries` | 通过（1.2.3） |
| 浏览器回归（模拟接口） | `AE_BROWSER_TEST=1 uv run pytest -q tests/browser_checks` | **39 passed, 2 skipped** |

新增/更新覆盖点：

- `PlanInput.total_concurrency` 范围 1–1024、未提供时序列化省略；`ProbeInput` 支持 `adaptive`、`max_concurrency` 与最多 64 档（1–1024）。
- `_TotalConcurrencyProvider` 全局并发上限：32 样本×repeat=3 + 单档位 64 曲线，无上限时 `dataset_concurrency=3`、每任务 64（总在途 192）；`total_concurrency=64` 时 `dataset_concurrency=1`、每任务 64（总在途 64）；`total_concurrency=16` 时每任务 16。重复任务展开后重建 provider 同样受限。
- `simulation_runs` 30,000 case-event 预算：1730×3 workload=5190 时 `runs` 自动降到 5；小 workload 保持请求次数。
- `probe.run_probe` 固定档位/adaptive 2 的幂+健康边界二分、进度回调、`max_concurrency` 校验；runtime `validate_spec` 支持 `adaptive`/`max_concurrency`，probe 分支进度回调写入 `stage/current_concurrency/completed_levels/total_levels`，并用 `NoRedirect()+ProxyHandler({})` 绕过代理（单测验证设置代理环境变量时 opener 不含 ProxyHandler）。
- Planning Worker pending plan 本地 `asyncio.to_thread(calculate, ...)`，仍保留 running/unresolved 远端 JobRef 取消查证；probe spec 透传 `adaptive`/`max_concurrency`；plan 消费轮询 `min(poll_seconds, 0.5)`。
- AISBench 容器 `--shm-size`：按节点 `docker info --format '{{.MemTotal}}'` 的 1/8、最低 1 GiB；创建失败返回 `environment_memory_unavailable`；真实容器创建测试覆盖 `--shm-size`。
- 前端总并发数输入校验（默认 8、1–1024）、自动探测请求 `concurrency=[总并发数], adaptive=false`、自动探测消息进度、任务摘要 `ProbeProgress`、自动规划 payload `total_concurrency` 与进度字段展示。

## 二、真实平台验证结果

### 2.1 部署与代码路径核对

- 服务器 A 部署备份：`backend.bak.before-issue63-20261229163254`、`dist.bak.before-issue63-20261229163254`、数据库 dump `autoeval-issue63-20261229163254.dump`。
- `alembic upgrade head` 通过；compose 服务全部启动；`http://127.0.0.1:8000/health/ready` 返回 `{"checks":{"database":"ready","temporal":"ready","storage":"ready"}}`。
- `planning-containers.json` 宿主机、api、planning 三处 sha256 一致（`14b9d0b0134987785265bb0b0a8dee8695acfb921bad80fc1d465e7759a5e7d4`）；API 容器 `autoeval_planner.__version__=0.1.0`。
- 容器内代码核对（`/pr11/src`）：
  - `planning_runtime.py:1927`：`build_opener(NoRedirect(), urllib.request.ProxyHandler({}))`
  - `planning_transport.py:878/959`：`_aisbench_shm_size` 与 `argv += ["--shm-size", ...]`
  - `planning_worker.py:557/1002`：`asyncio.to_thread(calculate, ...)` 与 `min(settings.poll_seconds, 0.5)`
- 前端 gateway 资源已更新为 `index-CYQVj2SA.js` / `index-DsELglxb.css`（版本 1.2.3）。

### 2.2 流程 1：已有曲线 + 预设总并发 3 + MMMU-Pro repeat=3

配置：MMMU-Pro 全量 2 样本清单 `8ef15074-f7f1-41f2-850d-2bb07e11eca6` × repeat=3；已有吞吐曲线 `1dbca3ce-42d2-4443-a814-864979571117`（8/16/32/64 档，健康上限 64）；预设总并发数 3。

| 检查项 | 真实结果 |
| --- | --- |
| 总并发默认值 | 输入框默认 `8` |
| 非法输入校验 | 填 `0` 时页面显示「总并发数须为 1 至 1024 的整数。」，「环境检查」按钮禁用（截图 01） |
| 自动规划载荷 | `POST /planning/plans` 含 `total_concurrency=3`、`recommend=true`、`repeat_count=3`、`manifest_id=8ef15074…` |
| 预检结果 | `1/1 通过`（复用/完成预检后展示；截图 04） |
| 自动应用方案 | 3 个作业，`dataset_concurrency=1`，MMMU-Pro 样本并发 2；总在途 2 ≤ 3 |
| 服务端真实计划作业 | `b938c79d-7860-48eb-bc5f-bf369527fb64` completed；结果 `plan.dataset_concurrency=1`、`case_concurrency={"MMMU_Pro":2,"repeat_1_1":2,"repeat_1_2":2,"repeat_1_3":2}` |
| 页面无告警 | `alerts=[]`，未发起探测（使用已有曲线），未提交测评 |

截图：[01-total-concurrency-validation.png](images/01-total-concurrency-validation.png) · [02-flow1-config-mmmu-repeat3-total3.png](images/02-flow1-config-mmmu-repeat3-total3.png) · [03-flow1-auto-plan-applied.png](images/03-flow1-auto-plan-applied.png) · [04-flow1-summary-applied.png](images/04-flow1-summary-applied.png)

### 2.3 流程 2：无曲线自动探测（预设总并发 2）+ 自动规划

配置：MMMU-Pro 全量 2 样本 × repeat=3；未选择吞吐来源；预设总并发数 2。

| 检查项 | 真实结果 |
| --- | --- |
| 自动探测请求 | `{"target_id":"3f9d5190-…","resource_id":"381f33f2-…","resource_kind":"customer_ssh","concurrency":[2],"adaptive":false,"prompt_tokens":512,"max_tokens":512}` |
| ProbeProgress 可见性 | 点击环境检查后任务摘要立即出现 `ProbeProgress` 卡片（等待调度/等待档位进度），截图 06；完成后展开高级设置显示完成态 `1/1 档`（截图 09） |
| 自动探测作业 | `2ff3b2d3-5204-43f2-93d6-2f9270257074` completed；结果 `throughput_profile_id=f2c43a62-4db3-4c0c-97e9-94fa7a8ec1cf`、`progress={"stage":"archiving","total_levels":1,"completed_levels":1,"current_concurrency":null}`；曲线仅含档位 `[2]`，证明未扩档/二分 |
| 自动规划请求 | `total_concurrency=2`、`recommend=true`、新曲线 `f2c43a62…` |
| 自动规划作业 | `74b5c803-24d9-4800-bd75-de8c9d582a5e` completed；创建到完成 0.408s；`dataset_concurrency=1`，MMMU-Pro 样本并发 2（总在途 2 ≤ 2） |
| 页面结果 | 「自动吞吐探测完成」提示、自动应用最优 task plan、无告警、未提交测评 |

截图：[05-flow2-config-no-curve-total2.png](images/05-flow2-config-no-curve-total2.png) · [06-flow2-auto-probe-summary-progress.png](images/06-flow2-auto-probe-summary-progress.png) · [07-flow2-auto-probe-plan-applied.png](images/07-flow2-auto-probe-plan-applied.png) · [08-flow2-summary-applied.png](images/08-flow2-summary-applied.png) · [09-flow2-probe-progress-card.png](images/09-flow2-probe-progress-card.png)

### 2.4 直连规划 API：全局总并发对比与 plan 延迟（服务器真实执行）

通过真实平台 API `POST /api/autoeval/v1/planning/plans` 对同一输入切换 `total_concurrency`（均复用有效预检快照，未调用远端规划容器）：

#### MMMU 全量 1730 样本 × repeat=3（Issue #63 样例，曲线 1dbca3ce 健康上限 64）

| total_concurrency | 服务端作业耗时 (created→updated) | 客户端请求→完成 | dataset_concurrency | 每任务 case_concurrency | 最大在途 | simulation.runs | 作业 ID |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 未传（无上限） | 1.751s | 2.546s | 3 | 64 / 64 / 64 | **192** | 5 | `06536fd7-14f7-4208-89ab-f1b8f47c08ca` |
| 64 | 1.145s | 1.914s | 1 | 64 / 64 / 64 | **64** | 5 | `71f4ff6f-f68e-432a-b067-47cd318c9365` |
| 2 | 1.333s | 1.889s | 1 | 2 / 2 / 2 | **2** | 5 | `9cf5ff66-33c5-4b5d-8de3-1dd2ca842fc7` |

> 该 1730 样本清单对应真实预检 `a2db9617-8698-40e9-9b73-ebabdff5a19f`：服务器 B 当前只挂载 MMMU smoke 2 样本数据，故 `execution_ready=false`（`dataset_mount_content_mismatch`）但 `planner_ready=true`；规划 Worker 仅要求 `planner_ready`，因此真实计算并产出上述方案。它验证了 Issue #63 的 64 并样例，但页面自动回填流程仍使用可完整预检通过的 2 样本清单（流程 1/2）。

#### MMMU 全量 2 样本 × repeat=3（可完整预检通过的页面输入）

| total_concurrency | 服务端作业耗时 (created→updated) | 客户端请求→完成 | dataset_concurrency | 每任务 case_concurrency | 最大在途 | 作业 ID |
| --- | --- | --- | --- | --- | --- | --- |
| 未传（无上限） | 0.234s | 1.019s | 3 | 2 / 2 / 2 | **6** | `9b303d0e-6f20-4789-8b8f-050c9ae4e9f1` |
| 4 | 0.407s | 1.231s | 2 | 2 / 2 / 2 | **4** | `bb89f9d2-2571-46fb-8a17-0c528a123f92` |
| 2 | 0.574s | 1.190s | 1 | 2 / 2 / 2 | **2** | `ef299a1b-547c-4b2f-880a-5b36f6616f62` |

6 个真实 plan 作业服务端耗时 **0.234–1.751s**，均 < 5s；前端流程 2 的自动计划作业耗时 **0.408s**。流程 1 页面从点击到自动应用共 34.93s，其中包含新预检约 31s（环境检查），计划计算本身在预检完成后约 1s 内完成。

### 2.5 AISBench `/dev/shm` 与代理绕过核对

- 服务器 B `docker info --format '{{.MemTotal}}'` = `506523324416` 字节；按 1/8 计算 `--shm-size` = `63315415552` 字节（约 58.97 GiB，tmpfs 容量上限非预留）。真实 AISBench 预检容器创建路径已执行并通过（流程 1/2 的 `1/1 通过`），单元测试同时断言 `docker create` 包含 `--shm-size 2<<30` 及 `environment_memory_unavailable` 错误路径。
- 容器内 `planning_runtime.py:1927` 已部署 `ProxyHandler({})` 绕过，评测容器原有 `NO_PROXY` 逻辑未改动；真实演练使用服务器 B 本地模型服务（HTTP 私网 endpoint `http://179.214.5.2:18181/v1`）自动探测成功，曲线档位为 `[2]`，未产生外部付费模型调用。

## 三、真实页面截图（关键步骤）

| 截图 | 说明 |
| --- | --- |
| ![总并发校验](images/01-total-concurrency-validation.png) | 总并发数输入 0 时校验拦截并禁用环境检查 |
| ![流程1配置](images/02-flow1-config-mmmu-repeat3-total3.png) | MMMU-Pro repeat=3、已有曲线、预设总并发 3 |
| ![流程1自动应用](images/03-flow1-auto-plan-applied.png) | 自动应用 task plan，作业并行 1、MMMU-Pro 样本并行 2、总在途 2≤3 |
| ![流程1摘要](images/04-flow1-summary-applied.png) | 任务摘要与自动应用方案（1/1 通过，预计耗时 9 秒） |
| ![流程2配置](images/05-flow2-config-no-curve-total2.png) | 无曲线，预设总并发 2，MMMU-Pro repeat=3 |
| ![流程2探测进度](images/06-flow2-auto-probe-summary-progress.png) | 自动探测中任务摘要显示 ProbeProgress 卡片 |
| ![流程2自动应用](images/07-flow2-auto-probe-plan-applied.png) | 探测成功、自动选用新曲线并应用 total_concurrency=2 方案 |
| ![流程2摘要](images/08-flow2-summary-applied.png) | 自动探测与自动规划后的任务摘要 |
| ![流程2探测完成卡片](images/09-flow2-probe-progress-card.png) | 展开高级设置查看 ProbeProgress 完成态 1/1 档 |

## 四、限制与未覆盖

- 真实平台未点击「提交测评」，未执行完整 AISBench 任务（避免长时间与额外模型费用）；AISBench `/dev/shm` 通过真实预检容器创建路径 + 容器创建单测覆盖，未在真实 877 MiB MMMU 共享内存数据集上跑完整推理（服务器 B 当前只挂载 2 样本 smoke 数据，1730 样本清单预检为 `dataset_mount_content_mismatch`）。
- 真实目标为服务器 B 本地 mock 模型服务，未在本次重新发起外部 DeepSeek 付费探测；代理绕过由部署代码核对与单测（设置代理环境变量时 opener 无 ProxyHandler）验证，真实私网 HTTP 探测成功。
- 自动探测在 mock 服务上完成过快（archiving 进度 0.01s），真实页面捕获到 pending 的 ProbeProgress 卡片与完成态 1/1 卡片；带 `current_concurrency` 的具体中间进度消息由本地浏览器回归（模拟接口）验证，结果 `progress` 数据结构字段齐全（`stage/current_concurrency/completed_levels/total_levels`）。
- 本地自动化中 70 个后端 skipped 与 2 个浏览器 skipped 依赖显式基础设施/环境条件，不计为通过；6 个 direct plan 作业均使用真实服务器 A/B 基础设施，但 MMMU 1730 清单因挂载缺失未通过执行预检，仅验证 planner_ready 下的真实规划计算。
