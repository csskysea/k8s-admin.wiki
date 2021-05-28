## 限制用户对命名空间的访问

Reference:
- https://stackoverflow.com/questions/59062716/limit-listed-kubernetes-namespaces-by-access
- https://pdf.us/2019/09/20/3650.html

## 等待deployment完成
两种方式：
- kubectl wait --for=condition=ready pod -l app=netshoot

- kubectl rollout status deployment netshoot

