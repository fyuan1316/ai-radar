# NVIDIA 算力栈 diff 雷达 2026-12-04

## 摘要
- **DCGM 4.7.1(GitHub 上只有一个 squash 提交,125 个文件)收紧了诊断接口,也新增了健康检查能力查询**:hostengine 的诊断模块只接受 `dcgm_diag_msg_run_version13` 一个 wire 版本,原来兼容的 v5~v12 运行请求全部返回 `DCGM_ST_VER_MISMATCH`。`dcgmi diag --debugLogFile` 下线,改成 `--log-filename`:参数只接受文件名(不能带路径、不能以 `.`/`-` 开头、不能含 `..`),日志由 hostengine 写到自身日志旁边的 `nvvs/` 子目录。新增 `dcgmHealthGetSupportedSystems`(查询 hostengine 支持哪些健康子系统)和严格版 `dcgmHealthSet_v3`(掩码里有任何不支持的位就整体拒绝,原有 watch 不动)。公共头文件删掉了测试用的 `dcgmAddFakeInstances`。策略持久化 YAML 缺少 `policies` 键或其值不是列表时,原来静默当成无策略,现在直接报 `BADPARAM`。
- **KAI-Scheduler 修了两处分数 GPU 场景下的调度器记账问题**:① topology 插件计算域空闲资源时,原来只算整卡,现在只要作业里有分数 GPU 请求,就把节点上分片卡的剩余份额也计入;"同构作业"的判定从"资源类型相同"收紧为"每一维数量都相同",数量不同的作业改走求和判定;比例比较加了浮点容差。这些修的是异构 Pod 被误判 topology 资源不足(#2547)。② `Statement.Pipeline` 把共享 GPU Pod 挪到同节点另一张卡时,会替换节点上的原记录,回滚时没有恢复,现在 `unpipeline` 会把原记录放回去(#2534)。另外各组件开始暴露 `kai_build_info` 指标,新增每周四自动为 Active/Maintenance 分支准备补丁版的工作流。
- **L1/L2 只有小改动**:container-toolkit 的 `nvidia-cdi-refresh.service` 加了 `CAP_CHOWN`,修复 `NVreg_DeviceFileGID` 设为非 0 组的发行版上开机建设备节点失败的问题;gpu-operator validator 把多处重复创建 kube client 的代码收敛成 `sync.OnceValues` 单例;k8s-device-plugin 发版时会把 Helm chart 额外推到 `oci://ghcr.io/nvidia/k8s-device-plugin/charts`。没有任何仓改到 CRD(包括 `clusterpolicy_types.go`)。dra-driver 和 mig-parted 只有依赖 bump,dcgm-exporter、gpu-driver-container 没有新提交。

## 当日重要改变
- NVIDIA/DCGM [弃用/移除] `DcgmModuleDiag::ProcessMessage` 只认 `dcgm_diag_msg_run_version13`,`ProcessRun_v5`~`ProcessRun_v12` 和旧 `ProcessRun` 分派全部删除,旧客户端发的诊断请求会返回 `DCGM_ST_VER_MISMATCH`。`dcgmi diag --debugLogFile` 被移除,继续使用会报 "no longer supported; use --log-filename"。https://github.com/NVIDIA/DCGM/commit/6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf
- NVIDIA/DCGM [弃用/移除] `dcgm_agent.h` 删除公共 API 声明 `dcgmAddFakeInstances`(仅测试用途)。https://github.com/NVIDIA/DCGM/commit/6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf
- NVIDIA/DCGM [新能力] 新增导出符号 `dcgmHealthGetSupportedSystems` 和 `dcgmHealthSet_v3`(见 `dcgmlib.linux_def`),health 模块新增子请求 `DCGM_HEALTH_SR_GET_SUPPORTED_SYSTEMS` 和 `DCGM_HEALTH_SR_SET_SYSTEMS_V3`。https://github.com/NVIDIA/DCGM/commit/6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf
- NVIDIA/gpu-operator [弃用/移除](标题含 remove,按规则列出)#3286 删除 `CUDA`/`Plugin`/`MOFED`/`CCManager` 结构体里的 `kubeClient` 字段和 `setKubeClient` 方法。这是内部重构,但有一处行为变化:metrics 组件在 kube client 初始化失败时会直接退出。https://github.com/NVIDIA/gpu-operator/pull/3286

## NVIDIA/gpu-operator: e830d685 -> 08d41fdd
- 比较: e830d6853b0cdaa27fd9ced162adc3049e0cc1ea -> 08d41fdd | ahead=4 | files=3 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/e830d6853b0cdaa27fd9ced162adc3049e0cc1ea...08d41fdd864aa6283fb222794d78f22cea18f7cd
- 两个提交:#3286 https://github.com/NVIDIA/gpu-operator/pull/3286 ,#3310(distroless/cc v4.2.3→v4.2.4 基础镜像)https://github.com/NVIDIA/gpu-operator/pull/3310

### AI 总结重点(源码 diff 为据)
- **`nvidia-validator` 的 kube client 改成进程级懒加载单例**:新增包级变量 `getKubeClient = sync.OnceValues(...)`。`getNode(ctx)` 不再接收 client 参数;`getWorkloadConfig`、`isDriverManagedByOperator`、`Plugin.validate/runWorkload`、`MOFED.validate`、metrics 的 `watchDevicePluginValidation` 里各自的 `rest.InClusterConfig()`+`kubernetes.NewForConfig()` 都删掉了,改为调用这个单例。`sync.OnceValues` 连错误也会缓存,所以 InClusterConfig 第一次失败后,同一进程里后续调用都会直接拿到同一个错误,不会再重试,只能靠容器重启恢复。
  <details><summary>代码依据 cmd/nvidia-validator/main.go</summary>

  ```diff
  +// getKubeClient returns the in-cluster k8s client. The client is created lazily on first use
  +// and the same client object then returned thereafter during subsequent calls of this method.
  +var getKubeClient = sync.OnceValues(func() (kubernetes.Interface, error) {
  +	kubeConfig, err := rest.InClusterConfig()
  ...
  -func getNode(ctx context.Context, kubeClient kubernetes.Interface) (*corev1.Node, error) {
  +func getNode(ctx context.Context) (*corev1.Node, error) {
  +	kubeClient, err := getKubeClient()
  +	if err != nil {
  +		return nil, err
  +	}
  ```
  </details>
- **metrics 组件的失败模式变了**:原来只有 `watchDevicePluginValidation` 这一个 goroutine 在拿不到 client 时打日志后 `return`,其他指标照常导出;现在 `NodeMetrics.Run()` 一开始就调用 `getKubeClient()`,失败就整体返回错误,不再启动 Prometheus 服务。代码注释说明这是有意为之:client 只初始化一次,不能接受"部分组件跑着、部分拿不到 client"的状态。
  <details><summary>代码依据 cmd/nvidia-validator/metrics.go</summary>

  ```diff
   func (nm *NodeMetrics) Run() error {
  +	_, err := getKubeClient()
  +	if err != nil {
  +		// exit early on error as getKubeClient is only executed once; We want the metrics validator
  +		// component to only run when the kube client is initialised successfully.
  +		return fmt.Errorf("metrics: Error getting kubernetes client: %w", err)
  +	}
  ```
  </details>

### 后续发展方向 [AI]
- validator 在逐步去掉每个组件各自持有的状态(本期是 client,上期是 DRA 渲染期校验),朝"无状态校验函数+共享依赖"的形态收敛,方便以后给 DRA 路径加新的校验组件。证据只覆盖 validator 二进制,operator 控制器侧本期没有改动;`clusterpolicy_types.go` 也没有改动。

## NVIDIA/nvidia-container-toolkit: 5ab14296 -> dd09ecbb
- 比较: 5ab1429630c4eeeea3a7482a2634e699691f7a35 -> dd09ecbb | ahead=2 | files=2 | Release: v1.20.2
- https://github.com/NVIDIA/nvidia-container-toolkit/compare/5ab1429630c4eeeea3a7482a2634e699691f7a35...dd09ecbbf0cf3270635d24f51867d2b238522c78
- #2249 https://github.com/NVIDIA/nvidia-container-toolkit/pull/2249

### AI 总结重点(源码 diff 为据)
- **`nvidia-cdi-refresh.service` 的 `CapabilityBoundingSet` 从 `CAP_SYS_MODULE CAP_SYS_ADMIN CAP_MKNOD` 扩成再加 `CAP_CHOWN`**。驱动模块参数 `NVreg_DeviceFileGID` 设为非 0 组时,`nvidia-ctk system create-device-nodes` 建完 `/dev/nvidia*` 还要 chown 到这个组;原来的能力集里没有 CAP_CHOWN,开机时建节点会失败,CDI spec 也就生成不出来。e2e 新增用例,用 `systemctl show ... -p CapabilityBoundingSet` 检查这 4 个能力都在。
  <details><summary>代码依据 deployments/systemd/nvidia-cdi-refresh.service</summary>

  ```diff
  -CapabilityBoundingSet=CAP_SYS_MODULE CAP_SYS_ADMIN CAP_MKNOD
  +# CAP_CHOWN is required when the NVreg_DeviceFileGID module parameter is configured
  +# with a non-zero group id. 
  +CapabilityBoundingSet=CAP_SYS_MODULE CAP_SYS_ADMIN CAP_MKNOD CAP_CHOWN
  ```
  </details>

### 后续发展方向 [AI]
- 主机侧 systemd 生成 CDI spec 的方式在持续补发行版兼容性(上期修 iGPU minor,本期修设备文件属组),说明"主机预生成 CDI + 容器按名引用"正在成为默认路径。证据只覆盖 systemd unit,toolkit 运行时 hook 本期没有改动。

## NVIDIA/k8s-device-plugin: d3d228e5 -> 0060a52e
- 比较: d3d228e55ef653f97e8ad49d2e746c42fa54385c -> 0060a52e | ahead=4 | files=4 | Release: v0.20.2
- https://github.com/NVIDIA/k8s-device-plugin/compare/d3d228e55ef653f97e8ad49d2e746c42fa54385c...0060a52e052f7e0ab7cc5021de0dda9f6608db6f
- #2086 https://github.com/NVIDIA/k8s-device-plugin/pull/2086 ;#2183 是 distroless/go v4.2.2→v4.2.3 基础镜像 bump(标题以 build(deps) 开头,被 helper 过滤,已用 compare API 核对过)

### AI 总结重点(源码 diff 为据)
- **`hack/update-helm-index.sh` 新增 `--oci-repo` 参数**:除了照旧更新 gh-pages 上的 `index.yaml`,还会对每个 chart 包执行 `helm push "$asset" "${OCI_REPO}"`。`publish-helm.yaml` 工作流加了 `packages: write` 权限,先 `helm registry login ghcr.io`,再推到 `oci://ghcr.io/${GITHUB_REPOSITORY,,}/charts`(仓库名转小写,即 `ghcr.io/nvidia/k8s-device-plugin/charts`)。原来的 `https://nvidia.github.io/k8s-device-plugin` 传统 Helm 仓库保留。
  <details><summary>代码依据 hack/update-helm-index.sh / .github/workflows/publish-helm.yaml</summary>

  ```diff
  +if [[ -n "${OCI_REPO}" ]]; then
  +	for asset in $asset_local; do
  +		echo "Pushing $asset to ${OCI_REPO}..."
  +		helm push "$asset" "${OCI_REPO}"
  +	done
  +fi
  ...
  -        ./hack/update-helm-index.sh --helm-repo-path $HELM_REPO_PATH --version ${{ github.event.release.tag_name }}
  +        echo "${GH_TOKEN}" | helm registry login ghcr.io -u "${GITHUB_ACTOR}" --password-stdin
  +        ./hack/update-helm-index.sh --helm-repo-path $HELM_REPO_PATH --version ${{ github.event.release.tag_name }} --oci-repo "oci://ghcr.io/${GITHUB_REPOSITORY,,}/charts"
  ```
  </details>

### 后续发展方向 [AI]
- 从下一个 release 起,device-plugin chart 可以 `helm install oci://ghcr.io/nvidia/k8s-device-plugin/charts/...` 直接拉取,对离线环境镜像同步更友好(chart 和镜像可以走同一套 OCI 仓库)。插件代码本身仍然没有改动,这一条只说明分发渠道变了。

## NVIDIA/DCGM: 9fae2867 -> 6ef20c75
- 比较: 9fae2867e6e5264fa0fca22a07dc898d591baa21 -> 6ef20c75 | ahead=1 | files=125 | Release: —(GitHub 没有 release 对象,提交标题为 "DCGM 4.7.1 (#325)")
- https://github.com/NVIDIA/DCGM/compare/9fae2867e6e5264fa0fca22a07dc898d591baa21...6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf
- 单个 squash 提交:https://github.com/NVIDIA/DCGM/commit/6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf 。helper 默认的 patch 节选主要被测试文件和日志实现占满,`dcgm_agent.h`、`dcgm_structs.h`、`dcgm_health_structs.h`、`dcgm_diag_structs.h`、`dcgmlib.linux_def`、`DcgmModuleHealth.cpp`、`CommandLineParser.cpp`、`DcgmPolicyPersistent.cpp` 的 patch 是用 compare API 另外拉取的

### AI 总结重点(源码 diff 为据)
- **诊断运行请求的 wire 版本只保留一个**:`dcgm_diag_msg_run_version` 从 `version12` 升到 `version13`,两者布局相同(`dcgm_diag_msg_run_v12`),但模块入口只接受 13。`ProcessRun_v5`~`ProcessRun_v12` 和按版本分派的 `ProcessRun()` 全部删除,`DcgmDiagCommon.cpp` 里把 v7/v8/v9 旧结构转换到 v10 的 `ConvertToLatestRunDiag` 系列模板也删了。这意味着**用 4.7.0 及更早 libdcgm 编译的客户端连接 4.7.1 hostengine 跑 diag 会直接失败**(远程 hostengine 模式下尤其要注意版本对齐)。
  <details><summary>代码依据 modules/diag/DcgmModuleDiag.cpp / modules/diag/dcgm_diag_structs.h</summary>

  ```diff
  -    if (moduleCommand->version == dcgm_diag_msg_run_version12)
  -    {
  -        return ProcessRun_v12(std::bit_cast<dcgm_diag_msg_run_v12 *>(moduleCommand));
  -    }
  -    else if (moduleCommand->version == dcgm_diag_msg_run_version11)
  ...
  -    log_error("Version mismatch {:x} != {:x}", moduleCommand->version, dcgm_diag_msg_run_version);
  -    return DCGM_ST_VER_MISMATCH;
  +                if (moduleCommand->version != dcgm_diag_msg_run_version13)
  +                    retSt = DCGM_ST_VER_MISMATCH;
  ...
  +                    retSt = ProcessRun_v13(std::bit_cast<dcgm_diag_msg_run_v12 *>(moduleCommand));
  ---
  -#define dcgm_diag_msg_run_version   dcgm_diag_msg_run_version12
  +#define dcgm_diag_msg_run_version13 MAKE_DCGM_VERSION(dcgm_diag_msg_run_v12, 13)
  +#define dcgm_diag_msg_run_version   dcgm_diag_msg_run_version13
  ```
  </details>
- **诊断 debug 日志不再接受客户端传入的任意路径,收口到 hostengine 指定目录**:新增 `dcgmRunDiag_version11`,布局与 v10 相同,但 `debugLogFile` 字段的含义改为文件名。`ProcessRun_v13` 的处理流程:先用 `dcgm_diag_common_is_valid_log_filename` 校验文件名,只允许 `[A-Za-z0-9_.-]`,开头不能是 `.`/`-`,不能含 `..`,长度小于 128;再通过 `GetConfiguredLogFilePath` 拿到 hostengine 日志路径(必须是绝对路径),在它旁边建 `nvvs/` 目录(权限 0700,打开时用 `O_NOFOLLOW`);如果配置了 service account,再 `fchown` 给该账户。`-` 表示输出到控制台。`dcgmi diag` 删除 `--debugLogFile`,新增 `--log-filename`,传旧参数会抛出 "no longer supported"。这一组改动的效果是:hostengine 以 root 运行时,客户端不能再让它往任意路径写文件(堵住路径穿越/任意写)。
  <details><summary>代码依据 modules/diag/DcgmDiagCommon.cpp / modules/diag/DcgmModuleDiag.cpp / dcgmi/CommandLineParser.cpp</summary>

  ```diff
  +bool dcgm_diag_common_is_valid_log_filename(std::string_view filename)
  +{
  +    if (filename.empty() || filename.size() >= DCGM_PATH_LEN || filename.front() == '.' || filename.front() == '-'
  +        || filename.find("..") != std::string_view::npos)
  +    {
  +        return false;
  +    }
  ---
  +        DcgmNs::Utils::FileHandle directoryFd(open(directory.c_str(), O_RDONLY | O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC));
  ...
  +            if (fchown(directoryFd.Get(), credentials->uid, credentials->gid) != 0
  +                || fchmod(directoryFd.Get(), S_IRWXU) != 0)
  ---
  -    TCLAP::ValueArg<std::string> debugLogFile("",
  -                                              "debugLogFile",
  +    TCLAP::ValueArg<std::string> logFilename("",
  +                                             "log-filename",
  +                                             "Filename for the diagnostic debug log. The file is written in the nvvs "
  +                                             "directory next to the hostengine log. Use '-' for console logging.",
  ...
  +    if (retiredLogFile.isSet())
  +    {
  +        throw TCLAP::CmdLineParseException(
  +            "--debugLogFile is no longer supported; use --log-filename with a filename only");
  +    }
  ```
  </details>
- **健康检查新增能力查询和严格设置**:`dcgmHealthGetSupportedSystems` 返回 hostengine 支持的健康子系统位掩码(由 `DcgmHealthWatch::GetSupportedSystems()` 编译期给出,当前为 PCIE/NVLINK/MEM/INFOROM/THERMAL/POWER/DRIVER/NVSWITCH_NONFATAL/NVSWITCH_FATAL/CONNECTX/IMEX)。`dcgmHealthSet_v3` 走新增的 `SetWatchesStrict`:掩码里有任何不支持的位就返回 `DCGM_ST_NOT_SUPPORTED`,已配置的 watch 保持不变;`DCGM_HEALTH_WATCH_ALL` 会被展开为所有支持的子系统。老 hostengine 不认识这两个调用,会返回 `DCGM_ST_FUNCTION_NOT_FOUND`。原来的 `dcgmHealthSet_v2` 保持宽松语义,内部消息改名为 `_v2` 并显式写出版本号。
  <details><summary>代码依据 dcgmlib/dcgm_agent.h / modules/health/DcgmHealthWatch.h / modules/health/DcgmModuleHealth.cpp</summary>

  ```diff
  +dcgmReturn_t DCGM_PUBLIC_API dcgmHealthSet_v3(dcgmHandle_t pDcgmHandle, dcgmHealthSetParams_v2 const *params);
  +dcgmReturn_t DCGM_PUBLIC_API dcgmHealthGetSupportedSystems(dcgmHandle_t pDcgmHandle,
  +                                                           dcgmHealthSupportedSystems_t *supportedSystems);
  ---
  +    [[nodiscard]] static constexpr dcgmHealthSystems_t GetSupportedSystems()
  +    {
  +        return static_cast<dcgmHealthSystems_t>(
  +            DCGM_HEALTH_WATCH_PCIE | DCGM_HEALTH_WATCH_NVLINK | DCGM_HEALTH_WATCH_MEM | DCGM_HEALTH_WATCH_INFOROM
  +            | DCGM_HEALTH_WATCH_THERMAL | DCGM_HEALTH_WATCH_POWER | DCGM_HEALTH_WATCH_DRIVER
  +            | DCGM_HEALTH_WATCH_NVSWITCH_NONFATAL | DCGM_HEALTH_WATCH_NVSWITCH_FATAL | DCGM_HEALTH_WATCH_CONNECTX
  +            | DCGM_HEALTH_WATCH_IMEX);
  +    }
  ---
  +            case DCGM_HEALTH_SR_SET_SYSTEMS_V3:
  +                retSt = ProcessSetSystemsV3(reinterpret_cast<dcgm_health_msg_set_systems_v3 const *>(moduleCommand));
  ```
  </details>
- **策略持久化 YAML 的解析变严格**:`ParseYamlFile` 遇到缺少 `policies` 键、或该键不是 YAML 列表时,原来只打一条 `log_debug("No policies found")`,当作无策略继续;现在 `log_error` 并返回 `DCGM_ST_BADPARAM`。`LoadPolicies` 新增 `rejectEmptyPoliciesSequence` 参数,可以由调用方决定空列表是否算错误。用户手写的策略文件如果结构不对,升级后会从"静默无策略"变成"加载失败"。
  <details><summary>代码依据 modules/policy/DcgmPolicyPersistent.cpp</summary>

  ```diff
  -        if (!root[YAML_KEY_POLICIES.data()] || !root[YAML_KEY_POLICIES.data()].IsSequence())
  +        if (!root[YAML_KEY_POLICIES.data()])
           {
  -            log_debug("No policies found in file");
  +            log_error("Config file missing required '{}' sequence", YAML_KEY_POLICIES);
  +            return DCGM_ST_BADPARAM;
  +        }
  +        if (!root[YAML_KEY_POLICIES.data()].IsSequence())
  +        {
  +            log_error("Config file '{}' must be a YAML sequence", YAML_KEY_POLICIES);
  +            return DCGM_ST_BADPARAM;
  +        }
  ```
  </details>
- **其他公共头改动**:新增宏 `DCGM_ENTITY_GROUP_ENTITIES_MAX`(取 NvLink 总数和 CPU 核总数中的较大值),文档说明 `dcgmGetEntityGroupEntities` 应按它分配数组;新增 `DCGM_PATH_LEN_V2 256`;`dcgmStartEmbedded_v2` 开始接受 `dcgmStartEmbeddedV2Params_v3`;`dcgmAddFakeInstances` 声明被删除。
  <details><summary>代码依据 dcgmlib/dcgm_structs.h / dcgmlib/dcgm_agent.h</summary>

  ```diff
  +#define DCGM_ENTITY_GROUP_ENTITIES_MAX                                      \
  +    ((DCGM_NVLINK_MAX_LINKS > (DCGM_MAX_NUM_CPUS * DCGM_MAX_NUM_CPU_CORES)) \
  +         ? DCGM_NVLINK_MAX_LINKS                                            \
  +         : (DCGM_MAX_NUM_CPUS * DCGM_MAX_NUM_CPU_CORES))
  ---
  -dcgmReturn_t DCGM_PUBLIC_API dcgmAddFakeInstances(dcgmHandle_t pDcgmHandle, dcgmMigHierarchy_v2 *hierarchy);
  ```
  </details>

### 后续发展方向 [AI]
- **DCGM 在把 hostengine 当成多租户安全边界来加固**:日志路径不再由客户端决定、目录改为 0700 并 chown 给 service account、旧 wire 版本被砍掉、策略文件从宽松解析改为严格校验,都是在缩小"客户端能让以 root 运行的 hostengine 做什么"的范围。如果我们的产品在 GPU 节点上暴露远程 hostengine(例如共享 nv-hostengine 让多个 exporter/诊断 Pod 连接),升级到 4.7.1 时**客户端和服务端的 libdcgm 必须同时升级**。证据只覆盖 diag/health/policy 模块,profiling 字段和 dcgm-exporter 的指标语义本期没有改动(dcgm-exporter 无新提交)。
- **健康检查从"开了再说"走向"先问能力再配置"**:有了 `GetSupportedSystems` 加 strict set,上层(dcgm-exporter、DRA driver 的健康监控、gpu-operator 的 validator)可以先探测 IMEX、ConnectX 等新子系统是否支持再决定是否打开,不用再靠返回错误码去猜。这与上期 dra-driver 向 kubelet 上报设备健康(KEP-4680)是同一个方向,但目前没有看到任何上层仓调用新 API。

## kai-scheduler/KAI-Scheduler: ae8ff2a3 -> cb38544b
- 比较: ae8ff2a3f03e5bd7b0da08e35026b64e621f6e77 -> cb38544b | ahead=6 | files=39 | Release: v0.19.1(releases 列表里最大的 semver 仍是 v0.19.1,与上期一致,不算版本跨档)
- https://github.com/kai-scheduler/KAI-Scheduler/compare/ae8ff2a3f03e5bd7b0da08e35026b64e621f6e77...cb38544bcc355206becaa5d71f828574a496c2b7
- 提交:#2547 https://github.com/kai-scheduler/KAI-Scheduler/pull/2547 ;#2534 https://github.com/kai-scheduler/KAI-Scheduler/pull/2534 ;#2757 https://github.com/kai-scheduler/KAI-Scheduler/pull/2757 ;#2880/#2889(发版工具链);#2879 是 action bump(已核对)

### AI 总结重点(源码 diff 为据)
- **topology 插件的空闲资源计算开始计入分数 GPU**:`calcSubTreeFreeResources` 和 `calcSubTreeAllocatable` 合并成一次遍历 `calcSubTreeCapacity(domain, representor, includeSharedFractions)`。只要作业里有任一 task 的 GPU 请求在 (0,1) 之间,就把叶子节点的 `node.AvailableSharedGPUFractions()` 加进域的 `IdleOrReleasingVector[GPU]`;原来这里写的是 `// Ignore fractions of GPUs for now`。`calcNodeAccommodation` 也改为接收已经算好的 `sharedGPUFractions`,不再根据 `maxPodVector` 自己判断。效果:由分片卡余量组成的拓扑域,不会再因为"整卡空闲为 0"而被误判放不下分数 GPU 作业。
  <details><summary>代码依据 pkg/scheduler/plugins/topology/job_filtering.go</summary>

  ```diff
  -	calcSubTreeFreeResources(domain)
  -	if useRepresentorPodsAccounting(tasks) {
  -		if err := t.calcTreeAllocatable(tasks, domain); err != nil {
  -			return nil, err
  -		}
  -	}
  +	calcTreeCapacity(tasks, domain)
  ...
  -			// Ignore fractions of GPUs for now
  +			var sharedGPUFractions float64
  +			if includeSharedFractions {
  +				sharedGPUFractions = node.AvailableSharedGPUFractions()
  +				domain.IdleOrReleasingVector.Set(resource_info.GPUIndex,
  +					domain.IdleOrReleasingVector.Get(resource_info.GPUIndex)+sharedGPUFractions)
  +			}
  ```
  </details>
- **"同构作业"判定变严格,异构作业改走求和判定**:`useRepresentorPodsAccounting` 原来只看"是否都用 GPU、扩展资源类型是否一致",类型相同但数量不同(例如 1 卡和 4 卡混合)的作业仍按同构处理,用最大 Pod 向量 `maxPodResourcesVector` 估算每个域能放下几个 Pod,结果偏保守,导致误拒。现在逐维比较 `ResReqVector`,任何一维数量不同就返回 false,改按资源总和判定。`checkJobDomainFit` 的比例比较也从 `>` 改为 `!LessOrEqualWithTolerance`,避免 0.1+0.2 这类浮点误差导致恰好装满的场景被拒。
  <details><summary>代码依据 pkg/scheduler/plugins/topology/job_filtering.go</summary>

  ```diff
  -	vectorMap := tasks[0].VectorMap
  -	extendedResources := map[int]int{}
  -	podsUsingGpu := 0
  ...
  +	request := tasks[0].ResReqVector
  +	for _, task := range tasks[1:] {
  +		for i := 0; i < max(len(request), len(task.ResReqVector)); i++ {
  +			if request.Get(i) != task.ResReqVector.Get(i) {
  +				return false
  ...
  -	if getJobRatioToFreeResources(tasksResources, domain, vectorMap, dbc) > maxAllocatableTasksRatio {
  +	jobRatio := getJobRatioToFreeResources(tasksResources, domain, vectorMap, dbc)
  +	if !resource_info.LessOrEqualWithTolerance(jobRatio, maxAllocatableTasksRatio) {
  ```
  </details>
- **共享 GPU Pod 在同节点换卡后回滚,原记录会被恢复**:`Statement.Pipeline` 在 `gpuPlacementChanged` 时记下被替换的 `taskOnNode`,作为 `replacedTaskOnNode` 传给 `unpipeline`。回滚时如果它不为空,就把它写回 `node.PodInfos[PodKey]`。代码注释说明:`ConsolidateSharedPodInfoToDifferentGPU` 本来就没有释放这条记录对应的资源,所以只需要恢复记录,不需要再回补资源。原来回滚后记录丢失,这张共享卡在会话内的记账就会出错。changelog fragment 的描述是"double-counts",与 patch 的实际修法(恢复记录)相符,没有夸大。
  <details><summary>代码依据 pkg/scheduler/framework/statement.go</summary>

  ```diff
  +	var replacedTaskOnNode *pod_info.PodInfo
   	if gpuPlacementChanged {
  +		replacedTaskOnNode = taskOnNode
  ...
  +		if replacedTaskOnNode != nil {
  +			// ConsolidateSharedPodInfoToDifferentGPU never released the replaced record's resources, so only restore the record.
  +			node.PodInfos[pod_info.PodKey(replacedTaskOnNode.Pod)] = replacedTaskOnNode
  +		}
  ```
  </details>
- **所有组件都暴露 `kai_build_info` 指标**:新增 `pkg/common/version/metrics.go`,`RegisterMetrics` 注册一个常量 Gauge(值为 1,标签为 component/version/git_commit/go_version),scheduler、binder、operator、podgrouper、queuecontroller 等 9 个 `cmd/*/main.go` 在启动时调用。构建时没有注入 ldflags 的,version/git_commit 标签报 `Not provided.`。
  <details><summary>代码依据 pkg/common/version/metrics.go / cmd/scheduler/main.go</summary>

  ```diff
  +	buildInfo := prometheus.NewGauge(prometheus.GaugeOpts{
  +		Name: "kai_build_info",
  +		Help: "Build information for a KAI component.",
  +		ConstLabels: prometheus.Labels{
  +			"component":  component,
  +			"version":    gitVersion,
  ...
   func main() {
  +	version.RegisterMetrics(prometheus.DefaultRegisterer, "scheduler")
  ```
  </details>
- **每周自动为补丁版准备 changelog**:新增 `hack/weekly_patch_release.py` 和 `release-weekly.yaml`(每周四 09:00 柏林时间)。脚本从 `SUPPORT.md` 的 Support Matrix 读取状态为 Active/Maintenance 的 `vX.Y` 分支,对每个分支取可达的最高稳定 tag;如果之后有新提交,且没有打开的 `release/prepare-*` PR,就以 `vX.Y.(Z+1)` 为版本触发 `release-prepare.yaml`。下一个 tag 如果已经存在于分支历史之外,直接报错,不跳号。
  <details><summary>代码依据 hack/weekly_patch_release.py</summary>

  ```diff
  +    latest = max(stable, key=lambda tag: int(tag.rsplit(".", 1)[1]))
  +    if run("git", "rev-list", "--count", f"{latest}..{ref}") == "0":
  +        print(f"{branch}: no commits since {latest}")
  +        return None
  +    version = f"{branch}.{int(latest.rsplit('.', 1)[1]) + 1}"
  +    # A tag outside this branch must never be reused or silently skipped over.
  ```
  </details>

### 后续发展方向 [AI]
- **分数 GPU 正在打通到 topology-aware 调度**:上期 binder 收敛了分数 GPU ConfigMap 的写入,本期 topology 域容量开始计入分片余量,回滚链路也补上了共享 GPU 记录。KAI 在把"分数 GPU + 拓扑约束 + consolidation"三者的交互做成可以一起用的组合,而不是互斥的特性。证据只覆盖 topology 插件和 statement 层,没有看到 DRA 分数设备(`sharedDRAGpuDiscount`)和 topology 的结合改动。
- **发布节奏机械化**:每周自动准备补丁版,加上已有的多条 LTS 线(v0.12/v0.14/v0.16/v0.18/v0.19 并行发版),说明 KAI 后续会有更多跨分支的 backport release。我们判断"版本跨档"时更要以 releases 列表里的最大 semver 为准,不能看最新一条 release。`kai_build_info` 则方便在多版本并存的集群里按组件核对版本。

## 本期无实质改动(折叠)
- NVIDIA/gpu-driver-container:9747c55b 无新提交
- NVIDIA/dcgm-exporter:517dd340 无新提交(Release 仍是 4.10.0)
- kubernetes-sigs/dra-driver-nvidia-gpu:4e5fbc45 -> cf3baf81,只有 #1646 GitHub Actions 依赖 bump(setup-go、codeql-action 的 pin sha),3 个 workflow 文件,全量标题和 patch 已核对
- NVIDIA/mig-parted:7452e1ae -> 89e02642,只有 #609 基础镜像 distroless/go v4.2.3→v4.2.4,全量标题和 patch 已核对

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=08d41fdd864aa6283fb222794d78f22cea18f7cd branch=main release=v26.7.3 scanned=2026-12-04 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=dd09ecbbf0cf3270635d24f51867d2b238522c78 branch=main release=v1.20.2 scanned=2026-12-04 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=9747c55b03d85700074b8052c9119a637bbbe1df branch=main release=— scanned=2026-12-04 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=0060a52e052f7e0ab7cc5021de0dda9f6608db6f branch=main release=v0.20.2 scanned=2026-12-04 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=cf3baf81ab4036742dee153cddfae9fc9210ff0b branch=main release=v0.5.1 scanned=2026-12-04 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-04 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=89e02642f8c47c4c831bb764dafaa9b64b1f2307 branch=main release=v0.15.2 scanned=2026-12-04 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=cb38544bcc355206becaa5d71f828574a496c2b7 branch=main release=v0.19.1 scanned=2026-12-04 -->
