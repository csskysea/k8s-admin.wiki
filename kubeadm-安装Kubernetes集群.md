## 前提条件


### Master节点
1. 提前安装好必要工具
- `kubelet`
- `kubeadm`
- `kubectl`

2. Master节点初始化

master节点初始化之前得先启动`kubelet`守护进程，因为初始化过程需要依赖它来bootstrap 控制平面相关的static pods.(api-server,schedule,etc)

```
kubeadm init --image-repository registry.aliyuncs.com/google_containers  --apiserver-advertise-address 192.168.122.1
```
