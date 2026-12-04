# 昇腾算力栈 diff 雷达 2026-12-05

## 摘要
- **device-plugin 自身 Pod 名来源从 `HOSTNAME` 换成 downward API 注入的 `POD_NAME`**,两个 DaemonSet 清单同步补 `fieldRef: metadata.name` —— hostNetwork 场景下 `HOSTNAME` 等于节点名,拿不到自身 Pod 身份,这条是重名/重复设备检测链路的前置修复。
- **故障处理策略与"静默"语义同期收紧**:`80F78009` 从 `RestartNPUCodes` 降级进 `NotHandleFaultCodes`(不再重启 NPU);clusterd 的 fault rank 计算新增 `SilentFault` 级别跳过,静默故障不再误触发断点续训;文档把 annotation 的"静默"措辞统一改成"忽略"。
- **ascend-docker-runtime 一次性代码质量整改**:OCI spec 落盘改为临时文件 + `Rename` 原子写(此前 `Truncate(0)` + `WriteAt` 失败会留下被截断的 config.json),Prestart hook 数 / Env 数的上限常量从误用的 `MaxCommandLength` 拆成 `MaxPrestartHookNum` / `MaxEnvNum` 并收敛到 `runtime/common`,设备正则改包级预编译。

## 当日重要改变
- mind-cluster [弃用/移除] `ascend-docker-runtime/install/main.go` 删除 `commonTemplate`/`noDefaultTemplate` 两段 daemon.json 模板常量、`reserveDefaultRuntime` 变量与 `minCommandLength`(死代码);`runtime/dcmi/dcmi.go` 删除 `CreateVDevice` 里 `vdevId > math.MaxInt32` 的不可达判断。https://gitcode.com/Ascend/mind-cluster/commit/007ff324ea
- mind-cluster [行为变更] `faultCode.json` 把 `80F78009` 从 `RestartNPUCodes` 移入 `NotHandleFaultCodes`(当前 HEAD 实查:`NotHandleFaultCodes` 142 条含该码、`RestartNPUCodes` 165 条不含)。https://gitcode.com/Ascend/mind-cluster/commit/341a2876f3
- mind-cluster [行为变更] `parser.IsEnvName` 增加值非空校验,且 CRI-O 客户端从 `strings.HasPrefix` 改调它 —— 容器里 `ASCEND_VISIBLE_DEVICES=`(空值/纯空格)不再被当作设备声明。https://gitcode.com/Ascend/mind-cluster/commit/2ee6b59849
- vNPU [架构方向] 用户手册 `docs/user-guide.md`(463 行)整体删除,README 指向 `openFuyao/sig-orchestration-engine` 的 `docs/{zh,en}/vnpu_user_guide/` —— vNPU 的文档治理上移到 SIG 仓。https://gitcode.com/openFuyao/vNPU/commit/4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0

## mind-cluster: 556967c2 -> e70cd179
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/556967c24b075bab16f3e60e1bcc65c5411a1abe...e70cd179fb670fad5edf11d8ef75734f8bcd02c0 | tag: v26.3.0-beta.2 | commits=32 | files=51 | truncated=false

### AI 总结重点(源码 diff 为据)

- **device-plugin 读自身 Pod 名的环境变量从 `HOSTNAME` 改为 `POD_NAME`**,并在 `ascendplugin.yaml` / `ascendplugin-volcano.yaml` 两份 DaemonSet 里用 downward API 注入 `metadata.name`。device-plugin 以 hostNetwork 跑时 `HOSTNAME` 是节点主机名,`CheckPodNameAndSpace` 要么把节点名当 Pod 名、要么直接校验失败;测试同期补了"非法 Pod 名 `Master_1` 应报 check pod name failed"用例。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/common/common.go + build/ascendplugin.yaml</summary>

  ```diff
   // GetPodNameFromEnv get current pod name from env
   func GetPodNameFromEnv() (string, error) {
  -	podName := os.Getenv("HOSTNAME")
  +	podName := os.Getenv("POD_NAME")
   	if err := CheckPodNameAndSpace(podName, PodNameMaxLength); err != nil {
   		return "", fmt.Errorf("check pod name failed: %w", err)
   	}
  ```
  ```diff
           env:
             - name: MOUNT_BY_RUNTIME_FOR_DP
               value: "true"
  +          - name: POD_NAME
  +            valueFrom:
  +              fieldRef:
  +                fieldPath: metadata.name
             - name: NODE_NAME
  ```
  </details>

- **`80F78009` 的处理策略由 RestartNPU 降为 NotHandleFault**:同一提交从 `RestartNPUCodes` 删除、加入文件首个数组。回 HEAD 实查该 JSON 的键名与成员确认落位(`NotHandleFaultCodes` 含 `80F78009`,`RestartNPUCodes` 不含),即该故障码上报后 device-plugin 不再隔离/重启卡,只记录。
  <details><summary>代码依据 component/ascend-device-plugin/build/faultCode.json</summary>

  ```diff
   "81B38010","81078607","4C2FA00D","80A58005","80B18005","81618005","81718005","81C38004","81C38009","81CD8005",
  -    "81B78005"
  +    "81B78005","80F78009"
     ],
     "RestartRequestCodes":[
   ...
     "RestartNPUCodes":[
  -    "80E2120D","80E78000","80E78008","80FA4E00","812E4E00","80C78008","80F78009","80F78008","80F78003","80E18404",
  +    "80E2120D","80E78000","80E78008","80FA4E00","812E4E00","80C78008","80F78008","80F78003","80E18404",
  ```
  </details>

- **clusterd 的 fault rank 计算新增 `SilentFault` 过滤**:`findFaultRankForJob` 在"该故障是否影响 fault rank"判断之后,再对 `fault.FaultLevel == constant.SilentFault` 直接 `continue`。此前被静默的故障仍会生成 `FaultRank` 记录,从而把任务拉进断点续训/重调度流程 —— 对应提交标题"静默故障误触发 clusterd 断点续训流程问题修复"。
  <details><summary>代码依据 component/clusterd/pkg/application/faultmanager/jobprocess/faultrank/job_fault_rank_processor.go</summary>

  ```diff
   				hwlog.RunLog.Debugf("Fault %v does not affect fault rank", fault)
   				continue
   			}
  +			if fault.FaultLevel == constant.SilentFault {
  +				hwlog.RunLog.Debugf("silent fault does not affect fault rank, device=%s", deviceName)
  +				continue
  +			}
   			faultRank := constant.FaultRank{RankId: deviceInfo.RankID, PodUid: podUid, PodRank: podRankStr,
  ```
  </details>

- **ascend-docker-runtime 的 OCI spec 写入改为原子替换**:`WriteSpecFile` 不再 `Truncate(0)` 原文件再 `WriteAt`,而是先 `os.CreateTemp` 到同目录、写入 + `Chmod` 保留原权限位 + `Close`,最后 `os.Rename` 覆盖;失败路径 `defer` 清理临时文件。原实现在 Truncate 成功、写入失败时会把容器的 `config.json` 留成空/半截文件,容器直接起不来。
  <details><summary>代码依据 component/ascend-docker-runtime/runtime/common/common.go</summary>

  ```diff
  -	if err = jsonFile.Truncate(0); err != nil {
  -		return fmt.Errorf("failed to truncate: %v", err)
  +	fileStat, err := jsonFile.Stat()
  +	if err != nil {
  +		return fmt.Errorf("failed to get stat of spec file %s: %v", path, err)
   	}
  -	if _, err = jsonFile.WriteAt(jsonOutput, 0); err != nil {
  +	return writeSpecFileAtomically(path, jsonOutput, fileStat.Mode().Perm())
  +}
  +
  +func writeSpecFileAtomically(path string, content []byte, perm os.FileMode) (err error) {
  +	tmpFile, err := os.CreateTemp(filepath.Dir(path), ".config.json-*")
  ...
  +	if err = os.Rename(tmpPath, path); err != nil {
  +		return fmt.Errorf("failed to replace spec file %s: %v", path, err)
  +	}
  ```
  </details>

- **上限常量语义拆分并收敛**:新增 `runtime/common` 里的 `MaxCommandLength` / `MaxPrestartHookNum` / `MaxEnvNum`(均 65535),`runtime/process` 与 `hook/process` 各自的本地 `MaxCommandLength` 删除。关键是**语义修正**:`addHook` 里判断 `len(spec.Hooks.Prestart)` 和 `len(spec.Process.Env)` 两处此前复用的是"命令行长度"上限,现在换成条目数上限常量;数值未变,但越界检查的含义不再错配。同时 `deviceRegx` 从每次 `regexp.MustCompile` 改为包级 `ascendDevicePat` 预编译 —— `parseAscendDevices` 对每个设备串都编译一次正则。
  <details><summary>代码依据 component/ascend-docker-runtime/runtime/process/process.go + runtime/common/common.go</summary>

  ```diff
  +const (
  +	// MaxCommandLength is the max length of the command line accepted by the binaries.
  +	MaxCommandLength = 65535
  +	// MaxPrestartHookNum is the max number of prestart hooks accepted from the OCI spec.
  +	MaxPrestartHookNum = 65535
  +	// MaxEnvNum is the max number of environment variables accepted from the OCI spec.
  +	MaxEnvNum = 65535
  +)
  ```
  ```diff
  -	if len(spec.Hooks.Prestart) > MaxCommandLength {
  +	if len(spec.Hooks.Prestart) > common.MaxPrestartHookNum {
   		return fmt.Errorf("too many items in Prestart ")
  ...
  -	if spec.Process != nil && len(spec.Process.Env) > MaxCommandLength {
  +	if spec.Process != nil && len(spec.Process.Env) > common.MaxEnvNum {
  ```
  ```diff
  +	// ascendDevicePat compiles deviceRegx once at package load time.
  +	ascendDevicePat = regexp.MustCompile(deviceRegx)
  ...
  -		matchGroups := regexp.MustCompile(deviceRegx).FindStringSubmatch(strings.TrimSpace(d))
  +		matchGroups := ascendDevicePat.FindStringSubmatch(strings.TrimSpace(d))
  ```
  </details>

- **`ASCEND_VISIBLE_DEVICES` 空值不再算设备声明**:`ascend-common` 的 `IsEnvName` 在"键名精确相等"之外加了 `strings.TrimSpace(parts[1]) != ""`,单测把 `ASCEND_DEVICE_INFO=` 的期望从 `true` 翻成 `false` 并新增纯空格用例;device-plugin 的 CRI-O 重复设备检测随之从 `strings.HasPrefix(env, api.AscendDeviceInfo+"=")` 改调 `parser.IsEnvName`。效果:容器声明了空的设备环境变量时,不会再被解析成一条(空的)设备占用记录而中断倒序扫描。
  <details><summary>代码依据 component/ascend-common/common-utils/parser/device_parser.go + ascend-device-plugin/pkg/duplicatedetector/containerruntime/crio_client.go</summary>

  ```diff
   func IsEnvName(env, name string) bool {
   	parts := strings.SplitN(env, "=", envSliceLen)
  -	return len(parts) == envSliceLen && parts[0] == name
  +	return len(parts) == envSliceLen && parts[0] == name && strings.TrimSpace(parts[1]) != ""
   }
  ```
  ```diff
   		for i := len(envs) - 1; i >= 0; i-- {
   			env := strings.TrimSpace(envs[i])
  -			if strings.HasPrefix(env, api.AscendDeviceInfo+"=") {
  +			if parser.IsEnvName(env, api.AscendDeviceInfo) {
   				info.Devices = parser.ParseAscendDeviceInfo(env, id)
  ```
  </details>

- **clusterops-agent 对 noded 侧 node CM 的脏数据从"报错"改成"降级 + 记 issue"**:新增 `_decode_fault_list`,把 `FaultDevList` 的四种形态分开 —— 缺失/`null`/`[]` 视为"该节点无节点级故障"(readable=True);标量/对象/空串/非 JSON 字符串视为"存在但不可读"(readable=False 并记 `SOURCE_INVALID`);**被生产者双重编码成 JSON 字符串的数组会解码一次后照常使用**,不再静默丢弃。`parse_node_cm` 相应把 `decoded.get("FaultDevList") or []` 改成保留原值(不再把"脏值"抹成空数组);`_as_text` 把 `DeviceType`/`FaultLevel` 的非字符串/空白值变成 `None` 而不是让响应构造失败。
  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/datasources/clusterd/node_summary.py</summary>

  ```diff
  +def _decode_fault_list(raw, issues=None, source_id=None, path=None) -> Tuple[List[Any], bool]:
  +    if raw is None:
  +        return [], True
  +    if isinstance(raw, list):
  +        return raw, True
  +    if not isinstance(raw, str):
  +        _add_issue(issues, source_id, path, f"FaultDevList is {type(raw).__name__}, expected an array")
  +        return [], False
  ...
  +    _add_issue(issues, source_id, path, "FaultDevList was encoded as a JSON string; decoded")
  +    return decoded, True
  ```
  ```diff
   			out[node] = {
  -                "fault_dev_list": decoded.get("FaultDevList") or [],
  +                "fault_dev_list": decoded.get("FaultDevList"),
   				"node_status": decoded.get("NodeStatus"),
  ```
  </details>

- **`faulty_device` 工具新增 `node_faults_complete` 完整性维度**:`FaultCollection` / `_SupplementalFaults` 各加一个默认 `True` 的字段,`_collect_node_faults` 对需要走节点级兜底的节点做 `&= fault_list_is_readable(...)`,最终 `complete` 由三项合取决定;`NodeStatus` 为非空字符串以外的值(如数字)也从"忽略"改为记一条 `SOURCE_INVALID`。对应提交标题的"node-cm 格式异常降级为 partial/null,不再返回 422/500" —— 即 Agent 的答案从 HTTP 错误变成"结构正确但标注不完整",LLM 侧拿到的是可解释的 partial 而非失败。
  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/tools/faulty_device.py</summary>

  ```diff
  +    # Node-level FaultDevList readability when a node has no device-level fault; a present
  +    # but unreadable list is a gap in this answer, not an execution failure.
  +    node_faults_complete: bool = True
  ...
  +            elif status is not None:
  +                issues.append(QueryIssue(code="SOURCE_INVALID", source_id=result.source_id,
  +                        path=f"{NODE_CM.name}/{node}",
  +                        message=f"NodeStatus is {type(status).__name__}, expected a non-empty string"))
  ...
  -        complete=collected.device_facts_complete and collected.node_health_complete and not missing,
  +        complete=collected.device_facts_complete
  +        and collected.node_health_complete
  +        and collected.node_faults_complete
  +        and not missing,
  ```
  </details>

- **faultdiag 的 TLS 开关状态判定改为确定性排序**:`ErrorChecker` 在多种 TLS 状态并存时按出现次数排序取少数/多数派,次数相同时结果随字典序不定 —— 现在排序键从 `x[1]` 改成 `(x[1], x[0])`,"少数派 rank 列表"不再随机翻转。这类不确定性在集群根因诊断里直接表现为同一份日志两次诊断结论相反。
  <details><summary>代码依据 component/ascend-faultdiag/src/ascend_fd/pkg/diag/root_cluster/utils.py</summary>

  ```diff
   		if len(tls_switch_counts) != 1:
  -			minority_tls_status, majority_tls_status = sorted(tls_switch_counts.items(), key=lambda x: x[1])
  +			minority_tls_status, majority_tls_status = sorted(tls_switch_counts.items(), key=lambda x: (x[1], x[0]))
  ```
  </details>

- **PATHPREFIX 之外的顶层目录(全量 compare 兜底所得)**:
  - `helm-deploy-tool/app/values.yaml`:`dpu-exporter` 与 `k8s-rdma-shared-dev-plugin` 的默认镜像 tag 从 `v26.2.0-openeuler24.03` 改成 `…-arm64`,即这两个组件的默认交付镜像显式标成 arm64 架构(此前的无后缀 tag 在 x86 节点上拉得到但跑不起来)。
  - `.gitcode/workflows/Image-Build-pipeline_mindcluster.yml` 新增 397 行(过点版本镜像构建迁华为云 gitcode-buildkit),`tests/st/` 新增 clusterops-agent 与 faultdiag 的 presmoke 用例 + 日志工厂(`fd_log_factory.py`、`fd_tk_dump_factory.py`),均属 CI/测试脚手架。
  - 文档侧:`docs/zh/scheduling/06_api/12_k8s.md` 把 `schedule.filter.faultCode` / `faultLevel` 注释里的"静默"统一改成"忽略";`15_yaml_configuration.md` 新增 vcjob 下 `ASCEND_VISIBLE_DEVICES` 用 `fieldRef: metadata.annotations['huawei.com/AscendXXX']` 的配置说明(并注明只支持 Volcano 整卡调度,静态 vNPU 与其他调度器需删除该字段)。

### 后续发展方向 [AI]
- **故障分级正在从"重启/隔离优先"向"先别动卡"回调**:本期 `80F78009` 降级 + clusterd 跳过 `SilentFault`,与 12-04 那期 npu-exporter 撤回指标、volcano 回退去亲和同属一条线 —— 昇腾栈这几天在压"自动处置误触发率"而不是加新处置动作。证据只覆盖 faultCode.json 与 fault rank 一处 `continue`,未见对应的 e2e 判据或阈值配置化。
- **clusterops-agent 的数据契约在往"可解释的 partial"收敛**:两期连续在 `complete` 合取里加维度(node_health_complete → node_faults_complete)并把格式错误落成 `SOURCE_INVALID` issue,说明 LLM 运维 Agent 的工程重心是"脏数据不污染答案",而不是扩工具数量。对我们做多厂商统一运维视图有直接参考:**完整性标记应与数据同层返回,而非用 HTTP 码表达**。证据只覆盖 `faulty_device` 一个工具,其余工具是否同构未见。
- **ascend-docker-runtime 进入"存量加固"阶段**:原子写、死代码清理、常量语义拆分、正则预编译四类改动在同一个"代码质量整改"提交里,无新功能。对标 nvidia-container-toolkit,该组件的功能面已基本定型。证据只覆盖本次整改提交,未见后续重构 proposal。

## vNPU: f0067280 -> 4bfe84fd
- 比较: https://gitcode.com/openFuyao/vNPU/compare/f0067280a9d5cc5ac5a99ae1b2b68e86ae9df82a...4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 | tag: v26.9.0 | commits=4 | truncated=false

### AI 总结重点(源码 diff 为据)
- **仅文档治理变更,无代码**:`docs/user-guide.md` 463 行整体删除,README 的中英双语链接改指 `openFuyao/sig-orchestration-engine` 仓的 `docs/{zh,en}/vnpu_user_guide/vnpu_user_guide.md`;另一笔把最低 docker 版本要求从 `>= 20.10` 提到 `>= 23.0`(被删文件里原写 `docker >= 20.10`)。vNPU 的编译构建/离线部署指引自此不在本仓维护 —— 这意味着**后续 vNPU 的用户可见能力变化可能只体现在 SIG 仓文档里,本 task 的仓级 diff 会看不到**。
  <details><summary>代码依据 README-zh.md / docs/user-guide.md(removed)</summary>

  ```diff
  -请参考[用户手册](https://gitcode.com/openFuyao/vNPU/blob/master/docs/user-guide.md)。
  +请参考[用户手册](https://gitcode.com/openFuyao/sig-orchestration-engine/blob/master/docs/zh/vnpu_user_guide/vnpu_user_guide.md)。
  ```
  ```diff
  -- 工具：git、docker >= 20.10、helm、Go >= 1.25.0、gcc、cmake、make、patch、objcopy
  ```
  </details>

### 后续发展方向 [AI]
- 文档上移 SIG 仓是 openFuyao 近期的组织性动作(sig-orchestration-engine 承接编排引擎类文档),对我们的实际影响是**信息源要加一个**:vNPU 的 acl-client 软切分劫持库行为说明若只更新在 SIG 仓,现有仓级 diff 雷达会漏。证据只覆盖本次 README 链接改写,未核 sig-orchestration-engine 仓内是否已落地同名文件。

## 盲区核对(每期必做)
- **mind-cluster PATHPREFIX vs `contents/component` 差集**:19 个目录(ascend-clusterops-agent / ascend-common / ascend-device-plugin / ascend-docker-runtime / ascend-dynamic-resource-allocation / ascend-faultdiag / ascend-faultdiag-online / ascend-for-volcano / ascend-operator / clusterd / container-manager / dpu-exporter / infer-operator / k8s-rdma-shared-dev-plugin / mindio / noded / npu-exporter / taskd / ub-host-device-cni)与清单**完全一致,差集为空**。
- **不带 PATHPREFIX 的全量 compare**:51 文件中 19 个在 `component/` 之外 —— `tests/st`(9)、`docs/zh`(8)、`.gitcode/workflows`(1)、`helm-deploy-tool/app`(1)、`pre-commit/typos.toml`(1)。其中 `helm-deploy-tool/app/values.yaml` 不在 `helm-deploy-tool/app/charts` 前缀内,**本期靠全量 compare 才看到**(已写入正文);`tests/st` 仍按既有决定不纳入 PATHPREFIX。
- **POC 分支 HEAD**(compare 只跟默认分支的已知盲区):`poc_master_superpod-defrag` 仍停在 `f393144d`、`poc_master_volcano-refactor` 仍停在 `8c044036`(12-01 核实为纯 master 同步),两者本期**均未移动**。
- **空壳仓实查**:`openFuyao/compute-fusion` `commits?per_page=3` 仍只有 2026-10-23 的 `f436b509 Initial commit`,继续不纳入扫描。
- **openFuyao 组织全量仓名核对**(`orgs/openFuyao/repos` 三页,共 ~130 仓):NPU/算力相关无新增仓,表内 11 仓齐全。新注意到 `sig-orchestration-engine`(vNPU 文档去处,文档仓,不纳入代码 diff)、`vllm-ascend` / `InferNex`(推理栈,归 ai-infra-ecosystem / openfuyao-weekly 视角)、`ub-ssu-csi` / `sig-ub-enable`(UB 存储/使能,暂观察)。

## 本期无实质改动(折叠)
<details><summary>10 个 repo EMPTY(无新提交)</summary>

- npu-operator(c1713a9d,tag v26.9.0)
- npu-container-toolkit(c720a3b8,tag v26.9.0)
- npu-driver-installer(bd1b2a9e,tag v26.9.0)
- npu-node-provision(717ef777,tag v26.6.0)
- npu-dra-plugin(4f20ad9b,tag v26.9.0)
- npu-feature-discovery(4ba6e58e,tag v26.9.0)
- volcano-ext(0f265f98,tag v1.9.0)
- ub-network-device-plugin(9cc5dbdd,tag v26.9.0)
- ub-network-bandwidth-operator(d4ee1a47)
- equivalent-compute-unit(25666bcf)
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=mind-cluster sha=e70cd179fb670fad5edf11d8ef75734f8bcd02c0 tag=v26.3.0-beta.2 scanned=2026-12-05 -->
<!-- ANCHOR repo=npu-operator sha=c1713a9d7bd3554519384af7b982cd3cdf920e86 tag=v26.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-05 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-05 -->
