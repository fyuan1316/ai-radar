# 昇腾算力栈 diff 雷达 2027-01-01

## 摘要

- `mind-cluster` 新增 A960 UBG/UBOE/UB 端口故障识别与分平面恢复逻辑，并把 DRA 启动发布改为先构建快照再对外服务。
- `npu-dra-plugin` 将 DRA DeviceTaint 故障隔离、分级滞回、自动恢复和持久化接入单写者 ResourceSlice 发布链路。
- 其余 11 个纳管仓库本期无实质改动。全量 compare 显示 mind-cluster 变更还涉及 docs/presmoke，PATHPREFIX 过滤后的代码信号未受影响。

## 当日重要改变

- `mind-cluster` [新能力] A960 UBG/UBOE 端口故障被按参数面与超平面拆分处理。依据 `fault_code.go`、`ub_port_plane.go`、`ascendcommon.go`。https://gitcode.com/Ascend/mind-cluster/compare/1c27dc2f73a6094be17a6d0534f7632f35955d4e...5e9a7e62d90727eac33a172d29b10c3a2e1ff0ae
- `npu-dra-plugin` [API/CRD变更] 新增 DeviceTaint 配置与健康/手动隔离 taint 模型，影响 ResourceSlice 设备调度语义。依据 `taints.go`、`health_taints.go`。https://gitcode.com/openFuyao/npu-dra-plugin/compare/96f6adcefd11e124fe42b7b948d4e4e66ce55a63...0dbb3b23d9a8562fc3c744448a8a4f43233b3132

## mind-cluster: 1c27dc2f -> 5e9a7e62

比较区间为 `1c27dc2f73a6094be17a6d0534f7632f35955d4e..5e9a7e62d90727eac33a172d29b10c3a2e1ff0ae`，tag `v27.0.0-beta.1`，16 commits，`truncated=false`。

### AI 总结重点（源码 diff 为据）

- A960 UBG 场景新增 `ubgPortSpec`、`a960UBGPortSpecs` 与 `IsA960UBGScenario`，并在 `flushFaultCodesWithInitForSingleDevice` 先调用 `HandleA960UBPortFaultEvents` 再分类故障。端口位置和端口类型共同决定参数面归属，避免 UBG 端口被当作普通超平面故障。证据来自 `component/ascend-device-plugin/pkg/common/ub_port_plane.go` 与 `component/ascend-device-plugin/pkg/device/ascendcommon.go`。

  <details><summary>代码依据</summary>

  ```diff
  +type ubgPortSpec struct {
  +    dieID int
  +    ports []int
  +}
  +func IsA960UBGScenario() bool {
  +    return isA960CardType() && isUBGScenario()
  +}
  -classified := common.ClassifyFaultInfos(devFaultInfoMap[logicID])
  +faultInfos := common.HandleA960UBPortFaultEvents(logicID, devFaultInfoMap[logicID], device)
  +classified := common.ClassifyFaultInfos(faultInfos)
  ```
  </details>

- 故障码常量新增 `UBGPreSeparateFaultCode` 与 `UBGSubHealFaultCode`，并用 `a960LastPortDownCounts` 记录各平面最近端口掉线数。参数面恢复与超平面恢复分别调用 `MendA960UBGParamPlaneFaultEvents` 和 `MendA960HyperPlaneFaultEvents`，同时把 `UBPortDownCode` 从原始网络故障比较中排除，避免未恢复时每轮重复生成恢复事件。证据来自 `component/ascend-device-plugin/pkg/common/fault_code.go` 与 `component/ascend-device-plugin/pkg/device/ascendcommon.go`。

- DRA driver 的 `publishResources` 改为接收已构建的 `resourceslice.DriverResources`，启动路径先构建 ResourceSlice 快照再注册服务，发布日志按 pool 中实际 devices 计数。这把设备枚举与首次对外发布的时序固定下来，也便于故障模块复用同一快照。证据来自 `component/ascend-dynamic-resource-allocation/internal/driver/driver.go`。

### 后续发展方向 [AI]

- 代码证据表明网络故障处理正从单一端口类型判断转为按芯片代际、互联平面和端口位置建模，下一步可能继续扩展新代际端口拓扑映射。证据只覆盖本区间 hunk，未见其他代际实现。
- DRA 启动快照与故障发布链路开始共享资源构建结果，方向是让设备健康状态和 ResourceSlice 生命周期保持一致。证据只覆盖启动与 fault module hunk，未展开运行时重启场景。

## npu-dra-plugin: 96f6adce -> 0dbb3b23

比较区间为 `96f6adcefd11e124fe42b7b948d4e4e66ce55a63..0dbb3b23d9a8562fc3c744448a8a4f43233b3132`，tag `v26.12.0-rc.1`，21 commits，`truncated=false`。

### AI 总结重点（源码 diff 为据）

- 新增 `taintReconciler`，将健康快照映射为 DeviceTaint，并在 `runResourcePublisher` 这一单写者循环中串行处理软 vNPU 更新、健康更新和 taint 更新，避免并发修改 `driverResources`。证据来自 `cmd/ascend-npu-dra-kubeletplugin/taints.go` 与 `driver.go`。

  <details><summary>代码依据</summary>

  ```diff
  +type taintReconciler struct {
  +    published map[string][]resourceapi.DeviceTaint
  +    states map[string]npu.TaintState
  +}
  +// runResourcePublisher is the single writer of the published ResourceSlices.
  +func (d *driver) runResourcePublisher(ctx context.Context) {
  +    ch := newPublisherChannels(d)
  ```
  </details>

- `HealthLevel` 将 DCMI 的 normal/minor/major/critical 统一为 0..3，`DesiredTaints` 对 Unknown 保留已发布 taint，健康恢复与 NoExecute 晋级由 `TaintState` 的 `IsolationSince` 和 `Escalated` 控制。新增 `healthMonitor` 只探测一次并同时供 DeviceHealth 与 DeviceTaint 消费，避免两个消费者看到不同健康结果。证据来自 `internal/profiles/npu/health.go`、`health_taints.go`、`health_monitor.go`。

  <details><summary>代码依据</summary>

  ```diff
  +type HealthLevel int
  +const (
  +    HealthLevelNormal HealthLevel = 0
  +    HealthLevelMinor HealthLevel = 1
  +    HealthLevelMajor HealthLevel = 2
  +    HealthLevelCritical HealthLevel = 3
  +)
  +// Unknown snapshot ... never changes Level.
  +func DesiredTaints(snapshot HealthSnapshot, published []resourceapi.DeviceTaint,
  +    state TaintState, opts TaintOptions) ([]resourceapi.DeviceTaint, TaintState)
  ```
  </details>

- `taint_state.go` 将已发布 taint 与晋级状态原子持久化到 `taint-state.json`，启动时先恢复再等待首轮探测。策略兼容旧的字符串 `manualIsolation`，同时支持带 effect/value 的结构化条目，并对 Kubernetes 1.35 `None` effect 做异步能力探测和降级重试。证据来自 `cmd/ascend-npu-dra-kubeletplugin/taint_state.go`、`internal/profiles/npu/health_policy.go`、`taints.go`。

### 后续发展方向 [AI]

- DRA 路径已从只报告健康状态扩展到可阻止新调度并驱逐运行中 workload 的设备级隔离，方向是把 NPU 故障恢复策略纳入 ResourceSlice 生命周期。证据只覆盖 DeviceTaint 和持久化 hunk，未覆盖控制器侧消费。
- 健康策略具备多等级滞回、Unknown 保持和 None effect 能力协商，后续演进空间集中在策略配置与 Kubernetes 版本兼容。证据只覆盖插件代码，未验证线上集群行为。

## 本期无实质改动（折叠）

- `npu-operator`、`npu-container-toolkit`、`npu-driver-installer`、`vNPU`、`npu-node-provision`、`npu-feature-discovery`、`volcano-ext`、`ub-network-device-plugin`、`ub-network-bandwidth-operator`、`equivalent-compute-unit`

## 扫描锚点（机器可读，勿手改）

<!-- ANCHOR repo=mind-cluster sha=5e9a7e62d90727eac33a172d29b10c3a2e1ff0ae tag=v27.0.0-beta.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=npu-operator sha=df463280fe8f4977416aecc29012cbf36404c8a2 tag=v26.12.0-rc.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=npu-container-toolkit sha=3a668501d8dbd1d8a3378a905a8349f29d28709d tag=v26.12.0-rc.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2027-01-01 -->
<!-- ANCHOR repo=vNPU sha=f682bc5022912e1295f1d2fdd49395879cdba5ed tag=v26.12.0-rc.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2027-01-01 -->
<!-- ANCHOR repo=npu-dra-plugin sha=0dbb3b23d9a8562fc3c744448a8a4f43233b3132 tag=v26.12.0-rc.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=npu-feature-discovery sha=9376965c4d48234102528de0ea9c03dc782a70c8 tag=v26.12.0-rc.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2027-01-01 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=c80405b98a7e0a8c81d0d4d4f70eb8685c409920 tag=v26.12.0-rc.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2027-01-01 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=e98587afeb2aeda46e79fedab973141da6d886fa tag=— scanned=2027-01-01 -->
