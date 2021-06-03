## 目的

主要限制某些业务容器应用对集群资源的滥用，避免影响到其他容器应用的允许和集群的稳定

## 限制策略

### LimitRange
1. 在一个命名空间中实施对每个 Pod 或 Container 最小和最大的资源使用量的限制
2.  在一个命名空间中实施对一种资源的申请值和限制值的比值的控制。
3. 设置一个命名空间中对计算资源的默认申请/限制值，并且自动的在运行时注入到多个 Container 中。（如果用户未在创建pod的时候制定limit 跟request）
4. 此策略仅在创建pod时有效，不对已经运行的pod有效。
Reference:
- https://www.cnblogs.com/tylerzhou/p/11041963.html

### ResourceQuota
与LimitRange不同的是ResourceQuota限制级别是namespace, 也就是说限制了某个namespace下所有pod的资源(cpu,memory) 请求总额和限制总额.
### Node Allocatable
主要为保留资源使用(例如system 资源，kube 资源),设定特定的kubelet flag来实现。

### 关于资源限制，QOS解释的非常到位的博客
https://www.cnblogs.com/sunsky303/p/12626608.html
https://bbs.huaweicloud.com/forum/thread-114843-1-1.html
https://www.huaweicloud.com/articles/17797b7b2f7241dd5bd1846da29a086e.html