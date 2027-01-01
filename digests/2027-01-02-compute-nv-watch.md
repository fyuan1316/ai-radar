# NVIDIA 算力栈 diff 雷达 2027-01-02

## 摘要

- 9 个 NVIDIA 算力栈仓库中，8 个本期无实质代码变化。
- KAI-Scheduler 修复 reconcile 失败时错误写入 Ready=True 的问题，并对缺失 Config 的安装阶段保留重试而不写入失败状态。

## 当日重要改变

无命中预设重要改变信号（本期唯一实质提交为控制器状态修复，未命中 API/CRD、架构提案或版本跨档路径）。

## kai-scheduler/KAI-Scheduler: 5bd7698f -> 3a68e6b0

- 比较 5bd7698fd655edc138ba7ff7aaeac750b8332d24..3a68e6b08ea080a0a6a4d95c4c94e163f31a1c97，ahead=1；最新 Release v0.18.13。提交 [fix(operator): failed reconcile still sets Ready=True and "Reconciliation completed successfully" (#2857)](https://github.com/kai-scheduler/KAI-Scheduler/commit/3a68e6b08ea080a0a6a4d95c4c94e163f31a1c97)

### AI 总结重点（源码 diff 为据）

- `StatusReconciler.ReconcileStatus` 新增 `reconcileErr` 参数。发生错误时转入 `reconcileFailedStatus`，一次性把 Deployed、Available、Ready、Reconciling 都写成失败状态并使用错误信息，避免沿成功路径留下 Ready=True。失败状态使用 `reconcile_failed`，Ready 使用 `NotReady`。[源码提交](https://github.com/kai-scheduler/KAI-Scheduler/commit/3a68e6b08ea080a0a6a4d95c4c94e163f31a1c97)

<details><summary>代码依据 pkg/operator/controller/status_reconciler/status_reconciler.go</summary>

```diff
+const reconcileFailedReason = "reconcile_failed"
+
-func (r *StatusReconciler) ReconcileStatus(ctx context.Context, object objectWithConditions) error {
+func (r *StatusReconciler) ReconcileStatus(ctx context.Context, object objectWithConditions, reconcileErr error) error {
+    if reconcileErr != nil {
+        return r.reconcileFailedStatus(ctx, object, reconcileErr)
+    }
@@
+func (r *StatusReconciler) reconcileFailedStatus(ctx context.Context, object objectWithConditions, reconcileErr error) error {
+    ...
+    return r.reconcileConditions(ctx, object, []metav1.Condition{
+        {Type: string(kaiv1.ConditionTypeDeployed), Status: metav1.ConditionFalse, Reason: reconcileFailedReason, Message: msg},
+        {Type: string(kaiv1.ConditionTypeAvailable), Status: metav1.ConditionFalse, Reason: reconcileFailedReason, Message: msg},
+        {Type: string(kaiv1.ConditionTypeReady), Status: metav1.ConditionFalse, Reason: string(kaiv1.NotReady), Message: msg},
+        {Type: string(kaiv1.ConditionTypeReconciling), Status: metav1.ConditionFalse, Reason: reconcileFailedReason, Message: msg},
+    })
+}
```

- `SchedulingShardReconciler` 在读取单例 Config 返回 NotFound 时设置 `skipFailedStatus`，仍返回错误触发 requeue，但跳过 Ready=False 的失败状态写入。注释明确这是为了避免 Helm `--wait` 因 post-install hook 尚未创建 Config 而被 kstatus 判为 InProgress 并死锁。[源码提交](https://github.com/kai-scheduler/KAI-Scheduler/commit/3a68e6b08ea080a0a6a4d95c4c94e163f31a1c97)

<details><summary>代码依据 pkg/operator/controller/schedulingshard_controller.go</summary>

```diff
+skipFailedStatus := false
 defer func() {
+    statusErr := err
+    if skipFailedStatus {
+        statusErr = nil
+    }
     reconcileStatusErr := statusReconciler.ReconcileStatus(..., statusErr)
@@
-    if err := r.Get(ctx, client.ObjectKey{Name: known_types.SingletonInstanceName}, kaiConfig); err != nil {
+    if getErr := r.Get(ctx, client.ObjectKey{Name: known_types.SingletonInstanceName}, kaiConfig); getErr != nil {
+        if apierrors.IsNotFound(getErr) {
+            skipFailedStatus = true
+        }
+        return ctrl.Result{}, getErr
     }
```

### 后续发展方向 [AI]

- KAI 的 operator 状态机正把 reconcile 错误传播到 Conditions，并针对安装时序保留 NotFound 重试语义。证据仅覆盖本次 `status_reconciler.go` 与 `schedulingshard_controller.go` hunk，未见调度算法或 GPU 资源模型变化。

## 本期无实质改动（折叠）

- NVIDIA/gpu-operator
- NVIDIA/nvidia-container-toolkit
- NVIDIA/gpu-driver-container
- NVIDIA/k8s-device-plugin
- kubernetes-sigs/dra-driver-nvidia-gpu
- NVIDIA/dcgm-exporter
- NVIDIA/DCGM
- NVIDIA/mig-parted

## 扫描锚点（机器可读，勿手改——下次跑据此定 base）

<!-- ANCHOR repo=NVIDIA/gpu-operator sha=e54aec53e2fce0e8958866ec5e282b8e6ded45b5 branch=main release=v26.7.3 scanned=2027-01-02 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=ff29e97a55e63ee3a8ac2775ef43ad0e7147f90b branch=main release=v1.20.3 scanned=2027-01-02 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2027-01-02 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c1969123a5d3b48578b2f624871eed5b0a2273a3 branch=main release=v0.20.2 scanned=2027-01-02 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=a624b6ac73a97dfb4a2fc9fab2b5aa19967f3b7e branch=main release=v0.5.1 scanned=2027-01-02 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2027-01-02 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54 branch=master release=— scanned=2027-01-02 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=c4993058a795437d109fe7b0c50df7e423ab7eae branch=main release=v0.15.2 scanned=2027-01-02 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=3a68e6b08ea080a0a6a4d95c4c94e163f31a1c97 branch=main release=v0.18.13 scanned=2027-01-02 -->
