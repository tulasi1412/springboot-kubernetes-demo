# Spring Boot Kubernetes Demo

## Project Description

This project demonstrates deployment of a Spring Boot application using Docker and Kubernetes.

---

## Technologies Used

- Java 17
- Spring Boot
- Docker
- Kubernetes
- Maven

---

## Features

- Dockerized Spring Boot application
- Kubernetes deployment
- Kubernetes service exposure

---

## Docker Commands

### Build Docker Image

```bash
docker build -t demo-app .
```

### Run Docker Container

```bash
docker run -p 8080:8080 demo-app
```

---

## Kubernetes Commands

### Apply Deployment

```bash
kubectl apply -f k8s/deployment.yaml
```

### Apply Service

```bash
kubectl apply -f k8s/service.yaml
```

---

## Project Structure

```text
src/        -> Spring Boot source code
k8s/        -> Kubernetes YAML files
Dockerfile  -> Docker image configuration
```

---

## Future Improvements

- Add ConfigMap
- Add Ingress
- Add CI/CD pipeline