# Deploying a Microservices Application on Azure Kubernetes Service (AKS)

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white) ![YAML](https://img.shields.io/badge/YAML-CB171E?logo=yaml&logoColor=white)

## Project Overview

This project demonstrates how to deploy a containerized, multi-service e-commerce application on Azure Kubernetes Service (AKS) using a declarative Kubernetes YAML manifest.

The application is based on Microsoft's AKS Store Demo. It allows customers to browse products and place orders, while RabbitMQ provides asynchronous order messaging. The project focuses on cloud infrastructure provisioning, container orchestration, service discovery, resource management and external application access.

## Architecture

```mermaid
flowchart TD
    U[Customer browser] --> LB[Azure Load Balancer - HTTP 80]
    subgraph AKS[Azure Kubernetes Service - Linux node]
        LB --> SF[Store Front Service / Pod - 8080]
        SF --> PS[Product Service - 3002]
        SF --> OS[Order Service - 3000]
        OS --> MQ[RabbitMQ - AMQP 5672]
        CM[ConfigMap - RabbitMQ plugins] -.-> MQ
    end
```

External traffic enters through the store-front LoadBalancer Service. The frontend communicates with the internal product and order services using Kubernetes DNS. The order service publishes messages to RabbitMQ.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Microsoft Azure | Cloud infrastructure |
| Azure Kubernetes Service | Managed Kubernetes cluster |
| Azure CLI | Infrastructure provisioning |
| Kubernetes / kubectl | Container orchestration and resource management |
| YAML | Declarative application configuration |
| RabbitMQ | Asynchronous order messaging |
| Azure Load Balancer | Public application access |
| GitHub Container Registry / Microsoft Container Registry | Prebuilt container images |

## Application Components

| Component | Responsibility | Service type | Service port | Container port |
| --- | --- | --- | --- | --- |
| store-front | Customer-facing web application | LoadBalancer | 80 | 8080 |
| product-service | Product information | ClusterIP | 3002 | 3002 |
| order-service | Order processing and queue publishing | ClusterIP | 3000 | 3000 |
| rabbitmq | Order message queue and management interface | ClusterIP | 5672, 15672 | 5672, 15672 |

## Kubernetes Resources

The `aks-store.yaml` manifest defines nine Kubernetes objects:

- Four Deployments, each configured with one replica and Linux node selection.
- Four Services: three internal ClusterIP Services and one public LoadBalancer Service.
- One ConfigMap enabling RabbitMQ management, Prometheus and AMQP 1.0 plugins.

The manifest also configures CPU and memory requests and limits, environment variables, label selectors, a ConfigMap volume mount and an init container that waits for RabbitMQ's AMQP port to become reachable before starting the order service.

## Repository Structure

```text
aks-store/
├── aks-store.yaml
└── README.md
```

## Prerequisites

- An active Azure subscription with permission to create AKS resources.
- Azure CLI installed, or access to Azure Cloud Shell.
- kubectl installed.
- The `aks-store.yaml` manifest in the working directory.

## Deployment Guide

### 1. Authenticate to Azure

```bash
az login
az account show --output table
```

### 2. Create a resource group

```bash
az group create --name aks-rg --location westus3
```

### 3. Provision the AKS cluster

```bash
az aks create --resource-group aks-rg --name my-aks-cluster --node-count 1 --generate-ssh-keys
```

This creates a managed Kubernetes cluster with a single worker node.

### 4. Connect to the cluster

```bash
az aks get-credentials --resource-group aks-rg --name my-aks-cluster
kubectl get nodes
```

Confirm that the worker node reaches the `Ready` state.

### 5. Deploy the application

Save the application manifest as `aks-store.yaml`, then run:

```bash
kubectl apply -f aks-store.yaml
```

Kubernetes creates the resources and reconciles them toward the desired state declared in the manifest.

### 6. Verify the deployment

```bash
kubectl get deployments
kubectl get pods
kubectl get services
kubectl get configmaps
```

Check that all four application Pods are running and ready, and that each Deployment has its desired replica available.

### 7. Access the application

```bash
kubectl get service store-front --watch
```

Wait until the `EXTERNAL-IP` changes from `<pending>` to a public IP address. Press `Ctrl+C` to exit the watch.

Open the following URL in a browser, replacing the placeholder with the assigned IP:

```text
http://<EXTERNAL-IP>
```

Browse the product catalog and place a sample order to verify the application flow.

## Troubleshooting

```bash
kubectl get pods -o wide
kubectl describe deployment order-service
kubectl logs deployment/order-service
kubectl logs deployment/order-service -c wait-for-rabbitmq
kubectl logs deployment/rabbitmq
kubectl describe service store-front
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Project Screenshots

Add screenshots of the following to demonstrate the deployment:

- AKS cluster in the Azure portal.
- Kubernetes nodes and running Pods.
- Services showing the public external IP.
- Store application running in the browser.
- Successful sample order.

<!-- Add screenshots to a screenshots/ directory and uncomment the references below.
![AKS cluster](screenshots/aks-cluster.png)
![Running pods](screenshots/pods.png)
![Kubernetes services](screenshots/services.png)
![Store application](screenshots/store-front.png)
-->

## Key Skills Demonstrated

- Provisioning managed Kubernetes infrastructure using Azure CLI.
- Deploying microservices using declarative Kubernetes manifests.
- Configuring Deployments, Services, ConfigMaps and init containers.
- Implementing internal service discovery and external load balancing.
- Configuring container CPU and memory requests and limits.
- Managing application dependencies and asynchronous messaging.
- Verifying and troubleshooting Kubernetes workloads using kubectl.

## Production Considerations

This is a learning and demonstration environment, not a production-ready deployment. Recommended improvements include:

- Replace demonstration RabbitMQ credentials with Kubernetes Secrets and appropriate secret management.
- Pin container images to maintained versions or immutable digests instead of `latest`.
- Configure readiness, liveness and startup probes.
- Add persistent storage for RabbitMQ and appropriate high-availability configuration.
- Configure HTTPS, network policies and restricted access.
- Add monitoring, alerting, autoscaling and a CI/CD pipeline.

These improvements are recommendations, not features implemented in the supplied manifest.

## Clean Up Azure Resources

To avoid unnecessary Azure charges, delete the dedicated resource group after completing the project:

```bash
az group delete --name aks-rg --yes --no-wait
```

**Warning:** This permanently deletes all resources in `aks-rg`. Confirm that the group contains only resources intended for deletion. The `--no-wait` flag returns before deletion completes.

## References

- [Microsoft AKS Store Demo](https://github.com/Azure-Samples/aks-store-demo)
- [Azure Kubernetes Service documentation](https://learn.microsoft.com/azure/aks/)
- [Kubernetes documentation](https://kubernetes.io/docs/)

## Author

**Mary Ajayi** — Cloud & DevOps Engineer | Technical Trainer

[LinkedIn](https://www.linkedin.com/in/maryajayisam/)

This project documents the deployment of Microsoft's sample application; the original application code belongs to its respective contributors.
