# HAMi diff 雷达 2027-01-01

## 摘要

- HAMi-core 集中修复软切分内核的异步池回收、CUDA Graph 记账、Vulkan 导出句柄回收和进程槽位复用，方向是降低误报 OOM 与跨进程残留计费。
- HAMi 主仓修复 anchored superpod 预留统计、节点锁释放重试和 MIG DCGM 空值过滤，提升调度状态一致性与监控鲁棒性。
- Ascend 插件适配 Volcano 紧凑分配编码，按实际申请 Ascend 资源把设备映射回正确容器。

## 当日重要改变

- HAMi-core [新能力] 引入异步池失败后的主动回收重试，并新增 Vulkan 关闭导出 fd 的后台回收线程，改善软隔离配额在无后续内存调用时的释放。证据见 `src/allocator/allocator.c`、`src/vulkan/hooks_alloc.c`，https://github.com/Project-HAMi/HAMi-core/compare/baabfc210f7949ef86d77f821e257ba20b2654d6...9066f6eab95fa1c29590dc9619cf171f5629e3c7
- HAMi-core [新能力] 以 PID 启动时间和 time namespace 校验识别容器重启后的 PID 复用，避免旧进程槽位继续计费。证据见 `src/multiprocess/multiprocess_memory_limit.c`、`src/include/process_utils.h`，https://github.com/Project-HAMi/HAMi-core/compare/baabfc210f7949ef86d77f821e257ba20b2654d6...9066f6eab95fa1c29590dc9619cf171f5629e3c7
- HAMi [新能力] anchored superpod 预留统计改为直接保存 Pod 对象并检查 PodManager 中的已分配实例，覆盖 terminating pod 仍持有 GPU 的场景。证据见 `pkg/scheduler/superpod.go`，https://github.com/Project-HAMi/HAMi/compare/29f9724de326b98112af14b609c30124aab2c63c...a7fbd6d6f93dc836c26b7ee1bf70d1977e63b53f
- Ascend device plugin [新能力] 新增 `ResourceMemoryName()`，并在 Volcano 紧凑槽位场景按带 Ascend 数量或配置内存资源的普通容器重建容器名映射。证据见 `internal/server/allocate.go`、`internal/manager/manager.go`，https://github.com/Project-HAMi/ascend-device-plugin/compare/6bf14838dfd4862154f4e2d25c60fb78c03230f4...ca5f93a5eda9992c89a8ea36d127e6cd151f77cf

## Project-HAMi/HAMi: 29f9724d -> a7fbd6d6

- 比较 / 最新 Release：29f9724de326b98112af14b609c30124aab2c63c -> a7fbd6d6f93dc836c26b7ee1bf70d1977e63b53f，Release v2.11.1。https://github.com/Project-HAMi/HAMi/compare/29f9724de326b98112af14b609c30124aab2c63c...a7fbd6d6f93dc836c26b7ee1bf70d1977e63b53f

### AI 总结重点(源码 diff 为据)

- `collectAnchoredTaskReservations` 将 `accountedPodsByTask` 从 `map[string]struct{}` 改为 `map[string]*corev1.Pod`，后续直接把保存的 Pod 传给 `podManager.GetPod` 和 `superpodAdmittedTotal`。这使 terminating pod 在仍由 PodManager 持有 GPU 时继续参与预留判断。

<details><summary>代码依据 pkg/scheduler/superpod.go</summary>

```diff
- accountedPodsByTask := make(map[superpodTaskKey]map[string]struct{})
+ accountedPodsByTask := make(map[superpodTaskKey]map[string]*corev1.Pod)
- accountedPodsByTask[key][podKey] = struct{}{}
+ accountedPodsByTask[key][podKey] = podInfo.Pod
- for podKey := range accountedPodsByTask[key] {
-   if _, allocated := s.podManager.GetPod(taskPods[key][podKey]); !allocated {
+ for _, pod := range accountedPodsByTask[key] {
+   if _, allocated := s.podManager.GetPod(pod); !allocated {
```
</details>

- `releaseNodeLockLocked` 用 `retry.OnError` 重试节点读取，只有 NotFound 不重试，避免一次 API server 读取失败让节点永久保留锁。证据来自 `pkg/util/nodelock/nodelock.go` 的节点 Get hunk。https://github.com/Project-HAMi/HAMi/compare/29f9724de326b98112af14b609c30124aab2c63c...a7fbd6d6f93dc836c26b7ee1bf70d1977e63b53f

<details><summary>代码依据 pkg/util/nodelock/nodelock.go</summary>

```diff
- node, err := client.GetClient().CoreV1().Nodes().Get(ctx, nodeName, metav1.GetOptions{})
+ var node *corev1.Node
+ err := retry.OnError(DefaultStrategy, func(err error) bool {
+   return !apierrors.IsNotFound(err)
+ }, func() (err error) {
+   node, err = client.GetClient().CoreV1().Nodes().Get(ctx, nodeName, metav1.GetOptions{})
+   return err
+ })
```
</details>

- `GpuInstanceSmUtil` 先过滤 NaN、Inf 和 `DCGM_FT_FP64_BLANK`，再进行百分比换算，避免 MIG SM 利用率被 DCGM 空值污染。https://github.com/Project-HAMi/HAMi/compare/29f9724de326b98112af14b609c30124aab2c63c...a7fbd6d6f93dc836c26b7ee1bf70d1977e63b53f

### 后续发展方向 [AI]

- 调度侧证据指向“保留仍持有设备的 terminating pod”与更可重试的控制面读操作。证据只覆盖 superpod 预留和 node lock 代码，未见更大范围调度策略调整。

## Project-HAMi/HAMi-core: baabfc21 -> 9066f6ea

- 比较 / 最新 Release：baabfc210f7949ef86d77f821e257ba20b2654d6 -> 9066f6eab95fa1c29590dc9619cf171f5629e3c7，Release —。https://github.com/Project-HAMi/HAMi-core/compare/baabfc210f7949ef86d77f821e257ba20b2654d6...9066f6eab95fa1c29590dc9619cf171f5629e3c7

### AI 总结重点(源码 diff 为据)

- `oom_check`、`reserve_device_memory_try` 和 `reserve_typed_memory` 在原有回收失败后调用 `async_pool_reclaim(dev)` 并重试，且把 OOM 日志从底层检查路径移除，减少异步池尚未归还时的假性拒绝与重复日志。

<details><summary>代码依据 src/allocator/allocator.c</summary>

```diff
+ static int async_pool_reclaim(int dev);
- LOG_ERROR("Device %d OOM %lu / %lu", d, new_allocated, limit);
  int ret = oom_check_impl(dev, addon, 0);
+ if (ret && async_pool_reclaim(dev)) {
+     ret = oom_check_impl(dev, addon, 0);
+ }
```
</details>

- `slot_proc_state` 在 `proc_alive` 仍显示存活时比较共享槽位记录的 PID 启动时间与当前 `/proc/<pid>/stat` 启动时间，并检查 time namespace，识别同 Pod 容器重启后的 PID 复用。证据来自 `src/multiprocess/multiprocess_memory_limit.c` 与 `src/include/process_utils.h`。hunk 截断，未覆盖全部调用点。

<details><summary>代码依据 src/multiprocess/multiprocess_memory_limit.c</summary>

```diff
+ static int slot_proc_state(shrreg_proc_slot_t *slot, int32_t pid) {
+     int state = proc_alive(pid);
+     ...
+     start = atomic_load_explicit(&slot->start_time, memory_order_relaxed);
+     now = proc_start_time(pid);
+     ...
+     return now == start ? PROC_STATE_ALIVE : PROC_STATE_NONALIVE;
+ }
```
</details>

- `cuGraphInstantiate` 抽出共享的 `instantiate_graph`，并新增 `cuGraphInstantiate_v2` hook，图实例化统一进入 `module_graph_enter_whole_load`。这扩展了 CUDA Graph 记账覆盖面。hunk 截断，未覆盖全部导出注册逻辑。

<details><summary>代码依据 src/cuda/graph.c</summary>

```diff
+ static CUresult instantiate_graph(cuda_sym_t instantiate, ...)
+     module_graph_enter_whole_load();
+ CUresult cuGraphInstantiate_v2(...) {
+     return instantiate_graph((cuda_sym_t)CUDA_FIND_ENTRY(cuda_library_entry, cuGraphInstantiate_v2), ...);
+ }
```
</details>

- `conditional_forget` 改为遍历全部 conditional body，并在解链后对队列中的 body 调用 `graph_release`，使条件图中的 memory node 计费随 body 释放。证据来自 `src/cuda/graph.c`。

<details><summary>代码依据 src/cuda/graph.c</summary>

```diff
- while (len > 0) {
-     CUgraph body = queue[--len];
+ for (size_t i = 0; i < len; i++) {
+     CUgraph body = queue[i];
  ...
+ for (size_t i = 0; i < len; i++) graph_release(queue[i]);
```
</details>

### 后续发展方向 [AI]

- 软切分内核正把“配额拒绝前的回收”和“跨进程计费身份校验”做成更主动的运行时机制。证据只覆盖本次 `src/allocator`、`src/multiprocess`、`src/cuda`、`src/vulkan` hunk，未逐 PR 展开，也未见 DRA 原生路径变化。

## Project-HAMi/volcano-vgpu-device-plugin: 76d3086a -> 76d3086a

- 比较 / 最新 Release：76d3086aea043481279493e12bd81f96a23403eb，Release volcano-vgpu-device-plugin-1.13.0。https://github.com/Project-HAMi/volcano-vgpu-device-plugin/releases/tag/volcano-vgpu-device-plugin-1.13.0
- 本期无实质改动（仅锚点更新）

## Project-HAMi/ascend-device-plugin: 6bf14838 -> ca5f93a5

- 比较 / 最新 Release：6bf14838dfd4862154f4e2d25c60fb78c03230f4 -> ca5f93a5eda9992c89a8ea36d127e6cd151f77cf，Release ascend-device-plugin-0.2.2。https://github.com/Project-HAMi/ascend-device-plugin/compare/6bf14838dfd4862154f4e2d25c60fb78c03230f4...ca5f93a5eda9992c89a8ea36d127e6cd151f77cf

### AI 总结重点(源码 diff 为据)

- `compactContainerNames` 读取 `hami.io/<resource>-devices-allocated`，仅为带配置 Ascend 数量或 `ResourceMemoryName()` 的普通容器建立紧凑名称列表，`popNextContainerDevices` 按槽位消费并保持原始空位语义，修复 Volcano 只编码设备申请容器时的错配。

<details><summary>代码依据 internal/server/allocate.go</summary>

```diff
+ func (ps *PluginServer) compactContainerNames(pod *v1.Pod) []string {
+     allocated := pod.Annotations["hami.io/"+ps.commonWord+"-devices-allocated"]
+     ...
+     if count || memory {
+         names = append(names, c.Name)
+     }
+ }
- if i < initCount {
+ if names := ps.compactContainerNames(pod); names != nil {
+     ctrName = names[i]
+ } else if i < initCount {
```
</details>

### 后续发展方向 [AI]

- Ascend 集成侧继续围绕 Volcano 的分配编码与 vNPU 资源字段对齐。证据只覆盖容器映射和 manager 接口，未见调度器策略或 CRD 变化。

## Project-HAMi/HAMi-WebUI: ff435dcc -> ff435dcc

- 比较 / 最新 Release：ff435dccecaeb302f4a9994ffe1acded05a4d553，Release v2.0.0。https://github.com/Project-HAMi/HAMi-WebUI/releases/tag/v2.0.0
- 本期无实质改动（仅锚点更新）

## 本期无实质改动(折叠)

- Project-HAMi/volcano-vgpu-device-plugin
- Project-HAMi/HAMi-WebUI

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=Project-HAMi/HAMi sha=a7fbd6d6f93dc836c26b7ee1bf70d1977e63b53f branch=master release=v2.11.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=9066f6eab95fa1c29590dc9619cf171f5629e3c7 branch=main release=— scanned=2027-01-01 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=76d3086aea043481279493e12bd81f96a23403eb branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2027-01-01 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=ca5f93a5eda9992c89a8ea36d127e6cd151f77cf branch=main release=ascend-device-plugin-0.2.2 scanned=2027-01-01 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=ff435dccecaeb302f4a9994ffe1acded05a4d553 branch=main release=v2.0.0 scanned=2027-01-01 -->
