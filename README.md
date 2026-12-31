# Skyline Airport Operations on Kubernetes

A single-tier web app that puts a whole airport on one screen. Track flights, open and close gates, watch parking fill up and keep an eye on security queues, all from one live-style dashboard.

Behind it is a lightweight Nginx container, running as two replicas on a Kubernetes cluster built with kind. The dashboard uses sample data held in the browser, so a refresh gives you a fresh start.

## Architecture: from browser to pod

```mermaid
flowchart TB
    U[Browser] -->|:30080| H[Host machine]
    H -->|port mapping| N[kind control-plane<br>NodePort 30080]

    subgraph K[kind cluster: 1 control-plane, 2 workers]
        N --> S[Service<br>airport-app]
        S --> P1[Pod 1<br>Nginx]
        S --> P2[Pod 2<br>Nginx]
    end
```

## Built with

- HTML, CSS and JavaScript
- Nginx
- Docker
- Kubernetes (Deployment and NodePort Service)
- kind

## What Kubernetes takes care of

- Two replicas, so one pod can fail while the other keeps serving
- Health checks: traffic goes only to ready pods, and unresponsive containers are restarted
- CPU and memory limits, so the app stays within its share
- NodePort `30080`, mapped to the host in `kind-config.yaml`

## Project structure

```
.
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── Dockerfile
├── index.html
└── kind-config.yaml
```

## Prerequisites

You need Git, Docker, kubectl and kind. For any operating system, follow the official guides:

- [Install Docker](https://docs.docker.com/get-started/get-docker/)
- [Install kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Install kind](https://kind.sigs.k8s.io/docs/user/quick-start/)

The commands below are a quick option for Ubuntu on x86_64.

**Git and Docker**

```bash
sudo apt update
sudo apt install -y git curl docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

Refresh your group membership so you can run Docker without `sudo` (or log out and log back in):

```bash
newgrp docker
```

**kubectl**

```bash
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
```

**kind**

```bash
curl -Lo kind https://github.com/kubernetes-sigs/kind/releases/latest/download/kind-linux-amd64
sudo install -m 0755 kind /usr/local/bin/kind
```

## Ready for take-off

```bash
git clone https://github.com/NayefAhmed-23/Airport-management-k8s.git
cd Airport-management-k8s

# 1. Create the cluster
kind create cluster --config kind-config.yaml

# 2. Build the image and load it into the cluster
docker build -t airport-app:v1 .
kind load docker-image airport-app:v1

# 3. Deploy
kubectl apply -f k8s/
kubectl rollout status deployment/airport-app
```

Open `http://localhost:30080`. On a cloud server such as AWS EC2, use `http://<public-ip>:30080` and allow port `30080` in the security group.

## Useful commands

```bash
kubectl get pods -o wide
kubectl get svc airport-app
kubectl logs deployment/airport-app
```

## Clean up

```bash
kind delete cluster
```
