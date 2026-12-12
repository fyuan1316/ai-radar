# NVIDIA 算力栈 diff 雷达 2026-12-13

## 摘要
- **k8s-device-plugin 的健康检查改为以 NVML 的 GPU recovery action 为准,设备第一次可以从 Unhealthy 自动恢复(#2190)**。XID 事件现在只用来触发读取 recovery action:值为 `NONE` 或 `RECOVER_IMEX_DOMAIN` 判为健康,其余值判为不健康。recovery action 回到 `NONE` 时设备重新上报 Healthy,`ListAndWatch` 里那条 "there is no way to recover from the Unhealthy state" 的 FIXME 已删除。另外有三处行为变化需要留意:① 内置的 XID 忽略表(13/31/32/43/45/68/69)整段删除,默认不再忽略任何 XID;② MIG 健康判定从"按事件的 GI/CI 只标对应的 MIG 设备"改成"整卡及其上全部 MIG 设备一起标";③ 不支持 `EventTypeGpuRecoveryAction` 的 GPU 会直接跳过健康检查,README 的驱动前置要求从 `~= 384.81` 改为 `>= 570.86.15`。
- **gpu-operator 的 GPU 配置管理器系列(#3246)13/13 全部合入:#3259 把它接进了 GPUCluster/DRA 栈**。GPUCluster 新增 `spec.gpuConfigManager` 字段,新增 `state-gpu-config-manager` 状态,下发 `nvidia-gpu-config-manager-dra` DaemonSet,并把这个状态排在 DRA driver 之前。DRA kubelet plugin 新增一个**无条件渲染**的 `gpu-config` init 容器,所以 DRA 栈的 GPU 分配器启动时也要先过这道闸门。DRA 栈的部署标签从和 ClusterPolicy 共用的 `nvidia.com/gpu.deploy.gpu-config-manager` 拆成独立的 `...-gpu-config-manager-dra`。同期 #3345 让 `DRADriverSpec.image` 可以直接填完整的镜像引用(带 tag 或 digest),此时由 CEL 和渲染期双重校验 repository/version 必须为空。
- **dra-driver-nvidia-gpu 补了三处稳健性/准入问题**:① 动态 MIG 在 Prepare 中途失败时会留下"只有 GI、没有 CI"的残留实例,现在回滚和启动清理都能找到并销毁它(#1664);② 启用 Fabric Manager 分区时直接拒绝 MPS claim(#1700);③ IMEX 配置覆盖拒绝 `DAEMONIZE≠0`、`IMEX_CMD_ENABLED≠1` 以及 peer 与控制端口相同(#1696)。nvidia-container-toolkit 把 GDS 的 udev 挂载从 `/run/udev` 收窄到 `/run/udev/data`。其余 5 仓没有新提交。

## 当日重要改变
- NVIDIA/gpu-operator [API/CRD变更] `api/nvidia/v1alpha1/gpucluster_types.go`:`GPUClusterSpec` 新增 `GPUConfigManager *nvidiav1.GPUConfigManagerSpec`(未设置即关闭,复用 ClusterPolicy 侧的类型)。`DRADriverSpec.image` 的 pattern 从 `^[a-zA-Z0-9\-]+$` 放宽为不锚定的 `[a-zA-Z0-9\-]+`,并新增两条 CEL:image 含 `:` 或 `@` 时,repository 和 version 必须为空。Helm crds、config/crd 和 OLM bundle 三处同步修改。 https://github.com/NVIDIA/gpu-operator/pull/3259 https://github.com/NVIDIA/gpu-operator/pull/3345
- NVIDIA/gpu-operator [新能力] 新增 `internal/state/gpu_config_manager.go` 和 `manifests/state-gpu-config-manager/`(SA、Role、ClusterRole、对应的两个 Binding、DaemonSet)。DaemonSet 名为 `nvidia-gpu-config-manager-dra`,nodeSelector 为 `nvidia.com/gpu.deploy.gpu-config-manager-dra=true`。ClusterRole 包含 nodes 的 get/patch、pods 的 list、resourceclaims 的 get、resourceslices 的 list。 https://github.com/NVIDIA/gpu-operator/pull/3259

其他官方信号的核对结果:
- `[弃用/移除]`:按标题和 CRD 字段规则未命中。但 k8s-device-plugin #2190 实际**删除了内置的 XID 忽略表**,同时让旧驱动/老架构的 GPU 失去健康检查,属于默认行为变化,详见本仓一节。
- `[版本跨档]`:未命中。9 仓的 Release 字段与上期一致(gpu-operator v26.7.3、device-plugin v0.20.2、dra-driver v0.5.1、KAI v0.19.2 等)。
- `[架构方向]`:未命中,没有 `docs/proposals` / `/design/` 下的改动。
- ClusterPolicy 的高价值信号文件 `api/nvidia/v1/clusterpolicy_types.go` 本期没有改动(GPUCluster 复用了其中已有的 `GPUConfigManagerSpec`)。
- #3246 的 13 个 PR 已全部勾选,issue 仍为 open。剩余待办:k8s-driver-manager 发一个包含 #332 的版本,然后更新 Helm values 和 OLM bundle;以及 `tests/e2e`。

## NVIDIA/gpu-operator: 32441642 -> 8b81defb
- 比较: 324416429e0da245c19e221647d63e68684e1503 -> 8b81defb | ahead=6 | files=44 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/324416429e0da245c19e221647d63e68684e1503...8b81defb9d7d92761c2dc55dda10c9aed7f12171
- 3 个实质提交:#3259(e241e60ea2)、#3345(d0a292f677)、#3341(1689a64b38)。另有 3 个 merge 提交。

### AI 总结重点(源码 diff 为据)
- **GPUCluster 接入 GPU 配置管理器,并且排在 DRA driver 之前(#3259)**。`newGPUClusterStates` 在 DRA driver 前面插入了 `NewStateGPUConfigManager`。`gpuConfigManagerEnabled` 只有在 `spec.gpuConfigManager` 非空且 `IsEnabled()` 为真时才部署管理器。管理器使用 gpu-operator 镜像(`imageEnvName` 复用了 `draValidatorImageEnvName`),镜像拉取策略和 secret 借用 `cr.Spec.DRADriver` 的设置。环境变量第一项固定为 `GPU_CONFIG_CLUSTER_DOCUMENT=<ClusterDocumentName()>`,之后追加 CR 里的 env;`dedupeEnv` 对同名变量保留首次出现的位置,取最后一次的值。
  <details><summary>代码依据 internal/state/manager.go / gpu_config_manager.go / gpucluster.go</summary>

  ```diff
  +		// The GPU configuration manager precedes the DRA driver: the kubelet
  +		// plugin's gpu-config init container doesn't wait when the manager's
  +		// DaemonSet doesn't exist.
  +		{"GPU configuration manager", "/opt/gpu-operator/manifests/state-gpu-config-manager", NewStateGPUConfigManager},
   		{"DRA driver", "/opt/gpu-operator/manifests/state-dra-driver", NewStateDRADriver},
  ```
  ```diff
  +func gpuConfigManagerEnv(spec *nvidiav1.GPUConfigManagerSpec) []nvidiav1.EnvVar {
  +	env := []nvidiav1.EnvVar{{Name: gpuConfigClusterDocumentEnvName, Value: spec.ClusterDocumentName()}}
  +	return dedupeEnv(append(env, spec.Env...))
  +}
  ...
  +func gpuConfigManagerEnabled(cr *nvidiav1alpha1.GPUCluster) bool {
  +	return cr.Spec.GPUConfigManager != nil && cr.Spec.GPUConfigManager.IsEnabled()
  +}
  ```
  </details>
- **DRA kubelet plugin 新增 `gpu-config` init 容器,无论管理器是否启用都会渲染**。它排在 `driver-validation` 之后、`gpus`/`compute-domains` 主容器之前,执行 `nvidia-validator`,环境变量为 `COMPONENT=gpu-config`、`GPU_CONFIG_STACK=dra`。用户在 `spec.gpuConfigManager.env` 里写的同名变量会覆盖默认值(模板里用 `$override` 字典跳过默认项),所以 `GPU_CONFIG_NO_MODULE_TIMEOUT`(默认 5m)也能透传到这里。为了让 init 容器判断管理器是否启用,kubelet plugin 的 Role 新增了对 `nvidia-gpu-config-manager-dra` DaemonSet 的 get 权限(按 resourceNames 限定)。效果是:**12-11 起 ClusterPolicy 栈的 device-plugin 已经要过 gpu-config 闸门,现在 DRA 栈的 kubelet plugin 也要过**,启动关键路径上多了一个依赖 apiserver 的串行步骤。
  <details><summary>代码依据 manifests/state-dra-driver/0500_daemonset.yaml / 0150_kubeletplugin-driver-validation-role.yaml</summary>

  ```diff
  +      # Waits until the GPU configuration manager has configured the GPUs for the current driver load.
  +      # Always rendered; the container checks at runtime whether the manager is enabled.
  +      - name: gpu-config
  +        image: {{ .DRADriver.InitImagePath | quote }}
  +        command:
  +        - nvidia-validator
  ...
  +        {{- if not (hasKey $override "GPU_CONFIG_STACK") }}
  +        - name: GPU_CONFIG_STACK
  +          value: dra
  +        {{- end }}
  ```
  ```diff
  +  resources:
  +  - daemonsets
  +  resourceNames:
  +  - nvidia-gpu-config-manager-dra
  +  verbs:
  +  - get
  ```
  </details>
- **两个栈的部署标签拆开**。之前 `gpu-config-manager` 这个部署标签同时出现在两个栈的标签集合里(原注释:切换栈时节点保留 false/paused 值)。现在 GPUCluster 栈改用新常量 `draConfigManagerDeployLabelKey = nvidia.com/gpu.deploy.gpu-config-manager-dra`。闸门包里的全局常量 `gate.DeployLabel` 删除,改为 `gate.Config.DeployLabel` 字段,由 `decision.DeployLabel(stack)` 按栈返回,validator 的 `gateConfig()` 负责传入。提交说明里的目的是"同一集群里两个栈可以跑在不同节点上"。副作用是:原来给节点打的 `gpu-config-manager=false`/paused 标签,在 DRA 栈上不再生效,需要单独给 `-dra` 标签打值。validator 还给 k8s client 加了 `kubeConfig.Timeout = 30s`,闸门访问 apiserver 不会再无限期挂住。
  <details><summary>代码依据 controllers/state_manager.go / internal/gpuconfig/decision/decide.go / gate/gate.go / cmd/nvidia-validator/gpuconfig.go</summary>

  ```diff
  -	// In both stacks' sets so a node keeps a "false" or paused value when switching stacks.
  -	gpuConfigManagerDeployLabelKey: "true",
  +	draConfigManagerDeployLabelKey: "true",
  ```
  ```diff
  +func DeployLabel(s Stack) string {
  +	if s == DRAStack {
  +		return "nvidia.com/gpu.deploy.gpu-config-manager-dra"
  +	}
  +	return "nvidia.com/gpu.deploy.gpu-config-manager"
  +}
  ```
  ```diff
  -const DeployLabel = "nvidia.com/gpu.deploy.gpu-config-manager"
  ...
  -	value := labels[DeployLabel]
  +	value := labels[g.Config.DeployLabel]
  ```
  ```diff
  +	kubeConfig.Timeout = 30 * time.Second
  ```
  </details>
- **DRA 镜像允许填完整引用(#3345)**。`DRADriverSpec.Image` 的校验 pattern 去掉了 `^...$` 锚定,可以填 `registry/name:tag` 或 `@sha256:...` 形式的完整引用。冲突约束做了双层校验:CRD 的 CEL 在 apiserver 准入时拒绝,`getDRADriverSpec` 在渲染期也报错。测试新增了 tag 与独立 digest 同时给出时拼成 `name:tag@digest` 的用例。所有 DRA 镜像字段在模板里加了 `| quote`,避免带 `@` 的引用破坏 YAML。
  <details><summary>代码依据 api/nvidia/v1alpha1/gpucluster_types.go / internal/state/dra_driver.go</summary>

  ```diff
  +// +kubebuilder:validation:XValidation:rule="!has(self.image) || !self.image.matches('[:@]') || !has(self.repository) || size(self.repository) == 0",message="repository must be empty when image contains a tag or digest"
  ...
  -	// +kubebuilder:validation:Pattern=^[a-zA-Z0-9\-]+$
  +	// +kubebuilder:validation:Pattern=[a-zA-Z0-9\-]+
   	Image string `json:"image,omitempty"`
  ```
  ```diff
  +	if (spec.Repository != "" || spec.Version != "") && strings.ContainsAny(spec.Image, ":@") {
  +		return nil, fmt.Errorf("invalid DRA driver image specification: repository and version must be empty when image contains a tag or digest")
  +	}
  ```
  </details>
- **#3341 是纯重构**:把包级全局变量 `clusterPolicyCtrl` 挪成 `ClusterPolicyReconciler` 的字段,所有调用改为 `r.clusterPolicyCtrl.*` / `n.operatorNamespace`,行为不变。这为同一进程里出现多个 reconciler 实例(例如测试并行)扫清了共享状态。
  <details><summary>代码依据 controllers/clusterpolicy_controller.go</summary>

  ```diff
  -var clusterPolicyCtrl ClusterPolicyController
   type ClusterPolicyReconciler struct {
   	client.Client
  +	clusterPolicyCtrl ClusterPolicyController
  ```
  </details>

### 后续发展方向 [AI]
- GPU 配置管理(功耗上限、锁频、ECC)在 ClusterPolicy 和 GPUCluster 两条路径上已经能力对齐,但两条路径用的是**各自独立的节点标签和 DaemonSet**。结合 12-12 的 IMEX/上游 DRA CRD 同步看,GPUCluster 正在补齐 ClusterPolicy 已有的各项运维能力,向能取代 ClusterPolicy 的 DRA 原生入口靠拢。证据边界:只看了本期 diff 和 #3246 的勾选清单,没有看到 GPUCluster 转 GA 或 ClusterPolicy 弃用的代码。
- gpu-config 闸门现在同时挡在 device-plugin 和 DRA kubelet plugin 前面,"GPU 先配置后分配"成了两条栈共同的启动顺序。剩下的 k8s-driver-manager 发版落地以后,驱动重载触发重新配置的闭环才算完整。证据边界:k8s-driver-manager 仓不在本 task 的扫描范围内。

## NVIDIA/k8s-device-plugin: 440f1477 -> e7b363ce
- 比较: 440f147744047be13e5fff7832fd258ec938c415 -> e7b363ce | ahead=2 | files=11 | Release: v0.20.2
- https://github.com/NVIDIA/k8s-device-plugin/pull/2190

### AI 总结重点(源码 diff 为据)
- **健康判定的依据从 XID 改为 recovery action,并且可以恢复**。事件掩码新增 `EventTypeGpuRecoveryAction`。新增 `sendGpuRecoveryActionHealth`,通过 `GetFieldValues(FI_DEV_GET_GPU_RECOVERY_ACTION)` 读取当前 recovery action:`NONE` 判 Healthy,`RECOVER_IMEX_DOMAIN` 也判 Healthy(只影响 IMEX 域,不影响调度),读取失败或其他值判 Unhealthy。插件启动时会对每张卡主动读一次,所以插件重启前就已存在的故障也能识别。ListAndWatch 从"收到更新就一律标 Unhealthy"改成按 ID 回查设备,写入更新里带的 Health 值。健康检查 goroutine 发出的是 `withHealth` 深拷贝的设备对象,只有 ListAndWatch 会写共享设备的状态。
  <details><summary>代码依据 internal/rm/health.go / internal/plugin/server.go</summary>

  ```diff
  -	eventMask := uint64(nvml.EventTypeXidCriticalError | nvml.EventTypeDoubleBitEccError | nvml.EventTypeSingleBitEccError)
  +	eventMask := uint64(nvml.EventTypeXidCriticalError | nvml.EventTypeGpuRecoveryAction | nvml.EventTypeDoubleBitEccError | nvml.EventTypeSingleBitEccError)
  ...
  +	case action == nvml.GPU_RECOVERY_ACTION_NONE:
  +		status = pluginapi.Healthy
  +	case action == nvml.GPU_RECOVERY_ACTION_RECOVER_IMEX_DOMAIN:
  +		status = pluginapi.Healthy
  ```
  ```diff
  -		case d := <-plugin.health:
  -			// FIXME: there is no way to recover from the Unhealthy state.
  -			d.Health = pluginapi.Unhealthy
  +		case update := <-plugin.health:
  +			d := plugin.rm.Devices().GetByID(update.ID)
  ...
  +			d.Health = update.Health
  ```
  </details>
- **补偿驱动延迟发布 recovery action:关键 XID 后 10 秒内持续复查**。XID 通知和 recovery action 通知之间没有顺序保证。如果收到关键 XID 时读到的是 `NONE`,就把 `recheckUntil` 设为 `now + recoveryRecheckWindow`(10s,代码 TODO 注明还没有确认的上限);窗口结束时再补读一次。`eventSet.Wait` 的超时从 5000ms 缩到 1000ms,以便定期处理复查。GPU 处于健康状态时,recovery action 事件会被忽略(防止被忽略的 XID 引起的 action 把卡判坏);只有卡不健康时,或者正处于复查窗口内,才会读取这类事件。全局错误(Wait 失败或拿不到 UUID)发生时,调用 `recordAllGPUStatesUnhealthy`,让之后的 action 事件能把卡恢复为健康。
  <details><summary>代码依据 internal/rm/health.go</summary>

  ```diff
  +var recoveryRecheckWindow = 10 * time.Second
  ...
  -		e, ret := eventSet.Wait(5000)
  +		e, ret := eventSet.Wait(eventWaitTimeoutMilliseconds)
  ...
  +		if !isCriticalXID && state.healthy && time.Now().After(state.recheckUntil) {
  +			continue
  +		}
  +		state.healthy = sendGpuRecoveryActionHealth(stop, e.Device, parentUUID, ds, health)
  +		switch {
  +		case !state.healthy:
  +			state.recheckUntil = time.Time{}
  +		case isCriticalXID:
  +			state.recheckUntil = time.Now().Add(recoveryRecheckWindow)
  +		}
  ```
  </details>
- **三处默认行为变化(升级时要注意)**:① `getDisabledHealthCheckXids` 删掉了硬编码的忽略列表 13/31/32/43/45/68/69,现在不设置 `DP_DISABLE_HEALTHCHECKS` 就不忽略任何 XID。不过这类应用级 XID 只有在驱动给出非 `NONE` 的 recovery action 时才会把卡判坏,所以实际效果取决于驱动。② 删除 `matchesMigEvent` 以及 GI/CI 映射:原来 MIG 设备只在事件的 GI/CI 匹配时才被标记,现在 recovery action 作用于整张卡,卡上全部 MIG 设备一起变 Unhealthy 或 Healthy。③ GPU 不支持 `EventTypeGpuRecoveryAction` 时直接 `continue`,不注册任何事件,也就是**旧驱动上整卡不做健康检查**(原来还能靠 XID 判坏)。README 的驱动前置要求同步改成 `>= 570.86.15`,并写明 Maxwell 及更老的架构不做健康检查。
  <details><summary>代码依据 internal/rm/health.go / README.md</summary>

  ```diff
  -	ignoredXids := []uint64{
  -		13, // Graphics Engine Exception
  -		31, // GPU memory page fault
  ...
  -		69, // Graphics Engine Class Error
  -	}
  ```
  ```diff
  -		for _, d := range ds {
  -			if d.IsMigDevice() {
  -				gi := deviceIDToGiMap[d.ID]
  -				ci := deviceIDToCiMap[d.ID]
  -				if !matchesMigEvent(gi, ci, e.GpuInstanceId, e.ComputeInstanceId) {
  ```
  ```diff
  +		if supportedEvents&nvml.EventTypeGpuRecoveryAction == 0 {
  +			klog.Warningf("Device %v does not support GPU recovery action events; skipping its health checks", parentUUID)
  +			continue
  +		}
  ```
  ```diff
  -- NVIDIA drivers ~= 384.81
  +- NVIDIA drivers >= 570.86.15
  ```
  </details>

### 后续发展方向 [AI]
- 健康语义从"看到 XID 就标坏、只能重启插件恢复"转向"以驱动给出的 recovery action 为准、可以自动恢复"。代码里 `// TODO: add MPS health check` 仍然保留,MPS 资源还没有覆盖。证据边界:只看了 device-plugin 本仓,没有核对 dra-driver 的健康检查是否也做了同样迁移。

## kubernetes-sigs/dra-driver-nvidia-gpu: 885c5e3a -> e0222fa4
- 比较: 885c5e3a74cf2c0204df6f82d411af12606e5cac -> e0222fa4 | ahead=7 | files=7 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1664 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1700 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1696

### AI 总结重点(源码 diff 为据)
- **清理"只有 GI、没有 CI"的动态 MIG 残留(#1664)**。如果 Prepare 创建了 GI,但在创建 CI 时失败,NVML 里不会出现对应的 MIG 设备句柄,原来的回滚和启动清理都看不到这个 GI,下一次在同一位置 Prepare 时就会冲突。现在有两处补救:`FindMigDevBySpec` 遍历 MIG 设备找不到时,再调用 `findGpuInstanceBySpec` 按 profile 和 placement 直接查找 GI,返回 `MigUUID` 为空的 `MigLiveTuple`,供回滚销毁;`obliterateStaleMIGDevices` 在启动时调用新函数 `destroyGpuInstancesWithoutComputeInstance`,销毁所有没有 CI 的 GI。`deleteMigDevice` 改为根据 `MigUUID` 是否为空来决定是否查找 CI,因为 CI id 0 是合法值,不能用 ciId 判断(提交 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/commit/ab3696beacfcf7e82fa8c65f457ee5286b63e0af)。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/nvlib.go</summary>

  ```diff
  +		if err := l.destroyGpuInstancesWithoutComputeInstance(ginfo); err != nil {
  +			return fmt.Errorf("error tearing down GPU instances without compute instance on GPU %d: %w", i, err)
  +		}
  ...
  -	ci, cires := gi.GetComputeInstanceById(ciId)
  +	var ci nvml.ComputeInstance
  +	cires := nvml.ERROR_NOT_FOUND
  +	if miglt.MigUUID != "" {
  +		ci, cires = gi.GetComputeInstanceById(ciId)
  +	}
  ...
  +	giId, err := findGpuInstanceBySpec(parent, ms)
  ```
  </details>
- **启用 Fabric Manager 分区时拒绝 MPS claim(#1700)**。在共享 NVSwitch 模式(FABRIC_MODE=1)下,不在任何已激活分区里的 GPU 会一直停留在 NVLink 注册中的状态。MPS control daemon 以特权运行,不受 `CUDA_VISIBLE_DEVICES` 限制,能看到节点上所有 GPU,只要有一张卡没注册完,它的 CUDA 初始化就会阻塞。因此 `validateMpsClaim` 在 `mpsGroups > 0` 且 `fabricManagerPartitioningEnabled()` 时直接报错,在 Prepare 激活分区或启动 daemon 之前就拒掉。代码里留了 TODO,等 MPS 不再被可见范围之外的 GPU 阻塞后移除这条限制。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  +	// TODO: remove this once MPS no longer blocks on GPUs outside CUDA_VISIBLE_DEVICES.
  +	if s.fabricManagerPartitioningEnabled() {
  +		return fmt.Errorf("MPS sharing is not supported when Fabric Manager partitioning is enabled (MPS requests: %v)", sortedUnique(mpsRequests))
  +	}
  ```
  </details>
- **IMEX 配置覆盖收紧(#1696)**。`ValidateConfigOverrides` 原来只拒绝驱动独占的配置键,现在新增三条规则:`DAEMONIZE` 必须为 0(否则 watchdog 会把父进程退出当成 IMEX 挂了并重启)、`IMEX_CMD_ENABLED` 必须为 1(健康探针要访问控制服务)、`SERVER_PORT` 与 `IMEX_CMD_PORT` 生效后的值不能相同(默认分别为 50000 和 50005)。compute-domain-daemon 的 `run()` 在解析覆盖配置后调用这个校验,不合法就启动失败。**存量 Helm 里如果把这两个键覆盖成了其他值,升级后 daemon 会起不来**。
  <details><summary>代码依据 pkg/imex/configoverrides.go / cmd/compute-domain-daemon/main.go</summary>

  ```diff
  +	if value, ok := overrides["DAEMONIZE"]; ok && strings.TrimSpace(value) != requiredDaemonize {
  +		return fmt.Errorf("DAEMONIZE must be %s because daemonizing causes the ComputeDomain watchdog to see the parent process exit and restart IMEX", requiredDaemonize)
  +	}
  ...
  +	if peerErr == nil && controlErr == nil && peer == control {
  +		return fmt.Errorf("IMEX SERVER_PORT and IMEX_CMD_PORT must be different, both are set to %d", peer)
  +	}
  ```
  ```diff
  +	if err := imex.ValidateConfigOverrides(imexConfigOverrides); err != nil {
  +		return fmt.Errorf("invalid imex-config-overrides: %w", err)
  +	}
  ```
  </details>

### 后续发展方向 [AI]
- DRA 主线目前在补"动态 MIG 和 Fabric Manager 分区"这类硬切分场景的失败回滚和互斥规则,MPS 和 FM 分区暂时互斥。软共享(MPS)和 NVLink 分区还不能叠加使用,这是 DRA 路径相对 HAMi 软切分的一个实际约束。证据边界:只看了本期 diff,没有逐个展开 PR 的讨论。

## NVIDIA/nvidia-container-toolkit: c1f2e3e7 -> a66734b5
- 比较: c1f2e3e7c5d5b3402755e7e54a2fef3707ced729 -> a66734b5 | ahead=4 | files=9 | Release: v1.20.2
- https://github.com/NVIDIA/nvidia-container-toolkit/pull/2274

### AI 总结重点(源码 diff 为据)
- **GDS 的 udev 挂载范围收窄**:`NewGDSDiscoverer` 挂载的目录从整个 `/run/udev` 改为只挂 `/run/udev/data`(设备数据库)。新增测试覆盖了宿主机没有 `/run/udev/data` 时不挂载的情况。容器里 GDS 所需的 udev 信息仍在,但不再能看到 `/run/udev` 下的 control socket 等其他内容。另一条提交是 `opencontainers/cgroups` 从 0.1.0 升到 0.1.1(只改了 go.mod 和 vendor)。
  <details><summary>代码依据 internal/discover/gds.go</summary>

  ```diff
  -		[]string{"/run/udev"},
  +		[]string{"/run/udev/data"},
  ```
  </details>

## 本期无实质改动(折叠)
<details><summary>展开 5 个仓</summary>

- NVIDIA/gpu-driver-container:无新提交(HEAD 仍为 7f473201),OS/预编译矩阵没有变化。
- NVIDIA/dcgm-exporter:无新提交(HEAD 仍为 517dd340),指标语义没有变化。
- NVIDIA/DCGM:无新提交(HEAD 仍为 6ef20c75)。
- NVIDIA/mig-parted:无新提交(HEAD 仍为 186a9696)。
- kai-scheduler/KAI-Scheduler:无新提交(HEAD 仍为 8c9c67a0),Release 仍为 v0.19.2。

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-13 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-13 -->
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=8b81defb9d7d92761c2dc55dda10c9aed7f12171 branch=main release=v26.7.3 scanned=2026-12-13 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=e7b363ce3bbba7d6950ecebb4e0f61900a6dd38f branch=main release=v0.20.2 scanned=2026-12-13 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=186a96969be69d26488dc67ceebb5ecff0d18157 branch=main release=v0.15.2 scanned=2026-12-13 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=a66734b52cc52ea9fd8450ab941c1aced1114218 branch=main release=v1.20.2 scanned=2026-12-13 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=8c9c67a0bde398d03182441e2bf2ec8b65de9d26 branch=main release=v0.19.2 scanned=2026-12-13 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=e0222fa464bb2bc7eca8efe526b59d3577e48b7c branch=main release=v0.5.1 scanned=2026-12-13 -->
