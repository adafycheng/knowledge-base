# Kuebenetes

## Installation

### Docker Engine

* [Install Docker Engine](https://docs.docker.com/engine/install/)

* Test

```shell
docker run hello-world
```

#### Linux

* Start Docker service in Linux

```shell
sudo service docker start
```

* [Post-installation steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/)

### kubectl

> `kubectl` is a command line tool for communicating witha Kubernetes cluster's control plan, using the Kubernetes API.

* [Install kubectl](https://kubernetes.io/docs/tasks/tools/)
* Test

```shell
kubectl version --client

kubectl version --client --output=yaml
```

### Minikube

> `Minikube` is local Kubernetes, focusing on making it easy to learn and develop for Kubernetes.

* [Install Minikube](https://kubernetes.io/docs/tasks/tools/)

* Update Kubernets Context

```shell
kubectl config use-context minikube
```

* View Current Context

```shell
kubectl config view --minify
```

* Start cluster

```shell
minikube start
```

* Get cluster information

```shell
kubectl get po -A
```

* Open the Kubernetes dashboard within the minikube cluster

```shell
minikube dashboard
```

### Helm

> `Helm` is the package manager for kkubernetes.

* [Install Helm](https://helm.sh/docs/)

## AWS EKS (Amazon Elastic Kubernetes Service)

* SSO Login

```shell
export PROFILE_NAME=dev
aws sso login --profile $PROFILE_NAME
```

* List all clusters using AWS CLI

```shell
export CLUSTER_NAME=`aws eks list-clusters --profile $PROFILE_NAME | jq -r '.clusters[0]'`
```

* Update Kubenetes Configurations

```shell
export CONTEXT_NAME=$CLUSTER_NAME-context
export AWS_REGION=eu-west-2

aws eks update-kubeconfig --name $CLUSTER_NAME --region $AWS_REGION --profile $PROFILE_NAME --alias $CONTEXT_NAME
```

* View All Kubenetes Configurations

```shell
kubectl config view
```

* View Current Kubenetes Configurations

```shell
kubectl config view --minify
```

* Display Current Context

```shell
kubectl config current-context
```

* Get all deployments and pods
  * With AWS VPN connected, get deployments and pods using `kubectl` command.

```shell
export NAMESPACE=oab
kubectl config use-context $CLUSTER_NAME-context
kubectl get deployments -n $NAMESPACE
kubectl get pods -n $NAMESPACE
```

* Check identity and auth

```shell
aws sts get-caller-identity --profile $PROFILE_NAME
kubectl describe configmap aws-auth -n kube-system
```