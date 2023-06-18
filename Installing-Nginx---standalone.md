<pre lang=bash>prodgers@mini1:~$ microk8s kubectl create deployment nginx-webserver --image=nginx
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

<img width="1560" alt="Screenshot 2023-06-17 at 6 12 59 PM" src="https://github.com/philipfromga/HomeLab/assets/24595071/50dec76c-12e7-42eb-a304-3d38ae11700b">


now remove the pod

<pre lang=shell>prodgers@mini1:~$ microk8s kubectl get pods
NAME                               READY   STATUS    RESTARTS   AGE
nginx-webserver-75947c547f-dzccc   1/1     Running   0          179m
prodgers@mini1:~$ microk8s kubectl delete pod nginx-webserver-75947c547f-dzccc
pod "nginx-webserver-75947c547f-dzccc" deleted
prodgers@mini1:~$</pre>