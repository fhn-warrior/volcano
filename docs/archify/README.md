# Volcano 开发者架构图集

[浏览图集](index.html) · [整本 PDF](volcano.pdf) · [可编辑的 draw.io 源文件](volcano.drawio) · [调度器源码走读](../../codex/docs/volcano-architecture-notes.md)

图集以本仓库 `f54fa9cbeb4f` 的实现和 Helm 随附配置为准。用浏览器打开 [index.html](index.html) 可离线浏览，按函数名、相对路径或主题检索。点击图中的节点可跳转到本页的源码位置和函数签名。行号按该版本标注。

## 按问题阅读

- **首次读源码**　[组件协作](architecture.html) → [部署关系](deployment.html) → [代码入口](package.html)
- **跟踪一次调度**　[调用顺序](run-once.html) → [缓存快照](activity.html) → [提交判断](flowchart.html)
- **排查等待与失败**　[队列关闭](queue-state.html) → [组状态](state-machine.html) → [绑定失败](dfd.html)

## 目录

图表按 PDF 和 draw.io 中的页序列出。

| 页 | 图表 | 源码走读重点 |
| --- | --- | --- |
| 1 | [系统架构图](architecture.html) | 作业如何穿过 Volcano 的三个进程 |
| 2 | [组件图](component.html) | 调度器怎样组织缓存、会话与策略 |
| 3 | [部署图](deployment.html) | Helm 默认安装了哪些工作负载 |
| 4 | [包图](package.html) | 从命令入口找到 Go 实现 |
| 5 | [类图](class.html) | 调度框架的接口与核心类型 |
| 6 | [对象图](object.html) | 第三个副本还在等待时，内存里有什么 |
| 7 | [流程图](flowchart.html) | 一次试分配何时提交或撤回 |
| 8 | [活动图](activity.html) | 快照持锁多久，哪些步骤可以并行 |
| 9 | [状态流转图](state-machine.html) | PodGroup 的阶段如何变化 |
| 10 | [状态流转图](queue-state.html) | 关闭 Queue 为什么要等待 |
| 11 | [泳道图](swimlane.html) | 谁为 Job 和普通 Pod 创建组 |
| 12 | [跨进程时序图](sequence.html) | 从提交 Job 到第一次绑定 |
| 13 | [调用序列图](run-once.html) | 一次 runOnce 调用了谁 |
| 14 | [通信图](communication.html) | 默认插件在哪些环节参与决策 |
| 15 | [数据流图](dfd.html) | 绑定失败后，资源和任务如何恢复 |
| 16 | [定时图](timing.html) | 下一轮调度是否要等绑定完成 |

## 版本和阅读说明

- [Helm 随附调度配置](../../installer/helm/chart/volcano/config/volcano-scheduler.conf) 启用 9 个插件。[Go 内置配置](../../pkg/scheduler/util.go#L34) 另有一套默认值。部署环境请核对实际加载的配置。
- 对象图和定时图使用说明性示例。时序图选择成功路径，回退和失败处理见流程图、数据流图。
- 所有图表和检索功能均可在本地使用。点击单图导出时，浏览器会尝试从 jsDelivr 加载导出库。离线时可使用内置 PNG 导出或浏览器打印。PDF 和 draw.io 整本文件可直接下载。

## 设计背景

下列中文译本保留了设计提案的原意。了解当前执行顺序时，请以相应图页列出的源码为准。

[执行流程](../design/execution-flow_zh.md) · [组状态设计](../design/podgroup-status_zh.md) · [队列状态管理](../design/queue/queue-state-management_zh.md) · [动态插件配置](../design/plugin-conf_zh.md)
