### docker registry 存在的已知问题

- 清理完镜像后再push相同tag的镜像无法真正的成功push（可以换个干净的节点pull验证），必须要重启registry服务。
- docker registry在做清理的时候，如果此时push镜像，这些新push的镜像有被清理的风险.



### docker engine 回收磁盘空间


`docker system df` 显示可以回收的空间

```
root@shaphicprd18903:/# docker system df 
TYPE                TOTAL               ACTIVE              SIZE                RECLAIMABLE
Images              47                  12                  5.189GB             4.452GB (85%)
Containers          21                  21                  5.683GB             0B (0%)
Local Volumes       0                   0                   0B                  0B
Build Cache         0                   0                   0B                  0B
```

then use `docker system prune -a` to remove images and containers not needed.
```
root@shaphicprd18903:/# docker system prune -a
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all images without at least one container associated to them
  - all build cache

Are you sure you want to continue? [y/N] y
Deleted Containers:
598c79de8833064a3b82be6c8517c72ce7996459048d12fec9a72f4dea55b9bd

Deleted Images:
untagged: registry.tengwu.inhuawei.com:5000/ias/hmi-device-service:1.0.10.20210120172100
untagged: registry.tengwu.inhuawei.com:5000/ias/hmi-device-service@sha256:584f9d594435ac454d9cf945cbcb30bcc50cd5b4d83dd1f7703eecd0e5950061
deleted: sha256:27a6f2d40692aa3c9d8a3b4b3b0f3fb65a9a21e04043f5ed9e5fe409208a7efe
```