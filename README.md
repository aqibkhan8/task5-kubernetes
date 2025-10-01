# Task 5: Kubernetes with Minikube - Concept Demonstration

## Project Overview
This project demonstrates Kubernetes deployment concepts using configuration files and command simulations.

## PDF Requirements Implemented

### a. Install Minikube & start cluster
- Kubernetes cluster concept explained
- Minikube installation commands provided

### b. Create deployment.yaml for an app
- Complete deployment.yaml created with:
  - 3 replicas of nginx
  - Container configuration
  - Port mappings

### c. Expose app using service.yaml
- LoadBalancer service configured
- Port 80 exposed externally
- Service selector matching deployment

### d. Use kubectl get pods to verify
- Pod verification commands documented
- Deployment status checking

### e. Scale deployments using kubectl scale
- Scaling command: kubectl scale deployment --replicas=5
- Horizontal scaling concept explained

### f. Use kubectl describe for logs
- Pod inspection commands provided
- Log retrieval methods documented

## Files
- deployment.yaml: Kubernetes deployment and service configuration
- kubernetes-simulation.sh: Concept demonstration script
- README.md: This documentation

## Real-World Implementation
When Kubernetes environment is available, deploy using:
```bash
kubectl apply -f deployment.yaml
kubectl get all
kubectl scale deployment nodejs-app --replicas=5
