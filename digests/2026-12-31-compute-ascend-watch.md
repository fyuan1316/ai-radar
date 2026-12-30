# 昇腾算力栈 diff 雷达 2026-12-31

## 摘要

- `Ascend/mind-cluster` 本期新增独立 DPU DRA 实现，覆盖 UB DPU 发现、整 Claim Prepare/Unprepare、checkpoint 恢复、CDI 重建和 kubelet ResourceSlice 发布。
- DPU 路径通过独立 `dpu-kubelet-plugin` 二进制和部署容器接入，原有 NPU DRA 入口保持并行，部署侧新增 hostNetwork、健康检查和双二进制构建。
- presmoke 同期补齐基础调度、RankTable 1.2/2.0、启动环境和 exporter 二进制部署用例，软切分文档明确多副本任务只能落在同一节点。

## 当日重要改变

- `mind-cluster` [新能力][架构方向] 在 `ascend-dynamic-resource-allocation` 增加 DPU DRA 子系统和独立 kubelet 插件，形成 UB DPU 从发现到 CDI 注入、ResourceSlice 发布的完整链路。证据见提交 `029781112834743e047a1f431ea16781b12ea2ef`、`f866cb1ff937357f0e87d66fe1a2996be6f61c38`、`bf3491a8d2393972eb640e0406461efe65505fa0`，以及 [compare](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/compare/7d2f511dfe8f7bc3db6db62ee61d38420f2c0db1...1c27dc2f73a6094be17a6d0534f7632f35955d4e)。
- `mind-cluster` [新能力] presmoke 增加 A2/A3/950 启动环境、RankTable 1.2/2.0、基础调度和 exporter 二进制部署覆盖。证据见提交 `32b30a914b91624c0c5ee51d4cef4da2d862bf59`、`3e07c1f2b0a7b3bd16c773839225e385a16e7d53`、`5bab6ccf25e006d6c6dd7ed5925cd47d12a247a4`、`89725fe6838b84fb3d277ae37f9750dcfdb7989b`，以及 [compare](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/compare/7d2f511dfe8f7bc3db6db62ee61d38420f2c0db1...1c27dc2f73a6094be17a6d0534f7632f35955d4e)。

## mind-cluster: 7d2f511d -> 1c27dc2f

- 比较 [7d2f511dfe8f7bc3db6db62ee61d38420f2c0db1...1c27dc2f73a6094be17a6d0534f7632f35955d4e](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/compare/7d2f511dfe8f7bc3db6db62ee61d38420f2c0db1...1c27dc2f73a6094be17a6d0534f7632f35955d4e)，最新 tag `v26.3.0`，20 commits，`truncated=false`。

### AI 总结重点（源码 diff 为据）

- 新增 `DPUDeviceMgr`，把 DPU 设备、分配记录和发现器放在互斥保护下，并要求 checkpoint/CDI 全局状态初始化后才能创建。`sharedSlots` 会把多个设备的 RDMA 字符设备合并去重后复制到每个 slot，说明共享模式以整组 RDMA 能力作为可分配资源。来源 [device_mgr_dpu.go](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/blob/1c27dc2f73a6094be17a6d0534f7632f35955d4e/component/ascend-dynamic-resource-allocation/internal/device/dpu/device_mgr_dpu.go)。

  <details><summary>代码依据 component/ascend-dynamic-resource-allocation/internal/device/dpu/device_mgr_dpu.go</summary>

  ```diff
  +func sharedSlots(devices []*DPUDevice) []*DPUDevice {
  +    pool := make([]string, 0)
  +    for _, device := range devices { pool = append(pool, device.RDMACharDevices...) }
  +    sort.Strings(pool)
  +    pool = slices.Compact(pool)
  +    ... slot.RDMACharDevices = append([]string(nil), pool...)
  +}
  +type DPUDeviceMgr struct {
  +    mu sync.Mutex
  +    devices []*DPUDevice
  +    allocated map[string][]*DPUDevice
  +    discovery base.Discovery
  +    mode string
  +}
  ```
  </details>

- `DPUDiscovery.Discover` 改为按显式 `BusType` 分派，UB 路径会检查驱动、InfiniBand、RDMA 字符设备和网络接口信息，缺少必需节点的条目被跳过。这样设备清单由 UB sysfs 和 RDMA 拓扑共同约束，而不是仅依据目录存在。来源 [discovery.go](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/blob/1c27dc2f73a6094be17a6d0534f7632f35955d4e/component/ascend-dynamic-resource-allocation/internal/device/dpu/discovery.go)。

  <details><summary>代码依据 component/ascend-dynamic-resource-allocation/internal/device/dpu/discovery.go</summary>

  ```diff
  +func (d *DPUDiscovery) Discover(ctx context.Context) ([]base.Device, error) {
  +    if !filepath.IsAbs(d.Root) || d.PoolName == "" { ... }
  +    switch d.BusType {
  +    case dpuFlags.BusTypeUB:
  +        return d.discoverFromUB(ctx)
  +    case dpuFlags.BusTypePCIe:
  +        return nil, fmt.Errorf("PCIe DPU discovery is not implemented")
  +    default:
  +        return nil, fmt.Errorf("unsupported DPU discovery bus type %q", d.BusType)
  +    }
  +}
  ```
  </details>

- `DriverBase` 从单一 NPU 逻辑扩展为通用 DRA 驱动骨架，实现 kubelet `DRAPlugin`，加入周期刷新、未变化资源 3 小时重发布限制和发布重试抖动字段。该层为 DPU 和后续设备类型复用 ResourceSlice 发布与生命周期管理。来源 [driver_base.go](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/blob/1c27dc2f73a6094be17a6d0534f7632f35955d4e/component/ascend-dynamic-resource-allocation/internal/driver/driver_base.go)。

  <details><summary>代码依据 component/ascend-dynamic-resource-allocation/internal/driver/driver_base.go</summary>

  ```diff
  +var _ kubeletplugin.DRAPlugin = (*DriverBase)(nil)
  +const (
  +    defaultResourceRefreshPeriod = 60 * time.Second
  +    unchangedResourceRepublishPeriod = 3 * time.Hour
  +)
  +type DriverBase struct {
  +    publishAttempts int
  +    publishJitter time.Duration
  +    lastPublishedResources *resourceslice.DriverResources
  +    lastPublishedAt time.Time
  +}
  ```
  </details>

- 部署清单新增 privileged 的 `dpu-kubelet-plugin` 容器，挂载 kubelet plugin registry、plugins、CDI 和 `/dev`，并将 DPU sysfs 指向 `/sys/bus/ub/devices`。构建脚本同时产出 `npu-kubelet-plugin` 和 `dpu-kubelet-plugin`。来源 [ascend-dra-driver.yaml](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/blob/1c27dc2f73a6094be17a6d0534f7632f35955d4e/component/ascend-dynamic-resource-allocation/build/ascend-dra-driver.yaml) 与 [build.sh](https://api.gitcode.com/api/v5/repos/Ascend/mind-cluster/blob/1c27dc2f73a6094be17a6d0534f7632f35955d4e/component/ascend-dynamic-resource-allocation/build/build.sh)。

### 后续发展方向 [AI]

- DRA 主线正从 NPU 专用插件抽象为可承载 UB DPU 的通用驱动框架，证据是 `DriverBase` 的 `DRAPlugin` 实现、DPU 独立入口和 ResourceSlice 发布字段。当前 diff 只覆盖 UB，总线 PCIe 明确返回未实现，尚未显示多总线统一发现。
- DPU 的整 Claim 恢复与 CDI 重建把节点重启后的本地状态纳入资源生命周期，证据是新增 checkpoint、mode 校验和缺失设备清理提交。当前 diff 未覆盖跨节点 Claim 协调或租户隔离。
- presmoke 能力矩阵新增 `basic_scheduling`、`compute_partitioning`、`device_discovery`、`resource_monitoring`、`inference_fault_rescheduling` 等目录，测试重心从单功能验证扩展到部署和故障路径。目录清单来自 `presmoke/cases`，本期未逐个展开测试实现。

## 本期无实质改动（折叠）

- `npu-operator`、`npu-container-toolkit`、`npu-driver-installer`、`vNPU`、`npu-node-provision`、`npu-dra-plugin`、`npu-feature-discovery`、`volcano-ext`、`ub-network-device-plugin`、`ub-network-bandwidth-operator`、`equivalent-compute-unit`

## 扫描锚点（机器可读，勿手改）

<!-- ANCHOR repo=mind-cluster sha=1c27dc2f73a6094be17a6d0534f7632f35955d4e tag=v26.3.0 scanned=2026-12-31 -->
<!-- ANCHOR repo=npu-operator sha=df463280fe8f4977416aecc29012cbf36404c8a2 tag=v26.12.0-rc.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=npu-container-toolkit sha=3a668501d8dbd1d8a3378a905a8349f29d28709d tag=v26.12.0-rc.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-31 -->
<!-- ANCHOR repo=vNPU sha=f682bc5022912e1295f1d2fdd49395879cdba5ed tag=v26.12.0-rc.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-31 -->
<!-- ANCHOR repo=npu-dra-plugin sha=96f6adcefd11e124fe42b7b948d4e4e66ce55a63 tag=v26.12.0-rc.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=npu-feature-discovery sha=9376965c4d48234102528de0ea9c03dc782a70c8 tag=v26.12.0-rc.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-31 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=c80405b98a7e0a8c81d0d4d4f70eb8685c409920 tag=v26.12.0-rc.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-31 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=e98587afeb2aeda46e79fedab973141da6d886fa tag=— scanned=2026-12-31 -->
