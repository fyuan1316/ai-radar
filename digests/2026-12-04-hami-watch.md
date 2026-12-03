# HAMi diff 雷达 2026-12-04

## 摘要

- **HAMi-core 新增 Vulkan implicit layer `libvgpu_vk.so`(#463/#464/#465,新 hook 类型)**:软切分第一次覆盖 CUDA 之外的图形 API。目前只做到"让 Vulkan 应用看到的显存等于 Pod 限额"——拦截 `vkGetPhysicalDeviceMemoryProperties(2/2KHR)`,把 DEVICE_LOCAL heap 的 size 和 `VK_EXT_memory_budget` 的 heapBudget 压到 HAMi-core 的分区限额。**还不拦截 `vkAllocateMemory`,不计账也不强制**。默认关闭,需设 `HAMI_VULKAN_ENABLE=1`。
- **HAMi NVIDIA 拓扑感知分配改为"保 NVLink 组完整"(#3603)**:`computeBestCombination` 原来只比较组内设备对分数之和。现在先比组内 NVLink 链路数,再比"选走后切断的空闲 NVLink 链路数"(越少越好),最后才比总分。效果是多卡请求优先吃掉已经残缺的 NVLink 域,完整的域留给后续大任务。
- **HAMi-WebUI 补 SECURITY.md(#397)**:声明自己是只读观测面板、不内置认证和 RBAC,暴露到集群外要放在认证代理后面;Go 升到 1.26.11。另有 vue-i18n 9→11 跨大版本升级(#341,helper 把它当 Bump 过滤了)。volcano-vgpu、ascend-device-plugin 无新提交。

## 当日重要改变

- Project-HAMi/HAMi-core [新能力] 新增 `src/vulkan/` 子目录和独立共享库 `libvgpu_vk.so`,通过 `/etc/vulkan/implicit_layer.d/hami.json` 注册为 Vulkan implicit layer `VK_LAYER_HAMI_vgpu`;`libvgpu.so` 新导出 `hami_core_*` 契约(`hami_core_init` / `hami_core_get_memory_limit` / `hami_core_nvml_to_cuda`)。证据:`src/vulkan/layer.c`、`src/vulkan/hooks_memory.c`、`src/include/hami_core_export.h`、`etc/vulkan/implicit_layer.d/hami.json` — https://github.com/Project-HAMi/HAMi-core/compare/39094848e371a0e4bae7a75a43e3597be918f871...82c7d44aaf4bc7a0eee08167c77796fcbf227c6c

其余信号表未命中:5 个仓的 API/CRD 探测均为 0 命中;没有 proposal/design;提交标题里没有 deprecate/remove/drop;Release 与上期相同(HAMi v2.11.1、volcano-vgpu 1.13.0、ascend-device-plugin 0.2.2、WebUI v1.3.0),没有跨档。HAMi #3603 属于调度算法语义变化(非严格信号),见下文。

## Project-HAMi/HAMi-core: 39094848 -> 82c7d44a

- 比较: https://github.com/Project-HAMi/HAMi-core/compare/39094848e371a0e4bae7a75a43e3597be918f871...82c7d44aaf4bc7a0eee08167c77796fcbf227c6c | ahead=9 | files=19 | Release: —(仓库无 Release)
- 三个 PR 是一个系列,分支名分别是 vulkan-pr1-layer / vulkan-pr2a-mapping / vulkan-pr2b-memprops:
  - #463 透传 layer 骨架 https://github.com/Project-HAMi/HAMi-core/pull/463
  - #464 Vulkan 物理设备映射到 CUDA ordinal https://github.com/Project-HAMi/HAMi-core/pull/464
  - #465 显存属性压到限额 https://github.com/Project-HAMi/HAMi-core/pull/465

### AI 总结重点(源码 diff 为据)

- **构建产物:新增独立的 `libvgpu_vk.so`,通过 loader manifest 加载,不走 `LD_PRELOAD`。** `src/CMakeLists.txt` 新增 `vgpu_vk` SHARED 目标(由 `vulkan_mod` 对象构成),链接 `libvgpu.so`,`BUILD_RPATH=$ORIGIN`。manifest 把 layer 类型定为 `INSTANCE`,`library_path` 写死为 `/usr/local/vgpu/libvgpu_vk.so`,用 `enable_environment: HAMI_VULKAN_ENABLE=1` 开启、`HAMI_VULKAN_DISABLE=1` 关闭。也就是说,**implicit layer 默认不生效**,容器里得显式注入这个 env。Dockerfile 同时把 `libvgpu.so`、`libvgpu_vk.so` 装到 `/usr/local/vgpu/`,把 manifest 装到 `/etc/vulkan/implicit_layer.d/`。
  <details><summary>代码依据 etc/vulkan/implicit_layer.d/hami.json、src/CMakeLists.txt</summary>

  ```diff
  +    "name": "VK_LAYER_HAMI_vgpu",
  +    "type": "INSTANCE",
  +    "library_path": "/usr/local/vgpu/libvgpu_vk.so",
  +    "description": "HAMi Vulkan vGPU limiter",
  +    "enable_environment":  { "HAMI_VULKAN_ENABLE": "1" },
  +    "disable_environment": { "HAMI_VULKAN_DISABLE": "1" }
  ```
  ```diff
  +add_subdirectory(vulkan)
  -add_library(${LIBVGPU} SHARED libvgpu.c ... hostpid_fallback_lock.c $<TARGET_OBJECTS:nvml_mod> ...)
  +add_library(${LIBVGPU} SHARED libvgpu.c ... hostpid_fallback_lock.c hami_core_export.c $<TARGET_OBJECTS:nvml_mod> ...)
  +set(LIBVGPU_VK vgpu_vk)
  +add_library(${LIBVGPU_VK} SHARED $<TARGET_OBJECTS:vulkan_mod>)
  +target_link_libraries(${LIBVGPU_VK} PUBLIC ${LIBVGPU} -lpthread)
  +set_target_properties(${LIBVGPU_VK} PROPERTIES BUILD_RPATH "\$ORIGIN")
  ```
  </details>

- **`libvgpu.so` 对外新增 `hami_core_*` 契约,让纯 Vulkan 进程也能触发 HAMi-core 初始化。** `hami_core_init()` 在 `g_core_lock` 下调用 `cuInit(0)`,有三种结果:成功记为 `CORE_READY`;`CUDA_ERROR_NO_DEVICE` 记为终态 `CORE_NO_DEVICE`(返回 -2,不再重试);其他失败保持 `CORE_PENDING`,下次调用重试。用 `pthread_atfork` 在子进程里重置锁,并把 READY 改回 PENDING,但保留 NO_DEVICE,因为对无设备的子进程再调 cuInit 会在驱动内崩溃。`hami_core_get_memory_limit(dev)` 直接复用已有的 `get_current_device_memory_limit`。`libvgpu.map` 的 global 段加了 `hami_core_*`。
  <details><summary>代码依据 src/hami_core_export.c、src/include/hami_core_export.h、src/libvgpu.map</summary>

  ```diff
  +/* Runs HAMi-core's cuInit path (shared region, device maps) until it
  + * succeeds once. Vulkan-only processes never call cuInit themselves. */
  +int hami_core_init(void);
  +/* Returns the partition byte-limit for device `dev`, or 0 = unlimited. */
  +uint64_t hami_core_get_memory_limit(int dev);
  +int hami_core_nvml_to_cuda(unsigned int nvml_index);
  ```
  ```diff
  +    if (g_core_ready == CORE_PENDING) {
  +        CUresult res = cuInit(0);
  +        if (res == CUDA_SUCCESS) {
  +            __atomic_store_n(&g_core_ready, CORE_READY, __ATOMIC_RELEASE);
  +        } else if (res == CUDA_ERROR_NO_DEVICE) {
  +            __atomic_store_n(&g_core_ready, CORE_NO_DEVICE, __ATOMIC_RELEASE);
  +        }
  +    }
  ...
  +HAMI_EXPORT uint64_t hami_core_get_memory_limit(int dev) {
  +    hami_core_init();
  +    return get_current_device_memory_limit(dev);
  +}
  ```
  ```diff
       nvml[A-Z]*;
  +    /* HAMi-core contract consumed by libvgpu_vk.so (src/include/hami_core_export.h). */
  +    hami_core_*;
  ```
  </details>

- **Vulkan 设备映射:按 UUID 把 `VkPhysicalDevice` 映射到 CUDA ordinal(#464)。** `hami_vk_physdev_index()` 先取 Vulkan deviceUUID 去匹配 NVML 设备 UUID,再通过 `hami_core_nvml_to_cuda` 换算成 HAMi-core 用来索引限额的 CUDA ordinal。缓存按 UUID 而不是句柄做键,注释说明 loader 可能在后续 instance 中复用同一个句柄值。返回值有两种特殊语义:`HAMI_VK_NO_MATCH(-1)` 表示 HAMi 不跟踪的设备(如软件光栅器),结果会缓存,不加限;`HAMI_VK_TRANSIENT(-2)` 表示 NVML/CUDA 还没就绪,不缓存,下次重试。头文件特别提醒:负责计账的调用方不能把 -2 当成"无限额"。
  <details><summary>代码依据 src/vulkan/physdev_index.h、src/vulkan/physdev_index.c(hunk 截断,未覆盖全部)</summary>

  ```diff
  +#define HAMI_VK_NO_MATCH  (-1)
  +#define HAMI_VK_TRANSIENT (-2)
  +/* ... The Vulkan deviceUUID (from VK_KHR_get_physical_device_properties2) is matched
  + * against each NVML device UUID, and the NVML index is then mapped to the CUDA ordinal. ...
  + * Callers that charge usage must not treat it as "no limit", see hami_vkAllocateMemory. */
  +int hami_vk_physdev_index(VkPhysicalDevice p);
  ```
  ```diff
  +/* Keyed by the physical device's UUID, not its VkPhysicalDevice handle: the
  + * loader can reuse a handle value for a different GPU in a later instance, ... */
  +typedef struct {
  +    uint8_t uuid[16];
  +    int index;
  +} uuid_cache_entry_t;
  ```
  </details>

- **显存"可见量"压到限额:`clamp_heaps` + `clamp_budget_pnext`(#465),目前只改报告值,不做强制。** `hami_vkGetPhysicalDeviceMemoryProperties` 和 `...2` 先调用下一层拿到真实值,再把所有带 `VK_MEMORY_HEAP_DEVICE_LOCAL_BIT`、且 size 大于 `hami_budget_of(dev)` 的 heap 压到 budget;`...2` 还会沿 pNext 找 `VkPhysicalDeviceMemoryBudgetPropertiesEXT`,把 `heapBudget[i]` 压到不超过 heap size,`heapUsage` 不动。budget 为 0(无限额)或设备解析失败时原样返回。`hami_vkGetInstanceProcAddr` 的 hook 列表只有 Create/Destroy Instance/Device、两个 ProcAddr、MemoryProperties(2/2KHR)和四个 Enumerate,**没有 `vkAllocateMemory`**。`clamp_heaps` 的注释也写明"this hook only reports sizes, it does not charge or enforce anything"。KHR 别名是专门为 NVIDIA Carbonite/Kit 加的:注释说该引擎走 `vkGetPhysicalDeviceMemoryProperties2KHR`,绕过 hook 后读到了未压的 45 GiB heap。
  <details><summary>代码依据 src/vulkan/hooks_memory.c、src/vulkan/layer.c(hunk 截断,未覆盖全部)</summary>

  ```diff
  +    /* No match (-1) is a device HAMi does not track. Not known yet (-2)
  +     * leaves this one query unclamped: this hook only reports sizes, it
  +     * does not charge or enforce anything. */
  +    if (dev < 0) { ... return; }
  +    size_t budget = hami_budget_of(dev);
  +    if (budget == 0) { ... return; }
  +    for (uint32_t i = 0; i < *count; ++i) {
  +        if ((heaps[i].flags & VK_MEMORY_HEAP_DEVICE_LOCAL_BIT) == 0) continue;
  +        if (heaps[i].size > budget) {
  +            heaps[i].size = budget;
  ```
  ```diff
  +        if (cur->sType == VK_STRUCTURE_TYPE_PHYSICAL_DEVICE_MEMORY_BUDGET_PROPERTIES_EXT) {
  +            ...
  +                if (bud->heapBudget[i] > heaps[i].size) {
  +                    bud->heapBudget[i] = heaps[i].size;
  ```
  ```diff
  +    HAMI_HOOK(GetPhysicalDeviceMemoryProperties);
  +    HAMI_HOOK(GetPhysicalDeviceMemoryProperties2);
  +    HAMI_HOOK_KHR_ALIAS(GetPhysicalDeviceMemoryProperties2);
  +    HAMI_HOOK(EnumerateInstanceExtensionProperties);
  +    HAMI_HOOK(EnumerateInstanceLayerProperties);
  +    HAMI_HOOK(EnumerateDeviceExtensionProperties);
  +    HAMI_HOOK(EnumerateDeviceLayerProperties);
  ```
  </details>

- **Layer 的健壮性处理集中在 dispatch 链。** `hami_vkGetInstanceProcAddr` 遇到未注册的 instance 时,先走本线程正在执行的 `vkCreateInstance` 的 `t_pending_next_gipa`(`__thread` 变量),再回退到首个缓存的 `g_first_next_gipa`(CAS 写入,先写者胜),都没有才返回 NULL。注释给出的原因是:NVIDIA 驱动和 Carbonite 会用未注册句柄来探测,返回 NULL 会段错误。另外,物理设备到所属 instance 的反查靠 loader 的 dispatch key(`hami_dispatch_key` 读句柄首指针)。`HAMI_VK_TRACE=1` 开启 stderr 调试追踪。
  <details><summary>代码依据 src/vulkan/layer.c、src/vulkan/dispatch.h</summary>

  ```diff
  +    hami_instance_dispatch_t *d = hami_instance_lookup(instance);
  +    if (d) return d->next_gipa(instance, pName);
  +    if (t_pending_next_gipa) return t_pending_next_gipa(instance, pName);
  +    PFN_vkGetInstanceProcAddr first_gipa =
  +        __atomic_load_n(&g_first_next_gipa, __ATOMIC_ACQUIRE);
  +    if (first_gipa) {
  +        return first_gipa(instance, pName);
  +    }
  ```
  ```diff
  +static inline void *hami_dispatch_key(const void *handle) {
  +    return handle ? *(void *const *)handle : NULL;
  +}
  ```
  </details>

### 后续发展方向 [AI]

- **HAMi 软切分正从"CUDA 计算"往"图形/渲染负载"扩。** 下一步大概率是 Vulkan 显存的计账和强制。依据:PR 系列的命名是 pr1/pr2a/pr2b;`physdev_index.h` 已经引用了还不存在的 `hami_vkAllocateMemory`,并约定计账方不能把 TRANSIENT 当无限额。本期证据只到"可见量压缩",遵守与否取决于应用自觉,**还不是硬隔离**。Vulkan 的算力(时间片)限制目前没有任何代码痕迹。Carbonite/Kit 的注释说明目标场景是 Omniverse/Isaac Sim 这类仿真渲染负载跑在切分出的 vGPU 上。
- **对我们产品的启示**:如果要支持"仿真/数字孪生 + 推理混部"的切卡,需要跟进三件事:HAMi 侧 device plugin 是否自动注入 `HAMI_VULKAN_ENABLE`;容器内 `/etc/vulkan/implicit_layer.d` 的挂载方式;`vkAllocateMemory` 强制什么时候落地。这条路径与 DRA 原生路径无关,纯属 hook 层。本期 HAMi 主仓的 device plugin 未见对应改动(未核对 `pkg/device/nvidia` 的 Allocate 是否注入 env)。

## Project-HAMi/HAMi: 8bc889e0 -> a2f0bd3e

- 比较: https://github.com/Project-HAMi/HAMi/compare/8bc889e01179fd27190f753bc71edc3c3c53745c...a2f0bd3e8300ccfa799561a8100aacaa7dffe0c8 | ahead=2 | files=3 | Release: v2.11.1(与上期相同)
- 提交(compare API 核对全量标题):#3603 https://github.com/Project-HAMi/HAMi/pull/3603 ;另一个是 benchmark 的 python 镜像 bump(#3611),无实质内容。

### AI 总结重点(源码 diff 为据)

- **`fit()` 新增 `idle` 集合,只在拓扑感知且多卡时构建。** 条件是 `needTopology && request.Nums > 1`。设备要同时满足三点才算 idle:`Used == 0`、`Health` 为真、不在 cordon 注解里。因此被 vGPU 共享占用(Used≠0)的卡不算空闲。两处 `computeBestCombination` 调用(quota 过滤后的 `quotaFit`、`validCombinations`)都把 `idle` 传了进去。
  <details><summary>代码依据 pkg/device/nvidia/device.go</summary>

  ```diff
  +	var idle map[string]bool
  +	if needTopology && request.Nums > 1 {
  +		idle = make(map[string]bool, len(devices))
  +		for _, dev := range devices {
  +			if dev.Used != 0 || !dev.Health {
  +				continue
  +			}
  +			if _, isCordoned := cordoned[dev.ID]; isCordoned {
  +				continue
  +			}
  +			idle[dev.ID] = true
  +		}
  +	}
  ...
  -					combination := computeBestCombination(nodeInfo, quotaFit)
  +					combination := computeBestCombination(nodeInfo, quotaFit, idle)
  ```
  </details>

- **`computeBestCombination`:单一总分改为三级字典序 `combinationRank`。** 改前只取设备对 `Scores` 之和最大的组合。改后由 `rankCombination` 计算三个值:
  1. `nvlinkInside`:组内每对设备的 `score / nvlinkLinkScore(100)` 之和,即组内 NVLink 链路数,越多越好。
  2. `nvlinkLeft`:组内 idle 卡与组外 idle 卡之间的 NVLink 链路数,即"选走后会切断多少空闲链路",越少越好。
  3. `score`:原来的总分,只用于打平。

  `better()` 按这个顺序比较。新测试 `TestFit_TopologyNVLinkTiebreak` 固定了几种行为:两个 NVLink 域且 gpu-0 忙时,need=3 取 gpu-1/2/3;PCIe switch 成对、4 和 6 忙时,need=2 取被"孤立"的 gpu-5/7;集合里的共享卡不计入 cut 的 idle 链路。`nvlinkInside` 用整除 100 来推链路数,隐含的假设是:NVLink 一条链路记 100 分,PCIe 类分数不足 100。`getDevicePairScoreMap` 的打分刻度不在本期 diff 中,未核对。
  <details><summary>代码依据 pkg/device/nvidia/device.go</summary>

  ```diff
  -	bestScore := -1
  -		totalScore := 0
  -		for i := range len(partition) - 1 {
  -			...
  -				totalScore += scoreMapDev1.Scores[dev2.UUID]
  -		if !found || totalScore > bestScore {
  +		rank := rankCombination(deviceScoreMap, partition, idle)
  +		if !found || rank.better(best) {
  +const nvlinkLinkScore = 100
  +type combinationRank struct {
  +	nvlinkInside int
  +	nvlinkLeft   int
  +	score        int
  +}
  +			rank.score += score
  +			rank.nvlinkInside += score / nvlinkLinkScore
  ...
  +		for id := range idle {
  +			if !inSet[id] {
  +				rank.nvlinkLeft += pairScore(deviceScoreMap, dev.UUID, id) / nvlinkLinkScore
  +func (r combinationRank) better(o combinationRank) bool {
  +	if r.nvlinkInside != o.nvlinkInside {
  +		return r.nvlinkInside > o.nvlinkInside
  +	}
  +	if r.nvlinkLeft != o.nvlinkLeft {
  +		return r.nvlinkLeft < o.nvlinkLeft
  +	}
  +	return r.score > o.score
  ```
  </details>

### 后续发展方向 [AI]

- **HAMi 的整卡/多卡调度在补"抗碎片化"能力。** 打分从"当前请求最优"转向"同时考虑给后续请求留下完整的 NVLink 域",这是 bin-packing 意识进入拓扑分配。这仍是 HAMi 自己的 scheduler extender 路径,不涉及 DRA。证据只覆盖 NVIDIA 的 `fit` 和 `computeBestCombination`;未见节点之间(跨节点打分)的同类碎片考量,也未见 NVSwitch/IMEX 域的建模。
- **对我们产品的启示**:如果我们的 GPU 调度也做拓扑感知,"切断的空闲链路数"作为第二排序键,实现成本低、收益清晰,可以直接借鉴。

## Project-HAMi/HAMi-WebUI: bf6efda9 -> d7bb090c

- 比较: https://github.com/Project-HAMi/HAMi-WebUI/compare/bf6efda9d32f5c655894a69de979a6857a862b0a...d7bb090cbbab7b4412145ec1ca808283096daad8 | ahead=3 | files=12 | Release: v1.3.0(与上期相同)
- 提交:#397 https://github.com/Project-HAMi/HAMi-WebUI/pull/397 ;#341 vue-i18n 9→11 https://github.com/Project-HAMi/HAMi-WebUI/pull/341 ;#361 actions bump。

### AI 总结重点(源码 diff 为据)

- **新增 `SECURITY.md`,明确安全边界。** 文件把 WebUI 定性为 read-only cluster observability dashboard,不内置认证和用户 RBAC,"缺少登录"不算漏洞;越过只读边界、泄漏集群数据、XSS、滥用 Prometheus/K8s 查询才在受理范围内。对 kratos v2 的 GO-2026-5471(CVE-2026-6993,`DefaultServeMux` 回落)目前无上游修复,文件写明靠显式的 `NotFoundHandler`/`MethodNotAllowedHandler` 在应用层缓解。另外:Go 工具链 1.26.7→1.26.11(`server/.go-version`、Dockerfile);dependabot 的 `/server` 从 docker 生态改为 gomod,同时保持 `open-pull-requests-limit: 0`(只放行安全更新)。
  <details><summary>代码依据 SECURITY.md、server/.go-version、.github/dependabot.yml</summary>

  ```diff
  +HAMi-WebUI is a read-only cluster observability dashboard and does not include built-in authentication or user RBAC. Deployments exposed outside a trusted network should sit behind an authenticating proxy or Ingress.
  +- **GO-2026-5471 (CVE-2026-6993, `github.com/go-kratos/kratos/v2`)**: Kratos v2 currently has no patched release ...
  -1.26.7
  +1.26.11
  -  - package-ecosystem: docker
  +  - package-ecosystem: gomod
       directory: "/server"
  ```
  </details>
- **vue-i18n 从 `9` 升到 `11`(跨两个大版本)。** diff 只改了 `packages/web/package.json` 和 lock 文件;lock 显示 `@intlify/*` 的 engines 要求从 node>=16 提到 >=22。本区间没有前端源码改动来适配 API。
  <details><summary>代码依据 packages/web/package.json、pnpm-lock.yaml</summary>

  ```diff
  -    "vue-i18n": "9",
  +    "vue-i18n": "11",
  -    engines: {node: '>= 16'}
  +    engines: {node: '>= 22'}
  ```
  </details>

### 后续发展方向 [AI]

- WebUI 把"只读、无认证"写成正式的安全边界,短期内不会自建多租户或 RBAC,企业部署要靠外部 OIDC 代理。这是我们控制台的差异点。证据只覆盖 SECURITY.md 的声明,没有核对代码里有没有隐藏的写操作接口。

## 本期无实质改动(折叠)

- Project-HAMi/volcano-vgpu-device-plugin `c0032095`:无新提交,Release 为 volcano-vgpu-device-plugin-1.13.0。
- Project-HAMi/ascend-device-plugin `9325759b`:无新提交,Release 为 ascend-device-plugin-0.2.2。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=a2f0bd3e8300ccfa799561a8100aacaa7dffe0c8 branch=master release=v2.11.1 scanned=2026-12-04 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=82c7d44aaf4bc7a0eee08167c77796fcbf227c6c branch=main release=— scanned=2026-12-04 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-04 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=d7bb090cbbab7b4412145ec1ca808283096daad8 branch=main release=v1.3.0 scanned=2026-12-04 -->
