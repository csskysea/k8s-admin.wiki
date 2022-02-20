## 前提条件


### Master节点
1. 提前安装好必要工具
- `kubelet`
- `kubeadm`
- `kubectl`

2. Master节点初始化

```
kubeadm init --image-repository registry.aliyuncs.com/google_containers  --apiserver-advertise-address 192.168.122.1
```
