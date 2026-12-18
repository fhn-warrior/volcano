# Volcano 框架扩展器
## 概述
  当前 Volcano 缺少在不改动内部代码的情况下添加功能的机制。用户若想增加内部调度功能，需要修改 Volcano 源码。
  本提案参考 kube-scheduler，通过 HTTP 请求动态扩展 Volcano 的调度能力。
## 设计动机
  目前，基于 Volcano 实现调度策略需要修改源码并重新编译。
  这种做法要求开发者深入理解 Volcano 的工作原理和架构，新手上手成本较高。 
  增加独立进程并通过网络通信会带来一定的性能损耗，但能增强可扩展性。用户可以在两者之间自行权衡。
### 目标
  参照 kube-scheduler，通过 HTTP 服务向 Volcano 注册用户自定义调度算法。
### 非目标
  本方案不解决网络通信带来的性能损耗。

## 设计细节
### 实现细节
  实现名为 extender 的插件，在 SessionOpen 函数中注册相关方法，并通过 HTTP 将快照传给扩展服务端点。
  extender 根据配置文件选择需要注册的方法，负责参数的序列化和反序列化。HTTP 调用出错时，插件按配置决定处理方式。
### 扩展器参数
```
- plugins:
   - name: extender
     arguments:
       extender.urlPrefix: http://127.0.0.1
       extender.httpTimeout: 100ms
       extender.onSessionOpenVerb: onSessionOpen
       extender.onSessionCloseVerb: onSessionClose
       extender.predicateVerb: predicate
       extender.prioritizeVerb: prioritize
       extender.preemptableVerb: preemptable
       extender.reclaimableVerb: reclaimable
       extender.queueOverusedVerb: queueOverused
       extender.jobEnqueueableVerb: jobEnqueueable
       extender.ignorable: true
```

### 扩展器参数详解
  - extender.urlPrefix 指定扩展服务的端点地址。
  - extender.httpTimeout 指定调用扩展服务的超时时间。
  - extender.*Verb 指定各扩展方法的操作名。操作名为空时忽略对应方法，发起 HTTP 调用时将操作名追加到 urlPrefix 后。  
  - extender.ignorable 指定扩展器不可用时，是否允许调度继续。
 
### 示例
```
func (ep *ExtenderPlugin) OnSessionOpen(ssn *framework.Session) {
    if len(ep.urlPrefix) == 0 {
        return
    }
    if len(ep.openSessionOpenVerb) != 0 {
        ep.onSessionOpen(ssn)
    }
    if len(ep.predicateVerb) != 0 {
        ssn.AddPredicateFn(ep.Name(), ep.predicateFn)
    }
    
    // ...
}
```
  扩展器应定义以下调用处理逻辑。 
  - 若未配置相应操作名，返回 nil。
  - 若已配置操作名，向端点发送 HTTP 请求并处理网络错误。
  当前基于插件的方案同一时间只支持一个 Extender。
## 后续改进
  - 支持 batchPredicateFn，新增一次调用即可计算全部节点的插件方法，并实现对应的扩展器接口。
  - 支持扩展器的 Bind 方法，将绑定操作委托给扩展器。
