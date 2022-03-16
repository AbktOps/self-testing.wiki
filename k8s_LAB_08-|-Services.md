**K8s Lab 07**
***


**In this lab we will deploy a few of microservices in the Kubernetes cluster using Services:**


## Before You Begin

## Pre-requisites

* Pod

## Steps
```
The instructions below walk you through deploying the services of the pod. They describe how to:

 Create a namespace
 ClusterIP
 NodePort
 LoadBalancer
 Clean up all the services and pods.
```

### Create a namespace

Create a namespace with your team name and provide these labels, environment=dev, managed-by=devops running the following command:
```bash
kubectl create namespace team1
```
```bash
kubectl label namespaces team1 environment=dev managed-by=devops --overwrite=true
```
Check if the namespace is created:
```bash
kubectl describe ns team1
```

Now switch into the  namespace team1

```
kubectl config set-context $(kubectl config current-context) --namespace=team1
```
## ClusterIP
Let's expose the application to internally via ClusterIP.

### Let's create the pod for the application

```
apiVersion: v1
kind: Pod
metadata:
  name: app1
  labels:                 
    env: stg       
spec:
  containers:              
  - name: app1-http
    image: busybox
    command: ['sh','-c', 'echo "<html><h1>Hello this is App1</h1>" > index.html && /bin/httpd -p 9000 -f']
    ports:                 
    - containerPort: 9000
      protocol: TCP
```
Save the above manifest as app1.yaml

Now create the application1 by following command
```
kubectl apply  -f app1.yaml
```

### Create the service(type ClusterIP) to expose the above application

```
kind: Service              
apiVersion: v1
metadata:
  name: application-service-clusterip
spec:
  type: ClusterIP
  ports:
  - port: 81
    targetPort: 9000      
  selector:
    env: stg
```
Save the above manifest as cluster_ip.yaml
Now create the service type ClusterIP by following command
```
kubectl apply  -f cluster_ip.yaml
```
### Verify the exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                         READY   STATUS    RESTARTS   
app1                         1/1     Running   0          
```
Check the ClusterIP  to access the applications
```
kubectl get svc
```
Output will be like
```
NAME                            TYPE        CLUSTER-IP         PORT(S)        
application-service-clusterip   ClusterIP   10.100.49.140         81/TCP         
```
Now, excess the any of the node and hit(http://clusterip:81).
Output will be like 
```
<html><h1>Hello this is App1</h1>
```


## NodePort
Now, Let's expose the application to public via service type NodePort.

### Let's create the pod for the application

```
apiVersion: v1
kind: Pod
metadata:
  name: application
  labels:                 
    env: staging       
spec:
  containers:              
  - name: application-http
    image: busybox
    command: ['sh','-c', 'echo "<html><h1>Hello this is Application</h1>" > index.html && /bin/httpd -p 9000 -f']
    ports:                 
    - containerPort: 9000
      protocol: TCP
```
Save the above manifest as application.yaml

Now create the application by following command
```
kubectl apply  -f application.yaml
```

### Create the service(type NodePort) to expose the above  application

```
kind: Service              
apiVersion: v1
metadata:
  name: application-service-nodeport
spec:
  type: NodePort          
  ports:
  - port: 80
    targetPort: 9000      
    nodePort: 31080
  selector:
    env: staging
```
Save the above manifest as nodeport.yaml
Now create the service type nodeport by following command
```
kubectl apply  -f nodeport.yaml
```
### Verify the exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                                 READY   STATUS    RESTARTS   
application                         1/1     Running   0                    
```
Check the External IP to access the applications
```
kubectl get svc
```
Output will be like
```
NAME                           TYPE           CLUSTER-IP         PORT(S)        
application-service-nodeport   NodePort       10.100.178.75      80:31080/TCP   
```

For access the application pick the nodeip and hit(http://nodeip:31080) on the browser

Output will be like
```
Hello this is Application
```
### Note
```
 To access the service from the internet, you can use the public IP address of any worker node that was assigned during cluster creation
```

## LoadBalancer
Now, Let's expose the application to public via another method which is LoadBalancer.

### Let's create the pod for the two application

```
apiVersion: v1
kind: Pod
metadata:
  name: application1
  labels:                 
    env: qa       
spec:
  containers:              
  - name: application1-http
    image: busybox
    command: ['sh','-c', 'echo "<html><h1>Hello this is Application1</h1>" > index.html && /bin/httpd -p 9000 -f']
    ports:                 
    - containerPort: 9000
      protocol: TCP
```
Save the above manifest as application1.yaml

Now create the application1 by following command
```
kubectl apply  -f application1.yaml
```
For second application

```
apiVersion: v1
kind: Pod
metadata:
  name: application2
  labels:                 
    env: qa       
spec:
  containers:              
  - name: application2-http
    image: busybox
    command: ['sh','-c', 'echo "<html><h1>Hello this is Application2</h1>" > index.html && /bin/httpd -p 9000 -f']
    ports:                 
    - containerPort: 9000
      protocol: TCP
```
Save the above manifest as application2.yaml

Now create the application2 by following command
```
kubectl apply  -f application2.yaml
```
### Create the service(type LoadBalancer) to expose the above two application

```
kind: Service              
apiVersion: v1
metadata:
  name: application-service-lb
spec:
  type: LoadBalancer          
  ports:
  - port: 80
    targetPort: 9000      
  selector:
    env: qa
```
Save the above manifest as service_lb.yaml
Now create the service type loadbalancer by following command
```
kubectl apply  -f service_lb.yaml
```
### Verify the exposed services
Check the both application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                                 READY   STATUS    RESTARTS   
application1                         1/1     Running   0          
application2                         1/1     Running   0          
```
Check the loadbalancer url to access the applications
```
kubectl get svc
```
Output will be like
```
NAME                     TYPE           CLUSTER-IP       EXTERNAL-IP                                                               PORT(S)        
application-service-lb   LoadBalancer   10.100.201.204   a4c119f4280494f668ffdb3218288b6f-1207453808.us-east-1.elb.amazonaws.com   80:30364/TCP   
```
### Note
You will get the loadbalancer with different url.
Wait for 5mins then after hit the url on your browser.

Output will be like
```
Hello this is Application1
```
or 
```
Hello this is Application2
```

Hit the url multiple times, you will get the both result beacuse loadbalancer will balance the request between both application.

### Limitations of Service(Type LoadBalancer)
```
We cannot configure the load balancer to terminate https traffic, 
do virtual hosts or path-based routing, so we can’t use a single load balancer to
proxy to multiple services.
```

## Cleanup

Delete all the services by following command
```
kubectl delete -f cluster_ip.yaml -f nodeport.yaml -f service_lb.yaml
```

Delete all the pods by following command
```
kubectl delete -f app1.yaml -f application1.yaml -f application2.yaml -f application.yaml
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
