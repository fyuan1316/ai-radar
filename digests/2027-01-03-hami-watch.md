# HAMi diff 雷达 2027-01-03

## 摘要

- HAMi 主仓 13 个提交集中修正设备计分、独占判定和调度 Fit 边界，软切分调度向“按实际 GPU 使用去重、按 spread 反转分数”收敛。
- Ascend 910C SuperPod 的 2 卡请求被识别为单模块，且 spread 策略改为取最低拓扑分，减少 vNPU 模式与网络策略的误判。
- NVIDIA 独占判定改为显存请求优先于 100% 百分比，容器重建时保留 reservation 删除者记录，提升调度状态一致性。

## 当日重要改变

- Project-HAMi/HAMi [新能力] 设备计分对 init/app 容器复用 GPU 去重，并为 Ascend/Vastai spread 策略反转分数。证据：`pkg/device/metax/sdevice.go`、`pkg/device/metax/device.go`、`pkg/device/ascend/device.go`、`pkg/device/vastai/device.go`；提交区间 https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285
- Project-HAMi/HAMi [架构方向] 调度器把 NUMA-bind Pod 纳入按 Fit 计数，并在 reservation Pod 重建时记录旧 UID。证据：`pkg/scheduler/superpod.go`、`pkg/scheduler/scheduler.go`；提交区间 https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285

## Project-HAMi/HAMi: 20a87fae -> c7b1eccd

- 比较 https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285；最新 Release v2.11.1

### AI 总结重点(源码 diff 为据)

- `scoreExclusiveDevices` 以 GPU UUID 建立 `seen` 集合，跨 init/app 容器只计算一次独占 GPU，避免复用设备被重复计入拓扑评分。来源：https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285

  <details><summary>代码依据 pkg/device/metax/sdevice.go</summary>

  ```diff
  +	// App containers can reuse the GPUs of init containers; count each exclusive GPU once.
  +	seen := map[string]struct{}{}
  	for _, ctrDevices := range podDevices {
  		for _, device := range ctrDevices {
  			if device.Usedcores == 100 {
  +				if _, ok := seen[device.UUID]; ok {
  +					continue
  +				}
  +				seen[device.UUID] = struct{}{}
  ```
  </details>

- `MetaxDevices.ScoreNode` 将设备数量统计从容器条目长度改为 UUID 去重后的 GPU 数量，`Devices.ScoreNode` 与 `VastaiDevices.ScoreNode` 在 spread 策略下对拓扑分取负值，使调度器选择最低原始分。来源：https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285

  <details><summary>代码依据 pkg/device/metax/device.go</summary>

  ```diff
  -	sum := 0
  -	for _, dev := range podDevices {
  -		sum += len(dev)
  +	// App containers can reuse the GPUs of init containers, count each GPU once.
  +	gpus := map[string]struct{}{}
  +	for _, ctr := range podDevices {
  +		for _, d := range ctr {
  +			gpus[d.UUID] = struct{}{}
  +		}
  +	}
  +	sum := len(gpus)
  ```
  </details>

- `NvidiaGPUDevices.defaultExclusiveCoreIfNeeded` 现在先读取显存资源，只有显存未设置时 100% 百分比才触发整卡独占，显存请求优先级与 Fit 保持一致。来源：https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285

  <details><summary>代码依据 pkg/device/nvidia/device.go</summary>

  ```diff
  +	// A memory amount above 0 wins over the percentage, as in Fit.
  +	mem, memSet := resourceQuantity(ctr, corev1.ResourceName(dev.config.ResourceMemoryName))
  +	memSet = memSet && !mem.IsZero()
  -		exclusive = valid && pct == 100
  +		exclusive = valid && pct == 100 && !memSet
  ```
  </details>

- `Devices.Fit` 对 Ascend 910C SuperPod 的 `Nums==2` 请求视为一个模块，跳过“多 vNPU 不能拆分显存”的过滤分支，兼容模块级请求的 admission rounding。来源：https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285

  <details><summary>代码依据 pkg/device/ascend/device.go</summary>

  ```diff
  +	// On a SuperPod a 910C request of 2 is one module, not several vNPUs.
  +	module910C := npu.config.SuperPod && k.Type == Ascend910CType && k.Nums == 2
  -	if vnpuMode == "" && !nodeSupportHamiCore && k.Nums > 1 && k.Memreq > 0 && k.Memreq != npu.config.MemoryAllocatable {
  +	if vnpuMode == "" && !nodeSupportHamiCore && k.Nums > 1 && !module910C && k.Memreq > 0 && k.Memreq != npu.config.MemoryAllocatable {
  ```
  </details>

- `podAllocationTrySuccess` 不再重新 GET Pod，而是直接使用传入 Pod 的 annotations，降低 device-plugin 分配成功路径的 API 读取依赖。来源：https://github.com/Project-HAMi/HAMi/compare/20a87fae58301e04afe49a966ff3fcf0ddf5910f...c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285

  <details><summary>代码依据 pkg/device-plugin/nvidiadevice/nvinternal/plugin/util.go</summary>

  ```diff
  -	refreshed, err := client.GetClient().CoreV1().Pods(pod.Namespace).Get(context.Background(), pod.Name, metav1.GetOptions{})
  -	if err != nil { ... }
  -	annos := refreshed.Annotations[device.InRequestDevices[devName]]
  +	annos := pod.Annotations[device.InRequestDevices[devName]]
  ```
  </details>

### 后续发展方向 [AI]

- 设备计分和 Fit 正在统一处理容器复用、NUMA-bind 以及 backend 自有规则，后续调度结果会更依赖“实际唯一设备集合”与策略语义。证据只覆盖上述 hunk，未见新的调度 API 或 CRD 设计。
- Ascend 910C 的模块级语义已进入 Fit 特判，软 vNPU 切分边界向硬件 SuperPod 拓扑适配。证据只覆盖 `Devices.Fit` hunk，未见其他型号的同类规则。
- NVIDIA 分配成功路径减少一次 Pod API 读取，插件对本地对象状态的依赖上升。证据只覆盖 `podAllocationTrySuccess` hunk，未见并发一致性测试之外的完整调用链。

## 本期无实质改动(折叠)

- Project-HAMi/HAMi-core：无新提交
- Project-HAMi/volcano-vgpu-device-plugin：无新提交
- Project-HAMi/ascend-device-plugin：无新提交
- Project-HAMi/HAMi-WebUI：无新提交

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=Project-HAMi/HAMi sha=c7b1eccd45f6b8bab360a0f1cb8ca8bac6110285 branch=master release=v2.11.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=9066f6eab95fa1c29590dc9619cf171f5629e3c7 branch=main release=— scanned=2027-01-03 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=76d3086aea043481279493e12bd81f96a23403eb branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2027-01-03 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=ca5f93a5eda9992c89a8ea36d127e6cd151f77cf branch=main release=ascend-device-plugin-0.2.2 scanned=2027-01-03 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=ff435dccecaeb302f4a9994ffe1acded05a4d553 branch=main release=v2.0.0 scanned=2027-01-03 -->
