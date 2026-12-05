# HAMi diff 雷达 2026-12-06

## 摘要

- **HAMi 清理一批导出 Go 符号(#3627/#3629/#3630),命中 [弃用/移除] 信号,运行时行为不变**。删除的有:`QuotaManager.FitQuota`(只查不带 scope 的 namespace quota),配额检查现在只剩 `FitQuotaForPod` 一个入口,它会同时检查带 scope 的 ResourceQuota;`EncodeContainerDeviceType`;`PlatternMIG` 和 `ExtractMigTemplatesFromUUID`(旧 MIG 模板索引 UUID 编码,之前已标 Deprecated);`util.AllContainersCreated`;`device.PodUseDeviceStat` 类型。Project-HAMi org 内没有找到对这些符号的外部调用:volcano-vgpu 有一份签名不同的同名函数,ascend-device-plugin 钉在 2026-07 的 HAMi 伪版本上。会受影响的是直接 import `pkg/device` 的第三方 fork。
- **HAMi master 的 libvgpu 推进到 HAMi-core HEAD `f0288c0`(#3628),但镜像里仍只拷 `libvgpu.so`**。这次推进把 12-05 那批 HAMi-core 改动带进了 HAMi 主线构建:Vulkan `vkAllocateMemory` 强制记账(#466/#469/#472)和 CUDA array 预占记账(#373)。不过 `docker/Dockerfile` 仍然只有 `COPY ... libvgpu.so`,没有打包 `libvgpu_vk.so` 和 implicit layer 清单。所以真正会进用户镜像的只有 CUDA array 记账;Vulkan 软切分仍停在 HAMi-core 仓。Release 仍是 v2.11.1,两者都还没进正式版本。
- HAMi-WebUI 只有一个前端修复(About 面板厂商标签溢出时补左右滚动箭头,#398)。HAMi-core、volcano-vgpu、ascend-device-plugin 无新提交。

## 当日重要改变

- Project-HAMi/HAMi [弃用/移除] 删除导出符号 `QuotaManager.FitQuota`、`EncodeContainerDeviceType`、`PlatternMIG`、`ExtractMigTemplatesFromUUID`、`util.AllContainersCreated`,以及类型 `PodUseDeviceStat`;配额检查统一走 `FitQuotaForPod`。证据:`pkg/device/quota.go`、`pkg/device/devices.go`、`pkg/util/util.go`、`pkg/device/pods.go` — https://github.com/Project-HAMi/HAMi/pull/3627 https://github.com/Project-HAMi/HAMi/pull/3629 https://github.com/Project-HAMi/HAMi/pull/3630

其余信号表未命中:API/CRD 路径 5 个仓均 0 命中,也没有 proposal/design 文档改动;Release 与上期相同(HAMi v2.11.1、volcano-vgpu 1.13.0、ascend-device-plugin 0.2.2、WebUI v1.3.0),没有跨档。libvgpu 推进没有算作 [新能力],原因是 Dockerfile 里还没有出现 `libvgpu_vk`/`implicit_layer`,判据见下文。

## Project-HAMi/HAMi: 274d7801 -> d54c2e3c

- 比较: https://github.com/Project-HAMi/HAMi/compare/274d780145507473005dea9c12fc9cb89e75d9f4...d54c2e3c7789c3c087303488067676639b23e569 | ahead=4 | files=13 | Release: v2.11.1(未变)
- 提交:#3627 https://github.com/Project-HAMi/HAMi/commit/145e476a5f22f917ad8610062ce3869ca15c1935 、#3629 https://github.com/Project-HAMi/HAMi/commit/3611d764b631d59554652e807dfb4979cf16ff8d 、#3630 https://github.com/Project-HAMi/HAMi/commit/d54c2e3c7789c3c087303488067676639b23e569 ;另有一个被 helper 过滤掉的 `build(deps): bump libvgpu from 82c7d44 to f0288c0`(#3628)https://github.com/Project-HAMi/HAMi/commit/86c6d1ab6168053b68267b59caf455a01d7fc3d9
- 注:三个非测试源文件的删除 hunk 在 helper 节选里是完整的(devices.go -47、scheduler.go -39、quota.go -16,行数都对得上);`*_test.go` 被截断,但只是在删除对应的测试。

### AI 总结重点(源码 diff 为据)

- **配额检查只剩 `FitQuotaForPod` 一个入口(#3627)**。旧的 `FitQuota(ns, memreq, coresreq, deviceName)` 只按 namespace 去查不带 scope 的 quota,所以 Pod 一旦匹配上带 `scopeSelector` 的 ResourceQuota,这条路径就漏查了。删掉这个函数后,外部调用方再也没法用"只查 namespace"的方式检查配额。scheduler.go 和 quota.go 注释里讲"limit=0 被当成不限额、DelQuota+AddQuota 中间有空窗"的地方,也相应把主语改成了 `FitQuotaForPod`/`fitQuotaLocked`。
  <details><summary>代码依据 pkg/device/quota.go</summary>

  ```diff
  -// FitQuota checks a request against the quotas without scopes of the
  -// namespace. Use FitQuotaForPod when the pod is known, so that the quotas
  -// with scopes that match it are checked too.
  -func (q *QuotaManager) FitQuota(ns string, memreq int64, coresreq int64, deviceName string) bool {
  -	devs, ok := GetDevices()[deviceName]
  -	if !ok {
  -		return true
  -	}
  -	resourceNames := devs.GetResourceNames()
  -	q.mutex.RLock()
  -	defer q.mutex.RUnlock()
  -	return q.fitQuotaLocked(ns, resourceNames.ResourceMemoryName, resourceNames.ResourceCoreName, memreq, coresreq)
  -}
  -
   // FitQuotaForPod checks a request of pod against the quotas without scopes of
   // its namespace and against the quotas with scopes that match the pod.
   func (q *QuotaManager) FitQuotaForPod(pod *corev1.Pod, memreq int64, coresreq int64, deviceName string) bool {
  ```
  </details>

- **旧 MIG 模板索引编码的代码被删除(#3630)**。`ExtractMigTemplatesFromUUID` 原来从 `GPU-xxx[7-9]` 这种 UUID 后缀里解析出模板号和槽位号;`PlatternMIG` 原来按模板展开 `MigInUse.UsageList`。两者在 patch 里都已标 `Deprecated`,注释写明动态 MIG 改从 `MigProfiles` 构造候选,新分配也不再往 UUID 里编码模板/槽位。现在两段代码一起删掉,意味着 HAMi 主仓**已经不再解析**旧格式的 MIG 分配 UUID。同一提交还删了按设备类型过滤编码的 `EncodeContainerDeviceType`。
  <details><summary>代码依据 pkg/device/devices.go</summary>

  ```diff
  -// Deprecated: dynamic NVIDIA MIG constructs candidates from MigProfiles.
  -func PlatternMIG(n *MigInUse, templates []Geometry, templateIdx int) {
  ...
  -// Deprecated: new MIG allocations never encode template/slot indexes in UUIDs.
  -func ExtractMigTemplatesFromUUID(uuid string) (int, int, error) {
  -	left := strings.Index(uuid, "[")
  -	right := strings.Index(uuid, "]")
  ...
  -func EncodeContainerDeviceType(cd ContainerDevices, t string) string {
  ```
  </details>

- **调度器里没有调用方的统计函数被删除(#3629)**。删掉了 `Scheduler.getPodUsage`(按节点统计 Succeeded Pod 里 `bind-phase=success` 的数量,返回 `map[string]PodUseDeviceStat`)、`nodeNamesLen`、`util.AllContainersCreated`(判断 `len(ContainerStatuses) >= len(Spec.Containers)`),以及结果类型 `device.PodUseDeviceStat{TotalPod, UseDevicePod}`。提交说明称这些符号除各自的测试外没有调用方,所以调度行为不变。
  <details><summary>代码依据 pkg/scheduler/scheduler.go、pkg/device/pods.go、pkg/util/util.go</summary>

  ```diff
  -func (s *Scheduler) getPodUsage() (map[string]device.PodUseDeviceStat, error) {
  -	podUsageStat := make(map[string]device.PodUseDeviceStat)
  -	pods, err := s.podLister.List(labels.NewSelector())
  ...
  -// PodUseDeviceStat counts pod use device info.
  -type PodUseDeviceStat struct {
  -	TotalPod     int // Count of all running pods on the current node
  -	UseDevicePod int // Count of running pods that use devices
  -}
  ...
  -func AllContainersCreated(pod *corev1.Pod) bool {
  -	if pod == nil {
  -		return false
  -	}
  -	return len(pod.Status.ContainerStatuses) >= len(pod.Spec.Containers)
  -}
  ```
  </details>

- **libvgpu 子模块从 `82c7d44` 推进到 `f0288c05`(#3628,被 helper 当 Bump 过滤,这里补报)**。把两个 sha 放到 HAMi-core 的 compare 里映射,对应的是上期 digest 已经展开过的 #466(导出 `hami_core_reserve/release`)、#469(导出 fd 用 epoll 计数持有者)、#472(`vkCreateInstance` 分配失败时拒绝启动)以及 #373(CUDA array 预占记账)。**落地边界**:读 HEAD 上的 `docker/Dockerfile`,唯一的产物拷贝行仍然是 `libvgpu.so`;在 HAMi 仓代码搜索 `HAMI_VULKAN_ENABLE` 是 0 命中。所以主线镜像只会带上 CUDA 侧的 array 记账,Vulkan layer 不会生效。
  <details><summary>代码依据 libvgpu、docker/Dockerfile(HEAD 读取)</summary>

  ```diff
  -Subproject commit 82c7d44aaf4bc7a0eee08167c77796fcbf227c6c
  +Subproject commit f0288c05339a5bbd568e534141688978a2b45c4f
  ```
  ```
  85:COPY --from=nvbuild /libvgpu/build/libvgpu.so /k8s-vgpu/lib/nvidia/libvgpu.so."$VERSION"
  ```
  </details>
  HAMi-core 映射:https://github.com/Project-HAMi/HAMi-core/compare/82c7d44aaf4bc7a0eee08167c77796fcbf227c6c...f0288c05339a5bbd568e534141688978a2b45c4f

### 后续发展方向 [AI]

- **调度器 `pkg/device` 正在收拢公共面**。连续三个 PR 都出自同一作者,只删不加,删的又集中在配额检查(`FitQuota`)和旧 MIG 编码两块,看起来是在给 v2.12 做 API 瘦身。配额方面,统一到 `FitQuotaForPod` 之后,scope 感知变成了唯一语义,和 12-05 #3523 按 Pod 粒度释放预占的方向一致。证据边界:只看了 diff 和提交说明,没有核对 HAMi 内部所有 `FitQuotaForPod` 调用点(代码搜索索引滞后,还显示 nvidia/amd/ascend 的 `device.go` 命中 `FitQuota`,大概率是 `FitQuotaForPod` 的子串匹配)。
- **Vulkan 软切分从内核到镜像还差最后一步**。HAMi-core 的记账闭环已经由 HAMi master 子模块引用了,剩下的是 Dockerfile 打包 `libvgpu_vk.so`/implicit layer,以及 chart 注入 `HAMI_VULKAN_ENABLE`。证据只覆盖 Dockerfile 和代码搜索,没有看 chart 与 device-plugin 的挂载逻辑。
- 这是纯 HAMi 软切分(CUDA/Vulkan hook)路径上的变化,不涉及 DRA 原生路径。

## Project-HAMi/HAMi-WebUI: d7bb090c -> 0ea6ed59

- 比较: https://github.com/Project-HAMi/HAMi-WebUI/compare/d7bb090cbbab7b4412145ec1ca808283096daad8...0ea6ed599d6f3713e97ad01bad917f46799597df | ahead=1 | files=4 | Release: v1.3.0(未变)
- 提交:#398 https://github.com/Project-HAMi/HAMi-WebUI/commit/0ea6ed599d6f3713e97ad01bad917f46799597df

### AI 总结重点(源码 diff 为据)

- **About 面板的厂商标签在横向溢出时补上左右滚动按钮**。`EnvironmentSources.vue` 在 `role="tablist"` 外面套了一层 `source-tabs-bar`,两侧各加一个 `v-if="hasOverflow"` 的导航按钮,通过 `canScrollPrev/canScrollNext` 控制是否禁用,点击时调用 `scrollTabs(±1)`;tablist 的 `@scroll` 绑定 `syncScrollBounds` 同步边界状态。标签点击从直接赋值改为 `selectTab(tab, $event)`。中英文案新增 `scrollPrev/scrollNext` 两个键。改动只在前端,`server/**` 没有变化(hunk 截断,脚本部分未覆盖全部)。
  <details><summary>代码依据 packages/web/src/components/EnvironmentSources.vue</summary>

  ```diff
  +    <div ref="tabsBar" class="source-tabs-bar">
         <button
  -        v-for="tab in tabs"
  ...
  +        v-if="hasOverflow"
  +        ref="prevBtn"
  +        :disabled="!canScrollPrev"
  +        :aria-label="t('about.sources.scrollPrev')"
  +        @click="scrollTabs(-1)"
  ...
  +        @scroll="syncScrollBounds"
  ...
  -        @click="selected = tab"
  +          @click="selectTab(tab, $event)"
  ```
  </details>

### 后续发展方向 [AI]

- 厂商标签多到需要横向滚动(Ascend/MetaX/Hygon/Cambricon 等),说明 WebUI 的多厂商资源视图仍在扩容。本期只是可用性修复,没有 API 或 exporter 层面的信号。

## 本期无实质改动

- Project-HAMi/HAMi-core:f0288c05,无新提交
- Project-HAMi/volcano-vgpu-device-plugin:c0032095,无新提交
- Project-HAMi/ascend-device-plugin:9325759b,无新提交

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=d54c2e3c7789c3c087303488067676639b23e569 branch=master release=v2.11.1 scanned=2026-12-06 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f0288c05339a5bbd568e534141688978a2b45c4f branch=main release=— scanned=2026-12-06 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-06 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=0ea6ed599d6f3713e97ad01bad917f46799597df branch=main release=v1.3.0 scanned=2026-12-06 -->
