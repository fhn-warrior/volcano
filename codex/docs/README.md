# Volcano 调度器源码走读

[从一个 worker 开始读](volcano-architecture-notes.md) · [设计文档阅读顺序](volcano-design-reading-guide.md) · [架构图集目录](../../docs/archify/README.md) · [图集 PDF](../../docs/archify/volcano.pdf)

本文按 [Volcano f54fa9cbe](https://github.com/volcano-sh/volcano/tree/f54fa9cbeb4f02467cac94f7061b49cea6f93a64) 的源码与 [Helm 配置](../../installer/helm/chart/volcano/config/volcano-scheduler.conf) 追踪调用链。分支保留了对应版本的 Go 代码，可从 Markdown 跳到具体行号。

## 直接在 GitHub 阅读

- [调度器架构与源码走读](volcano-architecture-notes.md) 从建组、入队和选点，追到成组提交、绑定恢复与抢占回收。建议先看第 5 节的三副本案例，再回到第 4 节查分支条件。
- [架构走读笔记与 Mermaid 图](volcano-architecture-notes-glm.md) 按模块梳理调度器。
- [设计文档阅读顺序](volcano-design-reading-guide.md) 按主题整理了 63 篇中文设计文档。历史提案与当前行为有差异时，按对应版本的实现核对。

## 在浏览器使用交互图

GitHub 文件页展示 HTML 源码。[下载本分支 ZIP](https://github.com/fhn-warrior/volcano/archive/refs/heads/codex/volcano-notes.zip)，完整解压后用浏览器打开下列文件。保留目录结构，以便加载插图和跳转到相关文档。

| 想看什么 | 解压后的文件 |
| --- | --- |
| 点正文查看源码片段和高亮行 | `codex/docs/volcano-architecture/source-reader.html` |
| 搜索 16 张架构图，点击节点查看路径和签名 | `docs/archify/index.html` |
| 跟踪一轮调度 | `codex/docs/volcano-architecture/run-once.html` |
| 跟踪成组提交后部分绑定失败与重同步 | `codex/docs/volcano-architecture/bind-recovery.html` |
