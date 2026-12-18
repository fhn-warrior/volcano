# Volcano 适配 Kubernetes 版本升级的待办事项

## 设计动机

为保持与新版 Kubernetes 的兼容性，Volcano 需要定期升级所依赖的 Kubernetes 版本。


## 升级任务

####  升级 Volcano APIs
首先升级 Volcano APIs 依赖的 Kubernetes 版本，可参考 https://github.com/volcano-sh/apis/pull/124 。 
主要工作如下。
1. 首先**修改 go.mod 文件**，适配目标 Kubernetes 版本。
2. **升级 go.mod 中的 Go 版本以及 Shell 脚本中的 Go 构建版本**，与 Kubernetes 保持一致。
####  升级 Volcano
随后升级 Volcano 所依赖的 Kubernetes 版本，示例见 https://github.com/volcano-sh/volcano/pull/3295 。为便于审阅，可以将下列工作拆分为独立提交。
![img_1.png](./images/adapt-k8s-todo.png)

主要工作如下。
1. 首先**修改 go.mod** 以适配目标 Kubernetes 版本，并**引入升级后的 Volcano APIs**。
2. **升级 go.mod 中的 Go 版本和 Dockerfile 中的 KUBE_VERSION**，与 Kubernetes 保持一致。
2. **同步 Kubernetes 中关于 volumebinding 的变更**。为了兼容低版本 Kubernetes 访问卷绑定 API 的方式，Volcano 目前单独维护 volumebinding。
3. 通过其他提交**解决适配后的编译错误及相关问题**，包括 API 变更、调度策略更新、函数改名等。可参考对应 Kubernetes 版本的变更日志。
4. **运行单元测试**并确保全部通过。
5. **执行端到端验证**，确保在指定版本的集群上均能通过，包括最新 Kubernetes 版本及历史版本。
6. 更新 **README** 中的 Kubernetes 兼容性说明。
7. Volcano 应**支持 kube-scheduler 新增的 Beta 功能**，分别使用**独立的 Issue 和 PR** 跟踪这些功能。

其他可能需要的提交
1. 适配 Kubernetes 新版本后，CRD 可能发生变化。检查生成 CRD 时 YAML 是否过大，可参考 https://github.com/volcano-sh/volcano/pull/3347
2. 尝试更新 kind、controller-gen 等工具以适配新版 Kubernetes，确保 CRD 生成过程和 CI 运行时的验证集群正确。可参考 https://github.com/volcano-sh/volcano/pull/3404




