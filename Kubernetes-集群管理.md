## 限制用户对命名空间的访问

Reference:
- https://stackoverflow.com/questions/59062716/limit-listed-kubernetes-namespaces-by-access
- https://pdf.us/2019/09/20/3650.html

另外有一个开源的方案 permission management,可以从`github`上clone.
用法可以参考如下:

https://www.cnblogs.com/scofield666/p/14339609.html

## 等待deployment完成
两种方式：
- kubectl wait --for=condition=ready pod -l app=netshoot

- kubectl rollout status deployment netshoot

## watch k8s events

pod 在启动或运行过程中不停产生事件，中间可能会产生错误，我们可以用 `kubectl logs` 或 `kubectl describe` 来查看相应的信息，但是缺少一些实时观察的工具，第三方有实现一些工具以支持这些功能。

Regerence:
https://thechief.io/c/editorial/how-watch-kubernetes-events/