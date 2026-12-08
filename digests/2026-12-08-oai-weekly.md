# OpenShift AI 周报 2026-12-08

> 扫描窗口:2026-12-01 ~ 2026-12-08,源为 opendatahub-io 下 7 个主仓库(operator / dashboard / kserve / notebooks / DSP-operator / model-registry / trustyai)。**7 个仓库窗口内均无新 release**,仍处 3.7 EA 开发周期(各仓最新版本见"原始材料")。默认分支提交量:dashboard 81、notebooks 34、operator 18、trustyai 18、DSPO 13、model-registry 5、kserve 2。本周实质变化集中在 **operator 的模块生命周期重构(Platform/PlatformModule 两级 CR)**、**dashboard-operator 的 xKS 形态与 RBAC 收口**,以及 **推理面的 EPP 可用性与存储 URI SSRF 修复**。

## 摘要(3 条以内)

- operator 把模块生命周期拆成两级 CR:新增 `PlatformModule`(api/config/v1alpha2)作为每个模块的纯状态跟踪器,Platform/modules 控制器只负责 DAG 工作流(按 `Platform.spec.modules[name].managementState` 创建/删除 tracker、在 `Platform.status.dag` 里开 runlevel),新的 platformmodules 控制器负责"runlevel 放行后部署这一个模块的 operator、镜像模块 CR 的 Ready、删除时两阶段清理",并引入带版本的持久化 DAG checkpoint(`release` + `clearedRunlevel`)。+8205/−4029、99 文件。 https://github.com/opendatahub-io/opendatahub-operator/pull/4362
- Dashboard 正式具备 xKS 形态:dashboard-operator 拆出 ODH / self-managed RHOAI / xKS 三套独立 lifecycle 实现,xKS 上只部署 standalone RHAII bundle(不部署 OpenShift core overlay、联邦 BFF 模块、可观测、MaaS Portal 和跨命名空间 RBAC),并新增 `DashboardAvailable` 就绪条件把"manifest 应用成功"与"工作负载/Gateway 路由真的可用"分开。 https://github.com/opendatahub-io/odh-dashboard/pull/10199
- 推理面两个硬问题:EPP(llm-d 调度器 ext_proc 端点)被 OOMKill 或节点失联时,网关会继续往死连接发请求,客户案例 07808597 实测 EPP 被 kill 时 99/99 新请求返回 500,现在给 scheduler DestinationRule 顶层 trafficPolicy 配上 outlier detection 自动摘除( https://github.com/opendatahub-io/kserve/pull/2215 );另在 `stable-2.x` 分支修掉 HTTP storage URI 的 SSRF(CVE-2026-13451):拒绝私网/环回/链路本地/云元数据/Kubernetes 目标,并把 fetch 钉到已校验的解析地址、逐跳校验重定向( https://github.com/opendatahub-io/kserve/pull/2205 )。

## 新功能 / 能力

- [AI Safety Studio 新增 Guardrails 页面](https://github.com/opendatahub-io/odh-dashboard/pull/10897) — RHOAI 3.7 技术预览要求的护栏管理界面:浏览平台护栏模板目录、从模板或自备 YAML 创建配置、把配置部署成 **NeMo Guardrails server**、并对单个配置做"该拦的拦住了吗"的在线测试。代码全部收在新的 `packages/ai-safety/`,除两处 workspace 依赖声明外不改任何既有模块(+21922/−320、79 文件)。同周 Red Hat Developer 发了配套文章[Securing AI agent tool calls at the gateway with NeMo Guardrails](https://developers.redhat.com/articles/2026/12/02/securing-ai-agent-tool-calls-at-the-gateway-with-nemo-guardrails)(12-02,讲在网关层用 NeMo Guardrails 管 MCP 工具调用)。
  - 启示:OAI 选的护栏底座是 **NVIDIA NeMo Guardrails 的 CRD + 多配置托管**,而不是自研策略引擎,产品形态是"目录 → 配置 → 部署成 server → 测试"四步。我们如果要做内容安全,① 可以直接评估 NeMo Guardrails CRD 作为 operand,省掉策略 DSL 的设计;② 值得照搬的是**把"测试护栏"做成一等公民**(选一个配置、发一条样例请求、看是 block 还是 allow),这是护栏类功能最容易被用户投诉"配了不知道生效没有"的地方;③ 注意它把护栏放在**网关/工具调用**层而不是模型内部,这决定了 agent 场景的拦截点选择。

- 模型部署状态弹窗一周补齐三个排障页签,目标是**不用跳 OpenShift 控制台或 CLI**:
  - [Events log 页签](https://github.com/opendatahub-io/odh-dashboard/pull/10846):实时、最新在前的 Kubernetes Event 列表(来源/级别/reason/message/时间 + 文本搜索 + 级别过滤 + 默认开启的自动刷新),覆盖 Standard KServe 和 LLM-d。PR 特意说明为什么不能只看 Pod:**有些失败发生在 Pod 存在之前**,比如 ReplicaSet 报"项目配额耗尽、无法创建 Pod",只看 Pod 的视图会丢掉这个解释。渲染前先查调用者在该命名空间 list/watch Events 的权限。
  - [Container logs 页签](https://github.com/opendatahub-io/odh-dashboard/pull/10926):选 Pod → 选普通容器或 init 容器 → 选当前或上一个实例,看一段有界快照并手动刷新。专门解决"多 workload 角色的部署里根本找不到该看哪个 Pod/容器"。
  - [Kueue 排队告警](https://github.com/opendatahub-io/odh-dashboard/pull/10851):Progress 页签标题下直接一条 info alert,带队列名和位次(例如 `2nd in constrained-queue`),已准入时显示准入消息,Stopped/Stopping 时隐藏以免和状态徽标矛盾。
  - 启示:这三条合起来是一条很明确的产品判断:**推理部署的故障自解释能力要做在控制台里,而且三层都要有**——调度层(Kueue 为什么还没轮到我)、编排层(Event:配额/镜像拉取/准入失败)、容器层(日志:模型下载、启动、crash-loop)。我们的模型服务详情页如果只有"进度步骤 + Ready 状态",用户 80% 的问题仍然要工单。实现上有两个细节值得照搬:Events 必须和 Pod 日志并列(Pod 还没建出来的失败只能从 Event 看),以及**渲染前先做 SSAR 权限检查**而不是等 403 再降级。

- Pipelines 去 MLMD 推进到"run 详情 + 全局 Artifacts":上期只切了运行拓扑图,本周把[run 详情页和任务抽屉改为读 v2beta1 PipelineTask](https://github.com/opendatahub-io/odh-dashboard/pull/10947)(`useTasksForPipelineRun` + `ListArtifactTasks`(repeated `run_ids`)+ `useGetTaskById`;输入/输出参数与 artifact 都来自 task,声明了但没产出的 artifact 仍显示名字和类型,`_kfp_` 前缀的 launcher 元数据隐藏),以及[全局 Artifacts 页面改走 v2beta1 REST](https://github.com/opendatahub-io/odh-dashboard/pull/10868)(命名空间作用域 + KFP 过滤/排序/page token,按字符串 artifact ID 取详情)。两个 PR 都明确动机是"在**已经不提供 MLMD 的 DSP 构建**上这些调用取不到数据"。#10868 也点出遗留问题:run 详情和 execution 详情的既有消费方还在用 MLMD 的数字 artifact ID,无法用新接口解析。
  - 启示:OAI 正在把 **MLMD 从 pipeline 数据面彻底摘掉**,元数据统一由 KFP v2beta1 REST 提供。如果我们的流水线能力里引用了 MLMD(或以 MLMD 为元数据来源做血缘/对比),应按这个顺序排迁移:拓扑图 → run 详情/artifact → execution 详情,并提前处理"数字 ID 与字符串 ID 并存"的兼容期。

- Data Connect Hub(DCH)上下两端同时落地:
  - operator 侧[通过既有 Data 模块把 DCH 接进来](https://github.com/opendatahub-io/opendatahub-operator/pull/4356):配置路径为 `spec.components.data.dataConnectHub`(管理状态、命名空间、Gateway 覆盖、TokenReview audiences),**DSC v2 和 v3 都加了这个字段**(v2 是 DCH-only 的兼容 stanza,Feature Store / Data Registry 配置仍留在 v2 的 `spec.components.feastoperator`,v3 仍是存储版本);Feature Store、Data Registry、DCH 三者任一为 Managed 时才启用 `Platform.spec.modules.data`;配置投影进既有 `FeastOperator.spec.capabilities.dataConnectHub`。命名空间默认值 ODH `odh-dch-infra`、RHOAI `redhat-dch-infra`。**PostgreSQL 和 `dch-database-config` 是管理员提供的前置条件,但不算 DSC/Data Ready 的前置条件**,应用层 `DataConnectService` CR 由用户自己创建和持有,卸载握手保留用户的 DCS 资源和连接数据。配套 [#4388](https://github.com/opendatahub-io/opendatahub-operator/pull/4388) 重新生成带 DCH stanza 的 DSC CRD。
  - dashboard 侧:[Data Registry 注册表单内嵌 DCH 的创建连接向导](https://github.com/opendatahub-io/odh-dashboard/pull/10973)(注册弹窗保持挂载,不丢填写中的数据;DCH 不可用时退回 Secret 支撑的 RHOAI 连接且不显示创建入口);[凭据字段支持敏感与多选](https://github.com/opendatahub-io/odh-dashboard/pull/10959)——原来靠**字段名猜**哪个是密钥,后端标了 secret 的字段也可能明文显示,现在按后端声明掩码,enum 支持多选并按旧 dashboard 格式存成 JSON 数组字符串(如 `["Push","Pull"]`);[连接端点支持 opt-in 的 ConnectionType 解析](https://github.com/opendatahub-io/odh-dashboard/pull/10848)。
  - 启示:"敏感字段靠名字启发式判断"是我们连接/凭据表单里同样容易犯的错——**敏感性必须由后端 schema 声明并下发**,前端不做猜测。另外 DCH 的权责切分值得照搬:平台只保证控制器就绪,**应用实例 CR 和数据库由用户持有**,卸载时只回收 operand、保留用户数据,这样 DSC Ready 不会被用户侧数据库问题拖住。

- [Data Registry 写操作按 registry 权限门控](https://github.com/opendatahub-io/odh-dashboard/pull/10914) — 原来"能读资产"就被当成"能注册/编辑/删除";现在 dashboard 对所选项目分别问 create / patch / delete 三个权限并据此禁用控件和提交处理器,被拒的菜单项**保持可聚焦并提示该找谁**,而不是直接消失。同时修掉"被拒的写请求丢掉 HTTP 状态码"(纯文本 403 看起来像通用服务器错误)和"删除被当成成功"两个问题。另有 [#10786](https://github.com/opendatahub-io/odh-dashboard/pull/10786) 把创建项目按 `projectrequests` RBAC 门控。
  - 启示:两个可以直接进我们前端规范的点:① 权限不足的操作**禁用 + 说明找谁**优于隐藏(隐藏会让用户以为功能不存在而提工单);② 写操作的失败必须把 HTTP 状态透到前端,否则 403 和 500 在 UI 上无法区分,删除类操作尤其容易误报成功。

- [部署向导 YAML 编辑器接入集群 OpenAPI 发现](https://github.com/opendatahub-io/odh-dashboard/pull/10903) — 原来只有基础 YAML 语法支持,现在按**集群实际支持的部署 kind 的 schema** 做校验、自动补全和字段 hover 文档。
  - 启示:我们的 CR YAML 编辑入口(推理服务、工作负载)可以同样走 `/openapi/v3` 发现,不要把 schema 硬编码进前端——硬编码会在集群 CRD 版本与控制台版本不一致时给出错误提示。

- [路由配置复制到项目命名空间](https://github.com/opendatahub-io/odh-dashboard/pull/10864) — 原来每个 LLMISVC 直接引用全局 `LLMInferenceServiceConfig`,导致全局配置删不掉(只能先改或删部署)。现在新增/编辑路由配置时把配置**复制一份到项目命名空间**并让部署引用副本,部署不再引用时删掉副本,全局副本始终可删。
  - 启示:这是"全局模板 + 实例引用"模式的经典坑:直接引用会让模板被实例永久钉住。我们的运行时模板/推理配置如果是全局的,应该在实例化时物化到租户命名空间(顺带获得按租户改配置的能力),而不是让实例跨命名空间引用。

- 其他能力项:[MaaS 订阅 UI 支持 Unlimited 速率限制](https://github.com/opendatahub-io/odh-dashboard/pull/10932)(新加模型**默认 Unlimited**,列表里能看出是无限还是数值;上期 [#10906](https://github.com/opendatahub-io/odh-dashboard/pull/10906) 已先做了 BFF 侧);[EvalHub 目标驱动的评测集合创建基座](https://github.com/opendatahub-io/odh-dashboard/pull/10743)(四步"目标 → 推荐 benchmark"向导 + 租户作用域 API,生成后端本版本还没就绪,所以 goal-builder gate 在本分支设为 `false`,入口先指向手动向导);[模型能力保存成规范化值](https://github.com/opendatahub-io/odh-dashboard/pull/11006)(`opendatahub.io/model-capabilities` 原来存的是显示标签 Vision/Transcription,消费方找的是 `vision`/`audio-transcription`,现在存规范 ID 并原样保留自定义值);[ui-core 增加共享 watch 与通知能力](https://github.com/opendatahub-io/odh-dashboard/pull/10942)(`ToastNotificationProvider`、`UserMenu`、以及区分"项目列表不可用"与"列表为空"的 `listingUnavailable`,watch 请求走 Core BFF 传输并保留调用者上下文/取消/错误;修了"部署 → 向导 → 返回"快速重挂载时把仍需要的 watch 重启掉的问题);[PVC 的"已关联资源"里显示 LLMInferenceService](https://github.com/opendatahub-io/odh-dashboard/pull/10962);[AutoML 支持分离的训练/测试数据集并做兼容性检查](https://github.com/opendatahub-io/odh-dashboard/pull/10810)。

## 架构 / 依赖变化

- **operator 模块编排的两级化([#4362](https://github.com/opendatahub-io/opendatahub-operator/pull/4362))**,细节值得单独记:
  - `PlatformModule` CR 的**存在本身就是部署信号**,期望状态仍只写在 `Platform` CR 上——这避免了两处可写期望状态。
  - 共享升级门禁(upgrade gates)提到 PlatformModule 层级统一执行;DAG checkpoint 带 `release` 版本,跨版本升级时 tracker 控制器被 checkpoint 门住。
  - 修了三类时序 bug:terminating 的 tracker 标为 unready、`Managed→Removed→Managed` 快速切换不再留下"模块 CR 在但 operator 没部署"、禁用的模块不再拖慢 runlevel 放行。
  - 升级时清理平台持有的遗留资源(从 `datasciencecluster`/`platform` 做 SSA field-owner 迁移)。e2e 在所有集群类型上验证 tracker 契约(**去掉了 xKS 的 skip**)。
  - 启示:如果我们的平台 operator 也是"一个大 CR 管 N 个子组件",这套拆法可以直接参考:**期望状态单点、tracker CR 的存在即部署信号、DAG runlevel + 带 release 版本的持久化 checkpoint**。特别是 SSA field-owner 迁移和 `Managed→Removed→Managed` 这两个坑,是单 CR 方案升级时的典型事故点。
- [模块/组件注册收敛为一次登记](https://github.com/opendatahub-io/opendatahub-operator/pull/4376) — 原来要在 typed registry 和统一 provisioning registry 各注册一次,**忘了 `provision.Add` 就会静默地把节点从统一 DAG 里漏掉,破坏顺序和就绪门禁**;现在 typed registry 的 `Add`/`Disable` 自动同步到 `provision.Add`/`Disable`,`cmd/main.go` 不再手工二次注册,同时删掉 ~20 个无生产调用方的 registry 方法(净 −468 行)。
  - 启示:"两处注册、漏一处静默失效"是插件化 operator 的高频事故形态,我们的组件注册表应检查是否存在同类双写;修法也简单——单侧登记 + 自动同步,而不是加文档提醒。
- [cert-manager 成为 monitoring 模块的显式前置条件](https://github.com/opendatahub-io/opendatahub-operator/pull/4366) — 没装 cert-manager 却把 monitoring 设成 Managed 时,odh-observability chart 仍会被应用,它的 Issuer/Certificate 建不出来,operator Deployment 挂载的 TLS secret 永远签不出来,Pod 卡在 ContainerCreating 且 DSC/DSCI 上看不出原因。现在 monitoring handler 声明依赖 `issuers.cert-manager.io` 与 `certificates.cert-manager.io` 两个 CRD;CRD 缺失且 `odh-observability` 尚未部署时 `provisionModules` 跳过模块 operator manifests(已部署的仍渲染,但丢掉 Issuer/Certificate);Platform 聚合条件 `ModulesReady=False`、reason `DependenciesNotReady`,而不是让整个 reconcile 失败。
  - 启示:和上期 GPU Operator 前置条件是同一条线——**依赖缺失要变成一个可读的聚合条件,而不是 reconcile 报错或 Pod 悬挂**。注意它的降级策略很克制:缺依赖时**不创建**会引用不存在 secret 的 Deployment,但对已存在的部署只去掉不可创建的资源,保证不把运行中的环境打坏。
- [odh-observability 内存默认值的升级迁移](https://github.com/opendatahub-io/opendatahub-operator/pull/4337) — 模块 deployment customizer 只认**恰好等于**旧版默认值(requests 100m/128Mi、limits 500m/512Mi)的 odh-observability Deployment,这种情况下让 chart 新默认值(requests.memory 2Gi、limits.memory 3Gi)顶上;任何与旧默认值不同的值都视为用户覆盖并保留。
  - 启示:operator 升级时调整资源默认值的通用做法——**"只认旧默认值"的精确匹配**,把"用户改过"和"没改过"区分开,比"一律覆盖"或"一律保留"都正确。我们在调组件 requests/limits 默认值时可以直接套用。
- [applications 命名空间默认 NetworkPolicy 放行 User Workload Monitoring](https://github.com/opendatahub-io/opendatahub-operator/pull/4351)(3.5 backport [#4350](https://github.com/opendatahub-io/opendatahub-operator/pull/4350)) — 原策略只放行 `openshift-monitoring`,UWM 抓 MaaS Controller PodMonitor 和 TrustyAI ServiceMonitor 的 8080 端口会 `context deadline exceeded`(平台 Prometheus 仍 200)。改为放行带 `network.openshift.io/policy-group=monitoring` 标签的命名空间。
  - 启示:默认 NetworkPolicy 按**标签**而不是按命名空间名放行监控来源,这个写法我们应该采纳;另外"平台 Prometheus 能抓、用户 Prometheus 抓不到"是很难定位的症状,值得加进我们的部署自检项。
- [dashboard-operator 的集群级 RBAC 写权限收口](https://github.com/opendatahub-io/odh-dashboard/pull/10919) — 原来对 ClusterRole / ClusterRoleBinding 有集群范围写权限,且**teardown 按标签选对象时可能命中无关对象**。现在 Helm 和 Kustomize 两边都把写权限收到**精确名字**(用 named SSA 实现创建+reconcile,只授 `create`+`patch`,删掉通用 `update`,删除权限只给当前名和待退役的旧名),清理时在标签选择器之外**再要求名字精确匹配**;builds-and-images 权限从 ClusterRole 降为命名空间 Role/RoleBinding,并用**新名字创建替代者**(因为 `roleRef` 不可变)、应用后再退役旧的,避免升级期间断权。配套 [#10921](https://github.com/opendatahub-io/odh-dashboard/pull/10921) 加了 Secret RBAC 的校验。
  - 启示:我们 operator 的 ClusterRole 同样是"按标签 + 宽泛动词",这个 PR 给了一套可直接照抄的收口模板:**按名字授权 + named SSA 替代 update + 清理时名字与标签双重匹配 + 不可变 roleRef 用改名滚动**。
- [xKS 上 dashboard chart 的 `xks.enabled` 未被设置导致 crash-loop](https://github.com/opendatahub-io/opendatahub-operator/pull/4387) — dashboard-operator 在 xKS 上要 watch 自己的 cert-manager Certificate `rhaii-dashboard-tls`(#10199 引入),而承载该 watch 权限的 Role/RoleBinding 只在 chart 的 `xks.enabled=true` 时渲染,chart 默认 false,operator 的 dashboard handler 从来没设过这个值;结果 xKS 上 Role 缺失 → list `certificates.cert-manager.io` 被 forbidden → cache sync 超时 → Pod crash-loop → `default-dashboard` 永不 Ready。修法是在 dashboard handler 里 override `GetOperatorManifests`,xKS 平台上包装 chart values 设 `xks.enabled=true`。
  - 启示:这是 "operator 与被管 chart 的 values 契约没有测试覆盖" 的典型故障(由 odh-gitops#300 的 xKS e2e 发现)。我们如果也用 Helm chart 作为 operand,**平台相关的 values 开关应该有 e2e 守着"模块真的 Ready"**,而不是只断言 manifest 应用成功。
- [dashboard HTML 响应强制 Content-Security-Policy](https://github.com/opendatahub-io/odh-dashboard/pull/10483) — 原来 HTML 文档完全没有 CSP。策略集中在 `@odh-dashboard/app-config/security-policy`,由 Node 后端和 rspack dev server 导入,Go core-bff(服务 `core-bff`/`rhaii`/`maas-portal` 三套 UI)因为不能 import TypeScript 而保留字面镜像,**用测试断言字符串和指令顺序一致**。指令为 `default-src 'self'`、`script-src 'self' https://console.redhat.com 'nonce-<每响应>'`、`style-src 'self' 'unsafe-inline'` 等。PR 也点明之前 dev 和 E2E 都没跑策略,所以"头丢了或坏了"过不了 CI 也发现不了。
  - 启示:多后端共用一套 CSP 的"单一来源 + 字面镜像 + 一致性测试"是个干净的解法。我们控制台如果也是 Node + Go 双栈,照这个做;另外要把 CSP 纳入 E2E,否则策略回归无感。
- 依赖与 CVE:[Go 1.27.2 升级覆盖所有 BFF](https://github.com/opendatahub-io/odh-dashboard/pull/10879)(含 dashboard-operator、notebooks 与 Dockerfiles,一次修 10 个 Go CVE,其中 6 个是 net/http 与运行时的 DoS/请求走私类;合进 `v3.5.0-fixes`,吸收了 #10814 / #10811),[3.5.5 GA 的 npm 安全升级 6 个 CVE](https://github.com/opendatahub-io/odh-dashboard/pull/10875)(follow-redirects / undici / fastify / immutable),main 分支的 CVE 下限提升([#10953](https://github.com/opendatahub-io/odh-dashboard/pull/10953)、[#10951](https://github.com/opendatahub-io/odh-dashboard/pull/10951)、[#10948](https://github.com/opendatahub-io/odh-dashboard/pull/10948));[PatternFly 升到 6.7.0](https://github.com/opendatahub-io/odh-dashboard/pull/10551)。
- [kserve-module 控制器降低 informer 缓存内存](https://github.com/opendatahub-io/kserve/pull/2214) — 模块在 informer 缓存持有集群范围 payload 时会被 OOMKilled;改为 Pod/Job 走实时读、ConfigMap/Secret 只 watch metadata、payload 按需实时读。**元数据通知仍是集群范围,命名空间收窄留作后续**。
  - 启示:"metadata-only watch + 按需读 payload"是 controller-runtime 下压内存最有效的一招(尤其 Secret/ConfigMap),我们的控制器可以直接套 `cache.ByObject{Transform/Metadata}`。
- [撤销 kv-pvc-evictor 的下线](https://github.com/opendatahub-io/opendatahub-operator/pull/4377) — 上期报的 [#4374](https://github.com/opendatahub-io/opendatahub-operator/pull/4374)(删除 `odh-llm-d-kv-pvc-evictor` 的 RELATED_IMAGE)本周被 revert,PR 说明"组件已被立即重新上线",RELATED_IMAGE 和 ODH/RHOAI 镜像覆盖都加回来了。**上期"llm-d kv-pvc-evictor 已下线"的结论作废。**
- ManagedRhoai 清理继续:[删除 osd-configs 的 managed-offer manifests](https://github.com/opendatahub-io/opendatahub-operator/pull/4372)(RHAI-128931),接上期删 ManagedRhoai 平台代码的 #4368。
- API 稳定性工程化:新增 [API contract workflow](https://github.com/opendatahub-io/opendatahub-operator/pull/4381) 并[把 CRD bases 纳入版本跟踪](https://github.com/opendatahub-io/opendatahub-operator/pull/4352),让 CRD 结构变更在 CI 里显式可见。
- notebooks 本周几乎全是构建侧:[ODH nightly 改从 main 构建](https://github.com/opendatahub-io/notebooks/pull/4974)(`stable` 分支退役、删掉 main→stable 的 fast-forward workflow,但保留 `odh-stable` 镜像 tag 以兼容现有消费方),[为 universal CUDA 工作台加 Konflux PipelineRuns](https://github.com/opendatahub-io/notebooks/pull/5012) 和[钉住 go-toolset builder digest](https://github.com/opendatahub-io/notebooks/pull/4991)(接上期新增的 `odh-workbench-jupyter-universal-cuda-py312`);其余为 base image / RPM lock / github-actions 升级。
- DSPO 本周**只有依赖机器人提交**:[接入 Dependabot](https://github.com/opendatahub-io/data-science-pipelines-operator/pull/1153) 及随后的 12 个 bump(k8s group、controller-runtime 0.24.1→0.25.3 等),无功能变更。model-registry、trustyai 本周也只有上下游同步与安全配置同步。

## 上游生态整合动向

- **llm-d / Gateway API**:[Gateway 发现搬回 llmd-serving](https://github.com/opendatahub-io/odh-dashboard/pull/10974) — 上期刚报的 [#10889](https://github.com/opendatahub-io/odh-dashboard/pull/10889)(由 Core BFF 原生提供 Gateway 发现)本周被重构掉:因为 RHOAI 和 RHAII 现在暴露同一个端点、用同一个 client,而唯一的消费方就是 LLM-d 部署向导,所以两个 host 不再各自带 gateway 接线,向导直接调端点。**上期"Gateway 发现由 Core BFF 原生提供"的说法已被本周的改动取代**(端点本身保留,变的是客户端代码归属)。另有开放 PR [#10867](https://github.com/opendatahub-io/odh-dashboard/pull/10867) 正在把 llm-d 的启用从 KServe 前端解耦(50 条评论,尚未合入)。
- **KServe / EPP**:[#2215](https://github.com/opendatahub-io/kserve/pull/2215) 的 outlier detection 参数值得记:`splitExternalLocalOriginErrors=true` + `consecutiveLocalOriginFailures=1`(死 gRPC 端点的信号是连接被拒/重置,一次就摘),`consecutive5xxErrors=5`(放宽,避免单个坏请求摘掉端点)。此前客户的唯一缓解手段是手写 EnvoyFilter 直接给 cluster 打 `outlierDetection`,且必须把 operator 缩容才能不被 reconcile 覆盖。
- **NeMo Guardrails**:dashboard 的 Guardrails 页面以 NeMo Guardrails CRD 为契约、把配置部署成 NeMo Guardrails server([#10897](https://github.com/opendatahub-io/odh-dashboard/pull/10897));Red Hat Developer 同周发布网关层 MCP 工具调用护栏文章([12-02](https://developers.redhat.com/articles/2026/12/02/securing-ai-agent-tool-calls-at-the-gateway-with-nemo-guardrails))。
- **Kubeflow Pipelines**:v2beta1 Task / Artifact API 替换 MLMD 的第二波([#10947](https://github.com/opendatahub-io/odh-dashboard/pull/10947)、[#10868](https://github.com/opendatahub-io/odh-dashboard/pull/10868));DSP 侧已有"不再提供 MLMD"的构建。
- **kubeflow/hub(model-registry 上游)**:继续按 upstream main 自动同步([#1969](https://github.com/opendatahub-io/model-registry/pull/1969),上游 head `b3378a3`),以及 main→stable 同步([#1968](https://github.com/opendatahub-io/model-registry/pull/1968)、[#1970](https://github.com/opendatahub-io/model-registry/pull/1970));dashboard 侧[从 kubeflow/model-registry 57ddb42 同步](https://github.com/opendatahub-io/odh-dashboard/pull/10832)。
- **TrustyAI**:仅上游 `trustyai-explainability/trustyai-service-operator:main` 同步([#303](https://github.com/opendatahub-io/trustyai-service-operator/pull/303)、[#304](https://github.com/opendatahub-io/trustyai-service-operator/pull/304))与安全配置同步([#305](https://github.com/opendatahub-io/trustyai-service-operator/pull/305)、[#306](https://github.com/opendatahub-io/trustyai-service-operator/pull/306)),无功能变更。
- **Kueue**:部署状态弹窗显示队列名与位次([#10851](https://github.com/opendatahub-io/odh-dashboard/pull/10851));e2e 修为"等 Kueue 卸载完再做就绪检查"([#4306](https://github.com/opendatahub-io/opendatahub-operator/pull/4306));[ClusterQueue 无 cohort 时隐藏 Quota source](https://github.com/opendatahub-io/odh-dashboard/pull/10783)。
- **Feast / Data Connect Hub**:DCH 通过 Feast module operator 的 `capabilities.dataConnectHub` 投影,因此 Feature Store 与 DCH 共用同一个 Data 模块([#4356](https://github.com/opendatahub-io/opendatahub-operator/pull/4356))。
- **vLLM / Ray**:本周 7 个仓库内无直接依赖或集成变更。

## 值得跟进

- [ ] 读 operator [#4362](https://github.com/opendatahub-io/opendatahub-operator/pull/4362) 的 `platformmodules` 控制器与 DAG checkpoint 实现(`release` + `clearedRunlevel`),对照我们平台 operator 的组件编排,评估是否把"tracker CR 存在即部署信号"和"带版本的 runlevel checkpoint"引进来;重点看它怎么处理 `Managed→Removed→Managed` 和 SSA field-owner 迁移。
- [ ] 把 [#10846](https://github.com/opendatahub-io/odh-dashboard/pull/10846) + [#10926](https://github.com/opendatahub-io/odh-dashboard/pull/10926) + [#10851](https://github.com/opendatahub-io/odh-dashboard/pull/10851) 的三层排障信息(Kueue 队列位次 / Kubernetes Events / 容器与 init 容器日志含 previous 实例)整理成我们模型服务详情页的需求清单,明确"Events 不能被 Pod 日志替代"的理由。
- [ ] 试 dashboard [#10897](https://github.com/opendatahub-io/odh-dashboard/pull/10897) 的 Guardrails 页面(3.7 EA 环境),确认 NeMo Guardrails CRD 的契约(多配置托管、单配置在线测试)能否作为我们内容安全能力的 operand,而不是自研策略引擎。
- [ ] 按 [#10919](https://github.com/opendatahub-io/odh-dashboard/pull/10919) 审一遍我们 operator 的 ClusterRole:是否存在集群范围的 ClusterRole/CRB 写权限、teardown 是否只按标签选对象;改造模板为"按名字 + named SSA + 名字与标签双重匹配"。
- [ ] 检查我们是否在流水线能力里依赖 MLMD;若有,按 [#10947](https://github.com/opendatahub-io/odh-dashboard/pull/10947)、[#10868](https://github.com/opendatahub-io/odh-dashboard/pull/10868) 的顺序规划迁移到 KFP v2beta1,并处理数字/字符串 artifact ID 的兼容期。
- [ ] 核对我们的 kserve 分发是否受 CVE-2026-13451(HTTP storage URI SSRF)影响,[#2205](https://github.com/opendatahub-io/kserve/pull/2205) 只合进了 `stable-2.x`,确认 master 线和我们自己的 fork 是否都已覆盖。
- [ ] 上期跟踪项结论更新:① operator 侧仍未出现 DSC 上的 DisaggregatedSet 字段(窗口内 operator 无相关 PR);② [#4329](https://github.com/opendatahub-io/opendatahub-operator/pull/4329)(dashboard 跨命名空间 RBAC 同意的平台侧)已于 12-02 **关闭且未合入**,所以 [#10716](https://github.com/opendatahub-io/odh-dashboard/pull/10716) 的强制执行仍未默认开启,需要重新找 follow-up PR。
- [ ] 关注开放 PR [#10867](https://github.com/opendatahub-io/odh-dashboard/pull/10867)(llm-d 启用与 KServe 前端解耦)和 [#10797](https://github.com/opendatahub-io/odh-dashboard/pull/10797)(Core BFF 授权命名空间发现 + xKS 上的 RHAII 权限,87 条评论),这两个决定 OAI 推理面与控制台的下一步形态。

## 原始材料

<details>
<summary>本次扫描清单(2026-12-01 ~ 2026-12-08)</summary>

**Releases(窗口内)**:7 个仓库均无新 release。各仓最新版本:operator v3.6.0(2026-11-03)、dashboard v3.6.0(2026-11-02)、kserve odh-v3.6(2026-11-03)、model-registry v0.3.18(2026-11-02)、notebooks v1.50.0(2026-10-22)、trustyai odh-3.6-ea2(2026-09-21)、DSPO v2.18.0(2025-11-11)。

**默认分支 commit 数 / 窗口内 merged PR 数**:dashboard 81/89、notebooks 34/20、operator 18/18、trustyai 18/4、DSPO 13/13、model-registry 5/4、kserve 2/3(kserve #2205 合入 `stable-2.x`,不在 master 计数内;dashboard merged PR 含 `v3.5.0-fixes`/`v3.6.0-fixes` 分支的 backport)。

**opendatahub-operator**:#4362 PlatformModule tracker、#4356 DCH 通过 Data 模块上线、#4388 DSC CRD 重新生成(DCH stanza)、#4387 xKS 上 `xks.enabled`、#4376 注册表单次登记 + 删死代码、#4377 revert kv-pvc-evictor 下线、#4372 删 osd-configs managed-offer、#4366 cert-manager 前置于 monitoring、#4351/#4350 NetworkPolicy 放行 UWM、#4337 odh-observability 内存默认值迁移、#4381/#4352 API contract workflow + CRD bases、#4379 stage-manifests 注入 operator 镜像、#4390 文档去重、#4375 OWNERS_ALIASES、#4340 AI Hub e2e 清理加固、#4306 e2e 等 Kueue 卸载

**kserve**:#2215 EPP DestinationRule outlier detection(master)、#2214 informer 缓存内存(master)、#2205 HTTP storage URI SSRF / CVE-2026-13451(`stable-2.x`)

**odh-dashboard**(89 个 merged PR,其中约一半为测试、OWNERS、Fullsend/CI、Cypress/Chrome 158 适配与 Dependabot):
- 平台/xKS:#10199 dashboard-operator 支持 xKS + reconcile 重构、#10919 收口集群 RBAC 写权限、#10921 Secret RBAC 校验、#10880 envtest 事件入队覆盖、#10902 manifests 加固
- 安全:#10483 CSP、#10879 Go 1.27.2(10 CVE,3.5)、#10875 npm 6 CVE(3.5.5 GA)、#10953/#10951/#10948 main CVE 下限
- 推理:#10974 Gateway 发现回归 llmd-serving、#10846 Events log、#10926 Container logs、#10851 Kueue 告警、#10864 路由配置复制到项目命名空间、#10903 YAML schema 感知、#10856 部署受众改磁贴、#10923 字段提取器抛错不中断向导、#10911 加速器配置加载态、#10819 LLMISVC 配置编辑器空态文案、#10761 LLM-d 失败上报与删除跟踪、#10962 PVC 关联 LLMISVC、#11006 规范化模型能力值、#10985 OWNERS 调整
- Pipelines:#10947 run 详情读 v2beta1 tasks、#10868 全局 Artifacts 走 v2beta1 REST、#10831 流水线接统一项目选择器、#10121 可访问的运行图、#10590 pipeline server 用全组件就绪检查、#10934 elyra 日志检测 backport
- 数据面:#4356 对应的 dashboard 侧 #10973 内嵌 DCH 向导、#10959 敏感/多选凭据字段、#10848 ConnectionType opt-in 解析、#10933 创建连接页对象、#10914 Data Registry 写操作 RBAC 门控、#10823 集合重命名/移动/批量删除、#10877 表格与卷 hook 拆分响应类型、#10773 连接资产查询经 Data Registry BFF、#10913 Data Registry UPS 集成、#10972 同步 vendored API 契约文档
- MaaS:#10932 Unlimited 速率限制 UI、#10792(开放)群组视图、#10668 治理页 typeahead 过滤、#10705 API key UX、#10881 portal-only DSC E2E、#10912 日期断言稳定化 backport
- 其他:#10897 Guardrails 页面、#10743 EvalHub 目标驱动集合基座、#10946 EvalHub 空态、#10942 ui-core watch/通知、#10941 应用卡片与项目搜索修复、#10907 外观切换器键盘焦点、#10870 项目切换弹窗、#10786 创建项目按 RBAC 门控、#10810/#10820 AutoML 数据集与 schema、#10826 工作负载状态标签、#10783 Kueue Quota source、#10551 PatternFly 6.7.0、#10861 Hospital Helpdesk GenAI 教程、#10438 OGX View Code 模型 id、#10983/#10885 analytics、#10949 run forms UPS、#10936 PVC 删除态

**notebooks**:#4974 ODH nightly 从 main 构建(stable 分支退役)、#5012 universal CUDA Konflux PipelineRuns、#4991 go-toolset builder digest 钉版、#5004 AIPCC/Konflux 文档、#4995/#4996/#4998/#4989 fullsend 配置;其余为 base image / RPM lock / github-actions / semgrep digest 升级

**data-science-pipelines-operator**:#1153 接入 Dependabot + #1170/#1169/#1168/#1165/#1164/#1162/#1161/#1160/#1159/#1158/#1157 依赖升级 + #1166 修 Dependabot gomod 失败。无功能变更。

**model-registry**:#1969 同步 kubeflow/hub main(上游 head `b3378a3`)、#1968/#1970 main→stable、#1957 Konflux PR 构建模拟器

**trustyai-service-operator**:#303/#304 上游同步、#305 安全配置同步、#306 gitleaksignore 指纹恢复

**Red Hat 官方**:
- docs.redhat.com 的 OpenShift AI 文档站返回 **403**(连续第二周),无法确认官方 release notes。
- https://www.redhat.com/en/blog/channel/ai 返回 **404**(该路径本周不可用)。
- developers.redhat.com 窗口内与 AI 相关的两篇:[Securing AI agent tool calls at the gateway with NeMo Guardrails](https://developers.redhat.com/articles/2026/12/02/securing-ai-agent-tool-calls-at-the-gateway-with-nemo-guardrails)(12-02)、[OpenShell: Enforceable boundaries for AI agents](https://developers.redhat.com/articles/2026/12/01/openshell-enforceable-boundaries-ai-agents)(12-01,讲用 OpenShell 运行时给 AI agent 划边界,正文未读、标题未点名 OpenShift AI)。两篇均未读正文。

</details>
