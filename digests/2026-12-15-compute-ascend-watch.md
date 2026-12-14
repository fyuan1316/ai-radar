# 昇腾算力栈 diff 雷达 2026-12-15

## 摘要

- **openFuyao NPU 全栈打出 `v26.12.0-rc.1`**:12-13 那期 8 个仓的最新 tag 还是 `v26.9.0`/`v26.6.0`,本期全部变成 `v26.12.0-rc.1`(`tags` 端点只有 5~6 个 tag、无分页,`v26.12.0-rc.1` 在 index=0,排除"上期漏读"),同时每仓都出现 `release-26.12.0-rc.1` 分支。RC 的内容就是 master 快照 + 一条 `chore: bump version to 26.12.0-rc.1`(chart `version`/`appVersion` 从 `0.0.0-latest` 改成 `26.12.0-rc.1`、镜像 tag 从 `latest` 钉死),**12 月在 master 上合的几条改动没进 RC**。
- **mind-cluster 本期是"安全加固 + 故障码重分桶"**:device-plugin 把 4 个故障码从 `RestartNPUCodes` 降到 `NotHandleFaultCodes`(不再重启卡)、`4C2FA00D` 升到 `RestartBusinessCodes`、`81078607` 改判亚健康,并把 `80C98008` 从 `FaultFrequency`(24h 内 2 次→人工隔离)规则里摘掉;clusterops-agent 的 gRPC 上传面补了名字白名单 + 路径越界断言 + 入站 NetworkPolicy,faultdiag 的 tar/zip 解压补了逐成员路径穿越校验。mindio TTP 新增 `TTP_ENABLE_STARTUP_HEARTBEAT_GUARD` 启动期心跳保护与心跳周期/超时环境变量。
- **ECU(算力等效单元)这期是大跃迁**:新增 `proto/resourceview/v1` gRPC 契约,把资源视图拆成独立的 `ecu-atlas` Deployment,manager 侧按 `ECU_ATLAS_ADDR` 支持**单集群 RemoteBuilder / 多集群 MultiBuilder 并发聚合**,并落地了节点分组索引、双队列结果缓存(QuickQueue/FullQueue + LRU)、拓扑感知分片与 P/D 异构同 zone 策略。这是本期和我们"多厂商统一计量 + 跨池调度"最直接相关的一块。

## 当日重要改变

- npu-operator / npu-container-toolkit / npu-dra-plugin / npu-feature-discovery / vNPU / ub-network-device-plugin / npu-driver-installer / npu-node-provision [版本跨档] 8 仓最新 tag 从 `v26.9.0`(node-provision 为 `v26.6.0`)跨到 `v26.12.0-rc.1`,并新增 `release-26.12.0-rc.1` 分支。https://gitcode.com/openFuyao/npu-operator/commit/0e11abab073e030d08d2a7399c226bc095aa5fe1
- equivalent-compute-unit [新能力][架构方向] 新增 `proto/resourceview/v1/resourceview.proto` + `internal/resourceview/{grpc_server,remote_view,multi_builder}.go` + `cmd/atlas/main.go` + `charts/ecu/templates/atlas-{deployment,service}.yaml`,资源视图成为独立 gRPC 服务并支持多集群聚合。https://gitcode.com/openFuyao/equivalent-compute-unit/commit/5f6b90863b1b128dc6295d46361da3d1d80d37b6
- equivalent-compute-unit [新能力] 新增 `internal/scheduling`(标签/事件/分片类型)、`internal/resourceview/group`(节点分组索引)、`internal/resourceview/topology`(分片 + P/D 同 zone 策略)、`internal/optimizer/cache/{lru,queue,manager}.go`(双队列结果缓存)四个新 package。https://gitcode.com/openFuyao/equivalent-compute-unit/commit/5f6b90863b1b128dc6295d46361da3d1d80d37b6
- mind-cluster [弃用/移除] `faultCustomization.json` 的 `FaultFrequency` 规则里删除 `80C98008`,该码不再在 24h 内出现 2 次后升级为 `ManuallySeparateNPU`。https://gitcode.com/Ascend/mind-cluster/commit/dd6e3688
- mind-cluster [弃用/移除] `npu-exporter` 删除 `collector_for_roce.go` 里重复的 `descRxECNNum` 上报(同一 desc+label 一次采集推两次)。https://gitcode.com/Ascend/mind-cluster/commit/13c95f85

## mind-cluster: e57d7675 -> ae80d213

- 比较:`e57d767583221b88b0b71a2d92ec3537f01d1f45..ae80d213` | tag: `v26.3.0-beta.2` | commits=40(20 个实质提交 + 20 个 merge) | truncated=false
- 读取方式:深度模式。用 python 解析整区间 compare 的 JSON(不带 PATHPREFIX 共 165 文件、未截断),读完 `component/` 下全部非测试代码文件的完整 patch;另外按 HEAD 拉了 `faultCode.json`(取各故障桶的起始行号,确认 hunk 落在哪个数组)、`faultCustomization.json`、`npu-exporter/cmd/npu-exporter/main.go`(核对 `-cacheSize` flag 是否本来就存在)。

### AI 总结重点(源码 diff 为据)

#### 1. device-plugin:4 个故障码从"重启 NPU"降为"不处理",1 个升为"重启业务",1 个改判亚健康

`faultCode.json` 的桶在 HEAD 版的行号为 `NotHandleFaultCodes`(L2)、`RestartRequestCodes`(L19)、`RestartBusinessCodes`(L25)、`FreeRestartNPUCodes`(L30)、`RestartNPUCodes`(L35)、`SeparateNPUCodes`(L54),据此判定本期三处 hunk 的归属:

- `81B78004`、`81B58002`、`81AF8004`、`81B38009` 四个码从 `RestartNPUCodes` 搬到 `NotHandleFaultCodes` —— 这四个码出现时**不再触发整卡重启**,device-plugin 直接忽略。
- `4C2FA00D` 从 `NotHandleFaultCodes` 搬到 `RestartBusinessCodes` —— 从"忽略"升级为"重启业务容器"。
- `81078607` 从 `NotHandleFaultCodes` 搬到 `SubHealthFaultCodes` —— 从"忽略"改成打亚健康标记(影响调度规避,不杀任务)。

  <details><summary>代码依据 component/ascend-device-plugin/build/faultCode.json</summary>

  ```diff
  @@ -13,8 +13,8 @@   (NotHandleFaultCodes,起始 L2)
  -    "81B38010","81078607","4C2FA00D","80A58005","80B18005","81618005","81718005","81C38004","81C38009","81CD8005",
  -    "81B78005","80F78009"
  +    "81B38010","80A58005","80B18005","81618005","81718005","81C38004","81C38009","81CD8005",
  +    "81B78005","80F78009","81B38009","81B78004","81B58002","81AF8004"
  @@ -25,7 +25,7 @@   (RestartBusinessCodes,起始 L25)
  -    "B406000D","B4060014","B4060010","B4060011","80E01801","81B38002"
  +    "B406000D","B4060014","B4060010","B4060011","80E01801","81B38002","4C2FA00D"
  @@ -47,9 +47,9 @@   (RestartNPUCodes,起始 L35)
  -    "81AF8008","81AF8000","80E58008","80E58E05","81B58002","80D38001",... "81B38009","81B78004","80A18004",...
  +    "81AF8008","81AF8000","80E58008","80E58E05","80D38001",... "80A18004",...
  @@ -100,6 +100,6 @@   (SubHealthFaultCodes)
  -    "81B18605","110000002","020000002","80E18406"
  +    "81B18605","110000002","020000002","80E18406","81078607"
  ```
  </details>

- 同时 `80C98008` 从 `faultCustomization.json` 的第一条 `FaultFrequency` 规则(`TimeWindow: 86400`、`Times: 2`、`FaultHandling: ManuallySeparateNPU`)里被摘掉。它仍留在 `faultCode.json` 的 `RestartRequestCodes` 里,所以行为从"第 2 次出现就进人工隔离、要人工介入才能回池"变成"每次都只发重启请求、不再累计升级"。中英文档 `03_chip_faults.md` 的示例 JSON 同步删了这个码。

  <details><summary>代码依据 component/ascend-device-plugin/build/faultCustomization.json</summary>

  ```diff
   {
     "FaultFrequency": [
       {
         "EventId": [
  -        "80BB8008","80BD8000","80BD8008","80C78008","80C98008","80CB8008","80CD8008","80CF8008","80D98008",
  +        "80BB8008","80BD8000","80BD8008","80C78008","80CB8008","80CD8008","80CF8008","80D98008",
         ],
         "TimeWindow": 86400,
         "Times": 2,
         "FaultHandling": "ManuallySeparateNPU"
  ```
  </details>

> 这是本 task 第 N 次看到"自动扫描 FC-xxxxxxxx"批量改桶(本期提交标题 `fix(device-plugin): 【自动扫描FC-20261207】迁移 3 个故障码到正确恢复策略桶`)。**对我们产品的启示**:昇腾侧的"故障码 → 恢复动作"映射是**随版本漂移的数据文件**,不是稳定契约;如果我们在自家故障自愈里硬编码了码表或者按"重启卡/隔离卡"做 SLA 承诺,每次跟版都要 diff 这两个 JSON。

#### 2. clusterops-agent:上传面从"信任流里的字段"改成"白名单校验 + 路径越界断言 + 期望节点校验"

`agent-core/upload.py` 的 `UploaderServicer.Upload` 之前直接拿 gRPC 流首帧的 `namespace/job/node/host_ip` 拼目录;本期加了三层:

- `_checked_name()` 用 `^[a-z0-9]([-a-z0-9.]{0,251}[a-z0-9])?$` 校验 k8s 风格名字,`_checked_host_ip()` 用 `ipaddress.ip_address()` 校验(空值允许,回落节点名),不合规直接 `INVALID_ARGUMENT` abort。
- 新增 `node not in tracker.get(ns, job)["expected"]` 的来源校验 —— **只有本次诊断派发过的节点才能上报**,tracker 里查不到也拒。
- `_path_under()` 用 `realpath` 比对前缀,作为纵深防御再断言 tar 落点与 `worker-<node>` 解压目录没跑出 job 目录。

  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/upload.py</summary>

  ```diff
  +_NAME_RE = re.compile(r"^[a-z0-9]([-a-z0-9.]{0,251}[a-z0-9])?$")
  +def _path_under(base, *parts: str, context) -> Path:
  +    base_real = os.path.realpath(os.fspath(base))
  +    target = os.path.realpath(os.path.join(base_real, *parts))
  +    if target != base_real and not target.startswith(base_real + os.sep):
  +        _reject_upload(context, "path", "/".join(parts))
  +    return Path(target)
  @@
  -        ns = first.namespace or "default"
  -        if not is_diag_active(first.job, ns):
  +        ns = _checked_name(first.namespace or "default", "namespace", context)
  +        job = _checked_name(first.job, "job", context)
  +        node = _checked_name(first.node, "node", context)
  +        host_ip = _checked_host_ip(first.host_ip, context)
  +        if not is_diag_active(job, ns):
  @@
  +        if node not in (tracker.get(ns, job) or {}).get("expected", ()):
  +            context.abort(grpc.StatusCode.INVALID_ARGUMENT, "node not expected for this diagnosis")
  @@
  -        tar_path = (job_dir / f"parse-result-{ns}-{first.job}-{first.host_ip or first.node}.tar.gz")
  -        worker_dir = (job_dir / "diag-input" / f"worker-{first.node}")
  +        tar_path = _path_under(job_dir, f"parse-result-{ns}-{job}-{host_ip or node}.tar.gz", context=context)
  +        worker_dir = _path_under(job_dir, "diag-input", f"worker-{node}", context=context)
  ```
  </details>

- 配套在 `build/agent-core.yaml`、`build/node-collector.yaml` 各加了一条 **Ingress-only NetworkPolicy**:agent-core 的 9710 只放行带 `app: node-collector` 标签的 Pod,9743(WebUI HTTPS/NodePort 30443)保持开放靠 token 认证,**9700 完全不放行**;node-collector 的 9720 只放行 agent-core。注释里写明 9700 的 `kubectl` 插件走 kubelet 发起的 port-forward、源地址是节点 IP,按 NetworkPolicy 规范节点自身流量始终放行,所以插件不受影响 —— 等于把 9700 的暴露面收窄到只剩受 RBAC 管控的 port-forward。

  <details><summary>代码依据 component/ascend-clusterops-agent/build/node-collector.yaml</summary>

  ```diff
  +apiVersion: networking.k8s.io/v1
  +kind: NetworkPolicy
  +metadata:
  +  name: node-collector
  +  namespace: mindx-dl
  +spec:
  +  podSelector:
  +    matchLabels:
  +      app: node-collector
  +  policyTypes:
  +  - Ingress
  +  ingress:
  +  - from:
  +    - podSelector:
  +        matchLabels:
  +          app: agent-core
  +    ports:
  +    - port: 9720
  +      protocol: TCP
  ```
  </details>

#### 3. faultdiag:解压路径穿越的真修复(逐成员校验 + 跳链接/设备文件 + Py3.12 data filter)

`ascend_fd_tk/utils/compress_tool.py` 原来 zip 走 `zip_ref.extractall()`、tar 走"只跳过 sym/hard link 但仍 `tar.extract(member)`",都没校验成员落点。本期新增 `_is_within_directory()`(`os.path.commonpath` 比对,`ValueError`→视为越界),zip 改逐 `namelist()` 成员校验后单个 `extract`,tar 额外跳过 `isdev()/isfifo()`,并在 Python 3.12+ 上传 `filter="data"`。

  <details><summary>代码依据 component/ascend-faultdiag/toolkit_src/ascend_fd_tk/utils/compress_tool.py</summary>

  ```diff
  +    @staticmethod
  +    def _is_within_directory(directory: str, target: str) -> bool:
  +        directory = os.path.abspath(directory); target = os.path.abspath(target)
  +        try:
  +            return os.path.normcase(os.path.commonpath([directory, target])) == os.path.normcase(directory)
  +        except ValueError:
  +            return False
  @@ zip 路径
  -                zip_ref.extractall(extract_to)
  +                base_dir = os.path.abspath(str(extract_to))
  +                for name in zip_ref.namelist():
  +                    member_path = os.path.join(base_dir, name)
  +                    if not CompressTool._is_within_directory(base_dir, member_path):
  +                        DIAG_LOGGER.warning("跳过越界归档成员（绝对路径或路径穿越）：%s", name)
  +                        continue
  +                    zip_ref.extract(name, str(extract_to))
  @@ tar 路径
  +                extra_kwargs = {"filter": "data"} if hasattr(tarfile, "data_filter") else {}
  +                    if member.isdev() or member.isfifo():
  +                        DIAG_LOGGER.warning("跳过设备/FIFO 类型归档成员：%s", member.name)
  +                        continue
  +                    member_path = os.path.join(base_dir, member.name)
  +                    if not cls._is_within_directory(base_dir, member_path):
  +                        continue
  -                    tar.extract(member, path=str(extract_folder))
  +                    tar.extract(member, path=str(extract_folder), **extra_kwargs)
  ```
  </details>

- 同一方向的小功能:`parse/parser_saver.py` 的 `LCNELogSaver` 新增 `collect_log_zip_log()`,目录里遇到 `log.zip` 会解出其中的 `log.log` 再入 `lcne_log_list`(提交标题"【反合】lcne日志也需要解析log.zip格式的文件")。注意它是用 `zipfile.open(info)` + `copyfileobj` 写到 `dirname(zip)/log.log`,**只按 basename 匹配、没做落点校验**,和上面那个加固不是同一处代码。

#### 4. npu-exporter 质量加固第二批:`-cacheSize` 这个 flag 之前根本没生效

`cmd/npu-exporter/main.go` HEAD 版 L435 就有 `flag.IntVar(&cacheSize, "cacheSize", ...)`、L334 还有 `checkCacheSize()` 做区间校验,但 L231/L256 两处实际传的都是 `limiter.DefaultCacheSize` —— 用户调了这个参数、校验也过了,**值被丢掉**。本期两处都改成 `cacheSize`,并在 `ascend-common` 侧把 `NewLimitHandlerV2` 里的 `cache.New(DefaultCacheSize)` 改成 `cache.New(conf.CacheSize)`。

  <details><summary>代码依据 component/npu-exporter/cmd/npu-exporter/main.go + component/ascend-common/common-utils/limiter/limit_handler.go</summary>

  ```diff
  -		CacheSize:        limiter.DefaultCacheSize,
  +		CacheSize:        cacheSize,
  @@
  -	limitLs, err := limiter.LimitListener(ln, limitTotalConn, limitIPConn, limiter.DefaultCacheSize)
  +	limitLs, err := limiter.LimitListener(ln, limitTotalConn, limitIPConn, cacheSize)
  @@ limit_handler.go NewLimitHandlerV2
  -	h.ipCache = cache.New(DefaultCacheSize)
  +	h.ipCache = cache.New(conf.CacheSize)
  ```
  </details>

- 另外三处都是"采集循环在退出路径上会卡住/泄漏"的修法:
  - `StartContainerInfoCollect` 与 `InitCardInfo` 的 ticker 等待从裸 `<-ticker.C` 改成 `select { case <-ctx.Done(): return; case _, ok := <-ticker.C: ... }` —— 之前 ctx 取消时 goroutine 要等到下一个 tick 才可能退出。
  - `collectPluginMetricsFor` 与 `GetContainerNPUInfo` 把 `time.After(...)` 换成 `timer := time.NewTimer(...); defer timer.Stop()` —— `time.After` 在循环里每轮留一个到期前不回收的 timer。
  - `RuntimeOperatorTool.criVersion` 加了 `criVersionAtomic atomic.Value` + `getCriVersion()/setCriVersion()`,CRI v1→v1alpha2 回退时的版本写入不再是裸字段读写(旧字段保留做兜底读)。

  <details><summary>代码依据 component/npu-exporter/collector/common/npu_collector.go + collector/container/runtime_ops.go</summary>

  ```diff
  +		timer := time.NewTimer(maxCollectTimeout)
  +		defer timer.Stop()
   		select {
   		case <-resultChan:
   			continue
  -		case <-time.After(maxCollectTimeout):
  +		case <-timer.C:
  @@
  -				if _, ok := <-ticker.C; !ok {
  -					logger.Errorf(tickerFailedPattern, npuListCacheKey)
  +				select {
  +				case <-ctx.Done():
   					return
  +				case _, ok := <-ticker.C:
  +					if !ok {
  +						logger.Errorf(tickerFailedPattern, npuListCacheKey)
  +						return
  +					}
   				}
  @@ runtime_ops.go
  +	criVersionAtomic atomic.Value
  +}
  +func (operator *RuntimeOperatorTool) getCriVersion() string {
  +	if version, ok := operator.criVersionAtomic.Load().(string); ok {
  +		return version
  +	}
  +	return operator.criVersion
  +}
  ```
  </details>

- `collector/metrics/collector_for_roce.go` 删掉重复一行 `doUpdateMetric(ch, ts, statInfo.RoceEcnDBNum, cardLabel, descRxECNNum)` —— 同一个 desc+label 组合一次采集推两次,Prometheus 侧会看到重复样本。`plugins/README.md` 里的 dcmi 插件示例也把 `dlclose(dcmiHandle)` 改成先置空句柄与函数指针再 `dlclose(handle)`(防重复卸载/悬垂调用),这只是文档里的参考实现。

#### 5. mindio TTP:新增"启动期心跳保护"开关,心跳周期/总超时从硬编码变成环境变量

这是本期 mind-cluster 里最成体系的一块(C++ + Python + 文档一起改),解决的是"大作业启动期注册拥塞 / DataLoader 拉 worker 导致心跳迟到,被 Controller 当成故障"。

- **协议层**:`common_constants.h` 的 `MsgOpCode` 枚举新增 `TTP_MSG_OP_HEARTBEAT_READY`(插在 `TTP_MSG_OP_BUTT` 之前,字符串表同步补),Controller 的 `TcpServerInit()` 把它注册到同一个 `HandleHeartBeat` handler。
- **Processor 侧**:新增 `Processor::ReportTrainReady()`(非 rank 0 或开关关闭直接返回 TTP_OK,否则要求 Processor 已 running,`trainReady_.exchange(true)`),`HeartbeatSend()` 之后按 `trainReady_` 决定发 `TTP_MSG_OP_HEARTBEAT_READY` 还是普通 `TTP_MSG_OP_HEARTBEAT_SEND`。
- **Controller 侧**:`UpdateStatus()` 多了 `trainReady` 形参,首次收到就绪心跳时把 `steadyStartTimeMs_` 置为该次 `lastUpdateTime`;`CheckTrainStatus()` 多了 `normalMonitoring` 形参,开关开启且 `steadyStartTimeMs_ == 0` 时**整体跳过超时判定**(只打一次 deferred 日志),就绪后所有 rank 的 `lastUpdate` 取 `max(status.lastUpdateTime, steadyStartTimeMs_)`,即从切换时刻重新起算。
- **就绪消息做了来源校验**:`HandleHeartBeat` 对 `TTP_MSG_OP_HEARTBEAT_READY` 断言 `rank == 0`,并用新增的 `AccTcpRequestContext::IsFrom(link)` 核对这条消息确实来自 `rankLinkMap_[0]`(热切换期间走 `rankLinkMapTmp_`),防止别的 rank 伪造就绪。
- **心跳节拍可配**:原来 `constexpr uint32_t TIME_CHECKER_INTERVAL = 2000`(ms)被删,改成成员 `heartbeatIntervalMs_`,由 `TTP_HEARTBEAT_INTERVAL_SEC`(默认 `TTP_SLEEP_TIME`=2s)与 `TTP_HEARTBEAT_TIMEOUT_SEC`(默认 interval×4)在 `Initialize()` 时算出;`HEARTBEAT_PERIODS = HEART_BEAT_MAX_LOSS + 1 = 4`。`SelectLockStep()`、`SelectErrorRanks()` 里的除数也跟着从常量换成 `heartbeatIntervalMs_`。
- 配套把 `PthreadTimedwait` 从只有 `PthreadTimedwaitSecs` 扩成 `PthreadTimedwaitMillis`(秒版转调毫秒版),`NormalCallback()`/`DowngradeRunning()`/`PauseWait()` 的等待粒度改成毫秒;`PauseWait()` 的循环条件从"累加 waitTimes"改成 `steady_clock` 绝对 deadline 且带 `isStopped_` 检查,`Destroy()` 里补 `pthreadTimeChecker_.PthreadSignal()` 让等待线程立即醒来。

  <details><summary>代码依据 component/mindio/tft/src/csrc/framework/controller/controller.cpp</summary>

  ```diff
  -constexpr uint32_t TIME_CHECKER_INTERVAL = 2000;  // unit:ms
  +constexpr uint32_t HEARTBEAT_PERIODS = HEART_BEAT_MAX_LOSS + 1;
  +constexpr int64_t MILLISECONDS_PER_SECOND = 1000;
  +constexpr EnvVarValue HeartbeatIntervalSec = {.minVal = 1, .maxVal = UINT32_MAX / HEARTBEAT_PERIODS,
  +    .defaultVal = TTP_SLEEP_TIME};
  @@ Initialize()
  +    const auto intervalSec = GetEnvValue2Uint32("TTP_HEARTBEAT_INTERVAL_SEC", ...);
  +    const auto timeoutSec = GetEnvValue2Uint32("TTP_HEARTBEAT_TIMEOUT_SEC", 1, UINT32_MAX,
  +        intervalSec * HEARTBEAT_PERIODS);
  +    heartbeatIntervalMs_ = timeoutSec * MILLISECONDS_PER_SECOND / HEARTBEAT_PERIODS;
  +    startupHeartbeatGuard_ = IsStartupHeartbeatGuardEnabled();
  @@ CheckTrainStatus(bool normalMonitoring)
  +    const bool guarded = normalMonitoring && startupHeartbeatGuard_;
  +    const bool checkTimeout = !guarded || steadyStartTimeMs_ != 0;
  +    const int64_t startTime = guarded ? steadyStartTimeMs_ : 0;
  @@
  -        if ((curTime - (status.lastUpdateTime)) / TIME_CHECKER_INTERVAL > HEART_BEAT_MAX_LOSS) {
  +        const int64_t lastUpdate = std::max(status.lastUpdateTime, startTime);
  +        if (checkTimeout && (curTime - lastUpdate) / heartbeatIntervalMs_ > HEART_BEAT_MAX_LOSS) {
               status.data_aval = TTP_STATUS_ABNORMAL;
  +        } else if (!checkTimeout && !startupTimeoutLogged_ && curTime - lastUpdate >= timeoutMs) {
  +            startupTimeoutLogged_ = true;
  @@ HandleHeartBeat()
  +    if (context.MsgType() == TTP_MSG_OP_HEARTBEAT_READY) {
  +        TTP_ASSERT_RETURN(originHeartBeatMsg->rank == 0, TTP_ERROR);
  +        const auto &links = hotSwitch ? rankLinkMapTmp_ : rankLinkMap_;
  +        auto it = links.find(0);
  +        TTP_ASSERT_RETURN(it != links.end() && context.IsFrom(it->second), TTP_ERROR);
  +        if (UpdateStatus(originHeartBeatMsg, true) != TTP_OK) {
  ```
  </details>

- Python 侧 `framework_ttp` 导出新 API `tft_report_train_ready()`,`tft_exception_handler` 装饰器在首次调训练函数前、当 `rank_ == 0 and os.getenv("TTP_ENABLE_STARTUP_HEARTBEAT_GUARD") == "1"` 时自动调一次。开关本身在 C++ 侧由 `common_utils.h` 新增的 `IsStartupHeartbeatGuardEnabled()` 严格判 `== "1"`。

  <details><summary>代码依据 component/mindio/tft/src/python/framework_ttp/ttp_decorator.py</summary>

  ```diff
           save_handler.set_model_config(args)
  +        if rank_ == 0 and os.getenv("TTP_ENABLE_STARTUP_HEARTBEAT_GUARD") == "1":
  +            tft_report_train_ready()
  @@
  +def tft_report_train_ready():
  +    """Let global rank 0 announce training readiness on subsequent heartbeats."""
  +    ret = ttp_c2python_api.report_train_ready()
  +    if ret != RET_OK:
  +        raise RuntimeError(f"report training readiness failed, error num:{ret}")
  ```
  </details>

- 文档把这三个环境变量写进 `环境变量.md`,并新增 `doc/api/tft_report_train_ready.md`,明确标注**高风险开关、默认关闭**:"开启后启动阶段可能无法及时发现网络断链或进程静默退出","若 rank 0 未成功上报,保护将持续生效,作业可能一直挂起","Controller 和 Processor 须使用支持此功能的配套版本并配置相同的值"。
- 顺带的日志健壮性:`ttp_logger.cpp` 的 `CreateLog()` 从 `atomic<bool> compare_exchange` 改成 `std::mutex` + 判 `gSPDLogger != nullptr`(注释写明"Processor 和 Controller 可能在同进程内并发初始化日志"),`CreateLogImpl` 先查 `spdlog::get(logName)` 复用已注册 logger、两种模式统一走 `make_shared<logger>(name, sink)` + `register_logger`,并把 `spdlog_ex` 异常接住;`common_loggers.h` 把 `mLogLevel`/`mLogFunc` 换成 `std::atomic`,`COMMON_OUT_LOG` 宏在拼 `ostringstream` **之前**先判 `IsLogLevelEnabled`(被过滤的日志不再付格式化开销)。

#### 6. 其余(版本/依赖/文档)

- **26.3.0 版本切换收尾**:12-13 那期切的是 Helm 伞形 chart 和默认镜像 tag,本期是 `component/*/build/build.sh`(含 `build_ch.sh`、`mindio/{acp,tft}/build/build.sh`)的 `build_version` 从 `v26.2.0` 改 `v26.3.0`,以及 `.gitcode/workflows/security-compilation-options-scan-nightly.yaml` 里 27 个 OBS 候选包名的 `26.2.0`→`26.3.0`。`dpu-exporter/build/build.sh` 额外加了一行 `sed -i "s/DPU Exporter Version .*/DPU Exporter Version ${build_version}/"` 改 `agreement.txt` 里的版本串。最新 tag 仍是 `v26.3.0-beta.2`,**正式 tag 还没出**。
- **CVE 跟进**:`golang.org/x/net` 从 `v0.62.0` 升到 `v0.64.0`(提交标题点名 CVE-2026-97044 / CVE-2026-97047),连带 `x/sync 0.24→0.25`、`x/sys 0.49→0.50`、`x/term 0.47→0.48`、`x/text 0.43→0.44`,覆盖 9 个 Go 组件(device-plugin / docker-runtime / dynamic-resource-allocation / ascend-operator / container-manager / infer-operator / k8s-rdma-shared-dev-plugin / noded / npu-exporter)。
- **构建链分叉记录在案**:`build/README.md` 改成"目前只有 `clusterd`、`taskd`(及其公共库 `ascend-common`、`ascend-faultdiag-online`)的 go.mod 是 go 1.21,其余组件均为 go 1.26",并说明这两个组件的 build.sh/test.sh 内已钉 `GOTOOLCHAIN="go1.21.13"`、首次构建需把 `GOSUMDB` 设为 `sum.golang.google.cn`。
- **断点续训的 chip reset 契约文档被恢复**:`docs/zh/scheduling/.../01_working_principle.md` 补回 `reset-config-<job-name>` ConfigMap 的说明 —— 任务 YAML 里配置、挂到容器 `/user/restore/reset/config`,device-plugin 自动在节点侧挂到 `/user/restore/reset/<job-namespace>.reset-config-<job-name>`;`06_api/02_ascend_device_plugin.md` 补回 `reset.json` 的字段表(`RankList` 等,171 行表格)。这是"容器内感知卡重置"的对外接口,之前被删过。
- **noded 本期只有版权头**:`pkg/pingmesh/controller_retry_test.go`、`pkg/reporter/cmreporter/configmap_reporter_retry_test.go` 两个测试文件的 license 头格式统一(`chore: 源码文件版权信息整改`),**无逻辑改动**。
- 另有 83 个 `docs/` 文件改动(faultdiag AIDD 工具资料、26.3 版本说明书、特性指南、hwMindX UID/GID 规则与 initContainer `runAsUser` 豁免、MindSpore 断点续训补 DPU 调度说明),未逐篇展开。

### 后续发展方向 [AI]

- **"故障码 → 恢复动作"正在被自动化工具持续重排,而不是稳定下来**。证据是本期一次提交同时动了 `NotHandleFaultCodes`/`RestartBusinessCodes`/`RestartNPUCodes`/`SubHealthFaultCodes` 四个桶,且标题带 `【自动扫描FC-20261207】` 的日期戳。方向上这意味着恢复策略的真值源在昇腾内部的扫描流水线、仓里的 JSON 只是产物。**证据只覆盖这两个 JSON 与对应文档,未见 device-plugin 读取侧代码有任何变化**(本期 device-plugin 的 `.go` 文件一个都没动),所以无法判断是否有新的桶类型或新的处理语义。
- **clusterops-agent 这条运维 Agent 主线正在补"零信任"**:9700/9710/9720/9743 四个端口各自的暴露面被逐个讨论并写进 YAML 注释,上传入口补了来源节点校验。按这个节奏,下一步大概率是 gRPC 自身的 mTLS 或 token(本期注释明说 9720"自身无鉴权,靠本条策略收窄来源")。**证据只到 NetworkPolicy + 入参校验,没看到任何证书/token 的代码**。
- **mindio TTP 的心跳从"硬编码 2s×4"走向"可配 + 分阶段"**,且首次引入"启动期 vs 稳态"两段式判定。架构上这是把容错控制面从单一超时模型拆成生命周期感知的模型。**证据边界**:只看了 Controller/Processor 的 diff,没有看到 ClusterD/noded 侧如何消费 `TTP_MSG_OP_HEARTBEAT_READY`,也没看到 Helm chart 把这三个环境变量暴露出来(本期 `helm-deploy-tool/app/charts` 零改动),所以这个开关目前只能靠用户自己在训练 YAML 里注入。
- **对我们产品的启示**:`-cacheSize` 这个"flag 有、校验有、值被丢"的 bug 说明昇腾组件的 CLI 参数不一定都接到了实现上。我们如果在自家 operator 里把这些参数做成 CRD 字段暴露给用户,**跟版时要有一层"参数真的生效吗"的冒烟校验**,否则会把上游的空参数变成我们对外的承诺。

## equivalent-compute-unit: 25666bcf -> 5f6b9086

- 比较:`25666bcf1e221fb9449b031c5956a1976a8214f9..5f6b9086` | tag: `—` | commits=13(主体是 MR `!3 feat: add node grouping, result cache reuse & topology-aware sharding`,其余 11 条是 review/codecheck 返工) | truncated=false
- 读取方式:深度模式。全量 compare 42 文件未截断,逐文件读了 `proto/`、`internal/scheduling/`、`internal/resourceview/`(含 `group`、`topology`)、`internal/optimizer/cache/`、`internal/config/config.go`、`cmd/main.go`、`cmd/atlas/main.go` 与 `charts/ecu/` 的 patch;生成文件(`*.pb.go`)和 `_test.go` 只看了存在性。

### AI 总结重点(源码 diff 为据)

#### 1. [架构方向] 资源视图被拆成独立进程:新增 `ecu-atlas` Deployment + gRPC 契约

新增 `proto/resourceview/v1/resourceview.proto`,定义 `ResourceViewService` 两个方法 —— `GetByNodes`(快速队列验证缓存候选节点)与 `GetByDevices`(完整队列按设备型号 + labelSelector 过滤),消息体是 `Snapshot{ repeated NodeState nodes, repeated string counted_pod_uids }`,`NodeState` 带 `labels`、`taints`、`map<string, DeviceAvailability> devices`,`DeviceAvailability{total, allocated, available}`。

  <details><summary>代码依据 proto/resourceview/v1/resourceview.proto</summary>

  ```diff
  +service ResourceViewService {
  +  // GetByNodes returns a resource snapshot for the specified nodes.
  +  rpc GetByNodes(GetByNodesRequest) returns (GetSnapshotResponse);
  +  // GetByDevices returns a resource snapshot for nodes matching the specified device types.
  +  rpc GetByDevices(GetByDevicesRequest) returns (GetSnapshotResponse);
  +}
  +message DeviceAvailability {
  +  int64 total = 1;
  +  int64 allocated = 2;
  +  int64 available = 3;
  +}
  ```
  </details>

Chart 侧 `image` 从单个 `repository: controller` 拆成 `image.manager` / `image.atlas` 两份,新增 `atlas-deployment.yaml`(`command: ["/atlas"]`、`--addr`、`runAsNonRoot` + `readOnlyRootFilesystem` + `drop: ["ALL"]`、liveness/readiness 都用 **gRPC 探针**)与 `atlas-service.yaml`,并加了 `atlasEndpoints` 配置项。

  <details><summary>代码依据 charts/ecu/values.yaml + charts/ecu/templates/atlas-deployment.yaml</summary>

  ```diff
   image:
  -  repository: controller
  -  tag: latest
  +  manager:
  +    repository: ecu-manager
  +  atlas:
  +    repository: ecu-atlas
  +# Atlas endpoint(s) for the manager to connect to.
  +atlasEndpoints: {}
  +atlas:
  +  replicaCount: 1
  +  addr: ":50051"
  @@ atlas-deployment.yaml
  +          livenessProbe:
  +            grpc:
  +              port: {{ .Values.atlas.addr | splitList ":" | last }}
  ```
  </details>

#### 2. [新能力] 多集群资源视图聚合:一个 manager 对 N 个 atlas

`cmd/main.go` 新增 `buildAtlasBuilder()`,按 `ECU_ATLAS_ADDR` 是否含逗号分流:单集群走 `NewRemoteBuilder(addr)`(RemoteBuilder 自身同时实现 `cache.NodeValidator`),多集群走 `NewMultiBuilder(map[cluster]addr)`。`MultiBuilder.GetByDevices/GetByNodes` 对所有 atlas **并发** gRPC(总延迟 = max 而非 sum),`mergeResults` 给每个 `NodeState` 打上 `Cluster` 字段、部分集群失败只记警告、全失败才返错。

多集群下的节点验证做了索引优化:新增 `multiValidator` 维护 `nodeCluster map[string]string`,索引命中就 `GetByCluster` 定向查 1 个集群(1 次 gRPC),未命中才 `validateByBroadcast` 广播 N 次并顺带学习索引,定向查失败(集群不可达/节点已迁移)自动回退广播。索引的喂数据口是 `Solver.OnNodeView` 回调,在 `evaluateCandidate`、`tryCached`、`quickQueueSolve` 三处 `GetByDevices/GetByNodes` 返回后触发。

  <details><summary>代码依据 cmd/main.go + internal/resourceview/multi_builder.go + internal/optimizer/template/solver.go</summary>

  ```diff
  +// 判断是否为多集群模式：包含逗号分隔符表示多个集群。
  +	addrStr := os.Getenv("ECU_ATLAS_ADDR")
  +		mb, err := resourceview.NewMultiBuilder(addresses)
  +		rb, err := resourceview.NewRemoteBuilder(addrStr)
  +type multiValidator struct {
  +	nodeCluster map[string]string // nodeName → cluster name
  @@ multi_builder.go
  +// GetByCluster 向指定集群发起 GetByNodes 查询，不广播到其他集群。
  +func (m *MultiBuilder) GetByCluster(ctx context.Context, cluster string, nodeNames []string) (Snapshot, error) {
  @@ solver.go
  +	// OnNodeView 在每次 GetByDevices / GetByNodes 查询返回节点视图后调用。
  +	OnNodeView func(nodes []resourceview.NodeState)
  ```
  </details>

`internal/resourceview/view.go` 的 `NodeState` 相应新增 `Cluster string` 字段("多集群聚合时用于区分来源,单集群场景下为空字符串")。

#### 3. [API/CRD变更] 定了一套 `openfuyao.com/*` 标签与注解命名空间

新增 `internal/scheduling/labels.go`,把标签体系明确分三层:设备标识层(`accelerator-type` 硬件大类 NPU/GPU、`accelerator-model` 物理型号由 NPU-Feature-Discovery 上报、`device-model` ECU 调度视角的逻辑型号)、分组标识层(`pool-type`、`pool-name`、`node-role`)、拓扑标识层(`topology-zone`、`topology-rack`)。`GetDeviceModel()` 明确 **`accelerator-model` 优先于 `device-model`**。注解面定义了 `scheduler-hint`、`topology-preference`、`cache-hint`、`last-scheduling-result`,另有 13 个指标名常量(`node_group_*`、`result_cache_*`、`topology_shard_*`、`cache_invalidation_total`)。

  <details><summary>代码依据 internal/scheduling/labels.go</summary>

  ```diff
  +	LabelDeviceModel = "openfuyao.com/device-model"
  +	LabelPoolType = "openfuyao.com/pool-type"
  +	LabelTopologyZone = "openfuyao.com/topology-zone"
  +	LabelTopologyRack = "openfuyao.com/topology-rack"
  +	LabelAcceleratorType = "openfuyao.com/accelerator-type"
  +	LabelAcceleratorModel = "openfuyao.com/accelerator-model"
  +func GetDeviceModel(labels map[string]string) string {
  +	if model, ok := labels[LabelAcceleratorModel]; ok {
  +		return model
  +	}
  +	if model, ok := labels[LabelDeviceModel]; ok {
  ```
  </details>

注意**同一套拓扑标签在 config 默认值里用了另一组 key**:`DefaultRecommendation()` 里 `ZoneLabelKey: "topology.kubernetes.io/zone"`、`RackLabelKey: "openfuyao.com/rack"`,和 `labels.go` 里的 `openfuyao.com/topology-{zone,rack}` 对不上 —— diff 里两处都是新加的,没看到统一的地方。

#### 4. [新能力] 双队列结果缓存:QuickQueue 命中 + Top-K 候选验证 + LRU

`internal/optimizer/cache/` 新增 `lru.go`、`queue.go`、`manager.go`。`QuickQueue.TrySolve` 的流程是"按 modelID 查缓存 → 未过期则取 Top-K 候选节点 → 逐个 `NodeValidator.ValidateNode` → 全挂则落回 FullQueue";候选选择有三种策略 `random` / `resourceMarginDesc` / `mixed`(mixed 先按余量预筛 `mixedPreFilterLimit = 500` 再随机)。`CalculateHitScore` 给出 0~1 的命中评分,惩罚项是写死的常量:需求超出缓存容量 ×0.3、entry 年龄超过 TTL 一半 ×0.7、缓存节点数 <5 ×0.5、<10 ×0.8。`CheckDemandMonotonicity` 保证"新需求 ≤ 缓存需求"才允许复用。

`memory.go` 的淘汰从"遍历找 `ExpiresAt` 最早的 key"改成真正的 LRU:key 从结构体 `Key` 改成 `memoryKey()` 拼出的字符串,`Get` 里 `lru.Touch(sk)`,`Put` 满容量时 `lru.Evict()`。

  <details><summary>代码依据 internal/optimizer/cache/memory.go + queue.go</summary>

  ```diff
  -	entries map[Key]Entry
  +	entries map[string]Entry
  +	lru     *LRU
  @@ Put
  -	if len(m.entries) >= m.max {
  -		var oldest Key
  -		var expires time.Time
  -		for k, v := range m.entries {
  -			if expires.IsZero() || v.ExpiresAt.Before(expires) {
  -				oldest, expires = k, v.ExpiresAt
  -			}
  -		}
  -		delete(m.entries, oldest)
  +	if m.lru.Size() >= m.max {
  +		oldest, ok := m.lru.Evict()
  +		if ok {
  +			delete(m.entries, oldest)
  +		}
  @@ queue.go
  +const mixedPreFilterLimit = 500
  +	demandMismatchPenalty = 0.3
  +	agedEntryPenalty = 0.7
  +	lowNodeCountThreshold = 5
  ```
  </details>

缓存失效有三类理由常量 `ttl` / `node_event` / `scheduling_failure`;`SchedulerCache.InvalidateByNodeEvent(nodeName)` 按节点名反查并标 stale,`internal/scheduling/types.go` 里 `NodeEvent` 定义了 8 种事件类型及 `RequiresIndexUpdate()` / `RequiresCacheInvalidation()` 两个判定(`NotReady`/`Drain`/`Delete`/`DeviceChange`/`ResourceChange` 算破坏性)。

#### 5. [新能力] 拓扑感知分片与 P/D 异构同 zone 策略

`internal/resourceview/topology/topology.go`(641 行新增)提供 `ShardBuilder.BuildShards(nodes)`,按 zone/rack 把节点切成 `scheduling.TopologyShard{ShardID, Zone, Rack, NodeNames, Available/TotalResources, HealthyNodeCount}`,`GenerateShardID(zone, rack)` 生成 `zone/rack` 形式的 ID(两者皆空时为 `"default"`)。`pd_strategy.go` 处理 **P/D 分离下 Prefill 与 Decode 用不同设备型号、物理上可能在不同 rack/zone** 的情况,三种策略:`independent`(默认,各自在自己设备分组内按分片优先级调度)、`preferSameZone`(先试同 zone,无解回落 independent)、`requireSameZone`(必须同 zone)。

  <details><summary>代码依据 internal/resourceview/topology/pd_strategy.go + internal/config/config.go</summary>

  ```diff
  +	PDIndependent = "independent"
  +	PDPreferSameZone = "preferSameZone"
  +	PDRequireSameZone = "requireSameZone"
  +func (ss *ShardScheduler) SolvePD(
  +func FindCommonZones(pShards, dShards []*scheduling.TopologyShard) []string {
  +func CalculatePDResourceBalance(pResult, dResult *scheduling.ShardSolveResult) float64 {
  @@ config.go
  +	// PDCoLocation is the P/D co-location strategy (independent/preferSameZone/requireSameZone).
  +	PDCoLocation string
  +	ShardFallbackTimeout time.Duration
  ```
  </details>

`solver.go` 的 `match()` 被拆开:`placementLabel()` 在 `Config.Topology.Enabled == false` 时直接返回 `""` 跳过拓扑路径;`tryTopologyPlacement()` 在 shard 数 ≤1 时退化成平铺放置,`needsPDSeparation()` 为真时走 `tryPDShardPlacement`,否则 `trySingleDeviceTopology`。`EvaluateResources()` 开头插了 `tryQuickQueue()` 快速路径(`ForceGroupView` 时跳过),全量路径命中后调 `recordToCache()` 回写。

#### 6. 三个开关各自独立、默认全开

`internal/config/config.go` 把 `Recommendation` 明确成三个可独立开关的特性:`NodeGroups`(减小 List 范围)、`ResultCache`(双队列加速)、`Topology`(减少跨拓扑通信),`DefaultRecommendation()` 三者 `Enabled: true`,默认值为 resync 30min / cache TTL 5min / 最多 1000 条 / Top-K=15 / 策略 `mixed` / 最多 3 次分片回落 / 回落超时 5s。`cmd/main.go` 的 `loadRecCfg()` 用 `ECU_NODE_GROUPS_ENABLED` / `ECU_RESULT_CACHE_ENABLED` / `ECU_TOPOLOGY_ENABLED` 三个环境变量**只认 `"false"` 做关闭**。

  <details><summary>代码依据 internal/config/config.go + cmd/main.go</summary>

  ```diff
  +func DefaultRecommendation() *Recommendation {
  +		NodeGroups: NodeGroups{Enabled: true, DeviceLabelKey: "openfuyao.com/device-model",
  +			FallbackOnEmpty: true, ResyncPeriod: DefaultResyncPeriod, WatchNodeLabels: true},
  +		ResultCache: ResultCache{Enabled: true, TTL: DefaultResultCacheTTL, MaxEntries: DefaultMaxCacheEntries,
  +			CandidateCount: DefaultCandidateCount, CandidateStrategy: CandidateStrategyMixed,
  @@ cmd/main.go
  +	if v := os.Getenv("ECU_NODE_GROUPS_ENABLED"); v == "false" {
  ```
  </details>

节点分组侧 `internal/resourceview/group/grouper.go` 的 `Index` 实现了注释里写的三层更新:watch 标签变化实时更新(`HandleNodeEvent`)、按 `ResyncPeriod` 全量 resync(`NeedsResync`)、List 时自然过滤(`FilterNodesByGroup`)。`builder.go` 的 `NodeLister` 接口把数据源抽象出来,并额外加了 `GetNodes`/`ListPodsForNodes` 两个批量方法把 N 次 API 调用压成 1 次 List + 内存过滤;注释里留了"单集群场景可换成 `InformerNodeLister` 读内存快照,上层三大特性代码无需修改"的演进口子 —— **但本期 diff 里只有 `KubernetesNodeLister` 的实现,`InformerNodeLister` 并不存在**。

### 后续发展方向 [AI]

- **ECU 正在从"单集群内按 SLO 反推资源形态"扩成"多集群/多云池的统一调度视图"**。证据是 atlas 拆进程 + `MultiBuilder` 并发聚合 + `NodeState.Cluster` 字段 + `multiValidator` 的节点→集群索引,整条链路都是围绕"一个决策面对 N 个 K8s 集群"设计的。**对我们产品的启示**:这跟我们"多厂商统一计量/配额等效"是同一个问题域,而且它已经先把**标签契约**(`openfuyao.com/accelerator-model` 优先于 `device-model`)和**数据契约**(`DeviceAvailability{total,allocated,available}` 的 proto)定下来了 —— 如果要对接或对标,这两个契约比它的求解算法更值得盯。
- **缓存与拓扑这两块的"可调参数"目前全是代码常量**:`mixedPreFilterLimit = 500`、四个命中评分惩罚系数、`DefaultCandidateCount = 15` 都写死在 Go 里,`config.Recommendation` 也只在 `cmd/main.go` 里认三个布尔环境变量,**chart 的 `values.yaml` 没有把它们暴露出来**(本期 values.yaml 只加了 `atlas.*` 和 `atlasEndpoints`)。按这个形状,下一步要么把 `Recommendation` 做成 CR/ConfigMap,要么继续靠镜像重编译调参。
- **拓扑标签 key 在两处不一致是实打实的待收口项**(`labels.go` 的 `openfuyao.com/topology-zone` vs `config.go` 默认的 `topology.kubernetes.io/zone`),而 `DeviceSelectors` 又是从 chart 的 `deviceSelectors` 来的第三条路径。证据只到这三处定义本身,**没看到运行时以哪个为准的代码**,所以无法判断是 bug 还是"标签层给外部用、config 给 solver 用"的有意分工。
- **`internal/scheduling/types.go` 里的 `NodeEvent` 八种类型目前没有生产者**。`Index.HandleNodeEvent` 和 `Manager.OnNodeEvent` 都已就位,但 diff 里**没有任何 Informer/watch 代码构造 `NodeEvent`**,`WatchNodeLabels` / `WatchNodeEvents` 两个配置项也只是被读进结构体。也就是说"三层更新"目前实际只有"全量 resync + List 时过滤"两层在跑。

## 本期无实质改动

<details><summary>10 个仓(锚点已保留)</summary>

- npu-operator —— master 无新提交(tag 跨到 `v26.12.0-rc.1`,见"当日重要改变")
- npu-container-toolkit —— 无新提交
- npu-driver-installer —— 无新提交
- vNPU —— 无新提交
- npu-node-provision —— 无新提交
- npu-dra-plugin —— 无新提交
- npu-feature-discovery —— 无新提交
- volcano-ext —— 无新提交
- ub-network-device-plugin —— 无新提交
- ub-network-bandwidth-operator —— 无新提交

</details>

## 盲区核对(每期必做)

- **不带 PATHPREFIX 的全量 compare**:165 个文件、未截断。顶层目录分布 `docs`(83)、`component`(80)、`build`(1)、`.gitcode`(1)。**`helm-deploy-tool` 本期 0 文件**,前缀之外只有 `docs/`(已抽样读)、`build/README.md`、`.gitcode/workflows/security-compilation-options-scan-nightly.yaml`(都已读,结论写在第 6 条)。
- **`contents/component?ref=master` 目录差集**:19 个目录 vs 19 个 PATHPREFIX,**双向差集都为空**。`component/` 二级目录命中分布:mindio(22)、npu-exporter(13)、ascend-device-plugin(6)、noded(5)、ascend-operator(4)、ascend-faultdiag(4)、ascend-clusterops-agent(4)、k8s-rdma-shared-dev-plugin(3)、infer-operator(3)、container-manager(3)、ascend-dynamic-resource-allocation(3)、ascend-docker-runtime(3)、ascend-for-volcano(2)、ub-host-device-cni / taskd / dpu-exporter / clusterd / ascend-common 各 1。其中 ascend-operator / ascend-for-volcano / clusterd / taskd / ub-host-device-cni / infer-operator / container-manager / k8s-rdma-shared-dev-plugin / dynamic-resource-allocation 的改动**全部是 build.sh 版本号 + go.mod/go.sum 的 x/net 升级**,无业务代码。
- **顶层目录**(`git/trees/master`):`.devcontainer / .gitcode / .gitee / build / component / docker / docs / helm-deploy-tool / pre-commit / presmoke`,与上期一致。
- **`presmoke/cases` 能力域**:23 个目录(`affinity_scheduling / ascend_operator_collective_communication / basic_inference / basic_scheduling / basic_training / build / checkpoint_acceleration / component_apply / component_performance / component_startup / compute_partitioning / container_mount / container_snapshot / device_discovery / elastic_scaling / elastic_training / fault_detection / fault_recovery / hierarchical_scheduling / inference_fault_rescheduling / resource_monitoring / testcases / tidal_scheduling`),与上期完全一致,**无增减**;本期 compare 里也没有 presmoke 改动。
- **openFuyao release 分支盲区(本期实查)**:对 8 个出 `v26.12.0-rc.1` 的仓做了 `master...release-26.12.0-rc.1` 双向 compare。RC 分支相对 master 只多一条 `chore: bump version to 26.12.0-rc.1`(改 chart `Chart.yaml`/`values.yaml`);master 相对 RC 多出的是 12 月合的内容 —— npu-operator 多 3 个 MR(`!125 fix: discover Ascend 910 d803 devices`、`!123` 文档 typo、`!122 fix(make): point docker-build targets at build/Dockerfile`)、vNPU 多 3 个文档 MR(`!105/!104/!103`)、ub-network-device-plugin 多 1 个 README 改名 MR(`!68`),**`910 d803` 设备发现这条真实功能修复没进 RC**。npu-container-toolkit / npu-dra-plugin / npu-driver-installer / npu-node-provision 的 RC 头就是 master 头。`equivalent-compute-unit` 与 `ub-network-bandwidth-operator` 无 tag、无 release 分支。
- **空壳仓实查**:`repos/openFuyao/compute-fusion/commits?per_page=3` 仍只返回一条 `f436b509 Initial commit`(2026-10-23),无代码,继续不纳入扫描。
- **锚点里的 tag 字段与上一条不一致的说明**:helper 取 tag 用的是"按 commit 日期排序取最新",`npu-driver-installer` 的 `v26.12.0-rc.1` 与 `v26.9.0`、`npu-node-provision` 的 `v26.12.0-rc.1`/`v26.9.0`/`v26.6.0` 都指向**同一个 commit**(日期相同),排序出现并列,所以这两行锚点的 tag 仍显示旧值。实际 `tags` 端点里这两仓都已有 `v26.12.0-rc.1`。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=equivalent-compute-unit sha=5f6b90863b1b128dc6295d46361da3d1d80d37b6 tag=— scanned=2026-12-15 -->
<!-- ANCHOR repo=mind-cluster sha=ae80d2137ae777947a6a25fed5f938937e2a6366 tag=v26.3.0-beta.2 scanned=2026-12-15 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.12.0-rc.1 scanned=2026-12-15 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.12.0-rc.1 scanned=2026-12-15 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-15 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.12.0-rc.1 scanned=2026-12-15 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-15 -->
<!-- ANCHOR repo=npu-operator sha=67d74bebc19accfa7891f3882491011bab249a1e tag=v26.12.0-rc.1 scanned=2026-12-15 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-15 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=b7139a93f914c5474d50cc99c21f8766cc0e71e3 tag=v26.12.0-rc.1 scanned=2026-12-15 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.12.0-rc.1 scanned=2026-12-15 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-15 -->
