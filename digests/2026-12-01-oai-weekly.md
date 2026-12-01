# OpenShift AI 周报 2026-12-01

> 扫描窗口:2026-11-24 ~ 2026-12-01,源为 opendatahub-io 下 7 个主仓库(operator / dashboard / kserve / notebooks / DSP-operator / model-registry / trustyai)。窗口内 **7 个仓库均无新 release**,处于 3.7 EA1 开发周期:notebooks 已把镜像 tag 从 3.6-v1.50 切到 3.7.ea1-v1.51([#4967](https://github.com/opendatahub-io/notebooks/pull/4967)),operator #4367 标的发版目标也是 rhoai-3.7ea1。实质变化集中在 dashboard 的 RHAII/xKS 线、operator 的状态与平台清理,以及 kserve 的一个 feature gate。

## 摘要(3 条以内)

- **PD 分离推理有了受支持的开关**:Kserve CR 新增 `enableLLMInferenceServiceDisaggregatedSet`,写入 `llmisvc.featureGates.disaggregatedSet`,默认关闭。打开后,用 3.6+ preset 创建的 prefill/decode 服务会迁到 LWS 的 DisaggregatedSet,**迁移期间服务不可用**(先删旧 workload,新 Pod 还没就绪)。需要 LWS v0.9.0+。https://github.com/opendatahub-io/kserve/pull/2186
- **DSC/DSCI 开始上报 GPU Operator 前置条件**:新增 `GPUOperatorPrerequisiteAvailable` 条件,通过 watch `clusterpolicies.nvidia.com` CRD 判断 Met / Missing / NotUsable / Unknown 四种状态,严重级别为 Info,不影响 Ready。https://github.com/opendatahub-io/opendatahub-operator/pull/4343
- **Dashboard 在 xKS 上收紧到"一律用调用者身份"**:Core BFF 的每条传输路径都只用调用者凭据,不再回退到 service account([#10796](https://github.com/opendatahub-io/odh-dashboard/pull/10796));启动配置做了 fail-closed 校验([#10753](https://github.com/opendatahub-io/odh-dashboard/pull/10753));模型服务 Gateway 发现由 Core BFF 原生提供([#10889](https://github.com/opendatahub-io/odh-dashboard/pull/10889));RHAII 的 RBAC 压到 bootstrap 契约的最小集([#10890](https://github.com/opendatahub-io/odh-dashboard/pull/10890))。

## 新功能 / 能力

- [LLMInferenceService DisaggregatedSet 开关](https://github.com/opendatahub-io/kserve/pull/2186) — 此前要打开这个 gate,只能把 operator 管理的 `inferenceservice-config` 标成 unmanaged。现在 Kserve CR 上有了显式字段,kserve-module 只改 `llmisvc.featureGates.disaggregatedSet`(与上期的 `strictNetworkPolicy` gate 并列),其他 key 保持不变;字段不设置时什么都不写。迁移范围由服务合并后的注解 `serving.kserve.io/enable-disaggregated-set` 决定:3.6+ 的 PD preset 默认设为 true,固定在 3.6 之前 preset 的服务不会迁移,单个服务可以设 `"false"` 退出。DSC 上对应的字段还没有加,PR 说明会照 operator #4275 的做法跟进。
  - 启示:OAI 的 PD 分离方向已经明确为 **LWS DisaggregatedSet 作为底层工作负载**,而不是自研 PD 编排 CRD。我们如果在做 PD 分离,应评估直接复用 LWS DisaggregatedSet。另外值得照搬的是开关的上线方式:默认关;打开后存量服务会迁移,所以在 release note 里明确写出停机影响,并提供逐服务的退出注解。

- [GPU Operator 前置条件上报到 DSC/DSCI](https://github.com/opendatahub-io/opendatahub-operator/pull/4343) — 状态分四种:CRD 存在、提供 `nvidia.com/v1` 服务且已 Established 时为 `True/GPUOperatorPrerequisiteMet`;CRD 不存在为 `Missing`;CRD 存在但不可用(未提供 v1、未 Established 或正在删除)为 `NotUsable`;读取出错为 `Unknown`,消息里带上错误原因,能区分 RBAC 拒绝和超时,30 秒后重新 reconcile。检测只用缓存 client 读 CRD,不查 Prometheus。PR 说明 CRD 不存在时 GPU 相关的 recording rule 不会产出数据,这个条件就是给管理员解释"为什么 GPU 指标是空的"。
  - 启示:我们的平台 CR 也可以把异构加速卡依赖(GPU Operator / 昇腾 device plugin / HAMi)做成 Info 级前置条件:不阻塞 Ready,但能直接回答"监控为什么空"和"为什么调度不到卡"。四态里单独设 Unknown 并带上错误原因,这个做法值得照搬。

- Dashboard 本周能力项(53 个 merged PR 中约一半是测试、OWNERS 和 CI 改动):
  - [MaaS 订阅支持按模型 Unlimited](https://github.com/opendatahub-io/odh-dashboard/pull/10906):原来每个模型都必须填数字 token 限额,现在可以显式设置 `unlimited: true`;切换模式时会清掉另一种模式的字段,计费信息保留。另有 [#10850](https://github.com/opendatahub-io/odh-dashboard/pull/10850) MaaS Portal 按组织提供专属用量看板(已 backport 到 v3.6.0-fixes,[#10878](https://github.com/opendatahub-io/odh-dashboard/pull/10878))。
  - [Data Connect Hub 连接向导可嵌入](https://github.com/opendatahub-io/odh-dashboard/pull/10844):通过 Module Federation 对外提供 `EmbeddableConnectionWizard`,其他功能可以直接嵌入创建连接的流程。渲染前先检查 `create data-connections`、`get data-connection-types` 权限以及 DCH 服务是否可用,不满足时显示调用方提供的兜底内容。配套 [#10886](https://github.com/opendatahub-io/odh-dashboard/pull/10886) 给连接加了描述字段。
  - [流水线运行拓扑改用 KFP v2beta1 PipelineTask](https://github.com/opendatahub-io/odh-dashboard/pull/10833):运行图不再读 MLMD Execution,改为从 `ListTasks` 获取父子关系和 ParallelFor 迭代信息,这是移除 MLMD 的实质一步(上期只加了类型定义)。
  - [Observe → Models 恢复按命名空间限定的 Perses 数据源](https://github.com/opendatahub-io/odh-dashboard/pull/10671):非管理员只能看到自己有权访问的项目的指标,不会看到集群范围的数据(依赖 odh-observability#158)。
  - [Workbenches V2 改名为 Workspaces](https://github.com/opendatahub-io/odh-dashboard/pull/10718):feature flag 从 `workbenchesV2` 自动迁移到 `workspaces`,Workbench templates 改名为 Workspace Kinds,与上游 Kubeflow Notebooks 2.0 的 Workspace / WorkspaceKind 概念对齐。
  - EvalHub:可从文件导入评测集合([#10735](https://github.com/opendatahub-io/odh-dashboard/pull/10735)),可从卡片直接运行单项 benchmark([#10665](https://github.com/opendatahub-io/odh-dashboard/pull/10665))。
  - 启示:① MaaS 的配额模型是"每个模型可以设数字限额或 Unlimited",我们做 MaaS 计量时应该从一开始就支持 Unlimited,不要用一个极大值代替;② 多租户可观测要在数据源层按命名空间隔离,只在前端过滤不够,OAI 曾在 #10652 回滚过一次,本周才恢复,说明这里容易出问题。

- notebooks:新增 [universal CUDA 工作台镜像](https://github.com/opendatahub-io/notebooks/pull/4968) `odh-workbench-jupyter-universal-cuda-py312`(3.7 新增,基础镜像为 CUDA 13.0 + torch 2.13,支持 ARM64);删除 2025.2 的流水线运行时 ImageStream([#4977](https://github.com/opendatahub-io/notebooks/pull/4977))。

## 架构 / 依赖变化

- **RHAII on xKS:Core BFF 的安全契约成型**(这是近几期 dashboard 投入最大的方向):
  - [#10753 运行时和 bootstrap 契约](https://github.com/opendatahub-io/odh-dashboard/pull/10753):修掉多处"静默降级",包括生产环境可以带 `AUTH_METHOD=disabled` / `ALLOWED_ORIGINS=*` 启动;只配 CERT 不配 KEY 时退回明文 HTTP;CA bundle 解析为空时退回系统信任池;环境变量在没传对应 CLI flag 时整体不生效。现在这些情况都在启动时失败。
  - [#10796 每条传输路径都用调用者身份](https://github.com/opendatahub-io/odh-dashboard/pull/10796):AKS + Entra ID 网关会同时转发 `Authorization` 和 `x-forwarded-access-token` 两个头,新增 `AUTH_TOKEN_HEADERS` 有序列表;两个头里的 token 不一致时直接拒绝,头格式错误时报错而不是尝试下一个。代理不再出示 kubeconfig 客户端证书(API server 会优先按证书认证,调用者身份会被覆盖),也不再透传 `Impersonate-*` / `X-Remote-*`。
  - [#10889 Gateway 发现由 Core BFF 原生提供](https://github.com/opendatahub-io/odh-dashboard/pull/10889):上游 model-serving-api 用自己的 SA 列出 Gateway,不符合上面的契约,所以 xKS 上不部署它,改由 BFF 用调用者身份做 SSAR + 列出 Gateway;OpenShift 上保持原来的代理方式。
  - [#10890 RBAC 压到 bootstrap 契约](https://github.com/opendatahub-io/odh-dashboard/pull/10890):删掉 SA 上不会用到的 ConfigMap 写权限、`servingruntimes create`、`namespaces patch`,合并两套已经不一致的 RHAII manifest。
  - 启示:OAI 正在把 dashboard 做成可以脱离 OpenShift、跑在 AKS 等托管 K8s(xKS)上的形态,做法是**后端不持有特权,所有写操作用调用者 token 透传**。我们的控制台如果要支持多云托管 K8s,#10796 的凭据优先级规则(格式错误报错不回退、多个 token 不一致就拒绝、禁止把身份类头配成凭据头)可以直接作为设计 checklist。
- [Dashboard 跨命名空间 RBAC 授权改为需要目标命名空间同意](https://github.com/opendatahub-io/odh-dashboard/pull/10716) — 原来 Dashboard CR 可以指定任意命名空间,dashboard-operator 会直接给自己的 SA 授予这些命名空间里 Secret 等资源的权限。现在需要目标命名空间打上 `dashboard.opendatahub.io/allow-namespaced-rbac=true` 标签。强制执行由 `--enforce-namespaced-rbac-consent` 迁移开关控制,开关首次打开后会持久化一个"锁存"状态,之后即使去掉开关也不会降级;撤销授权时先清空 Role 规则,再删 RoleBinding。配套的 operator PR [#4329](https://github.com/opendatahub-io/opendatahub-operator/pull/4329) 仍未合入,所以**目前默认还是旧行为**。
  - 启示:operator 代用户在其他命名空间授权,是多租户平台常见的越权路径。"目标命名空间显式同意 + 开关打开后不可回退"这套机制,可以用在我们产品里 notebook / 模型注册跨命名空间集成的授权设计上。
- [operator 删除 ManagedRhoai 平台代码](https://github.com/opendatahub-io/opendatahub-operator/pull/4368) — PR 说明 OSD/ROSA 附加组件形式的 RHOAI Managed 在 3.x 不再支持,删除相关常量、命名空间特殊处理和默认 DSC 自动创建逻辑(+72/−546),add-on 的安装/卸载链路后续整体删除。至此 operator 支持的平台为 OpenDataHub / SelfManagedRhoai / XKS 三种。
- [Dashboard observedGeneration 只在成功后推进](https://github.com/opendatahub-io/odh-dashboard/pull/10840) — 原来 reconcile 一开始就推进,失败时也会显示"新 generation 已处理",上层 operator 据此判断会出错。
  - 启示:这是 operator 的常见 bug,值得在我们自家的 operator 里检查一遍:`observedGeneration == generation` 只有在 reconcile 成功后才应该成立。
- 镜像和离线部署:dashboard 模块透传 RHAII dashboard 镜像([#4367](https://github.com/opendatahub-io/opendatahub-operator/pull/4367),修复离线就绪检查器的 image-manifest-complete 失败);删除已下线组件 llm-d kv-pvc-evictor 的 RELATED_IMAGE([#4374](https://github.com/opendatahub-io/opendatahub-operator/pull/4374));更新 AI Hub catalog 镜像 digest([#4371](https://github.com/opendatahub-io/opendatahub-operator/pull/4371))。
- model-registry、trustyai 本周只有上游同步和安全依赖升级;DSPO 窗口内零提交。

## 上游生态整合动向

- **KServe / LWS**:llmisvc 的 PD 分离以 LWS v0.9.0+ 的 DisaggregatedSet CRD 为底座([#2186](https://github.com/opendatahub-io/kserve/pull/2186)),OAI 3.6+ preset 默认带上 enable 注解。
- **llm-d**:llm-d kv-pvc-evictor 组件已下线([#4374](https://github.com/opendatahub-io/opendatahub-operator/pull/4374));dashboard 把 LLMInferenceService 显示在连接的"已关联资源"里([#10798](https://github.com/opendatahub-io/odh-dashboard/pull/10798)),并修复自定义 LLM 推理服务的标签显示([#10769](https://github.com/opendatahub-io/odh-dashboard/pull/10769))。
- **Kubeflow Pipelines**:dashboard 运行图切到 v2beta1 Task API,准备移除 MLMD([#10833](https://github.com/opendatahub-io/odh-dashboard/pull/10833));model-registry 继续同步 kubeflow/hub([#1964](https://github.com/opendatahub-io/model-registry/pull/1964)、[#1967](https://github.com/opendatahub-io/model-registry/pull/1967))。
- **Kubeflow Notebooks 2.0**:Workspaces / Workspace Kinds 改名([#10718](https://github.com/opendatahub-io/odh-dashboard/pull/10718))。
- **NVIDIA**:operator 检测 GPU Operator ClusterPolicy CRD([#4343](https://github.com/opendatahub-io/opendatahub-operator/pull/4343));Red Hat 官方博客宣布 Red Hat AI 3.6 对 NVIDIA Vera Rubin 平台提供 Day 0 支持([博文](https://www.redhat.com/en/blog/red-hat-delivers-day-0-support-nvidia-vera-rubin-platform),正文写的是 "Red Hat AI",没有单独点名 OpenShift AI)。
- **vLLM / Ray**:本周无直接依赖变更。

## 值得跟进

- [ ] 读 kserve [#2186](https://github.com/opendatahub-io/kserve/pull/2186) 和 LWS v0.9.0 的 DisaggregatedSet CRD,对比我们 PD 分离方案的工作负载抽象,评估能否复用 LWS。
- [ ] 跟踪 operator 是否在 DSC 上补了 DisaggregatedSet 字段(PR 说明的 follow-up),以及 [#4329](https://github.com/opendatahub-io/opendatahub-operator/pull/4329)(dashboard RBAC 同意机制的平台侧部分)何时合入、默认值怎么设。
- [ ] 参照 [#4343](https://github.com/opendatahub-io/opendatahub-operator/pull/4343),在我们的平台 CR 上设计 GPU / NPU 前置依赖的 Info 级条件。
- [ ] 把 dashboard [#10796](https://github.com/opendatahub-io/odh-dashboard/pull/10796) 的 `docs/runtime-contract.md`(Caller credentials 一节)整理成我们控制台后端的身份透传规范。
- [ ] 检查自家 operator 的 observedGeneration 推进时机(参照 [#10840](https://github.com/opendatahub-io/odh-dashboard/pull/10840))。

## 原始材料

<details>
<summary>本次扫描清单(releases / merged PR)</summary>

**Releases(窗口内)**:无。各仓最新版本:operator v3.6.0(11-03)、dashboard v3.6.0(11-02)、kserve odh-v3.6(11-03)、model-registry v0.3.18(11-02)、notebooks v1.50.0(10-22)、trustyai odh-3.6-ea2(09-21)、DSPO v2.18.0(2025-11-11)

**默认分支 commit 数(11-24 起)/ merged PR 数**:dashboard 47/53、model-registry 39/6、notebooks 35/22、trustyai 23/5、operator 9/9、kserve 2/2、DSPO 0/0

**Red Hat 官方**:docs.redhat.com 的 OpenShift AI 文档页返回 403,无法确认 release notes。Red Hat Developer 博客窗口内只有一篇标题点名 OpenShift AI 的文章:[Red Hat OpenShift AI and OpenShift on AWS for sovereign AI agents](https://developers.redhat.com/articles/2026/11/30/red-hat-openshift-ai-and-openshift-on-aws-for-sovereign-ai-agents)(11-30,讲在 ROSA 上部署 agentic 工作流,未读正文)。redhat.com AI 频道:[NVIDIA Vera Rubin Day 0 支持](https://www.redhat.com/en/blog/red-hat-delivers-day-0-support-nvidia-vera-rubin-platform)(11-30)。

**opendatahub-operator**:#4343 GPU Operator 前置条件、#4368 删除 ManagedRhoai、#4367 RHAII dashboard 镜像透传、#4374 删除 kv-pvc-evictor RELATED_IMAGE、#4371 AI Hub catalog digest、#4364 odh-observability sidecar 镜像覆盖修复、#4360 OTel collector webhook 事件 reconcile 修复、#4363 依赖升级、#4355 e2e

**kserve**:#2186 DisaggregatedSet feature gate、#2149 审计测试重试

**odh-dashboard**:#10753/#10796/#10889/#10890 RHAII xKS Core BFF、#10852 RHAII 工作项目默认值、#10716 跨命名空间 RBAC 同意、#10840 observedGeneration、#10906 MaaS Unlimited、#10850/#10878 MaaS Portal 组织用量看板、#10845/#10863/#10884 MaaS e2e、#10844/#10886/#10738/#10790/#10894 Data Connect Hub、#10833 v2beta1 运行拓扑、#10804 elyra 日志检测、#10671 Observe 限定数据源、#10718 Workspaces 改名、#10657 workbench 保存保留资源、#10735/#10665/#10843 EvalHub、#10825/#10606 model-training、#10798/#10769/#10766/#10776/#10754 部署相关、#10813 Monaco 加载修复、#10789 RAG 默认提示、#10788 UPS UI、#10787/#10763 analytics 重构、#10896 社区插件页、#10816 资产原生构建、#10821/#10893 CVE 和 backport;其余为 OWNERS / fullsend / Cypress / Dependabot

**notebooks**:#4968 universal CUDA 工作台、#4967 tag 切到 3.7.ea1-v1.51、#4977 删除 2025.2 运行时 ImageStream、#4975 从 minimal 运行时移除 kale、#4972/#4973 FIPS 豁免和测试;其余为 base image / lock 文件 / Konflux / actions 升级
**model-registry**:#1964/#1967 同步 kubeflow/hub、#1953 main→stable、#1965/#1942/#1941 安全依赖
**trustyai**:#296~#299 上下游同步、#295 安全配置同步
**DSPO**:窗口内零提交

</details>
