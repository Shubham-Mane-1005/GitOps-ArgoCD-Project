
# GitOps-Based Kubernetes Application Deployment using ArgoCD

## Project Overview

This project implements a GitOps-based CI/CD workflow using Docker, Kubernetes, and ArgoCD.

The main goal is:
"All deployments happen through Git changes. No manual kubectl changes in production."

## Architecture

Developer
   |
   v
GitHub Repository
   |
   v
ArgoCD
   |
   v
Kubernetes Cluster (Minikube)
   |
   v
Application Pod


## Technologies Used

- Docker
- Kubernetes
- Minikube
- ArgoCD
- GitHub
- YAML


## Features

- Containerized Flask application
- Docker image build and push
- Kubernetes Deployment
- Kubernetes Service
- GitOps workflow using ArgoCD
- Automatic synchronization
- Self-healing deployment


## Project Structure


GitOps-ArgoCD-Project
|
|-- app
| |-- app.py
| |-- Dockerfile
|
|-- k8s
| |-- deployment.yaml
| |-- service.yaml
|
|-- README.md



## Deployment Flow

1. Developer changes application code

2. Docker image is created


docker build -t image-name .


3. Image pushed to Docker Hub

4. Kubernetes manifests stored in GitHub

5. ArgoCD monitors Git repository

6. ArgoCD automatically deploys changes to Kubernetes


## Run Application

Check pods:


kubectl get pods


Check service:


kubectl get svc



## ArgoCD

Check ArgoCD application:


kubectl get applications -n argocd



Application Status:

- Sync: Synced
- Health: Healthy


## Author

Shubham Mane

नंतर:

git add README.md
git commit -m "add project documentation"
git push

README मुळे GitHub repo professional दिसेल 🔥

sagl ekach file mashe de ki redme madhla

हो शुभम 👍 हे पूर्ण एकाच README.md file मध्ये copy-paste कर:

# GitOps-Based Kubernetes Application Deployment using ArgoCD

## Project Overview

This project implements a GitOps-based CI/CD workflow using Docker, Kubernetes, and ArgoCD.

The objective is to automate application deployment using GitOps principles:

"No manual kubectl changes in production. All deployments happen through Git repository updates."

---

## Architecture

Developer  
↓  
GitHub Repository  
↓  
ArgoCD  
↓  
Kubernetes Cluster (Minikube)  
↓  
Application Pod


---

## Technologies Used

- Docker
- Kubernetes
- Minikube
- ArgoCD
- GitHub
- YAML
- Flask


---

## Project Structure


GitOps-ArgoCD-Project
│
├── app
│ ├── app.py
│ ├── requirements.txt
│ └── Dockerfile
│
├── k8s
│ ├── deployment.yaml
│ └── service.yaml
│
└── README.md


---

## Application Details

The application is a Flask based web application.

Application Response:


GitOps ArgoCD Deployment Successful


---

# Implementation Steps

## 1. Dockerization

Created Dockerfile and containerized the application.

Build Docker image:


docker build -t shubhmane254/gitops-app:v1 .


Push image:


docker push shubhmane254/gitops-app:v1


---

## 2. Kubernetes Deployment

Created Kubernetes resources:

- Deployment
- Service


Apply manifests:


kubectl apply -f k8s/



Check pods:


kubectl get pods



Check service:


kubectl get svc


---

## 3. Minikube Setup

Start Kubernetes cluster:


minikube start


Verify cluster:


kubectl get nodes


---

## 4. ArgoCD Setup

Create namespace:


kubectl create namespace argocd



Install ArgoCD:


kubectl apply -n argocd
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml



Check ArgoCD pods:


kubectl get pods -n argocd


---

## 5. GitOps Workflow

Flow:

1. Developer changes application code

2. Docker image is updated

3. Kubernetes YAML updated in GitHub

4. ArgoCD detects Git changes

5. ArgoCD automatically syncs deployment

6. Kubernetes updates application


---

## ArgoCD Application Status

Application:


gitops-app


Status:


Sync Status: Synced
Health Status: Healthy


---

## Testing Application

Port forward:


kubectl port-forward pod/<pod-name> 5000:5000


Test:


curl localhost:5000


Expected:


GitOps ArgoCD Deployment Successful


---

## Benefits of GitOps

- Automated deployments
- Version controlled infrastructure
- Easy rollback
- No manual production changes
- Self healing deployment


---

## Author

Shubham Mane
