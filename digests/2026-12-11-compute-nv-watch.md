# NVIDIA 算力栈 diff 雷达 2026-12-11

## 摘要
- **gpu-operator 的 GPU 参数管理器(gpu-config manager)从"只有库代码"变成了真正接线的 operand**:#3246 系列 13 个 PR 本期一次合入 06–12(#3252–#3258),12/13 完成,只剩 #3259(GPUCluster/DRA 栈)。ClusterPolicy 新增 `spec.gpuConfigManager`(默认 `enabled: false`),新增 `cmd/gpu-config-manager` 二进制、`assets/state-gpu-config-manager/*` 整套 RBAC+DaemonSet,以及 `internal/gpuconfig/{decision,gate,kube,publish,applier}` 五个新包。**关键点是它引入了一个"闸门"机制:validator 的 `gpu-config` init 容器无条件渲染,会在每次驱动加载后把 device-plugin / MPS control daemon / mig-manager 全部挡住,直到参数管理器对当前 driver load 做出决策**;管理器没启用时该容器靠 DaemonSet 不存在 + 节点标签判断快速放行,但读 API 失败时按"预期有管理器"处理,即继续挡。
- **gpu-operator 把 DCGM Exporter 的 Service 注解来源收窄为 `spec.dcgmExporter.serviceSpec.annotations`(#3336)**:原来 `spec.dcgmExporter.annotations`(Pod 注解)会被同时拷到 Service 上,两条路径(ClusterPolicy 的 `TransformDCGMExporterService` 与 GPUCluster/DRA 的 Service 模板)现在都只读 serviceSpec。**升级后依赖 Pod 注解给 Service 加注解的用法会静默失效**(例如给 Service 挂 LB 注解、改 `prometheus.io/scrape`)。
- **dra-driver 解除了 `DynamicMIG` 与 `MPSSupport` 的互斥(#1688)**,改成在 Prepare 前用 `validateMpsClaim` 做 claim 级校验:动态 MIG 设备不能用 MPS、带 MIG 设备的 claim 只能有一个 MPS 配置、用了 MPS 的 claim 不能混入非 MPS 设备。同期 #1650 给 ComputeDomain daemon claim 加了命名空间白名单(控制器/kubelet 插件/webhook 三处),新 Helm 值 `resources.computeDomains.additionalNamespaces` 取代 `ADDITIONAL_NAMESPACES` 环境变量,kubeletPlugin 侧仍写该环境变量会被 chart 直接 `fail`。

## 当日重要改变
- NVIDIA/gpu-operator [API/CRD变更][新能力] ClusterPolicy 新增 `GPUConfigManagerSpec`(`enabled`/`config.name`/`resources`/`env`/`hostNetwork`),`api/nvidia/v1/clusterpolicy_types.go` +70,三份 clusterpolicies CRD 各 +84;新增顶层 `cmd/gpu-config-manager` 与 `assets/state-gpu-config-manager/`;新增节点部署标签 `nvidia.com/gpu.deploy.gpu-config-manager` 与节点池标签 `nvidia.com/gpu-config.pool`。 https://github.com/NVIDIA/gpu-operator/pull/3258
- NVIDIA/gpu-operator [行为变更·阻塞路径,非官方信号] `assets/state-operator-validation/0500_daemonset.yaml` 新增 `gpu-config` init 容器且**始终渲染**(注释原文 "Always rendered"),排在 `toolkit-validation` 之前;state 顺序把 `state-gpu-config-manager` 插到 `state-operator-validation` 之前。管理器未启用时靠 DaemonSet 不存在/节点标签放行,但 API 读失败按"预期有管理器"继续挡,`GPU_CONFIG_NO_MODULE_TIMEOUT` 默认 5 分钟。 https://github.com/NVIDIA/gpu-operator/pull/3257
- NVIDIA/gpu-operator [API/CRD变更][行为变更] `DCGMExporterServiceConfig` 新增 `Annotations map[string]string`;同时删除了 `TransformDCGMExporterService` 里把 Pod 注解拷到 Service 的分支,DRA 路径的 Service 模板也从读 `.DCGMExporter.Spec.Annotations` 改为读新的 `.ServiceAnnotations`。 https://github.com/NVIDIA/gpu-operator/pull/3336
- kubernetes-sigs/dra-driver-nvidia-gpu [API/CRD变更] `ComputeDomain.Spec` 从 `omitempty` 改为 `+kubebuilder:validation:Required`,CRD 加 `required: [spec]`;**无 spec 的 ComputeDomain 对象今后会被 API server 拒绝**。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1687
- kubernetes-sigs/dra-driver-nvidia-gpu [弃用/移除] 删除 `ValidateFeatureGates()` 里 `DynamicMIG` × `MPSSupport` 的互斥检查(`pkg/featuregates/featuregates.go` -4),文档同步删掉该互斥行;限制改为运行期 claim 校验。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1688
- kubernetes-sigs/dra-driver-nvidia-gpu [弃用/移除] Helm 层把 `ADDITIONAL_NAMESPACES` 环境变量路径降级:`kubeletPlugin.containers.computeDomains.env` 里设它会 `fail`;与 `resources.computeDomains.additionalNamespaces` 同时设置也 `fail`(controller 侧为兼容存量安装仍读取旧 env)。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1650
- kai-scheduler/KAI-Scheduler [新能力] 新增 `pkg/binder/metrics` 包,binder 首次暴露 4 个指标(`binder_bind_attempts_total`、`binder_bind_retries_total`、`binder_bind_request_bound_duration_seconds`、`binder_reservation_pod_allocation_duration_seconds`);`docs/metrics/METRICS.md` 明确"binder 还没有 ServiceMonitor,默认不被抓取"。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2662

其他官方信号的核对结果:
- `[版本跨档]`:没有命中。只有 KAI 从 v0.19.1 走到 v0.19.2(patch)。按 releases 列表核对,前 15 个 tag 中最大 semver 是 v0.19.2,12-10 同时发了 v0.19.2/v0.18.10/v0.16.20/v0.14.15/v0.12.30 五条分支;`v0.19.1...v0.19.2` 的 11 个提交全是向 v0.19 分支的 backport(#2845/#2770/#2840/#2867/#2706/#2690/#2936 等),**与本期 main 上的 7 个提交无交集**,其正文内容属于更早期次。其余 8 仓 Release 与上期一致。
- `[架构方向]`:没有命中。9 仓本期都没有 `docs/proposals`、`/design/` 下的改动,也没有删除顶层 package(gpu-operator 的 `internal/gpuconfig/*` 与 `cmd/gpu-config-manager` 是新增,已计入 `[新能力]`)。

## NVIDIA/gpu-operator: f72d8f8f -> 2b404abe
- 比较: f72d8f8f3995d6e55a410a967b7f4e24a4d5c478 -> 2b404abe | ahead=30 | files=74 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/f72d8f8f3995d6e55a410a967b7f4e24a4d5c478...2b404abe7efb6a30e6c186995cc72e32d793a0b1
- 全量 30 个提交已用 compare API 核对,没有被 `Bump ` 前缀过滤吞掉的内容提交。实质 PR:gpu-config 06–12(#3252 https://github.com/NVIDIA/gpu-operator/pull/3252 、#3253 https://github.com/NVIDIA/gpu-operator/pull/3253 、#3254 https://github.com/NVIDIA/gpu-operator/pull/3254 、#3255 https://github.com/NVIDIA/gpu-operator/pull/3255 、#3256 https://github.com/NVIDIA/gpu-operator/pull/3256 、#3257 https://github.com/NVIDIA/gpu-operator/pull/3257 、#3258 https://github.com/NVIDIA/gpu-operator/pull/3258)、#3264 减日志量 https://github.com/NVIDIA/gpu-operator/pull/3264 、#3217 升级状态改读 manager 缓存 https://github.com/NVIDIA/gpu-operator/pull/3217 、#3336 DCGM Exporter Service 注解 https://github.com/NVIDIA/gpu-operator/pull/3336 、#3303 自认证 GDRCopy 前等 GPU 可分配 https://github.com/NVIDIA/gpu-operator/pull/3303 ,其余为 Go 1.27.5 / distroless cc v4.2.6 / tools 依赖 bump 与 merge 提交。
- helper 节选只覆盖了 4 份 CRD yaml、`clusterpolicy_types.go`、`decide.go`/`applier.go`/`pods.go` 的前 80 行。`gate.go`、`publish.go`、`kube/documents.go`、`evidence.go`、`cmd/gpu-config-manager/main.go`、`cmd/nvidia-validator/{gpuconfig.go,main.go}`、`assets/state-gpu-config-manager/{0200_role,0210_clusterrole,0500_daemonset}.yaml`、`assets/state-operator-validation/0500_daemonset.yaml`、`controllers/{object_controls.go,state_manager.go,cache/cache.go}`、`internal/state/dcgm_exporter.go`、`manifests/state-dcgm-exporter/0500_service.yaml`、`deployments/gpu-operator/{values.yaml,templates/clusterpolicy.yaml}`、`internal/certification/*`、`Makefile`、`docker/Dockerfile` 的 patch 都是用 compare API 补拉的。

### AI 总结重点(源码 diff 为据)
- **ClusterPolicy 新增 `spec.gpuConfigManager`,并明确三级配置文档优先级**:`gpu-config-node-<node>` > `gpu-config-pool-<pool>` > `spec.gpuConfigManager.config.name`(默认 `gpu-config`)。池名取自节点标签 `nvidia.com/gpu-config.pool`(可用 `POOL_LABEL_KEY` 换成 `karpenter.sh/nodepool` 这类标签)。12-09 期缺的"谁优先"这段代码,本期由 `cmd/gpu-config-manager/main.go` 的 `documentNames()` 按 node/pool/cluster 顺序补齐,`kube.Documents.Snapshot()` 取第一个存在的文档。
  <details><summary>代码依据 api/nvidia/v1/clusterpolicy_types.go / cmd/gpu-config-manager/main.go</summary>

  ```diff
  +// GPUConfigManagerSpec defines the properties for deploying the GPU configuration manager
  +type GPUConfigManagerSpec struct {
  +	Enabled *bool `json:"enabled,omitempty"`
  +	// Config selects the ConfigMap (key config.yaml) in the operator namespace with the GPU settings for all nodes.
  +	// For a node, gpu-config-node-<node name> wins over gpu-config-pool-<pool>, which wins over this one.
  +	Config *GPUConfigManagerConfigSpec `json:"config,omitempty"`
  +	Env []EnvVar `json:"env,omitempty"`
  +	HostNetwork *bool `json:"hostNetwork,omitempty"`
  +}
  +	defaultClusterDocument = "gpu-config"
  +	defaultPoolLabelKey    = "nvidia.com/gpu-config.pool"
  +// documentNames returns the node, pool and cluster document names, with ""
  +// for a document the node can't have.
  +	return []string{nodeDoc, poolDoc, s.clusterDocument}
  ```
  </details>
- **新增"闸门"(`internal/gpuconfig/gate`)挡在所有 GPU 分配器之前**:validator 多了 `COMPONENT=gpu-config` 这一步,`Gate.Run()` 循环到"applier 已对当前 driver load 做出决策"才返回。放行条件三类:① 状态文件里本次 load 已决策;② 判定本节点不该有 applier(DaemonSet 不存在,或节点标签 `nvidia.com/gpu.deploy.gpu-config-manager` 不是 `""`/`true`/含 `paused-for-`);③ nvidia 模块一直没加载且超过 `NoModuleBound`(默认 5 分钟,可用 `GPU_CONFIG_NO_MODULE_TIMEOUT` 调)。**读 DaemonSet 或节点失败时一律按"预期有 applier"处理,即继续挡**,这是升级/API 抖动时的新阻塞面。
  <details><summary>代码依据 internal/gpuconfig/gate/gate.go</summary>

  ```diff
  +const DeployLabel = "nvidia.com/gpu.deploy.gpu-config-manager"
  +	DefaultNoModuleBound = 5 * time.Minute
  +// readExpected reports whether an applier will decide on this node. A failed
  +// read counts as expected.
  +	exists, err := g.Cluster.DaemonSetExists(ctx, g.Config.Namespace, g.Config.ApplierDaemonSet)
  +	if err != nil {
  +		g.warnf("reading the applier DaemonSet %s, treating the applier as expected: %v", ...)
  +		return true
  +	}
  +func applierExpected(deployLabel string) bool {
  +	return deployLabel == "" || deployLabel == "true" || strings.Contains(deployLabel, "paused-for-")
  +}
  ```
  </details>
- **闸门落在 validator 的 init 容器链里,且无条件渲染**:`gpu-config` init 容器排在 `toolkit-validation` 之前(容器名刻意不带 `-validation` 后缀,因为 applier 要按这个名字找它),以 root + privileged 运行。state 注册顺序也调整为 `state-gpu-config-manager` → `state-operator-validation`。因此**容器栈的 device-plugin、MPS control daemon、mig-manager 这三个分配器都在闸门之后才起**(它们等 `toolkit-ready` 文件,而 toolkit 步骤在闸门之后)。
  <details><summary>代码依据 assets/state-operator-validation/0500_daemonset.yaml / controllers/state_manager.go</summary>

  ```diff
  +        # Waits until the GPU configuration manager has configured the GPUs for the current driver load.
  +        # Always rendered; the container checks at runtime whether the manager is enabled.
  +        - name: gpu-config
  +          env:
  +          - name: COMPONENT
  +            value: gpu-config
  +          - name: GPU_CONFIG_STACK
  +            value: container
           - name: toolkit-validation
  +		// The validator's gpu-config step waits for the GPU configuration manager,
  +		// so the GPU configuration manager must deploy before the validator.
  +		addState(n, "/opt/gpu-operator/state-gpu-config-manager")
   		addState(n, "/opt/gpu-operator/state-operator-validation")
  ```
  </details>
- **"什么时候可以安全改 GPU 参数"被写成一套显式证据规则(`internal/gpuconfig/decision`)**:只有"本次 driver load(或本次开机后且仍在节点上)没有分配器被放行过、且节点上没有 GPU Pod"才写参数。证据项按栈区分——容器栈看 `toolkit-ready` 文件是否存在、节点 `allocatable` 里是否已有 GPU 资源;DRA 栈看节点上是否有 `gpu.nvidia.com` / `compute-domain.nvidia.com` 的 ResourceSlice,且因为 kubelet 删除陈旧 slice 最多滞后 30 秒,要隔 `SliceRecheck`(默认 60 秒)复查两次都在才算证据。Pod 检查同理隔 `PodRecheck`(默认 30 秒)复查,且 DCGM/DCGM-exporter/DRA validator 这三类"管理面 Pod"被显式排除(它们用 admin access,不占设备)。
  <details><summary>代码依据 internal/gpuconfig/decision/evidence.go / pods.go</summary>

  ```diff
  +// Package decision decides at each driver load whether the GPU configuration
  +// manager may write GPU settings: only when no allocator was released at this
  +// driver load (or earlier this boot and still on the node) and no GPU pod is
  +// on the node.
  +	if d.Config.Stack == ContainerStack {
  +		_, err := os.Stat(filepath.Join(d.Config.ValidationsDir, ToolkitReadyFile))
  +		if err == nil {
  +			return ToolkitReadyFile + " exists", nil, nil
  +		}
  +		for name, q := range node.Status.Allocatable {
  +			if isGPUResource(name) && q.Sign() > 0 {
  +// sliceEvidence counts only a slice still listed SliceRecheck later, since a
  +// stale slice can outlive its plugin by 30 s; any slice in the second list counts.
  +	managementPods = []managementPod{
  +		{"nvidia-dcgm", "nvidia-dcgm-dra"},
  +		{"nvidia-dcgm-exporter", "nvidia-dcgm-exporter-dra"},
  +		{"nvidia-dra-validator", "nvidia-dra-validator"},
  +	}
  ```
  </details>
- **applier 与 gate 之间用节点 tmpfs 上的状态文件 + 文件锁串行化**:applier 用阻塞 `Lock()`,gate 用 `TryLock()` 绝不等待(避免 gate 拖慢 applier 或彼此);applier 只绑定一次 driver load,load ID 变了就退出让 kubelet 重启它重新绑定;所有 API 请求有 30 秒超时,"以免持锁期间卡住决策"。决策结果写回状态文件(`Applied`/`Skipped` + 文档哈希)。
  <details><summary>代码依据 internal/gpuconfig/decision/decide.go / applier/applier.go</summary>

  ```diff
  +	// Idle test without the lock, so an idle applier never delays a gate.
  +	f, err := d.Store.Read()
  +	lockedStore, err := d.Store.Lock()
  +	// From this re-read to the final write, no gate can pass.
  +// tryLock takes the lock without waiting: a gate never waits while holding
  +// it, so it can't delay the applier or another gate.
  +	lockedStore, err := g.Store.TryLock()
  +// Package applier runs the applier's main loop: it binds to one driver load,
  +// decides once at it, publishes status, and exits when the driver load
  +// changes so that its restart binds to the new one.
  +	// apiTimeout bounds each API request, so that none can stall a decision
  +	// while it holds the state file lock.
  +	apiTimeout = 30 * time.Second
  ```
  </details>
- **对外可观测面是三个节点标签,且明确"管理器和闸门都不读它们,只给管理员看"**:`nvidia.com/gpu-config.state`(12-09 期已见)、新增 `nvidia.com/gpu-config.pending-activation`(`none`/`reboot`——ECC 模式改了要重启才生效,applier 不做 GPU reset)、`nvidia.com/gpu-config.schema-max`(支持的最高文档版本)。
  <details><summary>代码依据 internal/gpuconfig/publish/publish.go</summary>

  ```diff
  +// Status labels. Neither the applier nor the gate reads them; they are for
  +// administrators.
  +	SyncLabel              = status.SyncLabel
  +	PendingActivationLabel = "nvidia.com/gpu-config.pending-activation"
  +	SchemaMaxLabel         = "nvidia.com/gpu-config.schema-max"
  +// Values of PendingActivationLabel. A GPU reset activates a staged ECC mode,
  +// and the applier performs none, so the action it names is a reboot.
  +	PendingNone   = "none"
  +	PendingReboot = "reboot"
  ```
  </details>
- **ConfigMap 监听用 `metadata.name` 字段选择器做了横向隔离**:每个文档一个 SharedInformer,带 `fields.OneTermEqualSelector("metadata.name", name)`,注释直说"让 API server 的 watch cache 把 watch 收窄到该名字,这样一个 applier 永远不会收到别的节点的文档"。首次 list 有 2 分钟超时(`documentSyncTimeout`),超时就退出让 kubelet 重启并把原因暴露出来。RBAC 侧 Role 只给 ConfigMap `list/watch` + DaemonSet `list`,ClusterRole 给 node `get/patch`、pod `list`、resourceclaims `get`、resourceslices `list`。
  <details><summary>代码依据 internal/gpuconfig/kube/documents.go / assets/state-gpu-config-manager/0210_clusterrole.yaml</summary>

  ```diff
  +// A metadata.name field selector lets the API server's watch cache scope
  +// the watch to that name, so an applier never receives other nodes'
  +// documents.
  +			FieldSelector: fields.OneTermEqualSelector("metadata.name", name),
  +- apiGroups:
  +  - resource.k8s.io
  +  resources:
  +  - resourceslices
  +  verbs:
  +  - list
  ```
  </details>
- **gpu-config-manager 是 operator 里第一个需要 CGO 的二进制**:Makefile 为它单开 `CGO_ENABLED=1` 并在 linux 上加 `-extldflags=-Wl,-z,lazy`(延迟绑定,因为它要 dlopen NVML),其余命令仍是 `CGO_ENABLED=0`。镜像里多拷一个 `gpu-config-manager`;容器镜像复用 validator(= operator 自身)镜像。
  <details><summary>代码依据 Makefile / docker/Dockerfile / controllers/object_controls.go</summary>

  ```diff
  +CGO_CMDS := gpu-config-manager
  +ifeq ($(shell go env GOOS),linux)
  +CGO_BUILD_FLAGS = -ldflags "$(LDFLAGS) -extldflags=-Wl,-z,lazy"
  +	CGO_ENABLED=$(if $(filter $(*),$(CGO_CMDS)),1 go build $(CGO_BUILD_FLAGS),0 go build $(BUILD_FLAGS))
  +COPY --from=builder /workspace/gpu-config-manager /usr/bin/
  +	// The manager ships in the validator image, which is the operator's own image.
  +	image, err := gpuv1.ImagePath(&config.Validator)
  ```
  </details>
- **DCGM Exporter 的 Service 注解来源从"Pod 注解 + serviceSpec"收窄为只有 serviceSpec**:ClusterPolicy 路径删掉了 `maps.Copy(obj.Annotations, config.DCGMExporter.Annotations)`;DRA 路径的 Service 模板原来遍历 `.DCGMExporter.Spec.Annotations` 并在没有 `prometheus.io/scrape` 时补默认值,现在改为由 Go 侧先放 `prometheus.io/scrape: "true"` 再用 serviceSpec 注解覆盖。**语义差异**:升级后 Pod 注解不再落到 Service 上;覆盖 `prometheus.io/scrape` 必须改到 `serviceSpec.annotations`。
  <details><summary>代码依据 controllers/object_controls.go / internal/state/dcgm_exporter.go / manifests/state-dcgm-exporter/0500_service.yaml</summary>

  ```diff
  -	if len(config.DCGMExporter.Annotations) > 0 {
  -		maps.Copy(obj.Annotations, config.DCGMExporter.Annotations)
  -	}
   	serviceConfig := config.DCGMExporter.ServiceSpec
   	if serviceConfig != nil {
  +		if len(serviceConfig.Annotations) > 0 {
  +			maps.Copy(obj.Annotations, serviceConfig.Annotations)
  +	serviceAnnotations := map[string]string{"prometheus.io/scrape": "true"}
   	if spec.ServiceSpec != nil {
  +		maps.Copy(serviceAnnotations, spec.ServiceSpec.Annotations)
  -    {{- range $k, $v := .DCGMExporter.Spec.Annotations }}
  +    {{- range $k, $v := .ServiceAnnotations }}
  ```
  </details>
- **驱动升级状态管理器改为复用 operator 的 manager 缓存(#3217)**:`NewClusterUpgradeStateManager` 从接收 `scheme` 自建 client 改成直接接收 `mgr.GetClient()`,`nil` 直接报错。连带两处:节点缓存 transform 不再清空 `node.Spec`、并保留 `NodeReady` 条件(升级流程要读 cordon 和 Ready);patch 后等缓存可见的轮询间隔从 1 秒降到 10 毫秒,超时仍 10 秒,超时错误信息从裸 `wait` 错误改成"client did not show the update of node X within 10s"。DaemonSet revision hash 加了 per-state 缓存(`state.revisionHashes`,按 DaemonSet UID)避免每节点重复读。
  <details><summary>代码依据 cmd/gpu-operator/main.go / controllers/cache/cache.go / vendor k8s-operator-libs</summary>

  ```diff
   	clusterUpgradeStateManager, err := upgrade.NewClusterUpgradeStateManager(
   		upgradeLogger,
   		mgr.GetConfig(),
  +		mgr.GetClient(),
  -	node.Spec = corev1.NodeSpec{}
  +	var conditions []corev1.NodeCondition
  +	for _, condition := range node.Status.Conditions {
  +		if condition.Type == corev1.NodeReady {
  +			conditions = append(conditions, condition)
  +	pollInterval = 10 * time.Millisecond
  +	pollTimeout  = 10 * time.Second
  ```
  </details>
- **减日志量(#3264)是把一批 `Info` 降到 `V(consts.LogLevelDebug)`,并顺手修了两处把整个对象打进日志的问题**:`"Found kernel version label"`、`objsync` 的 `"Different, updating"`、`"Driver Pod is not owned by a Driver DaemonSet"` 等都降级;后者原来打 `"pod", pod`(整个 Pod 对象),改成 `pod.Name`。vendor 的 upgrade 包里同类改动有 7 处。
  <details><summary>代码依据 controllers/object_controls.go / internal/objsync/objsync.go</summary>

  ```diff
  -			logger.Info("Found kernel version label", "version", kernelVersion)
  +			logger.V(consts.LogLevelDebug).Info("Found kernel version label", "version", kernelVersion)
  -			n.logger.Info("Driver Pod is not owned by a Driver DaemonSet",
  -				"pod", pod, "actual owner", pod.OwnerReferences[0])
  +			n.logger.V(consts.LogLevelDebug).Info("Driver Pod is not owned by a Driver DaemonSet",
  +				"pod", pod.Name, "actual owner", pod.OwnerReferences[0])
  -	logger.Info("Different, updating")
  +	logger.V(consts.LogLevelDebug).Info("Different, updating")
  ```
  </details>
- **自认证套件(`internal/certification`)修了 GDRCopy 用例的竞态(#3303)**:新增 `WaitForGPUAllocatable`,在投 GDRCopy 样例负载前先等目标节点重新上报 `nvidia.com/gpu` allocatable > 0(GDRCopy sidecar 开启会让驱动 Pod 重启、GPU 暂时消失)。`nvidia.com/gpu` 字面量提取为 `k8s.GPUResourceName` 常量。
  <details><summary>代码依据 internal/certification/k8s/nodes.go / testsuite/clusterpolicy/gdrcopy.go</summary>

  ```diff
  +// WaitForGPUAllocatable waits until the node advertises at least one allocatable GPU.
  +func (c *Clients) WaitForGPUAllocatable(ctx context.Context, nodeName string, timeout time.Duration) error {
  +		allocatableGPUs := node.Status.Allocatable[GPUResourceName]
  +		return allocatableGPUs.Value() > 0, nil
  +	// Step 5: Wait for the device plugin to advertise GPUs again on the target node
  +	if err := clients.WaitForGPUAllocatable(ctx, targetNode, timeout); err != nil {
  ```
  </details>

### 后续发展方向 [AI]
- **"GPU 硬件参数即配置"要补的最后一块是 DRA 栈**:代码里 `decision.Stack` 已经有 `DRAStack`、`ApplierDaemonSet()` 已经会返回 `nvidia-gpu-config-manager-dra`、ClusterRole 已经授了 `resourceslices`/`resourceclaims` 权限、`sliceEvidence()` 已经按 ResourceSlice 判证据,但 `assets/` 下只有容器栈那一套 DaemonSet,GPUCluster CRD 也只多了 DCGM Service 注解那 7 行。剩余 PR #3259(标题 "deploy the GPU configuration manager from GPUCluster",本期仍 open)就是把同样的 operand 接到 DRA 栈,并给 DRA kubelet 插件加 `gpu-config` init 容器。证据只覆盖 main 分支 diff 与 #3246/#3259 的 issue/PR 正文,未见 e2e 测试(issue 自己把 `tests/e2e` 列为未完成)。
- **闸门是本期对我们最有直接影响的一处:它在 GPU 节点的启动关键路径上加了一个依赖 API server 的新串行点**。`gpu-config` init 容器无条件渲染,且读 API 失败时选择"继续挡",意味着 apiserver 抖动或 RBAC 没对齐时,即便没人开 `gpuConfigManager.enabled`,device-plugin 也要等到 `GPU_CONFIG_NO_MODULE_TIMEOUT`(默认 5 分钟)或 API 恢复。`spec.gpuConfigManager.env` 被刻意设计成"管理器禁用时也会注入到 validator/DRA 插件的 gpu-config 容器",正是为了让用户能在不启用管理器的情况下调这个超时。对标我们自家 operator,这类"参数管理器 vs 分配器"的互斥如果不做,升级/重启后改功耗墙、锁频、ECC 会与在跑的业务打架;做了就要付这个启动延迟代价。证据只覆盖 diff 与 DaemonSet/validator 清单,未实测启动耗时。
- **参数管理器与 k8s-driver-manager 的协作仍未闭环**:`gate.applierExpected()` 把含 `paused-for-` 的标签值当作"applier 仍预期存在"(这是 k8s-driver-manager 重载驱动时写的值),DaemonSet 的 `terminationGracePeriodSeconds: 90` 注释也写明"要低于 k8s-driver-manager 等这个 Pod 终止的 5 分钟"。但 issue #3246 的未完成项里仍挂着"k8s-driver-manager 发一个含 PR#332 的版本,再更新 gpu-operator 的 Helm values 和 OLM bundle"。**也就是说现在合进来的闸门逻辑,配套的 driver-manager 版本还没发**,这是下一期要盯的落地节点。
- **DCGM Exporter 注解的收窄说明 operator 正在把"Pod 配置"和"Service 配置"彻底分家**:`values.yaml` 把两处 `annotations` 的注释分别写成 "Annotations for DCGM Exporter pods." 和 "Annotations for the DCGM Exporter Service."。证据只覆盖 DCGM Exporter 一个组件,未见其他组件做同样拆分。

## kubernetes-sigs/dra-driver-nvidia-gpu: c03a487d -> 074bad1d
- 比较: c03a487d9870546f53ad60636533dd1b635a902a -> 074bad1d | ahead=10 | files=23 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/c03a487d9870546f53ad60636533dd1b635a902a...074bad1d264aa18632dab3631030c13335aec29a
- 全量 10 个提交已用 compare API 核对,归为 3 个 PR:#1650 ComputeDomain daemon claim 命名空间收紧(5 个提交) https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1650 、#1687 ComputeDomain CRD 要求 spec https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1687 、#1688 DynamicMIG 与 MPS 可同时开启 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1688 。
- helper 节选覆盖了 `computedomain.go`、CRD、`gpu-kubelet-plugin/device_state.go`(截断)、`_helpers.tpl`、`webhook/main.go`、`compute-domain-kubelet-plugin/device_state.go`、`validation.yaml`、`mps.md`。`featuregates.go`、`values.yaml`、三份 Helm 模板、`compute-domain-kubelet-plugin/main.go`、以及 `validateMpsClaim` 被截断的拒绝分支都是用 compare API 补拉的。

### AI 总结重点(源码 diff 为据)
- **`DynamicMIG` × `MPSSupport` 由"启动期互斥"改为"Prepare 期按 claim 校验"**:`ValidateFeatureGates()` 删掉互斥检查;`applySharingConfig` 里判断条件也从"DynamicMIG 特性开关是否开"改为"这个 claim 实际请求了动态 MIG 设备吗"(`len(requestedDevices.GetMigDynamicDevices()) > 0`),错误信息从"MPS is not yet supported when using featureGates.DynamicMIG=true"改成按请求列出设备。**效果:两个开关现在能同时开,MPS 在整卡上可用,只在动态 MIG 设备上不可用。**
  <details><summary>代码依据 pkg/featuregates/featuregates.go / cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  -	if Enabled(DynamicMIG) && Enabled(MPSSupport) {
  -		return fmt.Errorf("feature gate %s is currently mutually exclusive with %s", DynamicMIG, MPSSupport)
  -	}
  -		if featuregates.Enabled(featuregates.DynamicMIG) {
  +		if len(requestedDevices.GetMigDynamicDevices()) > 0 {
  -			return nil, fmt.Errorf("MPS is not yet supported when using featureGates.DynamicMIG=true")
  +			return nil, fmt.Errorf("MPS sharing is not supported for dynamic MIG devices (requests: %v)", requests)
  ```
  </details>
- **新增 `validateMpsClaim` 做 Prepare 前置校验,三条硬规则**:① 动态 MIG 设备 + MPS 直接拒(因为动态 MIG 设备要等创建后才有 UUID,而 MPS 控制守护进程必须先起);② claim 里有 MIG 设备时最多只能有一个 MPS 共享配置;③ 用了 MPS 的 claim 不能混入该 MPS daemon 不服务的设备(例如一张 MPS 整卡 + 一张时分卡)。注释明确它**跑在 claim 被 checkpoint 成 `PrepareStarted` 之前**,这样被拒的 claim 不会留下记录、也不会起 MPS daemon 或 Fabric Manager 分区。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  +// validateMpsClaim rejects MPS configurations that cannot be prepared. Run it
  +// before the claim is checkpointed as PrepareStarted, so that a rejected claim
  +// is never recorded and starts no MPS daemon or Fabric Manager partition.
  +	if len(dynMigRequests) > 0 {
  +		return fmt.Errorf("MPS sharing is not supported for dynamic MIG devices (requests: %v)", sortedUnique(dynMigRequests))
  +	}
  +	if hasMig && mpsGroups > 1 {
  +		return fmt.Errorf("a claim with MIG devices can use at most one MPS sharing config (MPS requests: %v)", sortedUnique(mpsRequests))
  +	}
  +	if len(nonMpsRequests) > 0 {
  +		return fmt.Errorf("a claim with MPS sharing cannot contain devices that its MPS daemon does not serve (...)")
  +	}
  ```
  </details>
- **ComputeDomain daemon claim 的命名空间收紧成三道防线**:① webhook 新增 `--namespace`/`--additional-namespaces`,只在 `CREATE` 时校验 `ComputeDomainDaemonConfig` 所在命名空间(注释解释:claim/template spec 不可变,校验 UPDATE 会挡住 finalizer 移除);② compute-domain kubelet 插件在 `buildPreparePlan` 入口判断 claim 是否被分配了 daemon 设备,不在白名单命名空间就返回 `permanentError`;③ Helm 新增 `resources.computeDomains.additionalNamespaces`,把该列表注入 controller/kubeletPlugin/webhook 三个工作负载。设计意图在 values 注释里写明:**为"升级到新命名空间后旧安装仍在跑 ComputeDomain daemon"这个场景兜底**。
  <details><summary>代码依据 cmd/webhook/main.go / cmd/compute-domain-kubelet-plugin/device_state.go / values.yaml</summary>

  ```diff
  +// daemonNamespaces lists where ComputeDomainDaemonConfig is allowed.
  +// Empty disables the check.
  +var daemonNamespaces []string
  +			// Claim and template specs are immutable, so only CREATE needs the check.
  +			// Checking UPDATE would block finalizer removal on existing claims.
  +			if ar.Request.Operation == admissionv1.Create && len(daemonNamespaces) > 0 && !slices.Contains(daemonNamespaces, ar.Request.Namespace) {
  +				errs = append(errs, fmt.Errorf("object at %s: ComputeDomainDaemonConfig not allowed in namespace %q", fieldPath, ar.Request.Namespace))
  +	// Only the controller creates daemon claims, in the driver namespaces.
  +	if claimHasDaemonDevice(claim, s.allocatable) {
  +		if err := s.assertDaemonClaimNamespace(claim.Namespace); err != nil {
  +			return nil, permanentError{err}
  +    # additionalNamespaces lists namespaces of earlier driver installs that may
  +    # still run ComputeDomain daemons, for example after an upgrade into a new namespace.
  ```
  </details>
- **Helm 侧把 `ADDITIONAL_NAMESPACES` 环境变量路径标记为"仅兼容存量"**:新模板函数 `dra-driver-nvidia-gpu.additionalNamespaces` 合并新 values 与 controller 的旧 env(去空、去重、去掉 driver 命名空间自身),原 `namespaces` 函数改为"driver 命名空间 + additional"。`validation.yaml` 加两条 `fail`:kubeletPlugin 侧设 `ADDITIONAL_NAMESPACES` 直接失败;新 values 与 controller 旧 env 同时设置也失败。
  <details><summary>代码依据 templates/_helpers.tpl / templates/validation.yaml</summary>

  ```diff
  +{{- define "dra-driver-nvidia-gpu.additionalNamespaces" -}}
  +  {{- $raw := .Values.resources.computeDomains.additionalNamespaces | default list }}
  +  {{- range .Values.controller.containers.computeDomain.env }}
  +    {{- if and (eq .name "ADDITIONAL_NAMESPACES") .value }}
  +      {{- $raw = concat $raw (splitList "," .value) }}
  +{{- if eq .name "ADDITIONAL_NAMESPACES" }}
  +{{- $error = printf "%s\nkubeletPlugin.containers.computeDomains.env sets ADDITIONAL_NAMESPACES." $error }}
  +{{- $error = printf "%s\nSet resources.computeDomains.additionalNamespaces instead." $error }}
  +{{- fail $error }}
  ```
  </details>
- **`ComputeDomain.Spec` 变成必填**:Go 类型去掉 `omitempty` 并加 `+kubebuilder:validation:Required`,CRD 加 `required: [spec]`。
  <details><summary>代码依据 api/nvidia.com/resource/v1beta1/computedomain.go / CRD</summary>

  ```diff
  -	Spec ComputeDomainSpec `json:"spec,omitempty"`
  +	// +kubebuilder:validation:Required
  +	Spec ComputeDomainSpec `json:"spec"`
  +        required:
  +        - spec
  ```
  </details>

### 后续发展方向 [AI]
- **MPS 的能力边界正在从"特性开关层面的粗粒度互斥"下沉到"claim 结构层面的细粒度约束"**,这与 HAMi 那种"进程级 hook 时分"是两条不同路线:DRA 这边 MPS 控制守护进程是按 sharing config 一个一个起、只服务该 config 覆盖的设备,所以约束天然落在"一个 claim 里设备怎么分组"。文档新增的三条限制(每个设备都必须在 MPS 组里、带 MIG 的 claim 只能一个 MPS 组、容器要引用同一组的 request)其实是在教用户按 MPS daemon 的边界切 claim。证据只覆盖 `device_state.go` 的校验函数与 `mps.md`,未看 MPS daemon 启动的实现路径。
- **动态 MIG + MPS 的真正打通有明确的 TODO 锚点**:代码注释写了方向("先创建 MIG 设备、拿到 UUID,再为该设备开 MPS,大概要基于 `PreparedDevicesList` 而不是 `AllocatableDevices`")。下一期可盯 `applySharingConfig` 是否从 `AllocatableDevices` 切到 `PreparedDevicesList`。
- **ComputeDomain 的多命名空间支持是为"跨命名空间平滑升级"铺路,但目前是白名单而非真正的多租户隔离**:webhook 的检查在 `--namespace` 为空时整体失效(`Empty disables the check`),kubelet 插件的检查也只覆盖"被分配了 daemon 设备的 claim"。证据只覆盖本期 diff,未见对 ComputeDomain 自身(非 daemon claim)的跨命名空间限制。

## kai-scheduler/KAI-Scheduler: d88a8033 -> 8c9c67a0
- 比较: d88a80339030607e392575c237c07cd9892f19cb -> 8c9c67a0 | ahead=7 | files=36 | Release: v0.19.2
- https://github.com/kai-scheduler/KAI-Scheduler/compare/d88a80339030607e392575c237c07cd9892f19cb...8c9c67a0bde398d03182441e2bf2ec8b65de9d26
- 全量 7 个提交已用 compare API 核对,全部是带 PR 号的内容提交,没有被 `Bump ` 过滤吞掉:#2919 MIG 带属性 profile 计入 GPU 配额 https://github.com/kai-scheduler/KAI-Scheduler/pull/2919 、#2932 测试修正 https://github.com/kai-scheduler/KAI-Scheduler/pull/2932 、#2796 Failed Pod 不进缓存 https://github.com/kai-scheduler/KAI-Scheduler/pull/2796 、#2662 binder 指标 https://github.com/kai-scheduler/KAI-Scheduler/pull/2662 、#2745 时间感知公平份额模拟器 https://github.com/kai-scheduler/KAI-Scheduler/pull/2745 、#2934 PR benchmark CI https://github.com/kai-scheduler/KAI-Scheduler/pull/2934 、#2926 共享 DRA claim 重分配 https://github.com/kai-scheduler/KAI-Scheduler/pull/2926 。
- helper 节选覆盖了 `mig.go`、两个测试、`benchmark.yaml`、`metrics.go`(截断)、`metricstest.go`、`timeaware.go`、`podgroupcontroller/app/app.go`。`dynamicresources.go`、`bindrequest_controller.go`、`resource_reservation.go`、`METRICS.md`、`podgrouper/app/app.go` 是用 compare API 补拉的。

### AI 总结重点(源码 diff 为据)
- **MIG 带属性的 profile 之前被整体漏算进 GPU 配额(#2919)**:`ExtractGpuAndMemoryFromMigResourceName` 的正则原来只认 `^nvidia.com/mig-(\d+)g\.(\d+)gb$`,而 NVIDIA device plugin 把 `+` 换成 `.` 上报(`mig-1g.24gb+me` → `nvidia.com/mig-1g.24gb.me`),无媒体扩展的 profile 还带 `-me` 后缀。现在正则扩成可选后缀 `(?:\.me|\.me\.all|\.gfx|-me)?`,未知属性(如 `.foo`)仍报错。测试直接验证 `mig-2g.48gb` + `mig-2g.48gb.me` + 2×`mig-1g.24gb.gfx` + `mig-1g.24gb-me` 的配额合计为 7。**影响面:用带 me/gfx 属性 MIG 切片的集群,队列 GPU 配额此前会算少。**
  <details><summary>代码依据 pkg/scheduler/api/common_info/resources/mig.go</summary>

  ```diff
  -	return extractGpuAndMemoryFrom(`^nvidia.com/mig-(\d+)g\.(\d+)gb$`, migResourceName)
  +	return extractGpuAndMemoryFrom(`^nvidia.com/mig-(\d+)g\.(\d+)gb(?:\.me|\.me\.all|\.gfx|-me)?$`, migResourceName)
  ```
  </details>
- **共享 DRA claim 重分配时不再用内存里的旧分配覆盖集群上的活分配(#2926)**:原来只要 `task.ResourceClaimInfo` 里有历史分配就直接 `DeepCopy` 回 claim。现在先判 `claim.Status.Allocation == nil`(活分配优先,注释写明"共享 claim 的另一个消费者可能已经把它分配掉了"),并且历史分配还要通过 `allocationMatchesNode` 的 nodeSelector 匹配校验才会被复用。
  <details><summary>代码依据 pkg/scheduler/plugins/dynamicresources/dynamicresources.go</summary>

  ```diff
  +	// A live allocation wins: another consumer of a shared claim may have allocated it since.
   	allocatedFromMemory := false
  -	if claimAllocationInfo, ok := task.ResourceClaimInfo[podClaim.Name]; ok && claimAllocationInfo.Allocation != nil {
  -		claim.Status.Allocation = claimAllocationInfo.Allocation.DeepCopy()
  -		allocatedFromMemory = true
  +	if claim.Status.Allocation == nil {
  +		claimAllocationInfo, ok := task.ResourceClaimInfo[podClaim.Name]
  +		if ok && claimAllocationInfo.Allocation != nil && allocationMatchesNode(claimAllocationInfo.Allocation, node) {
  ```
  </details>
- **binder 首次有了自己的指标面(#2662)**:新 `pkg/binder/metrics` 注册到 controller-runtime registry,4 个指标。`binder_bind_attempts_total` 的 `reason` 标签是固定小集合(`bound`/`already_bound` 为成功;`pod_lookup_failed`/`node_lookup_failed`/`bind_failed`/`invalid_crd`/`panic` 为失败),注释明确"保持这个集合小而固定,因为 reason 是标签"。`bindrequest_controller.go` 在 `defer` 里通过 `recordBindRequestOutcome` 统一记账,`panic` 被 recover 后也会打点;`UpdateStatus` 在 BackoffLimit 未耗尽而重新入队时 `IncBindRetries()`。GPU 共享预订 Pod 的等待从"只返回 index"改为"返回 (index, result)",result 区分 `allocated`/`timeout`/`error` 作为直方图标签。**文档明确 binder 还没有 ServiceMonitor,默认不被抓取**,想用得自己配。
  <details><summary>代码依据 pkg/binder/metrics/metrics.go / controllers/bindrequest_controller.go / binding/resourcereservation/resource_reservation.go</summary>

  ```diff
  +	// Reasons for binder_bind_attempts_total. Keep this set small and fixed: the reason is a label.
  +	ReasonBound            = "bound"
  +	ReasonAlreadyBound     = "already_bound"
  +	ReasonPanic            = "panic"
  +	outcomeReason := metrics.ReasonBound
   	defer func() {
   		if r := recover(); r != nil {
  +			outcomeReason = metrics.ReasonPanic
  +		recordBindRequestOutcome(bindRequest, err, outcomeReason)
  -	gpuIndex = rsc.waitForGPUReservationPodAllocation(ctx, nodeName, pod.Name)
  +	waitStart := time.Now()
  +	gpuIndex, waitResult := rsc.waitForGPUReservationPodAllocation(ctx, nodeName, pod.Name)
  +	metrics.ObserveReservationPodAllocation(waitResult, time.Since(waitStart))
  ```
  </details>
- **pod-grouper 与 pod-group-controller 的 informer 缓存里不再保留 Failed Pod(#2796)**:两处 `getCacheOptions` 的字段选择器从单条 `spec.schedulerName=<name>` 改成 `AndSelectors(schedulerName=…, status.phase!=Failed)`。这是内存/缓存层面的收窄——大量 Failed Pod 堆积的集群,这两个组件的常驻内存会下降,PodGroup 的 minMember 统计也不再被 Failed Pod 干扰。
  <details><summary>代码依据 cmd/podgroupcontroller/app/app.go / cmd/podgrouper/app/app.go</summary>

  ```diff
  +	podPhaseField      = "status.phase"
  -		Field: fields.Set{schedulerNameField: configs.SchedulerName}.AsSelector(),
  +		Field: fields.AndSelectors(
  +			fields.OneTermEqualSelector(schedulerNameField, configs.SchedulerName),
  +			fields.OneTermNotEqualSelector(podPhaseField, string(corev1.PodFailed)),
  +		),
  ```
  </details>
- **时间感知公平份额模拟器修了两处口径(#2745)**:`TestNodes.Count` 从 `int` 改成 `*int`(默认 1,显式 0 表示禁用该节点配置),节点名从 `test-node-<GPU 数>`(多配置同 GPU 数会撞名)改为按递增索引 `test-node-<i>`;`HalfLifePeriod` 没设时默认 0 而不是零值穿透。这是测试基础设施,不影响生产调度路径。
  <details><summary>代码依据 pkg/env-tests/timeaware/timeaware.go</summary>

  ```diff
  -	Count int `yaml:"count"`
  +	Count *int `yaml:"count"` // default is 1; 0 disables this node configuration
  +	if s.HalfLifePeriod == nil {
  +		s.HalfLifePeriod = ptr.To(0)
  +	}
  +	for range *node.Count {
  +		nodeConfig := utils.DefaultNodeConfig(fmt.Sprintf("test-node-%d", nodeIndex))
  +		nodeIndex++
  ```
  </details>

### 后续发展方向 [AI]
- **KAI 的可观测性正在从 scheduler 往下游组件铺**:之前 `METRICS.md` 只有 scheduler/queue-controller 的指标,本期 binder 补齐,且指标命名空间统一取 `QueueController.MetricsNamespace`。缺口写在文档里:binder 没有 ServiceMonitor。下一期可盯 `pkg/operator/operands/binder` 是否加 ServiceMonitor 资源(本期该目录只有测试改动)。
- **MIG 资源名解析用正则枚举属性后缀是脆弱设计**:本期把 `.me`/`.me.all`/`.gfx`/`-me` 硬编码进正则,未知属性仍报错。NVIDIA 后续新增 MIG 属性(device plugin 侧改名或加新属性)会再次触发同一类配额漏算。这与 DRA 路线相比是个结构性差异:DRA 里设备属性是结构化字段,不需要从资源名反解。证据只覆盖 `mig.go` 与其测试,未检查 KAI 是否另有 MIG 发现路径。
- **共享 DRA claim 的"活分配优先"修复说明 KAI 的 DRA 适配仍在补与上游 claim 生命周期的一致性**:这次是"重分配时别覆盖别人的分配",上期 v0.19.2 backport 里还有"regular pod 通过 DRA 支撑的扩展资源 node-fit 检查"(#2867)。证据只覆盖 `dynamicresources.go` 这一个插件文件,未逐 PR 展开 claim 生命周期的其他路径。

## 本期无实质改动(折叠)
<details><summary>展开 6 个仓</summary>

- NVIDIA/nvidia-container-toolkit —— helper 判 `__EMPTY__`。已用 compare API 核对全量 2 个提交:仅 `nvcr.io/nvidia/distroless/go` v4.2.5→v4.2.6 的 Dockerfile 基础镜像 bump(#2269)+ merge,无一行一方代码。
- NVIDIA/dcgm-exporter —— helper 判 `__EMPTY__`,无新提交(HEAD 仍 517dd340)。
- NVIDIA/DCGM —— helper 判 `__EMPTY__`,无新提交(HEAD 仍 6ef20c75)。
- NVIDIA/mig-parted —— ahead=10,但已用 compare API 核对全量提交标题:Go 1.27.4→1.27.5、cuda 13.5.0→13.5.1-base-ubi8、distroless/go v4.2.6、renovate-action 48.0.2、urfave/cli v3 3.13→3.14,22 个改动文件里除 2 份 Dockerfile 和 1 个 workflow 外全在 `vendor/`,无一方代码改动。
- NVIDIA/k8s-device-plugin —— ahead=4,3 个改动文件:`cmd/gpu-feature-discovery/{main,mig}_test.go` 改用 `testing.T.TempDir()` 替代全局 `/tmp/machine-type`(测试卫生),`.github/workflows/publish-helm.yaml` 给 `publish-helm-repo`/`check-helm-repo` 加 `needs` 串联顺序。无生产代码改动。
- NVIDIA/gpu-driver-container —— ahead=2,唯一改动文件是 `.github/workflows/precompiled.yaml`:预编译镜像发布后的 Slack 通知由"每个 matrix 分支各发一条"改为用 artifact 汇总后发一条(新增 `notify-published-images` job,失败时在消息里标 `(incomplete: ...)`)。纯 CI,驱动镜像的 OS/预编译矩阵本身未变。

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=2b404abe7efb6a30e6c186995cc72e32d793a0b1 branch=main release=v26.7.3 scanned=2026-12-11 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=c1f2e3e7c5d5b3402755e7e54a2fef3707ced729 branch=main release=v1.20.2 scanned=2026-12-11 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-11 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=2ca89ef51916af8b02fab32acc1a36443da9cd48 branch=main release=v0.20.2 scanned=2026-12-11 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=074bad1d264aa18632dab3631030c13335aec29a branch=main release=v0.5.1 scanned=2026-12-11 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-11 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=472923a9c0208ae1ec313f66a61f215d3dd5880b branch=main release=v0.15.2 scanned=2026-12-11 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=8c9c67a0bde398d03182441e2bf2ec8b65de9d26 branch=main release=v0.19.2 scanned=2026-12-11 -->
