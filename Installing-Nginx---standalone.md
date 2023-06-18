<ore lang=bash>prodgers@mini1:~$ microk8s kubectl create deployment nginx-webserver --image=nginx
deployment.apps/nginx-webserver created
prodgers@mini1:~$ microk8s kubectl get pods
NAME                               READY   STATUS    RESTARTS   AGE
nginx-webserver-75947c547f-dzccc   1/1     Running   0          24s
prodgers@mini1:~$ microk8s kubectl expose deployment nginx-webserver --type="NodePort" --port 80
service/nginx-webserver exposed
prodgers@mini1:~$ microk8s kubectl get svc nginx-webserver
NAME              TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
nginx-webserver   NodePort   10.152.183.108   <none>        80:31980/TCP   37s
prodgers@mini1:~$</pre>

