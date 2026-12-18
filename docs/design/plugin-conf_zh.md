<a id="dynamic-plugins-configuration"></a>

# 动态插件配置

<a id="table-of-contents"></a>

## 目录

   * [动态插件配置](#dynamic-plugins-configuration)
      * [目录](#table-of-contents)
      * [设计动机](#motivation)
      * [功能详解](#function-detail)
      * [功能交互](#feature-interaction)
         * [ConfigMap](#configmap)
      * [参考资料](#reference)

目录由 [gh-md-toc](https://github.com/ekalinin/github-markdown-toc) 生成

<a id="motivation"></a>

## 设计动机

`kube-batch` 中已有多个插件和调度动作，而用户可能只希望启用其中一部分。本文介绍动态插件配置，让用户可以按照自己的业务场景，随时调整 `kube-batch`
的配置。

<a id="function-detail"></a>

## 功能详解

动态插件配置将采用以下 YAML 格式。

```yaml
actions: "list_of_action_in_order"
tiers:
- plugins:
  - name: "plugin_1"
    disableJobOrder: true
  - name: "plugin_2"
- plugins:
  - name: "plugin_3"
    disableJobOrder: true
```

`actions` 列出调度动作，由 `kube-batch` 按顺序执行，各项
用逗号分隔。请参见[教程](https://github.com/kubernetes-sigs/kube-batch/issues/434)，
了解 `kube-batch` 支持的动作列表。系统将严格按配置顺序执行各动作，即使该顺序
并不合理，`kube-batch` 也不会强制调整。

`tiers` 列出各动作（例如 `allocate`）使用的插件。它通过
`plugins` 将插件分为多个层级。若已满足高优先级层的插件要求，动作就不再
检查较低优先级层的插件。在每一层，只有满足该层列出的全部插件要求才视为通过，
插件列表由 `plugins.names` 指定。

`options` 定义每个插件的具体行为，例如是否启用抢占。未显式指定时，
默认值为 `true`。当前支持 `preemptable`、`jobOrder` 和 `taskOrder`。

以下面的配置为例。

1. 调度动作 `"reclaim, allocate, backfill, preempt"` 由 `kube-batch` 按顺序执行。
1. `"priority"` 的优先级高于 `"gang, drf, predicates, proportion"`。高优先级作业
可以抢占其他作业，即使按 `"drf"` 的计算，它已经分得足够的资源。
1. `"tiers.plugins.drf.disableTaskOrder"` 设为 `true`，因此 `drf` 不会影响任务排序阶段或相关动作。

```yaml
actions: "reclaim, allocate, backfill, preempt"
tiers:
- plugins:
  - name: "priority"
  - name: "gang"
- plugins:
  - name: "drf"
    disableTaskOrder: true
  - name: "predicates"
  - name: "proportion"
```

<a id="feature-interaction"></a>

## 功能交互

### ConfigMap

`kube-batch` 根据命令行参数 `--scheduler-conf` 读取插件配置。部署时可以
使用 `ConfigMap` 将配置作为卷提供给 `kube-batch` 的 Pod。

<a id="reference"></a>

## 参考资料

* [支持按作业优先级抢占](https://github.com/kubernetes-sigs/kube-batch/issues/261)
* [支持多层插件配置](https://github.com/kubernetes-sigs/kube-batch/issues/484)
