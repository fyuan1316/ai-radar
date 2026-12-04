# NVIDIA 算力栈 diff 雷达 2026-12-05

## 摘要
- **gpu-operator 修了驱动升级状态机的两个选择问题,并收紧了 Node 事件触发**:① ClusterPolicy 路径的升级控制器原来按 `app=nvidia-driver-daemonset` 选驱动 DaemonSet;OpenShift 启用 DTK 时改用 DTK 标识标签。现在两种情况统一按 `app.kubernetes.io/component=nvidia-driver` 选,并通过 vendored k8s-operator-libs 新增的 `BuildState(..., filters ...DaemonSetFilter)` 排除 NVIDIADriver CR 拥有的 DaemonSet。目的是不让 NVIDIADriver 留下的、正在终止的 Pod 卡住 ClusterPolicy 的 Pod 数量校验(#3129)。② NVIDIADriver 控制器的 Node Update 谓词从"带 GPU 标签且任意标签变了就全量 reconcile"收窄为只看三类变化:GPU 标签有无、`DriverNodeLabelKeys()` 白名单里的标签(OS/内核/OSTree NFD 标签、`gpu.deploy.driver` 等)、各 NVIDIADriver 的 `nodeSelector` 键(#3305)。另外,容器运行时探测改从 manager 缓存读 Node,并按节点名排序;预编译驱动不再查运行时(#3307)。
- **gpu-driver-container 新增 `LOCAL_DRIVER` 构建开关,可以离线构建驱动镜像**:6 个 OS(ubuntu22.04/24.04/26.04、rhel8/9/10)的 Dockerfile 都改成多阶段 `local-driver-${LOCAL_DRIVER}` 选源。设为 `true` 时,从 `drivers/` 取 `.run` 安装包和 `nvidia-driver-local-repo-*` deb/rpm 仓库包,跳过 `download_installer` 和 CUDA 网络仓库,fabricmanager/nscq/imex 等附加包从本地仓库安装,装完后卸载这个仓库包(#1094)。
- **调度和 DRA 层**:KAI 修了 JobSet 用 `dependsOn` 时 gang 永远调度不上的问题,root `minSubGroup` 改为"不带 dependsOn 的 replicatedJob 数"(#2303);KAI 还新增 9 个队列需求、上限、不可抢占占用 gauge 和 `pod_group_time_to_first_allocation_seconds` 直方图(#2310)。dra-driver 的 compute-domain 控制器工作队列改为按 key 入队:事件合并,过期的重试不再重放旧对象,公开方法 `Enqueue`/`EnqueueRaw` 已删除(#1678)。toolkit 和 device-plugin 只有 CI 改动,dcgm-exporter/DCGM/mig-parted 无新提交。没有任何仓改到 CRD(包括 `clusterpolicy_types.go`)。

## 当日重要改变
五类官方信号都没有命中:
- `[API/CRD变更]`:各仓改动文件都不在 `_types.go`/`config/crd`/`apis/`/`/crds/` 下,`api/nvidia/v1/clusterpolicy_types.go` 未改动。
- `[版本跨档]`:9 个仓的 Release 都和上期相同。KAI 的 releases 列表里最大 semver 仍是 v0.19.1。
- `[弃用/移除]`、`[架构方向]`、`[新能力]`:没有提交标题命中,也没有新增顶层 package 或 proposal。

需要知道的行为变更(不属于官方信号,单独列出):
- NVIDIA/gpu-operator [行为变更·OpenShift] ClusterPolicy 驱动升级选 DaemonSet 的 selector 从 app/DTK 标签换成 `app.kubernetes.io/component=nvidia-driver`,并排除 NVIDIADriver 拥有的 DaemonSet。如果有自定义 DaemonSet 也带这个 component 标签,今后会被纳入升级状态。 https://github.com/NVIDIA/gpu-operator/pull/3129
- NVIDIA/gpu-operator [行为变更] NVIDIADriver 控制器不再因为 GPU 节点上无关标签的变化触发全量 reconcile;反过来,节点失去 GPU 标签现在也会触发 reconcile(旧谓词要求新标签里还有 GPU 标签)。 https://github.com/NVIDIA/gpu-operator/pull/3305
- kubernetes-sigs/dra-driver-nvidia-gpu [移除导出方法] `pkg/workqueue` 删除 `WorkQueue.Enqueue`/`EnqueueRaw`,只保留带 key 的入队方式。这是内部包,但路径在 `pkg/` 下,外部 import 的代码会编译失败。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1678

## NVIDIA/gpu-operator: 08d41fdd -> f90dc80d
- 比较: 08d41fdd864aa6283fb222794d78f22cea18f7cd -> f90dc80d | ahead=11 | files=22 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/08d41fdd864aa6283fb222794d78f22cea18f7cd...f90dc80d727395a7a51833b4a11e2fdac1205931
- 有代码改动的 PR:#3129 https://github.com/NVIDIA/gpu-operator/pull/3129 ,#3305 https://github.com/NVIDIA/gpu-operator/pull/3305 ,#3307 https://github.com/NVIDIA/gpu-operator/pull/3307 。#3182 只改 README(社区会议信息)。

### AI 总结重点(源码 diff 为据)
- **`reconcileClusterPolicyDriverUpgrades` 换了选择 DaemonSet 的 selector,并加了 owner 过滤**:原来的逻辑是,默认用 `DriverLabelKey/Value`(app=nvidia-driver-daemonset);OpenShift 启用 DTK 时,DTK 会按 RHCOS 版本改写 app 标签,所以改用 `ocpDriverToolkitIdentificationLabel`。现在两种情况统一用 `AppComponentLabelKey: DriverAppComponentLabelValue`(HEAD 中定义为 `app.kubernetes.io/component` = `nvidia-driver`)。新测试 `TestTransformOpenShiftDriverToolkitKeepsComponentLabel` 断言:DTK 改写 app 标签之后,component 标签仍然保留。同时向 `BuildState` 传入 `!isOwnedByNVIDIADriver(ds)` 过滤器(controller owner 的 APIVersion 为 `nvidia.com/v1alpha1`、Kind 为 NVIDIADriver 时排除)。原因是 NVIDIADriver 路径的 DaemonSet 也带同一个 component 标签(HEAD 第 236 行 NVIDIADriver 升级路径本来就用它),从 NVIDIADriver 切回 ClusterPolicy 后,残留 DaemonSet 中正在终止的 Pod 会让 Pod 数量校验失败,升级卡住。
  <details><summary>代码依据 controllers/upgrade_controller.go</summary>

  ```diff
  -	if clusterPolicyCtrl.openshift != "" && clusterPolicyCtrl.ocpDriverToolkit.enabled {
  -		driverLabelKey = ocpDriverToolkitIdentificationLabel
  -		driverLabelValue = ocpDriverToolkitIdentificationValue
  -	}
  -	driverLabel = map[string]string{driverLabelKey: driverLabelValue}
  -	state, err := r.StateManager.BuildState(ctx, r.OperatorNamespace,
  -		driverLabel)
  +	// The app label is renamed per RHCOS version on OpenShift DTK DaemonSets, so select on the
  +	// component label, which every ClusterPolicy driver DaemonSet carries unchanged.
  +	driverLabel := map[string]string{AppComponentLabelKey: DriverAppComponentLabelValue}
  +	// Leftover NVIDIADriver DaemonSets share this label. Exclude them before
  +	// pod-count validation, since their terminating pods can outlive the desired count.
  +	state, err := r.StateManager.BuildState(ctx, r.OperatorNamespace, driverLabel,
  +		func(ds *appsv1.DaemonSet) bool {
  +			return !isOwnedByNVIDIADriver(ds)
  +		},
  +	)
  ```
  </details>
- **k8s-operator-libs 升级(`20261020…42ee2fff` → `20261123…f43251ef`),`BuildState` 加了可变参数 `filters ...DaemonSetFilter`**:按 label 列出 DaemonSet 之后、比较期望 Pod 数之前,任何一个 filter 返回 false 就把该 DaemonSet 从 map 删除。注释写明:没有 controller 的 Pod 始终保留。不传 filter 时行为和原来一样。
  <details><summary>代码依据 vendor/github.com/NVIDIA/k8s-operator-libs/pkg/upgrade/upgrade_state.go</summary>

  ```diff
  -	driverLabels map[string]string) (*ClusterUpgradeState, error) {
  +	driverLabels map[string]string, filters ...DaemonSetFilter) (*ClusterUpgradeState, error) {
  ...
  +	// Unrelated DaemonSets may be scaling down or terminating. Exclude them before
  +	// comparing desired pod counts so they cannot block the caller's upgrades.
  +	for uid, ds := range daemonSets {
  +		for _, filter := range filters {
  +			if filter != nil && !filter(ds) {
  +				delete(daemonSets, uid)
  +				break
  +			}
  +		}
  +	}
  ```
  </details>
- **NVIDIADriver 控制器的 Node Update 谓词收窄,改为白名单**:旧逻辑是 `hasGPULabels(newLabels) && !maps.Equal(new, old)`,也就是 GPU 节点上任何标签变化(包括 NFD 周期性更新的各种 feature 标签)都会让所有 NVIDIADriver 入队。新的 `nodeUpdateRequiresReconcile` 只在三种情况返回 true:① GPU 标签有无发生翻转(旧逻辑漏了"失去 GPU 标签"这种情况);② `state.DriverNodeLabelKeys()` 中的键变化,包括 `GPUPresentLabel`、`NVIDIADriverOwnerLabel`、`nvidia.com/gpu.deploy.driver`、`nvidia.com/gpu.deploy.vgpu-manager`,以及 NFD 的 OS ID/VERSION_ID/主版本/内核/OSTree 标签;③ 任意 NVIDIADriver(包括正在删除的)`spec.nodeSelector` 中的键变化。List NVIDIADriver 失败时放行(fail-open)。`getNodePools` 的注释新增约束:新读的 Node 标签必须登记到这个白名单,否则不会触发 reconcile。`NodeLabelingReconciler` 原来内联的 selector 比较逻辑抽成共享函数 `nvidiaDriverSelectorLabelsChanged`,该调用点传 `includeDeleting=false`,行为保持不变。
  <details><summary>代码依据 controllers/nvidiadriver_controller.go / internal/state/nodepool.go</summary>

  ```diff
   		UpdateFunc: func(e event.TypedUpdateEvent[*corev1.Node]) bool {
  -			needsUpdate := hasGPULabels(newLabels) && !maps.Equal(newLabels, oldLabels)
  -			return needsUpdate
  +			return r.nodeUpdateRequiresReconcile(ctx, e.ObjectOld, e.ObjectNew)
   		},
  ...
  +	if (!oldHasGPU && !newHasGPU) || maps.Equal(oldLabels, newLabels) {
  +		return false
  +	}
  +	if oldHasGPU != newHasGPU {
  +		return true
  +	}
  +	for _, key := range state.DriverNodeLabelKeys() {
  +		if labelChanged(oldLabels, newLabels, key) {
  ...
  +	changed, err := nvidiaDriverSelectorLabelsChanged(ctx, r.Client, oldLabels, newLabels, true)
  +	if err != nil {
  +		logger.Error(err, "failed to list NVIDIADrivers for node label update")
  +		return true
  +	}
  +func DriverNodeLabelKeys() []string {
  +	return []string{
  +		consts.GPUPresentLabel,
  +		consts.NVIDIADriverOwnerLabel,
  +		"nvidia.com/gpu.deploy.driver",
  +		"nvidia.com/gpu.deploy.vgpu-manager",
  +		nfdOSReleaseIDLabelKey, nfdOSVersionIDLabelKey, nfdOSVersionIDMajorLabelKey,
  +		nfdKernelLabelKey, nfdOSTreeVersionLabelKey,
  ```
  </details>
- **容器运行时探测改从缓存读 Node,预编译驱动跳过探测**:`clusterinfo` 新增 `WithClient(ctrlclient.Reader)` 选项,`main.go` 传入 `mgr.GetClient()`。`getContainerRuntime` 不再每次 `corev1client.NewForConfig` 后直连 apiserver List Node,改为读缓存,并按 `metav1.Name` 排序后再遍历,运行时判定结果稳定可复现(原来取决于 List 的返回顺序)。`stateDriver.getManifestObjects` 只在 `!cr.Spec.UsePrecompiledDrivers()` 时取一次运行时,存进 `driverRuntimeSpec.ContainerRuntime`。`getDriverAdditionalConfigs` 不再接收 `clusterinfo.Interface`,也不再按每个 node pool 重复调用 `GetContainerRuntime/GetOpenshiftVersion`,RHEL/SLES 订阅挂载的判定改读 `runtimeSpec`。
  <details><summary>代码依据 controllers/clusterinfo/clusterinfo.go / internal/state/driver.go</summary>

  ```diff
  -	list, err := k8sClient.Nodes().List(ctx, metav1.ListOptions{
  -		LabelSelector: labels.SelectorFromSet(nodeSelector).String(),
  -	})
  +	list := &corev1.NodeList{}
  +	err = client.List(ctx, list, ctrlclient.MatchingLabels{consts.GPUPresentLabel: "true"})
  +	slices.SortFunc(list.Items, func(a, b corev1.Node) int {
  +		return strings.Compare(a.Name, b.Name)
  +	})
  ...
  +	if !cr.Spec.UsePrecompiledDrivers() {
  +		runtimeSpec.ContainerRuntime, err = clusterInfo.GetContainerRuntime()
  +	}
  -		renderData.AdditionalConfigs, err = s.getDriverAdditionalConfigs(ctx, cr, clusterInfo, nodePool)
  +		renderData.AdditionalConfigs, err = s.getDriverAdditionalConfigs(ctx, cr, runtimeSpec, nodePool)
  ```
  </details>

### 后续发展方向 [AI]
- **ClusterPolicy 和 NVIDIADriver 两条驱动管理路径在加固并存与切换**:本期三个 PR 都在处理"两套 CR 共用标签和 Node 事件"带来的干扰:upgrade 控制器按 owner 区分 DaemonSet;Node 谓词显式检查各 NVIDIADriver 的 selector 冲突,e2e 新增 `test_selector_label_conflict_status_on_single_gpu_node`,断言 "multiple NVIDIADrivers match the same node"。可以看出 NVIDIA 在为"按节点池多驱动版本(NVIDIADriver)"取代单一 ClusterPolicy 驱动铺路,同时保证两者能共存、能来回迁移。证据只覆盖控制器和升级库,没有看到 ClusterPolicy 驱动字段的弃用标记。
- **控制面降负载**:白名单谓词加缓存读 Node,针对的是大集群里 NFD 标签抖动引起的 reconcile 风暴。这类控制器以后新增读取 Node 标签时,必须同步登记到 `DriverNodeLabelKeys`,否则会出现静默不触发 reconcile 的回归。

## NVIDIA/gpu-driver-container: 9747c55b -> 86e09d34
- 比较: 9747c55b03d85700074b8052c9119a637bbbe1df -> 86e09d34 | ahead=2 | files=14 | Release: —
- https://github.com/NVIDIA/gpu-driver-container/compare/9747c55b03d85700074b8052c9119a637bbbe1df...86e09d3497b78790c94799f3b78e74c93504557b
- PR #1094 https://github.com/NVIDIA/gpu-driver-container/pull/1094

### AI 总结重点(源码 diff 为据)
- **Dockerfile 改用多阶段选择驱动来源**:新增 `ARG LOCAL_DRIVER=false`(Makefile 用 `LOCAL_DRIVER ?= false` 透传 `--build-arg`),增加 `local-driver-amd64/arm64`(`FROM scratch`,COPY `drivers/NVIDIA-Linux-<arch>-${DRIVER_VERSION}.run` 和 `nvidia-driver-local-repo-<os>-${DRIVER_VERSION}_*_<arch>.deb|rpm`)以及 `local-driver-false`(原样 COPY `drivers/`)三个 stage,通过 `FROM local-driver-${LOCAL_DRIVER} AS drivers` 二选一。原来的 `ADD drivers drivers/` 改为 `COPY --from=drivers`。`download_installer` 的条件加了 `&& LOCAL_DRIVER != true`。`extra_pkgs_install` 用 `RUN --mount=type=bind,from=drivers,target=/tmp/local-driver` 挂载本地仓库包,仓库包不会留在镜像层。`.gitignore` 新增 `*.run/*.deb/*.rpm`。ubuntu22.04/24.04/26.04、rhel8/9/10 共 6 个 OS 目录都做了同样的改动(rhel8/rhel10/ubuntu24.04/ubuntu26.04 的 hunk 被 helper 截断,依据文件列表和 commit 说明判断改动形态相同)。
  <details><summary>代码依据 ubuntu22.04/Dockerfile</summary>

  ```diff
  +FROM scratch AS local-driver-amd64
  +ARG DRIVER_VERSION
  +COPY drivers/NVIDIA-Linux-x86_64-${DRIVER_VERSION}.run /drivers/
  +COPY drivers/nvidia-driver-local-repo-ubuntu2204-${DRIVER_VERSION}_*_amd64.deb /local-repo/
  +FROM local-driver-${TARGETARCH} AS local-driver-true
  +FROM scratch AS local-driver-false
  +COPY drivers/ /drivers/
  +FROM local-driver-${LOCAL_DRIVER} AS drivers
  ...
  -ADD drivers drivers/
  -RUN if [ "$DRIVER_TYPE" != "vgpu" ]; then \
  +COPY --from=drivers /drivers/ drivers/
  +RUN if [ "$DRIVER_TYPE" != "vgpu" ] && [ "$LOCAL_DRIVER" != "true" ]; then \
       cd drivers && \
       /tmp/install.sh download_installer; fi
  -RUN /tmp/install.sh extra_pkgs_install
  +RUN --mount=type=bind,from=drivers,target=/tmp/local-driver \
  +    /tmp/install.sh extra_pkgs_install
  ```
  </details>
- **install.sh 新增本地仓库包的装/卸流程,`setup_cuda_repo` 在本地模式下直接 return**:`setup_local_driver_repo` 要求 `/tmp/local-driver/local-repo/` 下恰好有一个 deb/rpm,否则 `exit 1`。Ubuntu 用 `dpkg -i` 安装,并把 `nvidia-driver-local-*-keyring.gpg` 拷到 `/usr/share/keyrings/`;RHEL 用 `rpm -i`。`remove_local_driver_repo` 在 fabricmanager/nscq/nvsdm/nvlink5/imex 装完后 purge 仓库包、删 keyring 和 `/var/<pkg>`。`extra_pkgs_install` 顺便从嵌套 `if != vgpu` 改为提前 `return 0`,vGPU 路径的行为没有变化。
  <details><summary>代码依据 ubuntu22.04/install.sh / rhel9/install.sh</summary>

  ```diff
   setup_cuda_repo() {
  +    if [ "$LOCAL_DRIVER" = "true" ]; then
  +        return 0
  +    fi
  +setup_local_driver_repo() {
  +  debs=(/tmp/local-driver/local-repo/*.deb)
  +  if [ "${#debs[@]}" -ne 1 ] || [ ! -f "${debs[0]}" ]; then
  +    echo "LOCAL_DRIVER=true but expected exactly one local driver repo package ..." >&2
  +    exit 1
  +  fi
  +  LOCAL_DRIVER_REPO_PKG=$(dpkg-deb -f "${debs[0]}" Package)
  +  dpkg -i "${debs[0]}"
  ...
  +  if [ "$LOCAL_DRIVER" = "true" ]; then
  +    remove_local_driver_repo
  +  fi
  (rhel9: rpms=(/tmp/local-driver/local-repo/*.rpm) ... rpm -i "${rpms[0]}" ... rpm -e "${LOCAL_DRIVER_REPO_PKG}")
  ```
  </details>

### 后续发展方向 [AI]
- **驱动容器化开始补"离线/自带驱动包"构建链**:这是 OS 矩阵之外的另一个维度,驱动来源从"只能从 NVIDIA CDN/CUDA 仓库拉"变成"可以用本地 .run 加本地仓库包"。适用于离线环境、合规审计后的驱动包、内部镜像仓库。证据只覆盖构建侧,gpu-operator 侧(NVIDIADriver/ClusterPolicy)没有对应字段改动,运行时拉取预编译镜像的逻辑不变。

## kubernetes-sigs/dra-driver-nvidia-gpu: cf3baf81 -> 7e6200c1
- 比较: cf3baf81ab4036742dee153cddfae9fc9210ff0b -> 7e6200c1 | ahead=3 | files=5 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/cf3baf81ab4036742dee153cddfae9fc9210ff0b...7e6200c16fb34eece99fbe497bbf1b80b3c6ab9e
- PR #1678 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1678 (修 issue #1587 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/issues/1587 )

### AI 总结重点(源码 diff 为据)
- **工作队列的元素从 `*WorkItem` 改成字符串 key**:`EnqueueRawWithKey` 把最新操作写进 `activeOps[key]`(覆盖尚未执行的旧操作,包括 callback),然后 `queue.Add(key)`,不再是 `AddRateLimited(workItem)`。所以同一个 key 的多次事件会合并,新事件不消耗重试 token,也不会把下一次重试的退避时间往后推。`Enqueue`/`EnqueueRaw`(不带 key、每个事件独立入队)被删除,`EnqueueWithKey` 改为 DeepCopy 之后委托给 `EnqueueRawWithKey`。
  <details><summary>代码依据 pkg/workqueue/workqueue.go</summary>

  ```diff
  -func (q *WorkQueue) EnqueueRaw(obj any, callback func(ctx context.Context, obj any) error) {
  -func (q *WorkQueue) Enqueue(obj any, callback func(ctx context.Context, obj any) error) {
  ...
   func (q *WorkQueue) EnqueueRawWithKey(obj any, key string, callback func(ctx context.Context, obj any) error) {
   	q.Lock()
  -	q.activeOps[key] = workItem
  -	q.queue.AddRateLimited(workItem)
  -	q.Unlock()
  +	defer q.Unlock()
  +	q.activeOps[key] = &WorkItem{Key: key, Object: obj, Callback: callback}
  +	// Queue the key instead of the operation, so that repeated events coalesce
  +	// and keep the key's retry history. Only failed reconciliations consume
  +	// retry tokens; a fresh event must not push out the next attempt.
  +	q.queue.Add(key)
  ```
  </details>
- **`processNextWorkItem` 处理过期重试和"处理期间来了新事件"两种情况**:每次出队时从 `activeOps[key]` 取最新操作;取不到就说明之前已经由 watch 事件成功 reconcile 过,直接 `Forget(key)`,不再重放旧对象。原来旧的 `WorkItem` 本身在队列里,过期重试仍会执行(旧代码注释承认这一点,寄希望于业务逻辑能容忍)。reconcile 结束后,如果 `activeOps[key]` 已被新操作替换,就直接 return,既不重试也不重置退避,由 `Done` 调度最新操作。只有成功时才 `delete + Forget`。
  <details><summary>代码依据 pkg/workqueue/workqueue.go</summary>

  ```diff
  -	workItem, ok := item.(*WorkItem)
  +	key, ok := item.(string)
  +	workItem := q.activeOps[key]
  +	if workItem == nil {
  +		// A delayed retry can arrive after a watch event already caused
  +		// this key to reconcile successfully. Do not replay the old object.
  +		q.queue.Forget(key)
  +		return
  +	}
  ...
  +	if q.activeOps[key] != workItem {
  +		// Enqueue marked this key dirty while we were reconciling. ...
  +		return
  +	}
  +	if err != nil {
  +		q.queue.AddRateLimited(key)
  +		return
  +	}
  +	delete(q.activeOps, key)
  +	q.queue.Forget(key)
  ```
  </details>
- **ComputeDomain 和 DaemonSet 的 informer 改用带类型前缀的 key**:两者共用一个队列,`enqueue` 分别使用 `"computedomain/"+ns/name` 和 `"daemonset/"+ns/name`,避免同名的不同类型对象互相覆盖。
  <details><summary>代码依据 cmd/compute-domain-controller/computedomain.go</summary>

  ```diff
  -		AddFunc: func(obj any) {
  -			m.config.workQueue.Enqueue(obj, m.onAddOrUpdate)
  -		},
  +		AddFunc: m.enqueue,
  ...
  +	// ComputeDomains and DaemonSets share a queue, so namespace/name alone
  +	// would let events for different kinds supersede each other.
  +	m.config.workQueue.EnqueueWithKey(obj, "computedomain/"+key, m.onAddOrUpdate)
  ```
  </details>

### 后续发展方向 [AI]
- **ComputeDomain(多节点 NVLink/IMEX)控制器在为规模化做稳态修正**:原来每个事件都独立入队,大量 Update 会堆积对旧对象的重放,在退避中相互挤占。改成 key 合并后,控制器语义回到标准 controller-runtime 的 level-triggered 模型。证据只覆盖 compute-domain 控制器,gpu-kubelet-plugin 侧的队列用法本期没有改动。

## kai-scheduler/KAI-Scheduler: cb38544b -> 80fdef63
- 比较: cb38544bcc355206becaa5d71f828574a496c2b7 -> 80fdef63 | ahead=2 | files=14 | Release: v0.19.1(releases 列表最大 semver 也是 v0.19.1)
- https://github.com/kai-scheduler/KAI-Scheduler/compare/cb38544bcc355206becaa5d71f828574a496c2b7...80fdef6373cedf3cec052b2942b8da82bce576db
- #2303 https://github.com/kai-scheduler/KAI-Scheduler/pull/2303 ,#2310 https://github.com/kai-scheduler/KAI-Scheduler/pull/2310

### AI 总结重点(源码 diff 为据)
- **JobSet `dependsOn` 不再让 gang 永远调度不上**:`computePodGroupMinSubGroup` 在读 startupPolicy 之前先检查 `jobSetUsesDependsOn`。只要任一 replicatedJob 有非空 `dependsOn`,root `minSubGroup` 就取 `countUngatedReplicatedJobs`:第一个 replicatedJob 按 JobSet 校验规则必然不带 gate,从 1 开始计数,再加上其余不带 `dependsOn` 的个数。原来走 AnyOrder 默认值,等于全部 replicatedJob 数,而被 gate 的 launcher 在依赖 Ready 之前没有 Pod,gang 永远凑不齐。典型场景是 Kubeflow Trainer MPI 的 workers + gated launcher,现在 `minSubGroup=1`。JobSet 上的 `kai.scheduler/batch-min-member` 注解仍然优先。changelog fragment 的说法和 patch 一致。
  <details><summary>代码依据 pkg/podgrouper/podgrouper/plugins/jobset/jobset_grouper.go</summary>

  ```diff
  +	if jobSetUsesDependsOn(replicatedJobs) {
  +		return countUngatedReplicatedJobs(replicatedJobs), nil
  +	}
   	orderPolicy, err := getStartupPolicyOrder(jobSet)
  ...
  +func countUngatedReplicatedJobs(replicatedJobs []map[string]any) int32 {
  +	n := int32(1)
  +	for _, rj := range replicatedJobs[1:] {
  +		if !replicatedJobHasDependsOn(rj) {
  +			n++
  +		}
  +	}
  +	return n
  +}
  ```
  </details>
- **队列可观测性新增 9 个 gauge 和 1 个直方图**:queuecontroller 的 `SetQueueMetrics` 新增三组指标:`queue_allocated_non_preemptible_{gpus,cpu_cores,memory_bytes}`(读 `Status.AllocatedNonPreemptible`)、`queue_requested_*`(读 `Status.Requested`,文档说明 requested 减去 allocated 就是排队需求)、`queue_limit_*`(读 `Spec.Resources.*.Limit`,-1 表示无上限)。CPU/内存单位换算抽成 `milliCpuToCores`/`megabytesToBytes`,unlimited 原样透传。`ResetQueueMetrics` 同步清理这些指标。调度器在 `allocate` 首次提交成功、且 `job.LastStartTimestamp == nil` 时,记录 `pod_group_time_to_first_allocation_seconds`(按 queue 打标签,桶为 1s 到 131072s 的 2 倍指数)。被驱逐后重新分配不会再次记录。
  <details><summary>代码依据 pkg/queuecontroller/metrics/metrics.go / pkg/scheduler/actions/allocate/allocate.go</summary>

  ```diff
  +	queueAllocatedNonPreemptibleGpus.With(queueLabels).Set(getGpus(queue.Status.AllocatedNonPreemptible))
  +	queueRequestedGpus.With(queueLabels).Set(getGpus(queue.Status.Requested))
  +	queueLimitGpus.With(queueLabels).Set(gpuLimit)
  ...
   			if err == nil && !pipelined && !alreadyAllocated {
  +				if job.LastStartTimestamp == nil {
  +					observeTimeToFirstAllocation(ssn, job)
  +				}
   				setLastStartTimestamp(job)
  ...
  +			Name:      "pod_group_time_to_first_allocation_seconds",
  +			Buckets:   prometheus.ExponentialBuckets(1, 2, 18),
  ```
  </details>

### 后续发展方向 [AI]
- **KAI 在补齐面向平台运营的队列 SLO 指标**:"需求 - 占用 - 上限 - 不可抢占"四个量,加上"首次调度等待时长",足够画出租户队列的饱和度和排队 SLO,相当于 Kueue `pending_workloads`/`admission_wait_time` 的 GPU 配额版本。dependsOn 修复则说明 KAI 在把 Kubeflow Trainer v2(JobSet 形态)当作一等工作负载。证据只覆盖 podgrouper 和 metrics,没有看到 Trainer CRD 的专用 grouper。

## 对我们产品的启示
- 驱动升级和多驱动版本:如果我们的平台也支持"按节点池分别管理驱动版本",需要像 gpu-operator 这样明确 DaemonSet 的 owner 边界,用 component 标签加 owner 过滤,避免两套驱动管理路径来回切换时升级状态机卡死。OpenShift 上 DTK 改写 app 标签的坑可以直接借鉴。
- 离线交付:`LOCAL_DRIVER` 可以直接用于离线或私有化交付的驱动镜像构建,省掉自己维护离线补丁。
- 队列观测:KAI 新增的 requested/limit/non-preemptible 和 time-to-first-allocation 指标可以作为我们多租户 GPU 配额看板的指标基准。

## 本期无实质改动(折叠)
- NVIDIA/nvidia-container-toolkit:dd09ecbb -> 00348b56,只有 #2260 e2e workflow 改用 AWS IAM role(OIDC `id-token: write`),全量标题和 patch 已核对。 https://github.com/NVIDIA/nvidia-container-toolkit/pull/2260
- NVIDIA/k8s-device-plugin:0060a52e -> df9a2c90,只有 #2192 e2e 改用 AWS IAM role、#2158 holodeck v0.4.0→v0.6.0、#2191 distroless/go v4.2.3→v4.2.4,全量标题和 patch 已核对。
- NVIDIA/dcgm-exporter:517dd340 无新提交(Release 仍是 4.10.0)
- NVIDIA/DCGM:6ef20c75 无新提交
- NVIDIA/mig-parted:89e02642 无新提交

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=f90dc80d727395a7a51833b4a11e2fdac1205931 branch=main release=v26.7.3 scanned=2026-12-05 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=00348b56c9b18481a9225ad0ee2fd6303eac2b79 branch=main release=v1.20.2 scanned=2026-12-05 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=86e09d3497b78790c94799f3b78e74c93504557b branch=main release=— scanned=2026-12-05 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=df9a2c9002ab4342e0a192f01ba58843df973d90 branch=main release=v0.20.2 scanned=2026-12-05 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=7e6200c16fb34eece99fbe497bbf1b80b3c6ab9e branch=main release=v0.5.1 scanned=2026-12-05 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-05 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=89e02642f8c47c4c831bb764dafaa9b64b1f2307 branch=main release=v0.15.2 scanned=2026-12-05 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=80fdef6373cedf3cec052b2942b8da82bce576db branch=main release=v0.19.1 scanned=2026-12-05 -->
