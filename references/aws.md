# AWS Reference — Junior DevOps Survival Guide

## Table of Contents
1. AWS CLI Essentials
2. Core Services Map
3. EKS (Elastic Kubernetes Service)
4. Networking (VPC)
5. S3 Storage
6. IAM
7. Cost Management
8. Real-World Scenarios

---

## 1. AWS CLI Essentials

```bash
# Configure credentials
aws configure                              # interactive setup
aws configure list                         # show current config
aws sts get-caller-identity                # "who am I?" — verify your identity

# Common patterns
aws <service> list-<resources>
aws <service> describe-<resources>
aws <service> create-<resource> ...
aws <service> delete-<resource> ...

# Profile switching (multiple accounts)
aws configure --profile staging
aws s3 ls --profile staging
export AWS_PROFILE=staging                 # set for all commands in this shell

# Region
aws configure set region eu-west-1
export AWS_DEFAULT_REGION=eu-west-1
```

## 2. Core Services Map

| You need... | AWS service | Azure equivalent |
|-------------|------------|------------------|
| Kubernetes | EKS | AKS |
| Container registry | ECR | ACR |
| Virtual machines | EC2 | Azure VMs |
| Object storage | S3 | Blob Storage |
| Managed database | RDS / DynamoDB | Azure SQL / CosmosDB |
| DNS | Route 53 | Azure DNS |
| Load balancer (L4) | NLB | Azure Load Balancer |
| Load balancer (L7) | ALB | Application Gateway |
| Secrets | Secrets Manager / SSM | Key Vault |
| Monitoring | CloudWatch | Azure Monitor |
| CI/CD | CodePipeline / CodeBuild | Azure DevOps |
| Serverless | Lambda | Azure Functions |
| CDN | CloudFront | Azure CDN / Front Door |
| Networking | VPC | VNet |
| Identity | IAM | Entra ID |

## 3. EKS (Elastic Kubernetes Service)

### Create a cluster (using eksctl — the recommended tool)
```bash
# Install eksctl
brew install eksctl                        # macOS
# or download from GitHub releases

# Create cluster
eksctl create cluster \
  --name myapp-cluster \
  --region eu-west-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 4 \
  --managed

# Update kubeconfig
aws eks update-kubeconfig --name myapp-cluster --region eu-west-1

# Verify
kubectl get nodes
```

### Common EKS operations
```bash
# Scale node group
eksctl scale nodegroup \
  --cluster myapp-cluster \
  --name standard-workers \
  --nodes 3

# Upgrade cluster
eksctl upgrade cluster --name myapp-cluster

# Delete cluster (careful!)
eksctl delete cluster --name myapp-cluster
```

### ECR (Container Registry)
```bash
# Create repository
aws ecr create-repository --repository-name myapp

# Login to ECR
aws ecr get-login-password --region eu-west-1 | \
  docker login --username AWS --password-stdin <account-id>.dkr.ecr.eu-west-1.amazonaws.com

# Push an image
docker tag myapp:latest <account-id>.dkr.ecr.eu-west-1.amazonaws.com/myapp:latest
docker push <account-id>.dkr.ecr.eu-west-1.amazonaws.com/myapp:latest
```

## 4. Networking (VPC)

### Key concepts
- **VPC** — your isolated network (like Azure VNet)
- **Subnet** — a range of IPs within a VPC
  - **Public subnet** — has internet access (via Internet Gateway)
  - **Private subnet** — no direct internet access (more secure)
- **Internet Gateway** — connects VPC to the internet
- **NAT Gateway** — lets private subnets reach the internet (outbound only)
- **Security Group** — stateful firewall per resource
- **NACL** — stateless firewall per subnet (usually leave at default)

### Typical architecture
```
Internet
  ↓
Internet Gateway
  ↓
Public Subnet (ALB, NAT Gateway)
  ↓
Private Subnet (App servers, EKS nodes)
  ↓
Private Subnet (Databases, no internet)
```

### AWS CLI networking
```bash
# Create VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16

# Create subnet
aws ec2 create-subnet --vpc-id vpc-xxx --cidr-block 10.0.1.0/24

# Describe security groups
aws ec2 describe-security-groups --group-ids sg-xxx

# Add inbound rule
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxx \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0
```

## 5. S3 Storage

```bash
# Buckets
aws s3 ls                                  # list buckets
aws s3 mb s3://my-bucket-name              # create bucket
aws s3 rb s3://my-bucket-name              # remove empty bucket

# Files
aws s3 cp myfile.txt s3://my-bucket/       # upload
aws s3 cp s3://my-bucket/myfile.txt .      # download
aws s3 sync ./local-dir s3://my-bucket/    # sync a directory
aws s3 ls s3://my-bucket/                  # list files

# Useful flags
aws s3 cp --recursive ./dir s3://bucket/   # upload entire directory
aws s3 rm s3://bucket/file.txt             # delete a file
aws s3 rm s3://bucket/ --recursive         # delete everything (careful!)
```

### S3 for Terraform state
```hcl
terraform {
  backend "s3" {
    bucket         = "mycompany-terraform-state"
    key            = "myapp/terraform.tfstate"
    region         = "eu-west-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

## 6. IAM (Identity and Access Management)

### Core concepts
- **User** — a person (has username + credentials)
- **Group** — a collection of users (attach policies to groups, not individual users)
- **Role** — temporary credentials for services (EC2 instances, Lambda functions, etc.)
- **Policy** — a JSON document defining permissions

### Best practices
- **Use roles, not access keys** — roles provide temporary credentials automatically
- **Use groups** — assign policies to groups, add users to groups
- **Enable MFA** on all human accounts
- **Use least privilege** — start with no access, add what's needed
- **Never use the root account** for daily work
- **Audit with IAM Access Analyzer**

### Check your own permissions
```bash
aws sts get-caller-identity                # who am I?
aws iam list-attached-user-policies --user-name myuser  # my policies
```

## 7. Cost Management

### Tips
- **Use free tier** where possible (750hrs/month EC2 t2.micro for 12 months)
- **Terminate unused resources** — EC2 instances, EBS volumes, Elastic IPs
- **Use spot instances** for dev/test (up to 90% cheaper)
- **Reserved instances** for stable production (save up to 72%)
- **S3 lifecycle policies** — move old data to cheaper storage tiers
- **Set billing alarms** in CloudWatch

```bash
# Set up a billing alarm
aws cloudwatch put-metric-alarm \
  --alarm-name "MonthlyBillingAlarm" \
  --metric-name EstimatedCharges \
  --namespace AWS/Billing \
  --statistic Maximum \
  --period 21600 \
  --threshold 100 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions <sns-topic-arn>

# Check current costs
aws ce get-cost-and-usage \
  --time-period Start=2025-03-01,End=2025-03-31 \
  --granularity MONTHLY \
  --metrics BlendedCost
```

## 8. Real-World Scenarios

### "Set up a new project on AWS"
1. Create a VPC with public and private subnets
2. Set up an EKS cluster in the private subnets
3. Create an ECR repository for your images
4. Create an ALB in the public subnet
5. Set up IAM roles for EKS service accounts
6. Store secrets in Secrets Manager
7. Set up CloudWatch for monitoring
8. Configure billing alerts
9. Set up CI/CD (GitHub Actions with OIDC for AWS)

### "Migrate from Azure to AWS (or vice versa)"
- The concepts are the same, the names differ (see the service map above)
- VNet = VPC, NSG ≈ Security Group, AKS ≈ EKS, ACR ≈ ECR
- Terraform makes this easier — change the provider, keep the structure
- The biggest difference: IAM model (AWS is more granular, Azure uses Entra ID)
