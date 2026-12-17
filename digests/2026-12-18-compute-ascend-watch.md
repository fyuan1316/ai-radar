# 昇腾算力栈 diff 雷达 2026-12-18

## 摘要

- **`Ascend960` 从"能挂载/能调度"推进到"能被发现与分配"**:device-plugin 侧新增 `A960Manager`(复用 `dcmi.DcV2Manager`)、`Is960Chip()` 并把约 20 处 `== api.Ascend910A5` 硬比较整体替换成 `api.IsNPUResourceDeviceType()`(resource 名、levelList、RackID、超节点标签、卡死检测流量源、热复位环大小全部随之对 960 生效);DRA 侧把原 `Ascend950Generation` 的实现上提为 `AscendNPUGeneration` 基类,新增 27 行的 `Ascend960Generation` 壳 + `driver.go` 的 `api.Ascend960` 分支,DeviceClass `npu.ext.huawei.com` 的 CEL 从只认 `Ascend950` 扩到 `Ascend950||Ascend960`。
- **但 960 的监控与故障面仍是空洞**:HEAD 全量 grep,`Ascend960`/`IsNPUResourceDeviceType` 只出现在 ascend-common(15 文件)、ascend-device-plugin(31)、ascend-dra(5)、ascend-for-volcano(上期已接),**npu-exporter / noded / clusterd / ascend-operator 为 0**;npu-exporter 的 12 个采集器与 noded pingmesh 仍有 28 处非测试代码硬比 `== api.Ascend910A5`,960 节点上 UB/光模块/SIO/带宽等 A5 专属指标与 pingmesh 会整体静默关闭。更关键的是 `ascend-common/faultdetection` 的 `GenerationFor()` 仍只注册 `Ascend910A5`,960 上整个故障检测域**装配失败**(返回 error,host "降级为不带故障特性运行"),进而使 `npu-chip-healthy` / `npu-all-healthy` 两个 DeviceClass(CEL 要求属性里存在 `chipHealth`)在 960 节点上**匹配不到任何设备**。
- **形态枚举换代:删 2D/32P、加 960 四种 POD/SERVER 形态**。device-plugin 删掉 `ProductType2D`/`ProductType32PServer` 及其 topo 文件常量(`atlas_950_2.json`/`atlas_850_3.json`),新增 `ProductType960Pod=15`/`Turbo=16`/`KVU=23`/`Server5809s=18`,并把散落的形态判断收敛为 `IsPodSuperPodType()`/`IsServerSuperPodType()`。另:volcano 新增 `chip16-node16-sp`(16 卡单环,首次出现 ring≠8);openFuyao 侧 npu-feature-discovery 改用 `npu-smi info` 直接探 950 芯片名并新发 `openfuyao.com/npu.chip.name`,npu-operator 把"节点有 NPU"的判定收紧为 `npu.present` **值必须为空串**,两仓须配套升级。

## 当日重要改变

- mind-cluster [新能力] DRA 支持新代际整卡发现与分配:`generation_950.go` 把 `ListNpuDevices`/`buildNpuDevice`/`DeviceAttributes`/`PhyIDToMountID` 全部上提到新基类 `AscendNPUGeneration`,新增 `generation_960.go` 的 `Ascend960Generation`,`autoSetDraDriver` 加 `case api.Ascend960`。https://gitcode.com/Ascend/mind-cluster/commit/d9e577204f41d110976cf813890204ab635b96d6
- mind-cluster [API/CRD变更] `build/ascend-dra-driver.yaml` 的 DeviceClass `npu.ext.huawei.com`(带 `extendedResourceName: huawei.com/npu`)CEL 选择器扩为 `chipName.startsWith('Ascend950') || startsWith('Ascend960')`。https://gitcode.com/Ascend/mind-cluster/commit/d9e577204f41d110976cf813890204ab635b96d6
- mind-cluster [新能力] device-plugin 新代际设备管理:新增 `devmanager/a960mgr.go`(`A960Manager`)、`Is960Chip()`,`AutoInit` 加 `case api.Ascend960`,`GetDeviceTypeByChipName` 开始识别 910A5/960。https://gitcode.com/Ascend/mind-cluster/commit/d1edc60ecfbc3c607ca67e8c1c1a3874687f14f1
- mind-cluster [弃用/移除] device-plugin 删除 `ProductType2D`、`ProductType32PServer` 两个产品形态常量及 `Pod2DTopoPath`、`Server32PTopoPath` 两条 topo 路径,`hcclTopoFilePathMap` / `topoFilePathMap` 同步去掉对应表项。https://gitcode.com/Ascend/mind-cluster/commit/d1edc60ecfbc3c607ca67e8c1c1a3874687f14f1
- mind-cluster [新能力] ascend-for-volcano 新增 `chip16-node16-sp` 调度策略(`SchedulePolicy16Px16Sp = "16p-16-sp"`),环大小首次可变(`cardsNumPerRingX16 = 16`)。https://gitcode.com/Ascend/mind-cluster/commit/74d362931787fb19ee68bac3f450fbb8fa2b4654
- mind-cluster [架构方向] UB 网卡名改从 GID 表项读取:新增 `InfinibandEthNdevRelPath = "ports/1/gid_attrs/ndevs/0"`、删除 `InfinibandDeviceDirName`/`InfinibandNetDirName`,`ethNameOf` 导出为 `npu_nic.EthNameOf` 并被 rdma-dp 的 `GetHcaEthName`、`fault_detection.sh` 共用。https://gitcode.com/Ascend/mind-cluster/commit/8b3b07fe6021f3aaf4c7a6e275c9fa3f4c31108d
- npu-feature-discovery [新能力] 新增 `openfuyao.com/npu.chip.name` 标签与 `npu-smi info` 主动探测路径(`discover950`/`parse950Chip`),并把 `accelerator`/`accelerator-type` 标签的所有权在 A5/950 节点上让给 device-plugin(`accelerator_ownership.go`)。https://gitcode.com/openFuyao/npu-feature-discovery/commit/c9285490a1c59a76f006bd0169b0c22dc7ac3593
- npu-operator [API/CRD变更] 节点判定语义收紧:`hasNPUPresentLabel` 从"键存在即真"改为"**值必须为空串**",且 `npu.present` 一旦存在就**覆盖** PCI 标签枚举结果(`npu.present="false"` 直接否决 `pci-...d803.present=true`)。https://gitcode.com/openFuyao/npu-operator/commit/b96e4a4ccd57788ac15ebb27ceea8f41f5922f96
- npu-operator / npu-container-toolkit [新能力] UB 节点额外下发 `ub_driver.list` 挂载清单(initContainer 按 `/sys/class/unified_bus` 存在性判断),runtime 镜像 tag `v26.1.1`→`v26.2.0`。https://gitcode.com/openFuyao/npu-container-toolkit/commit/339ee48f0d23e45084a73675c5bb9ce195da8154

## mind-cluster: c5376784 -> 283acf75

- 比较: c5376784c594de31e846bf124853de8b7fb41c19..283acf75 | tag: v26.3.0-beta.2 | commits=30 | truncated=false
- https://gitcode.com/Ascend/mind-cluster/compare/c5376784c594de31e846bf124853de8b7fb41c19...283acf759be4d73be3d9dfc52690babe40041918

### AI 总结重点(源码 diff 为据)

#### 1. [新能力] DRA:`Ascend950Generation` 拆成可复用基类,960 以空壳接入整卡分配

原本 `Ascend950Generation` 自己实现全部 `DraGenerationInterface` 方法;这次把 `ListNpuDevices` / `buildNpuDevice` / `DeviceAttributes` / `DeviceCapacity` / `PhyIDToMountID` 全部上提到新的 `AscendNPUGeneration`,950 与 960 都只是嵌入它的壳。行为上还有两处实质变化:枚举不再用 `GetDeviceList` 返回的 `devNum` 下标遍历,改为 `range devList`(注释点明"上报数量可能包含被 device manager 过滤掉的 ID",即原来按 devNum 取下标可能越界/取到被过滤项),错误信息也带上 devType 与 logicID。

<details><summary>代码依据 component/ascend-dynamic-resource-allocation/internal/device/generation_950.go</summary>

```diff
-// Ascend950Generation implements discovery and resource attributes for Ascend950 devices.
-type Ascend950Generation struct {
+// AscendNPUGeneration handles discovery, resource reporting, and mount ID mapping for whole NPUs.
+type AscendNPUGeneration struct {
 	AscendCommonGeneration
 }
 
+// Ascend950Generation handles Ascend950 devices.
+type Ascend950Generation struct {
+	AscendNPUGeneration
+}
-func (g *Ascend950Generation) ListNpuDevices() ([]NpuDevice, error) {
-	devNum, devList, err := g.dmgr.GetDeviceList()
+func (g *AscendNPUGeneration) ListNpuDevices() ([]NpuDevice, error) {
+	devType := g.dmgr.GetDevType()
+	_, devList, err := g.dmgr.GetDeviceList()
 	if err != nil {
-		return nil, err
+		return nil, fmt.Errorf("%s enumerate devices: %w", devType, err)
 	}
-	devs := make([]NpuDevice, 0, devNum)
-	for i := int32(0); i < devNum; i++ {
-		dev, err := g.buildNpuDevice(devList[i])
+	devs := make([]NpuDevice, 0, len(devList))
+	for _, logicID := range devList {
+		dev, err := g.buildNpuDevice(logicID)
```
</details>

<details><summary>代码依据 component/ascend-dynamic-resource-allocation/internal/device/generation_960.go(新增)+ internal/driver/driver.go</summary>

```diff
+// Ascend960Generation handles Ascend960 devices.
+type Ascend960Generation struct {
+	AscendNPUGeneration
+}
+
+// NewAscend960Generation creates an Ascend960 generation instance.
+func NewAscend960Generation() *Ascend960Generation {
+	return &Ascend960Generation{}
+}
```
```diff
 	case api.Ascend910A5:
 		generation = device.NewAscend950Generation()
+	case api.Ascend960:
+		generation = device.NewAscend960Generation()
```
</details>

CDI 侧注释从"默认为 950 代际挂载 UB 驱动文件"改为"包含 950/960 挂载 profile 选出的 UB 条目",`MountUBDrv: true` 值未变——即 960 复用 950 的 UB 挂载策略。

<details><summary>代码依据 component/ascend-dynamic-resource-allocation/internal/plugin/cdi_spec_manager.go</summary>

```diff
-			// Mount UB driver files by default for Ascend 950-generation devices.
+			// Include the UB entries selected by the Ascend 950/960 mount profiles.
 			MountUBDrv: true,
```
</details>

#### 2. [API/CRD变更] DeviceClass `npu.ext.huawei.com` 放行 960

```diff
         device.attributes['npu.huawei.com'].deviceKind == 'physical-npu' &&
-        device.attributes['npu.huawei.com'].chipName.startsWith('Ascend950')
+        (device.attributes['npu.huawei.com'].chipName.startsWith('Ascend950') ||
+         device.attributes['npu.huawei.com'].chipName.startsWith('Ascend960'))
   extendedResourceName: huawei.com/npu
```

这条是带 `extendedResourceName` 的扩展资源映射类(让存量 `huawei.com/npu` 请求能落到 DRA 上),放行 960 等于"老的资源名写法在 960 上也能走 DRA"。而同文件里 `npu-chip-healthy.huawei.com` / `npu-all-healthy.huawei.com` 的 CEL 走的是 `'chipHealth' in device.attributes[...]`,本期未动——结合第 6 条,960 上这两个类选不中设备。

#### 3. [新能力 / 架构方向] device-plugin:把 `== Ascend910A5` 换成 `IsNPUResourceDeviceType()`,960 随之全面生效

`api.IsNPUResourceDeviceType()`(上期引入,`devType == Ascend910A5 || devType == Ascend960`)这次被推到 device-plugin 与 devmanager 的全部分支点:资源名取 `npu` 而非 `ascend910`、device CM 的 key 前缀、levelList/RackID/superPodType 上报、`SetNodeInternalIPInK8s`、HCCL topo 环境变量、kubelet 分配结果的 logicID↔phyID 互转、卡死检测的流量源(UB flits vs RoCE pkts)、switch 故障检测的跳过条件,以及 `GetDieTypeByDevType`(960 同样无 VDIE,走 DDIE)。同时补了两处枚举式分支:`acceleratorLabelMap[api.Ascend960] = AcceleratorNPULabel`、`setAscendManager` 的 910 家族 case、热复位/优雅容错的环大小 `Ascend960RingsNum = 1`。

<details><summary>代码依据 component/ascend-device-plugin/pkg/server/manager.go、pkg/device/hangdetection/hang_detector.go</summary>

```diff
 	api.Ascend910A5: label.AcceleratorNPULabel,
+	api.Ascend960:   label.AcceleratorNPULabel,
-	case api.Ascend910A, api.Ascend910B, api.Ascend910A3, api.Ascend910A5:
+	case api.Ascend910A, api.Ascend910B, api.Ascend910A3, api.Ascend910A5, api.Ascend960:
 		hdm.RunMode = api.Ascend910
```
```diff
 func (hd *HangDetector) collectTraffic(logicID int32, metrics *HangMetrics) {
-	if common.ParamOption.RealCardType == api.Ascend910A5 {
+	if api.IsNPUResourceDeviceType(common.ParamOption.RealCardType) {
 		hd.collectUBTraffic(logicID, metrics)
```
</details>

<details><summary>代码依据 component/ascend-common/devmanager/dietype.go、devmanager_common.go</summary>

```diff
-// Ascend 950DT (A5) no longer supports the VDIE interface, so DDIE is used instead;
+// Ascend 950DT and Ascend 960DT no longer support the VDIE interface,
 func GetDieTypeByDevType(devType string) dcmi.DieType {
-	if devType == api.Ascend910A5 || devType == api.NPULowerCase {
+	if api.IsNPUResourceDeviceType(devType) || devType == api.NPULowerCase {
 		return dcmi.DDIE
```
```diff
 	case api.Ascend910A5:
 		err = devCommonSetMgr.SetDcManger(&A950Manager{})
+	case api.Ascend960:
+		err = devCommonSetMgr.SetDcManger(&A960Manager{})
```
</details>

`A960Manager` 本身是 27 行的空壳,只嵌入 `dcmi.DcV2Manager`——即 960 的 DCMI 访问与 950 完全同路径,没有任何 960 专属 DCMI 调用。

#### 4. [弃用/移除] 产品形态枚举换代:删 2D/32P,加 960 的 POD/Turbo/KVU/5809s

<details><summary>代码依据 component/ascend-device-plugin/pkg/common/constants_v2.go</summary>

```diff
-	// Pod2DTopoPath 2d pod topo path
-	Pod2DTopoPath = "/usr/local/Ascend/driver/topo/950/atlas_950_2.json"
-	// Server32PTopoPath 32p server topo path
-	Server32PTopoPath = "/usr/local/Ascend/driver/topo/950/atlas_850_3.json"
-	// ProductType2D 2d type
-	ProductType2D = 2
-	// ProductType32PServer 32p
-	ProductType32PServer = 4
+	// ProductType960Pod Ascend960 POD
+	ProductType960Pod = 15
+	// ProductType960PodTurbo Ascend960 POD (Turbo)
+	ProductType960PodTurbo = 16
+	// ProductType960PodKVU Ascend960 POD (KVU)
+	ProductType960PodKVU = 23
+	// ProductType960Server5809s Ascend960 SERVER (connecting to 5809s switch)
+	ProductType960Server5809s = 18
+
+// IsPodSuperPodType reports whether the given super pod type is a POD form for the Ascend950/960 generations.
+func IsPodSuperPodType(superPodType int32) bool {
+	return superPodType == ProductType1D || superPodType == ProductType960Pod ||
+		superPodType == ProductType960PodTurbo || superPodType == ProductType960PodKVU
+}
+
+// IsServerSuperPodType ... { return superPodType == ProductType16PServer || superPodType == ProductType960Server5809s }
```
</details>

形态判断的三个消费点(节点 RackID 上报、`rackid` 标签 + `RackIDKeyDeprecated` 注解、`isPodScene`/`isSuperServer`)全部换成这两个函数,不再逐点写 `== ProductType1D || == ProductType2D`:

<details><summary>代码依据 pkg/server/labelers.go、pkg/server/npu_base_v2.go</summary>

```diff
 		superPodType := l.hdm.manager.GetSuperPodType()
-		if superPodType == common.ProductType1D || superPodType == common.ProductType2D {
+		if common.IsPodSuperPodType(superPodType) {
 			rackId := l.hdm.manager.GetRackID()
```
```diff
-	superPodType := p.superPodType
-	return superPodType == common.ProductType1D || superPodType == common.ProductType2D
+	return common.IsPodSuperPodType(int32(p.superPodType))
```
</details>

**提示**:2D/32P 是 950 代际的既有形态编号,删除意味着驱动侧 `atlas_950_2.json`/`atlas_850_3.json` 这两类 topo 文件不再被查找;若现网有按 2D 形态部署的 A5 节点,升级后 `isPodScene()` 会判否、rackid 标签不再写——这是一条**行为破坏**,但 diff 里没有迁移说明或告警日志。

#### 5. [新能力] volcano `chip16-node16-sp`:ring 大小首次可变

此前 `chip8node8sp` 包里 ring 固定 8 卡(`cardsNumPerRing = 8`),只有每节点卡数按策略名变。这次拆成 `cardsNumPerRingX8 = 8` / `cardsNumPerRingX16 = 16`,新增 `getCardNumPerRingByHandler()`,`16p-16-sp` 是"16 卡单环、每节点 16 卡"。注册点三处:`util.Chip16Node16Sp = "chip16-node16-sp"`(注释标 960-SuperPod-Flex)、`policy910HandlerMap`、`card910Factory`,并把它纳入 `IsSuperPodJob()` 的注解白名单。

<details><summary>代码依据 component/ascend-for-volcano/internal/npu/policy/chip8node8sp/{frame,type}.go</summary>

```diff
-	m.SetMaxCardNPUNum(cardsNumPerRing)
+	m.SetMaxCardNPUNum(getCardNumPerRingByHandler(name))
+// getCardNumPerRingByHandler returns the ring size ... Only "chip16" policies use a 16-card ring
+func getCardNumPerRingByHandler(name string) int {
+	switch name {
+	case SchedulePolicy16Px16Sp:
+		return cardsNumPerRingX16
+	default:
+		return cardsNumPerRingX8
+	}
+}
 func getNodeNPUNumByHandler(name string) int {
 	switch name {
-	case SchedulePolicy8Px16Sp:
+	case SchedulePolicy8Px16Sp, SchedulePolicy16Px16Sp:
 		return maxNodeNPUNumX16
```
```diff
+	// SchedulePolicy16Px16Sp the label 16p-16-sp: 16 NPUs form a ring, 16 NPUs per node (one ring per node)
+	SchedulePolicy16Px16Sp = "16p-16-sp"
```
</details>

<details><summary>代码依据 component/ascend-for-volcano/common/util/job.go</summary>

```diff
 			return policy == Chip2Node16Sp || policy == Chip2Node8Sp ||
-				policy == Chip8Node8Sp || policy == Chip8Node16Sp || policy == Chip8Node8Ra64Sp || policy == Chip8Node8Ra72Sp
+				policy == Chip8Node8Sp || policy == Chip8Node16Sp || policy == Chip8Node8Ra64Sp ||
+				policy == Chip8Node8Ra72Sp || policy == Chip16Node16Sp
```
</details>

#### 6. [架构方向] 960 的监控/故障面空洞(HEAD 核对,非本期 diff)

在 HEAD 做全量 grep(sparse checkout `component/`):`Ascend960` 或 `IsNPUResourceDeviceType` 命中 ascend-common 15 个文件、ascend-device-plugin 31 个、ascend-dra 5 个、ascend-for-volcano(上期已接,`Ascend960Prefix` 在 `plugin/const.go:70`、`node.go:291`、`base/task.go:69`),而 **npu-exporter / noded / clusterd / ascend-operator 命中 0**。

- npu-exporter 仍有 28 处非测试代码写死 `== api.Ascend910A5`,分布在 `collector_for_{ub,roce,network,network_link,network_bandwidth,optical,sio,pcie,hbm,ddr,npu}.go` 与 `platforms/inputs/npu/npu.go`。这些分支决定"该采集器在本机型是否 supported",960 上会整体判否。
- `ascend-common/faultdetection/npu/domain/generation.go` 的 `GenerationFor()` 只有 `case api.Ascend910A5`,default 返回 error;`domain.go:57` 的 `NewDeviceDomain` 直接把该 error 往上抛,注释明写"an unregistered device type is an assembly error and the host degrades to running without the fault feature"。DRA 的 `internal/driver/fault_module.go` 正是该故障运行时的消费方。

<details><summary>代码依据(HEAD 文件,非本期 diff)component/ascend-common/faultdetection/npu/domain/generation.go</summary>

```go
func GenerationFor(devType string) (Generation, error) {
	switch devType {
	case api.Ascend910A5:
		return NewAscend950Generation(), nil
	default:
		return nil, fmt.Errorf("fault detection: device type %q has no registered generation", devType)
	}
}
```
</details>

#### 7. [架构方向] UB 网卡名改读 GID 表项:Pod 内挂载后不再丢 `EthName`

原来用 `/sys/class/infiniband/<hca>/device/net/` 目录名取 RDMA 设备绑定的以太网卡名,网卡被移进 Pod 的 netns 后该目录消失,`EthName` 与 `AffectedNPU` 变空。改为读 `ports/1/gid_attrs/ndevs/0` 文件(GID 表项 0 关联的 netdev 名,移进 Pod 后名字保持)。函数 `ethNameOf` 导出为 `npu_nic.EthNameOf`,rdma-dp 的 `GetHcaEthName` 改为先调它、UB 总线路径降级为 fallback,`fault_detection.sh` 同步改 `cat` 该文件;顺带删掉了"多网卡时排序取第一个"的兜底逻辑(单文件单值)。

<details><summary>代码依据 component/ascend-common/devmanager/npu_nic/npu_nic.go</summary>

```diff
-// ethNameOf returns the ethernet interface name of the rdma device.
-func ethNameOf(ibName string) (string, error) {
-	netDir := filepath.Join(common.InfinibandClassPath, ibName, common.InfinibandDeviceDirName,
-		common.InfinibandNetDirName)
-	entries, err := os.ReadDir(netDir)
+// EthNameOf returns the ethernet interface name of the rdma device, which is the netdev name bound
+// to gid table entry 0 of roce port 1. ...
+func EthNameOf(ibName string) (string, error) {
+	ndevPath := filepath.Join(common.InfinibandClassPath, ibName, common.InfinibandEthNdevRelPath)
+	data, err := os.ReadFile(ndevPath)
```
</details>

同一提交还修了 DPU 故障到 NPU 的反查索引:原来只把每项 `NicNames[0]`(primary DPU)入索引,现在**每个 nic 名都入索引**,一块 DPU 作为多张 NPU 的亲和网卡时,故障上报能拿到全部受影响 NPU 而不只是第一张。

<details><summary>代码依据 component/k8s-rdma-shared-dev-plugin/pkg/utils/npu_nic_mapping.go</summary>

```diff
-		primaryDpu := item.NicNames[0]
-		index[primaryDpu] = append(index[primaryDpu], item.NpuId)
+		for _, nicName := range item.NicNames {
+			index[nicName] = append(index[nicName], item.NpuId)
+		}
```
</details>

#### 8. [行为修复] 限流器:IP 超限不再永久封禁,改为"断链不接收"

`localLimitListener` 的 `closeOnce sync.Once` 换成 `mu sync.RWMutex + closed bool`:`acquire()` 在读锁内检查 `closed`、`Close()` 在写锁内置位并关 channel,消除"向已关闭 channel 发送"的竞态。更实质的是连接计数的泄漏修复:被限流拒绝的连接在 `Accept` 里已经关过一次,`limitListenerConn.Close()` 里 `Conn.Close()` 必然报错并 `return` 提前返回,导致 IP 计数**永不递减**(即该 IP 被永久封禁);现在把记账移进 `releaseOnce` 回调、与底层关闭结果解耦,并在 DECR 前先 `Get` 确认计数仍为正(避免对过期键写出 -1)。`getIpAndKey` 也从 `strings.Split(addr, ":")`(IPv6 会被切错)改为 `net.SplitHostPort`。

<details><summary>代码依据 component/ascend-common/common-utils/limiter/limit_listener.go</summary>

```diff
-	err := l.Conn.Close()
-	if err != nil {
-		return fmt.Errorf("close grpc connect failed: %v", err)
+	l.releaseOnce.Do(func() {
+		// A connection rejected by the limiter has already been closed in Accept, so
+		// Conn.Close() fails here and returning early would leak the IP counter forever.
+		l.release()
+		ip, cacheKey := getIpAndKey(l.Conn)
+		if ip != "" && l.ipCache != nil {
+			counts, getErr := l.ipCache.Get(cacheKey)
+			if current, ok := counts.(int64); getErr == nil && ok && current > 0 {
+				d, err := l.ipCache.DECR(cacheKey, time.Hour)
```
```diff
-		s := strings.Split(ipWithPort, ":")
-		return s[0], fmt.Sprintf("key-conn-%s", s[0])
+	host, _, err := net.SplitHostPort(remoteAddr(c))
```
</details>

同一提交把该文件的测试复制到 device-plugin / npu-exporter / clusterd 三个组件各自的 `limit_listener_test.go`(各 ~160 行),说明三者都内联了这套 listener。

#### 9. 其余(CI / 故障模式库 / 交付件)

- `.gitcode/workflows/Image-Build-pipeline_mindcluster.yml` +324/-15:流水线改名去掉 `_v1` 后缀、默认 `image_version` 26.1.0→26.2.0,新增 `PLATFORM_ARM`(dpu-exporter 与 k8s-rdma-shared-dev-plugin 只出 arm64)与 `MAP_PYTHON`(python:3.13-slim),**新增 6 个组件的过点镜像构建**,其中 `ascend-clusterops-agent`(python base、tag 不含 OS 字段)与 `ascend-dynamic-resource-allocation`(ascend-dra,ubuntu/openeuler 双 OS)是首次进流水线;删掉 vc-scheduler v1.7 alpine 任务。https://gitcode.com/Ascend/mind-cluster/commit/33008c5cd51e574b16747915ef09c2daac719943
- `ascend-faultdiag` 的 `kg-config.json`:MindSpore 故障模式库把 `regex.in` 从"单组关键词"改为"多组候选"结构,新增 `aclrtSynchronizeDeviceWithTimeout`(原只认 `aclrtSynchronizeStreamWithTimeout`)与 `Config_Error_Ranktable` 一组 ranktable IP 非法的新措辞。
- `docker/` 下新增 ascend-for-volcano(v1.9.0/v1.12.0/v1.15.0 × alpine/openeuler × controller/scheduler = 12 个)与 noded(openeuler/ubuntu)的 v26.3.0 Dockerfile 交付件,`supported_tags.md` 同步;文档侧为 UB/DPU 术语统一("UB RDMA DPU"→"UB 网卡的 RDMA 设备")、`EscalationMode` 标为可选、DRA ResourceSlice 名称示例修正、断点续训 fork 约束等。

### 后续发展方向 [AI]

- 960 的接入顺序已经清楚:**ascend-common 抽象 → docker-runtime/CDI 容器化 → volcano 调度 → device-plugin 设备管理 → DRA 整卡分配**,本期一次吃掉后两层。按这条序列,下一层应是 npu-exporter 指标与 `faultdetection` 的 960 generation;`GenerationFor` 新增 `case api.Ascend960` 或 npu-exporter 里出现 `IsNPUResourceDeviceType`,就是 960 进入"可运维"的信号。证据只覆盖 HEAD 的符号分布与本期 diff,未见任何 960 路线图文档。
- device-plugin 把 950/960 的差异全部压进 `IsNPUResourceDeviceType()` 这一个谓词(约 20 处调用点),意味着昇腾正在把"910 老家族"与"npu 资源名新家族"做成二分而非逐机型分支。代价是**两代际一旦出现行为分歧就得整体拆回去**:`A960Manager` 目前是纯空壳,若 960 的 DCMI 接口与 950 分化,这个谓词会成为第一个要撕开的点。证据只覆盖 Go 符号层,未见 DCMI 侧(闭源驱动)差异。
- 删 `ProductType2D`/`32PServer` 与加 960 四种形态同一提交,说明形态编号由驱动侧统一重排过。对我们产品的启示:**凡是按 superPodType 数值做过断言的纳管逻辑都要跟随驱动版本重核**,这类常量既无 CRD 也无 API 版本,只能靠读 device-plugin 源码对齐。
- openFuyao 侧 `npu.present` 判定改为"值必须为空串"+ NFD 主动 `npu-smi` 探测,把"节点有无 NPU"的事实来源从 PCI 标签转成了设备自报——UB 形态的 950 没有 PCI 标签,这是必须的。代价是 NFD 与 npu-operator 形成**隐式的空串约定**(见下节),第三方若按常规写 `npu.present="true"` 会被判为"无 NPU"。

## npu-operator: 67d74beb -> 942ffeb6

- 比较: 67d74bebc19accfa7891f3882491011bab249a1e..942ffeb6 | tag: v26.12.0-rc.1 | commits=5
- https://gitcode.com/openFuyao/npu-operator/compare/67d74bebc19accfa7891f3882491011bab249a1e...942ffeb664907df35d3f63ac579440200c0f7108

### AI 总结重点(源码 diff 为据)

- **[API/CRD变更] `npu.present` 语义从"键存在"收紧为"值为空串",且优先级高于 PCI 枚举。** `hasNPUPresentLabel` 改为 `found && value == ""`;`hasNPUDeviceLabels` 在键存在时**直接返回**该判定结果,不再回落到 PCI 标签遍历——测试用例 `"negative discovery overrides PCI"` 明确:`npu.present="false"` + `pci-...d803.present="true"` 的节点判为**无 NPU**。`hasNFDLabels` 也加了短路:有 `npu.present` 即视为已被 NFD 纳管(UB 形态节点没有 `feature.node.kubernetes.io/` 前缀标签)。

<details><summary>代码依据 internal/controller/labels.go</summary>

```diff
 func hasNPUDeviceLabels(labels map[string]string) bool {
+	// Device-reported discovery also covers UB devices without PCI labels.
+	// An explicit discovery result takes precedence over bus enumeration.
+	if _, found := labels[npuPresentLabelKey]; found {
+		return hasNPUPresentLabel(labels)
+	}
 	for key, value := range labels {
 func hasNPUPresentLabel(labels map[string]string) bool {
-	_, ok := labels[npuPresentLabelKey]
-	return ok
+	value, found := labels[npuPresentLabelKey]
+	return found && value == ""
 }
 func hasNFDLabels(labels map[string]string) bool {
+	if hasNPUPresentLabel(labels) {
+		return true
+	}
```
</details>

- **[新能力] UB 节点额外下发 `ub_driver.list` 运行时挂载清单。** oci-runtime DaemonSet 的初始化脚本加 `set -eu`,并在宿主机存在 `/sys/class/unified_bus` 时把 `ub_driver.list` 拷到 `/etc/ascend-docker-runtime.d/` 并置 `chmod 440`。与之配套,`values.yaml` 的 initRuntime 镜像 tag `v26.1.1`→`v26.2.0`(另一条提交),该镜像由 npu-container-toolkit 构建并在同期加入了 `ub_driver.list` 交付物。

<details><summary>代码依据 assets/oci-runtime/02_daemonset.yaml</summary>

```diff
+              set -eu
               cp -a /var/lib/ascend-docker-runtime /mnt/tmp/runtime
               cp /mnt/tmp/runtime/base.list /mnt/host/etc/ascend-docker-runtime.d
+              if [ -d /mnt/host/sys/class/unified_bus ]; then
+                cp /mnt/tmp/runtime/ub_driver.list /mnt/host/etc/ascend-docker-runtime.d/ub_driver.list
+                chmod 440 /mnt/host/etc/ascend-docker-runtime.d/ub_driver.list
+              fi
```
</details>

- 新增的 `labels_discovery_test.go` 还覆盖了 vNPU 就绪标签的生命周期:950 发现标签在场时 `updateVNPUReadyLabel` 置 `vnpuReadyLabelKey`,`VNPU.Managed=false` 或 `npu.present` 被删时回收,且**不**写 `accelerator`/`accelerator-type`(与 NFD 侧的所有权让渡对应,见下一节)。

### 后续发展方向 [AI]

- operator 与 NFD 之间已形成三元契约:`npu.present=""`(存在性)+ `openfuyao.com/npu.chip.name`(型号)+ device-plugin 写的 `accelerator*`(加速器类别)。证据覆盖两仓本期 diff,未见文档化;**我们产品若自建节点纳管,需要把"空串即真"这条隐式约定显式写进适配层**,否则 950/UB 节点会被判为无 NPU。

## npu-feature-discovery: 4ba6e58e -> 9376965c

- 比较: 4ba6e58e3e132f61936ae2c619f91d9e75c5ec90..9376965c | tag: v26.12.0-rc.1 | commits=3
- https://gitcode.com/openFuyao/npu-feature-discovery/compare/4ba6e58e3e132f61936ae2c619f91d9e75c5ec90...9376965c4d48234102528de0ea9c03dc782a70c8

### AI 总结重点(源码 diff 为据)

- **[新能力] 从"读 PCI 标签"扩展为"主动问驱动":`discover950()` 经 `nsenter` 进宿主 mount namespace 跑 `npu-smi info`,解析表格行取芯片名。** 两条候选路径 `/usr/local/{sbin,bin}/npu-smi` **共享一个 10s 超时预算**(`deviceQueryTimeout`),`exec.CommandContext` + `WaitDelay = 1s` 防止管道挂死;`ExecuteCommand` 保留为 `ExecuteCommandContext(context.Background(), …)` 的包装。解析用两条正则:行格式 `deviceRowPattern` 与机型白名单 `chip950Pattern`(`Ascend950*` 或 `950X*`),名字长度上限 63(标签值约束),**同机多个不同 950 芯片名时直接放弃发标签**而不是取第一个。

<details><summary>代码依据 internal/lm/ascend/ascend.go</summary>

```diff
+	// NPUChipNameLabelKey records the device-reported chip name.
+	NPUChipNameLabelKey = "openfuyao.com/npu.chip.name"
+	deviceQueryTimeout  = 10 * time.Second
+	chip, err := discover950()
+	if err != nil {
+		previousChip := node.Labels[NPUChipNameLabelKey]
+		value, present := node.Labels[NPUPresentLabelKey]
+		if present && value == "" && chip950Pattern.MatchString(previousChip) {
+			klog.Warningf("950 discovery failed on node %s; retaining previous labels until the next scan: %v", node.Name, err)
+			chip = previousChip
+		}
+	}
+	if chip != "" {
+		result[NPUPresentLabelKey] = ""
+		result[NPUChipNameLabelKey] = chip
+		return result, true
+	}
```
```diff
+		if chip != "" && chip != fields[1] {
+			klog.Warning("Multiple different 950 chip names reported; cannot publish a single chip-name label")
+			return ""
+		}
```
</details>

  注意探测失败时的"粘滞"策略:**只有上一轮已经打过 `npu.present=""` 且旧 chip 名合法时才沿用旧值**,否则按"无 NPU"处理——即 npu-smi 临时不可用不会立刻抹掉标签,但首次探测失败的节点不会被误判为有卡。

- **[架构方向] `accelerator` / `accelerator-type` 两个标签在 A5/950 节点上交还给 device-plugin。** 新增 `accelerator_ownership.go`:`isA5Node()` 按 `pci-…d806.present=true`、`openfuyao.com/npu.chip.name` 或 device-plugin 写的 `node.kubernetes.io/npu.chip.name` 等于 `Ascend950DT`/`Ascend950PR` 判定;`skipA5AcceleratorLabel()` 让 `Output()` 在这些节点上**既不写也不删**这两个键。注释直指 MindCluster v26.1.1 的 `ChipNameLabel` 常量——是跨仓标签所有权划分,不是本地重构。

<details><summary>代码依据 internal/lm/accelerator_ownership.go、internal/lm/ascend_label_updater.go</summary>

```diff
+	// MindCluster v26.1.1: ascend-device-plugin/pkg/common/constants.go (ChipNameLabel).
+	devicePluginChipNameLabel = "node.kubernetes.io/npu.chip.name"
+// Preserve externally managed labels while desired or current labels identify A5/950.
+func skipA5AcceleratorLabel(key string, desired, current common.Labels) bool {
+	if key != accelerator.AcceleratorLabelKey && key != acceleratortype.AcceleratorTypeLabelKey {
+		return false
+	}
+	return isA5Node(desired) || isA5Node(current)
+}
```
```diff
-	updated = removeLabels(nodeCopy.Labels, removeLabelKeys)
+	for _, key := range removeLabelKeys {
+		if !skipA5AcceleratorLabel(key, labels, node.Labels) {
+			filteredKeys = append(filteredKeys, key)
+		}
+	}
+	updated = removeLabels(nodeCopy.Labels, filteredKeys)
```
</details>

- **[行为修复] `NewAcceleratorLabeler` 以前遍历节点标签时不看值**,任何 `pci-…dXXX.present` 键(哪怕值是 `false`)都会命中机型映射;现在要求值等于 `common.NpuDeviceLabelValue` 才算数。同时 `selector` 包新增 `NewSelectorLabelerWithPresence(node, hasNPU)`,让 950 路径把"刚探到的硬件结果"传进选择器标签,而不是再去读节点上旧的 PCI 标签。

<details><summary>代码依据 internal/lm/accelerator/accelerator.go、internal/lm/selector/selector.go</summary>

```diff
-	for key := range node.Labels {
+	for key, present := range node.Labels {
+		if present != common.NpuDeviceLabelValue {
+			continue
+		}
 		if value, ok := common.NPUDeviceType(key); ok {
```
```diff
+// NewSelectorLabelerWithPresence uses the current hardware discovery result.
+func NewSelectorLabelerWithPresence(node *corev1.Node, hasNPU bool) common.Labeler {
```
</details>

### 后续发展方向 [AI]

- NFD 走 `nsenter` + `npu-smi info` 的文本解析是**与驱动 CLI 输出格式强耦合**的路线(两条正则 + 63 字长度上限),比 PCI ID 枚举脆。昇腾自家 mind-cluster 侧同一信息是通过 DCMI 库拿的,openFuyao 这边没有该依赖,因此只能解析 CLI。对我们产品的启示:多厂商节点纳管里,"问驱动 CLI"这条降级路径值得抄,但要把输出格式版本写进兼容矩阵。证据只覆盖本期 diff,未见对 960 的 pattern(`chip950Pattern` 不含 960)。

## npu-container-toolkit: de8da78c -> 0e9739ad

- 比较: de8da78ca68c2492c3a3ef2241d0a6703ab2d250..0e9739ad | tag: v26.12.0-rc.1 | commits=2
- https://gitcode.com/openFuyao/npu-container-toolkit/compare/de8da78ca68c2492c3a3ef2241d0a6703ab2d250...0e9739adad85066e6ff5e4527f47226b03c0c117

### AI 总结重点(源码 diff 为据)

- **[新能力] runtime 镜像从昇腾官方包里多取一份 `ub_driver.list` 交付物,并把 `ARG VERSION` 从 26.1.1 提到 26.2.0。** 这是 npu-operator 那条"UB 节点下发 ub_driver.list"的上游来源——清单文件在镜像里,operator 的 initContainer 只负责按 `/sys/class/unified_bus` 存在性拷到宿主机。顺带修掉了原来 Dockerfile 末行缺换行的问题。

<details><summary>代码依据 build/ascend-docker-runtime.dockerfile</summary>

```diff
-ARG VERSION=26.1.1
+ARG VERSION=26.2.0
-COPY --link --from=build /opt/ascend/base.list /var/lib/ascend-docker-runtime/
\ No newline at end of file
+COPY --link --from=build /opt/ascend/base.list /opt/ascend/ub_driver.list /var/lib/ascend-docker-runtime/
```
</details>

### 后续发展方向 [AI]

- `base.list` / `ub_driver.list` 的双清单结构,等价于 NVIDIA 侧 `nvidia-container-runtime` 按能力拆挂载集的做法。UB 形态要额外挂一组驱动文件,说明 UB 不只是网络面,而是**容器内可见性的一个新维度**。证据仅覆盖 Dockerfile 与 operator 的拷贝脚本,清单内容(挂了哪些 so/设备节点)在闭源包里,未见。

## vNPU: 4bfe84fd -> 7c0e1faa

- 比较: 4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0..7c0e1faa | tag: v26.12.0-rc.1 | commits=2
- https://gitcode.com/openFuyao/vNPU/compare/4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0...7c0e1faa2b687d19fb811368613a81587f2f572c

### AI 总结重点(源码 diff 为据)

- **[默认值变更] 镜像 tag 不再硬编码 `1.0.0`/`1.15.0`,改为跟随 chart。** `Chart.yaml` 新增 `appVersion: latest`;三个 DaemonSet 模板改用 `.Values.*.image.version | default .Chart.AppVersion`,`values.yaml` 里三处 version 置空;`ci/build.sh` 新增 `resolve_image_version()`(awk 取 `appVersion`,回退 `version`,可被 `IMAGE_VERSION` 覆盖),构建与打包用同一版本号。副作用:三个 volcano 组件的镜像仓库地址从裸名字(`vc-scheduler`)改成 `cr.openfuyao.cn/openfuyao/vnpu/vc-scheduler`,`charts/yaml/volcano-deployment.yaml` 里的 `${version}` 占位符换成 `latest` 并加注释"发布分支部署时请替换为版本号"。

<details><summary>代码依据 charts/vnpu/templates/npu-device-plugin-daemonset.yaml、ci/build.sh</summary>

```diff
-        image: {{ .Values.basic.swr_addr }}/{{ .Values.npuDevicePlugin.image.name }}:{{ .Values.npuDevicePlugin.image.version }}
+        image: {{ .Values.basic.swr_addr }}/{{ .Values.npuDevicePlugin.image.name }}:{{ .Values.npuDevicePlugin.image.version | default .Chart.AppVersion }}
```
```diff
+function resolve_image_version() {
+    local chart_file="${TOP_DIR}/charts/vnpu/Chart.yaml"
+    version=$(awk -F':[[:space:]]*' '/^appVersion:/ {gsub(/["\047]/, "", $2); print $2; exit}' "${chart_file}")
```
</details>

  这正是"RC 分支 = master 快照 + chart bump"那套机制的配套工程化:master 上 appVersion 固定 `latest`,发布分支由 bump 工具改写。本期 7 个文件全是 chart/CI,无 Go 代码改动。

## 本期无实质改动

<details><summary>7 个仓(锚点已保留)</summary>

- npu-driver-installer —— 无新提交
- npu-node-provision —— 无新提交
- npu-dra-plugin —— 无新提交
- volcano-ext —— 无新提交
- ub-network-device-plugin —— 无新提交
- ub-network-bandwidth-operator —— 无新提交
- equivalent-compute-unit —— 无新提交

</details>

## 盲区核对(每期必做)

- **不带 PATHPREFIX 的全量 compare**:115 个文件、未截断。顶层目录分布:`component`(74)、`docker`(21)、`docs`(19)、`.gitcode`(1)。前缀之外的 `docker/`(ascend-for-volcano 12 个 + noded 2 个 v26.3.0 Dockerfile、三份 OVERVIEW/supported_tags)与 `.gitcode/workflows`(流水线 +324/-15)都已读,见 mind-cluster 第 9 条;`helm-deploy-tool` 本期 0 文件。
- **`contents/component?ref=master` 目录差集**:19 个目录 vs 19 个 PATHPREFIX,双向差集为空。
- **顶层目录**(`git/trees/master` 实查):`.devcontainer / .gitcode / .gitee / build / component / docker / docs / helm-deploy-tool / pre-commit / presmoke`,与上期一致。
- **`presmoke/cases` 能力域**:23 个目录,与上期完全一致,无增减;本期 compare 中没有 presmoke 改动。
- **mind-cluster tag**:`tags` 端点 12 条,按 semver 最大仍为 `v26.3.0-beta.2`,v26.3.0 正式 tag 未打(交付件与文档已先行,第 9 条)。
- **openFuyao RC 盲区**:本期四个有改动的仓都跑了 `release-26.12.0-rc.1...master` 正向 compare,**本期全部 4 批改动均未进 RC**——npu-operator 共 11 commit/10 文件落在 RC 之外(含本期 5 条与上期的 `!125 discover Ascend 910 d803`)、npu-feature-discovery 3 commit/13 文件、npu-container-toolkit 4 commit/2 文件(含 containerd config v4)、vNPU 8 commit/10 文件。即 `v26.12.0-rc.1` 这条发布线**不含 950 设备发现与 UB 挂载清单**。
- **空壳仓实查**:`repos/openFuyao/compute-fusion/commits?per_page=3` 仍只有 `f436b509 Initial commit`(2026-10-23),继续不纳入扫描。
- **锚点 tag 并列**:`npu-driver-installer`(`v26.9.0`)、`npu-node-provision`(`v26.6.0`)两行仍显示旧值,原因同上期(多 tag 同 commit、按日期排序并列),两仓实际都已有 `v26.12.0-rc.1`。
- **逐提交下钻**:本期 GitCode `commits/{sha}` 与 `compare` 端点中途返回空响应(疑似限流),改用 `git fetch --depth 2 origin <sha>` + `git show --stat` 做文件归属核对,5 个关键提交全部核过。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=equivalent-compute-unit sha=5f6b90863b1b128dc6295d46361da3d1d80d37b6 tag=— scanned=2026-12-18 -->
<!-- ANCHOR repo=mind-cluster sha=283acf759be4d73be3d9dfc52690babe40041918 tag=v26.3.0-beta.2 scanned=2026-12-18 -->
<!-- ANCHOR repo=npu-container-toolkit sha=0e9739adad85066e6ff5e4527f47226b03c0c117 tag=v26.12.0-rc.1 scanned=2026-12-18 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.12.0-rc.1 scanned=2026-12-18 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-18 -->
<!-- ANCHOR repo=npu-feature-discovery sha=9376965c4d48234102528de0ea9c03dc782a70c8 tag=v26.12.0-rc.1 scanned=2026-12-18 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-18 -->
<!-- ANCHOR repo=npu-operator sha=942ffeb664907df35d3f63ac579440200c0f7108 tag=v26.12.0-rc.1 scanned=2026-12-18 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-18 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=b7139a93f914c5474d50cc99c21f8766cc0e71e3 tag=v26.12.0-rc.1 scanned=2026-12-18 -->
<!-- ANCHOR repo=vNPU sha=7c0e1faa2b687d19fb811368613a81587f2f572c tag=v26.12.0-rc.1 scanned=2026-12-18 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-18 -->
