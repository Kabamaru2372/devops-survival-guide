# Azure Reference — Junior DevOps Survival Guide

## Table of Contents
1. Azure CLI Essentials
2. Core Services Map
3. AKS (Azure Kubernetes Service)
4. Azure DevOps
5. Azure Networking
6. Azure Storage
7. Cost Management
8. Real-World Scenarios

---

## 1. Azure CLI Essentials

```bash
# Login and account
az login                                   # login (opens browser)
az account list -o table                   # list subscriptions
az account set -s <subscription-id>        # switch subscription
az account show                            # current subscription

# Resource groups
az group list -o table
az group create -n myapp-rg -l westeurope

# Common patterns
az <service> list                          # list resources
az <service> show -n <name> -g <rg>        # details of one resource
az <service> create ...                    # create a resource
az <service> delete ...                    # delete a resource
```

## 2. Core Services Map

| You need... | Azure service | AWS equivalent |
|-------------|--------------|----------------|
| Kubernetes | AKS | EKS |
| Container registry | ACR | ECR |
| Virtual machines | Azure VMs | EC2 |
| Object storage | Blob Storage | S3 |
| Managed database | Azure SQL / CosmosDB | RDS / DynamoDB |
| DNS | Azure DNS | Route 53 |
| Load balancer (L4) | Azure Load Balancer | NLB |
| Load balancer (L7) | Application Gateway | ALB |
| Secrets | Key Vault | Secrets Manager |
| Monitoring | Azure Monitor / Log Analytics | CloudWatch |
| CI/CD | Azure DevOps / GitHub Actions | CodePipeline |
| Serverless | Azure Functions | Lambda |
| CDN | Azure CDN / Front Door | CloudFront |
| Networking | VNet | VPC |
| Identity | Entra ID (Azure AD) | IAM |

## 3. AKS (Azure Kubernetes Service)

### Create a cluster
```bash
# Create resource group
az group create -n myapp-rg -l westeurope

# Create AKS cluster
az aks create \
  -g myapp-rg \
  -n myapp-aks \
  --node-count 2 \
  --node-vm-size Standard_D2s_v5 \
  --enable-managed-identity \
  --generate-ssh-keys

# Get credentials (configures kubectl)
az aks get-credentials -g myapp-rg -n myapp-aks

# Verify
kubectl get nodes
```

### Common AKS operations
```bash
# Scale nodes
az aks scale -g myapp-rg -n myapp-aks --node-count 3

# Upgrade cluster
az aks get-upgrades -g myapp-rg -n myapp-aks -o table
az aks upgrade -g myapp-rg -n myapp-aks --kubernetes-version 1.28.0

# Start/stop cluster (save costs in dev)
az aks stop -g myapp-rg -n myapp-aks
az aks start -g myapp-rg -n myapp-aks

# View dashboard
az aks browse -g myapp-rg -n myapp-aks
```

### Attach ACR to AKS (so AKS can pull images)
```bash
az aks update -g myapp-rg -n myapp-aks --attach-acr <acr-name>
```

## 4. Azure DevOps

### Key components
- **Repos** — Git repositories (or use GitHub)
- **Pipelines** — CI/CD (YAML-based, similar to GitHub Actions)
- **Boards** — Work item tracking (like Jira)
- **Artifacts** — Package management (npm, NuGet, etc.)

### Azure Pipeline YAML (azure-pipelines.yml)
```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: 'ubuntu-latest'

stages:
- stage: Build
  jobs:
  - job: BuildJob
    steps:
    - task: NodeTool@0
      inputs:
        versionSpec: '20.x'
    - script: |
        npm ci
        npm run build
        npm test
      displayName: 'Build and Test'

- stage: Deploy
  dependsOn: Build
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - deployment: DeployProd
    environment: 'production'
    strategy:
      runOnce:
        deploy:
          steps:
          - script: echo "Deploying to production"
```

## 5. Azure Networking

### VNet basics
```bash
# Create VNet
az network vnet create \
  -g myapp-rg \
  -n myapp-vnet \
  --address-prefix 10.0.0.0/16 \
  --subnet-name default \
  --subnet-prefix 10.0.1.0/24

# Create NSG (firewall)
az network nsg create -g myapp-rg -n myapp-nsg

# Add rule
az network nsg rule create \
  -g myapp-rg \
  --nsg-name myapp-nsg \
  -n allow-http \
  --priority 100 \
  --destination-port-ranges 80 443 \
  --protocol Tcp \
  --access Allow
```

## 6. Azure Storage

```bash
# Create storage account
az storage account create \
  -n mystorageaccount \
  -g myapp-rg \
  -l westeurope \
  --sku Standard_LRS

# Create container (like an S3 bucket)
az storage container create -n mycontainer --account-name mystorageaccount

# Upload a file
az storage blob upload \
  --account-name mystorageaccount \
  --container-name mycontainer \
  --file ./myfile.txt \
  --name myfile.txt
```

## 7. Cost Management

### Tips for keeping costs down
- **Stop/deallocate dev resources** when not in use (AKS, VMs)
- **Use spot instances** for non-critical workloads
- **Right-size VMs** — start small, scale up when needed
- **Set budget alerts** in Azure Cost Management
- **Use reserved instances** for stable production workloads (save up to 72%)
- **Delete unused resources** — check for orphaned disks, public IPs, load balancers
- **Use `az advisor`** for cost optimization recommendations

```bash
# Check estimated costs
az consumption usage list --top 10 -o table

# Set a budget alert
az consumption budget create \
  --budget-name monthly-budget \
  --amount 500 \
  --category Cost \
  --time-grain Monthly
```

## 8. Real-World Scenarios

### "Set up a new project on Azure"
1. Create a resource group
2. Create a VNet with subnets
3. Create an AKS cluster
4. Create an ACR and attach it to AKS
5. Set up Key Vault for secrets
6. Configure monitoring (Azure Monitor)
7. Set up CI/CD (GitHub Actions or Azure DevOps)
8. Set a budget alert

### "Debug an AKS issue"
1. `az aks get-credentials` to connect
2. `kubectl get pods -A` — find unhealthy pods
3. `kubectl describe pod <pod>` — check events
4. `kubectl logs <pod>` — check app logs
5. Check Azure Portal → AKS → Insights for cluster-level metrics
6. Check NSGs if networking issues
