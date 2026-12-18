## 简介

节点组（nodegroup）是具有相同指定标签的一组节点。可以在不同队列和节点组之间设置亲和性与反亲和性。

场景一，不同部门（如 nlp 和 recommend）使用不同节点组（nodegroup1 和 nodegroup2）。nlp 队列优先使用 nodegroup1，资源不足时也可以使用 nodegroup2。recommend 队列只能使用 nodegroup2。

![](images/node-group-case-1.png)

场景二，recommend 队列可以使用私有云或公有云节点，tts 队列只能使用私有云节点。因为 tts 的任务运行时间长，难以及时释放公有云节点来节省费用。

![](images/node-group-case-2.png)

## 解决方案

1. 首先，给同组节点添加 `volcano.sh/nodegroup-name` 标签。
2. 其次，为表达队列与节点组之间的亲和性和反亲和性，在 Queue 中增加 `queue.spec.affinity` 字段。
   ```yaml
   apiVersion: scheduling.volcano.sh/v1beta1
   kind: Queue
   metadata:
     name: default
     spec:
       reclaimable: true
       weight: 1
       affinity:            # added field
         nodeGroupAffinity:
           requiredDuringSchedulingIgnoredDuringExecution:
           - groupname1
           - gropuname2
           preferredDuringSchedulingIgnoredDuringExecution:
           - groupname1
         nodeGroupAntiAffinity:
           requiredDuringSchedulingIgnoredDuringExecution:
           - groupname3
           - gropuname4
           preferredDuringSchedulingIgnoredDuringExecution:
           - groupname3
   ```

亲和性配置
1. affinity.nodeGroupAffinity.requiredDuringSchedulingIgnoredDuringExecution 是硬约束。例如 `nlp = nodegroup1,nodegroup2` 表示 nlp 队列中的任务只能在 nodegroup1 或 nodegroup2 中运行。
2. affinity.nodeGroupAffinity.preferredDuringSchedulingIgnoredDuringExecution 是软约束。例如 `nlp = nodegroup1` 表示 nlp 队列中的任务优先在 nodegroup1 上运行，资源不足时可以使用其他节点组。结合前两条规则，nlp 优先使用 nodegroup1，资源不足时还可以使用 nodegroup2。
3. affinity.nodeGroupAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution 是硬约束。例如 `nlp = nodegroup1` 表示 nlp 队列中的任务可以在除 nodegroup1 以外的任意节点组中运行。
4. affinity.nodeGroupAntiAffinity.preferredDuringSchedulingIgnoredDuringExecution 是软约束。例如 `nlp = nodegroup1` 表示 nlp 队列中的任务优先在其他节点组上运行。其他节点组资源不足时，也可使用 nodegroup1。

还需要启用 nodegroup 插件。

```yaml
actions: "reclaim, allocate, backfill, preempt"
tiers:
- plugins:
  - name: priority
  - name: gang
  - name: conformance
- plugins:
  - name: drf
  - name: predicates
  - name: proportion
  - name: nodegroup
    enablePredicate: true
    enableNodeOrder: true
```

风险在于队列配置的资源与关联节点组的实际资源可能相差过大。例如 queue.capability.memory = 1024G，但关联节点组总内存只有 512G。这会导致任务通过队列的资源检查，却找不到合适的节点。

## 实现方式

通过 PredicateFn 实现硬约束，通过 NodeOrderFn 实现软约束。

预选流程图

![](images/nodegroup_plugin-predict-1.png)

打分流程图

![](images/nodegroup_plugin-score-1.png)
