## 1 简介

### 1.1 项目背景

Volcano 由 Scheduler、Webhook 和 Controller 三个组件组成。Scheduler 执行一系列调度动作和插件，为作业寻找最合适的节点。Controller Manager 负责管理自定义资源的生命周期，主要包含 Queue、PodGroup 和 VCJob 的控制器。Admission 组件负责校验由 CRD 定义的 API 资源。
当时 Volcano 各组件的启动配置在运行期间无法修改。排障时，现有日志级别往往不足以定位问题，但提高日志级别并重启 volcano-scheduler 又会丢失现场。因此需要支持在不重启 Volcano 的情况下更新日志级别。

### 1.2 动态配置候选项

Volcano 各组件的启动配置原本是静态的。需要梳理全部启动参数，选出在特定场景下确实需要动态调整的配置项。

```
-v, --v: The level of verbosity for log levels.
```

#### 实际使用场景

1. `-v ` 参数用于控制日志级别。运维人员无法在 Volcano Scheduler 运行时修改日志级别，排障负担很重。增加配置热更新能力有助于提高生产环境的问题定位效率。

### 1.3 项目范围

仅考虑启动 Scheduler 组件时使用的静态参数。

## 2 实现方案

vc-scheduler Pod 内部通过套接字服务监听 klog.sock。由于 Kubernetes 节点无法直接访问 Pod 内的套接字服务，需要将 klog.sock 挂载到宿主机，再使用 curl 通过该套接字修改日志级别。

![](images/dynamic-conf.jpg)

curl 命令示例

```
sudo curl --unix-socket /tmp/socks/klog.sock "http://localhost/setlevel?level=5&duration=60s"
```

## 3 为什么不通过修改 ConfigMap 调整 klog 级别
1. 修改 ConfigMap 可能影响其他插件。在客户集群中部署 Volcano 时，也不便随意修改 ConfigMap。
2. 启动参数与 ConfigMap 包含同名参数但取值不同时，容易引起混淆。

例如，deployment.yaml 和 ConfigMap 设置了不同的 klog 级别。

deployment.yaml

```
        - name: volcano-scheduler
          image: volcanosh/vc-scheduler:latest
          args:
            - -v=3
```

ConfigMap

```
  volcano-scheduler.conf: |
    actions: "enqueue, allocate, backfill"
    configurations:
    - name: dynamicConf
      arguments:
        klogLevel: "5"
```
