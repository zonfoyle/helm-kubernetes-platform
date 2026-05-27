# Helm Kubernetes Platform

A Helm based Kubernetes platform project built to better understand how reusable deployments, scalable application management, and Kubernetes templating work in real environments.

This project focuses on simplifying Kubernetes application deployments using Helm charts while keeping infrastructure organized, reusable, and easier to manage across environments.

Instead of manually applying multiple Kubernetes YAML files one by one, Helm provides a cleaner deployment workflow through templating, centralized configuration, and release management.

The platform deploys a Flask application into Kubernetes with ConfigMaps, Services, Deployments, and Horizontal Pod Autoscaling managed through Helm.

---

## Project Overview

This project includes:

- Helm chart based Kubernetes deployments
- Flask application running inside Kubernetes
- Kubernetes Deployments and Services
- ConfigMap driven application configuration
- Horizontal Pod Autoscaler (HPA)
- Helm release management
- Local Kubernetes cluster deployment
- Reusable Kubernetes templates using Helm

The goal of the project was to better understand how Helm improves Kubernetes application deployment workflows and infrastructure organization.

---

## Architecture

```text
Helm Chart
     |
     v
Kubernetes Resources
     |
     +--> Deployment
     +--> Service
     +--> ConfigMap
     +--> Horizontal Pod Autoscaler
     |
     v
Flask Application
```

---

## Tech Stack

- Python
- Flask
- Docker
- Kubernetes
- Helm
- YAML
- Kind

---

## Features

- Helm chart based application deployment
- Reusable Kubernetes templates
- Centralized configuration using `values.yaml`
- Flask API deployed inside Kubernetes
- ConfigMap integration
- Horizontal Pod Autoscaler configuration
- Kubernetes Service exposure
- Local Kubernetes cluster orchestration with Kind
- Helm release installation and management

---

## Project Structure

```text
helm-kubernetes-platform/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── chart/
│   └── flask-platform/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── configmap.yaml
│           └── hpa.yaml
│
├── screenshots/
│
└── README.md
```

---

## Setup Instructions

### Clone the Repository

```bash
git clone <your-repo-url>
cd helm-kubernetes-platform
```

---

### Build the Docker Image

```bash
docker build -t zonfoyle/helm-kubernetes-platform:latest .
```

---

### Create the Kubernetes Cluster

```bash
kind create cluster --name helm-platform
```

---

### Load the Docker Image into Kind

```bash
kind load docker-image zonfoyle/helm-kubernetes-platform:latest --name helm-platform
```

---

### Validate the Helm Chart

```bash
helm lint chart/flask-platform
helm template flask-platform chart/flask-platform
```

---

### Install the Helm Release

```bash
helm install flask-platform chart/flask-platform
```

---

### Verify Kubernetes Resources

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get hpa
```

---

## Access the Application

### Port Forward the Flask Service

```bash
kubectl port-forward service/helm-kubernetes-platform-service 8082:5000
```

Open:

```text
http://localhost:8082
```

---

### Health Check Endpoint

Open:

```text
http://localhost:8082/health
```

---

## Helm Commands

### List Helm Releases

```bash
helm list
```

### Upgrade the Helm Release

```bash
helm upgrade flask-platform chart/flask-platform
```

### Uninstall the Helm Release

```bash
helm uninstall flask-platform
```

---

## Screenshots

### Flask Application Response

Shows the Flask application successfully responding inside the Kubernetes environment.

---

### Health Check Endpoint

Shows the application health endpoint responding successfully.

---

### Kubernetes Deployments, Services, and HPA

Shows active Kubernetes deployments, pods, services, and Horizontal Pod Autoscaler resources managed through Helm.

---

### Helm Release Management

Shows the Helm chart successfully installed and deployed inside the Kubernetes cluster.

---

## What I Learned

This project helped me better understand how Helm simplifies Kubernetes deployments through reusable templates and centralized configuration management.

One of the biggest takeaways was learning how Helm reduces repetitive Kubernetes configuration by allowing infrastructure components to be parameterized and reused through `values.yaml`.

I also got more comfortable working with Kubernetes Deployments, Services, ConfigMaps, and Horizontal Pod Autoscalers while understanding how Helm manages application releases inside a cluster.

Another important part of the project was learning how deployment workflows become easier to maintain when infrastructure is organized into reusable charts instead of manually managing large sets of YAML files.

Working through Helm validation, release installation, Kubernetes troubleshooting, and service communication also helped reinforce my understanding of Kubernetes orchestration workflows.

---

## Future Improvements

- Add Ingress configuration
- Add Prometheus and Grafana monitoring
- Add multi-environment Helm values files
- Add CI/CD deployment automation
- Add persistent storage support
- Deploy to a cloud Kubernetes provider
- Add secrets management
- Add production ready scaling policies

---

## Author

Zonique Foyle