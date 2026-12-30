# HAMi diff 雷达 2026-12-31

## 摘要

- HAMi 调度器开始主动清理不再匹配 node label selector 的节点缓存，并在节点回归时重新发现设备，降低插件已移除但调度缓存仍可分配的风险。
- HAMi-core 本轮集中修复软隔离记账边界，覆盖 graph capture/replay、primary context、进程槽位和 CUDA loader 递归初始化，方向是让显存计费在异常生命周期下可回收且不误伤其他进程。
- HAMi-WebUI 为昇腾 HAMi-core workload 增加基于 Prometheus 的实测容器显存展示，但仅接受可唯一归因的单设备、单 allocation 样本。

## 当日重要改变

- Project-HAMi/HAMi [新能力] 调度器处理节点 label selector 脱离与回归，并重新触发设备发现。证据 `pkg/scheduler/scheduler.go`，提交 https://github.com/Project-HAMi/HAMi/commit/29f9724de326b98112af14b609c30124aab2c63c
- Project-HAMi/HAMi-core [新能力] CUDA hook 扩展 graph allocation 生命周期退款与 disabled kernel node 处理，强化软切分显存记账。证据 `src/allocator/allocator.c`，提交 https://github.com/Project-HAMi/HAMi-core/commit/baabfc210f7949ef86d77f821e257ba20b2654d6
- Project-HAMi/HAMi-WebUI [新能力] 昇腾 workload 可展示唯一归因的实测 soft-slice 容器显存。证据 `server/internal/exporter/container_telemetry.go`，提交 https://github.com/Project-HAMi/HAMi-WebUI/commit/ff435dccecaeb302f4a9994ffe1acded05a4d553

## Project-HAMi/HAMi: e375cf54 -> 29f9724d

- 比较 / 最新 Release https://github.com/Project-HAMi/HAMi/compare/e375cf547fb66e9b3325f41e45fab020e501e0c2...29f9724de326b98112af14b609c30124aab2c63c，Release v2.11.1

### AI 总结重点(源码 diff 为据)

- `Scheduler.register` 现在列出缓存节点并删除不再匹配 selector 的节点，同时调用 `forgetNodeDevices`。节点删除路径也先清理 scheduler cache，再让各 device backend 忘记该节点，节点重新匹配时可重新注册设备，避免 stale GPU capacity 继续接收 Pod。
  <details><summary>代码依据 pkg/scheduler/scheduler.go</summary>

  ```diff
  +	// A node that stops matching the selector would keep taking pods from the cache.
  +	cached, err := s.ListNodes()
  +	if err != nil {
  +		klog.ErrorS(err, "Failed to list cached nodes")
  +		return
  +	}
  +	for _, n := range rawNodes {
  +		delete(cached, n.Name)
  +	}
  +	for name := range cached {
  +		s.rmNode(name)
  +		forgetNodeDevices(name)
  +	}
  ```
  </details>

- `AWSNeuronDevices.MutateAdmission` 将 count 与 core 的显式零请求统一视为“不申请设备”，`GenerateResourceRequests` 也跳过零 core，避免模板把资源降为 0 时被错误拒绝。
  <details><summary>代码依据 pkg/device/awsneuron/device.go</summary>

  ```diff
  +	core, coreRequested := resourceQuantity(ctr, corev1.ResourceName(dev.resourceCoreName))
  +	if (countRequested || coreRequested) && count.IsZero() && core.IsZero() {
  +		return true, nil
  +	}
  ...
  -		if ok {
  +		if ok && !core.IsZero() {
  ```
  </details>

- webhook access review 使用独立的高 QPS client，`canWriteNodes` 不再与 scheduler 普通请求共用限流队列，降低 admission patch 等待被自身请求阻塞的概率。
  <details><summary>代码依据 pkg/util/client/client.go</summary>

  ```diff
  +	ReviewClient kubernetes.Interface
  ...
  +	reviewClient, err := NewClient(append(opts, WithQPS(200), WithBurst(400))...)
  +	KubeClient, ReviewClient = client.Interface, reviewClient.Interface
  ```
  </details>

### 后续发展方向 [AI]

- 调度器在向“动态节点资格”收敛，证据只覆盖 selector 脱离、设备忘记和回归测试，未见跨 scheduler 实例的一致性机制。来源 https://github.com/Project-HAMi/HAMi/commit/29f9724de326b98112af14b609c30124aab2c63c

## Project-HAMi/HAMi-core: 924ef44d -> baabfc21

- 比较 / 最新 Release https://github.com/Project-HAMi/HAMi-core/compare/924ef44d55d0459dad19d540b52580162140550d...baabfc210f7949ef86d77f821e257ba20b2654d6，Release —

### AI 总结重点(源码 diff 为据)

- 进程共享显存表的 `reattach_proc_slot_nolock` 改为检查 `init_proc_slot_nolock()` 返回值，满表时保留 live slots 并返回失败；`get_current_proc_slot` 也验证槽位仍在 active 区且属于当前 PID，减少旧版本共享区域压缩导致的错误复用。（hunk 截断,未覆盖全部）
  <details><summary>代码依据 src/multiprocess/multiprocess_memory_limit.c</summary>

  ```diff
  -static void init_proc_slot_nolock(void);
  +static int init_proc_slot_nolock(void);
  ...
  -    init_proc_slot_nolock();
  +    if (!init_proc_slot_nolock()) {
  +        LOG_WARN("The shared region is full of live slots, not registering again");
  +        return 0;
  +    }
  ```
  </details>

- allocator 新增 `memory_owner_context`，把 green context 的 graph allocation 归属转换为对应 primary context，并在 `graph_charge_entry` 保存 charged range、capture context 与 aborted 状态，为 capture 结束、复用和退款提供显式生命周期信息。（hunk 截断,未覆盖全部）
  <details><summary>代码依据 src/allocator/allocator.c</summary>

  ```diff
  +void memory_owner_context(CUcontext *ctx, cuuint64_t *id) {
  +    CUdevice dev = chunk_green_device(*ctx, *id);
  +    ...
  +    *ctx = chunk_primary_ctx[dev];
  +    *id = chunk_primary_ctx_id[dev];
  +}
  ...
  +    CUdeviceptr start, end;
  +    int aborted;
  +    CUcontext ctx;
  +    cuuint64_t ctx_id;
  ```
  </details>

- `libvgpu_dlsym_dispatch` 对 `cuGetExportTable` 直接返回 hook，并把其他 CUDA 符号加载移到可重入的 `load_driver`，同时补注册旧版 context API 和 `cuGraphNodeSetEnabled`，覆盖 CUDA 12.8 lookup 与 loader lock 场景。（hunk 截断,未覆盖全部）
  <details><summary>代码依据 src/libvgpu.c</summary>

  ```diff
  +static void load_driver(void) {
  +    static __thread int loading;
  +    if (loading || __atomic_load_n(&loaded, __ATOMIC_ACQUIRE)) return;
  +    ...
  +}
  ...
  +if (strcmp(symbol, "cuGetExportTable") == 0)
  +    return (void *)cuGetExportTable;
  +load_driver();
  ```
  </details>

### 后续发展方向 [AI]

- HAMi-core 正把软切分记账从“按调用即时累计”推进到“按 context、capture、reuse 和进程槽位生命周期结算”，证据只覆盖本次 C hook diff，未见新的隔离模型或硬件 DRA 路径。来源 https://github.com/Project-HAMi/HAMi-core/commit/baabfc210f7949ef86d77f821e257ba20b2654d6

## Project-HAMi/volcano-vgpu-device-plugin: 76d3086a -> 76d3086a

- 比较 / 最新 Release https://github.com/Project-HAMi/volcano-vgpu-device-plugin/releases/tag/volcano-vgpu-device-plugin-1.13.0

## Project-HAMi/ascend-device-plugin: 6bf14838 -> 6bf14838

- 比较 / 最新 Release https://github.com/Project-HAMi/ascend-device-plugin/releases/tag/ascend-device-plugin-0.2.2

## Project-HAMi/HAMi-WebUI: 483dbcd0 -> ff435dcc

- 比较 / 最新 Release https://github.com/Project-HAMi/HAMi-WebUI/compare/483dbcd0c5c099314c4ff786ad8b5e1b0cd37b54...ff435dccecaeb302f4a9994ffe1acded05a4d553，Release v2.0.0

### AI 总结重点(源码 diff 为据)

- `ascendContainerMemoryUsed` 新增对 Ascend HAMi-core soft allocation 的容器显存查询。它要求单 allocation、单 Ascend device、唯一 monitor UUID，并同时校验正的 limit 与同一 scrape timestamp，歧义或重启容器直接返回 unsupported/no data。
  <details><summary>代码依据 server/internal/exporter/container_telemetry.go</summary>

  ```diff
  +func (s *MetricsGenerator) ascendContainerMemoryUsed(...) (float32, error) {
  +	if device.Provider != biz.AscendGPUDevice || !device.AscendHamiCoreEnabled ||
  +		... || len(allocations) != 1 ... { return 0, errWorkloadTelemetryUnsupported }
  +	if c.StartedAt.IsZero() || c.StatusDetail == nil || c.StatusDetail.RestartCount != 0 { ... }
  +	initialized := prom.And(
  +		prom.Cmp(prom.CmpGt, limit, prom.Scalar(0)),
  +		prom.Cmp(prom.CmpEq, prom.Timestamp(used), prom.Timestamp(limit)))
  +	if len(rows) != 1 || rows[0] == nil { return 0, errNoMetricData }
  ```
  </details>

- Ascend allocation decoder 新增 `MonitorMemoryIdentity`，仅在 Pod 内总设备数为 1 且 monitor UUID 唯一时置真，并将该事实传入 exporter，形成从 allocation 解码到 telemetry 的唯一归因链。
  <details><summary>代码依据 server/internal/provider/ascend/allocation.go</summary>

  ```diff
  +MonitorMemoryIdentity bool
  ...
  +facts.MonitorMemoryIdentity = deviceCount == 1 && slotsHaveSingleMonitorUUID(templates, devices[j].UUID)
  ```
  </details>

### 后续发展方向 [AI]

- WebUI 正把昇腾软切分从“分配结果展示”扩展到“按容器的实测显存观测”，证据只覆盖单设备、非重启容器和 Prometheus 样本归因，未见 compute utilization 或多设备 workload telemetry。来源 https://github.com/Project-HAMi/HAMi-WebUI/commit/ff435dccecaeb302f4a9994ffe1acded05a4d553

## 本期无实质改动(折叠)

- Project-HAMi/volcano-vgpu-device-plugin
- Project-HAMi/ascend-device-plugin

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=29f9724de326b98112af14b609c30124aab2c63c branch=master release=v2.11.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=baabfc210f7949ef86d77f821e257ba20b2654d6 branch=main release=— scanned=2026-12-31 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=76d3086aea043481279493e12bd81f96a23403eb branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-31 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=6bf14838dfd4862154f4e2d25c60fb78c03230f4 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-31 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=ff435dccecaeb302f4a9994ffe1acded05a4d553 branch=main release=v2.0.0 scanned=2026-12-31 -->
