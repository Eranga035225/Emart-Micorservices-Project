# Emart Microservices Project - DevOps Documentation

A comprehensive microservices-based e-commerce application with containerized deployment, CI/CD pipeline integration, and Kubernetes orchestration. This project demonstrates a complete DevOps workflow for a scalable multi-tier application.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Local Deployment](#local-deployment)
- [Docker & Containerization](#docker--containerization)
- [Kubernetes Deployment](#kubernetes-deployment)
- [CI/CD Pipeline](#cicd-pipeline)
- [Infrastructure Setup](#infrastructure-setup)
- [Monitoring & Troubleshooting](#monitoring--troubleshooting)
- [Development Workflow](#development-workflow)
- [Project Structure](#project-structure)
- [Security Best Practices](#security-best-practices)
- [Additional Resources](#additional-resources)

---

## 🎯 Project Overview

Emart is a distributed e-commerce platform built with modern microservices architecture. The project includes:

- **Frontend**: Angular-based SPA
- **APIs**: Node.js and Java Spring Boot services
- **Databases**: MongoDB and MySQL
- **Orchestration**: Kubernetes with Helm charts
- **CI/CD**: Jenkins pipeline
- **Load Balancing**: Nginx reverse proxy

This project is a complete DevOps implementation showcasing containerization, orchestration, and automated deployment pipelines.

---

## 🏗️ Architecture

### Microservices Components

```
┌─────────────────────────────────────────────────────────────┐
│                    Client (Angular 7+)                       │
│                   Port: 4200                                 │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│               Nginx Reverse Proxy (Port: 80)                │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┴──────────────┐
        │                             │
   ┌────▼─────┐               ┌──────▼───────┐
   │  Node.js  │               │  Java API    │
   │  API      │               │  (Spring)    │
   │ Port:5000 │               │ Port: 9000   │
   └────┬─────┘               └──────┬───────┘
        │                             │
   ┌────▼─────┐               ┌──────▼───────┐
   │  MongoDB  │               │   MySQL      │
   │ Port:27017│               │ Port: 3306   │
   └──────────┘               └──────────────┘
```

### Service Dependencies

- **Client**: Depends on Node.js API and Java API
- **Node.js API**: Depends on Nginx and MongoDB
- **Java API**: Depends on MySQL
- **Nginx**: Standalone (reverse proxy)

### Data Flow

1. User accesses Angular frontend on port 4200
2. Frontend routes requests through Nginx on port 80
3. Nginx load balances between Node.js (5000) and Java (9000) APIs
4. Node.js API connects to MongoDB (27017) for data persistence
5. Java API connects to MySQL (3306) for relational data

---

## 🛠️ Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Frontend** | Angular | 7.2+ |
| **Node Backend** | Node.js | 14 |
| **Java Backend** | Spring Boot | - |
| **Databases** | MongoDB, MySQL | 4, 8.0.33 |
| **Containerization** | Docker | Latest |
| **Orchestration** | Kubernetes | 1.24+ |
| **Package Manager** | NPM, Maven | Latest |
| **CI/CD** | Jenkins | 2.x+ |
| **Service Mesh** | Helm Charts | 3.x+ |
| **IaC** | Vagrant | 2.3+ |
| **Reverse Proxy** | Nginx | Latest |

---

## 📦 Prerequisites

### System Requirements

- **OS**: Ubuntu 22.04 (Jammy) or later / macOS / Windows with WSL2
- **RAM**: Minimum 4GB (8GB+ recommended)
- **CPU**: 2+ cores (4+ cores recommended)
- **Disk Space**: 20GB+ free space
- **Internet**: Required for downloading images and dependencies

### Required Software Installation

#### 1. Docker & Docker Compose

```bash
# Ubuntu 22.04 - Install Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu jammy stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Add user to docker group (avoid sudo)
sudo usermod -aG docker $USER
newgrp docker

# Verify installation
docker --version
docker-compose --version
```

#### 2. Kubernetes & Minikube

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client

# Install Minikube
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube version
```

#### 3. Helm

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

#### 4. Vagrant & VirtualBox

```bash
# Install Vagrant and VirtualBox
sudo apt-get install -y vagrant virtualbox

# Verify installation
vagrant --version
VBoxManage --version
```

#### 5. Development Tools

```bash
# Node.js (v14+)
curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt-get install -y nodejs

# Java (JDK 11+)
sudo apt-get install -y openjdk-11-jdk

# Maven
sudo apt-get install -y maven

# Git
sudo apt-get install -y git

# Verify all installations
node --version
npm --version
java -version
mvn --version
git --version
```

---

## 🚀 Local Deployment

### Option 1: Docker Compose (Recommended for Development)

Docker Compose is the quickest way to get all services running locally for development and testing.

#### Quick Start

```bash
# Clone the repository
git clone https://github.com/erangaKavisanka/Emart-Micorservices-Project.git
cd Emart-Micorservices-Project

# Navigate to app directory
cd emartapp

# Start all services in detached mode
docker-compose -f docker-compose.yaml up -d

# View startup logs
docker-compose logs -f

# Check service status
docker-compose ps
```

#### Service Startup Sequence

The services start with dependencies:

1. **MongoDB (emongo)** - Database for Node.js API
2. **MySQL (emartdb)** - Database for Java API
3. **Nginx** - Reverse proxy (depends on databases)
4. **Node.js API** - API service (depends on Nginx and MongoDB)
5. **Java API** - Backend service (depends on MySQL)
6. **Angular Client** - Frontend (depends on both APIs)

#### Database Configuration

**MySQL Setup**
```yaml
Service: emartdb
Image: mysql:8.0.33
Root Password: emartdbpass
Default Database: books
Port: 3306
```

**MongoDB Setup**
```yaml
Service: emongo
Image: mongo:4
Default Database: epoc
Port: 27017
```

#### Accessing Services

Once all containers are running:

```bash
# Frontend - Angular Application
http://localhost:4200

# Node.js API
http://localhost:5000
# Health check: curl http://localhost:5000/health

# Java Spring Boot API
http://localhost:9000
# Health check: curl http://localhost:9000/actuator/health

# Nginx Reverse Proxy
http://localhost:80

# MongoDB Connection String
mongodb://localhost:27017/epoc

# MySQL Connection
mysql -h localhost -u root -p emartdbpass

# MongoDB Shell
docker exec -it emongo mongosh
```

#### Docker Compose Commands

```bash
# Start services (detached)
docker-compose up -d

# Start with logs
docker-compose up

# Stop services
docker-compose stop

# Stop and remove containers
docker-compose down

# Remove volumes (deletes database data)
docker-compose down -v

# Rebuild images
docker-compose build --no-cache

# View logs of specific service
docker-compose logs -f api
docker-compose logs -f webapi

# Execute command in container
docker-compose exec api npm status

# Scale service (if no port mapping)
docker-compose up -d --scale api=3
```

### Option 2: Vagrant VM Deployment

For a complete isolated VM environment with Docker pre-installed.

#### Setup Vagrant

```bash
# From project root directory
vagrant up

# Monitor VM startup
vagrant up --debug

# SSH into VM
vagrant ssh

# Inside VM, navigate to project
cd /vagrant/emartapp

# Start Docker services
docker-compose up -d

# Exit VM
exit
```

#### Vagrant Configuration Details

```ruby
# OS: Ubuntu Jammy64 (22.04)
# Memory: 2GB (configurable)
# CPU: Default from host
# IP: 192.168.56.82 (private network)
# Docker: Pre-installed via provisioning script
```

#### Vagrant Commands

```bash
# Check VM status
vagrant status

# SSH into running VM
vagrant ssh

# Halt VM (keep data)
vagrant halt

# Resume halted VM
vagrant up

# Destroy VM completely
vagrant destroy

# Clean up (remove downloaded box)
vagrant box remove ubuntu/jammy64

# View detailed VM info
vagrant global-status

# SSH from any directory
vagrant ssh <vm-name>
```

#### Accessing Vagrant Services

From host machine:

```bash
# Access services at Vagrant IP
http://192.168.56.82:4200    # Angular frontend
http://192.168.56.82:5000    # Node API
http://192.168.56.82:9000    # Java API
http://192.168.56.82:80      # Nginx proxy
```

---

## 🐳 Docker & Containerization

### Understanding the Dockerfiles

#### 1. Node.js API - Single Stage Build

```dockerfile
# emartapp/nodeapi/Dockerfile
FROM node:14
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 5000
CMD ["npm", "start"]
```

**Build & Run**
```bash
cd emartapp/nodeapi

# Build image
docker build -t emart-nodeapi:latest .

# Run container
docker run -d \
  -p 5000:5000 \
  --name emart-nodeapi \
  -e MONGO_URI=mongodb://localhost:27017/epoc \
  emart-nodeapi:latest

# Check logs
docker logs -f emart-nodeapi

# Access API
curl http://localhost:5000/health

# Stop and remove
docker stop emart-nodeapi
docker rm emart-nodeapi
```

#### 2. Java API - Multi-Stage Build

```dockerfile
# emartapp/javaapi/Dockerfile
FROM maven:3.8-openjdk-11 AS builder
WORKDIR /app
COPY . .
RUN mvn clean package

FROM openjdk:11-jre-slim
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 9000
CMD ["java", "-jar", "app.jar"]
```

**Build & Run**
```bash
cd emartapp/javaapi

# Build image (first build takes longer due to Maven)
docker build -t emart-javaapi:latest .

# Run container
docker run -d \
  -p 9000:9000 \
  --name emart-javaapi \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/books \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=emartdbpass \
  emart-javaapi:latest

# Check logs
docker logs -f emart-javaapi

# Access API
curl http://localhost:9000/actuator/health

# Stop and remove
docker stop emart-javaapi
docker rm emart-javaapi
```

#### 3. Angular Client - Multi-Stage Build with Nginx

```dockerfile
# emartapp/client/Dockerfile
FROM node:14 AS build
WORKDIR /app
COPY . .
RUN npm install && npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 4200
CMD ["nginx", "-g", "daemon off;"]
```

**Build & Run**
```bash
cd emartapp/client

# Build image
docker build -t emart-client:latest .

# Run container
docker run -d \
  -p 4200:4200 \
  --name emart-client \
  emart-client:latest

# Check logs
docker logs -f emart-client

# Access frontend
# Open browser to http://localhost:4200

# Stop and remove
docker stop emart-client
docker rm emart-client
```

### Docker Image Management

```bash
# Build all images
docker-compose -f emartapp/docker-compose.yaml build

# Build specific service
docker-compose build --no-cache client
docker-compose build api
docker-compose build webapi

# List images
docker images | grep emart

# Tag images for registry
docker tag emart-client:latest repository.k8sengineers.com/apexrepo/client:latest
docker tag emart-nodeapi:latest repository.k8sengineers.com/apexrepo/main:latest
docker tag emart-javaapi:latest repository.k8sengineers.com/apexrepo/books:latest

# Push to registry
docker push repository.k8sengineers.com/apexrepo/client:latest
docker push repository.k8sengineers.com/apexrepo/main:latest
docker push repository.k8sengineers.com/apexrepo/books:latest

# Remove images
docker rmi emart-client:latest
docker rmi emart-nodeapi:latest
docker rmi emart-javaapi:latest

# Cleanup dangling images
docker image prune -a
```

### Docker Compose Configuration Details

**File**: `emartapp/docker-compose.yaml`

```yaml
version: "3.8"

services:
  # Frontend Service
  client:
    build:
      context: ./client
    ports:
      - "4200:4200"
    container_name: client
    depends_on:
      - api
      - webapi

  # Node.js API Service
  api:
    build:
      context: ./nodeapi
    ports:
      - "5000:5000"
    restart: always
    container_name: api
    depends_on:
      - nginx
      - emongo

  # Java Backend Service
  webapi:
    build:
      context: ./javaapi
    ports:
      - "9000:9000"
    restart: always
    container_name: webapi
    depends_on:
      - emartdb

  # Nginx Reverse Proxy
  nginx:
    restart: always
    image: nginx:latest
    container_name: nginx
    volumes:
      - "./nginx/default.conf:/etc/nginx/conf.d/default.conf"
    ports:
      - "80:80"

  # MongoDB Database
  emongo:
    image: mongo:4
    container_name: emongo
    environment:
      - MONGO_INITDB_DATABASE=epoc
    ports:
      - "27017:27017"

  # MySQL Database
  emartdb:
    image: mysql:8.0.33
    container_name: emartdb
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=emartdbpass
      - MYSQL_DATABASE=books
```

### Docker Best Practices Applied

```bash
# 1. Use specific image versions (not latest)
FROM node:14-alpine
FROM openjdk:11-jre-slim
FROM nginx:1.21-alpine

# 2. Multi-stage builds for smaller final images
# - Builder stage compiles code
# - Runtime stage contains only necessary artifacts

# 3. Layer optimization
# - Copy package files first (better caching)
# - Install dependencies
# - Copy application code

# 4. Health checks (can be added)
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD node -e "require('http').get('http://localhost:5000/health', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# 5. Non-root user (security)
RUN addgroup -g 1001 -S appuser && adduser -S appuser -u 1001
USER appuser

# 6. Clear cache to reduce image size
RUN npm install --production && npm cache clean --force
```

---

## ☸️ Kubernetes Deployment

### Kubernetes Architecture

```
Kubernetes Cluster
├── Namespace: emart
├── Deployments
│   ├── client-deployment
│   ├── api-deployment
│   └── webapi-deployment
├── Services
│   ├── client-service
│   ├── api-service
│   └── webapi-service
├── ConfigMaps
│   └── emart-config
├── Secrets
│   └── emart-secrets
└── Ingress
    └── emart-ingress
```

### Helm Chart Deployment

The project uses custom Helm chart: **kkartchart**

**Chart Location**: `emartapp/kkartchart/`

#### Prerequisites for Kubernetes

```bash
# Ensure you have a Kubernetes cluster (Minikube or managed)
minikube start --cpus 4 --memory 8192 --driver=virtualbox

# Verify cluster access
kubectl cluster-info
kubectl get nodes

# Create namespace
kubectl create namespace emart
```

#### Helm Installation

```bash
# Create namespace
kubectl create namespace emart

# Install Helm chart
helm install emart-release kkartchart \
  --namespace emart \
  --values values.yaml

# Or with inline values
helm install emart-release kkartchart \
  --namespace emart \
  --set kkartcharts-frontend.image.client.tag=latest \
  --set kkartcharts-backend.image.main.tag=latest \
  --set kkartcharts-backend.image.books.tag=latest

# List releases
helm list -n emart

# Get release status
helm status emart-release -n emart

# View chart values
helm get values emart-release -n emart

# Upgrade release
helm upgrade emart-release kkartchart \
  --namespace emart \
  --set kkartcharts-frontend.image.client.tag=v1.0

# Rollback to previous release
helm rollback emart-release 1 -n emart

# Uninstall release
helm uninstall emart-release --namespace emart
```

### Kubernetes Resource Management

#### Deployments

```bash
# List all deployments
kubectl get deployments -n emart

# Describe deployment
kubectl describe deployment client -n emart

# View deployment status
kubectl get deployment client -n emart -o wide

# Scale deployment
kubectl scale deployment client --replicas=3 -n emart

# Update deployment image
kubectl set image deployment/client client=emart-client:v2.0 -n emart

# Rollout status
kubectl rollout status deployment/client -n emart

# View rollout history
kubectl rollout history deployment/client -n emart

# Rollback deployment
kubectl rollout undo deployment/client -n emart
```

#### Services

```bash
# List all services
kubectl get services -n emart

# Describe service
kubectl describe service client -n emart

# Get service endpoints
kubectl get endpoints -n emart

# Port forward to service
kubectl port-forward svc/client 4200:4200 -n emart

# Change service type
kubectl patch service client -n emart -p '{"spec":{"type":"LoadBalancer"}}'

# Get external IP
kubectl get service client -n emart -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

#### Pods

```bash
# List all pods
kubectl get pods -n emart

# Get pod details
kubectl describe pod <pod-name> -n emart

# View pod logs
kubectl logs pod/<pod-name> -n emart

# Tail logs
kubectl logs -f pod/<pod-name> -n emart

# Execute command in pod
kubectl exec -it <pod-name> -n emart -- /bin/bash

# Copy files from pod
kubectl cp emart/<pod-name>:/app/data ./local-data -n emart

# Delete pod (will be recreated)
kubectl delete pod <pod-name> -n emart

# Force delete pod
kubectl delete pod <pod-name> -n emart --grace-period=0 --force
```

#### Configuration Management

```bash
# Create ConfigMap from file
kubectl create configmap emart-config \
  --from-file=./config/application.properties \
  -n emart

# Create ConfigMap from literal
kubectl create configmap emart-env \
  --from-literal=NODE_ENV=production \
  --from-literal=LOG_LEVEL=info \
  -n emart

# View ConfigMap
kubectl get configmap -n emart
kubectl describe configmap emart-config -n emart

# Create Secret from file
kubectl create secret generic db-credentials \
  --from-file=username=./secrets/username.txt \
  --from-file=password=./secrets/password.txt \
  -n emart

# Create Secret from literal
kubectl create secret generic db-secrets \
  --from-literal=username=root \
  --from-literal=password=emartdbpass \
  -n emart

# View Secrets (encoded)
kubectl get secrets -n emart
kubectl describe secret db-secrets -n emart

# Decode secret value
kubectl get secret db-secrets -n emart -o jsonpath='{.data.password}' | base64 --decode
```

### Minikube - Local Kubernetes Development

#### Starting Minikube

```bash
# Start Minikube cluster
minikube start \
  --cpus 4 \
  --memory 8192 \
  --disk-size 20gb \
  --driver=virtualbox

# Check status
minikube status

# Get Minikube IP
minikube ip

# Stop Minikube
minikube stop

# Delete cluster
minikube delete

# Restart Minikube
minikube restart
```

#### Enable Addons

```bash
# Enable Ingress
minikube addons enable ingress

# Enable Dashboard
minikube addons enable dashboard

# Enable Registry
minikube addons enable registry

# List addons
minikube addons list

# Open dashboard
minikube dashboard

# Stop dashboard
minikube dashboard --url
```

#### Accessing Services in Minikube

```bash
# Get service URL
minikube service client -n emart

# Port forward
kubectl port-forward svc/client 4200:4200 -n emart

# SSH into Minikube VM
minikube ssh

# View logs in real-time
minikube logs -f
```

---

## 🔄 CI/CD Pipeline

### Jenkins Pipeline Overview

The project includes automated CI/CD pipelines for building, testing, and deploying services to Kubernetes.

### Pipeline Architecture

```
Developer Push → GitHub Hook → Jenkins Trigger → Build Stage → Push Stage → Deploy Stage → Kubernetes
```

### Jenkinsfiles

**Main Orchestration**: `emartapp/Jenkinsfile`
**Angular**: `emartapp/client/Jenkinsfile`
**Java API**: `emartapp/javaapi/Jenkinsfile`
**Node API**: `emartapp/nodeapi/Jenkinsfile`

### Pipeline Stages Explained

#### 1. Build Stage

Triggered when changes detected in service directories:

```groovy
Stage: Build Angular Image
  - Trigger: Changes in client/*
  - Action: docker build
  - Registry: repository.k8sengineers.com/apexrepo/client
  - Output: Docker image with BUILD_NUMBER tag

Stage: Build Java Image
  - Trigger: Changes in javaapi/*
  - Action: mvn clean package && docker build
  - Registry: repository.k8sengineers.com/apexrepo/books
  - Output: Docker image with BUILD_NUMBER tag

Stage: Build Node Image
  - Trigger: Changes in nodeapi/*
  - Action: npm install && docker build
  - Registry: repository.k8sengineers.com/apexrepo/main
  - Output: Docker image with BUILD_NUMBER tag
```

#### 2. Push Stage

Push built images to Docker registry:

```groovy
Stage: Deploy <Service> Image
  - Docker Registry: https://repository.k8sengineers.com
  - Credentials: NexusRepoLogin
  - Tags: $BUILD_NUMBER, latest
  - Retry on failure: 3 times
```

#### 3. Deploy Stage

Deploy to Kubernetes using Helm:

```groovy
Stage: Kubernetes Deploy <Service>
  - Tool: Helm
  - Chart: kkartchart
  - Namespace: kart
  - Credentials: CartWheelKubeConfig1
  - Command: helm upgrade --install
```

### Jenkins Setup Instructions

#### 1. Install Jenkins

```bash
# Using Docker
docker run -d -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --name jenkins \
  jenkins/jenkins:latest

# Access Jenkins
# Navigate to: http://localhost:8080

# Get initial admin password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

#### 2. Install Required Plugins

1. Navigate to: **Manage Jenkins** → **Manage Plugins**
2. Search and install:
   - Docker Pipeline
   - Kubernetes
   - Helm
   - Git
   - Pipeline
   - Credentials Binding
   - Docker Commons

#### 3. Configure Credentials

```bash
# 1. Docker Registry Credentials
- Credentials → System → Global Credentials
- Add Credentials → Username and password
- Username: <nexus-username>
- Password: <nexus-password>
- ID: NexusRepoLogin

# 2. Kubernetes Config
- Add Credentials → Secret file
- Upload: ~/.kube/config
- ID: CartWheelKubeConfig1

# 3. GitHub (Optional for webhooks)
- Add Credentials → Personal access token
- Token: <github-token>
- ID: GitHubToken
```

#### 4. Create Pipeline Job

```bash
# Steps in Jenkins UI:
1. New Item → Pipeline
2. General
   - Display Name: Emart Microservices Pipeline
   - Description: Build and deploy Emart services

3. Pipeline
   - Definition: Pipeline script from SCM
   - SCM: Git
   - Repository URL: https://github.com/erangaKavisanka/Emart-Micorservices-Project.git
   - Credentials: GitHubToken (if private)
   - Branch: */main
   - Script Path: emartapp/Jenkinsfile

4. Build Triggers
   - Poll SCM: H/15 * * * * (every 15 min)
   - GitHub hook trigger: checked

5. Save and Build
```

#### 5. GitHub Webhook Configuration

```bash
# In GitHub Repository Settings:
1. Settings → Webhooks → Add webhook
2. Payload URL: http://jenkins-server:8080/github-webhook/
3. Content type: application/json
4. Events:
   - Push events
   - Pull requests
5. Active: Checked
6. Add webhook
```

### Running Pipeline Manually

```bash
# Trigger build from Jenkins UI
# Or from command line:
curl -X POST http://localhost:8080/job/Emart-Pipeline/build \
  -u admin:token

# With parameters
curl -X POST http://localhost:8080/job/Emart-Pipeline/buildWithParameters \
  -u admin:token \
  -d "ENVIRONMENT=staging"
```

### Monitoring Pipeline Execution

```bash
# View build logs
curl http://localhost:8080/job/Emart-Pipeline/<BUILD_NUMBER>/consoleText

# Check pipeline status
curl http://localhost:8080/job/Emart-Pipeline/lastBuild/result

# View build artifacts
curl http://localhost:8080/job/Emart-Pipeline/<BUILD_NUMBER>/artifact/
```

---

## 🏛️ Infrastructure Setup

### Environment Configuration

#### Docker Compose Environment

Create `.env` file in `emartapp/` directory:

```bash
# Application Environment
NODE_ENV=production
APP_ENV=docker

# Node API Configuration
MONGO_URI=mongodb://emongo:27017/epoc
NODE_PORT=5000
API_URL=http://nginx
LOG_LEVEL=info

# Java API Configuration
SPRING_DATASOURCE_URL=jdbc:mysql://emartdb:3306/books
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=emartdbpass
SPRING_JPA_HIBERNATE_DDL_AUTO=update
SERVER_PORT=9000

# Database Configuration
MYSQL_ROOT_PASSWORD=emartdbpass
MYSQL_DATABASE=books
MYSQL_USER=emart
MYSQL_PASSWORD=emartpass

MONGO_INITDB_DATABASE=epoc
MONGO_INITDB_ROOT_USERNAME=admin
MONGO_INITDB_ROOT_PASSWORD=mongopass

# Nginx Configuration
NGINX_PORT=80
UPSTREAM_API_URL=http://api:5000
UPSTREAM_WEBAPI_URL=http://webapi:9000
```

#### Load Environment in Docker Compose

```yaml
# In docker-compose.yaml
env_file:
  - .env

services:
  api:
    environment:
      - NODE_ENV=${NODE_ENV}
      - MONGO_URI=${MONGO_URI}
      - PORT=${NODE_PORT}
```

### Database Initialization

#### MySQL Schema Setup

```bash
# Connect to MySQL container
docker exec -it emartdb mysql -u root -pemartdbpass

# Inside MySQL shell
CREATE DATABASE IF NOT EXISTS books;
USE books;

# Create tables
CREATE TABLE products (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  price DECIMAL(10,2),
  description TEXT,
  inventory INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  product_id INT NOT NULL,
  quantity INT NOT NULL,
  total_price DECIMAL(10,2),
  status VARCHAR(50) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(id)
);

# Verify tables
SHOW TABLES;
DESC products;
```

#### MongoDB Initialization

```bash
# Connect to MongoDB
docker exec -it emongo mongosh

# Inside MongoDB shell
use epoc;

# Create collections
db.createCollection("orders");
db.createCollection("inventory");
db.createCollection("users");

# Create indexes
db.orders.createIndex({ "productId": 1, "createdAt": -1 });
db.inventory.createIndex({ "sku": 1 }, { unique: true });

# Insert sample data
db.inventory.insertOne({
  sku: "BOOK001",
  name: "Sample Book",
  price: 29.99,
  stock: 100,
  createdAt: new Date()
});

# Verify collections
show collections;
db.inventory.find().pretty();
```

### Network Configuration

#### Nginx Reverse Proxy Configuration

**File**: `emartapp/nginx/default.conf`

```nginx
upstream api {
    server nodeapi:5000;
}

upstream webapi {
    server javaapi:9000;
}

server {
    listen 80;
    server_name _;

    # API routes
    location /api/ {
        proxy_pass http://api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 90;
    }

    # Java API routes
    location /webapi/ {
        proxy_pass http://webapi/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 90;
    }

    # Health check
    location /health {
        access_log off;
        return 200 "healthy\n";
        add_header Content-Type text/plain;
    }

    # Default route
    location / {
        return 200 "Emart API Gateway\n";
        add_header Content-Type text/plain;
    }
}
```

#### Docker Network

```bash
# View networks
docker network ls

# Inspect compose network
docker network inspect emartapp_default

# Create custom network
docker network create emart-network

# Connect container to network
docker network connect emart-network <container>
```

### Volume Management

#### Named Volumes

```bash
# Create named volume
docker volume create mongo-data
docker volume create mysql-data

# List volumes
docker volume ls

# Inspect volume
docker volume inspect mongo-data

# Remove volume
docker volume rm mongo-data

# Cleanup unused volumes
docker volume prune
```

#### Volume Configuration in Docker Compose

```yaml
volumes:
  mongo-data:
    driver: local
  mysql-data:
    driver: local

services:
  emongo:
    volumes:
      - mongo-data:/data/db

  emartdb:
    volumes:
      - mysql-data:/var/lib/mysql

  nginx:
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
```

---

## 📊 Monitoring & Troubleshooting

### Container Monitoring

#### Docker Compose Monitoring

```bash
# Check all container status
docker-compose ps

# Detailed container info
docker-compose ps -a

# View all logs
docker-compose logs -f

# View specific service logs
docker-compose logs -f api
docker-compose logs -f webapi
docker-compose logs -f emongo

# Follow last 100 lines
docker-compose logs -f --tail=100 api

# Real-time container stats
docker stats

# Detailed container information
docker inspect <container_id>

# Container resource usage
docker stats --no-stream

# View container processes
docker top <container_id>

# Container events
docker events --filter container=<container_id>
```

#### Docker Container Health Checks

```bash
# Add health check to docker-compose
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 40s

# Check health status
docker inspect --format='{{.State.Health.Status}}' <container_id>
```

### Kubernetes Monitoring

#### Cluster Monitoring

```bash
# Cluster information
kubectl cluster-info

# Node status
kubectl get nodes
kubectl describe node <node-name>

# Resource usage
kubectl top nodes
kubectl top pods -n emart

# Check node resources
kubectl describe node <node-name> | grep -A 5 "Allocated"
```

#### Pod Monitoring

```bash
# List all pods
kubectl get pods -n emart

# Detailed pod info
kubectl get pods -n emart -o wide

# Describe pod
kubectl describe pod <pod-name> -n emart

# Pod logs
kubectl logs -f pod/<pod-name> -n emart

# Previous logs (if pod crashed)
kubectl logs <pod-name> -n emart --previous

# Stream logs from multiple pods
kubectl logs -f deployment/client -n emart

# Get events
kubectl get events -n emart --sort-by='.lastTimestamp'

# Watch pod status in real-time
kubectl get pods -n emart -w
```

#### Resource Monitoring

```bash
# Pod resource usage
kubectl top pod <pod-name> -n emart

# All pods resource usage
kubectl top pods -n emart --sort-by=memory

# Resource quotas
kubectl describe resourcequota -n emart

# View resource requests/limits
kubectl describe pod <pod-name> -n emart | grep -A 5 "Requests\|Limits"
```

### Common Issues & Solutions

#### 1. Container Port Conflicts

**Problem**: Port already in use

```bash
# Find process using port
lsof -i :<port>
netstat -tulpn | grep :<port>

# Kill process
kill -9 <PID>

# Or use alternate port
docker-compose -f docker-compose.yaml -p "8080:4200" up -d

# Check if port is available
nc -zv localhost 5000
```

#### 2. Database Connection Issues

**Problem**: Services cannot connect to databases

```bash
# Test MongoDB connection
docker exec emongo mongo --eval "db.adminCommand('ping')"

# Test MySQL connection
docker exec emartdb mysql -u root -pemartdbpass -e "SELECT 1"

# Check network connectivity
docker exec api ping emongo
docker exec webapi ping emartdb

# View network
docker network inspect emartapp_default

# Check DNS resolution
docker exec api nslookup emongo
```

**Solution**:
```bash
# Ensure services are running
docker-compose ps

# Restart databases first
docker-compose restart emongo emartdb

# Then restart APIs
docker-compose restart api webapi

# Rebuild network
docker-compose down
docker-compose up -d
```

#### 3. Service Dependency Failures

**Problem**: Services fail to start due to dependencies

```bash
# Check logs
docker-compose logs api

# Verify dependencies are running
docker-compose ps emongo emartdb nginx

# Manual dependency check
docker exec api curl http://nginx:80/health

# Rebuild all images
docker-compose build --no-cache

# Start with verbose output
docker-compose up --verbose
```

**Solution**:
```bash
# Restart in correct order
docker-compose stop
docker-compose rm -f
docker-compose up -d

# Or use health checks
docker-compose up -d --wait
```

#### 4. Kubernetes Pod Issues

**Problem**: Pods stuck in Pending or CrashLoopBackOff

```bash
# Describe pod for events
kubectl describe pod <pod-name> -n emart

# Check pod logs
kubectl logs -f pod/<pod-name> -n emart
kubectl logs --previous pod/<pod-name> -n emart

# View resource availability
kubectl describe nodes

# Check storage issues
kubectl get pvc -n emart
kubectl describe pvc <pvc-name> -n emart

# Check node pressure
kubectl describe node <node-name> | grep Pressure
```

**Solutions**:

```bash
# Insufficient resources
kubectl scale deployment client --replicas=1 -n emart

# Fix image pull issues
kubectl set image deployment/client client=emart-client:latest -n emart

# Force delete stuck pod
kubectl delete pod <pod-name> -n emart --grace-period=0 --force

# Debug pod
kubectl debug pod/<pod-name> -n emart -it --image=busybox
```

#### 5. Networking Issues

**Problem**: Services cannot communicate

```bash
# Check service discovery
kubectl get service -n emart
kubectl get endpoints -n emart

# Test connectivity
kubectl exec -it <pod-name> -n emart -- /bin/sh
# Inside pod
curl http://api-service:5000/health

# Check DNS
nslookup api-service.emart.svc.cluster.local
```

### Health Checks

#### Application Health Endpoints

```bash
# Node.js API Health
curl http://localhost:5000/health
# Response: { "status": "ok" }

# Java API Health
curl http://localhost:9000/actuator/health
# Response: { "status": "UP" }

# Nginx Health
curl http://localhost:80/health
# Response: healthy

# MongoDB Health
docker exec emongo mongo --eval "db.adminCommand('ping')"
# Response: { "ok": 1 }

# MySQL Health
docker exec emartdb mysqladmin -u root -pemartdbpass ping
# Response: mysqld is alive
```

#### Container Connectivity Tests

```bash
# From within container
docker exec api curl http://nginx:80/health
docker exec api curl http://emongo:27017
docker exec webapi curl http://emartdb:3306

# From host using container network
docker exec api ping emongo
docker exec webapi ping emartdb
```

#### Database Verification

```bash
# MySQL - Check databases
docker exec emartdb mysql -u root -pemartdbpass -e "SHOW DATABASES; USE books; SHOW TABLES;"

# MongoDB - Check collections
docker exec emongo mongo --eval "show dbs; db.inventory.find().pretty();"

# Check data
docker exec emartdb mysql -u root -pemartdbpass -e "SELECT * FROM books.products;"
docker exec emongo mongosh --eval "db.inventory.find().pretty();"
```

---

## 👨‍💻 Development Workflow

### Local Development Setup

#### Setup Development Environment

```bash
# 1. Install dependencies for all services
cd emartapp/client && npm install
cd ../nodeapi && npm install
cd ../javaapi && mvn install -DskipTests

# 2. Start development servers (each in separate terminal)

# Terminal 1: Angular Frontend
cd emartapp/client
ng serve --open
# Accessible at http://localhost:4200

# Terminal 2: Node.js API
cd emartapp/nodeapi
npm start
# Accessible at http://localhost:5000

# Terminal 3: Java Backend
cd emartapp/javaapi
mvn spring-boot:run
# Accessible at http://localhost:9000

# Terminal 4: Docker Services (MongoDB, MySQL, Nginx)
cd emartapp
docker-compose up -d emongo emartdb nginx
```

### Git Workflow

#### Feature Branch Development

```bash
# Clone repository
git clone https://github.com/erangaKavisanka/Emart-Micorservices-Project.git
cd Emart-Micorservices-Project

# Create feature branch
git checkout -b feature/new-feature

# Make changes
# Edit files...

# Stage changes
git add .

# Commit with descriptive message
git commit -m "feat: add new feature description"

# Push to remote
git push origin feature/new-feature

# Create Pull Request on GitHub
# -> Review → Merge → Jenkins builds automatically
```

#### Commit Message Convention

```bash
# Types
feat:     # New feature
fix:      # Bug fix
docs:     # Documentation
style:    # Code style (formatting, etc)
refactor: # Code refactoring
perf:     # Performance improvement
test:     # Adding tests
chore:    # Build, CI, dependencies

# Examples
git commit -m "feat: add user authentication service"
git commit -m "fix: resolve database connection timeout"
git commit -m "docs: update README with setup instructions"
```

### Build & Test Locally

#### Frontend (Angular)

```bash
# Development server with hot reload
ng serve

# Build for production
ng build --prod

# Run unit tests
ng test

# Run e2e tests
ng e2e

# Lint code
ng lint

# Build analysis
ng build --prod --stats-json
webpack-bundle-analyzer dist/client/stats.json
```

#### Node.js API

```bash
# Start development server with auto-reload
npm start

# Or with nodemon
nodemon server.js

# Run tests
npm test

# Lint code
npm run lint

# Build for production
npm run build
```

#### Java Backend

```bash
# Run with Maven
mvn spring-boot:run

# Build JAR
mvn clean package

# Run JAR
java -jar target/application.jar

# Run tests
mvn test

# Run integration tests
mvn verify

# Skip tests during build
mvn clean package -DskipTests
```

### Docker Image Building

#### Build All Services

```bash
# Build all images
cd emartapp
docker-compose build

# Build specific service
docker-compose build --no-cache client

# Build with arguments
docker build --build-arg NODE_ENV=production -t emart-nodeapi:prod ./nodeapi

# Build and push
docker build -t myregistry.com/emart-client:v1.0 ./client
docker push myregistry.com/emart-client:v1.0
```

#### Testing Built Images

```bash
# Run built image locally
docker run -p 4200:4200 emart-client:latest

# Inspect image
docker inspect emart-client:latest

# View image history
docker history emart-client:latest

# Scan image for vulnerabilities (if trivy installed)
trivy image emart-client:latest

# List image layers
docker inspect emart-client:latest --format='{{json .RootFS}}' | jq
```

### Database Seeding

#### MongoDB Seeding

```bash
# Create seed file: emartapp/nodeapi/scripts/seed-mongodb.js
db = db.getSiblingDB('epoc');

db.products.insertMany([
  { name: 'Product 1', price: 29.99, stock: 100 },
  { name: 'Product 2', price: 49.99, stock: 50 }
]);

# Load seed data
docker exec emongo mongosh < ./scripts/seed-mongodb.js
```

#### MySQL Seeding

```bash
# Create seed file: emartapp/javaapi/sql/seed-data.sql
USE books;

INSERT INTO products (name, price, description, inventory) VALUES
('Book 1', 29.99, 'Description 1', 100),
('Book 2', 49.99, 'Description 2', 50);

# Load seed data
docker exec emartdb mysql -u root -pemartdbpass < ./sql/seed-data.sql
```

### Code Quality & Testing

#### Linting

```bash
# Angular
ng lint

# Node.js
eslint . --fix

# Java (via Maven)
mvn pmd:check
```

#### Testing

```bash
# Angular tests with coverage
ng test --code-coverage

# Node tests
npm test -- --coverage

# Java tests
mvn test jacoco:report
```

---

## 📝 Project Structure

```
Emart-Micorservices-Project/
│
├── Vagrantfile                          # Vagrant VM configuration
├── README.md                            # This comprehensive guide
├── .gitignore                           # Git ignore rules
│
└── emartapp/                            # Main application directory
    │
    ├── docker-compose.yaml              # Docker Compose orchestration
    ├── Dockerfile                       # Multi-stage production build
    ├── Jenkinsfile                      # Main CI/CD pipeline
    ├── docker-compose.override.yaml     # Development overrides (optional)
    │
    ├── nginx/                           # Reverse proxy configuration
    │   ├── default.conf                 # Nginx vhost configuration
    │   └── .dockerignore
    │
    ├── client/                          # Angular Frontend (Port 4200)
    │   ├── Dockerfile                   # Multi-stage Angular build
    │   ├── Jenkinsfile                  # Angular-specific pipeline
    │   ├── nginx.conf                   # Nginx config for SPA
    │   ├── package.json                 # NPM dependencies
    │   ├── package-lock.json
    │   ├── angular.json                 # Angular CLI config
    │   ├── tsconfig.json                # TypeScript config
    │   ├── karma.conf.js                # Unit test config
    │   ├── tslint.json                  # Linting rules
    │   ├── src/                         # Angular source code
    │   │   ├── app/                     # Application modules
    │   │   ├── assets/                  # Static assets
    │   │   └── index.html               # Entry HTML
    │   └── dist/                        # Production build output
    │
    ├── nodeapi/                         # Node.js API Service (Port 5000)
    │   ├── Dockerfile                   # Node.js build
    │   ├── Jenkinsfile                  # Node.js-specific pipeline
    │   ├── package.json                 # NPM dependencies
    │   ├── package-lock.json
    │   ├── server.js                    # Application entry point
    │   ├── config/                      # Configuration files
    │   │   ├── keys.js                  # Database keys
    │   │   └── index.js
    │   ├── models/                      # Mongoose models
    │   │   ├── User.js
    │   │   └── Product.js
    │   ├── routes/                      # API routes
    │   │   ├── auth.js
    │   │   └── products.js
    │   ├── validation/                  # Input validation
    │   │   └── validators.js
    │   ├── images/                      # Product images
    │   └── node_modules/               # Dependencies (gitignored)
    │
    ├── javaapi/                         # Java Spring Boot API (Port 9000)
    │   ├── Dockerfile                   # Java multi-stage build
    │   ├── Jenkinsfile                  # Java-specific pipeline
    │   ├── pom.xml                      # Maven configuration
    │   ├── mvnw                         # Maven wrapper (Unix)
    │   ├── mvnw.cmd                     # Maven wrapper (Windows)
    │   ├── src/                         # Source code
    │   │   ├── main/
    │   │   │   ├── java/                # Java classes
    │   │   │   │   ├── controller/      # REST controllers
    │   │   │   │   ├── model/           # JPA entities
    │   │   │   │   ├── repository/      # Data access
    │   │   │   │   └── service/         # Business logic
    │   │   │   └── resources/
    │   │   │       └── application.properties
    │   │   └── test/                    # Unit tests
    │   └── target/                      # Build output (gitignored)
    │
    └── kkartchart/                      # Helm Chart for Kubernetes
        ├── Chart.yaml                   # Chart metadata
        ├── values.yaml                  # Default values
        ├── values-prod.yaml             # Production values
        ├── templates/                   # Kubernetes templates
        │   ├── deployment.yaml
        │   ├── service.yaml
        │   ├── configmap.yaml
        │   ├── secret.yaml
        │   └── ingress.yaml
        └── README.md                    # Chart documentation
```

---

## 🔐 Security Best Practices

### Container Security

#### Base Image Security

```dockerfile
# Use specific versions (not latest)
FROM node:14-alpine          # Smaller and more secure
FROM openjdk:11-jre-slim     # Minimal runtime
FROM nginx:1.21-alpine       # Lightweight

# Regularly scan for vulnerabilities
docker pull myimage:latest
trivy image myimage:latest
```

#### Runtime Security

```dockerfile
# Run as non-root user
RUN addgroup -g 1001 -S appuser && adduser -S appuser -u 1001
USER appuser

# Read-only root filesystem
docker run --read-only myimage:latest

# Drop unnecessary capabilities
docker run --cap-drop ALL myimage:latest

# Health checks
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:5000/health || exit 1
```

#### Image Security Scanning

```bash
# Scan with Trivy
trivy image emart-client:latest
trivy image emart-nodeapi:latest
trivy image emart-javaapi:latest

# Scan with Docker Scout
docker scout cves emart-client:latest

# Check for secrets
trivy config ./emartapp
```

### Secrets Management

#### Docker Secrets (Swarm Mode)

```bash
# Create secret
echo "emartdbpass" | docker secret create db_password -

# Use in service
docker service create \
  --secret db_password \
  --environment DB_PASSWORD_FILE=/run/secrets/db_password \
  myapp
```

#### Kubernetes Secrets

```bash
# Create from literal
kubectl create secret generic db-credentials \
  --from-literal=username=root \
  --from-literal=password=emartdbpass \
  -n emart

# Create from file
kubectl create secret generic api-keys \
  --from-file=./secrets/ \
  -n emart

# Use in deployment
env:
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: password

# Encode secret
echo -n "emartdbpass" | base64

# Decode secret
kubectl get secret db-credentials -o jsonpath='{.data.password}' | base64 --decode
```

#### Environment Variables (.env)

```bash
# .env file
NODE_ENV=production
MONGO_URI=mongodb://localhost:27017/epoc
DB_PASSWORD=emartdbpass

# Load in Docker Compose
env_file:
  - .env

# Load in Node.js
require('dotenv').config();
const dbPassword = process.env.DB_PASSWORD;

# Never commit .env file
echo ".env" >> .gitignore
```

### Network Security

#### Kubernetes Network Policies

```yaml
# NetworkPolicy to restrict traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: emart-network-policy
  namespace: emart
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: client
      ports:
        - protocol: TCP
          port: 5000
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: mongodb
      ports:
        - protocol: TCP
          port: 27017
    - to:
        - namespaceSelector: {}
      ports:
        - protocol: TCP
          port: 53  # DNS
```

#### Docker Network Security

```bash
# Use custom bridge network
docker network create --driver bridge emart-network

# Connect containers to network
docker run --network emart-network mycontainer

# Disable inter-container communication
docker network create --opt "com.docker.network.bridge.enable_icc"=false emart-network

# Inspect network for security
docker network inspect emart-network
```

### Data Protection

#### Database Backups

```bash
# MongoDB Backup
docker exec emongo mongodump --out /backup
docker cp emongo:/backup ./mongodb-backup

# MySQL Backup
docker exec emartdb mysqldump -u root -pemartdbpass --all-databases > mysql-backup.sql

# Restore MongoDB
docker exec -i emongo mongorestore /backup

# Restore MySQL
docker exec -i emartdb mysql -u root -pemartdbpass < mysql-backup.sql
```

#### Encryption

```bash
# Enable MySQL encryption
MYSQL_RANDOM_ROOT_PASSWORD=yes
MYSQL_ROOT_PASSWORD_FILE=/run/secrets/db_password

# MongoDB authentication
docker run -e MONGO_INITDB_ROOT_USERNAME=admin \
           -e MONGO_INITDB_ROOT_PASSWORD=password \
           mongo:latest
```

### Access Control

#### RBAC in Kubernetes

```yaml
# Role with specific permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: emart
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/logs"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list"]

---
# RoleBinding to assign role to user
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: emart
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: developer
subjects:
  - kind: User
    name: developer@example.com
```

---

## 📚 Additional Resources

### Official Documentation

- **Docker**: https://docs.docker.com/
- **Docker Compose**: https://docs.docker.com/compose/
- **Kubernetes**: https://kubernetes.io/docs/
- **Helm**: https://helm.sh/docs/
- **Jenkins**: https://www.jenkins.io/doc/
- **Angular**: https://angular.io/docs
- **Spring Boot**: https://spring.io/projects/spring-boot
- **Node.js**: https://nodejs.org/en/docs/
- **MongoDB**: https://docs.mongodb.com/
- **MySQL**: https://dev.mysql.com/doc/

### Learning Resources

- [Docker Tutorial](https://www.docker.com/101-tutorial)
- [Kubernetes Documentation](https://kubernetes.io/docs/tutorials/)
- [Jenkins Pipeline Tutorial](https://www.jenkins.io/doc/book/pipeline/pipeline-as-code/)
- [Angular Tutorial](https://angular.io/start)
- [Spring Boot Guides](https://spring.io/guides)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

### Command Quick Reference

#### Docker Commands

```bash
# Image Management
docker build -t image:tag .
docker tag image:tag registry/image:tag
docker push registry/image:tag
docker pull image:tag
docker rmi image:tag

# Container Management
docker run -d -p 8080:8080 --name container image:tag
docker ps -a
docker logs -f container
docker exec -it container /bin/bash
docker stop container
docker rm container

# Docker Compose
docker-compose up -d
docker-compose ps
docker-compose logs -f
docker-compose down
docker-compose build
```

#### Kubernetes Commands

```bash
# Cluster
kubectl cluster-info
kubectl get nodes
kubectl describe node node-name

# Deployment
kubectl create deployment name --image=image:tag
kubectl get deployments -n namespace
kubectl describe deployment name -n namespace
kubectl scale deployment name --replicas=3 -n namespace
kubectl rollout status deployment/name -n namespace

# Pod
kubectl get pods -n namespace
kubectl describe pod pod-name -n namespace
kubectl logs -f pod/pod-name -n namespace
kubectl exec -it pod-name -n namespace -- /bin/bash

# Service
kubectl get services -n namespace
kubectl port-forward service/name port:port -n namespace

# Configuration
kubectl create configmap name --from-file=./config -n namespace
kubectl create secret generic name --from-literal=key=value -n namespace
```

#### Helm Commands

```bash
# Repository
helm repo add name url
helm repo update
helm repo list

# Chart
helm install release chart --namespace namespace
helm upgrade release chart --namespace namespace
helm list -n namespace
helm status release -n namespace

# Debugging
helm get values release -n namespace
helm get manifest release -n namespace
helm template release chart
```

---

## 🤝 Contributing

### How to Contribute

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature`
3. **Commit** changes: `git commit -m 'feat: add feature'`
4. **Push** to branch: `git push origin feature/your-feature`
5. **Create** Pull Request

### Code Standards

- Follow Angular style guide for frontend
- Follow Node.js conventions for APIs
- Use meaningful commit messages
- Include tests for new features
- Update documentation

### Reporting Issues

1. Search existing issues first
2. Provide detailed description
3. Include steps to reproduce
4. Add environment information
5. Attach relevant logs/screenshots

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors & Contributors

- **DevOps Architect**: [Your Name]
- **Project Owner**: erangaKavisanka
- **Contributors**: [Add contributors here]

### Support & Contact

- **Issues**: GitHub Issues
- **Email**: [Your Email]
- **Slack**: [Slack Channel]

---

## 🗂️ Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-09 | Initial release with Docker Compose, Kubernetes, and Jenkins setup |
| 0.9.0 | 2026-07-08 | Beta release with core services |

---

## 📌 Quick Links

- [GitHub Repository](https://github.com/erangaKavisanka/Emart-Micorservices-Project)
- [Docker Hub](https://hub.docker.com/)
- [Kubernetes Docs](https://kubernetes.io/docs/)
- [Jenkins Documentation](https://www.jenkins.io/doc/)

---

**Last Updated**: July 9, 2026  
**Version**: 1.0.0  
**Maintainer**: erangaKavisanka  
**Status**: ✅ Production Ready
