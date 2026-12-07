# NVIDIA 算力栈 diff 雷达 2026-12-08

## 摘要
- **KAI-Scheduler 开始真正执行 `topologySpreadConstraints`(`whenUnsatisfiable: DoNotSchedule`)(#2581)**:原来这类约束被完全忽略。现在接入了上游 kube-scheduler 的 `podtopologyspread` 插件作为 session 谓词 `PodTopologySpread`,并新增场景校验器 `topologySpreadScenarioValidator`,挂到 reclaim、preempt、consolidation 三个动作上：如果受害者在仿真里被重新放置后会破坏抢占者的 skew,就否决这个场景，避免"驱逐了受害者、抢占者却仍然放不下"的循环。consolidation 为此新增了 `ConsolidationScenarioValidatorFns` 扩展点。**这是行为变更**:原来靠"忽略约束"才能调度上的工作负载，升级后可能会 Pending。
- KAI 另有 3 个调度修复:
  - 拓扑插件的 `calculateRelevantDomainLevels` 把层级上界截到节点集合的最低公共域(#2713)。
  - pod 缓存瘦身时保留 `DisruptionTarget` condition,不再在每次驱逐尝试时重复 patch(#2595)。
  - 正在终止的 pod 如果 ResourceClaim 已经被删除，只记一条告警，不再让 PodInfo 构造失败(#2862)。
- dra-driver-nvidia-gpu:只有文档、CI 和依赖升级。go-nvml 从 0.13.4-1 升到 0.13.5-0,新增 NvLinkInfo_v3、GpuUptime、ConfCompute v2 等绑定，但驱动代码还没有调用。其余 7 仓都没有新提交,`clusterpolicy_types.go` 未变。

## 当日重要改变
五类官方信号都没有命中:
- `[API/CRD变更]`:KAI 和 DRA 本期都没有改到 `_types.go`/`config/crd`/`/crds/`/`apis/`。
- `[版本跨档]`:9 个仓的 Release 都和上期相同。KAI 的 releases 列表前 10 个 tag 中最大 semver 仍是 v0.19.1(已拉列表核对)。
- `[弃用/移除]`、`[新能力]`:没有命中。
- `[架构方向]`:没有命中。KAI 新增的 `docs/superpowers/specs/2026-12-06-scale-podgroup-latency-design.md` 是规模测试指标的设计说明，不在 `docs/proposals`/`/design/` 下，也不涉及调度器代码。

需要知道的行为变更(不属于官方信号，单独列出):
- kai-scheduler/KAI-Scheduler [行为变更·调度语义] KAI 开始执行 Pod 的 `topologySpreadConstraints`(DoNotSchedule),并在 reclaim/preempt/consolidation 场景校验中检查 skew。原来带这类约束但"违反也能调度"的工作负载，升级后可能会 Pending。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2581

## kai-scheduler/KAI-Scheduler: f02caaa0 -> 9bf18ac1
- 比较: f02caaa0633bc131e2fa603c17c6a028fc2b13cb -> 9bf18ac1 | ahead=11 | files=48 | Release: v0.19.1
- https://github.com/kai-scheduler/KAI-Scheduler/compare/f02caaa0633bc131e2fa603c17c6a028fc2b13cb...9bf18ac152813ecf35ff95621680c69955a1f12c
- 全量提交标题已核对(compare API,11 个提交):
  - 代码:#2581 https://github.com/kai-scheduler/KAI-Scheduler/pull/2581 、#2713 https://github.com/kai-scheduler/KAI-Scheduler/pull/2713 、#2595 https://github.com/kai-scheduler/KAI-Scheduler/pull/2595 、#2862 https://github.com/kai-scheduler/KAI-Scheduler/pull/2862
  - 测试:#2873(DRA GPU 拓扑记账用例)、#2901(规模测试 PodGroup 延迟 p50/p95)
  - 文档/社区:#2900、#2907、#2908、#2798、#2911(changie 新增 `Performance` 分类)
- helper 的 patch 节选被测试文件和 dashboard JS 挤掉了，以下 6 个文件已用 compare API 补拉 patch:`job_filtering.go`、`k8s_internal/plugins/plugins.go`、`k8s_internal/predicates/predicates.go`、`pod_transform.go`、`session_plugins.go`、`consolidation.go`。4 个 `.changes` fragment 的说法都已和 patch 对上。

### AI 总结重点(源码 diff 为据)
- **`podtopologyspread` 接入为 session 谓词(#2581)**:
  - `K8sPlugins` 新增 `PodTopologySpread` 字段,`InitializeInternalPlugins` 用 `config.ListDefaulting` 创建上游插件。这意味着只使用 Pod 上显式声明的约束，不注入集群默认约束。
  - `NewSessionPredicates` 把它的 PreFilter/Filter 注册为 `PodTopologySpread` 谓词。插件创建失败时退化为 `emptyPredicate`,即放行。
  - 原来 KAI 的谓词集合里根本没有这个插件，所以 changelog 说"previously they were ignored"。
  <details><summary>代码依据 pkg/scheduler/k8s_internal/plugins/plugins.go / predicates/predicates.go</summary>

  ```diff
  +	if plugin, err := podtopologyspread.New(context.Background(),
  +		&config.PodTopologySpreadArgs{DefaultingType: config.ListDefaulting}, k8sFrameworkHandle, features); err != nil {
  +		log.InfraLogger.Errorf("Failed to create podtopologyspread plugin: %v", err)
  +		initiatedPlugins.PodTopologySpread = nil
  ...
  +	if plugin := initiatedPlugins.PodTopologySpread; plugin == nil {
  +		predicates[PodTopologySpread] = emptyPredicate(PodTopologySpread)
  +	} else {
  +		predicates[PodTopologySpread] = k8s_internal.SessionPredicate{
  +			Name:                PodTopologySpread,
  +			PreFilter:           k8s_internal.FitPrePredicateConverter(ssn, ssn, plugin.(*podtopologyspread.PodTopologySpread)),
  +			Filter:              k8s_internal.FitPredicateConverter(ssn, plugin.(*podtopologyspread.PodTopologySpread)),
  ```
  </details>
- **新增 `topologySpreadScenarioValidator`,在抢占类仿真里补齐 spread 检查(#2581)**:
  - 问题背景(见代码注释):上游 PodTopologySpread 与 inter-pod anti-affinity 不同，不会反向检查节点上已有的 pod。所以仿真里如果先放置抢占者、后重新放置受害者，受害者可能落到抢占者旁边并破坏 skew。结果是受害者被驱逐了，抢占者却仍然放不下，下一轮还可能重复。
  - 判定方法：对每个仿真中已放置(`Pipelined`/`Allocated`)且带约束的抢占者 pod,判断两个条件：拿掉它自己时 spread 不成立;同时再拿掉"被重新放置(非 `Releasing`)的受害者"后 spread 成立。两个条件都满足才否决。
  - 原来就不成立的 spread 留给放置阶段的检查处理，避免 gang 成员之间因放置顺序互相牵制。
  - 校验器同时注册到 Reclaim、Preempt、Consolidation 三个动作。
  <details><summary>代码依据 pkg/scheduler/plugins/predicates/topology_spread_scenario.go / predicates.go</summary>

  ```diff
  +		for _, task := range constrained {
  +			if pp.spreadHoldsWithout(task, nil, spread) || !pp.spreadHoldsWithout(task, replacedVictims, spread) {
  +				continue
  +			}
  +			log.InfraLogger.V(6).Do(func() {
  +				log.InfraLogger.Infof("Rejecting scenario: topology spread of task <%s/%s> on node <%s> "+
  +					"no longer holds after victim re-placement", task.Namespace, task.Name, task.NodeName)
  +			})
  +			return false
  ...
  +	topologySpreadValidator := pp.topologySpreadScenarioValidator(k8sPredicates)
  +	ssn.AddReclaimScenarioValidatorFn(topologySpreadValidator)
  +	ssn.AddPreemptScenarioValidatorFn(topologySpreadValidator)
  +	ssn.AddConsolidationScenarioValidatorFn(topologySpreadValidator)
  ```
  </details>
- **consolidation 新增场景校验扩展点(#2581)**:
  - `Session` 新增 `ConsolidationScenarioValidatorFns`,以及 `AddConsolidationScenarioValidatorFn` 和 `ConsolidationScenarioValidator`,与已有的 Reclaim/Preempt 扩展点对称。
  - `attemptToConsolidatePreemptor` 的场景校验从单独的 `allPodsReallocated` 改为 `allPodsReallocated && ssn.ConsolidationScenarioValidator`。consolidation 原来没有插件可挂的校验点，这是第一次开放。
  <details><summary>代码依据 pkg/scheduler/actions/consolidation/consolidation.go</summary>

  ```diff
   	solver := solvers.NewJobsSolver(
   		feasibleNodes,
  -		allPodsReallocated,
  +		func(scenario api.ScenarioInfo) bool {
  +			return allPodsReallocated(scenario) && ssn.ConsolidationScenarioValidator(scenario)
  +		},
  ```
  </details>
- **调度约束签名纳入 namespace 和"与 spread 相关的 label"(#2581)**:
  - 对带 TSC 的 pod,`schedulingConstraintsSignature` 额外把 `pod.Namespace` 和 `topologySpreadPodLabelsRepresentation(pod)` 写入哈希。后者对每条约束记录两项：自身 label 是否命中 selector(selfMatch),以及 `matchLabelKeys` 各个 key 的取值。
  - 原因：spread 只统计同 namespace 的 pod,自身 label 会影响计数。原来签名相同的两个 pod 其实可能有不同的可放置性。
  - 测试锁定的语义:StatefulSet 的 `pod-index`、Indexed Job 的 `job-completion-index` 这类无关 label **不会**拆分签名，所以同一作业的副本仍共享签名缓存。
  - 副作用：所有带 TSC 的 pod 签名值都变了(测试里的 golden hash 已更新)。
  <details><summary>代码依据 pkg/scheduler/api/pod_info/scheduling_constraints_signature.go</summary>

  ```diff
  +		hash.Write([]byte(pod.Namespace))
  +		hash.Write([]byte(topologySpreadPodLabelsRepresentation(pod)))
  ...
  +		selfMatch := false
  +		if selector, err := metav1.LabelSelectorAsSelector(tpc.LabelSelector); err == nil {
  +			selfMatch = selector.Matches(labels.Set(pod.Labels))
  +		}
  +		for _, key := range tpc.MatchLabelKeys {
  +			value, found := pod.Labels[key]
  +			matchLabelKeyValues = append(matchLabelKeyValues, fmt.Sprintf("%t:%s", found, value))
  ```
  </details>
- **拓扑插件按最低公共域截断层级(#2713)**:
  - `calculateRelevantDomainLevels` 新增参数 `lowestCommonDomainLevel`(即 `subSetNodesFn` 里节点集合所属 domain 的层级),调用位置从 `getJobAllocatableDomains` 内部提前到 `subSetNodesFn`。
  - 返回值从"逐层扫描到 required 为止"改为 `levels[min(preferred, boundary) : min(required, boundary)+1]`。也就是说，配置的 required/preferred 层级如果高于输入节点的最低公共域，就截到该域。原来这种情况会在不存在的高层域上做过滤和排序。
  - required 为空时按 `rootLevel` 处理,preferred 为空时等于 required。preferred 高于 required(`preferredIndex > requiredIndex`)明确报配置错误。
  - 排序和打分用的层级从原来手算的 `maxDepthLevel` 改为 `relevantLevels[0]`(截断后的有效 preferred 层级)。
  <details><summary>代码依据 pkg/scheduler/plugins/topology/job_filtering.go</summary>

  ```diff
  -	if requiredPlacement != "" && !foundRequiredLevel {
  +	requiredIndex := slices.Index(levels, requiredPlacement)
  +	preferredIndex := slices.Index(levels, preferredPlacement)
  +	if requiredIndex < 0 {
   		return nil, newTopologyConstraintConfigError(subGroup, topologyTree, "required", requiredPlacement)
   	}
  -	if preferredPlacement != "" && !foundPreferredLevel {
  +	if preferredIndex < 0 || preferredIndex > requiredIndex {
   		return nil, newTopologyConstraintConfigError(subGroup, topologyTree, "preferred", preferredPlacement)
   	}
  -	return relevantLevels, nil
  +	boundaryIndex := slices.Index(levels, lowestCommonDomainLevel)
  +	start := min(preferredIndex, boundaryIndex)
  +	end := min(requiredIndex, boundaryIndex)
  +	return levels[start : end+1], nil
  ...
  -	sortTree(tasksResources, domain, maxDepthLevel, topologyTree.VectorMap, dbc)
  +	effectivePreferredLevel := relevantLevels[0]
  +	sortTree(tasksResources, domain, effectivePreferredLevel, topologyTree.VectorMap, dbc)
  ```
  </details>
- **informer 缓存保留 `DisruptionTarget` condition(#2595)**:
  - `compactConditions` 是 pod transform 时裁剪 conditions 的函数，原来只保留 `PodResizePending`/`PodScheduled`,现在加上 `DisruptionTarget`。
  - 原来缓存里看不到这个 condition,status updater 每次驱逐尝试都会认为需要 patch,对 API server 造成重复写(fragment:"no longer re-patches the DisruptionTarget condition ... on every eviction attempt")。
  <details><summary>代码依据 pkg/scheduler/cache/pod_transform.go</summary>

  ```diff
  -		if c.Type == v1.PodResizePending || c.Type == v1.PodScheduled {
  +		switch c.Type {
  +		case v1.PodResizePending, v1.PodScheduled, v1.DisruptionTarget:
   			compact = append(compact, c)
  ```
  </details>
- **终止中 pod 的 DRA claim 缺失改为告警(#2862)**:
  - 在 `resourceClaimInfoFromPodClaims` 中，如果命名 claim 找不到且 pod 带 `DeletionTimestamp`,就 `Warningf` 后跳过，不再返回 ctor error。
  - 典型场景：终止中的 pod 比它的 claim 活得久，比如 claim 随另一个 pod 一起被 GC。原来这会让整个 PodInfo 构造失败。
  - 未终止的 pod 仍然报错(单测两条路径都覆盖了)。
  <details><summary>代码依据 pkg/scheduler/api/pod_info/pod_info.go</summary>

  ```diff
  +			if pod.DeletionTimestamp != nil {
  +				// A terminating pod can outlive its claim, e.g. one garbage-collected with another pod.
  +				log.InfraLogger.Warningf("Claim %s of terminating pod %s/%s not found", podClaim.Name, pod.Namespace, pod.Name)
  +				continue
  +			}
   			return resourceClaimInfo, fmt.Errorf("PodInfo ctor failure - failed to get claim from draPodClaimsMap ...
  ```
  </details>
- **规模测试新增 PodGroup 级延迟(#2901,只改测试，不改调度器)**:
  - 新增 `test/e2e/scale/podgroup_latency.go`。它用调度器写入的 `kai.scheduler/last-start-timestamp` 注解(1s 精度)减去参考时刻，算出 `podgroup_latency_p50/p95/max_seconds`。
  - 参考时刻有两种：提交时调度器停着的测试用统一的 `startTime`,调度器运行时提交的测试用各 PodGroup 的 `creationTimestamp`。
  - 只要有一个 PodGroup 没有打戳就返回 nil,不会用部分数据算结果。
  <details><summary>代码依据 test/e2e/scale/podgroup_latency.go</summary>

  ```diff
  +		stamp, err := time.Parse(time.RFC3339, podGroups[i].Annotations[constants.LastStartTimeStamp])
  +		if err != nil {
  +			return nil
  +		}
  +		raw := stamp.Sub(reference(&podGroups[i])).Seconds()
  ...
  +		"podgroup_latency_p50_seconds": percentile(latencies, 50),
  +		"podgroup_latency_p95_seconds": percentile(latencies, 95),
  ```
  </details>

### 后续发展方向 [AI]
- **KAI 在系统性补齐与 kube-scheduler 的谓词对等**:本期把 PodTopologySpread 纳入谓词集合，并且延续上期 #2823 的做法，用"场景校验器"统一兜住抢占仿真里的语义漏洞。consolidation 也第一次开放了插件校验点。由此推断，后续其他依赖"已放置 pod 视角"的约束可能也会走 ScenarioValidator 这一层。证据只覆盖 predicates 插件和三个 action 的挂载点，没有看到其他谓词的同类改动。
- **拓扑感知调度在补边界正确性**:最低公共域截断、preferred/required 顺序校验，以及 #2873 新增的 DRA GPU 拓扑记账用例，都在"多级拓扑 + DRA GPU"组合上补测试和修边界。这说明 DRA GPU 已经是 KAI 拓扑调度的一等输入。证据只来自测试用例名和 job_filtering.go,没有看到 DRA 记账逻辑本身的改动。
- **性能观测转向 PodGroup 粒度**:规模测试新增 p50/p95 PodGroup 延迟,changie 也新增 `Performance` 分类。可以预期后续 changelog 会单独列出性能项。这些不涉及调度器代码。

### 对我们产品的启示
- 如果我们的批调度器(或基于 Volcano/KAI 的发行版)也自己实现了一套谓词，要核对 `topologySpreadConstraints` 是否真的生效。KAI 到 v0.19 一直静默忽略这类约束，用户很难发现。另外，抢占仿真里"受害者回填破坏 skew"这个坑，可以直接复用 KAI 的"拿掉自己 vs 再拿掉回填受害者"双判法和它的测试矩阵。
- 升级 KAI 到包含 #2581 的版本(按 fragment 应该是下一个 minor)之前，要先扫描存量工作负载里的 DoNotSchedule 约束，评估是否会出现新的 Pending。

## kubernetes-sigs/dra-driver-nvidia-gpu: 12fc5077 -> fcc79785
- 比较: 12fc507721d399a1fbcc922cb05f7abc6afca32a -> fcc79785 | ahead=8 | files=38 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/12fc507721d399a1fbcc922cb05f7abc6afca32a...fcc79785e778bf01701bcd7e4663ea40f494e500
- 全量提交已核对:#1668 文档 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1668 、#1671 CI https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1671 、#1683 go-nvml 升级 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1683 、#1684 ginkgo 升级。38 个文件中有 32 个在 vendor/。

### AI 总结重点(源码 diff 为据)
- **ResourceSlice 属性文档改正为与实际实现一致(#1668)**。下面三处修正反映的是驱动的现有行为，不是本期代码改动:
  - MIG 设备名格式改为 `gpu-<minor>-mig-<profile去点>-<profileID>-<placement start>`,例如 `gpu-0-mig-1g5gb-19-0`。
  - 只有 static MIG 才带 `uuid`。
  - VFIO 设备的 `productName` 取自 PCI ID 数据库而不是 NVML,`uuid` 由 PCI bus ID 派生。
  - 另外 jq 示例中的 `.basic.attributes` 改为 `.attributes`(适配 resource.k8s.io v1 去掉 `basic` 包装),upgrade 文档把 Go module 名更正为 `sigs.k8s.io/dra-driver-nvidia-gpu`。
  <details><summary>代码依据 site/content/docs/reference/resourceslice-attributes.md</summary>

  ```diff
  -  name: gpu-0-mig-1g.5gb-0
  +  name: gpu-0-mig-1g5gb-19-0        # GPU minor, profile without dots, profile ID, placement start
  ...
  -      string: NVIDIA A100-PCIE-40GB # product name reported by NVML
  +      string: GA100 [A100 SXM4 40GB] # device name from the PCI ID database
  ...
  -      | .basic.attributes as $attrs
  +      | .attributes as $attrs
  ```
  </details>
- **nvkind CI 修复多 GPU 挂载(#1671)**:原模板在 range 循环里重复写 `extraMounts:` 键，结果只有最后一张 GPU 对 kind worker 可见。现在把键提到循环外，所以 GCP 上的多卡 e2e 才真正覆盖到多卡。
  <details><summary>代码依据 hack/ci/gcp-nvkind/lib/nvkind-config.yaml.tmpl</summary>

  ```diff
  -  {{- range $gpu := until numGPUs }}
  +  # One mount per GPU under a single extraMounts key: repeating the key inside
  +  # the range leaves only the last GPU visible to the worker.
     extraMounts:
  +  {{- range $gpu := until numGPUs }}
  ```
  </details>
- **go-nvml v0.13.4-1 → v0.13.5-0(#1683)**:vendor 新增 `nvmlDeviceGetNvLinkInfo_v3`、`nvmlDeviceGetGpuUptime_v1`、`nvmlSystemGetConfComputeSettings_v2`、`nvmlDeviceGetNvlinkRemapTableInfo_v1` 等绑定。本期非 vendor 代码**没有调用**这些新接口，只是依赖就位。
  <details><summary>代码依据 go.mod / vendor/github.com/NVIDIA/go-nvml/pkg/nvml/nvml.go</summary>

  ```diff
  -	github.com/NVIDIA/go-nvml v0.13.4-1
  +	github.com/NVIDIA/go-nvml v0.13.5-0
  ...
  +// nvmlDeviceGetNvLinkInfo_v3 function as declared in nvml/nvml.h
  +func nvmlDeviceGetNvLinkInfo_v3(nvmlDevice nvmlDevice, Info *NvLinkInfo_v3) Return {
  ```
  </details>

### 后续发展方向 [AI]
- 依赖已经就位:NVLink v3 信息和 ConfCompute v2 的 NVML 绑定都已进入 vendor。这为后续 NVLink 拓扑属性或机密计算属性进入 ResourceSlice 提供了前提，但本期没有任何驱动代码使用它们，属于纯推断。文档修正说明 ResourceSlice 属性命名已基本稳定，并以 resource.k8s.io v1 为准。

## 本期无实质改动(折叠)
- NVIDIA/gpu-operator:12847663 无新提交(Release v26.7.3)
- NVIDIA/nvidia-container-toolkit:00348b56 无新提交(Release v1.20.2)
- NVIDIA/gpu-driver-container:86e09d34 无新提交
- NVIDIA/k8s-device-plugin:df9a2c90 无新提交(Release v0.20.2)
- NVIDIA/dcgm-exporter:517dd340 无新提交(Release 4.10.0)
- NVIDIA/DCGM:6ef20c75 无新提交
- NVIDIA/mig-parted:89e02642 无新提交(Release v0.15.2)

## 扫描锚点(机器可读，勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=128476631c76afdabe42c49664f8fc7aae158ab8 branch=main release=v26.7.3 scanned=2026-12-08 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=00348b56c9b18481a9225ad0ee2fd6303eac2b79 branch=main release=v1.20.2 scanned=2026-12-08 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=86e09d3497b78790c94799f3b78e74c93504557b branch=main release=— scanned=2026-12-08 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=df9a2c9002ab4342e0a192f01ba58843df973d90 branch=main release=v0.20.2 scanned=2026-12-08 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=fcc79785e778bf01701bcd7e4663ea40f494e500 branch=main release=v0.5.1 scanned=2026-12-08 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-08 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=89e02642f8c47c4c831bb764dafaa9b64b1f2307 branch=main release=v0.15.2 scanned=2026-12-08 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=9bf18ac152813ecf35ff95621680c69955a1f12c branch=main release=v0.19.1 scanned=2026-12-08 -->
