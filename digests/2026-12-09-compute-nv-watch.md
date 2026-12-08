# NVIDIA 算力栈 diff 雷达 2026-12-09

## 摘要
- **gpu-operator 开始做节点级 GPU 参数管理("GPU configuration manager",#3246 系列 13 个 PR,本期合入 1–5)**:新增 `internal/gpuconfig/*` 五个包。它从 ConfigMap(`gpu-config-node-<node>` / `gpu-config-pool-<pool>`)读一份 v1 文档,按 PCI deviceID 或产品名 glob 匹配每张 GPU,通过 NVML 设置功耗上限、锁定的 GPU/显存频率和 ECC 模式。决策按"驱动加载"记录在节点 tmpfs 的状态文件里,同步状态写到节点标签 `nvidia.com/gpu-config.state`(in-sync/out-of-sync)。operator 首次把 go-nvml 列为直接依赖。**目前只有库代码,还没有 operand、CRD 字段或二进制调用它**(PR 原文就是 "Not used yet")。
- **gpu-operator 去掉了 reconcile 里不改变任何东西的 API 写入(#3228)**:ClusterPolicy 和 NVIDIADriver/GPUCluster 两条路径都改成先读缓存:对象缺失才 Create,存在才 Delete,未变更就跳过 Update。比较方式按资源类型分三档:ContentEqual、HashEqual、每次都更新。PR 自测稳态写入从每次 150 降到 5。**副作用**:落在 HashEqual 档的类型(SCC、ServiceMonitor、PrometheusRule、DaemonSet 及其他默认类型),直接在集群里手改不再被 reconcile 覆盖回去。
- **dra-driver-nvidia-gpu 整体撤回 #1542(#1686)**:11-22 期报过的"Fabric Manager 分区激活前关闭 persistence、激活前做活跃分区重叠检查、释放后对整卡 claim 补开 persistence"三处逻辑全部删掉,`ActivatePartition` 恢复为单参数。撤回理由是"这些改动是为了让 A100 支持 FM 分区,而 A100 不打算支持"。11-22 期的相应结论作废。

## 当日重要改变
- NVIDIA/gpu-operator [新能力] 新增 `internal/gpuconfig/{config,apply,apply/nvmllib,statefile,loadid,status}`,以及 `internal/driver`(驱动就绪判定)、`internal/objsync`(对象同步)两个顶层 internal 包;同时新增节点标签常量 `nvidia.com/gpu-config.state` 和 ConfigMap 命名约定 `gpu-config-node-*`/`gpu-config-pool-*`。 https://github.com/NVIDIA/gpu-operator/issues/3246
- NVIDIA/gpu-operator [行为变更·reconcile 语义,非官方信号] 未变更的对象不再写入。HashEqual 档的资源(SCC/ServiceMonitor/PrometheusRule/DaemonSet/默认类型)在集群里被直接修改后,只要 manifest 的哈希没变,就不会被纠正。 https://github.com/NVIDIA/gpu-operator/pull/3228
- kubernetes-sigs/dra-driver-nvidia-gpu [弃用/移除] Revert #1542:删除 FM 分区激活前的活跃分区重叠检查,以及 persistence 关闭/恢复逻辑;同时删掉文档里的 "Persistence during activation" 一节。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1686

其他官方信号的核对结果:
- `[API/CRD变更]`:没有命中。gpu-operator 本期没有改动 `api/nvidia/v1/clusterpolicy_types.go`,也没有改动任何 `*_types.go`/CRD(全量 72 个文件已核对)。
- `[版本跨档]`:没有命中。9 个仓的 Release 都和上期相同。KAI 的 releases 列表前 8 个 tag 中最大 semver 仍是 v0.19.1。
- `[架构方向]`:没有命中。本期没有 `docs/proposals`、`/design/` 下的改动。

## NVIDIA/gpu-operator: 12847663 -> f72d8f8f
- 比较: 128476631c76afdabe42c49664f8fc7aae158ab8 -> f72d8f8f | ahead=12 | files=72 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/128476631c76afdabe42c49664f8fc7aae158ab8...f72d8f8f3995d6e55a410a967b7f4e24a4d5c478
- 全量提交已用 compare API 核对,共 12 个,没有被 Bump 过滤吞掉的内容提交:gpu-config 1–5(#3247 https://github.com/NVIDIA/gpu-operator/pull/3247 、#3248 https://github.com/NVIDIA/gpu-operator/pull/3248 、#3249 https://github.com/NVIDIA/gpu-operator/pull/3249 、#3250 https://github.com/NVIDIA/gpu-operator/pull/3250 、#3251 https://github.com/NVIDIA/gpu-operator/pull/3251)和 #3228 https://github.com/NVIDIA/gpu-operator/pull/3228 ,其余为 merge 提交。
- helper 节选只覆盖了 `object_controls.go`、`apply.go`、`statefile/file.go` 的前 80 行。`schema.go`/`document.go`/`match.go`/`apply.go` 的全文、`statefile/state.go`/`loadid.go`/`status/sync.go`/`driver/ready.go`/`objsync.go`/`state_skel.go`/`go.mod` 的 patch 都是用 compare API 补拉的。

### AI 总结重点(源码 diff 为据)
- **配置文档 schema(`config.Document`,v1)**:
  - 结构为 `version` + `gpus: map[name]Entry` + `default`。每个 `Entry` 包含 `deviceSelectors`(多个选择器同时满足才算匹配)和 `settings`。
  - 选择器 `Selector` 的 `deviceID`(`0x` 加 8 位十六进制,高 16 位是 device ID,低 16 位是 vendor ID)和 `productName`(只支持 `*` 通配,不区分大小写)必须二选一。
  - 可管理的设置只有 4 项:`powerLimit`(W)、`gpuClocks`/`memoryClocks`(MHz 区间,min 和 max 都必填)、`eccMode`(enabled/disabled)。字段为 nil 表示不管理。
  - 解析用 `YAMLToJSONStrict` + `UnmarshalStrict`:重复键、未知键、键名大小写不符都会报 `ErrSchema`。
  <details><summary>代码依据 internal/gpuconfig/config/schema.go</summary>

  ```diff
  +type Settings struct {
  +	// PowerLimit is in watts.
  +	PowerLimit   *uint32     `json:"powerLimit"`
  +	GPUClocks    *ClockRange `json:"gpuClocks"`
  +	MemoryClocks *ClockRange `json:"memoryClocks"`
  +	ECCMode      *ECCMode    `json:"eccMode"`
  +}
  +func (s *Selector) validate() error {
  +	switch {
  +	case (s.DeviceID == nil) == (s.ProductName == nil):
  +		return errors.New("must set exactly one of deviceID and productName")
  ```
  </details>
- **配置来源与匹配规则**:
  - 配置来源分两级:节点文档 `gpu-config-node-<nodeName>` 和池文档 `gpu-config-pool-<池标签值>`。池标签值会转小写、`_` 换成 `-`;生成的名字不是合法 DNS-1123 名时,视为该池没有文档。数据放在 ConfigMap 的 `config.yaml` 键下。
  - 本期的 diff 里还没有"节点文档与池文档谁优先"的代码(后续 PR)。
  - `Resolve` 在写入前先对所有 GPU 做匹配:一张 GPU 命中多个 entry 就整体报 overlap 错误,一次都不写;一个都没命中时用 `default`。
  - 文档哈希是 `sha256:` + config.yaml 原始字节的哈希,注释要求各版本算法保持一致,因为哈希会持久化到状态文件里。
  <details><summary>代码依据 internal/gpuconfig/config/document.go / match.go</summary>

  ```diff
  +	nodeDocumentPrefix = "gpu-config-node-"
  +	poolDocumentPrefix = "gpu-config-pool-"
  +func PoolDocumentName(poolLabelValue string) (string, bool) {
  +	pool := strings.ReplaceAll(strings.ToLower(poolLabelValue), "_", "-")
  +	return validName(poolDocumentPrefix + pool)
  +}
  +// Resolve matches every GPU before any setting is written, so an overlap
  +// fails the apply before its first write.
  ```
  </details>
- **NVML 写入流程(`apply.Apply`)**:
  1. `checkRanges` 先读取每张卡的 `PowerLimitConstraints`、支持的显存频率和每个显存频率下支持的 GPU 频率,把所有目标值都校验一遍,越界报 `ErrRange`。查询返回 not supported 的设置会被清掉并记为 `Skip`,所以不会写入未经校验的值。
  2. `stageECC` 写入 pending ECC 模式,只在与当前值不同时写,注释说明是为了避免每次都写 InfoROM。ECC 变更要重启后才生效。
  3. 逐卡无条件写入功耗、GPU 锁频和显存锁频。之所以不比较,是因为读回来的值可能反映的是工作负载自己改过的状态。
  4. 遇到第一个错误就停止,不回滚,错误信息里列出已经写入的项。
  - NVML 以 `INIT_FLAG_NO_GPUS` 初始化,没有 GPU 时不会失败。
  <details><summary>代码依据 internal/gpuconfig/apply/apply.go / nvmllib/nvmllib.go</summary>

  ```diff
  +// stageECC stages the ECC mode of every target that sets one. It writes the
  +// pending mode only where it differs, to avoid an InfoROM write on every apply.
  +// write sets power limit and clocks on one device. Unlike ECC, these are
  +// written unconditionally, because a value read back can reflect what a
  +// workload did.
  +	if s.GPUClocks != nil {
  +		if err := set(GPUClocks, p.Device.SetGPULockedClocks(s.GPUClocks.Min, s.GPUClocks.Max)); err != nil {
  +func (l *Library) Init() error {
  +	return toErr(l.lib.InitWithFlags(nvml.INIT_FLAG_NO_GPUS))
  ```
  </details>
- **以"驱动加载"为粒度的状态机(`loadid` + `statefile`)**:
  - `loadid.Read` 用 `/sys/module/nvidia` 目录的 inode 号作为 load ID。内核每次加载模块都会分配新 inode,同一次开机内不会重复,所以驱动一重载,旧决策就自动失效。
  - 状态文件放在 tmpfs `/run/nvidia/validations/.gpu-config-state`,文件名以点开头,避开 validator preStop 的清理 glob。读写用 flock 加锁,写入是原子的。
  - 文件中有两个对象:applier 写的 `apply{module,value(applied|skipped),config(hash),time}`,以及 gate 写的 `gate{module,time}`。
  - 包注释说明 gate 的作用是"在决策存在之前拦住 GPU allocator"。也就是说,device-plugin/DRA 要等 GPU 参数配置完成后才放行,这部分在后续 PR 里接入。
  - `status.Sync`:只有当前 load ID 的决策是 `applied`,且记录的哈希与当前文档哈希一致时,才算 `in-sync`。
  <details><summary>代码依据 internal/gpuconfig/loadid/loadid.go / statefile/state.go / status/sync.go</summary>

  ```diff
  +const ModulePath = "/sys/module/nvidia"
  +// path, normally ModulePath. The kernel gives the directory a new inode at
  +// every module load, so the load ID changes on every reload and never repeats
  +	return st.Ino, true, nil
  +// applier, which configures the GPUs, records its decision there; the gate,
  +// which holds GPU allocators until that decision exists, records its passes.
  +const SyncLabel = "nvidia.com/gpu-config.state"
  +	if s.AppliedForLoad(l) && s.Apply.Config == h {
  +		return InSync
  ```
  </details>
- **驱动就绪判定收归 `internal/driver`**:
  - `Ready(dir, operatorManaged)` 读取 `driver-ready` 文件(KEY=VALUE 格式,必须包含 `IS_HOST_DRIVER`)。如果是 operator 管理的容器化驱动,还要求存在 `.driver-ctr-ready`;主机驱动或非 operator 管理的驱动容器不等这个文件,否则会永远等下去。
  - `ManagedByOperator` 的判据是:驱动 DaemonSet 的 controller owner 是 `ClusterPolicy` 或 `NVIDIADriver`。注释说明这与 nvidia-validator 驱动步骤的判断一致。
  <details><summary>代码依据 internal/driver/ready.go</summary>

  ```diff
  +	// A driver container the operator doesn't manage never writes
  +	// CtrReadyFile, so waiting for it there would wait forever.
  +	if info.IsHostDriver || !operatorManaged {
  +		return info, true, nil
  +	}
  ```
  </details>
- **reconcile 去掉无效写入(#3228)**:
  - ClusterPolicy 路径:`object_controls.go`(+56/-451)里的每个控制函数都改为调用 `n.syncObjectState(obj, live, objsync.Options{...})`。
  - `objsync.Sync` 的流程:先从缓存 Get;`EnsureAbsent` 时只在对象存在时 Delete;对象不存在时 Create;对象存在且 `UpToDate` 返回 true 时跳过 Update。
  - 比较策略分三档:
    - ContentEqual(比较 label、注解、ownerRef 和正文):RBAC 四类、ConfigMap、RuntimeClass,GPUCluster 路径上还包括 ServiceAccount 和 DeviceClass。
    - HashEqual(只比较 `NvidiaAnnotationHashKey`):SCC、ServiceMonitor、PrometheusRule,以及 GPUCluster 路径 `upToDateCheck` 的 default 分支。
    - 每次都 Update:Service、Deployment、ResourceClaimTemplate、VAP/VAPB。
  - ClusterPolicy 路径的 ServiceAccount 用 `Exists`,只创建、不更新。
  - GPUCluster 路径的 `getObj` 改为在 scheme 认识该类型时读 typed 对象,从而走 informer 缓存而不是直连 API server。`mergeDeployment` 会保留 `deployment.kubernetes.io/revision` 注解。
  - 注意:PR 描述里写的是新增 `internal/utils/sync_object.go`、`SyncOptions.CreateOnly`,diff 里实际是 `internal/objsync` 包和 `Exists`/`HashEqual`。描述已经过时,本条以 diff 为准。
  <details><summary>代码依据 internal/objsync/objsync.go / internal/state/state_skel.go</summary>

  ```diff
  +// HashEqual reports whether live has the same hash annotation as desired. ...
  +// HashEqual does not detect a change that is made directly to the live object.
  +	default:
  +		// The API server or an installed CRD can fill in fields that the manifest leaves empty.
  +		return objsync.HashEqual
  -	err := s.createObj(ctx, desiredObj)
  -	if err == nil {
  +	currentObj := desiredObj.DeepCopy()
  +	err := s.getObj(ctx, currentObj)
  +	if apierrors.IsNotFound(err) {
  ```
  </details>
- **依赖**:`go.mod` 新增直接依赖 `github.com/NVIDIA/go-nvml v0.13.5-0`,`sigs.k8s.io/json` 从间接依赖升为直接依赖。operator 仓第一次自己链接 NVML,不再只通过 validator/toolkit 间接使用。
  <details><summary>代码依据 go.mod</summary>

  ```diff
  +	github.com/NVIDIA/go-nvml v0.13.5-0
  +	sigs.k8s.io/json v0.0.0-20250730193827-2d320260d730
  ```
  </details>

### 后续发展方向 [AI]
- **GPU 运行参数正在成为 operator 的声明式管理对象**:功耗、锁频和 ECC 以前要靠 DaemonSet 里跑 `nvidia-smi` 脚本,或者由 DCGM 策略管理。现在形态是:ConfigMap 文档、按节点/池分级、按驱动加载持久化、节点标签上报状态。gate 拦住 allocator 的设计意味着,GPU 在参数生效之前不会被 device-plugin/DRA 分配出去。
  - 证据只覆盖库代码。PR 6–13(operand DaemonSet、`gpu-config` init container、ClusterPolicy 开关字段,以及配套的 k8s-driver-manager#332)尚未合入。ClusterPolicy 会不会新增字段,要等后续 PR 才能判断。
- **按驱动加载区分状态,说明他们在为"驱动热升级/重载后自动重新下发参数"做准备**。这与 k8s-driver-manager 的联动(issue 里列了 PR #332)指向同一条链路:驱动重载 → load ID 变化 → gate 重新拦截 → applier 重新下发。
- **reconcile 降写**是大规模集群(PR 用 KWOK 测到 2500 个节点)的扩展性工作。代价是 HashEqual 档的资源在集群里被直接修改后不再被纠正。这是"降 API 压力"和"强一致纠偏"之间的有意取舍。

### 对我们产品的启示
- 如果我们的产品也提供 GPU 功耗/频率治理,可以对齐这套 schema:按 deviceID/productName 选卡、entry 重叠时整体失败、写入前先按 NVML 返回的范围预检、ECC 只在不同时写入以避免写 InfoROM。"用 sysfs inode 作为驱动加载 ID"这个技巧可以直接借用,用来判断驱动重载后哪些状态需要重放。
- 和 NVIDIA 的差异点:他们把"参数就绪"做成了分配前置门(gate)。如果我们的调度器或设备插件有自己的就绪门,将来与 gpu-operator 共存时会出现两套门,需要提前规划顺序。
- 如果我们在 gpu-operator 之上用 GitOps 或手工 patch 修改 ServiceMonitor、SCC 等资源,升级到包含 #3228 的版本后,这些改动不会再被 operator 覆盖回去(以前会)。这对运维可能是好事,也可能造成配置漂移,需要在兼容性说明里写清楚。

## kubernetes-sigs/dra-driver-nvidia-gpu: fcc79785 -> c03a487d
- 比较: fcc79785e778bf01701bcd7e4663ea40f494e500 -> c03a487d | ahead=2 | files=8 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/fcc79785e778bf01701bcd7e4663ea40f494e500...c03a487d9870546f53ad60636533dd1b635a902a
- 提交:Revert #1542(6caf8c99)与 merge #1686。理由出自 PR 正文:"reversing changes made to allow FM partitioning on A100 GPUs which we are not planning to support"。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1686

### AI 总结重点(源码 diff 为据)
- **`fabricmanager.Manager.ActivatePartition` 恢复成单参数,只做幂等判断**:
  - 删除 `prepare func() error` 回调。
  - 删除"全量拉取分区表 → 确认目标分区仍受支持 → 检查目标分区 GPU 是否与活跃分区重叠"这段逻辑,改回 `isPartitionActivated` 判断后直接 `ActivateFabricPartition`。
  - 影响:与活跃分区重叠的激活请求不再由驱动预先拒绝,改为由 FM 自己报错。
  <details><summary>代码依据 pkg/fabricmanager/manager.go</summary>

  ```diff
  -func (m *Manager) ActivatePartition(partitionID int, prepare func() error) error {
  +func (m *Manager) ActivatePartition(partitionID int) error {
  -	partitions, err := m.client.GetSupportedFabricPartitions()
  +	activated, err := m.isPartitionActivated(partitionID)
  -			if slices.Contains(physicalIDs, gpu.PhysicalID) {
  -				return fmt.Errorf("fabricmanager: partition %d overlaps active partition %d", partitionID, partition.ID)
  ```
  </details>
- **`DeviceState` 两端的 persistence 处理一起删除**:
  - `activateFabricPartition` 不再在激活前对分区内每张 GPU 调用 `disableGPUPersistenceMode`。
  - `deactivateFabricPartition` 不再在 FM 去激活后对整卡 claim 调用 `enableGPUPersistenceMode`。
  - `nvlib.go` 改回包函数写法 `nvml.DeviceGetPersistenceMode(device)`。
  - 文档 `fabric-manager-partitioning.md` 删除整节 "Persistence during activation"。
  - 删除测试文件 `fabricmanager_persistence_test.go`(378 行)。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  -	// Full GPUs stay on the NVIDIA driver and do not pass through VFIO
  -	// Unconfigure, which restores persistence. Enable it only after the
  -	// partition is inactive, including on retries after partial cleanup.
  -	if err := s.fmManager.ActivatePartition(partitionID, func() error {
  -		// FM can fail with NV_ERR_IN_USE while persistence keeps a GPU
  -		// initialized. VFIO Configure disables persistence too, but runs
  -		// after activation and does not cover full-GPU container claims.
  +	if err := s.fmManager.ActivatePartition(partitionID); err != nil {
  ```
  </details>

### 后续发展方向 [AI]
- **11-22 期结论更正**:当时把 #1542 解读为"NVSwitch 多卡分区路径在补时序正确性",并推断"整卡容器 claim 走不同代码路径需分别压测"。现在维护者明确说明这套逻辑只是为 A100 服务,且 A100 不在 FM 分区的支持范围内。所以那条结论不再成立:DRA 驱动的 FM 分区能力以 Hopper 及以后的机型为准。
  - 证据只覆盖 revert diff 和 PR 正文一句话。未见官方的机型支持矩阵文档变化,本期文档 diff 只删了 persistence 一节。
- 删除重叠预检后,分区冲突重新依赖 FM 的错误返回。这说明分区生命周期的串行化仍然由调用方(`DeviceState`)负责,而不是由 Manager 负责。

### 对我们产品的启示
- 如果我们的产品计划在 A100(NVSwitch 机型)上通过 DRA 驱动做 FM 分区,上游已明确不支持,不要依赖它,需要自研或保持整机分配。11-22 期"按形态分别压测"的建议,范围收缩为 Hopper 及以后的机型。

## 本期无实质改动(折叠)
- NVIDIA/nvidia-container-toolkit:00348b56 -> dc14ea0b,仅 distroless 基础镜像 bump(EMPTY)
- NVIDIA/mig-parted:89e02642 -> 2aa9853c,ahead=12,没有产品逻辑改动。其中 #543 让镜像构建 `fetch-tags`(修复二进制版本显示为 v0.0.0 的问题),其余是 go-nvml 0.13.4-1→0.13.5-0、go-systemd、distroless、Actions 的 bump。 https://github.com/NVIDIA/mig-parted/pull/543
- kai-scheduler/KAI-Scheduler:9bf18ac1 -> d88a8033,只改了 `AGENTS.md`(#2918,新增"已有 assignee 的工作项不得认领"规则),没有代码改动
- NVIDIA/gpu-driver-container:86e09d34 无新提交
- NVIDIA/k8s-device-plugin:df9a2c90 无新提交(Release v0.20.2)
- NVIDIA/dcgm-exporter:517dd340 无新提交(Release 4.10.0)
- NVIDIA/DCGM:6ef20c75 无新提交

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=d88a80339030607e392575c237c07cd9892f19cb branch=main release=v0.19.1 scanned=2026-12-09 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=86e09d3497b78790c94799f3b78e74c93504557b branch=main release=— scanned=2026-12-09 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=c03a487d9870546f53ad60636533dd1b635a902a branch=main release=v0.5.1 scanned=2026-12-09 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=dc14ea0b92b2ec0a569268f21bed17e43eb800b1 branch=main release=v1.20.2 scanned=2026-12-09 -->
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=f72d8f8f3995d6e55a410a967b7f4e24a4d5c478 branch=main release=v26.7.3 scanned=2026-12-09 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=2aa9853cc32cd8550669e766bbb758fc29c97a4e branch=main release=v0.15.2 scanned=2026-12-09 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-09 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=df9a2c9002ab4342e0a192f01ba58843df973d90 branch=main release=v0.20.2 scanned=2026-12-09 -->
