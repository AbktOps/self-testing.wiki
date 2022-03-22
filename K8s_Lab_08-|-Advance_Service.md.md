**K8s Lab 08**
***


**In this lab we will deploy a few of microservices in the Kubernetes cluster using Services:**


## Before You Begin

## Pre-requisites

* Pod

## Steps
```
The instructions below walk you through deploying the services of the pod. They describe how to:

 Create a namespace
 Headless Service
 ExternalName Service
 Clean up all the services and deployments.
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
## Headless 
Let's expose the application via Headless service.

### Let's create the deployment for the application with four pods

```
    
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1-deployment
  labels:
    env: stg
spec:
  replicas: 4
  selector:
    matchLabels:
      env: stg
  template:
     metadata:
       name: app1
       labels:                 
         env: stg       
     spec:
       containers:              
       - name: app1-http
         image: busybox
         command: ['sh','-c', 'echo "<html><h1>Hello this is Application1</h1>" > index.html && /bin/httpd -p 9000 -f']
         ports:                 
         - containerPort: 9000
           protocol: TCP
      
```
Save the above manifest as app1.yaml

Now create the deployment of application1 by following command
```
kubectl apply  -f app1.yaml
```

### Create the normal service to expose the above application

```
kind: Service              
apiVersion: v1
metadata:
  name: application-normal-service
spec:
  ports:
  - port: 81
    targetPort: 9000      
  selector:
    env: stg
```
Save the above manifest as normal-service.yaml

Now create the normal service by following command
```
kubectl apply  -f normal_service.yaml
```

### Create the headless service to expose the above application

```
kind: Service              
apiVersion: v1
metadata:
  name: application-headless-service
spec:
  clusterIP: None
  ports:
  - port: 82
    targetPort: 9000      
  selector:
    env: stg
```
Save the above manifest as headless_service.yaml

Now create the headless service by following command
```
kubectl apply  -f headless_service.yaml
```

### Verify the exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                               READY   STATUS    RESTARTS   
app1-deployment-67d7d498fd-74hc4   1/1     Running   0          
app1-deployment-67d7d498fd-kwnqv   1/1     Running   0          
app1-deployment-67d7d498fd-p67fm   1/1     Running   0          
app1-deployment-67d7d498fd-r9klw   1/1     Running   0          
  
```

Check the service to access the applications
```
kubectl get svc
```
Output will be like
```
NAME                           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   
application-headless-service   ClusterIP   None            <none>        82/TCP    
application-normal-service     ClusterIP   10.100.159.72   <none>        81/TCP            
```

Now that its all running, deploy a Pod and execute a few commands to test.
```
kubectl run  --rm utils -it --image tutum/dnsutils bash
If you don't see a command prompt, try pressing enter.
root@utils:/# 
```
Lets run nslookup on each service to see what DNS entries exist. If we nslookup application-normal-service one DNS entry and IP is returned, where nslookup application-headless-service returns the list of associated Pod IPs with the service DNS.

Output will be like 
```
root@utils:/# nslookup application-normal-service  
Server:		10.100.0.10
Address:	10.100.0.10#53

Name:	application-normal-service.headless.svc.cluster.local
Address: 10.100.159.72
```
```
root@utils:/# nslookup application-headless-service
Server:		10.100.0.10
Address:	10.100.0.10#53

Name:	application-headless-service.headless.svc.cluster.local
Address: 172.31.15.72
Name:	application-headless-service.headless.svc.cluster.local
Address: 172.31.3.56
Name:	application-headless-service.headless.svc.cluster.local
Address: 172.31.25.251
Name:	application-headless-service.headless.svc.cluster.local
Address: 172.31.26.202
```

## ExternalName
Creating an ExternalName Service
```
apiVersion: v1
kind: Service
metadata:
 name: external-service
spec:
 type: ExternalName
 externalName: www.opstree.com
 ports:
 - port: 80

```
Save the above manifest as externalname_service.yaml

Now create the externalName service by following command
```
kubectl apply  -f externalname_service.yaml
```

### Verify the ExternalName service
Check the service 
```
kubectl get svc
```
Output will be like
```
NAME                           TYPE           CLUSTER-IP      EXTERNAL-IP          PORT(S)   
external-service               ExternalName   <none>          www.opstree.com      80/TCP               
```
Now that its all running, deploy a Pod and execute a few commands to test.
```
kubectl run  --rm utils -it --image tutum/dnsutils bash
If you don't see a command prompt, try pressing enter.
root@utils:/# 
```
Lets run nslookup on the service external-service  to see what DNS entries exist. And curl the service external-service, see what's the content will serve.

Output will be like 
```
root@util:/# nslookup external-service
Server:		10.100.0.10
Address:	10.100.0.10#53

external-service.headless.svc.cluster.local	canonical name = www.opstree.com.
www.opstree.com	canonical name = opstree.com.
Name:	opstree.com
Address: 23.229.242.195
```
```
root@util:/# curl external-service
<!DOCTYPE html>
<html>
<head>
<title>Coming Soon</title>
<meta http-equiv="content-type" content="text/html; charset=utf-8" >
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style type="text/css">
body {
  /*background: linear-gradient(90deg, white, gray);*/
  background-color: #eee;
}
...
```


## Cleanup

Delete all the services by following command
```
kubectl delete -f headless_service.yaml -f normal-service.yaml -f externalname_service.yaml
```

Delete the deployment by following command
```
kubectl delete -f app1.yaml 
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
