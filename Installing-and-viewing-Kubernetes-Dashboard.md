As you can see it failed because Mini2 was unresponsive when I ran the commands but it worked fine after a reboot.

<pre lang=shell>prodgers@mini1:~$ microk8s enable dashboard
Infer repository core for addon dashboard
Enabling Kubernetes Dashboard
Infer repository core for addon metrics-server
Enabling Metrics-Server
serviceaccount/metrics-server created
clusterrole.rbac.authorization.k8s.io/system:aggregated-metrics-reader created
clusterrole.rbac.authorization.k8s.io/system:metrics-server created
rolebinding.rbac.authorization.k8s.io/metrics-server-auth-reader created
clusterrolebinding.rbac.authorization.k8s.io/metrics-server:system:auth-delegator created
clusterrolebinding.rbac.authorization.k8s.io/system:metrics-server created
service/metrics-server created
deployment.apps/metrics-server created
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io created
clusterrolebinding.rbac.authorization.k8s.io/microk8s-admin created
[sudo] password for prodgers:
Adding argument --authentication-token-webhook to nodes.
Failed to reach node.
HTTPSConnectionPool(host='10.0.0.233', port=25000): Max retries exceeded with url: /cluster/api/v1.0/configure (Caused by NewConnectionError('<urllib3.connection.VerifiedHTTPSConnection object at 0x7f49a9f827c0>: Failed to establish a new connection: [Errno 110] Connection timed out'))
prodgers@mini1:~$ microk8s enable dashboard
Infer repository core for addon dashboard
Enabling Kubernetes Dashboard
Infer repository core for addon metrics-server
Addon core/metrics-server is already enabled
Applying manifest
serviceaccount/kubernetes-dashboard created
service/kubernetes-dashboard created
secret/kubernetes-dashboard-certs created
secret/kubernetes-dashboard-csrf created
secret/kubernetes-dashboard-key-holder created
configmap/kubernetes-dashboard-settings created
role.rbac.authorization.k8s.io/kubernetes-dashboard created
clusterrole.rbac.authorization.k8s.io/kubernetes-dashboard created
rolebinding.rbac.authorization.k8s.io/kubernetes-dashboard created
clusterrolebinding.rbac.authorization.k8s.io/kubernetes-dashboard created
deployment.apps/kubernetes-dashboard created
service/dashboard-metrics-scraper created
deployment.apps/dashboard-metrics-scraper created
secret/microk8s-dashboard-token created

If RBAC is not enabled access the dashboard using the token retrieved with:

microk8s kubectl describe secret -n kube-system microk8s-dashboard-token

Use this token in the https login UI of the kubernetes-dashboard service.

In an RBAC enabled setup (microk8s enable RBAC) you need to create a user with restricted
permissions as shown in:
https://github.com/kubernetes/dashboard/blob/master/docs/user/access-control/creating-sample-user.md

prodgers@mini1:~$ microk8s kubectl describe secret -n kube-system microk8s-dashboard-token
Name:         microk8s-dashboard-token
Namespace:    kube-system
Labels:       <none>
Annotations:  kubernetes.io/service-account.name: default
              kubernetes.io/service-account.uid: c90b5ec2-cfc7-4c8d-95a5-a1a8469e8ee8

Type:  kubernetes.io/service-account-token

Data
====
ca.crt:     1123 bytes
namespace:  11 bytes
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6InlxNmdZTWlHRjFpb1FwZGxvN1BnSUFVOC05Y25SS2pTYnhxTmprcTlNRjAifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJtaWNyb2s4cy1kYXNoYm9hcmQtdG9rZW4iLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC5uYW1lIjoiZGVmYXVsdCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6ImM5MGI1ZWMyLWNmYzctNGM4ZC05NWE1LWExYTg0NjllOGVlOCIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDprdWJlLXN5c3RlbTpkZWZhdWx0In0.qdbyme-pbRE1CosGteCz6xGnvgNsWDwEBHzcoOcAS_2jmYYpLMGdaOCr2w9lqhmQxYTJqDbd5i7K_U5OfZ_sq4t1BeTl8XBNRLVsFEe09xuHmd3VD8ortRRtZ8a4takzkIB2TjAtZw2S39SjxOLcW8wDTAGFWTHTuZHlril1s5AIozkW6cPEF1Ome1zcF77gldE7PQLP3JA0g7PS0lXCm0-_rPEqaw48699EVf3_8zgRb3w4i48zwLrQQ49AIqz5VEeIN86sDbwHloYtTu-X3vGuLSTv30dgi3qWYt7tYyVvQaQ9BTwvi4vznetH0sFP4uAW6o3kIbTtIJJct_loBw
prodgers@mini1:~$ microk8s kubectl port-forward -n kube-system service/kubernetes-dashboard 10443:443
Forwarding from 127.0.0.1:10443 -> 8443
Forwarding from [::1]:10443 -> 8443



^Cprodgers@mini1:~$ microk8s kubectl get pods --all-namespaces
NAMESPACE     NAME                                         READY   STATUS    RESTARTS       AGE
kube-system   coredns-7745f9f87f-8wwrj                     1/1     Running   0              7h55m
kube-system   calico-kube-controllers-6c99c8747f-csggs     1/1     Running   0              7h55m
kube-system   calico-node-hjzkl                            1/1     Running   0              6h33m
kube-system   calico-node-c4sjx                            1/1     Running   0              6h15m
default       nginx-webserver-75947c547f-dzccc             1/1     Running   0              144m
kube-system   metrics-server-7747f8d66b-2r7n8              1/1     Running   0              15m
kube-system   calico-node-blnlk                            1/1     Running   1 (8m2s ago)   6h32m
kube-system   dashboard-metrics-scraper-5cb4f4bb9c-fpjnk   1/1     Running   0              7m31s
kube-system   kubernetes-dashboard-fc86bcc89-5hnsc         1/1     Running   0              7m33s
prodgers@mini1:~$ microk8s kubectl log kubernetes-dashboard-fc86bcc89-5hnsc
error: unknown command "log" for "kubectl"

Did you mean this?
	top
	logs
prodgers@mini1:~$ microk8s kubectl logs kubernetes-dashboard-fc86bcc89-5hnsc
Error from server (NotFound): pods "kubernetes-dashboard-fc86bcc89-5hnsc" not found
prodgers@mini1:~$ microk8s kubectl get all --all-namespaces
NAMESPACE     NAME                                             READY   STATUS    RESTARTS      AGE
kube-system   pod/coredns-7745f9f87f-8wwrj                     1/1     Running   0             8h
kube-system   pod/calico-kube-controllers-6c99c8747f-csggs     1/1     Running   0             8h
kube-system   pod/calico-node-hjzkl                            1/1     Running   0             6h37m
kube-system   pod/calico-node-c4sjx                            1/1     Running   0             6h20m
default       pod/nginx-webserver-75947c547f-dzccc             1/1     Running   0             148m
kube-system   pod/metrics-server-7747f8d66b-2r7n8              1/1     Running   0             20m
kube-system   pod/calico-node-blnlk                            1/1     Running   1 (12m ago)   6h37m
kube-system   pod/dashboard-metrics-scraper-5cb4f4bb9c-fpjnk   1/1     Running   0             12m
kube-system   pod/kubernetes-dashboard-fc86bcc89-5hnsc         1/1     Running   0             12m

NAMESPACE     NAME                                TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                  AGE
default       service/kubernetes                  ClusterIP   10.152.183.1     <none>        443/TCP                  8h
kube-system   service/kube-dns                    ClusterIP   10.152.183.10    <none>        53/UDP,53/TCP,9153/TCP   8h
default       service/nginx-webserver             NodePort    10.152.183.108   <none>        80:31980/TCP             144m
kube-system   service/metrics-server              ClusterIP   10.152.183.107   <none>        443/TCP                  20m
kube-system   service/kubernetes-dashboard        ClusterIP   10.152.183.66    <none>        443/TCP                  12m
kube-system   service/dashboard-metrics-scraper   ClusterIP   10.152.183.131   <none>        8000/TCP                 12m

NAMESPACE     NAME                         DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
kube-system   daemonset.apps/calico-node   3         3         3       3            3           kubernetes.io/os=linux   8h

NAMESPACE     NAME                                        READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   deployment.apps/coredns                     1/1     1            1           8h
kube-system   deployment.apps/calico-kube-controllers     1/1     1            1           8h
default       deployment.apps/nginx-webserver             1/1     1            1           148m
kube-system   deployment.apps/metrics-server              1/1     1            1           20m
kube-system   deployment.apps/dashboard-metrics-scraper   1/1     1            1           12m
kube-system   deployment.apps/kubernetes-dashboard        1/1     1            1           12m

NAMESPACE     NAME                                                   DESIRED   CURRENT   READY   AGE
kube-system   replicaset.apps/coredns-7745f9f87f                     1         1         1       8h
kube-system   replicaset.apps/calico-kube-controllers-6c99c8747f     1         1         1       8h
default       replicaset.apps/nginx-webserver-75947c547f             1         1         1       148m
kube-system   replicaset.apps/metrics-server-7747f8d66b              1         1         1       20m
kube-system   replicaset.apps/dashboard-metrics-scraper-5cb4f4bb9c   1         1         1       12m
kube-system   replicaset.apps/kubernetes-dashboard-fc86bcc89         1         1         1       12m
prodgers@mini1:~$ microk8s dashboard-proxy
Checking if Dashboard is running.
Infer repository core for addon dashboard
Waiting for Dashboard to come up.
Trying to get token from microk8s-dashboard-token
Waiting for secret token (attempt 0)
Dashboard will be available at https://127.0.0.1:10443
Use the following token to login:
eyJhbGciOiJSUzI1NiIsImtpZCI6InlxNmdZTWlHRjFpb1FwZGxvN1BnSUFVOC05Y25SS2pTYnhxTmprcTlNRjAifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJtaWNyb2s4cy1kYXNoYm9hcmQtdG9rZW4iLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC5uYW1lIjoiZGVmYXVsdCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6ImM5MGI1ZWMyLWNmYzctNGM4ZC05NWE1LWExYTg0NjllOGVlOCIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDprdWJlLXN5c3RlbTpkZWZhdWx0In0.qdbyme-pbRE1CosGteCz6xGnvgNsWDwEBHzcoOcAS_2jmYYpLMGdaOCr2w9lqhmQxYTJqDbd5i7K_U5OfZ_sq4t1BeTl8XBNRLVsFEe09xuHmd3VD8ortRRtZ8a4takzkIB2TjAtZw2S39SjxOLcW8wDTAGFWTHTuZHlril1s5AIozkW6cPEF1Ome1zcF77gldE7PQLP3JA0g7PS0lXCm0-_rPEqaw48699EVf3_8zgRb3w4i48zwLrQQ49AIqz5VEeIN86sDbwHloYtTu-X3vGuLSTv30dgi3qWYt7tYyVvQaQ9BTwvi4vznetH0sFP4uAW6o3kIbTtIJJct_loBw

^Cprodgers@mini1:~$</pre>

<img width="1557" alt="Screenshot 2023-06-17 at 7 01 37 PM" src="https://github.com/philipfromga/HomeLab/assets/24595071/a944eacc-dcba-4592-a7bf-da68254528c3">
