# Azure DevOps to AKS Pipeline - RUNBOOK

## Table of Contents
1. [Prerequisites Setup](#prerequisites-setup)
2. [Infrastructure Provisioning with Terraform](#infrastructure-provisioning-with-terraform)
3. [Azure DevOps Pipeline Configuration](#azure-devops-pipeline-configuration)
4. [Local Development & Testing](#local-development--testing)
5. [Troubleshooting Guide](#troubleshooting-guide)
6. [Maintenance & Operations](#maintenance--operations)

---

## Prerequisites Setup

### 1. Install Required Tools

#### Install Azure CLI
```bash
# For macOS (run in Terminal)
# Downloads and installs the Azure command-line interface
brew install azure-cli

# For Linux (run in Terminal)
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# For Windows (run in PowerShell as Administrator)
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi
Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'

# Verify installation - should show version number
az --version
```

**What this does:** Installs the Azure CLI tool that allows you to manage Azure resources from the command line.

**Where to run:** In your local terminal/command prompt.

#### Install Terraform
```bash
# For macOS (run in Terminal)
# Installs Terraform for infrastructure as code
brew tap hashicorp/tap
brew install hashicorp/terraform

# For Linux
wget https://releases.hashicorp.com/terraform/1.6.0/terraform_1.6.0_linux_amd64.zip
unzip terraform_1.6.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/

# Verify installation - should show Terraform version
terraform --version
```

**What this does:** Installs Terraform, a tool for building infrastructure using code.

**Where to run:** In your local terminal.

#### Install kubectl
```bash
# For macOS (run in Terminal)
# kubectl is the Kubernetes command-line tool
brew install kubectl

# For Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify installation - should show kubectl version
kubectl version --client
```

**What this does:** Installs kubectl to interact with Kubernetes clusters.

**Where to run:** In your local terminal.

#### Install Docker
```bash
# For macOS - Download Docker Desktop from:
# https://www.docker.com/products/docker-desktop

# For Linux (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install docker.io
sudo systemctl start docker
sudo systemctl enable docker

# Verify installation - should show Docker version
docker --version
```

**What this does:** Installs Docker for building and running containers.

**Where to run:** In your local terminal.

### 2. Azure Authentication

```bash
# Login to Azure
# This opens a browser window for authentication
az login

# WHAT THIS DOES: Authenticates you with Azure
# WHEN TO RUN: Before running any Azure commands
# WHERE: Local terminal

# Set your subscription (if you have multiple)
# Replace <subscription-id> with your actual subscription ID
az account set --subscription <subscription-id>

# WHAT THIS DOES: Sets the active Azure subscription
# HOW TO GET SUBSCRIPTION ID: Run 'az account list' to see all subscriptions
# WHERE: Local terminal

# Verify you're logged in
az account show

# WHAT THIS DOES: Shows current subscription details
# EXPECTED OUTPUT: JSON with your subscription information
```

---

## Infrastructure Provisioning with Terraform

### Step 1: Clone the Repository

```bash
# Navigate to your workspace directory
# Replace ~/workspace with your preferred location
cd ~/workspace

# WHAT THIS DOES: Changes to your workspace directory
# WHERE TO RUN: Local terminal

# Clone the repository
# Downloads the project files to your local machine
git clone https://github.com/Noxsup/azure-devops-aks-pipeline.git

# WHAT THIS DOES: Downloads all project files from GitHub
# WHERE TO RUN: Local terminal

# Navigate into the project
cd azure-devops-aks-pipeline

# WHAT THIS DOES: Enters the project directory
# WHERE TO RUN: Local terminal
```

### Step 2: Configure Terraform Variables

```bash
# Navigate to terraform directory
cd terraform

# WHAT THIS DOES: Enters the terraform configuration folder
# WHERE TO RUN: Local terminal from project root

# Create terraform.tfvars file with your configuration
# This file contains your specific settings
cat > terraform.tfvars << 'EOF'
# ACR Name must be globally unique across all Azure
# Only alphanumeric characters allowed, no hyphens
acr_name = "myacrregistry12345"  # CHANGE THIS to your unique name

# Name for your AKS cluster
aks_cluster_name = "my-aks-cluster"  # CHANGE THIS if desired

# Resource group name - container for all resources
resource_group_name = "aks-devops-rg"

# Azure region - where resources will be created
location = "eastus"  # CHANGE THIS to your preferred region

# Number of nodes in the cluster
node_count = 2

# VM size for cluster nodes
vm_size = "Standard_DS2_v2"
EOF

# WHAT THIS DOES: Creates a configuration file with your settings
# IMPORTANT: Must change acr_name to something unique
# WHERE TO RUN: Local terminal in terraform/ directory
```

**Configuration Guide:**
- `acr_name`: Must be 5-50 characters, globally unique, alphanumeric only
- `location`: Choose closest Azure region (eastus, westus2, westeurope, etc.)
- `node_count`: Start with 2, can scale later
- `vm_size`: Standard_DS2_v2 is good for dev/test

### Step 3: Initialize Terraform

```bash
# Initialize Terraform
# Downloads required providers and modules
terraform init

# WHAT THIS DOES:
# - Downloads Azure provider plugin
# - Sets up backend for state storage
# - Prepares working directory
# WHERE TO RUN: Local terminal in terraform/ directory
# EXPECTED OUTPUT: "Terraform has been successfully initialized!"
```

### Step 4: Review Terraform Plan

```bash
# Generate execution plan
# Shows what will be created without making changes
terraform plan

# WHAT THIS DOES:
# - Compares desired state with current state
# - Shows resources to be created/modified/destroyed
# - Validates configuration
# WHERE TO RUN: Local terminal in terraform/ directory
# EXPECTED OUTPUT: List of resources to be created
# REVIEW: Check the plan carefully before applying
```

### Step 5: Apply Terraform Configuration

```bash
# Apply the configuration
# This CREATES the actual Azure resources
terraform apply

# WHAT THIS DOES:
# - Creates resource group
# - Provisions Azure Container Registry
# - Creates AKS cluster with specified nodes
# - Configures ACR pull permissions for AKS
# WHERE TO RUN: Local terminal in terraform/ directory
# DURATION: 10-15 minutes
# WHEN PROMPTED: Type 'yes' to confirm

# Or apply without prompt (use carefully)
terraform apply -auto-approve

# WHAT THIS DOES: Same as above but skips confirmation
# USE WHEN: You're confident in the plan
# WARNING: This makes changes immediately
```

**During Apply:**
- Wait for completion (10-15 minutes)
- Do not interrupt the process
- Save the output values (ACR name, AKS name, etc.)

### Step 6: Configure kubectl Access

```bash
# Get AKS credentials
# This configures kubectl to connect to your cluster
az aks get-credentials \
  --resource-group aks-devops-rg \
  --name my-aks-cluster

# WHAT THIS DOES:
# - Downloads cluster credentials
# - Updates ~/.kube/config file
# - Sets current context to this cluster
# WHERE TO RUN: Local terminal
# REPLACE: Use your actual resource group and cluster names

# Verify connection
# Lists nodes in your cluster
kubectl get nodes

# WHAT THIS DOES: Shows all nodes in the AKS cluster
# EXPECTED OUTPUT: 2 nodes in "Ready" status
# IF FAILS: Check credentials and cluster status
```

---

## Azure DevOps Pipeline Configuration

### Step 1: Create Azure DevOps Project

**Navigate to Azure DevOps:**
1. Go to https://dev.azure.com
2. Sign in with your Azure account
3. Click "New Project"
4. Enter project name: "AKS-Pipeline"
5. Select visibility: Private
6. Click "Create"

**What this does:** Creates a workspace for your CI/CD pipelines.

### Step 2: Create Service Connections

#### ACR Service Connection

**In Azure DevOps Portal:**

```
1. Navigate to Project Settings (bottom left)
2. Click "Service connections"
3. Click "New service connection"
4. Select "Docker Registry"
5. Choose "Azure Container Registry"
6. Configure:
   - Authentication type: Service Principal
   - Subscription: Select your subscription
   - Azure Container Registry: Select your ACR
   - Service connection name: ACR-Connection
7. Click "Save"
```

**What this does:** Allows Azure DevOps to push images to your ACR.

**Why needed:** Pipeline needs permission to store Docker images.

####
 AKS Service Connection

**In Azure DevOps Portal:**

```
1. Click "New service connection" again
2. Select "Kubernetes"
3. Choose "Azure Subscription"
4. Configure:
   - Subscription: Select your subscription
   - Cluster: Select your AKS cluster
   - Namespace: default
   - Service connection name: AKS-Connection
5. Click "Save"
```

**What this does:** Allows Azure DevOps to deploy to your AKS cluster.

**Why needed:** Pipeline needs permission to create/update Kubernetes resources.

### Step 3: Configure Pipeline Variables

**In Azure DevOps:**

```
1. Go to Pipelines > Pipelines
2. Select your pipeline (or create new)
3. Click "Edit"
4. Click "Variables" (top right)
5. Add these variables:
   - ACR_NAME: your-acr-name (from terraform output)
   - AKS_RESOURCE_GROUP: aks-devops-rg
   - AKS_CLUSTER_NAME: my-aks-cluster
6. Click "Save"
```

**What this does:** Stores configuration values for the pipeline.

**Where to find values:** Run `terraform output` in terraform/ directory.

### Step 4: Create Pipeline

```bash
# Push code to your Azure DevOps repository
# Or connect to GitHub repository

# In Azure DevOps:
1. Go to Pipelines > Pipelines
2. Click "New Pipeline"
3. Select "GitHub" (or "Azure Repos")
4. Select your repository
5. Select "Existing Azure Pipelines YAML file"
6. Path: /azure-pipelines.yml
7. Click "Continue"
8. Click "Run"
```

**What this does:** Creates and runs the CI/CD pipeline.

**Expected:** Pipeline builds Docker image, pushes to ACR, deploys to AKS.

---

## Local Development & Testing

### Test Application Locally

```bash
# Navigate to app directory
cd app

# WHAT THIS DOES: Enters the application code directory
# WHERE TO RUN: Local terminal from project root

# Install dependencies
npm install

# WHAT THIS DOES:
# - Downloads Node.js packages
# - Installs Express and dependencies
# WHERE TO RUN: Local terminal in app/ directory
# DURATION: 1-2 minutes

# Run the application
npm start

# WHAT THIS DOES: Starts the Node.js server
# WHERE TO RUN: Local terminal in app/ directory
# EXPECTED OUTPUT: "Server running on port 3000"
# KEEP RUNNING: Leave this terminal open
```

**Test the endpoints:**

```bash
# In a NEW terminal window

# Test root endpoint
curl http://localhost:3000

# WHAT THIS DOES: Sends HTTP request to your app
# EXPECTED OUTPUT: JSON with app info
# IF FAILS: Check if npm start is still running

# Test health endpoint
curl http://localhost:3000/health

# WHAT THIS DOES: Checks application health
# EXPECTED OUTPUT: {"status":"healthy"}
```

### Build and Test Docker Image

```bash
# Stop npm start (Ctrl+C) and return to project root
cd ..

# Build Docker image
# Creates containerized version of your app
docker build -t azure-aks-app:local .

# WHAT THIS DOES:
# - Reads Dockerfile
# - Builds multi-stage image
# - Tags as azure-aks-app:local
# WHERE TO RUN: Project root directory
# DURATION: 2-5 minutes (first time)

# Run container
# Starts your app in a Docker container
docker run -d -p 3000:3000 --name test-app azure-aks-app:local

# WHAT THIS DOES:
# -d: Runs in background
# -p 3000:3000: Maps port 3000 to localhost
# --name test-app: Names the container
# WHERE TO RUN: Local terminal

# Test the containerized app
curl http://localhost:3000

# WHAT THIS DOES: Tests the Docker container
# EXPECTED OUTPUT: Same JSON as before

# View container logs
docker logs test-app

# WHAT THIS DOES: Shows application logs
# USE WHEN: Debugging issues

# Stop and remove container
docker stop test-app
docker rm test-app

# WHAT THIS DOES: Cleans up test container
# WHEN TO RUN: After testing complete
```

### Test Kubernetes Manifests

```bash
# Make sure kubectl is configured (see Step 6 earlier)

# Apply manifests to your cluster
kubectl apply -f k8s/

# WHAT THIS DOES:
# - Creates deployment with 3 replicas
# - Creates LoadBalancer service
# WHERE TO RUN: Local terminal from project root
# DURATION: 2-3 minutes for LoadBalancer IP

# Check deployment status
kubectl get deployments

# WHAT THIS DOES: Shows deployment state
# EXPECTED OUTPUT: azure-aks-app with 3/3 ready
# IF NOT READY: Wait or check pods

# Check pods
kubectl get pods

# WHAT THIS DOES: Lists all pods
# EXPECTED OUTPUT: 3 pods in "Running" status
# IF PENDING/ERROR: Run kubectl describe pod <pod-name>

# Check service
kubectl get service azure-aks-app-service

# WHAT THIS DOES: Shows service and EXTERNAL-IP
# WAIT FOR: EXTERNAL-IP to change from <pending>
# DURATION: 2-5 minutes for Azure to assign IP

# Get external IP
EXTERNAL_IP=$(kubectl get service azure-aks-app-service -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo $EXTERNAL_IP

# WHAT THIS DOES: Extracts and displays external IP
# WHERE TO RUN: Local terminal
# SAVE THIS IP: You'll use it to access your app

# Test the deployed application
curl http://$EXTERNAL_IP

# WHAT THIS DOES: Tests your app running in AKS
# EXPECTED OUTPUT: JSON response from your app
# IF TIMEOUT: Check service and pod status
```

---

## Troubleshooting Guide

### Pipeline Failures

#### Issue: "Failed to push image to ACR"

```bash
# Check ACR permissions
az acr show --name <your-acr-name> --query "adminUserEnabled"

# WHAT THIS DOES: Checks if admin access is enabled
# WHERE TO RUN: Local terminal
# EXPECTED: true

# If false, enable admin user
az acr update --name <your-acr-name> --admin-enabled true

# WHAT THIS DOES: Enables ACR admin access
# WHEN TO RUN: If admin user is disabled

# Verify service connection in Azure DevOps
# Go to: Project Settings > Service Connections > ACR-Connection
# Click: "Verify" to test connection
```

#### Issue: "Unable to connect to AKS"

```bash
# Refresh AKS credentials
az aks get-credentials \
  --resource-group aks-devops-rg \
  --name my-aks-cluster \
  --overwrite-existing

# WHAT THIS DOES: Refreshes kubectl credentials
# WHEN TO RUN: If kubectl commands fail
# WHERE TO RUN: Local terminal

# Check AKS status
az aks show --resource-group aks-devops-rg --name my-aks-cluster --query "powerState"

# WHAT THIS DOES: Shows if cluster is running
# EXPECTED OUTPUT: {"code": "Running"}

# Start AKS if stopped
az aks start --resource-group aks-devops-rg --name my-aks-cluster

# WHAT THIS DOES: Starts the AKS cluster
# DURATION: 5-10 minutes
# USE WHEN: Cluster was stopped to save costs
```

### Application Issues

#### Issue: Pods not starting

```bash
# Describe pod to see events
kubectl describe pod -l app=azure-aks-app

# WHAT THIS DOES: Shows detailed pod information
# LOOK FOR: "Events" section at bottom
# COMMON ISSUES: ImagePullBackOff, CrashLoopBackOff

# Check pod logs
kubectl logs -l app=azure-aks-app

# WHAT THIS DOES: Shows application logs
# LOOK FOR: Error messages, stack traces

# If ImagePullBackOff
# Check ACR-AKS integration
az aks check-acr \
  --resource-group aks-devops-rg \
  --name my-aks-cluster \
  --acr <your-acr-name>

# WHAT THIS DOES: Verifies AKS can pull from ACR
# EXPECTED OUTPUT: "ACR check passed"
# IF FAILS: Run terraform apply again
```

#### Issue: Cannot access application via LoadBalancer

```bash
# Check service status
kubectl get service azure-aks-app-service

# LOOK FOR:
# - EXTERNAL-IP should not be <pending>
# - TYPE should be LoadBalancer
# - PORT should show 80:xxxxx/TCP

# If EXTERNAL-IP is <pending> for >5 minutes
kubectl describe service azure-aks-app-service

# LOOK FOR: Events section for errors
# COMMON ISSUE: Azure quota limits

# Test from within cluster
kubectl run test-curl --image=curlimages/curl -i --rm --restart=Never -- \
  curl http://azure-aks-app-service

# WHAT THIS DOES: Tests service from inside cluster
# EXPECTED OUTPUT: Your app's JSON response
# IF THIS WORKS: Issue is with LoadBalancer
# IF THIS FAILS: Issue is with app/deployment
```

### Terraform Issues

#### Issue: "ACR name already exists"

```bash
# ACR names are globally unique
# Change acr_name in terraform.tfvars

# Check if name is available
az acr check-name --name <new-acr-name>

# WHAT THIS DOES: Verifies name availability
# EXPECTED OUTPUT: {"nameAvailable": true}
# IF FALSE: Try a different name

# Then run terraform apply again
terraform apply
```

#### Issue: "Quota exceeded"

```bash
# Check your Azure quotas
az vm list-usage --location eastus --output table

# WHAT THIS DOES: Shows quota usage
# LOOK FOR: StandardDSv2Family cores

# Request quota increase:
# 1. Go to Azure Portal
# 2. Search for "Quotas"
# 3. Select "Compute"
# 4. Request increase for your region
```

---

## Maintenance & Operations

### Viewing Logs

```bash
# View all pod logs
kubectl logs -l app=azure-aks-app --all-containers=true

# WHAT THIS DOES: Shows logs from all app pods
# WHERE TO RUN: Local terminal

# Follow logs in real-time
kubectl logs -f -l app=azure-aks-app

# WHAT THIS DOES: Streams logs continuously
# USE WHEN: Debugging live issues
# STOP WITH: Ctrl+C

# View logs from specific pod
kubectl logs <pod-name>

# WHAT THIS DOES: Shows logs from one pod
# GET POD NAME: kubectl get pods
```

### Scaling the Application

```bash
# Scale to 5 replicas
kubectl scale deployment azure-aks-app --replicas=5

# WHAT THIS DOES: Increases pod count to 5
# WHERE TO RUN: Local terminal
# WHEN TO USE: Handle more traffic

# Verify scaling
kubectl get deployments

# EXPECTED OUTPUT: 5/5 ready

# Scale down
kubectl scale deployment azure-aks-app --replicas=2

# WHAT THIS DOES: Reduces pod count to 2
# WHEN TO USE: Reduce costs during low traffic
```

### Updating the Application

```bash
# After making code changes:

# 1. Commit and push to Git
git add .
git commit -m "Update application"
git push

# WHAT THIS DOES: Triggers Azure DevOps pipeline
# PIPELINE WILL: Build new image, deploy to AKS
# DURATION: 5-10 minutes

# 2. Monitor pipeline in Azure DevOps
# Go to: Pipelines > Recent runs

# 3. Verify deployment
kubectl rollout status deployment azure-aks-app

# WHAT THIS DOES: Shows rollout progress
# EXPECTED OUTPUT: "successfully rolled out"

# 4. Check new pods
kubectl get pods

# LOOK FOR: New pods with recent AGE
```

### Rolling Back

```bash
# View rollout history
kubectl rollout history deployment azure-aks-app

# WHAT THIS DOES: Shows previous revisions
# WHERE TO RUN: Local terminal

# Rollback to previous version
kubectl rollout undo deployment azure-aks-app

# WHAT THIS DOES: Reverts to last working version
# WHEN TO USE: After bad deployment
# DURATION: 1-2 minutes

# Rollback to specific revision
kubectl rollout undo deployment azure-aks-app --to-revision=2

# WHAT THIS DOES: Reverts to revision 2
# GET REVISION NUMBER: From rollout history
```

### Stopping/Starting AKS (Cost Savings)

```bash
# Stop AKS cluster (stops billing for nodes)
az aks stop --resource-group aks-devops-rg --name my-aks-cluster

# WHAT THIS DOES: Stops all nodes, keeps config
# WHEN TO USE: Not using cluster for extended time
# DURATION: 5-10 minutes
# NOTE: Does NOT delete resources

# Start AKS cluster
az aks start --resource-group aks-devops-rg --name my-aks-cluster

# WHAT THIS DOES: Restarts all nodes
# DURATION: 5-10 minutes
# NOTE: All deployments remain intact
```

### Cleanup/Destroy Everything

```bash
# Delete Kubernetes resources first
kubectl delete -f k8s/

# WHAT THIS DOES: Removes deployments and services
# WHERE TO RUN: Local terminal from project root
# WHY FIRST: Releases LoadBalancer IP

# Destroy all Azure infrastructure
cd terraform
terraform destroy

# WHAT THIS DOES: Deletes ALL Azure resources
# - Deletes AKS cluster
# - Deletes ACR
# - Deletes resource group
# WHERE TO RUN: terraform/ directory
# DURATION: 10-15 minutes
# WHEN PROMPTED: Type 'yes' to confirm
# WARNING: This is irreversible!

# Or auto-approve (careful!)
terraform destroy -auto-approve

# WHAT THIS DOES: Destroys without confirmation
# USE WHEN: Absolutely sure
```

### Monitoring Commands Quick Reference

```bash
# Check cluster health
kubectl get nodes
kubectl get pods --all-namespaces

# Check specific resources
kubectl get deployments
kubectl get services
kubectl get ingress

# Detailed information
kubectl describe deployment azure-aks-app
kubectl describe service azure-aks-app-service

# Resource usage
kubectl top nodes
kubectl top pods

# Events (troubleshooting)
kubectl get events --sort-by='.lastTimestamp'

# Port forwarding (local testing)
kubectl port-forward service/azure-aks-app-service 8080:80
# Then access at: http://localhost:8080
```

---

## Summary Checklist

### Initial Setup
- [ ] Install Azure CLI, Terraform, kubectl, Docker
- [ ] Login to Azure (`az login`)
- [ ] Clone repository
- [ ] Configure terraform.tfvars
- [ ] Run `terraform init`
- [ ] Run `terraform apply`
- [ ] Configure kubectl with `az aks get-credentials`

### Azure DevOps Setup
- [ ] Create Azure DevOps project
- [ ] Create ACR service connection
- [ ] Create AKS service connection
- [ ] Configure pipeline variables
- [ ] Create pipeline from azure-pipelines.yml
- [ ] Run pipeline

### Verification
- [ ] Check pipeline runs successfully
- [ ] Verify pods are running (`kubectl get pods`)
- [ ] Get service external IP (`kubectl get service`)
- [ ] Test application (`curl http://<EXTERNAL-IP>`)
- [ ] Monitor logs (`kubectl logs -l app=azure-aks-app`)

### Regular Operations
- [ ] Monitor pipeline runs after git push
- [ ] Check pod health regularly
- [ ] Review logs for errors
- [ ] Scale as needed
- [ ] Update application via git push

---

**Need Help?**
- Check Azure DevOps pipeline logs
- Review kubectl pod descriptions
- Check Azure Portal for resource status
- Review this RUNBOOK for specific commands

**Remember:**
- Always run commands from the correct directory
- Replace placeholder values with your actual values
- Wait for operations to complete before moving to next step
- Save outputs from terraform and Azure CLI commands

