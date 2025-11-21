# Docker & Kubernetes Deployment

## Description
This repository includes projects for containerizing applications using Docker and orchestrating them with Kubernetes.

## Prerequisites
- Docker installed
- Kubernetes (Minikube or kubectl)

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/docker-kubernetes.git
   cd docker-kubernetes
   ```
2. Build Docker image:
   ```bash
   docker build -t myapp:latest .
   ```
3. Run container:
   ```bash
   docker run -p 8080:8080 myapp:latest
   ```
4. Deploy to Kubernetes:
   ```bash
   kubectl apply -f deployment.yaml
   ```

## Usage
Check each folder for Dockerfiles and Kubernetes manifests.
