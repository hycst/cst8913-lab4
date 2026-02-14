# Lab 04: Design Rehosting Migration V2

```mermaid
flowchart LR
  U[Users and Clients] --> DNS[Azure DNS Public Endpoint]
  DNS --> AGW[Application Gateway Ingress]

  subgraph AKS["Azure Kubernetes Service Multi Node"]
    AGW --> SVC[Kubernetes Service]
    SVC --> P1["Pod NodeJS Web App"]
    SVC --> P2["Pod NodeJS Web App"]
    P1 --> HPA[Autoscaling]
    P2 --> HPA
  end

  subgraph DATA["Managed Data Tier"]
    P1 --> SQLMI["Azure SQL Managed Instance or Azure SQL Database"]
    P2 --> SQLMI
  end

  subgraph OPS["Operations"]
    AKS --> MON[Azure Monitor Log Analytics]
    SQLMI --> MON
    AKS --> ACR[Azure Container Registry]
  end
```


## 2) Target Architecture Description

In this project, the Node.js application is packaged as a Docker container and stored in Azure Container Registry (ACR). Azure Kubernetes Service (AKS) coordinates multiple containers, ensuring high availability by distributing workloads across cluster nodes.

The Horizontal Pod Autoscaler (HPA) enables automatic scaling based on demand. Azure SQL Database provides built-in high availability, automated backups, and performance tuning capabilities.

Application Gateway controls secure external access and provides load balancing. Azure Monitor and Log Analytics are used for centralized monitoring and logging analysis.

---

## 3) Migration Steps

### 3.1 Containerization of Web Application

The developer will:

- Analyze Node.js dependencies and configurations  
- Create a Dockerfile and build the container image  
- Push the image to Azure Container Registry (ACR)  
- Deploy the container to AKS using Kubernetes Deployment and Service manifests  

---

### 3.2 Database Migration to Managed SQL

The developer will:

- Assess database compatibility  
- Provision / re-deploy Azure SQL Database  
- Use Azure Database Migration Service (DMS) for online migration  
- Perform schema and data validation  
- Update application connection strings  

---

### 3.3 Configure Kubernetes for High Availability

The developer will:

- Deploy a multi-node AKS cluster  
- Configure pod replication (multiple replicas)  
- Enable Horizontal Pod Autoscaler (HPA)  
- Configure rolling updates and health probes  
- Enable monitoring and logging  

---

