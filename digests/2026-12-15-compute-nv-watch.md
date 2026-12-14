# NVIDIA 算力栈 diff 雷达 2026-12-15

## 摘要
- **DCGM 从 4.7.1 升到 4.8.0(单个 squash 提交,改动约 70 万行,其中一半以上是 Rust vendor 和 license 文件)**。本期读到的实质变化有三点:
  - ① 新增 `common/ErrorThresholds`,把健康检查和诊断用的阈值做成 YAML,共 22 项(volatile DBE、待退役页、row remap、NVLink CRC/恢复错误、NVSwitch fatal 等),只允许改 `value`。覆盖方式有两种:放到 `/etc/datacenter-gpu-manager-4`,或用环境变量 `DCGM_ERROR_THRESHOLDS_FILE` 指定文件。
  - ② `dcgm_fields.h` 新增字段 ID 1651–1716,包括 NVLink 按 lane(L0–L17)的收发字节/秒、NVSwitch 电压/IDDQ 和累计收发字节、Host/Peer 内存 cache 命中率、SW/HW 热降频和 power brake 累计秒数、power smoothing 系列,以及 ConnectX 的 GUID、名称、PCI 地址和 PCIe 带宽。
  - ③ 把 `DCGM_FI_PROF_PCIE_TX_BYTES` 等 8 个 PROF 带宽字段改名为 `*_BYTES_PER_SECOND`,ID 不变,旧名保留为宏别名。
- **dra-driver-nvidia-gpu 为 FabricManagerPartitioning 升 beta(默认开启)扫清了障碍(#1698)**。现在只有声明了 `gpu.nvidia.com/partitionN` matchAttribute 约束、或每个请求都用 CEL 固定了 partition ID 的 claim,才会激活 FM 分区;不声明的 claim 照常 Prepare,但拿不到 NVSwitch 互联。同期另有两项改动:
  - consumable capacity 模式下,memory/shares 以外的容量(SM、copy engine、编解码器、`memorySliceN` 等)一律钉死为请求 0(#1661)。显式请求 `multiprocessors: 10` 的 claim 会从"能分配"变成"分配失败"。
  - kubelet plugin 的 checkpoint 升到 V3(#1663),在原始字节上做 checksum,不再"反序列化后重新序列化再算"。
- **KAI-Scheduler 有两项改动**:
  - 新增一个可选启用的 `tainttoleration` 打分插件(#2931),对容忍不了的 PreferNoSchedule 污点施加 15000 起步的罚分;同时打分档位 `NodeAssignment` 从 20000 上调到 30000。
  - DRA 共享 GPU 的节点记账改为按 Active/Releasing/Pipelined 三种状态分别计数(#2952),修复 pipelined 独占 DRA GPU 的预留丢失。
  - 另外新增一份 usage DB 认证设计文档(Proposed):SchedulingShard 的 `usageDBConfig.auth` 支持 basicAuth、Bearer 和私有 CA。nvidia-container-toolkit 把 params 文件所在的 scratch tmpfs 重新挂载为只读,并合入了 libnvidia-container 的 3 个 C 层边界检查修复。

## 当日重要改变
- NVIDIA/DCGM [版本跨档] 根 `CMakeLists.txt` 中 `project(datacenter-gpu-manager-4 VERSION 4.7.1)` 改为 `4.8.0`(GitHub 上没有 Release 对象,只有提交标题 "DCGM 4.8.0 (#336)")。 https://github.com/NVIDIA/DCGM/commit/1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54
- NVIDIA/DCGM [新能力] 新增顶层库 `common/ErrorThresholds`,包括 `error_thresholds.schema.yaml`、`error_thresholds.yaml.in`,以及 CMake 中的 `add_library(error_thresholds STATIC)`。健康检查和诊断 Software 测试的硬编码阈值由此变成可调的 YAML(spec `dcgm-error-thresholds-v1`)。 https://github.com/NVIDIA/DCGM/commit/1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54
- NVIDIA/DCGM [弃用/移除] `dcgm_fields.h` 中 8 个 PROF 带宽字段(PCIe/NVLink/C2C)改名为 `*_BYTES_PER_SECOND`;`FIRST/LAST_*_FIELD_ID`、`DCGM_FI_MAX_FIELDS` 等范围常量改名为 `DCGM_FI_SYSTEM_*`;`NVLINK_*THROUGHPUT_PER_LINK`(1529–1531)新标 `@deprecated`,改指向 1714–1716。旧名都保留了宏别名,源码层面兼容,没有删除任何字段 ID。 https://github.com/NVIDIA/DCGM/commit/1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54
- kai-scheduler/KAI-Scheduler [架构方向] 新增 `docs/developer/designs/time-based-fairshare/usage-db-authentication.md`(状态 Proposed)。计划在 SchedulingShard 的 `usageDBConfig` 下加 `auth.basicAuth` / `auth.authorization` / `auth.tls.ca`,复用 Prometheus Operator 的类型;scheduler 配置新增 `usageDBAuth`(FileAuth),Secret 和 CA 由 operator 挂成文件。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2716
- kai-scheduler/KAI-Scheduler [新能力] 新增 `pkg/scheduler/plugins/tainttoleration` 子包,已在 factory 中注册,但默认不启用,需要在 `spec.plugins` 中显式开启。`scores.go` 新增 `PreferNoSchedule = 15000`,`NodeAssignment` 从 20000 调到 30000。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2931

其他信号的核对结果:
- `[API/CRD变更]`:本期 9 个仓都没有命中 `*_types.go`、`config/crd` 或 `/crds/`。gpu-operator 无新提交,`clusterpolicy_types.go` 没有变化。KAI 的 helper 把 `pkg/scheduler/api/node_info/*` 判为 API 路径命中,但那是调度器内部的记账结构(`DRASharedDeviceRefCount` 的类型从 `map[string]int` 改成 `map[string]DRADeviceRefs`),不是对外 CRD。
- **默认行为变化(未命中标题规则,但需要知道)**:
  - dra-driver #1698:开启 FM 分区门控后,没有 partition 约束的 claim 不再激活分区。之前这类 claim 会 Prepare 失败,现在能跑起来,但没有 NVLink 互联。
  - dra-driver #1661:consumable shares 模式下,请求非 memory 容量的 claim 会分配失败。
  - KAI #2877:单卡显存请求超过单卡容量的 Pod 不再被调度。
  - 三者在各仓节中都贴了代码依据。
- `[版本跨档]`:除 DCGM 外未命中。其余仓的 Release 与上期一致:gpu-operator v26.7.3、device-plugin v0.20.2、toolkit v1.20.2、dra-driver v0.5.1、dcgm-exporter 4.10.0、mig-parted v0.15.2、KAI v0.19.2(已核对 releases 列表,最大 semver 仍为 v0.19.2)。

## NVIDIA/DCGM: 6ef20c75 -> 1af5aebc
- 比较: 6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf -> 1af5aebc | ahead=1 | files=300(API 截断) | Release: —
- 单个 squash 提交:https://github.com/NVIDIA/DCGM/commit/1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54
- **大区间概览,未逐文件读代码**。helper 落入了 OVERVIEW 模式;用 commits/{sha} 分页补拉的文件列表也在 3000 个处被 API 截断,其中 rust/vendor 1543 个、licenses/cargo 762 个。下面的结论只基于 `CMakeLists.txt`、`dcgmlib/dcgm_fields.h` 和 `common/ErrorThresholds/*` 这几处 hunk。`dcgm_structs.h`(280 行改动)、`dcgm_agent.h`(108 行)、`modules/mndiag`(68 个文件)、`nvvs/plugin_src`(91 个文件)没有展开。
- 改动热点目录(去掉 vendor/license 后):nvvs/plugin_src 91、modules/mndiag 68、common/ErrorThresholds 56、nvvs/src 45、dcgmlib/src 40、dcgmbuild/container-images 30、modules/policy 27、modules/nvswitch 18。

### AI 总结重点(源码 diff 为据)
- **版本号为 4.7.1 → 4.8.0,构建依赖新增 Boost iostreams,并要求 Python ≥ 3.6**。新增静态库 `error_thresholds`;`docs` 子目录被移出构建,换成 `licenses/third-party-notices`。
  <details><summary>代码依据 CMakeLists.txt</summary>

  ```diff
  -project(datacenter-gpu-manager-4 VERSION 4.7.1)
  +project(datacenter-gpu-manager-4 VERSION 4.8.0)
  -find_package(Boost REQUIRED COMPONENTS filesystem regex stacktrace_basic system)
  +find_package(Boost REQUIRED COMPONENTS filesystem iostreams regex stacktrace_basic system)
  +add_library(error_thresholds STATIC)
  -add_subdirectory(docs)
  +add_subdirectory(licenses/third-party-notices)
  ```
  </details>
- **健康和诊断阈值改为外置 YAML,运维可以调**。默认文件 `error_thresholds.yaml.in` 以 `@CMAKE_PROJECT_VERSION@` 为版本号,spec 为 `dcgm-error-thresholds-v1`,`common_thresholds` 下共 22 项。每项由比较算子(`GT/GTE/EQ/NOT_EQ/SUM_GTE/ANY_GT/ANY_GTE`)、`value`、`field_id(s)` 和只读的 `metadata.system/severity` 组成,注释写明 "Only `value` is meant to be changed"。查找顺序:先看环境变量 `DCGM_ERROR_THRESHOLDS_FILE`,再看 override 目录 `/etc/datacenter-gpu-manager-4`,最后是 `<prefix>/share/datacenter-gpu-manager-4`。
  <details><summary>代码依据 common/ErrorThresholds/error_thresholds.yaml.in / DcgmErrorThresholds.hpp</summary>

  ```diff
  +version: "@CMAKE_PROJECT_VERSION@"
  +spec: dcgm-error-thresholds-v1
  +#       value        - numeric threshold (customer-tunable)
  +# Only `value` is meant to be changed.
  +common_thresholds:
  +  volatile_dbe:
  +    GT:
  +      value: 0
  +      field_id: DCGM_FI_DEV_ECC_DBE_VOL_TOTAL
  +    metadata:
  +      system: memory
  +      severity: isolate
  ```
  ```diff
  +inline constexpr std::string_view c_relativeDirectory = "share/datacenter-gpu-manager-4";
  +inline constexpr std::string_view c_overrideDirectory = "/etc/datacenter-gpu-manager-4";
  +inline constexpr char const *c_fileEnvVar = "DCGM_ERROR_THRESHOLDS_FILE";
  ```
  </details>
- **字段表扩充,命名统一为带单位后缀**。新增 1651–1716:
  - NVSwitch:电压、IDDQ、链路和整机的累计收发字节。
  - NVLink:按 lane L0–L17 的收发字节/秒,以及汇总值。
  - 缓存:`PROF_HOSTMEM/PEERMEM_CACHE_HIT/MISS_RATIO`。
  - 时钟与降频:`DEV_CPU_CLOCK_HERTZ`,以及 `GPU_SW/HW_THERMAL_THROTTLE_SECONDS_TOTAL`、`GPU_HW_POWER_BRAKE_THROTTLE_SECONDS_TOTAL`。
  - power smoothing 7 项。
  - 按链路的收发字节/秒:`NVLINK_*_PER_LINK_BYTES_PER_SECOND`。

  另外补了 `DEV_NVSWITCH_NAME`(898)、`DEV_CONNECTX_GUID/NAME/PCI_BUS_ID`(1311–1313)和 `DEV_DIAG_NIC_EUD_RESULT`(365,原为保留区)。8 个 PROF 带宽字段改名后,旧名以宏别名保留;旧的 per-link THROUGHPUT 三项标为 `@deprecated`。
  <details><summary>代码依据 dcgmlib/dcgm_fields.h(节选)</summary>

  ```diff
  -#define DCGM_FI_PROF_PCIE_TX_BYTES 1009
  +#define DCGM_FI_PROF_PCIE_TX_BYTES_PER_SECOND 1009
  +#define DCGM_FI_DEV_GPU_SW_THERMAL_THROTTLE_SECONDS_TOTAL 1704
  +#define DCGM_FI_DEV_GPU_HW_THERMAL_THROTTLE_SECONDS_TOTAL 1705
  +#define DCGM_FI_DEV_GPU_HW_POWER_BRAKE_THROTTLE_SECONDS_TOTAL 1706
  +#define DCGM_FI_PROF_HOSTMEM_CACHE_HIT_RATIO 1697
  +#define DCGM_FI_DEV_NVLINK_TX_L0_BYTES_PER_SECOND 1657
  +#define DCGM_FI_DEV_NVLINK_RX_PER_LINK_BYTES_PER_SECOND 1716
  -#define DCGM_FI_MAX_FIELDS (DCGM_FI_DEV_NVLINK_PPCNT_RECOVERY_LAST_GAP_SECONDS + 1)
  +#define DCGM_FI_SYSTEM_FIELD_MAX_IDS (DCGM_FI_DEV_NVLINK_RX_PER_LINK_BYTES_PER_SECOND + 1)
  +#define DCGM_FI_MAX_FIELDS                                           DCGM_FI_SYSTEM_FIELD_MAX_IDS
  +#define DCGM_FI_PROF_PCIE_TX_BYTES                                   DCGM_FI_PROF_PCIE_TX_BYTES_PER_SECOND                       // 1009
  +/**
  + * @deprecated Use DCGM_FI_DEV_NVLINK_THROUGHPUT_PER_LINK_BYTES_PER_SECOND instead.
  + */
  +#define DCGM_FI_DEV_NVLINK_THROUGHPUT_PER_LINK 1529
  ```
  </details>

### 后续发展方向 [AI]
- **DCGM 的健康判定正在从"NVIDIA 写死"转向"客户可调的阈值策略"**。这与上期 k8s-device-plugin 改用 NVML recovery action 判定健康是同一方向:健康语义下沉到驱动/DCGM 层,K8s 组件只负责消费。gpu-operator 或 dcgm-exporter 下一步可能会通过 ConfigMap 挂载 `/etc/datacenter-gpu-manager-4` 来暴露这项能力。证据只覆盖 DCGM 本仓,gpu-operator 和 dcgm-exporter 都还没有对应改动。
- **新增的单位化字段(`*_BYTES_PER_SECOND`、`*_SECONDS_TOTAL`、`*_RATIO`)天然对应 Prometheus 命名规范**。dcgm-exporter 的默认 counters CSV 是否会切到新字段、NVLink lane 级指标会不会进默认集,要看 dcgm-exporter 后续的 DCGM 4.8 bump。证据边界:dcgm-exporter 本期无新提交;go-dcgm 绑定层没有扫描。

## kubernetes-sigs/dra-driver-nvidia-gpu: e0222fa4 -> b5d96570
- 比较: e0222fa464bb2bc7eca8efe526b59d3577e48b7c -> b5d96570 | ahead=9 | files=42 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/e0222fa464bb2bc7eca8efe526b59d3577e48b7c...b5d9657080170512c9fc8a2b6db2d897e0c0a837
- 实质 PR:#1698(281bb58fa0 / d31ed60dc5)、#1663(41aa8c263f)、#1661(e96810def2)、#1706(lint)。

### AI 总结重点(源码 diff 为据)
- **FM 分区改为"按 claim 声明才激活"(#1698)**。`activateFabricPartition` 在 `resolveFabricPartition` 之前先调用新增的 `fabricPartitionRequested`,只有两种情况返回 true:
  1. 有一条 `matchAttribute` 为 `gpu.nvidia.com/partitionN` 的约束覆盖全部 full-GPU/VFIO 请求;约束的 requests 为空时视为覆盖整个 claim,点名主请求时也覆盖其 subrequest。
  2. 每个请求的 CEL selector 都用正则匹配到 `partitionN == <int>`。这只是宽松的文本匹配,写在 `||` 或 `!` 里的也算。

  只覆盖了部分请求的会显式报错;完全没声明的会打 V(4) 日志后跳过激活。`deactivateFabricPartition` 解析失败时的日志从 Warning 降为 V(4),原因是无约束的 claim 通常不构成分区。PR 说明这是为把门控升 beta、默认开启做准备:单卡 claim 不再自动激活 size-1 分区,只按 `gpuModuleID` 选卡也不会再激活。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  +	requested, err := s.fabricPartitionRequested(claim)
  +	if err != nil {
  +		return fmt.Errorf("claim %s: %w", ResourceClaimToString(claim), err)
  +	}
  +	if !requested {
  +		klog.V(4).Infof("Fabric Manager: claim %s has no partition constraint; skipping partition activation", ResourceClaimToString(claim))
  +		return nil
  +	}
   	partitionID, err := s.resolveFabricPartition(gpus)
  ...
  +	if pinned == len(requests) {
  +		return true, nil
  +	}
  +	if pinned > 0 || constrained > 0 {
  +		return false, fmt.Errorf("a Fabric Manager partition must be requested for every full-GPU and VFIO request in the claim, with one %s/partitionN matchAttribute constraint or a CEL selector pinning each request to a partitionN value", DriverName)
  +	}
  +	return false, nil
  ```
  ```diff
  -Migrate claims before enabling this feature.
  -On a participating Fabric Manager node, the gate affects every full-GPU claim
  +On a participating Fabric Manager node, only claims with a
  +`gpu.nvidia.com/partitionN` `matchAttribute` constraint activate a partition.
  +Existing claims without the constraint keep running, but their GPUs do not
  +use the NVSwitch fabric while the gate is enabled.
  ```
  </details>
- **consumable capacity 不再"一个 memory claim 吃满整卡的 SM 和引擎"(#1661)**。`applyConsumableShares` 遍历 `dev.Capacity`,对 `memory`、`shares` 以外的每一项设置 `RequestPolicy{Default: 0, ValidValues: [0]}`。这些值仍然对外发布,CEL 照常能读,但 claim 不再消耗它们。以前调度器会把 SM、copy engine 等按全额记到第一个 claim 上,导致同卡第二个 claim 分配不上。反面影响是,显式请求 `multiprocessors: N` 的 claim 现在会分配失败。所有 4 条发布路径(full GPU、静态 MIG、动态 MIG)都经过这个函数。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/consumable_shares.go</summary>

  ```diff
  +	// Only memory and shares are consumable. Pin every other capacity
  +	// (multiprocessors, copy engines, ...) to a zero request so a claim does
  +	// not consume it in full, while keeping it advertised for CEL selectors.
  +	for name, c := range dev.Capacity {
  +		if name == "memory" || name == "shares" {
  +			continue
  +		}
  +		c.RequestPolicy = &resourceapi.CapacityRequestPolicy{
  +			Default:     new(zero.DeepCopy()),
  +			ValidValues: []resource.Quantity{zero.DeepCopy()},
  +		}
  +		dev.Capacity[name] = c
  +	}
  ```
  </details>
- **checkpoint V3:在原始字节上做完整性校验,并在开机时提前丢弃上次启动留下的状态(#1663)**。GPU 和 ComputeDomain 两个 kubelet plugin 同步改动:
  - `CheckpointV3{Checksum, Data string}` 把 payload 序列化成字符串后对原始字节算 checksum。V1/V2 那种"反序列化后重新序列化"的做法会因上游 `kubeletplugin.Device` 加字段而误判损坏(#1080),原先为此手写的 `CheckpointedDevice.MarshalJSON` 也已删除。
  - 新增 `checkpoint_projection.go`,冻结 V1/V2 的 JSON 布局(`legacy*` 类型),用于降级兼容。
  - 启动路径改走 `getCheckpointForBoot`:`startupCheckpoint.UnmarshalCheckpoint` 先只解出 V3 的 `nodeBootID`,与当前 boot ID 不一致时直接返回空壳,不去解码和校验 claim 条目。
  - `ToLatestVersion` 改为返回 error;checksum 失败时单独打出 `errV3Checksum` 日志。
  - PrepareCompleted 条目补记 `Name/Namespace`。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/checkpointv.go / checkpoint.go / device_state.go</summary>

  ```diff
  -type PreparedClaimsByUID = PreparedClaimsByUIDV2
  -type PreparedClaim = PreparedClaimV2
  +type PreparedClaimsByUID = PreparedClaimsByUIDV3
  +type PreparedClaim = PreparedClaimV3
  +// CheckpointV3 stores the checksummed payload and its decoded checkpoint data.
  +type CheckpointV3 struct {
  +	Checksum checksum.Checksum `json:"checksum"`
  +	Data     string            `json:"data"`
  +	PreparedClaims PreparedClaimsByUIDV3 `json:"-"`
  +	NodeBootID     string                `json:"-"`
  ```
  ```diff
  +			if metadata.NodeBootID != "" && metadata.NodeBootID != cp.currentBootID {
  +				v3.NodeBootID = metadata.NodeBootID
  +				cp.Checkpoint = Checkpoint{V3: v3}
  +				return nil
  +			}
  ...
  -	newCheckpoint := &Checkpoint{V2: &CheckpointV2{NodeBootID: currentBootID}}
  +	newCheckpoint := &Checkpoint{V3: &CheckpointV3{NodeBootID: currentBootID}}
  ```
  </details>

### 后续发展方向 [AI]
- **FabricManagerPartitioning 即将升 beta 并默认开启**,PR 原文写明 "That will be a separate PR"。之后 HGX/NVL 节点上的 DRA 用户要拿到 NVSwitch 互联,必须在 ResourceClaim 里写 `partitionN` 约束。这意味着"拓扑感知"从调度器侧的推断,变成了用户在 claim 里的显式声明。证据只覆盖 kubelet plugin 和文档,调度器侧没有改动。
- **consumable capacity 正在收敛为"只有 memory/shares 可分,算力不预留"的语义**:SM 算力在同卡 claim 之间是共享的,不做硬切。这与 MPS/MIG 提供的硬隔离是两条路线,也意味着 DRA 原生路径下做算力 QoS 仍需借助 MPS。证据边界:本期只看到 `applyConsumableShares`。
- checkpoint V3 是第三次为上游 kubeletplugin 类型漂移打补丁。PR 说明里承认,降级后旧二进制可能丢弃 V3 独有的信息,升降级窗口内要避免带着 Prepare 中途状态回滚。

## kai-scheduler/KAI-Scheduler: 8c9c67a0 -> 8d9ef6e3
- 比较: 8c9c67a0bde398d03182441e2bf2ec8b65de9d26 -> 8d9ef6e3 | ahead=7 | files=27 | Release: v0.19.2
- https://github.com/kai-scheduler/KAI-Scheduler/compare/8c9c67a0bde398d03182441e2bf2ec8b65de9d26...8d9ef6e3d6a9174602fe2041b5257ae6089e2373
- 实质 PR:#2931、#2952、#2877、#2869、#2716(设计文档)。#2664 和 #2711 只改了测试。

### AI 总结重点(源码 diff 为据)
- **DRA 共享 GPU 记账改为按 Pod 状态分别计数(#2952)**。`DRASharedDeviceRefCount` 的类型从 `map[string]int` 改为 `map[string]DRADeviceRefs{Active, Releasing, Pipelined}`。原来的 `dedupSharedDRAGpus`/`releaseSharedDRAGpus` 合并为 `trackSharedDRAGpus(task, vec, ±1)` 加 `applySharedDRAGpus`,先算出每块设备加入前后的 `contribution()` 差值,再直接改 Used/Idle/Releasing 三个向量:
  - 任一引用为 Active,或同时有 Releasing 和 Pipelined:算占用。
  - 引用全部为 Releasing:可释放。
  - 只有 Pipelined 引用:占用 releasing 容量,不动 idle。

  旧实现只按引用计数去重,不区分状态,pipelined 独占 DRA GPU 的预留会丢失(见 changelog fragment fixed-20261210)。设备 key 数大于 GPU 贡献时会排序后截断,保证 add 和 remove 处理的是同一批设备。
  <details><summary>代码依据 pkg/scheduler/api/node_info/dra_shared_device_info.go / gpu_sharing_node_info.go</summary>

  ```diff
  +func (r DRADeviceRefs) contribution() draGpuDelta {
  +	switch {
  +	case !r.hasReferences():
  +		return draGpuDelta{}
  +	case r.Active > 0 || (r.Releasing > 0 && r.Pipelined > 0):
  +		return draGpuDelta{used: 1, idle: -1}
  +	case r.Releasing > 0: // just releasing
  +		return draGpuDelta{used: 1, idle: -1, releasing: 1}
  +	default: // just pipelined
  +		return draGpuDelta{used: 1, releasing: -1}
  +	}
  +}
  ```
  ```diff
  -	DRASharedDeviceRefCount map[string]int
  +	DRASharedDeviceRefCount map[string]DRADeviceRefs
  ```
  </details>
- **显存请求超过单卡容量时直接判为不可调度(#2877)**。旧的 `isValidGpuPortion` 允许"portion ≤ 1 或为整数"。按显存请求时,portion = 请求显存 / 单卡显存,例如在 40GiB 卡上请求 80GiB,portion 为 2,恰好是整数,于是被放行。现在两处判断改为 `getResourceGpuPortion(...) > 1` 即拒绝。新增测试:4×40GiB 节点上,单设备或双设备各请求 80GiB 都应 Pending,双设备各请求 40GiB 则可以绑定。
  <details><summary>代码依据 pkg/scheduler/api/node_info/node_info.go</summary>

  ```diff
  -	if !ni.isValidGpuPortion(&task.GpuRequirement) {
  +	if ni.getResourceGpuPortion(&task.GpuRequirement) > 1 {
   		return false
   	}
  -func (ni *NodeInfo) isValidGpuPortion(res *resource_info.GpuResourceRequirement) bool {
  -	gpuPortion := ni.getResourceGpuPortion(res)
  -	return gpuPortion <= 1 || gpuPortion == float64(int(gpuPortion))
  -}
  ```
  </details>
- **新增可选启用的 `tainttoleration` 打分插件,并重排打分档位(#2931)**。插件复用上游 k8s TaintToleration 的 PreScore/Score(`SessionScoreFns` 新增 `PreTaintToleration/TaintToleration`)。KAI 直接累加原始分,不做 NormalizeScore,所以把"容忍不了的 PreferNoSchedule 污点数"换算成负分:第一个污点罚 15000,之后每多一个加罚 1200,最多计 4 个。分档上,`PreferNoSchedule = 15000` 位于 `GpuSharing = 10000` 之上;`NodeAssignment` 从 20000 抬到 30000,以保证最大罚分(18600)加上更低档位的分数仍低于 NodeAssignment。文档中明确写着默认关闭,需要在 `spec.plugins.tainttoleration: {}` 中开启。
  <details><summary>代码依据 pkg/scheduler/plugins/scores/scores.go / tainttoleration.go</summary>

  ```diff
  -	GpuSharing     = 10000
  -	NodeAssignment = 20000
  +	GpuSharing       = 10000
  +	PreferNoSchedule = 15000
  +	NodeAssignment   = 30000
  ```
  ```diff
  +func taintPenalty(intolerableTaints int64) float64 {
  +	if intolerableTaints <= 0 {
  +		return 0
  +	}
  +	counted := min(intolerableTaints, maxCountedTaints)
  +	return scores.PreferNoSchedule + extraTaintPenalty*float64(counted-1)
  +}
  ```
  </details>
- **NvFractions 准入时,数值相等但写法不同的显存量不再被判为冲突(#2869)**。`translateLegacyMemory` 原来用字符串比较旧的 `gpu-memory` 注解换算值和目标注解值,现在改为 `resource.ParseQuantity` 后用 `Cmp` 比较,例如 `1Gi` 与 `1024Mi` 视为相等。
  <details><summary>代码依据 pkg/admission/webhook/v1alpha2/nvfractions/mutation.go</summary>

  ```diff
  -	} else if pod.Annotations[target] != value {
  -		return fmt.Errorf("gpu-memory annotation conflicts with %s annotation", target)
  +	} else {
  +		existing, err := resource.ParseQuantity(pod.Annotations[target])
  +		...
  +		if existing.Cmp(*memory) != 0 {
  +			return fmt.Errorf("gpu-memory annotation conflicts with %s annotation", target)
  +		}
  ```
  </details>
- **usage DB 认证设计(#2716,Proposed,只有文档)**。背景是多个集群的 KAI 共用一个中心 Prometheus 兼容存储(VictoriaMetrics/Mimir/Thanos),做跨集群的 time-based fairshare。方案是在 SchedulingShard 的 `usageDBConfig.auth` 中只允许引用 Secret/ConfigMap(basicAuth、或 authorization(Bearer)、外加 tls.ca),由 operator 挂成文件后写入 scheduler 配置的 `usageDBAuth`(UsernameFile/CredentialsFile/CAFile);Secret 轮换后无需重启。文档还指出 api 模块中手写的 `UsageDBConfig.DeepCopy()` 会静默丢掉新增的 `Auth` 字段,必须一并修复。
  <details><summary>代码依据 docs/developer/designs/time-based-fairshare/usage-db-authentication.md</summary>

  ```diff
  +type Auth struct {
  +    BasicAuth     *monitoringv1.BasicAuth         `json:"basicAuth,omitempty"`
  +    Authorization *monitoringv1.SafeAuthorization `json:"authorization,omitempty"`
  +    TLS           *TLS                            `json:"tls,omitempty"`
  +}
  +    UsageDBAuth *usagedbapi.FileAuth `yaml:"usageDBAuth,omitempty" json:"usageDBAuth,omitempty"`
  ```
  </details>

### 后续发展方向 [AI]
- **KAI 的 time-based fairshare 正朝"多集群共享用量账本"演进**:设计文档的驱动场景就是跨集群按团队用量排队。下一步预计会在 kai-scheduler/api 仓中加 `Auth` 类型,并在 operator 中渲染 Secret 挂载。证据只有设计文档,代码原型(#2640)仍是 draft。
- 打分档位被重排,`NodeAssignment` 上调,说明 KAI 在逐个移植上游 k8s 的 Score 插件(继 podaffinity 之后的 tainttoleration),并为此重新划分优先级层级。自定义打分插件的用户要重新核对自己的权重是否越档。
- DRA 路径的记账从"引用计数去重"细化到"按 Pod 状态",与之前 consolidation、pipeline 相关的 DRA 修复一脉相承。KAI 正在把 DRA 共享 GPU 纳入它的 reclaim/preempt/pipeline 语义;本期新增的 `consolidation_dra_pipeline_test.go` 就是这类回归用例。

## NVIDIA/nvidia-container-toolkit: a66734b5 -> b0345496
- 比较: a66734b52cc52ea9fd8450ab941c1aced1114218 -> b0345496 | ahead=4 | files=2 | Release: v1.20.2
- https://github.com/NVIDIA/nvidia-container-toolkit/compare/a66734b52cc52ea9fd8450ab941c1aced1114218...b03454968902153b8f0a23d8066f1eaf29b65eb8
- PR:https://github.com/NVIDIA/nvidia-container-toolkit/pull/2271 、https://github.com/NVIDIA/nvidia-container-toolkit/pull/2278

### AI 总结重点(源码 diff 为据)
- **disable-device-node-modification hook 写完修改后的 params 文件,会把 scratch tmpfs 重新挂载为只读(#2271)**。之前只有 bind 到 `/proc/driver/nvidia/params` 的目标是只读的,源文件 `nvct-params` 所在的 tmpfs 仍可写。现在 `createParamsFileInContainer` 先 Close 掉可写句柄(否则只读 remount 会返回 EBUSY),对 scratch 目录执行 `MS_REMOUNT|MS_RDONLY`,再以只读方式重新打开源文件做 bind。
  <details><summary>代码依据 cmd/nvidia-cdi-hook/disable-device-node-modification/params_linux.go</summary>

  ```diff
  +	if err := modifiedParamsFile.Close(); err != nil {
  +		return fmt.Errorf("failed to close modified params file: %w", err)
  +	}
  +	tmpfsMountDir, err := containerRoot.Open(hookScratchDirPath[1:])
  +	if err := unix.Mount("", utils.GetProcFdPath(tmpfsMountDir), "", unix.MS_REMOUNT|unix.MS_RDONLY, ""); err != nil {
  +		return fmt.Errorf("failed to remount tmpfs %q as read-only: %w", tmpfsMountDir.Name(), err)
  +	}
  +	modifiedParamsFile, err = containerRoot.OpenFile(modifiedParamsFilePath[1:], os.O_RDONLY, 0)
  ```
  </details>
- **libnvidia-container 子模块从 3e428194 升到 ae551ac1(#2278,上游 26 个提交,大部分是 governance、notice 和 Go 依赖)**,其中 4 处 C 层修复:
  - `nvc_info.c`:`/dev/nvidia-modeset` 改为用 `find_device_node` 探测,不再假定存在,宿主机没有 modeset 节点时不会再注入一个不存在的设备。
  - `ldcache.c`:新增 `ldcache_ptr_valid`,对 header、库表和每条 key/value 做越界检查,损坏的 ld.so.cache 会报 "corrupted ldcache entry"。
  - `driver.c`:`root` 路径超过 `ctx->root` 长度时报错,原来是 strcpy 溢出。
  - `utils.c`:`make_ancestors` 遇到 EEXIST 时不再报错。
  <details><summary>代码依据 libnvidia-container src/nvc_info.c / ldcache.c / driver.c / utils.c</summary>

  ```diff
  -                        modeset.path = (char *)NV_MODESET_DEVICE_PATH;
  -                        modeset.id = makedev(NV_DEVICE_MAJOR, NV_MODESET_DEVICE_MINOR);
  -                        has_modeset = 1;
  +                        if ((has_modeset = find_device_node(err, root, NV_MODESET_DEVICE_PATH, &modeset)) < 0)
  +                                return (-1);
  ```
  ```diff
  +                if (!ldcache_ptr_valid(ctx, key) || !ldcache_ptr_valid(ctx, value)) {
  +                        error_setx(ctx->err, "corrupted ldcache entry: %s", ctx->path);
  +                        return (-1);
  +                }
  ```
  ```diff
  +        if (strlen(root) >= sizeof(ctx->root)) {
  +            error_setx(err, "root path too long (max %zu bytes)", sizeof(ctx->root) - 1);
  +            goto fail;
  +        }
  ```
  ```diff
  -        return (mkdir(path, perm));
  +        if (mkdir(path, perm) < 0 && errno != EEXIST)
  +                return (-1);
  +        return (0);
  ```
  </details>
  上游比较:https://github.com/NVIDIA/libnvidia-container/compare/3e428194f8616a81e16834d27365e4a663668533...ae551ac1b6996c1449d88501ca12f7b1ab23769c

### 后续发展方向 [AI]
- toolkit 连续几期都在收紧容器内 GPU 可见面:上期把 GDS 的 udev 挂载收窄到 `/run/udev/data`,本期把 hook 的 scratch tmpfs 改为只读。libnvidia-container(legacy 路径)只做防御性修补,方向仍是以 CDI hook 为主。证据只覆盖这两处 diff。

## 本期无实质改动(折叠)
<details><summary>展开 5 个仓</summary>

- NVIDIA/gpu-operator:无新提交(HEAD 仍为 8b81defb)。上期合入的 #3246 系列剩余的 driver-manager 发版和 e2e 本期没有推进。
- NVIDIA/k8s-device-plugin:e7b363ce -> 0d4fcb46,只有 `build(deps): bump golang`(deployments/container/Dockerfile 改 2 行,已用 compare 核对全部标题)。
- NVIDIA/mig-parted:186a9696 -> 264f34e5,只有 k8sio 组和 urfave/cli/v3 3.15 两个依赖 bump(go.mod/go.sum 与 vendor,已核对)。
- NVIDIA/gpu-driver-container:无新提交(HEAD 仍为 7f473201),OS/预编译矩阵没有变化。
- NVIDIA/dcgm-exporter:无新提交(HEAD 仍为 517dd340),还没有跟进 DCGM 4.8.0。

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/DCGM sha=1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54 branch=master release=— scanned=2026-12-15 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-15 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-15 -->
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=8b81defb9d7d92761c2dc55dda10c9aed7f12171 branch=main release=v26.7.3 scanned=2026-12-15 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=0d4fcb466492f3c841d5c4196bf6b2a74aa82be0 branch=main release=v0.20.2 scanned=2026-12-15 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=264f34e5d59064f6e60a2afe30c99e3900698e84 branch=main release=v0.15.2 scanned=2026-12-15 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=b03454968902153b8f0a23d8066f1eaf29b65eb8 branch=main release=v1.20.2 scanned=2026-12-15 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=8d9ef6e3d6a9174602fe2041b5257ae6089e2373 branch=main release=v0.19.2 scanned=2026-12-15 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=b5d9657080170512c9fc8a2b6db2d897e0c0a837 branch=main release=v0.5.1 scanned=2026-12-15 -->
