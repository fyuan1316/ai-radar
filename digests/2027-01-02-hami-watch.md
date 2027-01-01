# HAMi diff 雷达 2027-01-02

## 摘要

- HAMi 调度器把 Bind 阶段的节点锁等待从 PodGroup 成员扩展到所有 Pod，并增加缓存锁状态轮询与最长等待控制，降低并发设备分配时的锁竞争失败。
- Bind 失败路径现在清理 reservation、DeviceBindPhase 与 BindTime 注解，且通过 Pod 更新事件回收失败预留，避免软切分设备长期被占用。
- HAMi-core、Volcano vGPU device plugin、Ascend device plugin、HAMi-WebUI 本期无实质改动。

## 当日重要改变

无命中 API/CRD、弃用/移除、架构提案、版本跨档或新增独立 package 的信号。

## Project-HAMi/HAMi: a7fbd6d6 -> 20a87fae

- 比较: https://github.com/Project-HAMi/HAMi/compare/a7fbd6d6f93dc836c26b7ee1bf70d1977e63b53f...20a87fae58301e04afe49a966ff3fcf0ddf5910f | 最新 Release: v2.11.1
- 相关提交: https://github.com/Project-HAMi/HAMi/commit/a9e92132738c80fbf876b423e40d52fe1700d54c 、 https://github.com/Project-HAMi/HAMi/commit/20a87fae58301e04afe49a966ff3fcf0ddf5910f

### AI 总结重点(源码 diff 为据)

- `Scheduler.acquireNodeLocks` 不再仅对 PodGroup 成员启用重试。发生节点锁竞争时，它在 `NodeLockRetryTimeout` 截止时间内每 100ms 检查停止信号与缓存节点锁注解，并每 5 秒重新尝试 live lock，因此普通 Pod 也能等待占用者释放，而非立即失败。

  <details><summary>代码依据 pkg/scheduler/scheduler.go</summary>

  ```diff
  -	if !util.IsPodGroupMember(pod) || config.NodeLockRetryTimeout <= 0 {
  +	if config.NodeLockRetryTimeout <= 0 {
  		return s.lockAllDevices(node, pod)
  	}
  ...
  -		if time.Now().After(deadline) {
  -			return fmt.Errorf("timed out after %v waiting for node %s to be unlocked: %w",
  -				config.NodeLockRetryTimeout, node.Name, nodelockutil.ErrNodeLockContention)
  -		}
  -		select {
  -		case <-s.stopCh:
  -			return fmt.Errorf("scheduler shutting down while waiting for node lock: %w", nodelockutil.ErrNodeLockContention)
  -		case <-time.After(100 * time.Millisecond):
  +		// A look at the cached node costs no API call. Try the live lock every 5s
  +		// anyway: the cache can be late, or the holder gone.
  +		for retry := time.Now().Add(5 * time.Second); ; {
  +			if time.Now().After(deadline) {
  +				return fmt.Errorf("timed out after %v waiting for node %s to be unlocked: %w",
  +					config.NodeLockRetryTimeout, node.Name, nodelockutil.ErrNodeLockContention)
  +			}
  +			select {
  +			case <-s.stopCh:
  +				return fmt.Errorf("scheduler shutting down while waiting for node lock: %w", nodelockutil.ErrNodeLockContention)
  +			case <-time.After(100 * time.Millisecond):
  +			}
  +			cached, err := s.nodeLister.Get(node.Name)
  +			if err != nil || cached.Annotations[nodelockutil.NodeLockKey] == "" || time.Now().After(retry) {
  +				break
  +			}
  		}
  ```
  </details>

- `Scheduler.onUpdatePod` 在 Pod 已有分配注解、随后因 Bind 失败回到未分配节点状态时，按 reservation key 校验后删除 Pod allocation 并重算 topology gang lease。`releasedAllocationPatch` 同步移除 `SuperpodAdmittedTotal`、`DeviceBindPhase` 和 `BindTime`，使失败预留能完整回收。

  <details><summary>代码依据 pkg/scheduler/scheduler.go 与 pkg/scheduler/reservation_release.go</summary>

  ```diff
  @@ func (s *Scheduler) onUpdatePod(oldObj, newObj any)
  	if !ok {
  +		// Another replica released this reservation after a failed Bind.
  +		if oldPod != nil && oldPod.Annotations[util.AssignedNodeAnnotations] != "" && newPod.Spec.NodeName == "" {
  +			s.allocLock.Lock()
  +			defer s.allocLock.Unlock()
  +			if pi, held := s.podManager.GetPod(newPod); held && reservationKey(pi.Pod) == reservationKey(oldPod) {
  +				s.reconcileTopologyGangLease(s.removePodAllocationLocked(newPod))
  +			}
  +		}
  		return
  	}
  @@ func releasedAllocationPatch(pod *corev1.Pod)
  -	if _, ok := pod.Annotations[util.SuperpodAdmittedTotalAnnotation]; ok {
  -		ops = append(ops, operation{Op: "remove", Path: annotation(util.SuperpodAdmittedTotalAnnotation)})
  +	for _, key := range []string{util.SuperpodAdmittedTotalAnnotation, util.DeviceBindPhase, util.BindTimeAnnotations} {
  +		if _, ok := pod.Annotations[key]; ok {
  +			ops = append(ops, operation{Op: "remove", Path: annotation(key)})
  +		}
  	}
  ```
  </details>

### 后续发展方向 [AI]

- 证据显示 HAMi 正把软切分设备分配的并发控制从 PodGroup 特例扩展为通用 Bind 锁协议，并强化失败回滚。证据只覆盖调度器锁与 reservation hunk，未见 device-plugin 或 HAMi-core 隔离算法变化。

## 本期无实质改动(折叠)

- Project-HAMi/HAMi-core: 9066f6ea -> 9066f6ea
- Project-HAMi/volcano-vgpu-device-plugin: 76d3086a -> 76d3086a
- Project-HAMi/ascend-device-plugin: ca5f93a5 -> ca5f93a5
- Project-HAMi/HAMi-WebUI: ff435dcc -> ff435dcc

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=Project-HAMi/HAMi sha=20a87fae58301e04afe49a966ff3fcf0ddf5910f branch=master release=v2.11.1 scanned=2027-01-02 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=9066f6eab95fa1c29590dc9619cf171f5629e3c7 branch=main release=— scanned=2027-01-02 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=76d3086aea043481279493e12bd81f96a23403eb branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2027-01-02 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=ca5f93a5eda9992c89a8ea36d127e6cd151f77cf branch=main release=ascend-device-plugin-0.2.2 scanned=2027-01-02 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=ff435dccecaeb302f4a9994ffe1acded05a4d553 branch=main release=v2.0.0 scanned=2027-01-02 -->
