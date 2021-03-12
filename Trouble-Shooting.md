## Trouble Shooting

### 查看pod 异常退出前的上一个状态

```
kubectl get pod -o go-template='{{range.status.containerStatuses}}{{"Container Name: "}}{{.name}}{{"\r\nLastState: "}}{{.lastState}}{{end}}'  simmemleak-hra99
```


*** 
### docker 容器日志过大

临时的处理办法是先清空日志， cat /dev/null > /var/lib/docker/containers/*/*.log 
或者建一个logrotate,然后创建一个cronjob 定时去做日志回滚
```
# /etc/logrotate.d/clean-docker-log

/var/lib/docker/containers/*/*.log {
  rotate 7
  daily
  size=10M
  compress
  missingok
  delaycompress
  copytruncate
}
```


```
# crontab
40 6 * * * /usr/sbin/logrotate -f /etc/logrotate.d/clean-docker-log
```
从根上解决还是在docker daemon 设置上做限制，ubuntu(/etc/docker/daemon.json), centos(/etc/sysconfig/docker)
具体可以参考如下链接:
https://www.cnblogs.com/operationhome/p/10907591.html