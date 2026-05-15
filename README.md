# Azure DevOps to AKS Pipeline

## Overview
Complete CI/CD pipeline for deploying a containerized Node.js application to Azure Kubernetes Service (AKS) using Azure DevOps Pipelines, Azure Container Registry (ACR), and Terraform for Infrastructure as Code.

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│   GitHub    │────>│Azure DevOps  │────>│     ACR     │────>│     AKS      │
│ Repository  │     │   Pipeline   │     │  (Images)   │     │   Cluster    │
└─────────────┘     └──────────────┘     └─────────────┘     └──────────────┘
                           │
                           │
                           v
                    ┌──────────────┐
                    │  Terraform   │
                    │     IaC      │
                    └──────────────┘
```

## Features

- **Containerized Application**: Multi-stage Docker build for Node.js app
- **Infrastructure as Code**: Terraform for AKS and ACR provisioning
- **CI/CD Pipeline**: Automated build, test, and deployment
- **Kubernetes Deployment**: Production-ready K8s manifests with health checks
- **Security**: Non-root containers, image scanning, RBAC
- **High Availability**: Multi-replica deployment with load balancing

## Project Structure

```
.
├── app/
│   ├── server.js           # Node.js Express application
│   └── package.json        # Application dependencies
├── k8s/
│   ├── deployment.yaml     # Kubernetes Deployment manifest
│   └── service.yaml        # Kubernetes Service manifest
├── terraform/
│   ├── main.tf            # Main Terraform configuration
│   ├── variables.tf       # Terraform variables
│   └── outputs.tf         # Terraform outputs
├── Dockerfile             # Multi-stage Docker build
├── azure-pipelines.yml    # Azure DevOps Pipeline configuration
└── README.md
```

## Prerequisites

- Azure subscription
- Azure DevOps account
- Azure CLI installed
- Terraform >= 1.0
- kubectl installed
- Docker installed (for local testing)

## Setup Instructions

### 1. Provision Infrastructure with Terraform

```bash
# Navigate to terraform directory
cd terraform

# Initialize Terraform
terraform init

# Create terraform.tfvars file
cat > terraform.tfvars << EOF
acr_name = "myacrregistry123"  # Must be globally unique
aks_cluster_name = "my-aks-cluster"
resource_group_name = "aks-devops-rg"
location = "eastus"
EOF

# Plan deployment
terraform plan

# Apply configuration
terraform apply -auto-approve

# Get AKS credentials
az aks get-credentials --resource-group aks-devops-rg --name my-aks-cluster

# Verify connection
kubectl get nodes
```

### 2. Configure Azure DevOps

#### Create Service Connections

**ACR Service Connection:**
1. Go to Project Settings > Service connections
2. New service connection > Docker Registry
3. Registry type: Azure Container Registry
4. Connection name: `ACR-Connection`

**AKS Service Connection:**
1. New service connection > Kubernetes
2. Authentication: Azure Subscription
3. Select your AKS cluster
4. Connection name: `AKS-Connection`

#### Set Pipeline Variables

In Azure DevOps Pipeline > Variables:
- `ACR_NAME`: Your ACR name
- `AKS_RESOURCE_GROUP`: Resource group name
- `AKS_CLUSTER_NAME`: AKS cluster name

### 3. Create Azure Pipeline

1. Go to Pipelines > New Pipeline
2. Select your repository
3. Select "Existing Azure Pipelines YAML file"
4. Choose `azure-pipelines.yml`
5. Save and run

## Application Details

### Node.js Application

Simple Express.js REST API with two endpoints:
- `GET /` - Returns application info
- `GET /health` - Health check endpoint

### Docker Image

- **Base Image**: `node:18-alpine`
- **Security**: Runs as non-root user
- **Health Check**: Built-in container health check
- **Size**: Optimized multi-stage build

### Kubernetes Resources

- **Deployment**: 3 replicas for high availability
- **Service**: LoadBalancer type for external access
- **Resource Limits**: CPU and memory constraints
- **Probes**: Liveness and readiness probes configured

## Pipeline Stages

### Build Stage
1. **Build Docker Image**: Multi-stage build for optimization
2. **Push to ACR**: Tagged with build ID and 'latest'
3. **Publish Artifacts**: K8s manifests for deployment stage

### Deploy Stage
1. **Download Artifacts**: Retrieve K8s manifests
2. **Deploy to AKS**: Apply deployment and service manifests
3. **Verify Deployment**: Check pod status

## Local Development

### Run Application Locally

```bash
# Install dependencies
cd app
npm install

# Run application
npm start

# Test endpoints
curl http://localhost:3000
curl http://localhost:3000/health
```

### Build Docker Image Locally

```bash
# Build image
docker build -t azure-aks-app:local .

# Run container
docker run -p 3000:3000 azure-aks-app:local

# Test
curl http://localhost:3000
```

### Test Kubernetes Manifests

```bash
# Apply manifests to local/test cluster
kubectl apply -f k8s/

# Check deployment
kubectl get deployments
kubectl get pods
kubectl get services

# Get service external IP
kubectl get service azure-aks-app-service

# Test application
curl http://<EXTERNAL-IP>
```

## Monitoring and Troubleshooting

### View Logs

```bash
# Pod logs
kubectl logs -l app=azure-aks-app

# Follow logs
kubectl logs -f -l app=azure-aks-app
```

### Check Pod Status

```bash
# Get pod details
kubectl describe pod -l app=azure-aks-app

# Get pod events
kubectl get events --sort-by='.lastTimestamp'
```

### Scale Deployment

```bash
# Scale to 5 replicas
kubectl scale deployment azure-aks-app --replicas=5

# Verify scaling
kubectl get deployments
```

## Cleanup

### Delete Kubernetes Resources

```bash
kubectl delete -f k8s/
```

### Destroy Infrastructure

```bash
cd terraform
terraform destroy -auto-approve
```

## Security Best Practices

- ✅ Non-root container user
- ✅ Minimal base image (Alpine)
- ✅ Resource limits configured
- ✅ Health checks enabled
- ✅ ACR with managed identity
- ✅ AKS with RBAC enabled
- ✅ Network policies ready

## Cost Optimization

- Use Standard tier ACR (upgrade to Premium for geo-replication)
- Start with 2-node AKS cluster
- Enable cluster autoscaler for dynamic scaling
- Use spot instances for non-production workloads

## Roadmap

- [ ] Add Helm charts
- [ ] Implement GitOps with Flux/ArgoCD
- [ ] Add Prometheus + Grafana monitoring
- [ ] Integrate Azure Key Vault for secrets
- [ ] Add ingress controller
- [ ] Implement blue-green deployments
- [ ] Add automated testing (unit/integration)
- [ ] Container image scanning

## Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:
- Create an issue in this repository
- Check Azure DevOps documentation
- Review AKS troubleshooting guide

## Resources

- [Azure Kubernetes Service Documentation](https://docs.microsoft.com/azure/aks/)
- [Azure DevOps Pipelines](https://docs.microsoft.com/azure/devops/pipelines/)
- [Azure Container Registry](https://docs.microsoft.com/azure/container-registry/)
- [Terraform Azure Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)

---

**Built with ❤️ for DevOps automation**
