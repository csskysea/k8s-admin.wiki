Background
why need switch to https? 
-  防止中间人攻击
-  浏览器未来会强制使用Https
Network Topology

Prerequirement
前后端域名解析及HIS ELB
生成前后台的Kubernetes secrets.
制作Traefik的配置文件 
暴露Traefik ingress service 的对外端口
建立HIS ELB 到Traefik ingress service 端口的监听
Configuration
将前端域名和后端域名都指向ELB入口IP 7.223.62.100 (鲁班平台上配置，需向华为接口人申请)
d  alpha-api.hisias.inhuawei.com=>  
    alpha.tengwu.his.ias.huawei.com
HIS ELB 设定






生成需要的kubernetes secrets
将申请好的pfx证书文件导出*.cert和*.key,放在/cert目录



具体导出方法参考 Kubernetes 集群生成tls 证书


在Traefik ingress controller 所在的名称空间和应用所在的名称空间都创建前后台的secret,后面用到





具体创建方法参考 Kubernetes 集群生成tls 证书

制作Traefik ingress 配置文件并生成configmap 对象
```
/config/traefik-conf-https.toml
defaultEntryPoints = ["http","https"]
[entryPoints]
  [entryPoints.http]
  address = ":80"
  [entryPoints.https]
  address = ":443"
    [entryPoints.https.tls]
      [[entryPoints.https.tls.certificates]]
      certFile = "/cert/alpha.tengwu.his.ias.huawei.com.crt"
      keyFile = "/cert/alpha.tengwu.his.ias.huawei.com.key"
      [[entryPoints.https.tls.certificates]]
      certFile = "/cert/alpha-api.hisias.inhuawei.com.crt"
      keyFile = "/cert/alpha-api.hisias.inhuawei.com.key"

```
kubectl create configmap traefik-conf-https --from-file=/config/traefik-conf-https.toml -n kube-system


Traefik ingress controller daemonset 配置，以应用以上步骤生成的configmap和secrets


kubectl edit ds traefik-ingress-controller -n kube-system
 
```
apiVersion: extensions/v1beta1
kind: DaemonSet
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"extensions/v1beta1","kind":"DaemonSet","metadata":{"annotations":{},"labels":{"k8s-app":"traefik-ingress-lb"},"name":"traefik-ingress-controller","namespace":"kube-system"},"spec":{"selector":{"matchLabels":{"k8s-app":"traefik-ingress-lb","name":"traefik-ingress-lb"}},"template":{"metadata":{"labels":{"k8s-app":"traefik-ingress-lb","name":"traefik-ingress-lb"}},"spec":{"containers":[{"args":["--api","--kubernetes","--logLevel=INFO","--configfile=/opt/k8s/conf/traefik-conf-https.toml"],"image":"registry.tengwu.inhuawei.com:5000/ias/traefik:v1.7","imagePullPolicy":"IfNotPresent","name":"traefik-ingress-lb","ports":[{"containerPort":80,"hostPort":80,"name":"http","protocol":"TCP"},{"containerPort":8080,"hostPort":8080,"name":"admin","protocol":"TCP"},{"containerPort":443,"hostPort":443,"name":"https","protocol":"TCP"}],"resources":{},"securityContext":{"capabilities":{"add":["NET_BIND_SERVICE"],"drop":["ALL"]}},"terminationMessagePath":"/dev/termination-log","terminationMessagePolicy":"File","volumeMounts":[{"mountPath":"/opt/k8s/conf","name":"config"},{"mountPath":"/opt/k8s/tls","name":"tls"}]}],"dnsPolicy":"ClusterFirst","nodeSelector":{"traefik":"yesyes"},"restartPolicy":"Always","schedulerName":"default-scheduler","securityContext":{},"serviceAccount":"traefik-ingress-controller","serviceAccountName":"traefik-ingress-controller","terminationGracePeriodSeconds":30,"volumes":[{"configMap":{"name":"traefik-conf-https"},"name":"config"},{"name":"tls","secret":{"secretName":"alpha-tengwu-secret"}}]}},"updateStrategy":{"rollingUpdate":{"maxUnavailable":1},"type":"RollingUpdate"}}}
  creationTimestamp: null
  generation: 1
  labels:
    k8s-app: traefik-ingress-lb
  name: traefik-ingress-controller
  selfLink: /apis/extensions/v1beta1/namespaces/kube-system/daemonsets/traefik-ingress-controller
spec:
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      k8s-app: traefik-ingress-lb
      name: traefik-ingress-lb
  template:
    metadata:
      creationTimestamp: null
      labels:
        k8s-app: traefik-ingress-lb
        name: traefik-ingress-lb
    spec:
      containers:
      - args:
        - --api
        - --kubernetes
        - --logLevel=INFO
        # 下面几行主要是为解决bad gateway 502 还有500而优化的
        - --maxidleconnsperhost=-1
        - --retry.attempts=10
        - --idletimeout=180s
        - --accesslog.filepath=/log/access.log
        - --traefiklog.filepath=/log/traefik.log
        - --forwardingtimeouts.responseheadertimeout=60s
        - --respondingtimeouts.idletimeout=180s

        - --configfile=/opt/k8s/conf/traefik-conf-https.toml
        image: registry.tengwu.inhuawei.com:5000/ias/traefik:v1.7
        imagePullPolicy: IfNotPresent
        name: traefik-ingress-lb
        ports:
        - containerPort: 80
          hostPort: 80
          name: http
          protocol: TCP
        - containerPort: 8080
          hostPort: 8080
          name: admin
          protocol: TCP
        - containerPort: 443
          hostPort: 443
          name: https
          protocol: TCP
        resources: {}
        securityContext:
          capabilities:
            add:
            - NET_BIND_SERVICE
            drop:
            - ALL
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
        volumeMounts:
        - mountPath: /opt/k8s/conf
          name: config
        - mountPath: /opt/k8s/tls
          name: tls
        - mountPath: /opt/k8s/tls-api
          name: tls-api
        - mountPath: /log/
          name: logs
      dnsPolicy: ClusterFirst
      nodeSelector:
        traefik: yesyes
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      serviceAccount: traefik-ingress-controller
      serviceAccountName: traefik-ingress-controller
      terminationGracePeriodSeconds: 30
      volumes:
      - configMap:
          defaultMode: 420
          name: traefik-conf-https
        name: config
      - name: tls
        secret:
          defaultMode: 420
          secretName: alpha-tengwu-secret
      - name: tls-api
        secret:
          defaultMode: 420
          secretName: alpha-api-secret
      - hostPath:
          path: /var/log/traefik
          type: ""
        name: logs
  templateGeneration: 12
  updateStrategy:
    rollingUpdate:
      maxUnavailable: 1
    type: RollingUpdate
status:
  currentNumberScheduled: 0
  desiredNumberScheduled: 0
  numberMisscheduled: 0
  numberReady: 0
```

Traefik ingress controller service 配置，暴露https访问端口

```
spec:
  clusterIP: 12.12.88.184
  externalIPs:
  - 7.223.58.134
  ports:
  - name: web
    port: 80
    protocol: TCP
    targetPort: 80
  - name: admin
    port: 8080
    protocol: TCP
    targetPort: 8080
  - name: https
    port: 443
    protocol: TCP
    targetPort: 443
  selector:
    k8s-app: traefik-ingress-lb
  sessionAffinity: None
  type: ClusterIP
```

 

设置应用服务的Ingress文件，添加https 入口,以costManage前后台服务为例


cost-manage-web 展开源码
```
spec:
  rules:
  - host: alpha.tengwu.his.ias.huawei.com
    http:
      paths:
      - backend:
          serviceName: cost-manage-web
          servicePort: 7183
        path: /costManage
  tls:
  - hosts:
    - alpha.tengwu.his.ias.huawei.com
    secretName: alpha-tengwu-secret
```

cost-manage-service 展开源码
```
spec:
  rules:
  - host: alpha-api.hisias.inhuawei.com
    http:
      paths:
      - backend:
          serviceName: cost-manage-service
          servicePort: 8179
        path: /api/cost-manage-service
  tls:
  - hosts:
    - alpha-api.hisias.inhuawei.com
    secretName: alpha-api-secret
```

Verify
查看ingress controller https 端口是否已经打通



Notice: "traefik-ingress-service" 可以不设置EXTERNAL-IP, 因为daemonset 方式部署的traefik-ingress 默认已经开启了hostnetwork，所有分布了traefik-ingress controller的节点都支持host port访问到对应的traefik ingress service 的端口(这种方式你通过ss命令尽管看不到节点
已经开启此端口，但此端口确实已经打通)。

常看页面访问是否正常(http/https)
http 访问:

https访问:

问题汇总
腾雾平台迁移至HIS alpha https环境问题汇总
1.  mixed content error


2. 跨域问题

3. 后台api服务以域名+ port方式提供访问的

4. 502 bad gateway 的问题

迁移原则和迁移目标
灰度迁移原则

=> 在切入https环境的过程中保证用户依然能通过http入口来访问。

服务逐个切入
=> 缩小服务切入风险影响范围

极端情况下具备随时回退条件
=> 保证切换失败后至少能有老环境可用
