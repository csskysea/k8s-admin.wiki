## Trouble Shooting

### 查看pod 异常退出前的上一个状态

```
kubectl get pod -o go-template='{{range.status.containerStatuses}}{{"Container Name: "}}{{.name}}{{"\r\nLastState: "}}{{.lastState}}{{end}}'  simmemleak-hra99
```

### docker 容器日志过大
https://www.cnblogs.com/operationhome/p/10907591.html