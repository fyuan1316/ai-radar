# 昇腾算力栈 diff 雷达 2026-12-13

## 摘要
- **master 上的部署版本整体从 26.2.0 切到 26.3.0**(`b17ab768` + `1d07b57f`):`helm-deploy-tool` 下的伞形 chart、CRD chart 以及 12 个子 chart 的 `version`/`appVersion` 都改成 26.3.0;`values.yaml` 里所有组件的默认镜像 tag 从 `v26.2.0-openeuler24.03` 改成 `v26.3.0-openeuler24.03`(vc-scheduler/controller 是 `v1.9.0-v26.3.0-...`);`build/service_config.ini` 也一起改了。**最新 tag 仍是 `v26.3.0-beta.2`,还没有正式的 26.3.0 tag**。也就是说,现在直接用 master 的 chart 安装会去拉 v26.3.0 镜像,而这个镜像不一定已经发布。
- **ClusterD 一次 19 个文件的质量加固**(!5610,`47d3606a`):主要是三类问题。①并发读写:公共故障码表改成"先建好新表、再加锁整体替换";informer 索引改用 `sync.Map`;`ClearDeletedJobIdList` 删 map 时原本只拿读锁,现在拿写锁;`SaveData` 改成持锁 + 非阻塞发送。②Pod/Node 删除事件:以前收到 `DeletedFinalStateUnknown` 墓碑对象时,类型断言失败会直接 return,这次删除就被漏掉了;现在先解包再处理。③失败后状态被提前推进:`fault-job-info` ConfigMap 更新失败时,以前也会走到"删除成功"分支,现在改为重试;作业统计 ConfigMap 写成功之后才推进 `lastVersion`。**另外,人工隔离的自动解除判定从 `FaultFreeHours != -1` 收紧为 `>= 1`**,配置为 0(未加载或零值)时不再按 0 小时立即解除隔离。
- **文档补上了 Atlas 950 SuperPoD Flex(16 卡/节点、2 个 8P mesh)的调度说明**(`14bf1564`),对应 12-03/04 已经合入的 `chip8-node16-sp` 调度代码;同时新增"超节点/多级调度策略要求同一 PodGroup 内调度约束一致、`minAvailable` 必须等于副本数"的约束说明。presmoke 改成按 k8s 兼容区间选择 Volcano 版本,兼容矩阵里列了 v1.9/v1.12/v1.15。其余 11 个 openFuyao 仓本期都没有新提交。

## 当日重要改变
- mind-cluster [版本跨档(chart 层,不是 release tag)] Helm 伞形 chart 和各子 chart 从 26.2.0 升到 26.3.0,默认镜像 tag 全部改成 v26.3.0;最新 tag 仍是 v26.3.0-beta.2。https://gitcode.com/Ascend/mind-cluster/commit/b17ab7684065cf6129b212c993002a0682cd85b0
- mind-cluster [行为变更] ClusterD `conf.IsReleaseEnable()` 从 `FaultFreeHours != NotRelease(-1)` 改成 `FaultFreeHours >= MinFaultFreeHours(1)`:策略为 0(零值)时,`GetReleaseDuration` 不再返回 0ms,而是返回 -1(不自动解除),人工隔离记录会保留下来。https://gitcode.com/Ascend/mind-cluster/commit/47d3606ab565494111e1e2bb760511e747f1f712
- mind-cluster [行为变更] ClusterD 的 Pod/Node informer 处理删除事件时,先解包 `cache.DeletedFinalStateUnknown`。以前遇到墓碑对象,`podHandler`/`nodeHandler` 的类型断言会失败并直接 return,ClusterD 内存里就会残留已删除的 Pod/Node。https://gitcode.com/Ascend/mind-cluster/commit/47d3606ab565494111e1e2bb760511e747f1f712

## mind-cluster: 4033fb71 -> e57d7675
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/4033fb7135b6556229e7d262ab7076a3f13eb14a...e57d767583221b88b0b71a2d92ec3537f01d1f45 | tag: v26.3.0-beta.2(未变)| commits=14(7 个实质提交 + 7 个 merge)| files=72 | truncated=false
- 读取方式:深度模式。用 python 解析了整区间 compare 的 JSON,读完全部代码文件的完整 patch,以及 presmoke、build、helm 和主要文档的 patch;另外取了 !5610 的 MR 正文,并拉 HEAD 版的 `conf/config.go`、`informer.go`、`publisher.go`、`kube_client.go` 核对了上下文。

### AI 总结重点(源码 diff 为据)

#### 1. ClusterD 质量加固(!5610,`47d3606a`)

- **公共故障码表从"原地清空再逐项填充"改为"构建好新表后加锁整体替换"**。旧代码 `resetPubFaultCodeCache()` 会先把 5 张 map 置空再填,这段时间里,并发调用的 `GetFaultLevelByCode` 可能查到空表(故障被判为"无级别")或者遇上 map 并发读写。现在用 `makeFaultCodeSet` 一次性构建好 `next`,在 `pubFaultCodeMu` 写锁下赋值;读的一侧 `GetFaultLevelByCode` 加了读锁。
  <details><summary>代码依据 component/clusterd/pkg/domain/publicfault/file.go + util.go</summary>

  ```diff
  -	resetPubFaultCodeCache()
  -	// if one fault code corresponds to multiple fault levels, the most severe one will be dealt with
  -	for _, code := range util.RemoveDuplicates(pubFaultCfgFile.FaultCode.SeparateNPUCodes) {
  -		PubFaultCodeCfg.SeparateNPUCodes[code] = struct{}{}
  -	}
  ...
  +	next := pubFaultCodeCache{
  +		SeparateNPUCodes:    makeFaultCodeSet(codes.SeparateNPUCodes),
  ...
  +	pubFaultCodeMu.Lock()
  +	PubFaultCodeCfg = next
  +	pubFaultCodeMu.Unlock()
  ```
  ```diff
   func GetFaultLevelByCode(faultCode string) string {
  +	pubFaultCodeMu.RLock()
  +	defer pubFaultCodeMu.RUnlock()
  ```
  </details>

- **人工隔离的自动解除开关收紧了**。`IsReleaseEnable()` 以前只排除 -1,所以 `FaultFreeHours` 为 0(策略还没加载,或者 release 段缺省时的零值)也算"启用",`GetReleaseDuration()` 会返回 `0 * HoursToMilliseconds = 0`,等于隔离后立即满足解除条件。现在必须 `>= 1` 才算启用。HEAD 版的 `Check()` 本来就只接受 `[1,240]` 或 -1,所以这次改动修的是**校验之外的零值路径**(MR 正文说的是"无有效释放策略时保留隔离记录")。
  <details><summary>代码依据 component/clusterd/pkg/domain/conf/config.go</summary>

  ```diff
   func IsReleaseEnable() bool {
  -	return config.ManuallySeparatePolicy.Release.FaultFreeHours != NotRelease
  +	return config.ManuallySeparatePolicy.Release.FaultFreeHours >= MinFaultFreeHours
   }
  ```
  HEAD 上下文:`MinFaultFreeHours = 1`、`MaxFaultFreeHours = 240`、`NotRelease = -1`;`GetReleaseDuration()` 在 `!IsReleaseEnable()` 时返回 `NotRelease`。
  </details>

- **informer 的删除事件支持墓碑对象,索引表改用 `sync.Map`**。HEAD 版的 `podHandler` 一开头就是 `newObj.(*v1.Pod)`,断言失败直接 `return`;`nodeHandler` 同样如此。以前 watch 断开重连后补发的 `DeletedFinalStateUnknown` 会被丢掉,ClusterD 的 pod/node 存储里就会留下已经删除的对象。现在 `DeleteFunc` 先调 `unwrapDeletedObject`。`indexers` 以前是普通 map,但 `InitACJobInformer` 是 `go` 出去异步执行的,和其他读者并发写同一个 map;现在改成 `sync.Map`。
  <details><summary>代码依据 component/clusterd/pkg/interface/kube/informer.go</summary>

  ```diff
  -	indexers                = make(map[schema.GroupVersionKind]cache.Indexer)
  +	indexers                sync.Map
  ...
  +func unwrapDeletedObject(obj interface{}) interface{} {
  +	deleteNotice, ok := obj.(cache.DeletedFinalStateUnknown)
  +	if ok {
  +		return deleteNotice.Obj
  +	}
  +	return obj
  +}
  ...
   		DeleteFunc: func(obj interface{}) {
  -			podHandler(nil, obj, constant.DeleteOperator)
  +			podHandler(nil, unwrapDeletedObject(obj), constant.DeleteOperator)
  ...
  -	indexers[AcJobGVK()] = acJobInformer.GetIndexer()
  +	indexers.Store(AcJobGVK(), acJobInformer.GetIndexer())
  ```
  </details>

- **gRPC 配置下发的 `ConfigPublisher` 修了两处锁的问题**。`SaveData` 以前不拿锁,先查 `len(sendChan)` 再阻塞发送:通道在两步之间被填满时会卡住;`Stop()` 在两步之间 `close(sendChan)` 时会 panic(靠 recover 兜底)。现在持 `RLock`(和 `Stop()` 的写锁互斥),并改成 `select` 非阻塞发送。`ClearDeletedJobIdList` 对 `sentData` 做 `delete` 时以前只拿 `RLock`,属于并发写 map,现在改成 `Lock`。
  <details><summary>代码依据 component/clusterd/pkg/application/config/publisher.go</summary>

  ```diff
  +	c.lock.RLock()
  +	defer c.lock.RUnlock()
   	if len(c.sendChan) >= chanBufferSize {
  ...
  -	c.sendChan <- &jobDataForChan[T]{jobId: jobId, data: data}
  -	return saved
  +	select {
  +	case c.sendChan <- &jobDataForChan[T]{jobId: jobId, data: data}:
  +		return true
  +	default:
  ...
   func (c *ConfigPublisher[T]) ClearDeletedJobIdList(jobKeyList []string) {
  -	c.lock.RLock()
  -	defer c.lock.RUnlock()
  +	c.lock.Lock()
  +	defer c.lock.Unlock()
  ```
  </details>

- **两处"失败也当成功处理"的问题改成真正重试**。`runRecoverFaultJobInfoCmTask` 在 `UpdateConfigMap` 失败、sleep 1s 之后没有 `continue`,会继续打印"delete jobId ... success"并 `refreshCMIds.Delete(jobId)`,于是故障作业记录留在 `fault-job-info` 里却再也不会重试。现在会在 `constant.RetryTime` 次以内重新 Get 再重试。`JobOutput` 以前在写 ConfigMap 之前就推进了 `lastVersion`,写失败后要等到下一次版本变化才会补写;现在写成功才推进。
  <details><summary>代码依据 component/clusterd/pkg/interface/kube/kube_client.go + statistics/job_output.go</summary>

  ```diff
   		if _, updateErr := UpdateConfigMap(cm); updateErr != nil {
   			hwlog.RunLog.Errorf("update configmap fault-job-info err:%v", updateErr)
   			time.Sleep(time.Second)
  +			continue
   		}
  ```
  ```diff
  -			lastVersion = version
   			cmData := c.buildCmData(curJobStatistic)
   			err := kube.UpdateOrCreateConfigMap(statistics.JobStcCMName, api.DLNamespace, cmData, nil)
   			if err != nil {
   				hwlog.RunLog.Errorf("update or create cm err:%v", err)
  +				continue
   			}
  +			lastVersion = version
  ```
  </details>

- **其他小修**:`SwitchNicTrack` 以前忽略 `getController` 的 exist 返回值,作业未注册时会对 nil 控制器调 `canDoSwitchingNic()`;现在返回 `UnRegistry`。`GetPodsByNodeName` 改为返回每个 Pod 的深拷贝;`JudgeFilterFaultAnnosByJobKey` 补了读锁;`InitPubFaultCMInformer()` 挪到 `addFuncAfterInformer()` 之后(MR 正文说是"先注册回调再启动监听");pingmesh 写文件时 `defer func(file)` 以前按值捕获了 nil 的 `file`,句柄从来不会被关闭,现在改成闭包引用;恢复流程的错误日志补上了 `jobId` 和 `OperateConfigMapError` 错误码。
  <details><summary>代码依据 recover/om_service.go + pingmesh/file_manager.go + main.go</summary>

  ```diff
  -	ctl, _ := s.getController(nics.JobID)
  +	ctl, exist := s.getController(nics.JobID)
  +	if !exist {
  +		msg := fmt.Sprintf("jobId=%s is not registered", nics.JobID)
  +		hwlog.RunLog.Error(msg)
  +		return &pb.Status{Code: int32(common.UnRegistry), Info: msg}, nil
  +	}
  ```
  ```diff
  -	defer func(file *os.File) {
  +	defer func() {
  ...
  -	}(file)
  +	}()
  ```
  ```diff
  -	kube.InitPubFaultCMInformer()
   	kube.InitPodAndNodeInformer()
  ...
   	addFuncAfterInformer()
  +	kube.InitPubFaultCMInformer()
  ```
  </details>

- **MR 正文的说法和 diff 对不上的地方**:正文列了"原子领取作业队列中的待处理操作",但本区间里 `recover/controller.go` 和 `om_controller.go` 的改动**只有错误日志措辞**,没有看到队列领取逻辑的改动。这一项按没有合入处理。

#### 2. Helm/构建版本切到 26.3.0(`b17ab768`、`1d07b57f`)

- `helm-deploy-tool/app/Chart.yaml`、`app-crds/Chart.yaml` 以及各子 chart 的 `version`/`appVersion` 和依赖版本都从 26.2.0 改成 26.3.0;`values.yaml` 把 clusterd / noded / npu-exporter / dpu-exporter / ascend-operator / vc-scheduler / vc-controller-manager / infer-operator / ascend-k8sdeviceplugin / k8s-rdma-shared-dp / ascend-dra 的默认 tag 全部改成 v26.3.0。`helm-deploy-tool/build/build.sh` 打包时用 sed 替换的锚定版本也从 `26\.2\.0` 改成 `26\.3\.0`;如果漏改这一处,打包时就不会替换成实际版本。DRA 的镜像仓库名仍然是 `ascendhub/ascend-dra`,和上期"镜像名不变、二进制改名 npu-kubelet-plugin"的结论一致。CRD chart 只改了版本号,CRD 内容没有变化。
  <details><summary>代码依据 helm-deploy-tool/app/values.yaml + build/build.sh</summary>

  ```diff
     image:
       repository: "swr.cn-south-1.myhuaweicloud.com/ascendhub/ascend-dra"
  -    tag: "v26.2.0-openeuler24.03"
  +    tag: "v26.3.0-openeuler24.03"
  ```
  ```diff
  -  sed -i "s/26.2.0/${ver}/g" "${TOP_DIR}"/app/values.yaml
  +  sed -i "s/26.3.0/${ver}/g" "${TOP_DIR}"/app/values.yaml
  ```
  </details>

#### 3. presmoke:Volcano 按 k8s 兼容区间选择(`2b8edb92`)

- `version_compatibility.K8S_VOLCANO`(k8s 小版本 → volcano 版本的硬编码表,最高只到 1.25)换成了 `VOLCANO_K8S_RANGE`:**v1.9.0 → k8s 1.21–1.29,v1.12.0 → 1.21–1.32,v1.15.0 → 1.24–1.35**。`VolcanoInstaller.get_yaml_path` 改为从兼容区间覆盖当前 k8s 的版本里选最新的一个,没有匹配时直接报错。以前的逻辑只是"新 k8s 选最新版、旧 k8s 选最旧版"。这说明 CI 已经在 1.12/1.15 两个 Volcano 版本上跑冒烟,和 ascend-for-volcano 代码里的 `volcano_v115` 路径对得上。不过 Helm 默认装的 vc-scheduler 仍然是 v1.9.0。
  <details><summary>代码依据 presmoke/tools/component_deploy/version_compatibility.py + deploy_volcano.py</summary>

  ```diff
  -K8S_VOLCANO = {
  -    "v1.16": "volcano-v1.4.0",
  ...
  +VOLCANO_K8S_RANGE = {
  +    (1, 9, 0): ((1, 21), (1, 29)),
  +    (1, 12, 0): ((1, 21), (1, 32)),
  +    (1, 15, 0): ((1, 24), (1, 35)),
   }
  ```
  ```diff
  +            if min_k8s <= k8s_major_minor <= max_k8s:
  +                candidates.append(path)
  +        if not candidates:
  +            raise RuntimeError('no volcano yaml compatible with k8s {} in {}'.format(k8s_version, self.extract_dir))
  ```
  </details>

#### 4. 文档:950 SuperPoD Flex 调度、亲和性约束、kubelet 根目录(`14bf1564`、`f71af2d9`、`31b29245`)

- **Atlas 950 SuperPoD Flex**:单节点 16 卡,分成 2 个 8P mesh(UBC 互联),mesh 之间走 5808 交换机。节点通过 `huawei.com/npu.topology` 注解(`[[0..7],[8..15]]`)声明亲和域。单机任务在 `schedule.mode=soft` 时可以申请 1–16 卡,`hard` 时只能申请 1–8 和 16;分布式任务配置 `schedule_policy=chip8-node16-sp` 时每节点固定 16 卡,`sp-block` 必须是 16 的倍数。调度策略的优先级是:先占满节点,再尽量放在同一个 8P mesh 内(装箱),最后才跨 mesh 兜底。这和 12-03/04 期分析过的 `Chip8Node16Sp` 代码路径一致,本期**只是补文档,没有代码改动**。
  <details><summary>代码依据 docs/zh/scheduling/04_usage/03_basic_scheduling/01_affinity_scheduling/03_ascend_ai_processor_based_affinity.md</summary>

  ```diff
  +|2|优先同8P mesh调度|申请芯片数不超过8时，优先将全部芯片分配到同一个8P mesh内；两个mesh均能容纳时，优先选择剩余可用芯片更少的mesh（装箱原则，尽量保持另一个mesh完整空闲），mesh内按芯片序号升序分配。|
  +|3|跨mesh兜底|soft模式下先尝试在单个8P mesh内密铺，无法满足时（申请9-15个芯片）再跨两个mesh分配；hard模式要求芯片严格限定在同一亲和域内，不支持申请9-15个芯片。|
  ...
  +- 单节点共16个昇腾AI处理器……节点通过`huawei.com/npu.topology`注解声明mesh分组，取值形如`[[0,1,2,3,4,5,6,7],[8,9,10,11,12,13,14,15]]`
  ```
  </details>
- **亲和性调度约束(新增章节)**:使用 `-sp` 超节点策略或 `multilevel` 多级调度时,同一个 PodGroup 内所有 Pod 的 `schedule_policy` / `sp-block` / `ra-block` / `huawei.com/affinity-config` 必须完全一致,并且 `schedule_minAvailable` 必须等于副本数,否则可能出现部分 Pod 已经按拓扑落位、后面的 Pod 却不再满足约束。**这是文档层面的约束,没有看到调度器侧对应的准入校验代码**。
  <details><summary>代码依据 docs/.../02_affinity_scheduling_description.md</summary>

  ```diff
  +## 亲和性调度约束<a name="section_affinity_scheduling_constraints"></a>
  +- 同一PodGroup下的所有Pod必须配置一致的调度约束，不能存在差异。调度约束包括调度策略`huawei.com/schedule_policy`、逻辑超节点大小`sp-block`、逻辑框大小`ra-block`，以及多级调度的层级拓扑约束`huawei.com/affinity-config`。
  +- 任务调度最小副本数（`huawei.com/schedule_minAvailable`）必须等于任务副本数。
  ```
  </details>
- **device-plugin 支持自定义 kubelet 根目录(只改了文档)**:如果 kubelet 用 `--root-dir` 换了根目录,需要把 `pod-resource` 卷的 `hostPath` 改成 `<root>/pod-resources`;`device-plugins` 目录不受 `--root-dir` 影响。分支名虽然叫 `fix/device-plugin-klt-sock-path`,但**本区间没有任何 device-plugin 代码改动**。

### 后续发展方向 [AI]
- **26.3.0 正式发版已经进入收尾阶段**:master 的 chart、默认镜像和构建版本号同一天切到 26.3.0,docs 也在批量把 v26.2.0 改成 v26.3.0;ClusterD/NodeD 这几期都在做质量加固,没有新功能进来。按这个节奏,下一步应该是打 `v26.3.0` 正式 tag 和 `release_v26.3.0` 分支(`build/README.md` 已经写成 `git clone -b release_v26.3.0`)。对我们的启示:如果要跟进昇腾 26.3.0,需要一并评估上期的 DRA 二进制改名、本期 ClusterD 隔离解除语义的变化,以及 Volcano 1.12/1.15 的兼容性。证据只覆盖 master 的版本字符串,**没有核实 v26.3.0 镜像是否已经推到 SWR**。
- **ClusterD 的加固和 12-12 期 NodeD(!5546)是同一种做法**:都在清理"缓存/版本先于副作用推进""失败路径被当成成功""共享 map 无锁"这三类缺陷。可以看出昇腾在发版前系统性地处理控制面的竞态问题。对我们自家故障处理控制器的启示:informer 的 DeleteFunc 必须处理墓碑对象;隔离/解除策略的零值要有明确的语义,不能隐式当作"立即解除"。
- **超节点调度在补"用法契约"**:文档把 PodGroup 内约束一致、`minAvailable == replicas` 写成硬约束,说明调度器目前没有在准入阶段拦截不一致的配置,而是依赖用户自觉遵守。后续可能会补 webhook 或 volcano 插件侧的校验,**本期没有看到相关代码**。

## 盲区核对(本期必做项)
- **PATHPREFIX × `component/` 差集:空**。`contents/component?ref=master` 返回 19 个目录,和命令里的 19 个前缀一致。
- **不带 PATHPREFIX 的全量 compare**(72 个文件,没截断):`docs/zh`(27)、`component/clusterd`(19)、`helm-deploy-tool/app`(12)、`presmoke/tools`(5)、`helm-deploy-tool/app-crds`(4)、`build/*`(3)、`helm-deploy-tool/build`(1)、`.gitcode/workflows`(1)。前缀之外的 `helm-deploy-tool/app-crds`、`helm-deploy-tool/build`、`build/`、`presmoke/tools`、`.gitcode/workflows/scripts/presmoke_execute.sh`(presmoke 复用每日冒烟包的选择逻辑,属于 CI 内部)都读过了,相关结论写在第 2、3 条。
- **顶层目录**(`git/trees/master`):`.devcontainer / .gitcode / .gitee / build / component / docker / docs / helm-deploy-tool / pre-commit / presmoke`,和上期一致。
- **`presmoke/cases` 能力域**:23 个目录,清单和上期完全一致,没有增减;本期的 presmoke 改动都在 `tools/` 下。
- **空壳仓实查**:`openFuyao/compute-fusion` 的 `commits?per_page=3` 仍然只有 `f436b50974 Initial commit (2026-10-23)`,**继续不纳管**。
- 组织清单:2026-12-11 刚复核过,本期不重复。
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
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-13 -->
<!-- ANCHOR repo=mind-cluster sha=e57d767583221b88b0b71a2d92ec3537f01d1f45 tag=v26.3.0-beta.2 scanned=2026-12-13 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=npu-operator sha=67d74bebc19accfa7891f3882491011bab249a1e tag=v26.9.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-13 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=b7139a93f914c5474d50cc99c21f8766cc0e71e3 tag=v26.9.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-13 -->
