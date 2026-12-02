# HAMi diff 雷达 2026-12-03

## 摘要

- **HAMi AMD 新增 `devices.amd.computeSharing` 开关(#3525,默认 false)**:只申请显存、不申请 cores 的容器不再占 CU 份额(`Coresreq` 从 100/`defaultCores` 改为 0),可以和占满 CU 的 Pod 挤在同一张卡上。按 PR 注释,device plugin 这时不设 `HSA_CU_MASK`,容器跑在全部 CU 上。这让 AMD 从"显存+CU 双维硬切"多了一种"只切显存、算力共享"的模式。
- **volcano-vgpu 修显存限额错位(#300)**:`CUDA_DEVICE_MEMORY_LIMIT_<i>` 原来按调度注解顺序写,现在按宿主机 device index 顺序写,对齐 HAMi-core 按 CUDA ordinal 取限额的语义。多卡且显存配额不对称的 Pod 以前可能拿到错位的限额。同期 #299 把 hook 安装从 `cp -f` 改为原子 rename,避免覆盖正被运行中容器 mmap 的 `libvgpu.so`。
- **HAMi RemoteGPU 的重试 patch 带上 Pod UID(#3588)**:同名的新 Pod 不会再被误打 retry 注解;另外 chart 发布改为等镜像推完再发(#3605)。HAMi-core、ascend-device-plugin、WebUI 本期都没有新提交。

## 当日重要改变

严格信号表本期**未命中**:API/CRD 探测在 5 个仓都是 0 命中;没有 proposal,也没有新增顶层 package 或子目录;提交标题里没有 deprecate/remove/drop;各仓 Release 与上期相同(HAMi v2.11.1、volcano-vgpu 1.13.0),没有跨档。下面按往期惯例,用非严格口径列出:

- Project-HAMi/HAMi [新配置项/软切分语义] AMD 新增 `computeSharing`。开启后,只申请显存的容器 `Coresreq=0`,优先级高于 `defaultCores`;申请了 cores 的容器、以及整卡请求,行为不变。证据:`pkg/device/amd/device.go`、`charts/hami/values.yaml`、`charts/hami/templates/scheduler/device-configmap.yaml` — https://github.com/Project-HAMi/HAMi/commit/8bc889e01179fd27190f753bc71edc3c3c53745c
- Project-HAMi/volcano-vgpu-device-plugin [隔离正确性] `Allocate` 改为调用新函数 `memoryLimitEnvs`,按 host index 排序后再写 `CUDA_DEVICE_MEMORY_LIMIT_<i>`。证据:`pkg/plugin/memory_limit.go`、`pkg/plugin/server.go` — https://github.com/Project-HAMi/volcano-vgpu-device-plugin/pull/300

## Project-HAMi/HAMi: 52e5272d -> 8bc889e0

- 比较: https://github.com/Project-HAMi/HAMi/compare/52e5272d60dcc8abcb982341169f13eae94fd2f3...8bc889e01179fd27190f753bc71edc3c3c53745c | ahead=3 | files=8 | Release: v2.11.1(与上期相同)
- 实质提交(用 compare API 核对全量标题,共 3 个,没有被过滤的 bump):
  - #3588 https://github.com/Project-HAMi/HAMi/commit/84f70e478c5433f14ec9e88c9c64fa42ebfd144b
  - #3605 https://github.com/Project-HAMi/HAMi/commit/547dbc206dad3477544808d69de52184daefa352
  - #3525 https://github.com/Project-HAMi/HAMi/commit/8bc889e01179fd27190f753bc71edc3c3c53745c

### AI 总结重点(源码 diff 为据)

- **AMD `GenerateResourceRequests`:没写 cores 时的默认 CU 份额,新增 `computeSharing` 分支(#3525)。** `AMDConfig` 新增 `ComputeSharing bool \`yaml:"computeSharing"\``,并通过 `InitAMDGPUDevice` 存进 `AMDDevices.computeSharing`。
  - 改前:没写 `amd.com/gpucores` 时,`corePercentageNum` 取 100,或取 `defaultCores`(>0 时)。
  - 改后:`computeSharing=true` 时一律取 0,优先级在 `defaultCores` 之上。

  新增测试 `TestComputeSharing` 固定了三种语义:
  - 只申请显存的 slice,可以 Fit 到一张 `Usedcores=64/64` 的忙卡上,`Usedcores` 记为 0。
  - 显式写了 `gpucores: 50` 的请求,在忙卡上依旧 Fit 失败。
  - 整卡请求(只写 `amd.com/gpu`)仍然拿走全部 64 个 CU。

  "device plugin 不设 `HSA_CU_MASK`"这一点,只出现在 PR 的注释和 chart 文档里,device plugin 侧的代码不在本仓 diff 内。chart 默认 `computeSharing: false`,所以默认行为不变。
  <details><summary>代码依据 pkg/device/amd/device.go</summary>

  ```diff
  +	// ComputeSharing gives a container that asks for memory but no cores no CUs
  +	// of its own: the device plugin sets no HSA_CU_MASK, so it runs on all CUs
  +	// of the GPU next to the other pods there. It takes precedence over DefaultCores.
  +	ComputeSharing bool `yaml:"computeSharing"`
  ...
   			corePercentageNum := int64(100)
  -			if dev.defaultCores > 0 {
  +			if dev.computeSharing {
  +				corePercentageNum = 0
  +			} else if dev.defaultCores > 0 {
   				corePercentageNum = dev.defaultCores
   			}
  ```
  </details>
  <details><summary>代码依据 charts/hami/values.yaml + templates/scheduler/device-configmap.yaml</summary>

  ```diff
       defaultCores: 0
  +    # -- A container that requests memory but no cores gets no CUs of its own: the device plugin sets no `HSA_CU_MASK`, ... Takes precedence over `defaultCores`.
  +    computeSharing: false
  ...
         defaultCores: {{ .Values.devices.amd.defaultCores }}
  +      computeSharing: {{ .Values.devices.amd.computeSharing }}
  ```
  </details>
  <details><summary>代码依据 pkg/device/amd/device_test.go</summary>

  ```diff
  +	busy := []*device.DeviceUsage{{ ... Totalcore: 64, Usedcores: 64, ... }}
  +	ok, cores := fit(true, slice)
  +	assert.Assert(t, ok, "a memory slice shares the CUs")
  +	assert.Equal(t, int64(0), cores)
  +	ok, _ = fit(false, slice)
  +	assert.Assert(t, !ok, "without sharing it takes the default cores")
  +	ok, _ = fit(true, corev1.ResourceList{"amd.com/gpu": q(1), "amd.com/gpumem": q(4000), "amd.com/gpucores": q(50)})
  +	assert.Assert(t, !ok, "a core request keeps its own CUs")
  ...
  +	assert.Equal(t, int64(64), got[AMDDevice][0].Usedcores, "a whole GPU still takes every CU")
  ```
  </details>

- **RemoteGPU `apiNudgePods`:retry 注解 patch 按 UID 钉住目标 Pod(#3588)。**
  - payload 改前是按名字拼的字符串,只带 `annotations[RetryAnno]`。改后用 `json.Marshal` 构造,同时带上 `metadata.uid: w.uid`。如果同名 Pod 已被删除并重建(UID 不同),apiserver 会以 `metadata.uid` FieldValueInvalid 拒绝这个 patch,新 Pod 不会被误打 retry 注解。
  - 新增 `invalidPodUID(err)`,用来识别这种错误。它和 NotFound 一样被视为终态,该 waiter 不再放回 `failed` 队列重试。以前只有 NotFound 是终态。
  - 测试改成子用例:"patches the original pod"、"drops a deleted pod"、"does not annotate a replacement pod"(该用例在 hunk 截断处,未覆盖全部)。
  <details><summary>代码依据 pkg/device/remotegpu/pool.go</summary>

  ```diff
  -	payload := []byte(`{"metadata":{"annotations":{"` + RetryAnno + `":"` + strconv.FormatUint(rev, 10) + `"}}}`)
   	for _, w := range pods {
  +		payload, _ := json.Marshal(map[string]any{
  +			"metadata": map[string]any{
  +				"uid":         w.uid,
  +				"annotations": map[string]string{RetryAnno: strconv.FormatUint(rev, 10)},
  +			},
  +		})
  ...
  -		if err != nil && !apierrors.IsNotFound(err) {
  +		if err != nil && !apierrors.IsNotFound(err) && !invalidPodUID(err) {
  ...
  +func invalidPodUID(err error) bool {
  +	if !apierrors.IsInvalid(err) {
  ...
  +		if cause.Field == "metadata.uid" && cause.Type == metav1.CauseTypeFieldValueInvalid {
  ```
  </details>

- **发版流水线:`release-chart` 增加对 `release-image` 的依赖(#3605)**,避免 chart 先于镜像发布、导致用户拉到不存在的镜像 tag。
  <details><summary>代码依据 .github/workflows/auto-release.yaml</summary>

  ```diff
   release-chart:
  -    needs: [ensure-tag]
  +    needs: [ensure-tag,release-image]
  ```
  </details>

### 后续发展方向 [AI]

- **AMD 软切分的策略在向"显存硬限 + 算力超卖"扩展。** #3525 让 HAMi 的 AMD 路径多了一种和 NVIDIA 侧"不设 `CUDA_DEVICE_SM_LIMIT` 就共享 SM"类似的模式:显存按配额切,CU 不再按百分比独占。这对推理小模型混部(显存是瓶颈、算力利用率低)是直接收益。代价是同卡上没有 CU 隔离,只能靠 HSA 层自身调度。证据只覆盖调度器侧 `Coresreq` 的取值和 chart 开关;AMD device plugin 里 `HSA_CU_MASK` 的实际行为不在本仓 diff 内,未核实。
- **RemoteGPU 在补"Pod 身份"的正确性。** 继 #3195 按标签选 Lupine 服务器之后,这次是 UID 钉住,说明 RemoteGPU 正从功能演示期进入边角正确性打磨期。证据只覆盖 `apiNudgePods` 一处;未见其他 RemoteGPU 写路径(如 Bind 阶段)是否也改成按 UID 校验。

## Project-HAMi/volcano-vgpu-device-plugin: 6282cc15 -> c0032095

- 比较: https://github.com/Project-HAMi/volcano-vgpu-device-plugin/compare/6282cc15c2e3cebb5b58ff21b49e46f7b6728d4b...c00320958a805fb7eb19d0778645834bde31de40 | ahead=7 | files=8 | Release: volcano-vgpu-device-plugin-1.13.0(与上期相同)
- 实质提交:
  - PR #300(显存限额按 host index 排序,含 4 个提交)https://github.com/Project-HAMi/volcano-vgpu-device-plugin/pull/300 ,核心提交 https://github.com/Project-HAMi/volcano-vgpu-device-plugin/commit/17ad3b8f8a1a8463cba09ceec6ecf507d76df71a
  - PR #299(hook 文件原子安装)https://github.com/Project-HAMi/volcano-vgpu-device-plugin/pull/299 ,提交 https://github.com/Project-HAMi/volcano-vgpu-device-plugin/commit/a807c13a1464688a9e7d4e818a53e89de2329de8

### AI 总结重点(源码 diff 为据)

- **`Allocate` 写 `CUDA_DEVICE_MEMORY_LIMIT_<i>` 的顺序,从"调度注解顺序"改为"宿主机 device index 顺序"(#300)。**
  - 改前:`for i, dev := range devreq` 直接按注解顺序编号。
  - 改后:新函数 `memoryLimitEnvs`。它先调用 `orderByDeviceIndex`:用 `plugin.rm.Devices()` 建一张 UUID→`Index` 的映射,再用 `slices.SortStableFunc` 排序;排序作用在副本上,不改动输入。之后再编号。
  - 为什么要排:HAMi-core 按 CUDA ordinal 取第 i 个限额,而 ordinal 跟随 PCI bus ID,也就是 host index 顺序。注解顺序与它不一致时,限额会套到错误的卡上。测试用例:注解为 `[GPU-a:1000, GPU-b:200]`、host index 为 b=0 / a=1 时,改后 `LIMIT_0=20000m`、`LIMIT_1=100000m`。
  - 兜底:只要有一张卡不在插件的设备列表里(例如被 filterdevice 排除),就保持原注解顺序。
  - 证据边界:同一处 `CUDA_DEVICE_SM_LIMIT` 仍然取 `devreq[0].Usedcores`(单值),本次未改。
  <details><summary>代码依据 pkg/plugin/server.go</summary>

  ```diff
   			if config.Mode != "mig" {
  -				for i, dev := range devreq {
  -					limitKey := fmt.Sprintf("CUDA_DEVICE_MEMORY_LIMIT_%v", i)
  -					response.Envs[limitKey] = fmt.Sprintf("%vm", dev.Usedmem*int32(config.GPUMemoryFactor))
  -				}
  +				maps.Copy(response.Envs, memoryLimitEnvs(devreq, plugin.rm.Devices(), int32(config.GPUMemoryFactor)))
   				response.Envs["CUDA_DEVICE_SM_LIMIT"] = fmt.Sprint(devreq[0].Usedcores)
  ```
  </details>
  <details><summary>代码依据 pkg/plugin/memory_limit.go(新增)</summary>

  ```diff
  +func memoryLimitEnvs(devs util.ContainerDevices, devices rm.Devices, factor int32) map[string]string {
  +	envs := make(map[string]string, len(devs))
  +	for i, dev := range orderByDeviceIndex(devs, devices) {
  +		envs[fmt.Sprintf("CUDA_DEVICE_MEMORY_LIMIT_%v", i)] = fmt.Sprintf("%vm", dev.Usedmem*factor)
  +	}
  +	return envs
  +}
  ...
  +	for _, d := range devs {
  +		if _, ok := index[d.UUID]; !ok {
  +			return devs
  +		}
  +	}
  +	sorted := slices.Clone(devs)
  +	slices.SortStableFunc(sorted, func(a, b util.ContainerDevice) int {
  +		return cmp.Compare(index[a.UUID], index[b.UUID])
  +	})
  ```
  </details>

- **hook 安装从 `postStart` 里的 `cp -f` 改为新脚本 `docker/vgpu-init.sh`(#299),保证原子替换。**
  - 旧做法 `cp -f` 会原地截断目标文件。运行中的容器 mmap 了 `/usr/local/vgpu/libvgpu.so`,截断可能导致这些容器崩溃。
  - 新脚本的步骤:
    1. 校验 `libvgpu.so` 和 `ld.so.preload` 存在。
    2. 用 `flock -w 60` 对 `.vgpu-init.lock` 串行化;锁文件永不删除。
    3. 清理残留的 `.vgpu-init.tmp.*`。
    4. 内容相同(`cmp -s`)则跳过;目标是 symlink 或非普通文件则直接失败。
    5. 用 `mktemp` + `cp -p` 写临时文件,再 `mv -fT` 在同一文件系统内 rename 发布。
  - Dockerfile 把脚本放进 `/k8s-vgpu/bin/vgpu-init.sh`。Helm 和 static 两份 DaemonSet 的 postStart 改为"脚本存在就执行它,否则回退到旧的 `cp -f`",兼容旧镜像。
  - 脚本注释明确写了:老版本安装器不拿锁,升级前必须先停掉。
  <details><summary>代码依据 docker/vgpu-init.sh(新增)</summary>

  ```diff
  +# Install hook files without truncating libraries mapped by running containers.
  +exec 9>>"$dst/.vgpu-init.lock" || fail "cannot open installer lock in $dst"
  +flock -w 60 9 || fail "cannot acquire installer lock in $dst within 60 seconds"
  ...
  +    if cmp -s -- "$s" "$d"; then
  +      echo "vgpu hook install: unchanged: $d"
  +      continue
  ...
  +  tmp=$(mktemp "$dst/.vgpu-init.tmp.XXXXXXXXXX") || fail "cannot create temporary file in $dst"
  +  cp -p -- "$s" "$tmp" || fail "cannot copy: $s"
  +  mv -fT -- "$tmp" "$d" || fail "cannot replace: $d"
  ```
  </details>
  <details><summary>代码依据 deployments/helm/volcano-vgpu-device-plugin/templates/daemonset.yaml</summary>

  ```diff
  -              command: ["/bin/sh", "-c", "cp -f /k8s-vgpu/lib/nvidia/* /usr/local/vgpu/"]
  +              command:
  +                - /bin/sh
  +                - -c
  +                - |
  +                  if [ -f /k8s-vgpu/bin/vgpu-init.sh ]; then
  +                    exec /bin/sh /k8s-vgpu/bin/vgpu-init.sh
  +                  else
  +                    exec cp -f /k8s-vgpu/lib/nvidia/* /usr/local/vgpu/
  +                  fi
  ```
  </details>

### 后续发展方向 [AI]

- **Volcano 集成路径在补"多卡限额语义"和"在线升级安全"这两块短板。** 两个 PR 都针对生产环境才会暴露的问题:多卡且配额不对称时限额错位;滚动升级 device plugin 时打挂运行中的推理容器。这说明 volcano-vgpu 正从"能用"走向"可运维升级"。证据只覆盖 `Allocate` 的显存 env 和 hook 安装;未见 SM 限额(仍为单值 `devreq[0]`)、`NVIDIA_VISIBLE_DEVICES` 顺序有对应调整。HAMi 主仓的 device plugin 是否存在同类注解顺序问题,本期未核对。

## 本期无实质改动(折叠)

- Project-HAMi/HAMi-core `39094848`:无新提交,Release 为 —。
- Project-HAMi/ascend-device-plugin `9325759b`:无新提交,Release 为 ascend-device-plugin-0.2.2。
- Project-HAMi/HAMi-WebUI `bf6efda9`:无新提交,Release 为 v1.3.0。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=8bc889e01179fd27190f753bc71edc3c3c53745c branch=master release=v2.11.1 scanned=2026-12-03 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=39094848e371a0e4bae7a75a43e3597be918f871 branch=main release=— scanned=2026-12-03 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-03 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=bf6efda9d32f5c655894a69de979a6857a862b0a branch=main release=v1.3.0 scanned=2026-12-03 -->
