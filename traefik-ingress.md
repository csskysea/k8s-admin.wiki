## Traefik ingress


### redirect external url 

sample code:
```
apiVersion: v1
data:
  traefik-conf-https.toml: |
    defaultEntryPoints = ["http","https"]
    [entryPoints]
      [entryPoints.http]
      address = ":80"

      [entryPoints.https]
      address = ":443"
        [entryPoints.https.redirect]
        regex = "^https://alpha.tengwu.his.ias.huawei.com/costManage/(.*)"
        replacement = "https://www.baidu.com"
        [entryPoints.https.tls]
          [[entryPoints.https.tls.certificates]]
          certFile = "/cert/alpha.tengwu.his.ias.huawei.com.crt"
          keyFile = "/cert/alpha.tengwu.his.ias.huawei.com.key"
          [[entryPoints.https.tls.certificates]]
          certFile = "/cert/alpha-api.hisias.inhuawei.com.crt"
          keyFile = "/cert/alpha-api.hisias.inhuawei.com.key"
kind: ConfigMap
metadata:
  creationTimestamp: null
  name: traefik-conf-https
  namespace: kube-system
  selfLink: /api/v1/namespaces/kube-system/configmaps/traefik-conf-https

```