事件处理器框架

[@sivanzcw](https://github.com/sivanzcw); Dec 1, 2021

## 目录

## 概述

Volcano 采用单体式调度器，所有作业共用一套集中式调度算法。 
它依据 Kubernetes 管理的资源调度作业。若资源由 Kubernetes 以外的系统管理，
目前还缺乏相应的调度机制。

本提案建议支持替换资源管理器，扩展 Volcano 的调度能力， 
从而满足这一需求。

## 设计动机

可以通过两种方式为 Volcano 增加调度规则。
- 修改已有调度插件或添加新插件并重新编译，是否启用相应插件 
由配置文件决定。
- 基于 Volcano 二次开发，实现一套封装 Volcano 的新调度框架。

本文介绍第二种方式。若要为 Volcano 增加新策略和专用实现， 
并具备一定的研发能力，可以优先考虑这种方式。

安全容器的兴起使得在物理机上同时部署容器应用和虚拟机应用成为可能。 
混合部署这两类应用时， 
如果调度作业只考虑 Kubernetes 管理的资源，就会产生资源冲突。 
在这种场景下，同一个集群可能运行多个框架，需要一个位于这些框架之上的中央资源管理器 
来统一协调和分配资源。多个系统都采用了这种两级调度方式。

在 `Mesos` 一类两级调度系统中，中央资源分配器动态划分集群， 
向不同调度框架分配资源。框架获得的都是 `avaliable` 资源， 
即当前未被使用的资源。同一时刻只有一个框架评估某份资源，从而避免冲突。

要让 Volcano 作为一个框架接入两级调度系统，需要允许外部组件 
修改 Volcano 缓存中的资源对象。

## 目标

- Volcano 提供供外部组件修改缓存资源对象的入口。

## 设计细节

 ![event-handler-arch](./images/event-handler-arch.png)

### 内置 SharedIndexInformer

作为 Kubernetes 的原生实现，内置 SharedIndexInformer 让 Volcano 中的对象集合 
与 Kubernetes 集群中的权威状态保持最终一致。它监听指定资源， 
将全部变更反映到对应的存储中，同时触发事件处理器处理对象。

### 自定义 SharedIndexInformer

自定义 SharedIndexInformer 让 Volcano 与 Kubernetes 以外的集群中 
指定对象集合的权威状态保持最终一致。自定义 SharedIndexInformer 
从外部资源管理服务获取资源对象，数据源与原生实现不同。 
自定义 SharedIndexInformer 沿用原生 Informer 的本地数据缓存与事件分发机制。

### 资源事件处理器框架

原生和自定义 Informer 共享同一套资源事件处理框架。该框架定义一组 
处理对象事件的接口，包括 `ADD`、`MODIFIED`、`DELETED` 三类事件。Volcano 
提供一套默认事件处理器。开发者可以自定义处理逻辑来替换 
默认实现。 

### 自定义 SharedIndexInformer 的实现

向 `SchedulerCache` 结构体添加 customInformers 数组，作为接入自定义 SharedIndexInformer 的入口。

```go
// SchedulerCache cache for the kube batch
type SchedulerCache struct {
   ......
   CustomInformers     []cache.SharedIndexInformer
   ......
}
```

在 `SchedulerCache` 启动时启动自定义 Informer。

```go
// Run  starts the schedulerCache
func (sc *SchedulerCache) Run(stopCh <-chan struct{}) {
   go sc.podInformer.Informer().Run(stopCh)
   ......
   for _, i := range sc.CustomInformers {
      go i.Run(stopCh)
   }
   ......
}
```

等待自定义 Informer 完成同步后，再启动调度循环。

```go
// WaitForCacheSync sync the cache with the api server
func (sc *SchedulerCache) WaitForCacheSync(stopCh <-chan struct{}) bool {
   return cache.WaitForCacheSync(stopCh,
      func() []cache.InformerSynced {
         informerSynced := []cache.InformerSynced{
            sc.podInformer.Informer().HasSynced,
            ......
         }
         ......
      }()...,
   ) && func() bool {
         for _, i := range sc.CustomInformers {
            if !i.HasSynced() {
               return false
            }
         }
         
         return true
   }
}
```

### 事件处理器工厂

- 定义包含对象事件处理方法集的接口。
- 提供工厂以创建对象事件处理器。
- 提供工厂注册机制。

```go
// Interface containers all involved object event processing interfaces.
type Interface interface {
   AddPod(obj interface{})
   // other object event processing interfaces.
}

type Factory func(cache *SchedulerCache, config io.Reader, restConfig *rest.Config) (Interface, error)

var eventHandlers = make(map[string]Factory)
var eventHandlerMutex sync.Mutex

func RegisterEventHandler(name string, eventHandler Factory) {
   eventHandlerMutex.Lock()
   defer eventHandlerMutex.Unlock()
   if _, found := eventHandlers[name]; found {
      klog.Fatalf("EventHandler %q was registered twice.", name)
   }
   klog.V(1).Infof("Registered eventHandler %q.", name)
   eventHandlers[name] = eventHandler
}

func GetEventHandler(name, configFilePath string, cache *SchedulerCache, restConfig *rest.Config) (Interface, error) {
   eventHandlerMutex.Lock()
   defer eventHandlerMutex.Unlock()
   f, found := eventHandlers[name]
   if !found {
      return nil, nil
   }
   
   var config *os.File
   if len(configFilePath) != 0 {
      config, err = os.Open(configFilePath) 
   }
   return f(cache, config, restConfig), nil
}
```

#### 实现默认事件处理器。

```go
type defaultEventHandler struct{
   cache *SchedulerCache
}

func init() {
   RegisterEventHandler("default", func(cache *SchedulerCache, config io.Reader, restConfig *rest.Config) (i Interface, err error) {
      return &defaultEventHandler{cache:cache}, nil
   })
}

func (eh *defaultEventHandler) AddPod(obj interface{}) {
   pod, ok := obj.(*v1.Pod)
   if !ok {
      klog.Errorf("Cannot convert to *v1.Pod: %v", obj)
      return
   }

   sc := eh.cache

   sc.Mutex.Lock()
   defer sc.Mutex.Unlock()

   err := sc.addPod(pod)
   if err != nil {
      klog.Errorf("Failed to add pod <%s/%s> into cache: %v",
         pod.Namespace, pod.Name, err)
      return
   }
   klog.V(3).Infof("Added pod <%s/%v> into cache.", pod.Namespace, pod.Name)
}
```

#### 动态获取事件处理器实例。

- 新增 `--event-handler` 命令行参数，用于声明事件处理器实例。
- 新增 `--config-path` 命令行参数，用于指定事件处理器的配置路径。

```go
eventHadler := GetEventHandler(eventHandlerName, configFilePath, sc, config)
sc.nodeInformer.Informer().AddEventHandlerWithResyncPeriod(
   cache.FilteringResourceEventHandler{
      FilterFunc: func(obj interface{}) bool {
         switch v := obj.(type) {
         case *v1.Node:
            return responsibleForNode(v.Name, mySchedulerPodName, c)
         default:
            return false
         }
      },
      Handler: cache.ResourceEventHandlerFuncs{
         AddFunc:    eventHadler.AddNode,
         UpdateFunc: eventHadler.UpdateNode,
         DeleteFunc: eventHadler.DeleteNode,
      },
   },
   0,
)
```
