**K8s Lab 09**
***


**In this lab we will deploy a few of microservices in the Kubernetes cluster and expose publicly via Ingress**


## Before You Begin

## Pre-requisites

* Ingress Controller

## Note
In this lab we will understand the Ingress via Nginx

## Steps
```
The instructions below walk you through deploying the Ingress. They describe how to:

 Create a namespace
 Verify the Ingress Controller
 Ingress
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
## Verify the Ingress Controller 
```
kubectl get po -n ingress-nginx
```
Output will be like
```
NAME                                        READY   STATUS      RESTARTS   
ingress-nginx-admission-create-b779d        0/1     Completed   0          
ingress-nginx-admission-patch-qjlbh         0/1     Completed   0          
ingress-nginx-controller-54d8b558d4-slqjm   1/1     Running     0          

```
### Let's create the deployment for the application 

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-app
spec:
  selector:
    matchLabels:
      env: stg
  replicas: 3
  template:
    metadata:
      labels:
        env: stg
    spec:
      containers:
      - name: hello
        image: "gcr.io/google-samples/hello-app:2.0"
      
```
Save the above manifest as deploy.yaml

Now create the deployment of application by following command
```
kubectl apply  -f deploy.yaml
```

### Create the normal service to expose the above application

```
apiVersion: v1
kind: Service
metadata:
  name: normal-service
  labels:
    env: stg
spec:
  type: ClusterIP
  selector:
    env: stg
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
```
Save the above manifest as normal_service.yaml

Now create the normal service by following command
```
kubectl apply  -f normal_service.yaml
```

### Create the Ingress to expose the above application
Replace the name team1 with your team name in the below host section in the manifest file.

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hello-app-ingress
spec:
  ingressClassName: nginx
  rules:
  - host: "team1.apps.nitishninja.tk"
    http:
      paths:
        - pathType: Prefix
          path: "/"
          backend:
            service:
              name: normal-service
              port:
                number: 80
```
Save the above manifest as ingress.yaml

Now create the Ingress by following command
```
kubectl apply  -f ingress.yaml
```

### Verify the exposed services
Check the application's pod status
```
kubectl get pod
```
Output will be like
```
NAME                         READY   STATUS    RESTARTS   
hello-app-78f957775f-n7gsd   1/1     Running   0          
hello-app-78f957775f-vfh7r   1/1     Running   0          
hello-app-78f957775f-wph2f   1/1     Running   0 
```

Check the service to access the applications
```
kubectl get svc
```
Output will be like
```
NAME                    TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
service/normal-service   ClusterIP   10.100.248.157   <none>        80/TCP    3h13m
           
```
Check the Ingress to access the applications
```
kubectl get ingress
```
Output will be like
```
NAME                                     CLASS   HOSTS                                                ADDRESS                                                                  PORTS   
ingress.networking.k8s.io/hello-app-ingress   nginx   app1.apps.nitishninja.tk,team1.apps.nitishninja.tk   a64337eebf159420e97fe355ebf4fea3-528428697.us-east-1.elb.amazonaws.com   80      

           
```
Now that its all running, curl or hit on the browser domain name which you have mention in the Ingress manifest.
```
curl team1.apps.nitishninja.tk
```

Output will be like 
```
Hello, world!
Version: 2.0.0
Hostname: hello-app-78f957775f-vfh7r
```

## Cleanup

Delete the service by following command
```
kubectl delete -f normal_service.yaml
```
Delete  the Ingress by following command
```
kubectl delete -f ingress.yaml
```
Delete the deployment by following command
```
kubectl delete -f deploy.yaml 
```

Switch from the current namespaces to any other and delete the namespace which we have created above team1
```
kubectl config set-context $(kubectl config current-context) --namespace=default

kubectl delete ns team1
```
