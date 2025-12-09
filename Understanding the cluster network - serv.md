##  Understanding the cluster network - service resource exercise
###  3 options to access the pod.

1. Option 1 - Create another pod with the curl utility to curl the nginx pod.
2. Option 2 - Use "oc port-forwarding".
3. Option 3 - Create a route, which creates a fqdn url address.

```
oc login -u developer -p developer https://api.crc.testing:6443
```
```
oc new-project test2
```
```
oc new-app --image=bitnami/nginx --name=nginx
```

### The pod IP 10.217.0.85 from the pod network.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc get pod -o wide
NAME                     READY   STATUS    RESTARTS   AGE     IP            NODE   NOMINATED NODE   READINESS GATES
nginx-744677d8bf-7c57d   1/1     Running   0          2m54s   10.217.0.85   crc    <none>           <none>
```
### The service IP 10.217.5.166 from the cluster network.  The service connects to the pod via the endpoint.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc get svc
NAME    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)             AGE
nginx   ClusterIP   10.217.5.166   <none>        8080/TCP,8443/TCP   3m
```

### The service endpoint, which is the pod IP and Port, the nginx service is using.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc describe svc nginx | grep -i endpoint
Endpoints:                10.217.0.85:8080
Endpoints:                10.217.0.85:8443
```

### Option 1. Create a test pod in the same project to access the nginx pod ONLY accessiable via the service network.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc run testpod --image=registry.access.redhat.com/ubi8/ubi -- sleep infinity
pod/testpod created
[mfau@mfau-thinkpadx1carbon5th ~]$ oc get pod
NAME                     READY   STATUS    RESTARTS   AGE
nginx-744677d8bf-7c57d   1/1     Running   0          20m
testpod                  1/1     Running   0          10s
```

### Openning an interactive terminal to "testpod" can curl the "nginx" pod.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc exec -it testpod -- /bin/bash
bash-4.4$ curl http://10.217.5.166:8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
bash-4.4$
bash-4.4$ exit
exit
[mfau@mfau-thinkpadx1carbon5th ~]$
```

### Option 2 - Use "oc port-forwarding"

### Run it in the background using the & sign.  The pod was put in the backgroud, if it was run in the foreground, open a 2nd terminal to run curl.
```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc port-forward nginx-744677d8bf-7c57d 8080:8080 &
[1] 22531
[mfau@mfau-thinkpadx1carbon5th ~]$ Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
```

### This shows the IP on the host where 8080 was mapped, remember 8080 is external the host level.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ ss -tulpn | grep 8080
tcp   LISTEN 0      4096                               127.0.0.1:8080       0.0.0.0:*    users:(("oc",pid=22531,fd=7))
tcp   LISTEN 0      4096                                   [::1]:8080          [::]:*    users:(("oc",pid=22531,fd=8))
```

### Curl from the host level is able to access the pod via the service.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ curl http://127.0.0.1:8080
Handling connection for 8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

### Stopping the background job.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ jobs
[1]+  Running                 oc port-forward nginx-744677d8bf-7c57d 8080:8080 &
[mfau@mfau-thinkpadx1carbon5th ~]$

[mfau@mfau-thinkpadx1carbon5th ~]$ kill %1

[mfau@mfau-thinkpadx1carbon5th ~]$ jobs
[1]+  Terminated              oc port-forward nginx-744677d8bf-7c57d 8080:8080

[mfau@mfau-thinkpadx1carbon5th ~]$ jobs
[mfau@mfau-thinkpadx1carbon5th ~]$
```

### Option 3 - Create a route.

```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc get route
No resources found in test2 namespace.
```
```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc get svc
NAME    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)             AGE
nginx   ClusterIP   10.217.5.166   <none>        8080/TCP,8443/TCP   54m
```
```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc expose svc nginx
route.route.openshift.io/nginx exposed
```
```
[mfau@mfau-thinkpadx1carbon5th ~]$ oc get route
NAME    HOST/PORT                      PATH   SERVICES   PORT       TERMINATION   WILDCARD
nginx   nginx-test2.apps-crc.testing          nginx      8080-tcp                 None
```
```
[mfau@mfau-thinkpadx1carbon5th ~]$ curl http://nginx-test2.apps-crc.testing
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
[mfau@mfau-thinkpadx1carbon5th ~]$
```

