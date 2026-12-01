# 昇腾算力栈 diff 雷达 2026-12-02

## 摘要
- **clusterops-agent(LLM 运维 Agent 的查询工具层)修了一个"幽灵节点"问题**:全集群查询(`node=null`)以前把 ConfigMap 里出现过的节点 key 都当作存在,**节点删了以后,残留 CM 里的故障/隔离记录还会照常返回**。现在新增 `visible_node_names()`,以当前 Node 列表为准过滤。Node 列表读不全时**宁可不返回任何节点数据**(结果标 `partial`、`isolated` 计数给 `null`,不给 0),也不退回到陈旧 CM。同期把 `TARGET_NOT_FOUND` 的报错文案从中文改成英文,并把多个缺失节点合并成一条 issue。**按旧中文文案做字符串匹配的调用方会失配。**
- **openFuyao 侧:`equivalent-compute-unit`(ECU,算力等效单元)11-26 就已出代码,但本 task 11-28/11-29 两期仍记为"空壳仓"**。按 task 的"出代码即纳管"规则,本期补进数据源表并建基线(`25666bcf`),从下期起跟踪增量。ECU 是按 SLO 反推推理资源形态的 operator,v1.0 内容已在 2026-11-30 openfuyao-weekly 里从新闻视角覆盖。npu-operator 修了 `make docker-build`(Dockerfile 早已移到 `build/`,Makefile 还在找根目录,导致构建失败)。其余 9 仓零提交。
- **盲区核对:本期 PATHPREFIX 挡掉了 6 个文件,全部在顶层 `tests/st/`**(ascend-faultdiag 的 CI 预冒烟用例)。这是继 11-28 `helm-deploy-tool` 之后第二次在 `component/` 之外漏文件。这次只是测试脚手架,不影响研判;`tests/` 不补进 PATHPREFIX,靠每期的全量 compare 兜底。

## 当日重要改变
- **mind-cluster / ascend-clusterops-agent [行为变更,非清单信号]** 全集群范围的语义从"CM 里出现过的节点"改为"当前 Node 列表里的节点"。`faulty_device`、`isolated_device`、`cluster_resource` 三个查询工具都受影响:Node 列表不可读时直接返回空数据 + `complete=False`。证据见下节 `node_targets.py` / `isolated_device.py` / `faulty_device.py` 的 hunk。提交:https://gitcode.com/Ascend/mind-cluster/commit/6417fbcd32fa93f2a4de10499d19ec52d99824f5
- **mind-cluster / ascend-clusterops-agent [对外契约变更,非清单信号]** `TARGET_NOT_FOUND` 的 message 改为英文:全部缺失时是 `all requested nodes were not found: node a,b not found`,部分缺失时由"每个缺失节点一条 issue"改为"合并成一条 `node a,b not found`"。`errors[]` 的条数和文案都变了,`docs/zh/scheduling/06_api/21_clusterops_agent_tools.md` 已同步。提交:https://gitcode.com/Ascend/mind-cluster/commit/fb2f209d77ac219ea88c59335ae3c540f981f80a
- **openFuyao / equivalent-compute-unit [新能力·纳管]** 新仓首次进入本 task 的扫描范围(BASELINE,本期不读 diff)。顶层已有 `api / charts / cmd / config / internal`,是完整的 kubebuilder operator 形态。提交:https://gitcode.com/openFuyao/equivalent-compute-unit/commit/25666bcf1e221fb9449b031c5956a1976a8214f9
- 以下信号本期均未命中:`[弃用/移除]`、`[API/CRD变更]`、`[架构方向]`、`[版本跨档]`。没有改动落在 `apis/`、`config/crd`、`*_types.go`、`docs/proposals`。mind-cluster tag 仍是 `v26.3.0-beta.2`,openFuyao 各仓 tag 也都没变。

## mind-cluster: 5ccc3a23 -> 5dca6bac
- 比较:https://gitcode.com/Ascend/mind-cluster/compare/5ccc3a236b12688207a0b656ae9ec256b0692424...5dca6bac7af4d1bbc86d6c213c63e7cb1ff68866 | tag: v26.3.0-beta.2 | commits=14 | truncated=false
- 14 条提交里 7 条是 merge,7 条是实质提交。实质提交中:clusterops-agent 2 条修复;faultdiag 预冒烟 2 条(只改 `tests/st/`,在 PATHPREFIX 之外);mindio 1 条;另有 2 条纯文档(faultdiag 文档、npu-exporter 的 Grafana 最佳实践)。

### AI 总结重点(源码 diff 为据)

- **新增 `visible_node_names(gateway)`,把 Node API 定为全集群查询的"权威节点全集"。** 它调用 `gateway.list_nodes(None)`,只有 `ok && listing_complete` 时才返回名字集合,否则返回 `None`。`None` 的含义是"无法判定",与"空集"区分开:空集群照常返回空结果;列表读不全则由调用方扣下数据。模块 docstring 的表述也从"跳过校验,按原覆盖规则降级"改成了"`node_scope_known=False`,调用方扣下节点数据,不信任陈旧 CM key"。

  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/datasources/node_targets.py</summary>

  ```diff
  -completely, existence cannot be asserted, so the check is skipped and the normal
  -source-coverage behaviour applies.
  +completely, existence cannot be asserted: ``node_scope_known`` is set to ``False`` so the
  +caller withholds node data instead of trusting stale ConfigMap node keys.
  @@
  +def visible_node_names(gateway) -> Optional[Set[str]]:
  +    """Return the Node names visible to agent-core, or None when they cannot be listed.
  +
  +    Full-cluster node queries must treat this set as the authoritative node universe:
  +    a node key read from a ConfigMap is not enough to prove that the node still exists.
  +    """
  +    result = gateway.list_nodes(None)
  +    if not result.ok or not result.listing_complete:
  +        return None
  +    names = {(item.get("metadata") or {}).get("name") or "" for item in result.items}
  +    names.discard("")
  +    return names
  ```
  </details>

- **显式指定节点时(`node=[...]`),Node 列表读不全的处理从"跳过校验、照常查"改为"打标后整体扣下数据"。** `validate_target_nodes()` 先置 `ctx.node_scope_known = True`,列表不可读时改成 `False`(`QueryContext.__init__` 新增该字段,默认 `True`)。`faulty_device()` 和 `isolated_device()` 在 `validate_target_nodes` 之后都新加了短路:`node_scope_known` 为假时直接返回空 `FaultData()` / `IsolationData()`,并带 `complete=False`。注释原文是 "Cannot determine is not not found",也就是把"判定不了"和"不存在"分成两种语义处理。

  <details><summary>代码依据 node_targets.py + tools/faulty_device.py + tools/isolated_device.py + datasources/query_context.py</summary>

  ```diff
       requested = ctx.requested_nodes
       if not requested:
           return []
  +    ctx.node_scope_known = True
       result = get_gateway(ctx).list_nodes(None)
       if not result.ok or not result.listing_complete:
  +        # "Cannot determine" is not "not found": a node-scoped handler must not fall back
  +        # to stale ConfigMap node keys when existence cannot be asserted.
  +        ctx.node_scope_known = False
  ```
  ```diff
   def faulty_device(request: FaultQuery, ctx: QueryContext) -> FaultQueryResult:
       ...
       missing = validate_target_nodes(ctx)
  +    if not ctx.node_scope_known:
  +        return build_result(FaultQueryResult, TOOL, ctx, FaultData(), core_ok=True, complete=False)
  ```
  ```diff
  +        # False when Node existence could not be checked; node-scoped tools then withhold
  +        # node data instead of trusting stale ConfigMap node keys.
  +        self.node_scope_known = True
  ```
  </details>

- **全集群查询(`node=None`)的过滤基准从"CM 里出现的所有节点"改为"当前 Node 集合",这是本期真正修 BUG 的地方。**
  - **故障查询**:`collect_faults()` 原来 `nodes_set = None`,即不过滤,CM 里有什么就返回什么。现在改为 `visible_node_names()`;Node 列表不可读时用空集 `set()`,整体不返回节点数据。
  - **隔离查询**:`collect_isolation()` 同样改造,传给 `parse_manual_isolation()` 的范围从 `ctx.requested_nodes`(全集群时为 None)改为 `scope_nodes = sorted(visible)`。`IsolationCollection` 新增 `scope_known` 字段,`complete` 的条件追加 `and scope_known`。
  - **资源统计**:`cluster_resource` 的 `isolation_known` 也要求 `isolation.scope_known`。因此 Node 范围不明时,`isolated` 计数给 `null`,不再给出看似确定的 `0`。docstring 原文是 "Counts must then be published as unknown (null), not as a confirmed zero"。

  <details><summary>代码依据 tools/faulty_device.py + tools/isolated_device.py + tools/cluster_resource.py</summary>

  ```diff
       nodes = ctx.requested_nodes
  -    nodes_set = set(nodes) if nodes is not None else None
       gateway = get_gateway(ctx)
  +    if nodes is not None:
  +        nodes_set = set(nodes)
  +    else:
  +        # Full-cluster scope is the current Node set, not the union of CM node keys:
  +        # an unavailable Node list cannot prove any node exists, so withhold all nodes.
  +        visible = visible_node_names(gateway)
  +        nodes_set = visible if visible is not None else set()
  ```
  ```diff
  +    scope_nodes = ctx.requested_nodes
  +    scope_known = True
  +    if scope_nodes is None:
  +        visible = visible_node_names(gateway)
  +        if visible is None:
  +            scope_nodes = []
  +            scope_known = False
  +        else:
  +            scope_nodes = sorted(visible)
  @@
  -        per_node, broken = parse_manual_isolation(data, ctx.requested_nodes, result.source_id, issues, data_key=name)
  +        per_node, broken = parse_manual_isolation(data, scope_nodes, result.source_id, issues, data_key=name)
  @@
  -    return IsolationCollection(nodes=per_node, cm_ok=cm_ok, broken=broken, complete=cm_ok and not broken)
  +    return IsolationCollection(
  +        ...
  +        complete=cm_ok and not broken and scope_known,
  +        scope_known=scope_known,
  +    )
  ```
  ```diff
  -        isolation_known = isolation.cm_ok and node not in isolation.broken
  +        isolation_known = isolation.cm_ok and isolation.scope_known and node not in isolation.broken
  ```
  </details>

- **单测覆盖面**:`test_query_tools.py` 新增 323 行,新用例名逐一对应上面的语义。BUG 场景本身由 `test_full_cluster_hides_stale_node_from_every_faulty_device_source` 和 `test_full_cluster_hides_stale_node_from_isolated_device` 覆盖;`test_full_cluster_with_unreadable_node_list_withholds_node_data` 钉住降级策略;`test_full_cluster_with_empty_node_list_has_no_nodes` 钉住"空集合 ≠ 不可读"的区分;`test_resource_stats_partial_node_list_nulls_fault_and_isolated` 钉住 null 计数;`test_cluster_resource_uses_exact_node_get_when_list_unavailable` 说明 `cluster_resource` 在列表不可读时,会退而按节点名逐个 GET。最后这条的实现不在本期 patch 里(只改了 `cluster_resource.py` docstring 和 `isolation_known` 一行),应是既有逻辑,本期只补了用例。(依据:用例名,来自 patch 的 `+def test_…` 行。)

- **`TARGET_NOT_FOUND` 文案和 issue 粒度变更(另一条提交)。** 常量 `ALL_NODES_MISSING` 由 `"所有节点都找不到"` 改为 `"all requested nodes were not found"`,抛出 `QueryFailure` 时还会拼上缺失节点名。`_missing_issue(name)`(每节点一条)被删除,改为 `_missing_nodes_message(missing)`,所有缺失节点合并成**一条** `QueryIssue`。`test_query_api.py` 的断言也同步改了。

  <details><summary>代码依据 node_targets.py + tests/test_query_api.py</summary>

  ```diff
  -ALL_NODES_MISSING = "所有节点都找不到"
  +ALL_NODES_MISSING = "all requested nodes were not found"
  -def _missing_issue(name: str) -> QueryIssue:
  -    return QueryIssue(code="TARGET_NOT_FOUND", path="node", message=f"节点 {name} 不存在")
  +def _missing_nodes_message(names: List[str]) -> str:
  +    return f"node {','.join(names)} not found"
  @@
  -        raise QueryFailure("TARGET_NOT_FOUND", ALL_NODES_MISSING, http_status=404, path="node")
  +        detail = _missing_nodes_message(missing)
  +        raise QueryFailure("TARGET_NOT_FOUND", f"{ALL_NODES_MISSING}: {detail}", http_status=404, path="node")
  -    return [_missing_issue(name) for name in missing]
  +    return [QueryIssue(code="TARGET_NOT_FOUND", path="node", message=_missing_nodes_message(missing))]
  ```
  ```diff
  -    assert issue["message"] == "所有节点都找不到"
  +    assert issue["message"] == "all requested nodes were not found: node worker-z not found"
  -            "message": "节点 worker-z 不存在",
  +            "message": "node worker-z not found",
  ```
  </details>

- **mindio TFT:`tft_destroy_controller()` 的返回值从 `None` 改为底层 `ttp_c2python_api.destroy_controller()` 的返回码**(文档写 0 = 成功、1 = 失败)。文档原来写"出错时会打印 ERROR 日志并**抛出异常**",实际代码从来不抛异常,只打日志;这次文档和代码对齐了。函数仍由 `atexit.register` 注册,所以进程退出时的行为不变。其余是 pylint 清理(去掉无占位符的 f-string、补 `# pylint: disable=broad-exception-raised`)。

  <details><summary>代码依据 component/mindio/tft/src/python/controller_ttp/ttp_controller.py + doc/api/tft_destroy_controller.md</summary>

  ```diff
       ret = ttp_c2python_api.destroy_controller()
       if ret != RET_OK:
           ttp_logger.LOGGER.error("destroy controller failed, error num:%s", ret)
  +    return ret
  ```
  ```diff
  -无返回值。出错时会打印ERROR日志并抛出异常。
  +- 0：调用成功
  +- 1：调用失败
  +
  +调用失败时会打印ERROR日志。
  ```
  </details>

- **ascend-faultdiag `__init__.py` 只是格式调整**:`__all__` 改为一行一个,导出的 5 个符号不变,修改记录追加了 2026-11-27。没有功能变化。同期 faultdiag 安装/卸载文档补了 `ASCEND_FD_HOME_PATH` 残留文件的清理说明(在 `docs/`,不在 PATHPREFIX 内,来自全量 compare)。

- **npu-exporter 新增 Grafana 接入文档(`docs/zh/.../04_working_with_grafana.md` +180 行,README 加了入口链接)。** 内容是 Prometheus/InfluxDB 数据源配置,加上**手工**新建 Dashboard/Panel 的操作步骤(Stat/Table/Time series 示例)。**没有附带可导入的 dashboard JSON**;全量 compare 32 个文件里只有 2 张 png 截图,没有 `.json`。

### 后续发展方向 [AI]
- **clusterops-agent 正在给 LLM 消费的查询结果补"可信度契约"。** 证据:本期在 `ok / partial / null 计数` 的基础上,又加了"范围不可判定 → 扣下数据"一层,并且反复强调"unknown 不是 confirmed zero"。上期之前这个目录集中在新增工具,本期转向结果语义的收紧。推断:该 Agent 的设计前提是 LLM 会把 `0` 当作"没有故障"并据此行动,所以宁可返回 null/partial。**对我们产品的启示**:如果我们也做面向 LLM 的集群运维工具(MCP tools 一类),"幽灵节点"和"null 与 0 的区分"是同一类坑。故障/隔离类 CM 由各节点 daemon 写入、节点删除时没人清理,**任何以 CM key 枚举节点的查询都会遇到**。我们自家基于 CM/annotation 汇总设备状态的接口也应以 Node API 为权威全集。证据边界:只看了 agent-core 查询侧,**没看到** ClusterD 侧是否会在节点删除时清理 CM(本期 `clusterd` 零改动),所以上游是否也在修无法判断。
- **报错文案改英文 + 合并 issue,说明这套工具 API 在朝对外稳定契约收敛。** 证据:API 文档 `21_clusterops_agent_tools.md` 同步改了 status 和错误码两张表。代价是这是一次**静默的契约变更**:没有版本号,也没有兼容期。集成方应按 `code` 而不是 `message` 判断。
- **faultdiag 开始按 PR 触发安装级黑盒冒烟。** 证据:`tests/st/lib/fd_deployer/fd_installer.py` 会在临时 venv 里装 PR 产物 wheel,`fd_changed()` 读 CI 的 `change.txt`,PR 涉及 `component/ascend-faultdiag` 时才跑。这说明 faultdiag 正从"源码工具"转向"按 wheel 交付的产品件",与 11-21 起该目录的高频改动一致。证据边界:只读了安装器和用例骨架,没逐个看 561 行组件用例的断言内容。
- **npu-exporter 的可视化仍停留在"文档教你手搭看板"。** 证据:Grafana 文档没有可导入的 JSON,也没有 chart 侧 dashboard ConfigMap(本期 `helm-deploy-tool/app/charts` 零改动)。对我们产品,**开箱即用的 NPU 监控看板(含上期新增的 UB `decoded_fail_block_num`)仍是可以做差异化的点**。

## npu-operator: ddcf0eb7 -> c1713a9d
- 比较:https://gitcode.com/openFuyao/npu-operator/compare/ddcf0eb7819df1c7c5dfe49270b1bb43754d87d0...c1713a9d7bd3554519384af7b982cd3cdf920e86 | tag: v26.9.0 | commits=4 | truncated=false
- 2 条实质提交:`!122` 修 Makefile,`!123` 改拼写。

### AI 总结重点(源码 diff 为据)
- **`make docker-build` / `make docker-buildx` 此前在仓库根目录直接跑会失败。** 两个 target 原本分别隐式和显式读取根目录 `Dockerfile`。回 HEAD 核对:根目录**没有** `Dockerfile`,`build/` 下只有一个 `Dockerfile`,即 Dockerfile 早已移走而 Makefile 没跟上。现在 `docker-build` 加了 `-f build/Dockerfile`,`docker-buildx` 生成 `Dockerfile.cross` 的 `sed` 源文件也改指 `build/Dockerfile`。只影响开发者本地构建,对发布镜像和运行时行为没有影响。提交:https://gitcode.com/openFuyao/npu-operator/commit/31784ed48a737f786c7c46fc3b552c8fe8d9604f

  <details><summary>代码依据 Makefile</summary>

  ```diff
   docker-build: ## Build docker image with the manager.
  -	$(CONTAINER_TOOL) build -t ${IMG} .
  +	$(CONTAINER_TOOL) build -t ${IMG} -f build/Dockerfile .
  @@
  -	sed -e '1 s/\(^FROM\)/FROM --platform=\$$\{BUILDPLATFORM\}/; t' -e ' 1,// s//FROM --platform=\$$\{BUILDPLATFORM\}/' Dockerfile > Dockerfile.cross
  +	sed -e '1 s/\(^FROM\)/FROM --platform=\$$\{BUILDPLATFORM\}/; t' -e ' 1,// s//FROM --platform=\$$\{BUILDPLATFORM\}/' build/Dockerfile > Dockerfile.cross
  ```
  </details>
- **`Chart.yaml` 的 description 和 `README-en.md` 的标题改拼写**(componentes → components,Image Builden → Image Build),chart `version`/`appVersion` 没动。

  <details><summary>代码依据 charts/npu-operator/Chart.yaml</summary>

  ```diff
  -description: NPU Operator uses the Operator Framework to automatically manage all software componentes required for configuring Ascend devices.
  +description: NPU Operator uses the Operator Framework to automatically manage all software components required for configuring Ascend devices.
  ```
  </details>

### 后续发展方向 [AI]
- v26.9.0 发版后,npu-operator 连续多期只有构建和文档修补,没有功能提交,仍处于发版后的静默期。证据只覆盖 master;GitCode compare 不看 feature 分支,本期也没有探测 npu-operator 的分支。

## equivalent-compute-unit: 首跑建基线
- 首跑:仅建立锚点 sha=25666bcf,从下次起跟踪增量 | tag: —(BASELINE,不写 diff 正文)
- 纳管原因:task 原把它列为"空壳仓待观察",但 `commits?per_page=3` 实查显示 11-23~11-26 已有提交,11-26 合入 `!1 feat: add ECU v1.0 framework & resource recommendation module`,顶层是 `api / build / charts / cmd / config / hack / internal / Makefile / PROJECT`。11-28、11-29 两期本 task 照抄了"仍只有 Initial commit",属于漏判;v1.0 首个功能 MR 的内容由 2026-11-30 openfuyao-weekly 从新闻视角覆盖。已改 `tasks/compute-ascend-watch.md`:加入数据源表和扫描循环,并要求空壳仓每期必须实查。仍待观察的空壳仓只剩 `compute-fusion`(本期实查仍只有 10-23 的 Initial commit)。

## 盲区核对(本期全跑)
1. **`component/` 目录差集**:`contents/component?ref=master` 返回 19 个目录,与 PATHPREFIX 中 19 个 component 项的差集双向为空。
2. **不带 PATHPREFIX 的全量 compare**:共 32 个文件,分布为 `docs/` 15(zh 14 + en 1)、`component/` 11、**`tests/st` 6**。PATHPREFIX 过滤出的 11 个信号文件正好等于 `component/` 的全部文件。**被挡掉的 6 个是 `tests/st/lib/fd_deployer/*`(2 个)和 `tests/st/testcases/ascend_faultdiag/*`(4 个)**,都是 faultdiag 预冒烟测试,已在上文研判中补读。`helm-deploy-tool / build / docker / pre-commit / .gitcode` 零改动。顶层目录清单与上期一致(`.devcontainer .gitcode .gitee build component docker docs helm-deploy-tool pre-commit tests`)。
3. **feature 分支**:分支总数仍为 24。逐个探测 `commit.id`:`poc_master_volcano-refactor` 仍在 `8c044036`(11-30 那次 master→poc 同步),`poc_master_superpod-defrag` 仍在 `f393144d`。`resource_migration_poc` / `a5_slownode_netfault` / `slownode` / `fault-diag-online` / `dp-manV2.1` / `branch_pre` 的 HEAD 日期分别为 2026-06-05 / 2025-12-01 / 2025-05-06 / 2025-03-25 / 2026-02-03 / 2026-01-04,与上期基线一致,**本期分支侧无动静**。
4. **openFuyao 组织清单**(按 task "每隔若干期"的要求,距上次 11-23 已过 9 天):3 页共 128 个仓。近期新建的仓里与 NPU/算力相关的只有 `equivalent-compute-unit`(已纳管)和 `compute-fusion`(仍是空壳)。其余新仓(`kata-containers`、`flux-sandbox`、`agent-sched-nex`、`CubeSandbox`、`SandboxSched` 等)属于沙箱/调度方向,不在本 task 边界内。

## 本期无实质改动(折叠)
<details><summary>展开(openFuyao 9 仓零新提交)</summary>

- npu-container-toolkit:无新提交(tag v26.9.0)
- npu-driver-installer:无新提交(tag v26.9.0)
- vNPU:无新提交(tag v26.9.0)
- npu-node-provision:无新提交(tag v26.6.0)
- npu-dra-plugin:无新提交(tag v26.9.0)
- npu-feature-discovery:无新提交(tag v26.9.0)
- volcano-ext:无新提交(tag v1.9.0)
- ub-network-device-plugin:无新提交(tag v26.9.0)
- ub-network-bandwidth-operator:无新提交(无 tag)
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=mind-cluster sha=5dca6bac7af4d1bbc86d6c213c63e7cb1ff68866 tag=v26.3.0-beta.2 scanned=2026-12-02 -->
<!-- ANCHOR repo=npu-operator sha=c1713a9d7bd3554519384af7b982cd3cdf920e86 tag=v26.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=vNPU sha=21a52631996530ae84da9ca97eb469d9cab436f3 tag=v26.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-02 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-02 -->
