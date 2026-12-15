# HAMi diff 雷达 2026-12-16

## 摘要
- **HAMi 主仓把 libvgpu 子模块从 `b13e30a` 升到 `f698bbe`(#3732)**。HAMi-core 在 12-15 期报的修复,从这一步起随 HAMi master 镜像发布,包括:context 销毁、重置或最终释放时退还显存配额;`last_kernel_time` 改为容器级;dlsym 改用哈希查表。同期 CUDA 基础镜像由 13.5.0 升到 13.5.1,k8s.io 依赖由 0.37.3 升到 0.37.4。没有新 release,仍是 v2.11.1。
- **单卡 cordon(`hami.io/device-cordon`)补上无 GPU 的 e2e 测试(#3697)**:用 kind 集群伪造 NVIDIA 和 AMD 设备,覆盖四个场景:cordon 后拒绝调度、取消 cordon 后恢复调度、已在运行的 Pod 不受影响、调度器重启后 cordon 仍然有效。只改了测试和 CI,调度逻辑没有改。
- **更正前两期**:12-13 和 12-15 期说"调度器仍未读取 `hami.io/superpodid`/`hami.io/rackid`",这个说法不对。这两个 label 是 HAMi 自己在 #3410(2026-11-24)定义的,`pkg/scheduler/superpod.go` 从那时起就用它们做超节点和机架收敛。ascend-device-plugin 在 12-08 写这两个 label,是在给已有的消费方供数。详见文末"跟踪项"。

## 当日重要改变
- Project-HAMi/HAMi [新能力·测试面] 新增 `test/e2e/cordon/` 包和 `hack/e2e-nvidia-mock.sh`,用伪造设备在 CI 中回归 `hami.io/device-cordon` 的调度语义。这是测试覆盖,不是新的运行时能力。证据:`test/e2e/cordon/test_cordon.go`(+290)、`.github/workflows/e2e-cordon-mock.yaml`(+83)。https://github.com/Project-HAMi/HAMi/pull/3697
- 未命中 `[弃用/移除]`、`[API/CRD变更]`、`[架构方向]`、`[版本跨档]`(Release 仍为 v2.11.1)。

## Project-HAMi/HAMi: 60ccf068 -> 8e4b75ae
- 比较:https://github.com/Project-HAMi/HAMi/compare/60ccf068bb98c7a3d731fba69171886c941051b5...8e4b75ae6084c8831988361556264e6eb4478802 | ahead=7 | files=15 | Release: v2.11.1(未变)
- 提交全量(用 compare API 核对过。helper 只列出 #3697,因为另外 6 个以 "bump" 开头的提交被它当作依赖升级滤掉了):
  - #3697 test(e2e): check device cordon against fake NVIDIA and AMD GPUs — https://github.com/Project-HAMi/HAMi/pull/3697
  - #3732 bump libvgpu `b13e30a` → `f698bbe` — https://github.com/Project-HAMi/HAMi/pull/3732
  - #3726 nvidia/cuda 13.5.0 → 13.5.1 — https://github.com/Project-HAMi/HAMi/pull/3726
  - #3729 k8s.io/* 0.37.3 → 0.37.4 — https://github.com/Project-HAMi/HAMi/pull/3729
  - #3731 grpc 1.85.0 → 1.86.0 — https://github.com/Project-HAMi/HAMi/pull/3731
  - #3728 golang.org/x/* 升级、#3727 codeql-action 升级 — https://github.com/Project-HAMi/HAMi/pull/3728 https://github.com/Project-HAMi/HAMi/pull/3727

### AI 总结重点(源码 diff 为据)
- **libvgpu 子模块升级:HAMi-core 自 b13e30a 以来的 18 个提交(提交日期 12-07 至 12-14)随 HAMi 镜像发布(#3732)**。区间 `b13e30a...f698bbe` 已用 HAMi-core compare 核对,ahead=18。其中 #476(context 销毁、重置、最终释放时退还 `cuMemAlloc`/Pitch/Managed 配额)、#478(`last_kernel_time` 从容器内第一个进程起算,后续进程 attach 不再重置)、#484/#485/#486/#487(dlsym 和 cuGetProcAddress 改用哈希索引、修正 hook wrapper 检测、构建脚本支持含空格的路径)的源码 hunk 已在 12-15 期列出。今天这一步之后,这些修复才进入 `docker/Dockerfile` 产出的 `libvgpu.so`。**产品影响**:用 HAMi master 镜像的集群,应用不调 `cuMemFree` 而直接销毁 context 时,配额不再永久占用;同一容器里多个进程先后 attach 也不会刷新空闲计时。HAMi-core 区间:https://github.com/Project-HAMi/HAMi-core/compare/b13e30a8b16ae51d48b6d203b07ee114367c193e...f698bbeedb0687d02e14e7363f4d97c5741fc1b4
  <details><summary>代码依据 libvgpu(子模块指针)</summary>

  ```diff
  -Subproject commit b13e30a8b16ae51d48b6d203b07ee114367c193e
  +Subproject commit f698bbeedb0687d02e14e7363f4d97c5741fc1b4
  ```
  </details>
- **CUDA 运行时基础镜像升到 13.5.1,并继续用 digest 固定**。`Dockerfile`、`Dockerfile.hamicore`、`Dockerfile.hamimaster`、`Dockerfile.withlib` 四个文件同步修改。`apt-mark hold cuda-toolkit-*-config-common` 的约束不变。
  <details><summary>代码依据 docker/Dockerfile.hamicore</summary>

  ```diff
  -FROM nvidia/cuda:13.5.0-base-ubuntu22.04@sha256:4df174aaa911425cc8ab5beb6f897dfeafa92f03884c25176db134743f6e3736
  +FROM nvidia/cuda:13.5.1-base-ubuntu22.04@sha256:54a7adf1daad7d948668121eeeb69a8ad244b0f2bea589e729b0472e3a5d4936
  ```
  </details>
- **k8s 客户端和调度框架依赖升一个补丁版**:`k8s.io/api`、`apimachinery`、`client-go`、`component-helpers`、`kube-scheduler`、`kubelet` 都从 v0.37.3 升到 v0.37.4;grpc 从 1.85.0 升到 1.86.0。都是补丁级,不涉及 HAMi 自身 API。
  <details><summary>代码依据 go.mod</summary>

  ```diff
  -	google.golang.org/grpc v1.85.0
  +	google.golang.org/grpc v1.86.0
  -	k8s.io/kube-scheduler v0.37.3
  -	k8s.io/kubelet v0.37.3
  +	k8s.io/kube-scheduler v0.37.4
  +	k8s.io/kubelet v0.37.4
  ```
  </details>
- **cordon e2e 把 `hami.io/device-cordon` 的语义固化为四条可回归的断言(#3697)**。`test/e2e/cordon/test_cordon.go` 按 `vendors` 表分别对 nvidia(`hami.io/node-nvidia-register` / `hami.io/vgpu-devices-allocated`)和 amd 跑测试;没有注册该厂商设备的节点会被 Skip。四条断言如下:
  1. **全部卡被 cordon 时**,调度器必须拒绝 Pod,而且事件里要出现 `"N/N CardCordoned"`,即每张卡都因 cordon 被拒,不能只是部分卡被拒。测试特意写入带空格、空项和未知 id 的注解值(`" id1 , ,id2 ,not-a-gpu,"`),用来锁定 `common.CordonedDevices` 对手写值的容错。
  2. **只留一张卡不 cordon 时**,分配结果必须落在这张卡上(`HavePrefix(free + ",")`)。
  3. **已在运行的 Pod**:cordon 它所在的卡之后,UID、Phase、RestartCount 和分配注解都不变。这证实 cordon 只影响之后的新分配,不驱逐已有 Pod。
  4. **删除调度器 Pod 重启后**,cordon 仍然生效。这说明 cordon 状态来自节点注解,不存在调度器内存里。

  测试注释还说明了一个时序特性:调度器通过 node watch 才看到 cordon,所以 patch 之后的第一个 Pod 可能还会漏判。`until()` 最多重试 5 次。
  <details><summary>代码依据 test/e2e/cordon/test_cordon.go</summary>

  ```diff
  +const cordonAnnotation = "hami.io/device-cordon"
  +var vendors = []vendor{
  +	{"nvidia", "hami.io/node-nvidia-register", "hami.io/vgpu-devices-allocated", "nvidia.com"},
  +	{"amd", "hami.io/node-amd-register", "hami.io/amd-devices-allocated", "amd.com"},
  +}
  ...
  +				allCordoned := fmt.Sprintf("%d/%d CardCordoned", len(ids), len(ids))
  ...
  +			// until places pods until want is happy. The scheduler sees the cordon
  +			// through a node watch, so the first pod after a patch may still miss it.
  ...
  +					gomega.Expect(i).To(gomega.BeNumerically("<", 5), "the scheduler still ignores the cordon after %d pods", i)
  ...
  +				cordon(clientSet, nodeName, " "+strings.Join(ids, " , ,")+" ,not-a-gpu,")
  +				until("all-cordoned", rejected)
  ...
  +			ginkgo.It("leaves a running pod alone when its GPU gets cordoned", func() {
  ...
  +					g.Expect(p.Status.ContainerStatuses[0].RestartCount).To(gomega.BeZero())
  +					g.Expect(p.Annotations[v.allocated]).To(gomega.Equal(before.Annotations[v.allocated]))
  ...
  +			ginkgo.It("keeps the cordon after the scheduler restarts", func() {
  +				cordon(clientSet, nodeName, strings.Join(ids, ","))
  +				restartScheduler(clientSet)
  ```
  </details>
- **NVIDIA mock 用节点注解和 status patch 伪造 4 张 24GiB 的卡,不需要 GPU**。`hack/e2e-nvidia-mock.sh` 只会选择 `providerID` 以 `kind://` 开头、没有伪造 AMD 设备、并且没有真实 NVIDIA 设备的 worker,避免覆盖真实节点的库存。脚本注释说明,AMD 后端每次 sync 都会重新加载节点,同时也会刷新 NVIDIA 的 cordon,可能掩盖缓存过期的问题,所以两家的伪造设备放在不同节点上。`hack/e2e-amd-mock.sh` 新增 `AMD_MOCK_REGISTER_ONLY=true`,设置后只注册设备就退出。CI 工作流 `e2e-cordon-mock.yaml` 在改动 `pkg/device/**`、`pkg/scheduler/**`、`charts/**` 等路径的 PR 上触发。
  <details><summary>代码依据 hack/e2e-nvidia-mock.sh / hack/e2e-amd-mock.sh</summary>

  ```diff
  +# Uses a kind worker without fake AMD GPUs. The AMD backend reloads its node on
  +# every sync, which would also refresh the NVIDIA cordon and hide a stale cache.
  +    | select((.spec.providerID // "") | startswith("kind://"))
  +    | select(.metadata.annotations["hami.io/node-amd-register"] == null)
  +DEVICES=$(jq -nc '[range(4) | {
  +  id: "GPU-nvmock-\(.)", index: ., count: 10, devmem: 24576, devcore: 100,
  +  type: "NVIDIA-NVIDIA GeForce RTX 3090", numa: 0, mode: "hami-core", health: true}]')
  +kubectl --kubeconfig "${KUBE_CONF}" annotate node "${NODE}" "hami.io/node-nvidia-register=${DEVICES}" --overwrite
  ```
  ```diff
  +if [ "${AMD_MOCK_REGISTER_ONLY:-false}" == "true" ]; then
  +  exit 0
  +fi
  ```
  </details>

### 后续发展方向 [AI]
- **调度器 e2e 正在转向"伪造设备注册注解、不依赖真卡"**。上期已有 AMD mock,这期补上 NVIDIA mock。两者的思路相同:直接写 `hami.io/node-*-register` 注解,再 patch 节点的 capacity,只验证 scheduler 和 webhook 的决策。按这个方式,其他厂商后端的调度语义也可以低成本进 CI。目前 `vendors` 表只有 nvidia 和 amd,与 #3431 注释里"只有这两家执行 cordon"一致。证据只覆盖 cordon 场景,没有看到昇腾、寒武纪等厂商的 mock。
- **单卡 cordon 已从"实现"进入"契约"阶段**。"不驱逐存量 Pod""重启调度器后仍有效""容忍手写注解值"现在都由 CI 断言锁定,后续重构 `Fit` 或节点缓存时不能悄悄改变这些语义。**对我们产品的启示**:如果我们的 GPU 池维护或排空原语也走注解或标签,可以参照这四条断言建立回归用例,尤其是"watch 时延导致 patch 后第一个 Pod 漏判"这一点。HAMi 选择在测试里重试来容忍这个时延,没有在调度器里做强一致。证据只覆盖测试代码,调度器本身没有改动。
- **HAMi-core 修复在两天内进入 HAMi 主仓镜像**。HAMi-core 的修复在 12-14 合入,同日就有 dependabot PR 升级子模块。从产品角度看,软切分隔离的修复跟随 HAMi master 的节奏很快;但 v2.11.1 release 还没有包含这些修复,要用上需要等下一个 release,或者自己从 master 构建。证据只覆盖子模块指针和 Dockerfile,没有逐一核对 v2.11.1 tag 的子模块版本。

## 跟踪项
- **更正 superpod label 消费方**:`hami.io/superpodid` 和 `hami.io/rackid` 是 HAMi 在 #3410(e1a2a1c6,2026-11-24)定义的常量 `util.SuperPodIDLabel` 和 `util.RackIDLabel`。在 HEAD 8e4b75ae 中,`pkg/scheduler/superpod.go` 用它们做三件事:构建 task 已落位的超节点集合和首选机架集合;拒绝没有 superpodid 的节点(`SuperpodNodeOutside`);按机架统计可放置的 Pod 数。ascend-device-plugin 在 12-08 定义的常量键名与此完全相同(`internal/server/server.go`)。所以 12-08 那期推断"下一步 HAMi 会出 superpod/rack 亲和",实际上 HAMi 早已具备这一能力。12-13 和 12-15 期的"调度器仍未读取"属于误判,以本期为准。https://github.com/Project-HAMi/HAMi/pull/3410
  <details><summary>代码依据 pkg/util/types.go(#3410 引入)/ pkg/scheduler/superpod.go(HEAD)</summary>

  ```diff
  +	// SuperPodIDLabel is the node label identifying the superpod, usable as podAffinity topologyKey.
  +	SuperPodIDLabel = "hami.io/superpodid"
  +	// RackIDLabel is the optional node label identifying the rack within a superpod.
  +	RackIDLabel = "hami.io/rackid"
  ```
  ```go
  		spid, ok := node.Labels[util.SuperPodIDLabel]
  		if !ok || spid == "" {
  			failedNodes[nodeID] = common.SuperpodNodeOutside
  ```
  </details>
- **Vulkan layer 仍未打包**:子模块已升级,但 `docker/Dockerfile` 在 HEAD 仍然只有 `COPY --from=nvbuild /libvgpu/build/libvgpu.so ...`,没有 `libvgpu_vk.so` 或 implicit layer 的 json 文件。

## 本期无实质改动(折叠)
- Project-HAMi/HAMi-core:f698bbee 无新提交(Release —)
- Project-HAMi/volcano-vgpu-device-plugin:329d42cf 无新提交(Release volcano-vgpu-device-plugin-1.13.0 未变)
- Project-HAMi/ascend-device-plugin:11b04448 无新提交(Release ascend-device-plugin-0.2.2 未变)
- Project-HAMi/HAMi-WebUI:2758050b 无新提交(Release v2.0.0 未变)

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=8e4b75ae6084c8831988361556264e6eb4478802 branch=master release=v2.11.1 scanned=2026-12-16 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f698bbeedb0687d02e14e7363f4d97c5741fc1b4 branch=main release=— scanned=2026-12-16 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=329d42cfa8b118f5a0560a0e56152ef1a423fc19 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-16 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-16 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=2758050b0b43a14adf79822ca2bd4c5847feb555 branch=main release=v2.0.0 scanned=2026-12-16 -->
