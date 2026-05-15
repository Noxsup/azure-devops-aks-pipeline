# Pre-Deployment Checklist

## ⚠️ CRITICAL: Complete ALL Steps Before Deployment

This checklist contains **mandatory changes** required before deploying this Azure DevOps to AKS pipeline. Every placeholder value MUST be replaced with your actual Azure environment details.

---

## 📋 Required Changes by File

### 1️⃣ Terraform Configuration Files

#### File: `terraform/variables.tf`
**WHAT TO CHANGE:**
```hcl
# CHANGE THESE DEFAULT VALUES:
variable "resource_group_name" {
  default = "YOUR_RG_NAME_HERE"  # ← Replace with your resource group name
}

variable "location" {
  default = "eastus"  # ← Replace with your preferred Azure region (eastus, westus2, centralindia, etc.)
}

variable "acr_name" {
  default = "YOUR_ACR_NAME_HERE"  # ← Must be globally unique, lowercase, alphanumeric only
}

variable "aks_cluster_name" {
  default = "YOUR_AKS_NAME_HERE"  # ← Your AKS cluster name
}

variable "node_count" {
  default = 2  # ← Adjust based on your needs (2-5 recommended for dev)
}

variable "vm_size" {
  default = "Standard_DS2_v2"  # ← Change if you need different VM size
}
```

**HOW TO CHANGE:**
```bash
# LOCATION: Open terraform/variables.tf in your editor
# METHOD 1: Edit the file directly
code terraform/variables.tf

# METHOD 2: Or create terraform.tfvars file (recommended)
cat > terraform/terraform.tfvars <<EOF
resource_group_name = "aks-demo-rg"
location            = "centralindia"
acr_name            = "aksdemoacr2024"  # Must be globally unique!
aks_cluster_name    = "aks-demo-cluster"
node_count          = 2
vm_size             = "Standard_DS2_v2"
EOF
```

**WHERE TO RUN:** In your local terminal at project root

**VALIDATION:**
```bash
# After changes, run:
cd terraform
terraform init
terraform plan

# Expected output: Plan should show resources to be created with YOUR values
# Check the plan output carefully for your resource names
```

---

### 2️⃣ Kubernetes Deployment Manifest

#### File: `k8s/deployment.yaml`
**WHAT TO CHANGE:**
```yaml
spec:
  containers:
  - name: node-app
    image: YOUR_ACR_NAME_HERE.azurecr.io/node-app:latest  # ← Replace YOUR_ACR_NAME_HERE
```

**HOW TO CHANGE:**
```bash
# Example: If your ACR name is "aksdemoacr2024"
sed -i 's/YOUR_ACR_NAME_HERE/aksdemoacr2024/g' k8s/deployment.yaml

# Or manually edit:
code k8s/deployment.yaml
# Change: YOUR_ACR_NAME_HERE.azurecr.io/node-app:latest
# To:     aksdemoacr2024.azurecr.io/node-app:latest
```

**WHERE TO RUN:** Project root directory

**VALIDATION:**
```bash
# Verify the change:
grep "image:" k8s/deployment.yaml

# Expected output: Should show your ACR name, not placeholder
# image: aksdemoacr2024.azurecr.io/node-app:latest
```

---

### 3️⃣ Azure DevOps Pipeline Variables

#### File: `azure-pipelines.yml`
**WHAT TO CHANGE:**
```yaml
variables:
  azureSubscription: 'YOUR_SERVICE_CONNECTION_NAME'  # ← Azure service connection name
  acrName: 'YOUR_ACR_NAME_HERE'                      # ← Same ACR name from Terraform
  aksClusterName: 'YOUR_AKS_NAME_HERE'               # ← Same AKS cluster name
  resourceGroup: 'YOUR_RG_NAME_HERE'                 # ← Same resource group name
  imageRepository: 'node-app'
  dockerfilePath: '$(Build.SourcesDirectory)/Dockerfile'
  tag: '$(Build.BuildId)'
```

**HOW TO CHANGE:**
```bash
# Edit the file:
code azure-pipelines.yml

# Replace ALL placeholder values with your actual Azure resources:
# - YOUR_SERVICE_CONNECTION_NAME → 'Azure-DevOps-SC' (your service connection)
# - YOUR_ACR_NAME_HERE → 'aksdemoacr2024'
# - YOUR_AKS_NAME_HERE → 'aks-demo-cluster'
# - YOUR_RG_NAME_HERE → 'aks-demo-rg'
```

**WHERE TO RUN:** Project root or Azure DevOps web UI

**VALIDATION:**
```bash
# Check the file:
cat azure-pipelines.yml | grep -E "azureSubscription|acrName|aksClusterName|resourceGroup"

# Expected: No placeholder values (YOUR_*) should remain
```

---

### 4️⃣ Azure Service Connection (Azure DevOps)

**WHAT TO CREATE:**
You need an Azure Resource Manager service connection in Azure DevOps

**HOW TO CREATE:**
1. Go to Azure DevOps → Project Settings → Service connections
2. Click "New service connection"
3. Select "Azure Resource Manager"
4. Choose "Service principal (automatic)"
5. Select your subscription
6. Select your resource group (or leave empty for subscription-level)
7. Give it a name (e.g., "Azure-DevOps-SC")
8. Click "Save"

**WHERE TO RUN:** Azure DevOps web portal

**VALIDATION:**
- Service connection should appear in the list
- Test the connection using "Verify" button
- Use this exact name in `azure-pipelines.yml` under `azureSubscription`

---

## 🔧 Deployment Execution Order

### Step 1: Update All Configuration Files
```bash
# 1. Update Terraform variables (create terraform.tfvars)
cd terraform
cat > terraform.tfvars <<EOF
resource_group_name = "aks-demo-rg"
location            = "centralindia"
acr_name            = "aksdemoacr2024"
aks_cluster_name    = "aks-demo-cluster"
node_count          = 2
EOF

# 2. Update K8s deployment manifest
cd ..
sed -i 's/YOUR_ACR_NAME_HERE/aksdemoacr2024/g' k8s/deployment.yaml

# 3. Update Azure Pipelines file
# (Edit azure-pipelines.yml manually with your values)
```

### Step 2: Deploy Infrastructure with Terraform
```bash
# LOCATION: terraform/ directory
cd terraform

# Initialize Terraform
terraform init
# EXPECTED: Success message, providers downloaded

# Preview changes
terraform plan
# EXPECTED: Plan to create ~5 resources (RG, ACR, AKS, etc.)
# CHECK: All resource names match YOUR values

# Apply infrastructure
terraform apply
# WHEN PROMPTED: Type 'yes'
# WAIT: ~10-15 minutes for AKS cluster creation
# EXPECTED: "Apply complete! Resources: 5 added"
```

### Step 3: Configure kubectl Access
```bash
# Get AKS credentials
az aks get-credentials \
  --resource-group aks-demo-rg \
  --name aks-demo-cluster \
  --overwrite-existing

# EXPECTED: "Merged 'aks-demo-cluster' as current context"

# Verify cluster access
kubectl get nodes
# EXPECTED: 2 nodes in Ready status
```

### Step 4: Configure ACR Integration
```bash
# Attach ACR to AKS (allows AKS to pull images)
az aks update \
  --resource-group aks-demo-rg \
  --name aks-demo-cluster \
  --attach-acr aksdemoacr2024

# EXPECTED: Success message
# WAIT: ~2-3 minutes
```

### Step 5: Build and Push Docker Image (Manual Test)
```bash
# Login to ACR
az acr login --name aksdemoacr2024
# EXPECTED: "Login Succeeded"

# Build Docker image
docker build -t aksdemoacr2024.azurecr.io/node-app:v1 .
# EXPECTED: Build completes successfully

# Push to ACR
docker push aksdemoacr2024.azurecr.io/node-app:v1
# EXPECTED: Push complete

# Verify image in ACR
az acr repository list --name aksdemoacr2024
# EXPECTED: ["node-app"]
```

### Step 6: Deploy to Kubernetes (Manual Test)
```bash
# Apply Kubernetes manifests
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# EXPECTED: 
# deployment.apps/node-app created
# service/node-app-service created

# Check deployment status
kubectl get deployments
kubectl get pods
# EXPECTED: pods in Running status

# Get service external IP
kubectl get service node-app-service
# WAIT: 2-3 minutes for EXTERNAL-IP to appear
# EXPECTED: External IP assigned (e.g., 20.x.x.x)
```

### Step 7: Set Up Azure Pipeline
```bash
# 1. Commit all changes to Git
git add .
git commit -m "Configure deployment with actual Azure values"
git push origin main

# 2. In Azure DevOps:
#    - Go to Pipelines → New Pipeline
#    - Select GitHub (or your repo location)
#    - Choose your repository
#    - Select "Existing Azure Pipelines YAML file"
#    - Select /azure-pipelines.yml
#    - Click Run

# 3. Monitor pipeline execution
#    - Build stage should complete (~5 min)
#    - Deploy stage should complete (~3 min)
```

---

## ✅ Final Validation Checklist

### Infrastructure Validation
- [ ] `terraform plan` shows no changes (infrastructure is stable)
- [ ] Resource group exists in Azure Portal
- [ ] ACR exists and is accessible
- [ ] AKS cluster is running with correct node count
- [ ] ACR is attached to AKS cluster

### Kubernetes Validation
- [ ] `kubectl get nodes` shows all nodes Ready
- [ ] `kubectl get deployments` shows node-app deployment
- [ ] `kubectl get pods` shows pods in Running state
- [ ] `kubectl get service` shows external IP assigned
- [ ] Application is accessible via external IP

### Pipeline Validation
- [ ] Azure service connection created and tested
- [ ] Pipeline YAML has no placeholder values
- [ ] Pipeline runs successfully
- [ ] Docker image builds and pushes to ACR
- [ ] Kubernetes manifests apply successfully
- [ ] Application updates after pipeline run

### Configuration Validation
```bash
# Run these commands to verify all values are updated:

# Check Terraform
grep -r "YOUR_" terraform/
# EXPECTED: No matches (all placeholders replaced)

# Check Kubernetes manifests
grep -r "YOUR_" k8s/
# EXPECTED: No matches

# Check Azure Pipeline
grep "YOUR_" azure-pipelines.yml
# EXPECTED: No matches
```

---

## 🚨 Common Issues and Fixes

### Issue 1: ACR Name Already Exists
**Error:** `The registry name 'aksdemoacr2024' is not available`
**Fix:** ACR names must be globally unique. Choose a different name:
```bash
# Try adding random suffix:
acr_name = "aksdemoacr2024xyz"
# Or use your initials + date:
acr_name = "yourinitials20240115acr"
```

### Issue 2: Insufficient Azure Quota
**Error:** `Operation could not be completed as it results in exceeding approved quota`
**Fix:** Request quota increase or use smaller VM size:
```hcl
vm_size = "Standard_B2s"  # Smaller, cheaper alternative
```

### Issue 3: kubectl Cannot Connect
**Error:** `The connection to the server localhost:8080 was refused`
**Fix:** Re-fetch AKS credentials:
```bash
az aks get-credentials --resource-group aks-demo-rg --name aks-demo-cluster --overwrite-existing
```

### Issue 4: Pods Stuck in ImagePullBackOff
**Error:** `Failed to pull image "aksdemoacr2024.azurecr.io/node-app:latest"`
**Fix:** Re-attach ACR to AKS:
```bash
az aks update --resource-group aks-demo-rg --name aks-demo-cluster --attach-acr aksdemoacr2024
```

### Issue 5: Pipeline Fails with Authorization Error
**Error:** `Service principal does not have permission`
**Fix:** Grant service connection Contributor role:
1. Azure Portal → Subscriptions → Access control (IAM)
2. Add role assignment → Contributor
3. Assign to your service principal

---

## 📊 First Project Comparison

### Did We Use the Same Approach for the First Project?

**YES** - The first project (if referring to an earlier DevOps/cloud project) should follow the same comprehensive documentation pattern:

1. **RUNBOOK.md** with detailed command-by-command instructions
2. **README.md** with architecture overview and features
3. **Inline comments** in all configuration files
4. **Pre-deployment checklist** (like this file) for required changes
5. **Validation steps** after each major action

### Key Differences (if applicable):
- **Platform:** First project might be AWS/EKS vs. this Azure/AKS
- **CI/CD:** First project might use Jenkins/ArgoCD vs. Azure Pipelines
- **IaC Tool:** First project might use different Terraform modules

### Consistency Across Projects:
Both projects should have:
- ✅ Comprehensive RUNBOOK with "WHAT/WHERE/WHEN/WHY" comments
- ✅ Pre-deployment checklist with exact values to change
- ✅ Step-by-step validation commands
- ✅ Troubleshooting section for common errors
- ✅ Clear placeholder identification (YOUR_*, CHANGE_ME, etc.)

**To verify first project:** Check if it contains similar documentation files (RUNBOOK.md, DEPLOYMENT_CHECKLIST.md, or equivalent pre-deployment notes)

---

## 🎯 Quick Reference: All Values to Replace

| Placeholder | Example Value | Where to Change |
|-------------|---------------|------------------|
| `YOUR_RG_NAME_HERE` | `aks-demo-rg` | `terraform/variables.tf` or `terraform.tfvars`, `azure-pipelines.yml` |
| `YOUR_ACR_NAME_HERE` | `aksdemoacr2024` | `terraform/variables.tf` or `terraform.tfvars`, `k8s/deployment.yaml`, `azure-pipelines.yml` |
| `YOUR_AKS_NAME_HERE` | `aks-demo-cluster` | `terraform/variables.tf` or `terraform.tfvars`, `azure-pipelines.yml` |
| `YOUR_SERVICE_CONNECTION_NAME` | `Azure-DevOps-SC` | `azure-pipelines.yml` |
| `eastus` | `centralindia` | `terraform/variables.tf` or `terraform.tfvars` (your preferred region) |
| `node_count = 2` | `3` | `terraform/variables.tf` or `terraform.tfvars` (if you want more nodes) |

---

## 📝 Post-Deployment Notes

After successful deployment:

1. **Document your actual values** in a secure location (Azure Key Vault, LastPass, etc.)
2. **Save Terraform state** securely (consider Azure Storage backend)
3. **Enable monitoring** (Azure Monitor, Application Insights)
4. **Set up alerts** for cluster health and application availability
5. **Plan for updates** (kubectl rolling updates, blue-green deployments)
6. **Cost monitoring** (Azure Cost Management + Budgets)

---

## 🔒 Security Considerations

- [ ] Never commit `terraform.tfvars` with sensitive data to Git
- [ ] Add `terraform.tfvars` to `.gitignore`
- [ ] Use Azure Key Vault for secrets (database passwords, API keys)
- [ ] Enable Azure RBAC for AKS
- [ ] Scan Docker images for vulnerabilities (Trivy, Aqua)
- [ ] Use managed identities instead of service principals where possible
- [ ] Enable Azure Policy for compliance
- [ ] Review Network Security Groups and firewall rules

---

## ✨ Success Criteria

You've successfully completed pre-deployment when:

✅ All grep commands show ZERO placeholder values remaining  
✅ `terraform plan` completes without errors  
✅ Docker image builds and pushes to ACR  
✅ AKS cluster is accessible via kubectl  
✅ Application pods are Running  
✅ Service has external IP and responds to HTTP requests  
✅ Azure Pipeline runs end-to-end successfully  
✅ All validation checklists are checked  

---

**Last Updated:** January 2024  
**Maintainer:** DevOps Team  
**Questions?** Check RUNBOOK.md or raise an issue in the repository
