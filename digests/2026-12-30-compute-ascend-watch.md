# 昇腾算力栈 diff 雷达 2026-12-30

## 摘要

- mind-cluster 本期 116 个提交且 compare `truncated=true`，热点集中在 DPU DRA、npu-exporter、ascend-operator、clusterops-agent、taskd 与故障诊断。按规则仅作大区间概览，不能据此断言未展示文件的具体实现。
- openFuyao/npu-container-toolkit 将 containerd 配置注入从整文件 bind mount 改为带锁的 `conf.d` drop-in、幂等 imports 与轮询重协调，体现对升级期间配置一致性的产品化加固。
- npu-dra-plugin、equivalent-compute-unit 分别强化 DRA 设备状态并发安全、推理资源视图与 InferNex 组件编排。对我们产品的启示是，NPU 资源层正在同时向原生 DRA 和按 SLO/拓扑的推理资源抽象推进。

## 当日重要改变

- mind-cluster [架构方向] DPU DRA 设备模型、CDI/checkpoint 管理与 Volcano NPU+DPU 混合调度进入同一增量区间，另有 npu-exporter、故障诊断和 clusterops-agent 集中改动。证据为提交主题与热点目录概览，区间 `truncated=true`，未逐文件读 hunk。https://gitcode.com/Ascend/mind-cluster/compare/283acf759be4d73be3d9dfc52690babe40041918..7d2f511dfe8f7bc3db6db62ee61d38420f2c0db1
- npu-container-toolkit [新能力] 新增 `src/drop_in.rs`，把 Ascend runtime 注册迁移为 containerd drop-in 管理。https://gitcode.com/openFuyao/npu-container-toolkit/compare/0e9739adad85066e6ff5e4527f47226b03c0c117..3a668501d8dbd1d8a3378a905a8349f29d28709d
- npu-dra-plugin [并发可靠性] `updateDevices` 改为接收共享 `DeviceState` 并在状态锁内更新和发布 scheduling policy。https://gitcode.com/openFuyao/npu-dra-plugin/compare/4f20ad9bd8a6d248315d32f42fbd706c6e241713..96f6adcefd11e124fe42b7b948d4e4e66ce55a63
- equivalent-compute-unit [API/CRD变更] compare 命中 profiles 与 inferenceservicerequests CRD 文件，并补齐资源视图、推理编排和 RBAC 的测试与实现。CRD 文件本身在节选中无 patch，以下结论只引用可见源码 hunk。https://gitcode.com/openFuyao/equivalent-compute-unit/compare/5f6b90863b1b128dc6295d46361da3d1d80d37b6..e98587afeb2aeda46e79fedab973141da6d886fa

## mind-cluster: 283acf75 -> 7d2f511d

- 比较 `283acf759be4d73be3d9dfc52690babe40041918..7d2f511dfe8f7bc3db6db62ee61d38420f2c0db1`，tag `v26.3.0-beta.2`，commits=116，`truncated=true`。
- 大区间概览。提交主题显示 DPU DRA 通用设备接口、CDI 与 checkpoint 管理，NPU+DPU Volcano 混合调度阶段代码，npu-exporter 的指标与超时处理，ascend-operator 质量加固，clusterops-agent/taskd/故障诊断修复。热点目录为 `ascend-dynamic-resource-allocation/internal`、`dpu-exporter/pkg`、`ascend-operator/pkg`、`taskd/taskd`、`ascend-common/devmanager`、`npu-exporter/collector` 与 `ascend-clusterops-agent/agent-core`。
- 后续发展方向 [AI] 证据只覆盖提交聚类和热点目录，未覆盖完整 hunk。可确认的路线信号是 DRA 从 NPU 扩展到 DPU、调度与运维诊断并行收敛，不能从本次截断结果推导具体 API 兼容性。

## npu-operator: 942ffeb6 -> df463280

- 比较 `942ffeb664907df35d3f63ac579440200c0f7108..df463280fe8f4977416aecc29012cbf36404c8a2`，tag `v26.12.0-rc.1`。
- AI 总结重点
  - driver chart 显式注入 `DRIVER_VERSION=26.0.RC1`，把驱动版本从镜像/默认值变为部署参数。证据如下。

<details><summary>代码依据 charts/npu-operator/values.yaml</summary>

```diff
   env:
     - name: HOST_DRIVER_SOURCE_PATH
       value: "/tmp/driver_pkg"
+    - name: DRIVER_VERSION
+      value: "26.0.RC1"
```
</details>

  - OCI runtime DaemonSet 为注入器增加 `--poll-interval 10`，与 toolkit 的周期性配置协调配套。证据如下。

<details><summary>代码依据 assets/oci-runtime/02_daemonset.yaml</summary>

```diff
             - /mnt/tmp/config.toml
+            - --poll-interval
+            - "10"
```
</details>

- 后续发展方向 [AI] 证据覆盖 chart 和 DaemonSet 参数，显示 operator 正把驱动版本与 runtime 配置重协调显式化。未见本区间的 CRD 或调度 API hunk。

## npu-container-toolkit: 0e9739ad -> 3a668501

- 比较 `0e9739adad85066e6ff5e4527f47226b03c0c117..3a668501d8dbd1d8a3378a905a8349f29d28709d`，tag `v26.12.0-rc.1`。
- AI 总结重点
  - 新增 `DropIn`，按 containerd 配置版本选择 CRI plugin，并把注册文件写入 `conf.d/99-npu-toolkit-ascend.toml`，替代对主配置整文件 bind mount。证据如下。

<details><summary>代码依据 src/drop_in.rs 与 src/main.rs</summary>

```diff
+pub struct DropIn {
+    sysroot: PathBuf,
+    config: PathBuf,
+    path: PathBuf,
+    import: String,
+    registration: toml::Item,
+    _lock: File,
+}
+pub fn plugin_name(version: i64) -> Result<&'static str> {
+    match version {
+        2 => Ok("io.containerd.grpc.v1.cri"),
+        3 | 4 => Ok("io.containerd.cri.v1.runtime"),
+        _ => bail!("unsupported containerd config version ..."),
+    }
+}
-    mount::mount(Some(path), &dst, None::<&str>, MsFlags::MS_BIND, None::<&str>)?;
+    let prepared = fs::read_to_string(path)?;
+    let dropin = drop_in::DropIn::new(Path::new(&sysroot), &config_path, &prepared)?;
```
</details>

  - `inject` 从一次性重启改为注册信号后循环检查，新增 `--poll-interval`，并在 containerd 1.3–1.7 与 2.0–2.4 间区分 imports 语义，未知版本拒绝继续。证据如下。

<details><summary>代码依据 src/main.rs、src/runtime/containerd.rs、src/cli.rs</summary>

```diff
-const INTERVAL: Duration = Duration::from_secs(1);
+fn inject(..., poll_interval: u64) -> Result<()> {
+    ...
+    while !stop.load(Ordering::Relaxed) {
+        ...
+    }
+}
+            (Ok(1), Ok(3..=7)) => return Ok(true),
+            (Ok(2), Ok(0..=4)) => return Ok(false),
+            _ => (),
+        }
+    }
+    bail!("unsupported containerd version ...")
+#[arg(long, default_value_t = 10, ...)]
+poll_interval: u64,
```
</details>

- 后续发展方向 [AI] 证据覆盖 drop-in、锁、版本判定和轮询循环，方向是把 NPU runtime 注入做成可恢复、可重试的节点级控制面。文档说明仍不迁移已有 bind mount，旧部署迁移边界未在代码中扩大。

## npu-dra-plugin: 4f20ad9b -> 96f6adce

- 比较 `4f20ad9bd8a6d248315d32f42fbd706c6e241713..96f6adcefd11e124fe42b7b948d4e4e66ce55a63`，tag `v26.12.0-rc.1`。
- AI 总结重点
  - `updateDevices` 不再接收可变设备副本和独立 updater channel，而是通过 `DeviceState` 统一消费更新，并由 `applySoftDeviceUpdate` 在共享状态锁语义下发布 scheduling policy，针对 attributes map 共享造成的数据竞争。证据如下。

<details><summary>代码依据 Ascend-npu-dra-plugin/cmd/ascend-npu-dra-kubeletplugin/driver.go</summary>

```diff
-func updateDevices(ctx context.Context, devices resourceslice.DriverResources,
-    updater chan profiles.SoftDeviceUpdate, helper *kubeletplugin.Helper) {
+func updateDevices(ctx context.Context, state *DeviceState, helper *kubeletplugin.Helper) {
-        case update, ok := <-updater:
+        case update, ok := <-state.updater:
+            state.applySoftDeviceUpdate(ctx, update, helper)
```
</details>

- 后续发展方向 [AI] 证据覆盖状态更新函数签名和发布路径，方向是为 DRA 设备属性动态更新建立串行化状态边界。未见本区间对 DRA API schema 的修改。

## ub-network-device-plugin: b7139a93 -> c80405b9

- 比较 `b7139a93f914c5474d50cc99c21f8766cc0e71e3..c80405b98a7e0a8c81d0d4d4f70eb8685c409920`，tag `v26.12.0-rc.1`。
- `Serve` 删除旧 Unix socket 时忽略 `os.IsNotExist`，并增加缺失 socket 的回归测试，启动流程对重复/残留清理更幂等。

<details><summary>代码依据 plugin/server.go</summary>

```diff
-    if err := os.Remove(p.socket); err != nil {
+    if err := os.Remove(p.socket); err != nil && !os.IsNotExist(err) {
```
</details>

- 后续发展方向 [AI] 证据只覆盖启动清理错误处理，未见 UB 带宽或拓扑 API 变化。

## vNPU: 7c0e1faa -> f682bc50

- 比较 `7c0e1faa2b687d19fb811368613a81587f2f572c..f682bc5022912e1295f1d2fdd49395879cdba5ed`，tag `v26.12.0-rc.1`。
- README 兼容矩阵新增 Atlas 950DT/950PR，标注支持 vNPU、CANN 2.5.1+ 与 driver 9.2.0。该条来自 README patch，反映新机型纳管信号。https://gitcode.com/openFuyao/vNPU/compare/7c0e1faa2b687d19fb811368613a81587f2f572c..f682bc5022912e1295f1d2fdd49395879cdba5ed

## equivalent-compute-unit: 5f6b9086 -> e98587af

- 比较 `5f6b90863b1b128dc6295d46361da3d1d80d37b6..e98587afeb2aeda46e79fedab973141da6d886fa`，19 个提交，tag `—`。
- AI 总结重点
  - 资源视图给 `PodInfo` 增加 UID，并让 `Ascend910` 共享资源名优先使用节点已有型号标签，避免不同型号节点在库存计算中合并。证据如下。

<details><summary>代码依据 internal/resourceview/builder.go</summary>

```diff
 type PodInfo struct {
     Name           string
+    UID            types.UID
@@
-            model := deviceResourceToModel(name)
+            model := nodeDeviceModel(name, n.Labels)
@@
+func nodeDeviceModel(resourceName string, labels map[string]string) string {
+    model := deviceResourceToModel(resourceName)
+    if !strings.EqualFold(model, "Ascend910") { return model }
+    if labeled := labels[scheduling.LabelDeviceModel]; labeled != "" { return labeled }
+    if labeled := labels[scheduling.LabelAcceleratorModel]; labeled != "" { return labeled }
+    return model
+}
```
</details>

  - InferNex 可选组件默认显式关闭，只有 Profile 配置才启用，且 Helm release 优先复用已记录的 deployment release name。证据如下。

<details><summary>代码依据 internal/executor/infernex/values.go 与 helm.go</summary>

```diff
+for _, name := range []string{"inferenceGateway", "hermes-router", "cache-indexer", "eagle-eye"} {
+    disableUnlessConfigured(values, "", name)
+}
+if _, exists := componentMap["enabled"]; !exists {
+    componentMap["enabled"] = false
+}
+func releaseNameForDeployment(request *InferenceServiceRequest) string {
+    if request.Status.Deployment != nil && request.Status.Deployment.ReleaseName != "" {
+        return request.Status.Deployment.ReleaseName
+    }
+    return ReleaseName(request)
+}
```
</details>

  - solver 将 quick-queue 检查移入单候选 `evaluateCandidate`，先做容量匹配再尝试缓存，避免在全局候选入口提前命中。证据如下。

<details><summary>代码依据 internal/optimizer/template/solver.go</summary>

```diff
-    if result, ok := s.tryQuickQueue(ctx, input, profile, candidate); ok {
-        return result, true
-    }
+    if !search.options.ForceGroupView && s.CacheManager != nil {
+        if result, fit := s.quickQueueSolve(ctx, search.input, search.profile, candidate); fit {
+            return candidateMatch{result: result, fit: true}, nil
+        }
+    }
```
</details>

- 后续发展方向 [AI] 证据覆盖资源型号解析、推理组件开关、release 生命周期和 solver 顺序，方向是把 ECU 从实验框架推进到带拓扑/型号感知与可控推理组件编排的 operator。CRD 文件命中但节选无 hunk，未对字段变化作结论。

## 本期无实质改动（折叠）

- npu-driver-installer
- npu-feature-discovery
- npu-node-provision
- volcano-ext
- ub-network-bandwidth-operator

## 扫描锚点

<!-- ANCHOR repo=mind-cluster sha=7d2f511dfe8f7bc3db6db62ee61d38420f2c0db1 tag=v26.3.0-beta.2 scanned=2026-12-30 -->
<!-- ANCHOR repo=npu-operator sha=df463280fe8f4977416aecc29012cbf36404c8a2 tag=v26.12.0-rc.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=npu-container-toolkit sha=3a668501d8dbd1d8a3378a905a8349f29d28709d tag=v26.12.0-rc.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-30 -->
<!-- ANCHOR repo=vNPU sha=f682bc5022912e1295f1d2fdd49395879cdba5ed tag=v26.12.0-rc.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-30 -->
<!-- ANCHOR repo=npu-dra-plugin sha=96f6adcefd11e124fe42b7b948d4e4e66ce55a63 tag=v26.12.0-rc.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=npu-feature-discovery sha=9376965c4d48234102528de0ea9c03dc782a70c8 tag=v26.12.0-rc.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-30 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=c80405b98a7e0a8c81d0d4d4f70eb8685c409920 tag=v26.12.0-rc.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-30 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=e98587afeb2aeda46e79fedab973141da6d886fa tag=— scanned=2026-12-30 -->

## 扫描完整性核对

- `git/trees/master` 顶层目录为 `.devcontainer`、`.gitcode`、`.gitee`、`build`、`component`、`docker`、`docs`、`helm-deploy-tool`、`pre-commit`、`presmoke` 等。全量 compare 已执行，PATHPREFIX 之外未纳入正文的顶层变更可能存在。
- `contents/component?ref=master` 返回 19 个目录，与本次 PATHPREFIX 的 `component/` 清单一致，差集为空。
- `contents/presmoke/cases?ref=master` 实查能力域包括 `tidal_scheduling`、`compute_partitioning`、`container_snapshot`、`inference_fault_rescheduling`、`fault_detection`、`resource_monitoring` 等。本期未将 presmoke 纳入 diff PATHPREFIX，避免测试 churn 挤占代码 patch。
