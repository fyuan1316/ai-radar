# HAMi diff 雷达 2026-12-30

## 摘要

- HAMi 主仓大区间新增调度、设备与监控修复，并引入 NVIDIA cgroup backend、topology gang admission 与 Domain Lease 等方向，本文按 helper 概览输出，未逐文件读代码。
- HAMi-core 大区间集中补齐 CUDA context、memory limit、lazy kernel 与 async pool accounting，软切分的显存计费边界持续收紧，本文未逐文件读代码。
- Volcano vGPU device plugin 新增完整 MPS v3 分配后端，Ascend 950DT UUID 格式与 npu-exporter 对齐，WebUI 仅有 Vite 依赖升级。

## 当日重要改变

- volcano-vgpu-device-plugin [新能力][架构方向] 新增 pkg/mpsv3，提供 MPS v3 manager、静态 SM 分区、namespace-cap/server-timeslice 模式及 CDI 配置。证据 https://github.com/Project-HAMi/volcano-vgpu-device-plugin/commit/76d3086aea043481279493e12bd81f96a23403eb
- ascend-device-plugin [新能力] Ascend950DT 的 DDIE 标识改为大写、八位十六进制分组并移除 DDIE- 前缀，以匹配 npu-exporter die ID。证据 https://github.com/Project-HAMi/ascend-device-plugin/commit/6bf14838dfd4862154f4e2d25c60fb78c03230f
- HAMi [架构方向] 大区间提交命中 pkg/scheduler、pkg/device、pkg/device-plugin，包含 NVIDIA cgroup backend、topology gang admission、Domain Lease 与容量/互斥校验修复。证据 https://github.com/Project-HAMi/HAMi/compare/44bc95274fef60046d863e8a69f9dbbf027fa612...e375cf547fb66e9b3325f41e45fab020e501e0c2

## Project-HAMi/HAMi: 44bc9527 -> e375cf54

- 比较 / 最新 Release: https://github.com/Project-HAMi/HAMi/compare/44bc95274fef60046d863e8a69f9dbbf027fa612...e375cf547fb66e9b3325f41e45fab020e501e0c2 ，v2.11.1
### AI 总结重点(源码 diff 为据)

- 大区间概览，未逐文件读代码。实质提交聚集于 pkg/device（83）、pkg/scheduler（82）、pkg/device-plugin（30）与 pkg/monitor（16），主题包括 MPS v3 SM 分区与回收、RemoteGPU 配额、Ascend/Neuron/superpod Fit 拒绝原因、GPU reservation、MIG 恢复和监控归因。以上仅依据 helper 的提交聚类和目录统计，未据此推断未展示的 hunk。
### 后续发展方向 [AI]

- 调度器继续向拓扑级 admission、reservation 与多厂商容量/互斥一致性演进。证据只覆盖 helper 的提交标题与热点目录，未逐文件展开代码，无法判断各实现的完整交互边界。

## Project-HAMi/HAMi-core: 83002261 -> 924ef44d

- 比较 / 最新 Release: https://github.com/Project-HAMi/HAMi-core/compare/830022619bb9c98e30fe7c32149a0ba1c84f2555...924ef44d55d0459dad19d540b52580162140550d ，无 Release
### AI 总结重点(源码 diff 为据)

- 大区间概览，未逐文件读代码。实质提交集中在 src/cuda、src/allocator、src/multiprocess 与 src/include，围绕 cuCtxCreate/cuCtxSetLimit 计费、失败 refund 重试、lazy kernel load、CUDA 12/13 memory pool、NVML UUID 映射及 Vulkan UUID 解析修复。以上仅依据 helper 的提交聚类和目录统计，未据此推断未展示的 hunk。
### 后续发展方向 [AI]

- HAMi-core 的软隔离边界正从显存分配扩展到 CUDA context、kernel lazy load 和 memory pool 生命周期，重点是避免未归属或失败路径产生欠计费。证据只覆盖 helper 的提交聚类与目录热点，未逐文件展开代码。

## Project-HAMi/volcano-vgpu-device-plugin: b70b5d4c -> 76d3086a

- 比较 / 最新 Release: https://github.com/Project-HAMi/volcano-vgpu-device-plugin/compare/b70b5d4c0a1b881821f83682e30a84fdd3d26fb1...76d3086aea043481279493e12bd81f96a23403eb ，volcano-vgpu-device-plugin-1.13.0
### AI 总结重点(源码 diff 为据)

- 新增 `mpsv3.Manager` 状态机，维护 allocations、geometry、recoveryFailures 和 generation，并通过 CDI 标识管理容器侧 MPS 配置。代码依据 pkg/mpsv3/manager.go

  ```diff
  +type Manager struct {
  +    allocations map[string]Allocation
  +    geometry map[string]MPSV3Geometry
  +    recoveryFailures map[string]Allocation
  +    generation uint64
  +}
  ```
  https://github.com/Project-HAMi/volcano-vgpu-device-plugin/blob/76d3086aea043481279493e12bd81f96a23403eb/pkg/mpsv3/manager.go
- `MPSV3Geometry.Partition` 强制 SM 请求落在 chunk 边界，允许设备物理 remainder，并由 `Percent` 计算向上取整的 compute charge。代码依据 pkg/mpsv3/geometry.go

  ```diff
  +rem := sms % g.Chunk
  +if rem != 0 && rem != g.SMs%g.Chunk { return 0, false, err }
  +return (sms*100 + g.SMs - 1) / g.SMs, nil
  ```
  https://github.com/Project-HAMi/volcano-vgpu-device-plugin/blob/76d3086aea043481279493e12bd81f96a23403eb/pkg/mpsv3/geometry.go
- plugin 仅在资源名匹配且 operating mode 为 mps-v3 时初始化 allocator，并从环境变量读取 policy 与 geometry，缺省时回退到 CUDA 查询。代码依据 pkg/plugin/server.go

  ```diff
  +if resourceManager.Resource() == spec.ResourceName(util.ResourceName) && config.Mode == mpsv3.OperatingModeMPSV3 {
  +    policy, pErr := mpsv3.NodeConfigFromEnv()
  +    +    geom, gErr := mpsv3.GeometryFromEnv()
  +    +    if len(geom) == 0 { geom, gErr = mpsv3.GeometryFromCUDA() }
  +}
  ```
  https://github.com/Project-HAMi/volcano-vgpu-device-plugin/blob/76d3086aea043481279493e12bd81f96a23403eb/pkg/plugin/server.go
### 后续发展方向 [AI]

- Volcano 集成从传统 vGPU 资源分配扩展到 MPS v3 的静态 SM 分区和按容器 timeslice，证据覆盖 mpsv3 manager、geometry 与 plugin 初始化 hunk，未覆盖完整恢复和 Allocate 流程。

## Project-HAMi/ascend-device-plugin: 11b04448 -> 6bf14838

- 比较 / 最新 Release: https://github.com/Project-HAMi/ascend-device-plugin/compare/11b044485a76fce3fa86f2ed17f5efd7e62c6d09...6bf14838dfd4862154f4e2d25c60fb78c03230f4 ，ascend-device-plugin-0.2.2
### AI 总结重点(源码 diff 为据)

- `formatDDIE` 由带 DDIE- 前缀的小写格式改为五段大写十六进制、每段八字符，统一 npu-exporter 的 vdie_id。代码依据 internal/manager/dcmiv2_950dt.go

  ```diff
  -return fmt.Sprintf("DDIE-%08x-%08x-%08x-%08x-%08x", values[0], values[1], values[2], values[3], values[4])
  +parts[i] = fmt.Sprintf("%08s", strconv.FormatUint(uint64(value), 16))
  +return strings.ToUpper(strings.Join(parts, "-"))
  ```
  https://github.com/Project-HAMi/ascend-device-plugin/blob/6bf14838dfd4862154f4e2d25c60fb78c03230f4/internal/manager/dcmiv2_950dt.go
### 后续发展方向 [AI]

- 该 diff 只覆盖设备身份标识兼容性，证据未涉及 vNPU 切分策略或调度行为。

## Project-HAMi/HAMi-WebUI: 2758050b -> 483dbcd0

- 比较 / 最新 Release: https://github.com/Project-HAMi/HAMi-WebUI/compare/2758050b0b43a14adf79822ca2bd4c5847feb555...483dbcd0c5c099314c4ff786ad8b5e1b0cd37b54 ，v2.0.0
### AI 总结重点(源码 diff 为据)

- Vite 开发依赖从 ^6.4.5 升至 ^6.4.6，锁文件同步 Rollup 依赖版本与完整性信息，GitHub Pages artifact action 升至 v5.0.1。代码依据 packages/web/package.json

  ```diff
  -"vite": "^6.4.5"
  +"vite": "^6.4.6"
  ```
  https://github.com/Project-HAMi/HAMi-WebUI/blob/483dbcd0c5c099314c4ff786ad8b5e1b0cd37b54/packages/web/package.json
### 后续发展方向 [AI]

- 证据只覆盖构建工具与发布 action 更新，未见控制台能力变化。

## 本期无实质改动(折叠)

- 无

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=Project-HAMi/HAMi sha=e375cf547fb66e9b3325f41e45fab020e501e0c2 branch=master release=v2.11.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=924ef44d55d0459dad19d540b52580162140550d branch=main release=— scanned=2026-12-30 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=76d3086aea043481279493e12bd81f96a23403eb branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-30 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=6bf14838dfd4862154f4e2d25c60fb78c03230f4 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-30 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=483dbcd0c5c099314c4ff786ad8b5e1b0cd37b54 branch=main release=v2.0.0 scanned=2026-12-30 -->

