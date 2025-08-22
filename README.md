# 分布式K/V缓存系统
## 项目背景/能够解决的问题
- 单机缓存受制于内存大小的限制，无法承载过大的数据量
- 使用分布式节点将缓存分布在多个节点的内存中，横向扩展缓存的容量

## 架构图
![img.png](images/img.png)

## 安装方式
```shell
git clone https://github.com/huaichekk/GGCache.git
cd ./GGCache
go run .
```

## 使用流程
1. 新建一个Group,一个Group代表一类数据，并传入回调函数，回调函数一般为从数据库中获取，一般在缓存中无数据时，调用回调函数，查找数据。
2. 新建一个HTTPPool，并启动，需要传入需要向外界暴露服务的地址，节点之间使用rpc通信，本地暴露rpc服务的地址在GGCache/config.json中读取.


```go 使用示例
func main() {
	_ = group.NewGroup("scores", 2<<10, func(key string) ([]byte, bool) {
		log.Println("[SlowDB] search key", key)
		if v, ok := db[key]; ok {
			return []byte(v), true
		}
		return nil, false
	})
	s := server.NewHTTPPool(os.Args[1])
	s.Start()
}
```


## 节点初始化流程
1. 注册本地的rpc服务，每个节点即充当rpc的服务端，向外界暴露读取缓存的服务，也作为客户端，在使用一致性哈希算法匹配到非本地节点时，调用对应节点的rpc服务
2. 将自己的的rpc地址存入etcd中
3. 使用get --prefix命令获取etcd中的集群其他节点地址
4. 启动一个协程，使用watch命令监听集群变化，若add/delete，则在本地的哈希环中增删对应地址
5. 启动用户初始化HTTPPool时传入的地址的http服务

## 读操作流程
示例URL:http://example.com/GroupName/key
![img_1.png](images/img_1.png)
1. HTTPPoll使用内部的consistent一致性哈希选择改key对应的节点
2. 若节点时本地ip地址时，直接读取本地缓存，若本地缓存中该key，则从回调函数中获取
3. 若匹配到的时远程节点，则调用改节点的rpc服务


## 后续的优化点：
- [ ] 增加lfu,lru-k,fifo等多种算法
- [x] 增加ttl缓存过期机制（惰性删除，定时删除）
- [x] 缓存雪崩
- [x] 缓存穿透
- [x] 缓存击穿

# 和k8s结合
之前在机器上手动部署相当于是一个部署了一个pod,和k8s结合之后，使用deploy创建pod拥有以下优势：
| 特性 | 直接创建 Pod (`kind: Pod`) | 通过 Deployment 创建 Pod | 优势分析 |
| :--- | :--- | :--- | :--- |
| **自我修复** | ❌ **无**。Pod如果被删除或失败，就永远消失了。 | ✅ **有**。是Deployment的**核心功能**。它会持续监控，确保`replicas`数量始终符合预期。 | **巨大优势**。为应用提供了高可用性和 robustness（健壮性），无需人工干预。 |
| **滚动更新** | ❌ **极其困难**。需要手动删除旧Pod，再创建新Pod，会导致服务中断。 | ✅ **内置支持**。可以定义策略（滚动更新/重建更新），**逐步用新版本替换旧版本**，实现**零停机部署**。 | **巨大优势**。这是现代化CI/CD流程的基石。 |
| **版本回滚** | ❌ **手动操作**。需要记录之前的YAML并重新应用。 | ✅ **一键操作**。`kubectl rollout undo deployment/my-app` 即可回滚到上一个（或任何历史）版本。 | **巨大优势**。大大降低了故障恢复的复杂度和时间。 |
| **扩缩容** | ❌ **手动操作**。需要手动创建或删除Pod定义。 | ✅ **一键命令**。`kubectl scale deployment/my-app --replicas=5` 即可轻松扩容或缩容。 | **巨大优势**。轻松应对流量高峰和低谷。 |
| **声明式模型** | ⚠️ **命令式**。你精确指定了要创建的Pod对象。 | ✅ **声明式**。你声明**期望的状态**（"我要3个这样的Pod"），Kubernetes负责**驱动当前状态向期望状态收敛**。 | **核心哲学优势**。你关注的是"What"（什么），而不是"How"（怎么做）。系统更自动化，更智能。 |
| **资源标签管理** | ⚠️ **手动管理**。需要自己确保标签正确。 | ✅ **自动管理**。Deployment会自动为其创建的Pod添加标准标签（如`pod-template-hash`），便于Service精准关联。 | **操作优势**。减少了配置错误的可能性。 |

**本系统之前依赖etcd，我们使用etcd的目的是服务注册与发现，获取到其他伙伴的ip，加入k8s之后，可以通过k8s的api直接获取到伙伴pod的ip，不需要使用etcd**
## 大致思路，之后实现
1. 通过自身标签，找到和自身标签相同的pod，即伙伴pod
2. 通过k8s api监听伙伴pod的状态（增删）
3. 其他部分与之前相同，最后创建一个service向外暴露即可
