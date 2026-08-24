# Basic Kubernetes Cluster Setup For Local Dev

## Pre Requisites
- docker
- kubectl
- kind

## Build the images
```sh
cd app-code
./build-img.sh
```
## Create Kind Cluster

```sh
cd k8s
kind create cluster --config kind/config.yaml
```

## Add cilium
Since we have set disableDefaultCNI=true in kind/config.yaml we need to add cilium manually. This is required for the cluster to have a working CNI plugin.
```sh
helm repo add cilium https://helm.cilium.io/
helm repo update

helm install cilium cilium/cilium --version 1.20.0 --namespace=kube-system --set ipam.mode=kubernetes --set hubble.relay.enabled=true  --set hubble.ui.enabled=true --set operator.replicas=1
```

## Load images

```sh
kind load docker-image quote-backend --name kube-lab-cluster

# optionally pull these images locally first or else it will pull these from dockerhub
kind load docker-image nginx:alpine dpage/pgadmin4 bitnami/kubectl:latest percona/percona-postgresql-operator:2.6.0-ppg17.4-postgres percona/percona-postgresql-operator:2.6.0-ppg17.4-pgbackrest2.54.2 percona/percona-postgresql-operator:2.6.0-ppg17.4-pgbouncer1.24.0 --name kube-lab-cluster
```

## Add Crossplane
[Refer crossplane.md](k8s/platform-services/crossplane/crossplane.md)

This uses a `bootstrap.sh` script to set up in three stages:
1. `01-providers`: Installs the Helm Provider and Functions.
2. `02-infrastructure`: Uses the Helm Provider to install Percona Operator, NGINX Ingress, and Argo CD.
3. `03-apis`: Installs Custom APIs (XRDs and Compositions).

## Deploy the apps

```sh
cd k8s/overlays/local
kubectl apply -k .
```

## Access the apps
- Traefik dashboard: http://traefik.localhost:8001/dashboard/
- Frontend: http://quote-app.localhost:8080/frontend/
- Backend: http://quote-app.localhost:8080/backend/api/quotes/random
- PgAdmin: http://localhost:8080/pgadmin

