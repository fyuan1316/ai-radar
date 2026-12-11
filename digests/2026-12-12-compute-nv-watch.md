# NVIDIA 算力栈 diff 雷达 2026-12-12

## 摘要
- **静态 MIG 配置兜底被 gpu-operator 和 mig-parted 同时拿掉了(作者相同,协同改动)**。gpu-operator #3268 删除了 625 行的 `default-mig-parted-config` ConfigMap 以及它在 mig-manager 里的挂载,`DEFAULT_CONFIG_FILE` 环境变量也不再注入。mig-parted #598 删除了 `setupMigConfig()` 中 `ErrNoProfilesDiscovered` → `DEFAULT_CONFIG_FILE` 的回退分支,systemd 包里的 `config-default.yaml`(613 行)也一并删除。现在 MIG 配置只有两个来源:按硬件生成,或用户自带的 custom config。没有 custom config 时,硬件生成一旦失败,mig-manager 直接启动失败。提交说明给的理由是:需要这个兜底的 R535 驱动已不再支持。
- **gpu-operator 的 GPUCluster/DRA 路径接入了上游 DRA CRD 和 alpha 版静态 IMEX(#3325)**。新增 `config/crd/external/`,原样拷贝上游的 3 份 CRD,其中 `ComputeDomainDaemonSet` 是全新的集群级 CRD;`ComputeDomain` 新增 `spec.channels`,与原来的 `channel` 二选一。operator 会在渲染前校验 IMEX 生命周期(perComputeDomain/static/hostManaged)和 controller、kubelet plugin 两侧的 feature gate 是否一致。控制器开启 leader election,Deployment 改为 `Recreate` 策略。**chart 默认的 DRA 镜像从 `nvcr.io/nvidia/...:v0.5.1` 改成了 k8s staging 仓库的 `v0.6.0-dev-b1d428c3`,OLM CSV 也同步换了**。
- **gpu-operator 的 must-gather 从 shell 移植到 Go(#3308)**:新增 `cmd/must-gather` 和 `internal/diagnostics` 包(gather.go 603 行),并单独构建 `must-gather` 镜像(ubi9-minimal)。镜像内二进制路径为 `/usr/bin/gather`,可以直接作为 OpenShift `oc adm must-gather` 插件运行。其余 7 仓:dra-driver 只改了文档站,k8s-device-plugin 只升了基础镜像,另外 5 仓没有新提交。

## 当日重要改变
- NVIDIA/gpu-operator [弃用/移除] 删除 `assets/state-mig-manager/0400_configmap.yaml`(-625,即 `default-mig-parted-config`)、常量 `MigPartedDefaultConfigMapName` 和 DaemonSet 里固定挂载的 `mig-parted-config` 卷。`TransformMIGManager` 改为只在设置了 `migManager.config.name` 时才挂卷并注入 `CONFIG_FILE`,不再注入 `DEFAULT_CONFIG_FILE`。 https://github.com/NVIDIA/gpu-operator/pull/3268
- NVIDIA/mig-parted [弃用/移除] 删除 `deployments/systemd/config-default.yaml`(-613),rpm/deb/tarball 三种包都不再安装它。`cmd/nvidia-mig-manager/main.go` 删掉了 `discovery.ErrNoProfilesDiscovered` 时回退到 `DEFAULT_CONFIG_FILE` 的分支。 https://github.com/NVIDIA/mig-parted/pull/598
- NVIDIA/gpu-operator [API/CRD变更] 新增 `config/crd/external/`,原样拷贝上游 `dra-driver-nvidia-gpu@b1d428c3` 的 3 份 CRD(新增 `computedomaindaemonsets` v1beta1 cluster-scope、`computedomaincliques`,`computedomains` 有改动),通过 `make sync-crds` 同步到 Helm `crds/` 和 OLM bundle。`ComputeDomain` 新增 `spec.channels`(1–32 项,CEL 校验 claim 模板名唯一),`channel` 不再是必填,改由 CEL `has(self.channel) != has(self.channels)` 保证二选一。 https://github.com/NVIDIA/gpu-operator/pull/3325
- NVIDIA/gpu-operator [新能力] `internal/state/dra_driver.go` +232:新增 `resolveIMEXDaemonLifecycle` / `validateComputeDomainFeatureGateAgreement` / `resolveDRAFeatureGates` / `draOperandFailure`,支持 alpha 静态 IMEX,CR 配置冲突在渲染期就报错。新增 DeviceClass `compute-domain-channel.nvidia.com`。controller 的 RBAC 新增 `resourceclaims/driver` 的 `arbitrary-node:update` 权限以及 pods 的 delete 权限。 https://github.com/NVIDIA/gpu-operator/pull/3325
- NVIDIA/gpu-operator [新能力] 新增顶层 `cmd/must-gather` 和 `internal/diagnostics` 包,新增 `docker/must-gather.Dockerfile`,release workflow 增加 `must-gather:main-latest` / `:latest` 镜像打 tag。 https://github.com/NVIDIA/gpu-operator/pull/3308

其他官方信号的核对结果:
- `[版本跨档]`:未命中。9 仓的 Release 字段与上期一致,KAI 仍是 v0.19.2,本期没有新提交。另外 gpu-operator 把 chart/CSV 里的 DRA 驱动默认版本从 v0.5.1 改成 `v0.6.0-dev-b1d428c3`。这不是 gpu-operator 自身的 Release,但属于默认镜像改到 dev 版本,单独记在 gpu-operator 一节。
- `[架构方向]`:未命中。9 仓都没有 `docs/proposals` / `/design/` 下的改动,也没有删除顶层 package。
- ClusterPolicy 的高价值信号文件 `api/nvidia/v1/clusterpolicy_types.go` 本期没有改动。
- #3246(gpu-config 系列)仍为 open,#3259(GPUCluster/DRA 栈)仍未合入。issue 待办里新出现一项 `NVIDIA/k8s-driver-manager#345`。

## NVIDIA/gpu-operator: 2b404abe -> 32441642
- 比较: 2b404abe7efb6a30e6c186995cc72e32d793a0b1 -> 32441642 | ahead=8 | files=300 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/2b404abe7efb6a30e6c186995cc72e32d793a0b1...324416429e0da245c19e221647d63e68684e1503
- helper 判为 `__OVERVIEW__`,但这是误触发:触发条件 files=300 被截断,是因为 #3338 的 k8sio 依赖 bump(`k8s.io/{api,apimachinery,client-go,apiextensions-apiserver}` v0.37.3→v0.37.4)改了大量 `vendor/` 文件。实际只有 8 个提交,其中 3 个是实质提交。下面的结论都来自用 `commits/{sha}` 逐个补拉的 patch:1a507a33df(#3268)、0f65683744(#3325)、32847c8a45(#3308),**没有写概览**。全量提交标题已核对,"Bump" 前缀的提交只有 k8sio 这一条,它的非 vendor 改动只有 go.mod/go.sum。

### AI 总结重点(源码 diff 为据)
- **删除默认 MIG ConfigMap,只有 custom config 才挂卷(#3268)**。原来 `TransformMIGManager` 总是给 `mig-parted-config` 卷填 ConfigMap 名。用户没配置时用 `default-mig-parted-config`,并把 `config.yaml` 映射成 `config-default.yaml`、注入 `DEFAULT_CONFIG_FILE`,作为动态发现失败时的兜底。现在默认 ConfigMap 资产和常量都删了,DaemonSet 模板不再预置这个卷,只有 `hasCustomConfig` 为真时才追加卷和 `CONFIG_FILE`。顺带把所有 `Containers[0]` 改成按名字 `nvidia-mig-manager` 查找容器(`findContainerByName`),找不到就报错。
  <details><summary>代码依据 controllers/object_controls.go / assets/state-mig-manager/0600_daemonset.yaml</summary>

  ```diff
  -	// MigPartedDefaultConfigMapName indicates name of ConfigMap containing default mig-parted config
  -	MigPartedDefaultConfigMapName = "default-mig-parted-config"
  ...
  -	if hasCustomConfig {
  -		setContainerEnv(&(obj.Spec.Template.Spec.Containers[0]), "CONFIG_FILE", "/mig-parted-config/config.yaml")
  -	} else {
  -		setContainerEnv(&(obj.Spec.Template.Spec.Containers[0]), "DEFAULT_CONFIG_FILE", "/mig-parted-config/config-default.yaml")
  +	if hasCustomConfig {
  +		migConfigVolume := createConfigMapVolume(config.MIGManager.Config.Name, nil)
  +		migConfigVolume.Name = "mig-parted-config"
  +		obj.Spec.Template.Spec.Volumes = append(obj.Spec.Template.Spec.Volumes, migConfigVolume)
  ...
  +		setContainerEnv(migManagerMainContainer, "CONFIG_FILE", "/mig-parted-config/config.yaml")
  ```
  ```diff
  -        - mountPath: /mig-parted-config
  -          name: mig-parted-config
  ...
  -      - name: mig-parted-config
  -        configMap:
  -          name: "FILLED_BY_OPERATOR"
  ```
  </details>
- **存量 ClusterPolicy 的升级风险**:v26.3.0 之前的 CRD 会把 `migManager.config.name` 默认填成 `default-mig-parted-config`。代码里 `hasCustomConfig` 只判断名字是否为空,已经没有针对这个名字的特殊处理,所以它会被当作 custom config 去挂载,而 operator 不会再创建这个 ConfigMap。如果集群里这个 ConfigMap 已经不在,mig-manager Pod 会因为卷挂不上而起不来。PR 说明里明确承认了这个行为,代码与说明一致:createConfigMap 里"跳过创建默认 CM"的分支整段删除,且没有新增迁移逻辑。
  <details><summary>代码依据 controllers/object_controls.go</summary>

  ```diff
  -	// avoid creating default 'mig-parted-config' ConfigMap if custom one is provided
  -	if obj.Name == MigPartedDefaultConfigMapName {
  -		if name, isCustom := gpuv1.GetConfigMapName(config.MIGManager.Config, MigPartedDefaultConfigMapName); isCustom {
  ...
   	hasCustomConfig := config.MIGManager.Config != nil && config.MIGManager.Config.Name != ""
  ```
  </details>
- **certification 测试套件改为从 custom CM 或每节点 CM 取 single-strategy 档位**。`SelectSingleMIGProfile` 新增 `configMapName` 参数,不再在内部回退到 default CM。拿到 `1g.*` 切片类型后,还要确认 `all-1g.*` 档位真的存在于配置中才返回。
  <details><summary>代码依据 internal/certification/k8s/mig_profiles.go</summary>

  ```diff
  -func (c *Clients) SelectSingleMIGProfile(ctx context.Context, namespace, pciDeviceID string) (string, error) {
  -	configMapName := c.getMIGPartedConfigMapName(ctx)
  +func (c *Clients) SelectSingleMIGProfile(ctx context.Context, namespace, configMapName, pciDeviceID string) (string, error) {
  ...
  -			if strings.HasPrefix(sliceType, "1g.") {
  -				return "all-" + sliceType, nil
  +			profile := "all-" + sliceType
  +			if _, ok := config.MIGConfigs[profile]; ok {
  +				return profile, nil
  ```
  </details>
- **IMEX 生命周期在 operator 侧做"渲染期统一决策"(#3325)**。`resolveIMEXDaemonLifecycle` 从 controller 和 kubelet plugin 两侧的 env 读取 `IMEX_DAEMON_LIFECYCLE`。两侧取值冲突、值里带 `$(...)` 引用、或 `IMEX_ISOLATION` 不是 `domain`,都直接报错。如果两侧都没设,就从 v0.5.1 时代的 `IMEX_MODE=hostManaged` 推断,以兼容存量的 host-managed 安装;都没有则默认 `perComputeDomain`。决策结果作为 `IMEX_DAEMON_LIFECYCLE` 注入两个容器,用户 env 里的这三个键会被模板过滤掉,防止两侧各自覆盖导致不一致。
  <details><summary>代码依据 internal/state/dra_driver.go / manifests/state-dra-driver/0500_daemonset.yaml</summary>

  ```diff
  +	draIMEXLifecyclePerComputeDomain = "perComputeDomain"
  +	draIMEXLifecycleStatic           = "static"
  +	draIMEXLifecycleHostManaged      = "hostManaged"
  ...
  +		// Legacy channel isolation would silently fall back to the shared channel.
  +		if isolation, _ := lastEnvValue(operand.env, "IMEX_ISOLATION"); isolation != "" && isolation != "domain" {
  +			return "", fmt.Errorf("unsupported IMEX_ISOLATION %q on the ComputeDomain %s. Remove it and use ComputeDomainChannelReservations and ComputeDomain spec.channels for channel isolation", isolation, operand.name)
  ...
  +	// Preserve host-managed installations that used operand env with DRA v0.5.1.
  ...
  +        - name: IMEX_DAEMON_LIFECYCLE
  +          value: {{ .DRADriver.IMEXDaemonLifecycle | quote }}
  ...
  +        {{- if and (ne .Name "IMEX_DAEMON_LIFECYCLE") (ne .Name "IMEX_MODE") (ne .Name "IMEX_ISOLATION") }}
  ```
  </details>
- **feature gate 的一致性校验和"有效 gate"计算**。`resolveDRAFeatureGates` 的规则是:某个 operand 在 env 里写了 `FEATURE_GATES` 字面值,就**整体替换** `draDriver.featureGates`,不做合并。`draFeatureGateEnabled` 的优先级是:显式设置 > `AllAlpha`/`AllBeta` 分组 > 驱动默认值。`validateComputeDomainFeatureGateAgreement` 要求 `ComputeDomainChannelReservations` 在两侧必须一致;controller 开了 `ComputeDomainCliques`(默认按 beta 视为开启)时,plugin 侧也必须开(hostManaged 模式除外)。模板里 `MPSSupport` / `PassthroughSupport` 的判断从读共享 `.FeatureGates` 改为读 GPU 插件的有效 gate,所以在插件 env 里单独开 `AllAlpha` 现在也会挂载 `/lib/modules` 和 MPS RBAC。
  <details><summary>代码依据 internal/state/dra_driver.go / manifests/state-dra-driver/0500_daemonset.yaml</summary>

  ```diff
  +	gpuGates, err := resolveDRAFeatureGates(gpuEnv, cr.Spec.DRADriver.FeatureGates)
  ...
  +	renderData.MPSSupport = draFeatureGateEnabled(gpuGates, draGateMPSSupport, draGateAllAlpha, false)
  +	renderData.PassthroughSupport = draFeatureGateEnabled(gpuGates, draGatePassthroughSupport, draGateAllAlpha, false)
  ...
  +	const reservations = "ComputeDomainChannelReservations"
  +	if draFeatureGateEnabled(controllerGates, reservations, draGateAllAlpha, false) !=
  +		draFeatureGateEnabled(pluginGates, reservations, draGateAllAlpha, false) {
  +		return fmt.Errorf("%s must match on the ComputeDomain controller and kubelet plugin", reservations)
  ```
  ```diff
  -        {{- if and .FeatureGates (and (index .FeatureGates "PassthroughSupport") .FeatureGates.PassthroughSupport) }}
  +        {{- if .PassthroughSupport }}
  ```
  </details>
- **ComputeDomain 控制器从单副本无选主改为选主加 Recreate,并新增 per-workload IMEX channel 的 DeviceClass**。Deployment 的 `LEADER_ELECTION_ENABLED` 从 `"false"` 改为 `"true"`,`strategy.type: Recreate` 的注释原文是"在滚动期间串行化 IMEX claim 准入"。daemon 类 DeviceClass 只在 `ManagesIMEXDaemons` 为真时渲染,即 perComputeDomain/static 两种生命周期,hostManaged 不渲染。新增 `compute-domain-channel.nvidia.com`,用来选 `type == 'imex-channel'` 设备。controller 的 RBAC 新增 resourceclaims/resourceslices 的读权限、`resourceclaims/status` 的 update、`resourceclaims/driver`(resourceNames 限定为 `compute-domain.nvidia.com`)的 `arbitrary-node:update`,以及 pods 的 delete。可以看出控制器开始直接写 claim 状态、做 channel 预留准入。
  <details><summary>代码依据 manifests/state-dra-driver/{0600_controller-deployment,0420_deviceclass-compute-domains,0110_controller-rbac}.yaml</summary>

  ```diff
  +  strategy:
  +    type: Recreate
  ...
           - name: LEADER_ELECTION_ENABLED
  -          value: "false"
  +          value: "true"
  ```
  ```diff
  +{{- if .DRADriver.ManagesIMEXDaemons }}
  ...
  +  name: compute-domain-channel.nvidia.com
  +spec:
  +  selectors:
  +    - cel:
  +        expression: "device.driver == 'compute-domain.nvidia.com' && device.attributes['compute-domain.nvidia.com'].type == 'imex-channel'"
  ```
  ```diff
  +  - resourceclaims/driver
  +  resourceNames:
  +  - compute-domain.nvidia.com
  +  verbs:
  +  - arbitrary-node:update
  ```
  </details>
- **上游 CRD 纳入 operator 分发,默认 DRA 镜像指向 staging 的 dev 构建**。`config/crd/external/README.md` 写明 3 份 CRD 来自上游 `b1d428c3`,"do not edit locally"。`upgrade_crd.yaml` 只在 `gpuCluster.deployCR=true` 时多升级 `/opt/gpu-operator/dra-crds`;Kustomize 的 uninstall/undeploy 路径不包含这些 CRD,避免卸载时连带删掉用户的 ComputeDomain。`values.yaml` 和 CSV 里的 DRA 镜像从 `nvcr.io/nvidia/dra-driver-nvidia-gpu:v0.5.1` 换成了 `us-central1-docker.pkg.dev/k8s-staging-images/dra-driver-nvidia/dra-driver-nvidia-gpu:v0.6.0-dev-b1d428c3`。注释说明在 v0.6.0 开发期间,按 chart 默认值升级 GPUCluster 时会从 staging 拉镜像。新增 CRD `ComputeDomainDaemonSet` 的描述是:static 生命周期下每个 NVLink clique 的每个节点跑一个共享 IMEX daemon,由集群管理员而不是 Helm 创建,目的是驱动升级时不重启运行中负载的 IMEX daemon。
  <details><summary>代码依据 deployments/gpu-operator/values.yaml / config/crd/external/resource.nvidia.com_computedomaindaemonsets.yaml / deployments/gpu-operator/crds/resource.nvidia.com_computedomains.yaml</summary>

  ```diff
  -  repository: nvcr.io/nvidia
  +  # During v0.6.0 development, GPUCluster upgrades using chart defaults pull
  +  # the image from this staging registry. Allow it or mirror the matching build.
  +  repository: us-central1-docker.pkg.dev/k8s-staging-images/dra-driver-nvidia
     image: dra-driver-nvidia-gpu
  -  version: v0.5.1
  +  version: v0.6.0-dev-b1d428c3
  ```
  ```diff
  +          ComputeDomainDaemonSet runs one IMEX daemon on every node of every NVLink
  +          clique, shared by all ComputeDomains. It is used when imex.daemonLifecycle
  +          is static, where each ComputeDomain gets its own IMEX channels instead of
  +          its own IMEX daemons.
  +
  +          The cluster admin creates and updates it, not Helm, so that driver upgrades
  +          do not restart IMEX daemons under running workloads.
  ```
  ```diff
  +              channels:
  +                description: |-
  +                  Channels lists workload ResourceClaimTemplates, each backed by its own
  +                  IMEX channel. Pods using the same template share its channel. Requires
  +                  the ComputeDomainChannelReservations feature gate.
  ...
  +                maxItems: 32
  +                minItems: 1
  ...
  -            required:
  -            - channel
  ...
  +            - message: exactly one of channel and channels must be set
  +              rule: has(self.channel) != has(self.channels)
  ```
  </details>
- **GPUCluster status 现在能直接显示 DRA 驱动的崩溃原因**。`Sync` 在状态为 NotReady 时调用 `draOperandFailure`:按 Pod 名排序后,在 gpus/compute-domain(s) 容器里找非 0 退出码(CrashLoopBackOff 时读 `LastTerminationState`),取 termination message 的最后一行作为错误返回。配合三个容器新加的 `terminationMessagePolicy: FallbackToLogsOnError`,驱动启动期的 feature gate 校验失败会体现在 CR 状态里。
  <details><summary>代码依据 internal/state/dra_driver.go</summary>

  ```diff
  -	return s.syncObjects(ctx, cr, objs)
  +	status, err := s.syncObjects(ctx, cr, objs)
  +	if err != nil || status != SyncStateNotReady {
  +		return status, err
  +	}
  +	return status, s.draOperandFailure(ctx, cr.Spec.DRADriver.IsComputeDomainsEnabled())
  ...
  +			if waiting := status.State.Waiting; waiting != nil && waiting.Reason == "CrashLoopBackOff" {
  +				terminated = status.LastTerminationState.Terminated
  +			}
  ```
  </details>
- **must-gather 用 Go 重写并单独出镜像(#3308)**。`cmd/must-gather/main.go` 通过 `os.Args[0] == "/usr/bin/gather"` 判断自己是否以 must-gather 插件身份运行:是则产物固定写到 `/must-gather`,否则写到 `$ARTIFACT_DIR` 或 `/tmp/nvidia-gpu-operator_<ts>`。`internal/diagnostics/gather.go` 收集节点、operator/operand Pod、DaemonSet,用 `k8s.io/kubectl/pkg/describe` 生成 describe 输出,并在 driver Pod 里 exec `nvidia-bug-report.sh` 和 `nvidia-smi/lsof/fuser/ps`。镜像基于 `ubi9/ubi-minimal`,ENTRYPOINT 为 `/usr/bin/gather`。本 commit 没有删除旧的 shell 版 `hack/must-gather.sh`(文件列表里没有 removed 项)。
  <details><summary>代码依据 cmd/must-gather/main.go / docker/must-gather.Dockerfile / internal/diagnostics/gather.go</summary>

  ```diff
  +const (
  +	pluginBinaryPath  = "/usr/bin/gather"
  +	pluginArtifactDir = "/must-gather"
  +)
  ...
  +	runsAsPlugin := os.Args[0] == pluginBinaryPath
  +	switch {
  +	case runsAsPlugin:
  +		*artifactDir = pluginArtifactDir
  ```
  ```diff
  +FROM registry.access.redhat.com/ubi9/ubi-minimal:latest@sha256:597d5863...
  +COPY --from=builder /workspace/must-gather /usr/bin/gather
  +ENTRYPOINT ["/usr/bin/gather"]
  ```
  ```diff
  +	generate := []string{"bash", "-c", "cd /tmp && nvidia-bug-report.sh"}
  +	if err := g.exec(ctx, pod, container, generate, g.execOutput, g.execOutput); err != nil {
  ```
  </details>

### 后续发展方向 [AI]
- **MIG 的配置来源收敛到"按硬件生成 + 每节点 ConfigMap"**。operator 和 mig-parted 两侧同时删除了静态兜底,同一位作者在 operator 端前移了"custom config 才挂卷",在 mig-parted 端改成"总是发布生成的配置"。由此看,MIG 档位的权威来源正在变成运行时从 NVML 发现的结果,手写 YAML 档位表退出默认路径。依据:#3268 删除 625 行 CM,#598 删除 613 行 yaml 和回退分支。证据只覆盖 diff 本身,没有看到 R535 支持矩阵文档的改动。
- **ComputeDomain 从"每个域一套 IMEX daemon"转向"共享 daemon + 每个负载一条 channel"的多租户模型**。新的 `ComputeDomainDaemonSet` 按 clique 常驻 daemon,`spec.channels` 为每个 ResourceClaimTemplate 预留独立 channel,依赖 K8s `DRAConsumableCapacity`(values 注释原文)。控制器获得了 `resourceclaims/driver` 写权限并改为选主串行准入。这说明 NVLink 多节点域在朝"共享基础设施 + 细粒度隔离"演进,适合大集群里同时跑多个小任务。证据来自 operator 侧同步的 CRD 和 RBAC;上游 v0.6.0 里 controller 的具体实现本期没有读到(上游 dra-driver 仓本期只有文档改动)。
- **gpu-operator 与 DRA v0.6.0 绑在一起推进**。main 分支 chart 默认拉 staging 的 dev 镜像,说明 GPUCluster(DRA 栈)路径会和 DRA v0.6.0 同步发版;正式发布前应该会把镜像改回 nvcr.io。在那之前,直接用 main 分支 chart 部署的环境存在供应链和可用性风险。证据为 values.yaml 和 CSV 的镜像改动。
- 对我们产品的启示:① 如果自家 operator 也给 MIG 档位维护静态兜底表,要评估是否跟随"只信硬件发现",并为存量 `default-mig-parted-config` 引用设计迁移,上游自己没做迁移,把风险留给了用户;② IMEX/NVLink 域的多租户隔离(共享 daemon + 独立 channel)是 GB200/NVL72 类集群的企业能力差异点,值得纳入路线图;③ Go 版 must-gather 采用 OpenShift 插件约定,这类可诊断性对标 OAI 时是加分项。

## NVIDIA/mig-parted: 472923a9 -> 186a9696
- 比较: 472923a9c0208ae1ec313f66a61f215d3dd5880b -> 186a9696 | ahead=2 | files=7 | Release: v0.15.2
- https://github.com/NVIDIA/mig-parted/compare/472923a9c0208ae1ec313f66a61f215d3dd5880b...186a96969be69d26488dc67ceebb5ecff0d18157
- 实质提交只有 1 个:Always publish generated MIG profiles and remove static fallback(#598) https://github.com/NVIDIA/mig-parted/pull/598 。`main.go` 中被截断的 `start()` hunk 已用 compare API 补拉。

### AI 总结重点(源码 diff 为据)
- **`setupMigConfig()` 拆分为 `migConfigPath()` 和 `publishGeneratedConfig()`,并且总是发布生成的配置**。原逻辑是:有 custom config 就直接返回,**不发布**每节点 ConfigMap;生成失败且错误为 `ErrNoProfilesDiscovered` 时回退到 `DEFAULT_CONFIG_FILE`。新逻辑下,无论有没有 custom config,都会生成配置并写入每节点 ConfigMap(`createNodeConfigMap`)。生成失败时,没有 custom config 则 `start()` 直接返回错误,有 custom config 则只打 Warn 后继续。`discovery` 包的 import 也已移除。
  <details><summary>代码依据 cmd/nvidia-mig-manager/main.go</summary>

  ```diff
  -	// Use custom config if provided
  -	if configFileFlag != "" {
  ...
  -		return configFileFlag, nil
  ...
  -		if errors.Is(err, discovery.ErrNoProfilesDiscovered) {
  -			log.Warn("No MIG profiles discovered. Checking for default config")
  -			defaultPath := os.Getenv("DEFAULT_CONFIG_FILE")
  ...
  -			return "", fmt.Errorf("dynamic generation failed and no default config available: %w", err)
  ```
  ```diff
  -	configPath, err := setupMigConfig(ctx, clientset)
  +	configPath, err := migConfigPath()
   	if err != nil {
  -		return fmt.Errorf("failed to setup MIG config: %w", err)
  +		return err
  +	}
  +	// Always publish generated MIG config to a ConfigMap.
  +	// When a custom config is set, generation failures are considered non-fatal.
  +	if err := publishGeneratedConfig(ctx, clientset); err != nil {
  +		if configFileFlag == "" {
  +			return err
  +		}
  +		log.Warnf("Failed to publish generated MIG config, continuing because a custom config is set: %v", err)
   	}
  ```
  </details>
- **systemd 部署路径同样删除了静态兜底**。`service.sh` 在 `generate-config` 失败时的回退顺序从"已有 config.yaml → config-default.yaml"改为"`MIG_PARTED_CONFIG_FILE`(当它不等于 config.yaml 时)→ 已有 config.yaml → 报错退出"。`config-default.yaml` 已从 rpm spec(Source10/11 重新编号)、deb Makefile、tarball install.sh 和 Dockerfile.tarball 中全部删除。
  <details><summary>代码依据 deployments/systemd/service.sh / packages/rpm/SPECS/nvidia-mig-manager.spec</summary>

  ```diff
  -DEFAULT_CONFIG_FILE="${CURRDIR}/config-default.yaml"
  ...
  +elif [ -n "${MIG_PARTED_CONFIG_FILE:-}" ] && [ "${MIG_PARTED_CONFIG_FILE}" != "${CONFIG_FILE}" ]; then
  +	echo "Warning: Config generation failed, using custom config ${MIG_PARTED_CONFIG_FILE}" >&2
   elif [ -f "${CONFIG_FILE}" ]; then
   	echo "Warning: Config generation failed, using existing ${CONFIG_FILE}" >&2
  -elif [ -f "${DEFAULT_CONFIG_FILE}" ]; then
  -	echo "Warning: Config generation failed, using fallback ${DEFAULT_CONFIG_FILE}" >&2
  -	cp "${DEFAULT_CONFIG_FILE}" "${CONFIG_FILE}"
  ```
  ```diff
  -/etc/nvidia-mig-manager/config-default.yaml
  ```
  </details>

### 后续发展方向 [AI]
- 每节点 ConfigMap 从"仅在无 custom config 时发布"变成"总是发布",意味着它正在成为节点真实 MIG 能力的稳定观测面。operator 的 certification 已经改为从它读取档位(见 gpu-operator 一节)。可以推断后续调度器或 UI 侧会以它作为 MIG 能力清单。证据只覆盖 mig-parted 和 operator 两处消费者,没有看到 device-plugin/DRA 读取它。

## kubernetes-sigs/dra-driver-nvidia-gpu: 074bad1d -> 885c5e3a
- 比较: 074bad1d264aa18632dab3631030c13335aec29a -> 885c5e3a | ahead=2 | files=23 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1694
- **只有文档站改动,没有驱动代码**。新增 `site/scripts/build-versions.sh`:从 `v0.5.1` 这个 seed 起,按 semver 枚举 tag,只收录含 `site/hugo.toml` 的 tag,用 git worktree 逐版本构建 Hugo 站点,生成 "vX (stable)" / 历史版本 / "Dev" 三类版本菜单。另新增 `site/Dockerfile`、`version-banner.html`、`legacy-redirects`,文档内部链接改为 `relref`。从中能读出的信号是:文档站从 v0.5.1 起按版本分开维护,为 v0.6.0 发版做准备,与 gpu-operator 本期 pin 的 `v0.6.0-dev` 对得上。
  <details><summary>代码依据 site/scripts/build-versions.sh</summary>

  ```diff
  +seed=v0.5.1
  +declare -a versions=()
  +stable_tags=$(git tag --list --sort=version:refname)
  ...
  +    # Exclude historic tags that predate the Hugo site.
  +    git cat-file -e "refs/tags/$tag:site/hugo.toml" 2>/dev/null || continue
  ...
  +    printf '[[params.versions]]\nversion = "Dev"\nurl = "/dev/docs/"\n'
  ```
  </details>

## 本期无实质改动(折叠)
<details><summary>展开 6 个仓</summary>

- NVIDIA/k8s-device-plugin:helper 判为 `__EMPTY__ (仅 bump/CI/merge)`,ahead=2。已用 compare API 核对:唯一改动文件是 `deployments/container/Dockerfile`(`nvidia/distroless/go` 升到 v4.2.6,#2206),time-slicing/MPS 配置面没有变化。
- NVIDIA/nvidia-container-toolkit:无新提交(HEAD 仍为 c1f2e3e7)。
- NVIDIA/gpu-driver-container:无新提交(HEAD 仍为 7f473201),OS/预编译矩阵没有变化。
- NVIDIA/dcgm-exporter:无新提交(HEAD 仍为 517dd340),指标语义没有变化。
- NVIDIA/DCGM:无新提交(HEAD 仍为 6ef20c75)。
- kai-scheduler/KAI-Scheduler:无新提交(HEAD 仍为 8c9c67a0),Release 仍为 v0.19.2。

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-12 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-12 -->
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=324416429e0da245c19e221647d63e68684e1503 branch=main release=v26.7.3 scanned=2026-12-12 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=440f147744047be13e5fff7832fd258ec938c415 branch=main release=v0.20.2 scanned=2026-12-12 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=186a96969be69d26488dc67ceebb5ecff0d18157 branch=main release=v0.15.2 scanned=2026-12-12 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=c1f2e3e7c5d5b3402755e7e54a2fef3707ced729 branch=main release=v1.20.2 scanned=2026-12-12 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=8c9c67a0bde398d03182441e2bf2ec8b65de9d26 branch=main release=v0.19.2 scanned=2026-12-12 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=885c5e3a74cf2c0204df6f82d411af12606e5cac branch=main release=v0.5.1 scanned=2026-12-12 -->
