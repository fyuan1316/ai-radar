# 昇腾算力栈 diff 雷达 2026-12-06

## 摘要
- **rdma-dp 的 DPU UB 故障判据修正，同时推翻了 12-04 那期报过的"判据变宽"**:`check_ub_lane` 改回只在 `0x0 < cur < cap` 时报降 lane(断链交给端口检测),`check_ub_port` 从"全部端口都断才报"改成"任一端口断就报"。MR 正文证实，此前实际表现是**单端口断链时不报 `ub_port_down`(21000022),却误报 `ub_lane_down`(21000023)**。
- **mindio TFT 新增原生 STOP 通道**:`tft_init_processor` 新增仅限关键字传参的 `c_stop_hook=(abort_addr, timeout_ms, set_device_addr)`。C++ 侧 `HandleDeviceStopCallback` 会先在 TFT 接收线程里直接调 CANN 的 set-device 与 abort 函数指针，再走 Python STOP 回调，用来解决"训练线程持有 GIL、阻塞在 CANN 同步上时，Python STOP 回调进不去"的问题。dump 前 STOP 失败改为立即返回失败回包，不再继续 CLEAN 和保存。
- **mindio TFT 另有两处稳定性修复**:`HandleDumpCkpt` 入口把 `repairType_` 强制设为 `CRT_DUMP`,修复 retry 之后紧接着临终保存时，clean 回调读到 `retry`、误走 HCCL 恢复分支并超时的问题;非 UT 构建加 `-Wl,-Bsymbolic-functions`,规避 TFT 导出的 `std::` 弱符号被 CANN 同名符号抢占(两边 CXX11 ABI 不一致)导致的 `free(): invalid pointer`。

## 当日重要改变
- mind-cluster [行为变更] `k8s-rdma-shared-dev-plugin/pkg/fault/scripts/fault_detection.sh` 改了 UB 故障判据：端口检测从"全部断"改为"任一断",降 lane 检测排除 `cur=0x0`。**12-04 那期报的"断链也报降 lane"被确认是缺陷，现已纠正**。https://gitcode.com/Ascend/mind-cluster/commit/92722989ece5742bac44655740d69539463aa3c3
- mind-cluster [接口新增] mindio TFT 对外 API `tft_init_processor` 新增 `c_stop_hook` 关键字参数，SWIG 新导出 `set_device_c_stop_callback`,超时范围 [1, 2160000] ms(36 min)。不传时保持原有 Python STOP 路径。https://gitcode.com/Ascend/mind-cluster/commit/498285eb1047801c78cb017f3d86f20edf8b2b3d
- mind-cluster [行为变更] TFT `Processor::StopAndCleanBeforeDump` 在 STOP 失败时直接 `return ret`,dump 改回失败的 `CKPT_REPLY`。此前只打错误日志，然后照常执行 CLEAN 和保存。https://gitcode.com/Ascend/mind-cluster/commit/498285eb1047801c78cb017f3d86f20edf8b2b3d

## mind-cluster: e70cd179 -> dc6a0083
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/e70cd179fb670fad5edf11d8ef75734f8bcd02c0...dc6a008340468df90f434c8e07fc78f74b3c8ded | tag: v26.3.0-beta.2 | commits=8 | files=14 | truncated=false
- 8 个提交里 4 个是 merge,4 个是实质提交:mindio 3 个(!5466 / !5448 / !5492),k8s-rdma-shared-dev-plugin 1 个(!5503)。14 个文件全部在 PATHPREFIX 之内(mindio 13 个，rdma-dp 1 个)。
- 读取方式:helper 的 patch 节选只给了 8 个文件，这里拉了 compare 全量 JSON,逐个读完 14 个文件的 patch;根因和验证情况来自 4 个 MR 的正文。

### AI 总结重点(源码 diff 为据)

- **k8s-rdma-shared-dev-plugin:UB 端口/降 lane 两个判据同时修正。12-04 的改动被确认有缺陷。**
  - `check_ub_port`:条件从 `down_count -eq $index && down_count -gt 0`(全部端口断开)改为 `down_count -gt 0`(任一端口断开)。注释同步改成"任一端口断开即成立"。
  - `check_ub_lane`:条件从 `cap != cur` 改为 `cur != 0x0 && cap != cur`,等于回到 12-04 之前的 `0<cur<cap` 语义;注释明确 `cur=0` 属于断链，交由 `check_ub_port` 上报。
  - 两处缺陷叠加的实际效果(MR !5503 正文):**单端口断链时不报 `ub_port_down`(21000022),反而误报 `ub_lane_down`(21000023);多端口全部断开时，同一端口会同时报端口断和降 lane**。脚本的 `true:`/`false:` 单行输出契约不变，Go 侧未改，也没有补 UT,验证只用了 mock 的 `hinicadm5 host_topo` 输出。
  <details><summary>代码依据 component/k8s-rdma-shared-dev-plugin/pkg/fault/scripts/fault_detection.sh</summary>

  ```diff
  -# 用于检测DPU的UB端口是否断开，该故障需要判定所有端口均断开才成立
  +# 用于检测DPU的UB端口是否断开，任一端口断开即成立
   function check_ub_port() {
  @@
  -	if [[ $down_count -eq $index && $down_count -gt 0 ]]; then
  +	if [[ $down_count -gt 0 ]]; then
   		result="true"
  @@ function check_ub_lane() {
  -	# 当cur为0时表示断链
  +	# 当cur为0时表示断链，不属于降lane（由check_ub_port上报）
  @@
  -		if [[ "$cap" != "$cur" ]]; then
  +		if [[ "$cur" != "0x0" && "$cap" != "$cur" ]]; then
   			down_count=$((down_count + 1))
  ```
  </details>

- **mindio TFT:新增原生 STOP hook,让设备中止不再依赖拿到 GIL。**
  - `c2python_api.cpp` 新增匿名命名空间内的 `DeviceCStopHook{fn, deviceId, timeoutMs, setDevice}` 和两个函数指针类型 `DeviceCStopFn = int(*)(int32_t, uint32_t)`、`DeviceCSetFn = int(*)(int32_t)`。
  - 新导出函数 `SetDeviceCStopCallback(fnAddr, deviceId, timeoutMs, setDeviceAddr=0)`,SWIG 名为 `set_device_c_stop_callback`。它把 Python 传入的 `uint64` 地址 `reinterpret_cast` 成函数指针，并校验 `fnAddr != 0` 且 `0 < timeoutMs <= MAX_C_STOP_TIMEOUT_MS(36*60*1000)`。
  - `HandleDeviceStopCallback` 的新顺序：若已登记 hook,先 `setDevice(deviceId)`,再 `fn(deviceId, timeoutMs)`(CANN abort);任一步返回非零就直接返回 `TTP_ERROR`,**不再调用 Python STOP**。两步都成功后，才继续调用原 `receiver_ptr->DeviceStopCallback()`。
  - `DestroyProcessor` 中把 hook 清零。
  - MR !5492 解释了为什么要先 set-device:双机复测时发现，abort 的目标是非零设备时,HCOMM 清理线程会按逻辑设备 0 查通道，然后失败。
  <details><summary>代码依据 component/mindio/tft/src/csrc/c2python_api/c2python_api.cpp</summary>

  ```diff
  +using DeviceCStopFn = int (*)(int32_t, uint32_t);
  +using DeviceCSetFn = int (*)(int32_t);
  +constexpr uint32_t MAX_C_STOP_TIMEOUT_MS = 36 * 60 * 1000;
  @@ static int HandleDeviceStopCallback()
  +    if (deviceCStopHook.fn != nullptr) {
  +        if (deviceCStopHook.setDevice != nullptr) {
  +            const int ret = deviceCStopHook.setDevice(deviceCStopHook.deviceId);
  +            if (ret != 0) {
  +                return TTP_ERROR;
  +            }
  +        }
  +        const int ret = deviceCStopHook.fn(deviceCStopHook.deviceId, deviceCStopHook.timeoutMs);
  +        if (ret != 0) {
  +            return TTP_ERROR;
  +        }
  +    }
       TTP_ASSERT_RETURN(receiver_ptr != nullptr, TTP_ERROR);
       return receiver_ptr->DeviceStopCallback();
  @@
  +static int SetDeviceCStopCallback(uint64_t fnAddr, int32_t deviceId, uint32_t timeoutMs, uint64_t setDeviceAddr = 0)
  +{
  +    TTP_ASSERT_RETURN(fnAddr != 0, TTP_ERROR);
  +    TTP_ASSERT_RETURN(timeoutMs > 0 && timeoutMs <= MAX_C_STOP_TIMEOUT_MS, TTP_ERROR);
  ```
  </details>

  - Python 侧：`tft_init_processor` 新增 `*, c_stop_hook=None`(只能按关键字传，原有位置参数调用不受影响)。`set_processor_callback(c_stop_hook)` 在注册 stop 回调后解包三元组并调用 `set_device_c_stop_callback(abort_addr, device_, timeout_ms, set_device_addr)`;**注册失败直接 `raise RuntimeError`**,不像其他回调那样先打日志。设备号用的是模块全局的 `device_`,不由调用方传入。
  <details><summary>代码依据 component/mindio/tft/src/python/framework_ttp/ttp_decorator.py</summary>

  ```diff
       enable_zit=False,
  +    *,
  +    c_stop_hook=None,
   ):
  @@
  -    set_processor_callback()
  +    set_processor_callback(c_stop_hook)
  @@
  +    if c_stop_hook is not None:
  +        abort_addr, timeout_ms, set_device_addr = c_stop_hook
  +        ret = ttp_c2python_api.set_device_c_stop_callback(abort_addr, device_, timeout_ms, set_device_addr)
  +        if ret != RET_OK:
  +            raise RuntimeError(f"Rank {rank_}: TFT native STOP registration returned {ret}")
  ```
  </details>

- **mindio TFT:STOP 等待从裸 `Condition.wait` 改为带谓词等待，修掉丢失唤醒和虚假唤醒。** 新增全局变量 `force_stop_acknowledged_`:`notify_stop_callback_return` 先置 True 再 `notify`;`stop_callback` 改用 `wait_for(lambda: force_stop_acknowledged_, ACTION_TIMEOUT)`;`tft_wait_next_action` 返回后、以及 `tft_init_processor` 中，都把它复位为 False。旧写法下，如果 notify 先于 wait 到达就会丢失唤醒，必然等到 `ACTION_TIMEOUT` 并返回 `RET_ERROR`。
  <details><summary>代码依据 component/mindio/tft/src/python/framework_ttp/ttp_decorator.py</summary>

  ```diff
  -        if not force_stop_cond_.wait(ACTION_TIMEOUT):
  +        if not force_stop_cond_.wait_for(lambda: force_stop_acknowledged_, ACTION_TIMEOUT):
  @@ def notify_stop_callback_return():
       with force_stop_cond_:
  +        force_stop_acknowledged_ = True
           force_stop_cond_.notify()
  @@ def tft_wait_next_action():
       ret = ttp_c2python_api.wait_next_action()
  +    # The training thread has left the STOP wait, so the acknowledgement no longer applies.
  +    with force_stop_cond_:
  +        force_stop_acknowledged_ = False
  ```
  </details>

- **mindio TFT:临终保存(dump)路径两处修正。**
  - (1) `Processor::HandleDumpCkpt` 校验完消息和 sn 后，立即设置 `repairType_ = ControllerRepairType::CRT_DUMP`。此前 worker 完成 retry 后会保留 `repairType_=retry`,随后收到 dump 时,stop/clean 回调读到的仍是 `retry`。MR !5466 记录了现场后果:PanGu 的 clean 因此走进 HCCL 进程组恢复分支，超时后在写盘前就被终止。新增 UT `dump_sets_repair_type_before_clean` 断言 clean 读到的是 `"dump"`。
  - (2) `StopAndCleanBeforeDump`:STOP 失败时直接 `return ret`,走现有的失败 `CKPT_REPLY` 分支;此前只打 error 日志，然后继续 CLEAN 和保存。
  <details><summary>代码依据 component/mindio/tft/src/csrc/framework/processor/processor.cpp</summary>

  ```diff
       TTP_ASSERT_RET_VOID_NO_LOG(CheckMsgSnAndReply(msg->sn, TTP_MSG_OP_CKPT_REPLY) != TTP_ERROR);
  +    repairType_ = ControllerRepairType::CRT_DUMP;
  @@ TResult Processor::StopAndCleanBeforeDump()
       if (ret != TTP_OK) {
           TTP_LOG_ERROR("rank:" << rank_ << " device stop failed before dump, ret: " << ret);
  -    } else {
  -        TTP_LOG_INFO("rank:" << rank_ << " device stop success before dump.");
  +        // Send the failed dump reply before exit. The EXIT handler wakes the framework waiter.
  +        return ret;
       }
  ```
  </details>

- **mindio TFT:规避 CANN 标准库符号抢占(构建层)。**
  - 非 UT 构建给共享库和模块库加 `-Wl,-Bsymbolic-functions`,让库内函数引用绑定到自身的定义。UT 构建不加，因为 mockcpp 依赖符号 interposition。
  - 根因(MR !5448):TFT 导出的 `std::` 模板弱符号与 CANN 平台库同名，而两边的 `_GLIBCXX_USE_CXX11_ABI` 不一致，导致 `std::string` 布局错配,`Processor::Start → IsValidIpV4` 的 `std::regex` 路径上出现 `free(): invalid pointer`。验证结果:`libttp_framework.so` 中 `_ZNSt8__detail9_Compiler` 的重定位从 42 降到 0。
  - 同期 `OutLogger::Instance()` 从头文件内联实现挪到新增的 `common_loggers.cpp`,双检锁改为 `std::atomic` + acquire/release。单例只在一个 TU 中定义，避免多个 so 各持一份 inline static。
  <details><summary>代码依据 component/mindio/tft/CMakeLists.txt + src/csrc/common/common_loggers.{h,cpp}</summary>

  ```diff
  +if(NOT BUILD_TESTS STREQUAL "ON")
  +    set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -Wl,-Bsymbolic-functions")
  +    set(CMAKE_MODULE_LINKER_FLAGS "${CMAKE_MODULE_LINKER_FLAGS} -Wl,-Bsymbolic-functions")
  +endif()
  ```
  ```diff
  -    static OutLogger *Instance()
  -    {
  -        static OutLogger *gLogger = nullptr;
  -        static std::mutex gMutex;
  ...
  +    static OutLogger *Instance();
  ```
  ```diff
  +    static std::atomic<OutLogger *> gLogger{nullptr};
  +    OutLogger *logger = gLogger.load(std::memory_order_acquire);
  ```
  </details>

### 后续发展方向 [AI]
- **断点续训的 STOP 正在从 Python 层下沉到原生层**:`c_stop_hook` 把"中止 NPU 任务"变成 TFT 接收线程里的 C 函数指针调用，绕开 GIL。配套的框架改动在 MindSpeed-LLM !5293(MR 正文引用，本 task 未扫该仓)。结合 12-02、12-03 两期 TFT/taskd 的返回码和幂等修复，昇腾的训练容错链路正处在**大规模实测暴露问题、逐个补洞**的阶段(MR 里出现 512 rank 现场、双机 16 rank 复测待做)。证据只覆盖 mindio 仓内的 diff;NPU 真机验证在 MR 里标为 SKIPPED,框架侧怎么拿到 abort 函数地址也未见。
- **对我们产品的启示**:
  - 训练容错如果靠 Python 回调做设备中止，会在训练线程阻塞于设备同步时失效。这一点同样适用于 NV 栈(NCCL abort 与 GIL 的关系)。评估第三方断点续训方案时，应把"STOP 是否需要 GIL"列为检查项。
  - rdma-dp 这次的往复(12-04 判据变宽、12-06 纠正)说明，**DPU/UB 故障码的语义还不稳定**。如果我们要消费昇腾的 21000022/21000023 做自动处置，应先锁定对应的脚本版本。证据只覆盖脚本 diff,Go 侧如何消费这两个码未见。

## 盲区核对(每期必做)
- **mind-cluster PATHPREFIX vs `contents/component` 差集**:19 个目录与清单**完全一致，差集为空**。
- **不带 PATHPREFIX 的全量 compare**:14 个文件全部在 `component/` 下(mindio 13 个,k8s-rdma-shared-dev-plugin 1 个),**本期没有 `component/` 之外的顶层目录改动**。
- **POC 分支 HEAD**:`poc_master_superpod-defrag` 仍是 `f393144d`,`poc_master_volcano-refactor` 仍是 `8c044036`,均未移动。其余停滞的 feature 分支(a5_slownode_netfault / slownode / fault-diag-online / dp-manV2.1 / branch_pre / resource_migration_poc)HEAD 日期也都没有变化。
- **空壳仓实查**:`openFuyao/compute-fusion` 的 `commits?per_page=3` 仍只有 `f436b509 Initial commit`(2026-10-23),继续不纳入扫描。
- **openFuyao 组织全量仓名核对**:上期(12-05)刚做过，本期跳过。

## 本期无实质改动(折叠)
<details><summary>11 个 repo EMPTY(无新提交)</summary>

- npu-operator(c1713a9d,tag v26.9.0)
- npu-container-toolkit(c720a3b8,tag v26.9.0)
- npu-driver-installer(bd1b2a9e,tag v26.9.0)
- vNPU(4bfe84fd,tag v26.9.0)
- npu-node-provision(717ef777,tag v26.6.0)
- npu-dra-plugin(4f20ad9b,tag v26.9.0)
- npu-feature-discovery(4ba6e58e,tag v26.9.0)
- volcano-ext(0f265f98,tag v1.9.0)
- ub-network-device-plugin(9cc5dbdd,tag v26.9.0)
- ub-network-bandwidth-operator(d4ee1a47)
- equivalent-compute-unit(25666bcf)
</details>

## 扫描锚点(机器可读，勿手改——下次跑据此定 base)
<!-- ANCHOR repo=npu-operator sha=c1713a9d7bd3554519384af7b982cd3cdf920e86 tag=v26.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-06 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-06 -->
<!-- ANCHOR repo=mind-cluster sha=dc6a008340468df90f434c8e07fc78f74b3c8ded tag=v26.3.0-beta.2 scanned=2026-12-06 -->
