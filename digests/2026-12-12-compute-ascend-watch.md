# 昇腾算力栈 diff 雷达 2026-12-12

## 摘要
- **Ascend DRA 的 kubelet 插件改名为 `npu-kubelet-plugin`,二进制、容器名、默认日志文件三处一起换**(!5579):`ascend-dra` → `npu-kubelet-plugin`,DaemonSet 容器名 `plugin` → `npu-kubelet-plugin`,默认日志 `ascend-dra.log` → `npu-kubelet-plugin.log`。release notes 把它列为 26.3.0 的兼容性变化。**`kubectl logs -c plugin`、按旧二进制名做的探活/采集脚本、按旧日志路径做的日志采集都要跟着改**。镜像名 `ascend-dra`、DaemonSet 名、RBAC、DriverName `npu.huawei.com` 都没变。提交标题里写了"prepare multi-process architecture",但 diff 里看不到任何多进程相关代码,PR 正文也写明"不涉及插件架构调整"。
- **NodeD 修了四类会悄悄失效的问题**(!5546):①PingMesh 以前只在启动时初始化一次,驱动没就绪时 `NewManager` 返回 nil,**整个进程生命周期内都不会再做 HCCS 探测**;现在改成 `RunWithRetry`,每 15s 重试一次。②ConfigMap 上报以前是先更新缓存再写 API,写失败后同样的故障信息会被判成"没变化"而不再上报;现在只在写成功后才更新缓存。③`GetFaultConfig` 以前直接返回共享指针,现在返回深拷贝。④删掉一个从来没初始化过的 `configManager`,它的 `Stop()` 原本会在退出时被调用。
- **UB 主机网卡 CNI 修了路由继承的一个问题**(!5612):以前会把整张策略路由表里的**所有**路由都改写成指向被移入容器的网卡,现在只重放原本就属于这张网卡的路由。另外 faultdiag 给 4 条 PyTorch 故障规则补了 `ValueError` 变体(新版 PyTorch 把这类报错从 RuntimeError 换成了 ValueError)。其余 11 个 openFuyao 仓本期都没有新提交。

## 当日重要改变
- mind-cluster [弃用/移除] DRA 端侧二进制 `ascend-dra` 改名 `npu-kubelet-plugin`;容器名 `plugin` 改 `npu-kubelet-plugin`;默认日志改 `/var/log/mindx-dl/ascend-dra/npu-kubelet-plugin.log`;`ascend-common/api.DefaultLogFile` 标为 Deprecated。https://gitcode.com/Ascend/mind-cluster/commit/c324628c376432208b19b4fa4f715b2e67fe5421
- mind-cluster [行为变更] NodeD PingMesh 拿不到设备信息时,从"一次失败就永久不跑"改为每 15s 重试(只针对 `ErrDeviceInfoUnavailable` 这类错误);ConfigMap 上报失败后不再更新缓存,下一轮会重试。https://gitcode.com/Ascend/mind-cluster/commit/dda54d760b8167b0ebfa011d215fc57a14251d56
- mind-cluster [行为变更] ub-host-device-cni 重放策略路由时,跳过 `LinkIndex` 不是本网卡的路由,不再强行改写到被移入的网卡上。https://gitcode.com/Ascend/mind-cluster/commit/7050ac86782889e2134b06621df9edc77f45b0c1

## mind-cluster: 9390e066 -> 4033fb71
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/9390e066bf16ddbb2d8148204eae68f52b842588...4033fb7135b6556229e7d262ab7076a3f13eb14a | tag: v26.3.0-beta.2(未变)| commits=10(5 个实质提交 + 5 个 merge)| files=26 | truncated=false
- 读取方式:深度模式。helper 的 patch 节选每个文件截到 80 行,所以又用 python 解析了整区间 compare 的 JSON,读完了全部 26 个文件的完整 patch,并取了 !5546 / !5579 / !5612 / !5622 的 MR 正文。

### AI 总结重点(源码 diff 为据)

#### 1. DRA kubelet 插件改名 `npu-kubelet-plugin`(!5579,`c324628c`)

- **构建产物、镜像内路径、DaemonSet 容器名和启动命令一起改名**。`build.sh` 的 `dra_name` 和 `-o` 改成 `npu-kubelet-plugin`。两个 Dockerfile 的 COPY/chmod 目标改成 `/usr/local/bin/npu-kubelet-plugin`。`ascend-dra-driver.yaml` 的容器名从 `plugin` 改成 `npu-kubelet-plugin`,命令改成 `exec npu-kubelet-plugin ...`。**镜像 tag 仍然是 `ascend-dra:v6.0.0`**,也就是说镜像名不变、镜像里的二进制换了名字:如果用新构建的镜像,配旧 YAML 里的 `exec ascend-dra`,容器会起不来。
  <details><summary>代码依据 component/ascend-dynamic-resource-allocation/build/ascend-dra-driver.yaml + Dockerfile</summary>

  ```diff
         containers:
  -      - name: plugin
  +      - name: npu-kubelet-plugin
  ...
           image: ascend-dra:v6.0.0
  -        command: ["/bin/bash", "-c", "exec ascend-dra -logLevel=0 --enable-healthz=true --healthz-address=11258 -presetVirtualDevice=true"]
  +        command: ["/bin/bash", "-c", "exec npu-kubelet-plugin -logLevel=0 --enable-healthz=true --healthz-address=11258 -presetVirtualDevice=true"]
  ```
  ```diff
  -COPY ./ascend-dra /usr/local/bin/
  +COPY ./npu-kubelet-plugin /usr/local/bin/
  ...
  -RUN chmod 550 /usr/local/bin/ascend-dra && \
  +RUN chmod 550 /usr/local/bin/npu-kubelet-plugin && \
  ```
  </details>

- **默认日志路径改由 DRA 组件内部常量 `consts.DefaultNPULogFile` 提供**;公共库里的 `api.DefaultLogFile` 保留,但标成 Deprecated(只为兼容 API)。`-logFile` 这个 flag 的默认值跟着切到了新常量。
  <details><summary>代码依据 pkg/consts/consts.go + internal/flags/hwlogging.go + ascend-common/api/default_name.go</summary>

  ```diff
   	DriverName = "npu.huawei.com"
  +	// DefaultNPULogFile is the default log file path of the NPU kubelet plugin.
  +	DefaultNPULogFile = "/var/log/mindx-dl/ascend-dra/npu-kubelet-plugin.log"
  ```
  ```diff
   	flag.StringVar(&l.hwLogConfig.LogFileName,
   		"logFile",
  -		api.DefaultLogFile,
  +		consts.DefaultNPULogFile,
  ```
  ```diff
  -	// DefaultLogFile is the default log file path.
  +	// DefaultLogFile is the legacy default log file path of the DRA component.
  +	// Deprecated: the NPU DRA plugin uses its own default log path; this
  +	// constant is retained for API compatibility.
   	DefaultLogFile = "/var/log/mindx-dl/ascend-dra/ascend-dra.log"
  ```
  </details>

- **release notes 把这次改名列为 26.3.0 的兼容性/升级注意事项**(文件在 PATHPREFIX 之外,是在全量 compare 里看到的)。Helm chart `helm-deploy-tool/app/charts/ascend-dynamic-resource-allocation` 实查过:`templates/main.yaml` 只是对 `yamls/default/**.yaml` 做 `tpl` 渲染,`values.yaml` 只暴露 image/resources/command,所以 chart 会跟着打包进去的 YAML 走,和 PR 里"Helm 不需要改"的说法一致。
  <details><summary>代码依据 docs/zh/release_notes.md</summary>

  ```diff
  +- Ascend DRA 端侧二进制由 `ascend-dra` 更名为 `npu-kubelet-plugin`，容器名同步调整为 `npu-kubelet-plugin`，默认日志文件改为 `/var/log/mindx-dl/ascend-dra/npu-kubelet-plugin.log`。
  ...
  +- Ascend DRA 从 26.3.0 之前版本升级到 26.3.0 及之后版本时，端侧二进制名、容器名和默认日志文件发生变化；依赖旧二进制名、`kubectl logs -c plugin` 或旧日志路径的脚本需同步调整。
  ```
  </details>

#### 2. NodeD 质量加固:PingMesh 重试、上报缓存、配置快照、退出流程(!5546,`dda54d76`)

- **PingMesh 初始化从"启动时只试一次"改成"带重试的后台协程"**。改动前,`createWorkers()` 里调一次 `pingmesh.NewManager`,失败就返回 nil,`main()` 里 `if pingmeshManager != nil` 直接跳过,**这个进程整个生命周期里都没有 HCCS ping mesh**。改动后,`executor.New()` 在 `GetChipBaseInfos` / `GetSuperPodInfo` 失败时会把错误包成 `ErrDeviceInfoUnavailable`;`RunWithRetry` 只对这类错误每 15s 重试一次,其他错误(比如 config/KubeClient 为 nil)直接退出。
  <details><summary>代码依据 component/noded/pkg/pingmesh/controller.go + executor/dev_manager.go + main.go</summary>

  ```diff
  +	initRetryInterval    = 15 * time.Second
  ...
  +func RunWithRetry(ctx context.Context, config *Config) {
  +	for ctx.Err() == nil {
  +		manager, err := newManager(config)
  +		if err == nil {
  +			if ctx.Err() == nil {
  +				manager.Run(ctx)
  +			}
  +			return
  +		}
  +		if !errors.Is(err, executor.ErrDeviceInfoUnavailable) {
  +			return
  +		}
  +		timer := time.NewTimer(initRetryInterval)
  ```
  ```diff
   	chips, err := dm.GetChipBaseInfos()
   	if err != nil {
  -		return nil, err
  +		return nil, fmt.Errorf("get chip base info failed: %w: %w", ErrDeviceInfoUnavailable, err)
  ```
  ```diff
  -	if pingmeshManager != nil {
  -		go pingmeshManager.Run(ctx)
  -	}
  +	go pingmesh.RunWithRetry(ctx, &pingmesh.Config{
  +		ResultMaxAge: resultMaxAge,
  +		KubeClient:   kubeclient.GetK8sClient(),
  +	})
  ```
  </details>

- **`ConfigMapReporter.Report` 改成写成功之后才更新 `nodeInfoCache`,并加了互斥锁**。改动前,缓存在写 API 之前就被覆盖了;一旦 Create/Update 失败或 `deleteHealthyCM` 失败,下一轮同样的故障信息就会被判成"没变化且没到上报周期",一直不重报,要等到周期性全量上报才补上。现在 `deleteHealthyCM` 会返回 error,失败时不推进缓存和 `reportTime`。
  <details><summary>代码依据 component/noded/pkg/reporter/cmreporter/configmap_reporter.go</summary>

  ```diff
  -	c.nodeInfoCache = common.NodeInfoCM{
  +	nodeInfo := common.NodeInfoCM{
  ...
  -		c.deleteHealthyCM()
  +		if err := c.deleteHealthyCM(); err != nil {
  +			return
  +		}
  +		c.nodeInfoCache = nodeInfo
  ...
  +	c.nodeInfoCache = nodeInfo
   	c.reportTime = time.Now()
  ```
  </details>

- **`ConfigTools.GetFaultConfig` 从返回共享指针改为返回深拷贝**。以前调用方拿到指针后,在锁外读写的就是全局配置本身。
  <details><summary>代码依据 component/noded/pkg/common/manager/configmap.go</summary>

  ```diff
   	c.configLock.Lock()
   	defer c.configLock.Unlock()
  -	return c.config
  +	config := &common.FaultConfig{FaultTypeCode: &common.FaultTypeCode{}}
  +	common.DeepCopyFaultConfig(config, c.config)
  +	return config
  ```
  </details>

- **退出流程删掉了 `configManager.Stop()`**。`configManager = &config.FaultConfigurator{}` 是个从来没被初始化的零值对象,却在 `signalCatch` 里被 Stop;PR 正文对这一项的描述是"避免退出时阻塞"。(零值 Stop 具体为什么会阻塞,diff 里没看到它的实现,这里是推断。)
  <details><summary>代码依据 component/noded/main.go</summary>

  ```diff
  -	configManager   = &config.FaultConfigurator{}
  ...
   		cancel()
  -		configManager.Stop()
   		monitorManager.Stop()
  ```
  </details>

- 证据边界:PR 自己写了"新提交(恢复 PingMesh 使用 AutoInit)的流水线结果待核验,真实设备故障恢复及集群场景仍未验证";同时明确**暂不处理** ConfigMap 属主缺失和 gRPC 上报超并发这两个问题(issue 1564)。

#### 3. ub-host-device-cni:策略路由重放只取本网卡的路由(!5612,`7050ac86`)

- `captureHostAddrs` 会按策略规则引用的 table 把**整张表**的路由都列出来(`RouteListFiltered(..., RT_FILTER_TABLE)`)。改动前,`applyHostAddrs` 把这些路由的 `LinkIndex` 一律改写成被移入容器 netns 的网卡。如果这张表里还有主机上其他网卡的路由,就会被错误地指到这张卡上,`RouteAdd` 失败后整个 CNI ADD 也跟着失败。改动后不再改写,遇到 `LinkIndex` 不是本网卡的路由直接跳过。同一提交还删掉了 `ubDeviceIDFromNAD` / `ubAddressForInterfaceName`,在 HEAD 上已经没有调用方,属于死代码清理。
  <details><summary>代码依据 component/ub-host-device-cni/cmd/main.go</summary>

  ```diff
   			if isKernelDerivedRoute(ha.routes[i]) {
   				continue
   			}
  +			if ha.routes[i].LinkIndex != link.Attrs().Index {
  +				// 避免选中非本网卡的路由条目
  +				continue
  +			}
   			// Point the route at the moved interface and re-add it; EEXIST means
   			// the route is already present, so it can be safely skipped.
  -			ha.routes[i].LinkIndex = link.Attrs().Index
   			if err := netlink.RouteAdd(&ha.routes[i]); err != nil && !os.IsExist(err) {
  ```
  </details>
- 推断(未验证):新的判断是拿**主机侧**采到的 `LinkIndex`,去和**目标 netns 里**同一张网卡的 ifindex 比较。这依赖于网卡移入 netns 后 ifindex 不变。Linux 通常会保留 ifindex,但如果目标 ns 里这个编号已被占用,网卡会被重新编号,此时这张卡的路由会被**全部静默跳过**,而不是报错。另外,保留下来的注释"Point the route at the moved interface"已经和现在的逻辑对不上了。

#### 4. faultdiag 知识图谱:PyTorch 4 条规则补 `ValueError` 变体(!5622,`9f05070c`)

- `AISW_PyTorch_Init_04`(process group 重复初始化)、`AISW_PyTorch_Model_04`(rank 不在 group 里)、`AISW_PyTorch_Train_03`(tensor dtype 不一致)、`AISW_PyTorch_Train_04`(参数类型不对)这 4 条规则的 `regex.in`,从单组 AND 关键字改成多组 OR,新增了 `ValueError:` 开头和 `Invalid process group specified` 等匹配形态。基线里 `in` 字段已经有 420 处用的是嵌套列表写法,所以这次不需要改解析器。
  <details><summary>代码依据 component/ascend-faultdiag/src/ascend_fd/configuration/kg-config.json</summary>

  ```diff
  -                "in": ["Running broadcast on global rank","which does not belong to the given group"]
  +                "in": [
  +                    ["Running broadcast on global rank","which does not belong to the given group"],
  +                    ["ValueError:", "Global rank", "is not part of group"],
  +                    ["ValueError:", "Invalid process group specified"]
  +                ]
  ```
  </details>

#### 5. 工程面:开源目录布局补上运维 Agent / 故障诊断三组件(`d859a6d3`)

- `.gitcode/opensource-repo-layout.yaml` 新增 `ascend-clusterops-agent`、`ascend-faultdiag`(含 `toolkit_src`)、`ascend-faultdiag-online` 三个组件的 source/build/test/docs 分类。这接着上期"布局从排除式改成白名单式"的改动:上期的白名单漏了这三个 Python/Go 诊断组件,这次补齐了。

### 后续发展方向 [AI]
- **DRA 驱动在向上游 DRA 生态的命名习惯靠拢**(`<device>-kubelet-plugin`,和 NVIDIA 的 `gpu-kubelet-plugin` 同一种形态),而镜像名和 DriverName 都没动,说明只改了端侧形态,没有重做协议面。标题里"prepare multi-process architecture"如果是真的,后面应该会拆出 controller 或其他独立进程(比如 compute-domain 类的控制器)。但**本期 diff 里没有任何拆进程的代码**,PR 正文也否认了架构调整,所以这条只能作为观察项。对我们的启示:如果我们的底座要纳管昇腾 DRA,运维脚本和日志采集最好按 DaemonSet 名/镜像名定位,不要依赖容器名和二进制名。
- **NodeD 这期和上期 device-plugin 的质量整治是一个套路**,都在清"启动时一次性失败就永久失效"和"缓存先于副作用更新"两类缺陷(分支名 `codex/issue-1564-noded-quality`)。对我们同类节点 agent 的启示:探测器初始化要能重试,上报缓存要在写成功之后才推进。证据只覆盖本期 4 项,issue 1564 里剩下的 ConfigMap 属主和 gRPC 并发问题**明确还没处理**。
- **UB 容器网络(ub-host-device-cni)还在打磨主机网络继承的边界情况**:接着 11-28 的 NAD 拆分、12-11 的 Helm 化 NAD,这次修多网卡共用策略路由表的场景。只看了 CNI 一侧,**没看到配套的 e2e 或 presmoke 用例变化**。

## 盲区核对(本期必做项)
- **PATHPREFIX × `component/` 差集:空**。`contents/component?ref=master` 返回 19 个目录,和命令里的 19 个 component 前缀完全对齐。
- **不带 PATHPREFIX 的全量 compare**(26 个文件,没截断):`component/ascend-dynamic-resource-allocation`(9)、`component/noded`(9)、`docs/zh`(3)、`component/ub-host-device-cni`(2)、`.gitcode/opensource-repo-layout.yaml`(1)、`component/ascend-common`(1)、`component/ascend-faultdiag`(1)。前缀之外只有 `docs/zh` 和 `.gitcode`,都已经读过,写在上面第 1、5 条。
- **顶层目录**(`git/trees/master`):`.devcontainer / .gitcode / .gitee / build / component / docker / docs / helm-deploy-tool / pre-commit / presmoke`,和上期一致。
- **`presmoke/cases` 能力域**:本期 compare 里没有 presmoke 改动。目录清单是 `affinity_scheduling / ascend_operator_collective_communication / basic_inference / basic_scheduling / basic_training / build / checkpoint_acceleration / component_apply / component_performance / component_startup / compute_partitioning / container_mount / container_snapshot / device_discovery / elastic_scaling / elastic_training / fault_detection / fault_recovery / hierarchical_scheduling / inference_fault_rescheduling / resource_monitoring / testcases / tidal_scheduling`。和上期列出的能力域相比,多出的 `container_mount`、`build`、`testcases` 是上期没列全的,不是新增(本期没有 presmoke 提交)。
- **空壳仓实查**:`openFuyao/compute-fusion` 的 `commits?per_page=3` 仍然只有 `f436b50974 Initial commit (2026-10-23)`,**继续不纳管**。
- 组织清单:2026-12-11 刚复核过(130 仓),本期不重复。
- **已知盲区(没变)**:GitCode compare 只跟默认分支。

## 本期无实质改动(折叠)
<details><summary>11 个仓,全部无新提交(base == HEAD)</summary>

- `npu-operator`:无新提交(`67d74beb`)
- `npu-container-toolkit`:无新提交(`c720a3b8`)
- `npu-driver-installer`:无新提交(`bd1b2a9e`)
- `vNPU`:无新提交(`4bfe84fd`)
- `npu-node-provision`:无新提交(`717ef777`)
- `npu-dra-plugin`:无新提交(`4f20ad9b`)
- `npu-feature-discovery`:无新提交(`4ba6e58e`)
- `volcano-ext`:无新提交(`0f265f98`)
- `ub-network-device-plugin`:无新提交(`b7139a93`)
- `ub-network-bandwidth-operator`:无新提交(`d4ee1a47`)
- `equivalent-compute-unit`:无新提交(`25666bcf`)
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-12 -->
<!-- ANCHOR repo=mind-cluster sha=4033fb7135b6556229e7d262ab7076a3f13eb14a tag=v26.3.0-beta.2 scanned=2026-12-12 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=npu-operator sha=67d74bebc19accfa7891f3882491011bab249a1e tag=v26.9.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-12 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=b7139a93f914c5474d50cc99c21f8766cc0e71e3 tag=v26.9.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-12 -->
