# HAMi diff 雷达 2026-12-09

## 摘要

- **HAMi 的 GPU 配额现在也认 `requests.` 前缀(#3651)**。之前 `managedQuotaName` 只解析 `limits.<资源名>` 形式的 ResourceQuota 键,写成 `requests.nvidia.com/gpumem` 的配额会被 HAMi 静默忽略,命名空间实际不受限。现在两种前缀都会生效;同一个 ResourceQuota 同时写了两种时,`managedLimits` 取较小的值。scoped 配额(按优先级等 scope 匹配)、MLU 显存 factor 换算、gpucores 配额也都走同一路径。
- 其余 4 个仓(HAMi-core、volcano-vgpu、ascend-device-plugin、WebUI)都没有新提交。HAMi 另有 4 个 Go 依赖 bump(go-nvml 0.13.5-0、otel 1.48.0 等),不涉及行为改动。
- 跟踪项没有进展:`docker/Dockerfile` 本期未改,Vulkan layer 仍未打包进镜像;HAMi 本期 diff 中没有任何读取 `hami.io/superpodid` / `hami.io/rackid` 的代码(12-08 期的推断仍未验证)。

## 当日重要改变

无。#3651 是配额语义修复,不在信号表里:没有 deprecate/remove,也没有命中 API/CRD/proposal 路径,没有新增 package。Release 仍是 HAMi v2.11.1、volcano-vgpu 1.13.0、ascend-device-plugin 0.2.2、WebUI v1.3.0,没有跨档。

## Project-HAMi/HAMi: 011d8688 -> 57bccfc9

- 比较: https://github.com/Project-HAMi/HAMi/compare/011d8688c7309c0a8cf98b711db5ebf1166c1081...57bccfc9380f49f4cdea4bb7240e4e73333f1fd6 | ahead=5 | files=5 | Release: v2.11.1(未变)
- 实质提交:#3651 https://github.com/Project-HAMi/HAMi/commit/57bccfc9380f49f4cdea4bb7240e4e73333f1fd6
- 被 helper 过滤的 4 个 bump(已用 compare API 核对全量标题,确实只改 go.mod/go.sum):#3653 otel 1.47.0→1.48.0、#3654 go-nvml 0.13.4-1→0.13.5-0、#3655 ginkgo 2.34.0→2.35.0、#3656 go-safecast 2.1.0→2.1.1。本期没有 libvgpu 子模块 bump。

### AI 总结重点(源码 diff 为据)

- **`managedQuotaName` 从只认 `limits.` 改为 `limits.` 和 `requests.` 都认。** 旧逻辑遇到不以 `limits.` 开头的键直接返回 `false`,所以 `requests.nvidia.com/gpumem`、`requests.nvidia.com/gpucores` 这类键不会进入 HAMi 的 `QuotaManager`,调度时 `FitQuotaForPod` 也不会按它们拦截。新逻辑先尝试 `CutPrefix("limits.")`,失败再尝试 `CutPrefix("requests.")`。剥掉前缀后的资源名仍要过 `IsManagedQuota`,所以非 HAMi 管理的资源(测试里的 `requests.example.com/unknown`)和其他前缀(`other.nvidia.com/gpumem`)依然被忽略。
  <details><summary>代码依据 pkg/device/quota.go</summary>

  ```diff
   func managedQuotaName(idx corev1.ResourceName) (string, bool) {
  -	if !strings.HasPrefix(idx.String(), "limits.") {
  -		return "", false
  +	dn, ok := strings.CutPrefix(idx.String(), "limits.")
  +	if !ok {
  +		dn, ok = strings.CutPrefix(idx.String(), "requests.")
  +		if !ok {
  +			return "", false
  +		}
   	}
  -	dn := strings.TrimPrefix(idx.String(), "limits.")
   	if !IsManagedQuota(dn) {
  ```
  </details>

- **同一个 ResourceQuota 里两种前缀映射到同一资源时,`managedLimits` 取较小的值。** 两个键剥掉前缀后是同一个 `dn`。旧代码直接 `limits[dn] = scaled`,结果取决于 Go map 的遍历顺序,哪个后到哪个生效,不确定。新代码只在"未设置"或"新值更小"时才覆盖。跨多个 ResourceQuota 对象时,HEAD 上的 `recalcLimitLocked` 本来就对各对象的 limit 取最小值(该函数本期未改,读的是 HEAD 源码),所以现在对象内、对象间都是"取最严"。测试 `TestRequestsAndLimitsQuotaKeysUseStricterLimit` 覆盖了 100/50、50/100、0/100 三组。
  <details><summary>代码依据 pkg/device/quota.go</summary>

  ```diff
  @@ -383,7 +383,9 @@ func managedLimits(quota *corev1.ResourceQuota, logOverflow bool) map[string]int
  -			limits[dn] = scaled
  +			if previous, found := limits[dn]; !found || scaled < previous {
  +				limits[dn] = scaled
  +			}
  ```
  </details>

- **`requests.` 配额复用现有的 scope、显存 factor、生命周期路径,和 `limits.` 配额行为一致**(依据是新增测试,不是实现改动)。具体覆盖四点:
  - scoped 配额只约束匹配 scope 的 Pod,并计入已有 Pod 的用量;
  - MLU `requests.cambricon.com/mlu.smlu.vmemory: 2` 按 memory factor 换算成 512;
  - `requests.nvidia.com/gpucore` 同样生效;
  - Update/Delete 一个 `requests.` 配额后,同命名空间里的 `limits.` 配额不受影响。

  NVIDIA 侧测试验证:整卡请求(`nvidia.com/gpu: 1` 未写 gpumem,按 100% × 8192MiB 计)在 `requests.nvidia.com/gpumem: 1024` 下,`Fit` 返回不通过。
  <details><summary>代码依据 pkg/device/quota_requests_prefix_test.go、pkg/device/nvidia/quota_requests_prefix_test.go(节选)</summary>

  ```diff
  +	quota := scopedMemQuota("scoped", "100", nil, priorityIn("high"))
  +	delete(quota.Spec.Hard, "limits."+scopeTestMem)
  +	quota.Spec.Hard["requests."+scopeTestMem] = resource.MustParse("100")
  +	q.AddQuota(quota)
  +	if q.FitQuotaForPod(high, 61, 0, "NVIDIA") {
  +		t.Error("existing matching pod usage must count against scoped requests quota")
  ...
  +			"requests.cambricon.com/mlu.smlu.vmemory": resource.MustParse("2"),
  +			"requests.nvidia.com/gpucore":             resource.MustParse("20"),
  +			"requests.example.com/unknown":            resource.MustParse("1"),
  +			"other.nvidia.com/gpumem":                 resource.MustParse("1"),
  ...
  +	if q.FitQuotaForPod(pod, 513, 0, "MLU") || !q.FitQuotaForPod(pod, 512, 0, "MLU") {
  +		t.Error("requests-prefixed memory must retain the backend memory factor")
  ...
  +	for _, prefix := range []string{"requests.", "limits."} {
  ...
  +		fit, alloc, reason := nv.Fit(devs, req, pod, &device.NodeInfo{}, &device.PodDevices{})
  +		if fit {
  +			t.Fatalf("%s quota must reject full GPU allocation", prefix)
  ```
  </details>

### 后续发展方向 [AI]

- **HAMi 的配额模型在向原生 ResourceQuota 的写法对齐。** 11-28 期新增 scoped 配额(`quota_scope.go`),12-06 期把配额检查统一到 `FitQuotaForPod`,本期又放开 `requests.` 前缀。方向是:用户按 K8s 原生习惯写的 ResourceQuota,HAMi 应当都能识别并执行。对我们产品的启示:多租户 GPU 显存/算力配额如果依赖 HAMi,之前用 `requests.` 前缀写的配额在升级前其实没有生效,升级后可能突然开始拦截 Pod,需要提前盘点现有命名空间的配额。证据边界:只看了 `quota.go` 的 diff 和新增测试,没有展开 PR 讨论,也没有核对 v2.11.x release 分支是否会回合这个修复。
- **语义上仍是"取最严"而不是"requests/limits 分开记账"。** HAMi 只有一份 `Used`,两种前缀合并成同一个 limit。HAMi 的 vGPU 资源本身也没有区分 request 和 limit,所以短期内不会出现原生 K8s 那种 request/limit 双轨配额。证据只覆盖 `managedLimits`/`recalcLimitLocked`,没有看到用量记账侧有任何拆分。

## 本期无实质改动

- Project-HAMi/HAMi-core:f0288c05,无新提交
- Project-HAMi/volcano-vgpu-device-plugin:c0032095,无新提交
- Project-HAMi/ascend-device-plugin:11b04448,无新提交
- Project-HAMi/HAMi-WebUI:34a46049,无新提交

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=34a460494f6ccc4c5f19dc54595a4cccefcb0f39 branch=main release=v1.3.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=Project-HAMi/HAMi sha=57bccfc9380f49f4cdea4bb7240e4e73333f1fd6 branch=master release=v2.11.1 scanned=2026-12-09 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-09 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f0288c05339a5bbd568e534141688978a2b45c4f branch=main release=— scanned=2026-12-09 -->
