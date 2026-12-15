# NVIDIA 算力栈 diff 雷达 2026-12-16

## 摘要
- **gpu-operator 重新允许 device-plugin 栈和 DRA 栈在同一个集群里共存,按节点选择(#3275 / #3274)**。这一设计 08-01 期曾被整套回退为"二选一互斥",本期换了一套新实现重新落地:
  - 新增节点标签 `nvidia.com/gpu.deploy.mode=device-plugin|dra`,由一条 ValidatingAdmissionPolicy 校验取值。
  - 新增 Helm 值 `operator.defaultGPUAllocationStack`(对应环境变量 `DEFAULT_GPU_ALLOCATION_STACK`)。
  - 每个节点最终选中的栈记录在注解 `nvidia.com/gpu-operator.selected-allocator` 中。
  - 有顺序约束:ClusterPolicy 必须先于 GPUCluster 创建。GPUCluster 存在时,准入策略禁止新建 ClusterPolicy,也禁止把它切回 ClusterPolicy 自管 driver。
  - 切换期间两栈互相避让:DRA 侧 operand 会等同节点的 device-plugin 栈 Pod 退出后才调度上去;device-plugin 栈会等 DRA claim 全部 unprepare 后才接管。
- **dra-driver-nvidia-gpu 为 0.6.0 把一批 feature gate 升到 Beta(#1714)**:
  - `TimeSlicingSettings`、`MPSSupport`、`DeviceMetadata`、`FabricManagerPartitioning` 改为默认开启。
  - `DynamicMIG` 也升到 Beta,但仍默认关闭,原因是它会删掉静态 MIG。
  - 同时删除了两条互斥约束:"DynamicMIG 与 PassthroughSupport 不能同开"和"DeviceMetadata 必须依赖 PassthroughSupport"。
  - 同一区间 #1689 把 VFIO 直通设备纳入 partitionable devices 模型:GPU、MIG、VFIO 都从同一个 `gpu-share` 计数器扣减,Prepare 时不再靠"撤下兄弟设备、重新发布 ResourceSlice"来防止重复分配。
- **其他**:
  - gpu-operator 允许 precompiled driver 镜像用 digest 固定版本(此前直接报错)。
  - nvidia-container-toolkit 发布 v1.20.3(补丁版):修复 `hostUsers: false` 的 Pod 在 CDI 模式下无法启动的问题;CDI refresh 服务补上 `CAP_CHOWN`。
  - KAI-Scheduler 新增顶层目录 `headlamp-plugin`(Headlamp 控制台插件,目前只是脚手架)。

## 当日重要改变
- NVIDIA/gpu-operator [架构方向/行为反转] ClusterPolicy(device-plugin 栈)和 GPUCluster(DRA 栈)从"同时存在即报错"改为"允许共存,按节点选栈"。新增顶层包 `internal/allocator`(`Select`、`ConstrainMode`、`EnsureAdmission`、`EnsureNodeModeAdmission`)。 https://github.com/NVIDIA/gpu-operator/pull/3275 https://github.com/NVIDIA/gpu-operator/pull/3274
- NVIDIA/gpu-operator [API/CRD变更] `api/nvidia/v1alpha1/nvidiadriver_types.go` 新增 `NVIDIADriverSpec.HasImageDigest()`。`GetPrecompiledImagePath` 在镜像带 `@sha256:` 时直接使用原镜像,不再拼接 `-<kernel>-<os>`,也不再报错 "specifying image digest is not supported when precompiled is enabled"。 https://github.com/NVIDIA/gpu-operator/pull/3347
- NVIDIA/gpu-operator [新能力] chart 新增两条 ValidatingAdmissionPolicy:`gpu-operator-clusterpolicy-creation`(以 GPUCluster 为参数,禁止"后建 ClusterPolicy")和 `gpu-operator-node-allocation-mode`(只允许节点 mode 标签取 `device-plugin` 或 `dra`)。 https://github.com/NVIDIA/gpu-operator/commit/f023ff52a4
- kubernetes-sigs/dra-driver-nvidia-gpu [默认行为变化/成熟度] `pkg/featuregates/featuregates.go` 为 5 个 gate 追加 `{PreRelease: Beta, Version: 0.6}` 条目:TimeSlicingSettings、MPSSupport、DeviceMetadata、FabricManagerPartitioning 默认值改为 `true`,DynamicMIG 仍为 `false`。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1714
- kubernetes-sigs/dra-driver-nvidia-gpu [弃用/移除] 删除 `ValidateFeatureGates` 中的两条约束:`DynamicMIG` 与 `PassthroughSupport` 互斥、`DeviceMetadata` 依赖 `PassthroughSupport`。另外删除 `RemoveSiblingDevices` 以及 Prepare 后重新发布 ResourceSlice 的逻辑。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1714 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1689
- kai-scheduler/KAI-Scheduler [新能力] 新增顶层目录 `headlamp-plugin/`(Headlamp 侧栏 "KAI Scheduler",计划提供 Queues/PodGroups 视图,目前为空页)。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2988

其他信号的核对结果:
- `[API/CRD变更]`:`api/nvidia/v1/clusterpolicy_types.go` 本期没有改动。gpu-operator 的共存机制没有新增 CRD 字段,用的是节点标签、注解、Helm 值、环境变量和 status condition(`NodeSelectionInitialized`)。
- `[版本跨档]`:未命中。toolkit 的 Release 从 v1.20.2 升到 v1.20.3,属于 patch 版本。其余仓的 Release 与上期一致:gpu-operator v26.7.3、device-plugin v0.20.2、dra-driver v0.5.1、dcgm-exporter 4.10.0、mig-parted v0.15.2、KAI v0.19.2(已核对 releases 列表,最大 semver 仍为 v0.19.2)。dra-driver 的 feature gate 已经按 0.6 版本标注,说明下一个版本会是 v0.6.0,但目前还没有发布。
- **更正 07-24 期**:当时依据 `.github/ISSUE_TEMPLATE/bug_report.yml` 的文案写了"MPSSupport/DynamicMIG/NVMLDeviceHealthCheck/TimeSlicingSettings 默认值翻转为 enabled"。本期 `featuregates.go` 的 diff 显示,这几个 gate 在此之前代码里都是 `Alpha, Default: false`。真正改为默认开启的是本期 #1714,而且只涉及 TimeSlicingSettings 和 MPSSupport(外加 DeviceMetadata、FabricManagerPartitioning)。DynamicMIG 仍默认关闭。按 HEAD 上的 `featuregates.go` 核对,NVMLDeviceHealthCheck 至今仍只有一条 `Default: false` 的条目。

## NVIDIA/gpu-operator: 8b81defb -> f314cf5b
- 比较: 8b81defb9d7d92761c2dc55dda10c9aed7f12171 -> f314cf5b | ahead=10 | files=143 | Release: v26.7.3
- 主要 PR:https://github.com/NVIDIA/gpu-operator/pull/3275 、https://github.com/NVIDIA/gpu-operator/pull/3274 、https://github.com/NVIDIA/gpu-operator/pull/3294 、https://github.com/NVIDIA/gpu-operator/pull/3353 、https://github.com/NVIDIA/gpu-operator/pull/3347 ;两栈隔离:https://github.com/NVIDIA/gpu-operator/commit/d9b6a4031f

### AI 总结重点(源码 diff 为据)
- **ClusterPolicy 和 GPUCluster 不再互斥,改为对创建顺序做约束**。`ClusterPolicyReconciler.Reconcile` 原来是"只要存在任一 GPUCluster 就报 'cannot co-exist'";现在改为 `clusterPolicyCreatedAfterGPUCluster` 判断,只有 ClusterPolicy 比 GPUCluster 晚创建时才置 NotReady。`NodeLabelingReconciler` 中"两个 CR 都存在就返回错误"的分支被删除(原有 `TODO: allow both CRs to co-exist`)。
  <details><summary>代码依据 controllers/clusterpolicy_controller.go / nodelabeling_controller.go</summary>

  ```diff
  -	// TODO: remove the below code block once both ClusterPolicy and GPUCluster can co-exist
  -	if len(gpuClusters.Items) > 0 {
  -		err := fmt.Errorf("conflicting GPUCluster resource %q detected; ClusterPolicy and GPUCluster cannot co-exist", gpuClusters.Items[0].Name)
  +	gpuCluster := getSingletonGPUCluster(gpuClusters.Items)
  +	if clusterPolicyCreatedAfterGPUCluster(instance, gpuCluster) {
  +		err := fmt.Errorf("GPUCluster resource %q exists; ClusterPolicy must be created before GPUCluster", gpuCluster.Name)
  ...
  -	// TODO: allow both CRs to co-exist
  -	if clusterPolicy != nil && gpuCluster != nil {
  -		return reconcile.Result{}, fmt.Errorf("both ClusterPolicy and GPUCluster CRs exist; only one may be present at a time")
  -	}
  ```
  </details>
- **按节点选栈的优先级是:节点 mode 标签 > 已记录的选择(前提是对应 CR 仍在) > 全局默认值 > 已安装的那个栈**(两个都装时,ClusterPolicy 优先)。新包 `internal/allocator` 定义了 `ModeLabel = "nvidia.com/gpu.deploy.mode"`、`SelectionAnnotation = "nvidia.com/gpu-operator.selected-allocator"` 和 `DefaultStackEnv = "DEFAULT_GPU_ALLOCATION_STACK"`。operator 启动时校验这个环境变量,取值不是 `device-plugin` 或 `dra` 就直接 `os.Exit(1)`。`ConstrainMode` 会给每个 operand 的已有 nodeAffinity term 叉乘追加"mode 标签不存在 OR mode 等于本栈"的条件。
  <details><summary>代码依据 internal/allocator/selection.go / cmd/gpu-operator/main.go</summary>

  ```diff
  +const ModeLabel = "nvidia.com/gpu.deploy.mode"
  +const DefaultStackEnv = "DEFAULT_GPU_ALLOCATION_STACK"
  +const SelectionAnnotation = "nvidia.com/gpu-operator.selected-allocator"
  +func Select(mode string, explicit bool, recorded string, cp, gc bool, defaultStack string) (string, error) {
  +	if explicit { ... return mode, nil }
  +	if (recorded == DP && cp) || (recorded == DRA && gc) { return recorded, nil }
  +	if defaultStack != "" { return defaultStack, nil }
  +	if cp { return DP, nil }
  +	if gc { return DRA, nil }
  +			{Key: ModeLabel, Operator: corev1.NodeSelectorOpDoesNotExist},
  +			{Key: ModeLabel, Operator: corev1.NodeSelectorOpIn, Values: []string{mode}},
  +	defaultStack, err := allocator.DefaultStack()
  +	if err != nil { logger.Error(err, "Invalid allocator configuration"); os.Exit(1) }
  ```
  </details>
- **顺序约束由两层准入策略兜底**。策略同时由 Helm 模板和 operator 自身的 `EnsureAdmission` 下发,这样 OLM 等非 Helm 安装方式也能覆盖到。
  - `gpu-operator-clusterpolicy-creation`:以 GPUCluster 为 paramKind,GPUCluster 存在时拒绝 CREATE ClusterPolicy;UPDATE 时禁止把 driver 从 NVIDIADriver CRD 模式或关闭状态切回 ClusterPolicy 自管(即 `usesLegacyDriver`)。`failurePolicy: Ignore`,这样 GPUCluster CRD 被删除后不会卡住。
  - `gpu-operator-node-allocation-mode`:`failurePolicy: Fail`,只拦截 mode 标签取非法值的情况。已经带着非法值的节点,做无关更新时仍然放行。
  <details><summary>代码依据 deployments/gpu-operator/templates/allocator-coexistence-policy.yaml / node-allocation-mode-policy.yaml</summary>

  ```diff
  +  failurePolicy: Ignore
  +  paramKind:
  +    apiVersion: nvidia.com/v1alpha1
  +    kind: GPUCluster
  +  - expression: request.operation != 'CREATE'
  +    message: 'Cannot create ClusterPolicy while GPUCluster exists.'
  +  - expression: request.operation != 'UPDATE' || !variables.usesLegacyDriver || variables.usedLegacyDriver
  +    message: Cannot switch to the ClusterPolicy-managed driver while GPUCluster exists. Set spec.driver.useNvidiaDriverCRD=true or spec.driver.enabled=false.
  ...
  +  failurePolicy: Fail
  +      variables.mode.value() in ['device-plugin', 'dra'] ||
  +      (oldObject != null && oldObject.metadata.?labels[?'nvidia.com/gpu.deploy.mode'] == variables.mode)
  ```
  </details>
- **升级路径有明确步骤**。values.yaml 写明:首次升级到这个版本时要把 `defaultGPUAllocationStack` 留空(null),让 operator 先把每个节点当前在用的栈记录下来;等现有 CR 报出 `NodeSelectionInitialized=True` 后,再设置显式默认值。`ClusterPolicy.Reconcile` 中,`observeStackPlacement` 没有初始化完成时,会每 5 秒(`lifecycleRetry`)重新入队一次。另外,GPUCluster 存在时,ClusterPolicy 的 `spec.hostPaths.rootFS` 会被忽略,并发出 Warning 事件 `HostRootIgnored`。
  <details><summary>代码依据 deployments/gpu-operator/values.yaml / controllers/clusterpolicy_controller.go</summary>

  ```diff
  +  # On the first upgrade with per-node GPU allocator selection, leave this null so the
  +  # operator records the stack already in use. Set an explicit default after
  +  # the existing ClusterPolicy or GPUCluster reports NodeSelectionInitialized=True.
  +  defaultGPUAllocationStack: null
  -# It is an invalid configuration for both CRs to exist.
  +# To run device-plugin and DRA nodes in the same cluster, create ClusterPolicy first.
  +# If the operator manages the driver, set driver.nvidiaDriverCRD.enabled=true.
  +	} else if !initialized {
  +		return ctrl.Result{RequeueAfter: lifecycleRetry}, nil
  +				"spec.hostPaths.rootFS %q is ignored while GPUCluster %q is active. ..."
  ```
  </details>
- **节点切栈时两栈互相避让**(d9b6a40):
  - ClusterPolicy 侧:所有 DaemonSet 的 Pod 模板都打上 `nvidia.com/gpu-operator.operand-stack=device-plugin`。
  - DRA 侧:dra-driver、dra-validation、dcgm、dcgm-exporter、gpu-config-manager 的 DaemonSet 都加了 `podAntiAffinity`(按 hostname),同节点还有 device-plugin 栈 Pod 时就保持 Pending。
  - 反方向:切到 device-plugin 时,先撤掉 DRA 的部署标签,等 claim 清理完、plugin Pod 消失后,才放开 device-plugin 栈的部署。
  <details><summary>代码依据 internal/consts/consts.go / internal/state/gpucluster.go / manifests/state-dra-driver/0500_daemonset.yaml</summary>

  ```diff
  +	OperandStackLabel = "nvidia.com/gpu-operator.operand-stack"
  +	DevicePluginStack = "device-plugin"
  +	obj.Spec.Template.Labels[consts.OperandStackLabel] = consts.DevicePluginStack
  +func clusterPolicyPodAntiAffinityTerms() []corev1.PodAffinityTerm {
  +		TopologyKey: corev1.LabelHostname,
  +		LabelSelector: ... consts.OperandStackLabel: consts.DevicePluginStack,
  +        podAntiAffinity:
  +          requiredDuringSchedulingIgnoredDuringExecution:
  +            {{- clusterPolicyPodAntiAffinityTerms | yaml | nindent 12 }}
  ```
  </details>
- **`gpu.deploy.operands=false` 对 DRA 节点生效了(#3294)**。之前在 GPUCluster 节点上设这个标签,只清掉了选择注解,DRA 的部署标签还留着。现在:先删 `gpu.deploy.client`;只要还有 Pod 持有 GPU 或 ComputeDomain claim,就保留 driver(以及 kubelet plugin 和 config manager),等最后一个使用者离开再一起移除;vGPU manager 的 gate 保留不动。另外 #3353 把 `gpu.deploy.client` 纳入 GPUCluster 的状态标签集合,切栈时会保留用户的显式 opt-out 和 driver 升级暂停状态。
  <details><summary>代码依据 controllers/allocator_selection.go / controllers/state_manager.go</summary>

  ```diff
  +func (nlc *nodeLabelingController) removeDisabledGPUClusterOperands(ctx context.Context, node *corev1.Node) bool {
  +	waitingForClaims := nlc.withdrawPlacement(ctx, node, "")
  +	// Allocator switches preserve external clients. Disabling operands stops them.
  +	delete(labels, gpuClientDeployLabelKey)
  +	if !waitingForClaims {
  +		delete(labels, driverDeployLabelKey)
  +	}
   var gpuClusterStateLabels = map[string]string{
   	driverDeployLabelKey:           "true",
  +	gpuClientDeployLabelKey:        "true",
  ```
  </details>
- **precompiled driver 现在可以用 digest 固定镜像(#3347)**。`GetPrecompiledImagePath` 原来遇到 `sha256:` 就报错;现在带 `@sha256:` 时原样使用镜像(因为 digest 已经唯一确定了某个内核对应的镜像),否则照旧拼接 `-<kernel>-<os>`。判断条件从 `sha256:` 收紧为 `@sha256:`,因此镜像名里碰巧含 "sha256" 的 tag(例如 `driver-sha256:580`)不再被误判。
  <details><summary>代码依据 api/nvidia/v1alpha1/nvidiadriver_types.go</summary>

  ```diff
  -	// specifying a digest in the spec is not supported when using precompiled
  -	if strings.Contains(image, "sha256:") {
  -		return "", fmt.Errorf("specifying image digest is not supported when precompiled is enabled")
  +	// A digest already pins one kernel-specific image, so it is used as-is.
  +	if !strings.Contains(image, "@sha256:") {
  +		image = fmt.Sprintf("%s-%s-%s", image, kernelVersion, osVersion)
   	}
  ```
  </details>
- 依赖方面:vendor 的 toolkit 从 v1.20.2 换成 main 分支的伪版本 `v1.20.1-0.20261214191505-7b842d1e4deb`(分支名为 bump-toolkit-1.21.0-rc,对应 1.21.0 RC 开发线),go-nvlib 从 v0.13.0 升到 v0.14.0。

### 后续发展方向 [AI]
- gpu-operator 在 DRA 迁移上从"整集群切换"变成"按节点灰度":先建 ClusterPolicy → 再建 GPUCluster → 给节点逐个打 `gpu.deploy.mode=dra`。两栈避让和 claim 排空的逻辑都已经写进代码,说明 NVIDIA 把"存量 device-plugin 集群原地迁移到 DRA"当作正式支持的路径。证据只覆盖本期 diff;08-01 期曾回退过同类设计,本期能否稳定进入下一个 release 还要看 v26.x 的发布说明。
- 共存模式下,driver 只能由 NVIDIADriver CRD 管理(准入策略禁止切回 ClusterPolicy 自管)。这意味着 ClusterPolicy 里的 driver 段会逐步让位给 NVIDIADriver CRD。证据只来自准入表达式和 values 注释,ClusterPolicy 类型定义本期没有改动。

## kubernetes-sigs/dra-driver-nvidia-gpu: b5d96570 -> 86fdd414
- 比较: b5d9657080170512c9fc8a2b6db2d897e0c0a837 -> 86fdd414 | ahead=23 | files=80 | Release: v0.5.1
- 主要 PR:https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1714 (FG Beta)、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1689 (VFIO 纳入 partitionable devices)、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1713 (toolkit 升到 v1.20.3)

### AI 总结重点(源码 diff 为据)
- **4 个 gate 改为默认开启,DynamicMIG 升 Beta 但仍默认关闭**。`defaultFeatureGates` 中,TimeSlicingSettings 和 MPSSupport(v0.2 起 Alpha)、DeviceMetadata、FabricManagerPartitioning(v0.5 起 Alpha)都追加了 `Default: true, Beta, 0.6`。DynamicMIG 追加的是 `Default: false, Beta`,注释说明开启后会销毁没有被 prepared claim 使用的 MIG 设备,会破坏静态 MIG。chart 的 RBAC 也相应改变:原来只有显式写了 `featureGates.MPSSupport: true` 才授予管理 MPS control daemon Deployment 的权限;现在通过新 helper `featureGateEnabled` 以默认值 `true` 兜底。也就是说,**默认安装下 kubelet plugin 就有了对 `apps/deployments` 的增删改权限**。
  <details><summary>代码依据 pkg/featuregates/featuregates.go / templates/rbac-kubeletplugin.yaml</summary>

  ```diff
   	MPSSupport: {
   		{ Default: false, PreRelease: featuregate.Alpha, Version: version.MajorMinor(0, 2) },
  +		{ Default: true,  PreRelease: featuregate.Beta,  Version: version.MajorMinor(0, 6) },
  +	// DynamicMIG stays disabled in Beta because enabling it destroys MIG
  +	// devices that no prepared claim uses, which breaks static MIG setups.
  +		{ Default: false, PreRelease: featuregate.Beta, Version: version.MajorMinor(0, 6) },
   	FabricManagerPartitioning: {
  +		{ Default: true,  PreRelease: featuregate.Beta,  Version: version.MajorMinor(0, 6) },
  -{{- if (and $.Values.resources.gpus.enabled (and $.Values.featureGates (and (hasKey $.Values.featureGates "MPSSupport") $.Values.featureGates.MPSSupport))) }}
  +{{- if and $.Values.resources.gpus.enabled (include "dra-driver-nvidia-gpu.featureGateEnabled" (dict "root" $ "gate" "MPSSupport" "default" true)) }}
  ```
  </details>
- **gate 之间的互斥和依赖放宽**:删掉了"DynamicMIG 与 PassthroughSupport 互斥"和"DeviceMetadata 必须依赖 PassthroughSupport"两条校验,只保留"PassthroughSupport 与 NVMLDeviceHealthCheck 互斥"。`newFabricManager` 不再先判断 gate 状态,改为根据是否用 mock NVML、是否检测到 NVSwitch 或 NVLink5 fabric 来决定是否初始化。文档也改为"默认开启,没有 FM 的节点自动跳过;要关闭需显式 `--set featureGates.FabricManagerPartitioning=false`"。
  <details><summary>代码依据 pkg/featuregates/featuregates.go / cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  -	if Enabled(DynamicMIG) && Enabled(PassthroughSupport) {
  -		return fmt.Errorf("feature gate %s is currently mutually exclusive with %s", DynamicMIG, PassthroughSupport)
  -	}
  -	if Enabled(DeviceMetadata) && !Enabled(PassthroughSupport) {
  -		return fmt.Errorf("feature gate %s requires %s to also be enabled", DeviceMetadata, PassthroughSupport)
  -	}
   func newFabricManager(nvdevlib *deviceLib, driver *root.Driver) (*fabricmanager.Manager, error) {
  -	if !featuregates.Enabled(featuregates.FabricManagerPartitioning) {
  -		return nil, nil
  -	}
  ```
  </details>
- **VFIO 直通改用 partitionable devices 的计数器做互斥(#1689)**:
  - 每块 GPU 的 SharedCounterSet 在 PassthroughSupport 开启时新增一个 `gpu-share` 计数器,值为 100。整卡 GPU 和 VFIO 设备各消耗 100;MIG 按"自身显存 / 整卡显存 × 100"消耗。因此同一块物理卡上的整卡、MIG、VFIO 三种形态由调度器通过计数器互斥。
  - 删除 `RemoveSiblingDevices`(Prepare 时从可分配表里撤下兄弟设备)以及 Prepare 后的 `publishResources`,设备不再因 Prepare/Unprepare 被临时撤下。
  - 拆分 ResourceSlice(`shouldUseSplitResourceSlices`)的判断条件从只看 DynamicMIG 扩大为 DynamicMIG 或 PassthroughSupport。
  - 新增 slice checkpoint(`slice-cp.lock`,按 PCI BusID 缓存 Slice),用来在 GPU 已绑定到 vfio、NVML 看不到这块卡时,仍能发布原来的 Slice。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/partitions.go / allocatable.go / driver.go / resourceslice.go</summary>

  ```diff
  +	if featuregates.Enabled(featuregates.PassthroughSupport) {
  +		counters = addCountersForGpuShare(counters, 100)
  +	}
  +		counters = addCountersForGpuShare(counters, calculateGpuShare(memory.Value(), totalMemory.Value()))
  +func (v *VfioDeviceInfo) PartConsumesCounters() []resourceapi.DeviceCounterConsumption {
  +		CounterSet: counterSetName,
  +		Counters:   addCountersForGpuShare(counters, 100),
  +	counters["gpu-share"] = resourceapi.Counter{Value: *resource.NewQuantity(gpuShare, resource.BinarySI)}
  -func (d *PerGPUAllocatableDevices) RemoveSiblingDevices(device *AllocatableDevice) {
  -	if featuregates.Enabled(featuregates.PassthroughSupport) {
  -		// Re-advertise updated resourceslice after preparing devices.
  -		if err = d.publishResources(ctx, d.state.config); err != nil {
  +	if featuregates.Enabled(featuregates.DynamicMIG) || featuregates.Enabled(featuregates.PassthroughSupport) {
  +		useSplitSlices, err = shouldUseSplitResourceSlices(config.clientsets.Core)
  +	if featuregates.Enabled(featuregates.PassthroughSupport) {
  +		cs, ok := checkpointedSlices[pciBusID]
  +		if ok {
  +			return cs
  ```
  </details>
- **Prepare 增加跨 claim 的形态冲突校验**。`validateNoOverlappingPreparedDevices` 新增检查:请求的设备如果和其他已完成 Prepare 的 claim 中的设备属于同一块物理 GPU(PCI BusID 相同)但类型不同,就拒绝。例如 `gpu-0` 已被占用时,再请求 `gpu-0-mig-1g5gb-0-0` 会失败。这是计数器之外的节点侧第二道防线。另外,静态 MIG 设备不参与 partitionable 模型;节点上存在静态 MIG 时,不发布 VFIO 设备(e1a9bee)。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  +			// Check if requested device shares the same parent PCI Bus ID as any of the prepared devices.
  +			for name, preparedDev := range preparedDeviceAllocatables {
  +				if requestedDev.GetGPUPCIBusID() != preparedDev.GetGPUPCIBusID() {
  +					continue
  +				}
  +				// Eg: `gpu-0` and `gpu-0-mig-1g5gb-0-0` cannot both be requested.
  +				if requestedDev.Type() != preparedDev.Type() {
  +					return fmt.Errorf("requested device %s has conflicting configuration with device %s in already prepared claim %s", ...)
  ```
  </details>
- NVML 会话方面:删除了"DynamicMIG 开启时使用长连接 NVML 会话"的分支(`ensureNVML` 不再对 DynamicMIG 做 no-op),不再缓存 `devhandleByUUID`;新增 `GPUIndexer`,在 GPU 来回切换 vfio 时保持 `gpu-N` 的编号稳定(由 d2ea265、4e72bfb、9e675fe 等提交组成)。(hunk 被截断,没有覆盖 indexer.go 全文。)
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/nvlib.go</summary>

  ```diff
  +	gpuIndexer        GPUIndexer
  -	devhandleByUUID   map[string]nvml.Device
  -	if featuregates.Enabled(featuregates.DynamicMIG) {
  -		klog.V(1).Infof("DynamicMIG enabled: initialize long-lived NVML session")
  -		if err := d.Init(); err != nil {
  ```
  </details>

### 后续发展方向 [AI]
- 时间切片和 MPS 在 DRA 路径上改为默认开启,意味着在 DRA 主线中,GPU 软共享不再需要额外开关。加上 gpu-operator 本期的按节点选栈,"time-slicing/MPS 从 device-plugin 迁到 DRA"在两侧代码上都已经就绪。证据边界:只看了 gate 默认值和 RBAC,没有查 MPS/time-slicing 本身的实现在本期有没有改动。
- 整卡、MIG、VFIO 共用一个 `gpu-share` 计数器,说明 NVIDIA 想用同一套 DRA 计数器统一"容器整卡 / MIG / KubeVirt 直通"三种形态,而不是由 kubelet plugin 自己维护状态做互斥。静态 MIG 仍然被排除在外,DynamicMIG 也仍默认关闭,所以短期内 MIG 还要靠 mig-parted 静态切分加 device-plugin。

## NVIDIA/nvidia-container-toolkit: b0345496 -> 9e546dbd
- 比较: b03454968902153b8f0a23d8066f1eaf29b65eb8 -> 9e546dbd | ahead=12 | files=72 | Release: v1.20.3(新发布,patch 版本)
- main 分支本期实质内容只有一条:e2e 矩阵加入 R620 驱动分支(注释写明是 LTS 分支,2029 年 9 月 EOL),https://github.com/NVIDIA/nvidia-container-toolkit/pull/2292 。其余都是依赖升级:runc 1.5.2→1.6.0、CDI 1.1.1→1.1.2、go-nvlib 0.13.0→0.14.0、go-nvml 0.13.4-1→0.13.5-0。
- v1.20.3 从 release-1.20 分支切出,下面结论基于 v1.20.2...v1.20.3 的 compare(ahead=46):https://github.com/NVIDIA/nvidia-container-toolkit/releases/tag/v1.20.3

### AI 总结重点(源码 diff 为据)
- **修复 user namespace(`hostUsers: false`)Pod 在 CDI 模式下启动失败的问题**。v1.20.2 在 CDI spec 中加入了 `void` 卷挂载设备,用来防止重复注入,但这会导致 `MOUNT_ATTR_IDMAP on /dev/null` 失败。v1.20.3 撤回了这个做法,改为在 `CUDA.VisibleDevices()` 中判断:环境变量里显式写了 `void` 或 `none` 时,跳过卷挂载形式的设备请求。生成的 CDI spec 依靠 `NVIDIA_VISIBLE_DEVICES=void` 防止重复注入。手动生成过 CDI spec 的用户需要重新生成。
  <details><summary>代码依据 internal/config/image/cuda_image.go</summary>

  ```diff
  -	volumeMountDeviceVoid = "void"
  -	if i.acceptDeviceListAsVolumeMounts {
  +	// This is relied upon by generated CDI specs, which set
  +	// NVIDIA_VISIBLE_DEVICES=void to avoid duplicate device injection.
  +	if i.acceptDeviceListAsVolumeMounts && !i.voidRequestedByEnvVar() {
  +func (i CUDA) voidRequestedByEnvVar() bool {
  +			if d == "void" || d == "none" {
  ```
  </details>
- **CDI refresh 服务增加 `CAP_CHOWN`**。驱动参数 `NVreg_DeviceFileGID` 设为非 0 组时(例如 SUSE 的驱动包),原来开机生成 CDI spec 会失败。另外,GDS 发现逻辑把挂载范围从 `/run/udev` 收窄为 `/run/udev/data`。
  <details><summary>代码依据 deployments/systemd/nvidia-cdi-refresh.service / internal/discover/gds.go</summary>

  ```diff
  -CapabilityBoundingSet=CAP_SYS_MODULE CAP_SYS_ADMIN CAP_MKNOD
  +CapabilityBoundingSet=CAP_SYS_MODULE CAP_SYS_ADMIN CAP_MKNOD CAP_CHOWN
  -		[]string{"/run/udev"},
  +		[]string{"/run/udev/data"},
  ```
  </details>

### 后续发展方向 [AI]
- user namespace Pod 是 K8s 隔离加固的方向。toolkit 为此撤回了 v1.20.2 的 void 挂载方案,说明 CDI 路径在 userns 场景下还在修补。device-plugin 和 dra-driver 本期都把依赖升到了 v1.20.3。证据只覆盖 release 分支的 diff;main 分支上 1.21.0 的内容还没发 RC,没有展开。

## kai-scheduler/KAI-Scheduler: 8d9ef6e3 -> c9e7442e
- 比较: 8d9ef6e3d6a9174602fe2041b5257ae6089e2373 -> c9e7442e | ahead=1 | files=13 | Release: v0.19.2
- https://github.com/kai-scheduler/KAI-Scheduler/pull/2988

### AI 总结重点(源码 diff 为据)
- **新增独立的 Node.js 子项目 `headlamp-plugin/`**:在 Headlamp 侧栏注册 "KAI Scheduler" 分区,目前只有一个空的落地页。README 规划了 Queues(`/kai/queues`,集群级)和 PodGroups(`/kai/podgroups/:namespace/:name`,命名空间级)两个视图。README 明确要求这个目录不引用仓内的 Go 代码,以便将来拆成独立仓库;另外提到 "KAI Resource Management" 在独立仓库 `kai-scheduler/kai-resource-management` 中有自己的 Headlamp 插件。CI(`on-pr.yaml`)新增 `Headlamp Plugin Build` 任务。
  <details><summary>代码依据 headlamp-plugin/README.md</summary>

  ```diff
  +This plugin shows only KAI Scheduler resources. KAI Resource Management has its
  +own plugin in
  +[kai-scheduler/kai-resource-management](https://github.com/kai-scheduler/kai-resource-management/tree/main/headlamp-plugin),
  +This is a scaffold: the sidebar section and an empty landing page, with no
  +resource views yet.
  +| Queues    | `src/queues/`    | `/kai/queues`, `/kai/queues/:name`                  |
  +| PodGroups | `src/podgroups/` | `/kai/podgroups`, `/kai/podgroups/:namespace/:name` |
  ```
  </details>

### 后续发展方向 [AI]
- KAI 在补可视化运维面(Queue 配额和 PodGroup 状态),而且选择挂到 Headlamp(kubernetes-sigs 的通用控制台)上,而不是做自研 UI。证据只有脚手架和 README,还没有任何视图代码;`kai-resource-management` 仓库这次没有抓取。

## NVIDIA/k8s-device-plugin: 0d4fcb46 -> 8c016868
- 比较: 0d4fcb466492f3c841d5c4196bf6b2a74aa82be0 -> 8c016868 | ahead=39 | files=300(API 截断) | Release: v0.20.2
- **大区间概览,未逐文件读代码**。helper 因为 vendor 改动太多落入了 OVERVIEW 模式;实际 39 个提交中,去掉 Merge 后只有两条不是 bump:`chore: fix modernize lint issues` 和 dependabot 配置合并。补拉了去掉 vendor 后的文件列表和 go.mod:
  - 依赖升级:k8s.io 0.36.3→0.37.4;NFD 的 Go 依赖和 Helm 子 chart 都从 0.19.0 升到 0.20.1(`Chart.yaml` 中 `node-feature-discovery` 的 version);toolkit 升到 v1.20.3;CDI 升到 1.1.2;grpc 升到 1.86.0;`go` 指令从 1.26.0 升到 1.27。
  - `internal/rm` 和 `internal/lm` 的改动是 lint 层面的复合字面量写法改写(字段直接写在 `Device{ID: ...}` 和 `NodeFeature{Name: ...}` 里,不再嵌套 `pluginapi.Device{}` / `ObjectMeta{}`),没有改变行为。
- 证据:https://github.com/NVIDIA/k8s-device-plugin/commit/c50b76b42c 、https://github.com/NVIDIA/k8s-device-plugin/commit/1446b724f3

## 本期无实质改动(折叠)
- NVIDIA/DCGM:1af5aebc,无新提交
- NVIDIA/dcgm-exporter:517dd340,无新提交
- NVIDIA/gpu-driver-container:7f473201,无新提交
- NVIDIA/mig-parted:264f34e5 -> d360ee8e,只有 2 个提交("Bump toolkit to latest SHA on main" 及其 Merge),仅改了 `deployments/devel/go.mod/sum`,已逐条核对标题

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/DCGM sha=1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54 branch=master release=— scanned=2026-12-16 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-16 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-16 -->
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=f314cf5bdefdca6d13f3b0dba9a2d5a805f7f376 branch=main release=v26.7.3 scanned=2026-12-16 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=8c0168688f50333f8216c9a878a790ce8c256720 branch=main release=v0.20.2 scanned=2026-12-16 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=d360ee8e1132d221cc81664620365f3a736bdd2d branch=main release=v0.15.2 scanned=2026-12-16 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=9e546dbd9b909f516a4d9b0760c49c88fe1206c3 branch=main release=v1.20.3 scanned=2026-12-16 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=c9e7442e1a11e40cb64921c868ab509c36808525 branch=main release=v0.19.2 scanned=2026-12-16 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=86fdd414e2ad4cba6414fc47abd1d67feeab3f13 branch=main release=v0.5.1 scanned=2026-12-16 -->
