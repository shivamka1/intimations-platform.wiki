- Setup databases (cass, mysql) and middleware on your host machine

- Start minikube cluster
```
$ minikube --vm-driver=virtualbox start
```

- Enable ingress on minikube
```
$ minikube addons enable ingress
```

- Connect docker api to minikube docker instance
```
$ eval $(minikube -p minikube docker-env)
```

- Publish docker images
```
$ sbt docker:publishLocal -Ddocker.username=codingkapoor -Ddocker.registry=index.docker.io
```

- Create secrets
```
$ kubectl -n intimations create secret generic intimations-mysql-secret --from-literal=username=codingkapoor --from-literal=password=codingkapoor
$ kubectl -n intimations create secret generic intimations-application-secret --from-literal=secret="$(openssl rand -base64 48)"

// to delete
$ kubectl delete secret intimations-mysql-secret
$ kubectl delete secret intimations-application-secret
```

- Create roles and role bindings
```
$ kubectl apply -f deploy/k8s/rbac.yaml
```

- Create cassandra endpoints and cluster ip service
```
$ kubectl apply -f deploy/k8s/cassandra-endpoints.yaml
$ kubectl apply -f deploy/k8s/cassandra-cluster-ip-service.yaml
```

- Create kafka endpoints and cluster ip service
```
$ kubectl apply -f deploy/k8s/kafka-endpoints.yaml
$ kubectl apply -f deploy/k8s/kafka-cluster-ip-service.yaml
```

- Create mysql endpoints and cluster ip service
```
$ kubectl apply -f deploy/k8s/mysql-endpoints.yaml
$ kubectl apply -f deploy/k8s/mysql-cluster-ip-service.yaml
```

- Create service deployements and pertaining cluster ip services
```
$ kubectl apply -f deploy/k8s/employee-deployment.yaml
$ kubectl apply -f deploy/k8s/employee-cluster-ip-service.yaml

$ kubectl apply -f deploy/k8s/passwordless-deployment.yaml
$ kubectl apply -f deploy/k8s/passwordless-cluster-ip-service.yaml

$ kubectl apply -f deploy/k8s/notifier-deployment.yaml
$ kubectl apply -f deploy/k8s/notifier-cluster-ip-service.yaml

$ kubectl apply -f deploy/k8s/holiday-deployment.yaml
$ kubectl apply -f deploy/k8s/holiday-cluster-ip-service.yaml

// to delete
$ kubectl delete -f deploy/k8s/employee-deployment.yaml
$ kubectl delete -f deploy/k8s/passwordless-deployment.yaml
$ kubectl delete -f deploy/k8s/notifier-deployment.yaml
$ kubectl delete -f deploy/k8s/holiday-deployment.yaml
```

- Create ingress service
```
$ kubectl apply -f deploy/k8s/ingress-service.yaml
```