# Terraform Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. Essential Commands
3. HCL Language Basics
4. State Management
5. Modules
6. Azure Examples
7. AWS Examples
8. Best Practices
9. Debugging
10. Real-World Scenarios

---

## 1. Mental Model

Terraform is like an architect's blueprint for your infrastructure. You describe WHAT you want
(a server, a database, a network), and Terraform figures out HOW to create it. If you change the
blueprint, Terraform calculates the diff and only changes what's needed.

Key concepts:
- **Provider** — the plugin that talks to a cloud (azurerm for Azure, aws for AWS)
- **Resource** — a single piece of infrastructure (a VM, a storage bucket, a DNS record)
- **State** — Terraform's memory of what it has created (a JSON file)
- **Plan** — a preview of what Terraform WILL do (like a dry run)
- **Apply** — actually make the changes
- **Module** — a reusable package of Terraform code (like a function)

## 2. Essential Commands

```bash
# Setup
terraform init                    # download providers and modules (run first!)
terraform init -upgrade           # update providers to latest allowed versions

# The core workflow
terraform plan                    # show what will change (SAFE — read-only)
terraform apply                   # make the changes (asks for confirmation)
terraform apply -auto-approve     # skip confirmation (use in CI/CD only!)

# Inspection
terraform show                    # show current state
terraform state list              # list all resources in state
terraform state show <resource>   # details of a specific resource
terraform output                  # show output values
terraform providers               # show required providers

# Destruction
terraform destroy                 # destroy ALL managed resources (DANGEROUS)
terraform destroy -target=<r>     # destroy a specific resource

# Formatting & validation
terraform fmt                     # auto-format your .tf files
terraform fmt -check              # check formatting without changing (for CI)
terraform validate                # check syntax and configuration errors

# Import existing resources
terraform import <resource> <id>  # bring existing infra under Terraform management

# Workspace management (for multiple environments)
terraform workspace list
terraform workspace new staging
terraform workspace select staging
```

### ⚠️ Danger Zone
```bash
# These can destroy real infrastructure
terraform destroy                          # destroys EVERYTHING
terraform apply -auto-approve              # no confirmation prompt
terraform state rm <resource>              # removes from state (orphans the resource)
terraform taint <resource>                 # marks for recreation on next apply

# ALWAYS run plan before apply
# ALWAYS check which workspace/environment you're in
# NEVER manually edit .tfstate files
```

## 3. HCL Language Basics

### Provider configuration
```hcl
# Tell Terraform which cloud to use
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"           # use version 3.x
    }
  }
  required_version = ">= 1.5"
}

provider "azurerm" {
  features {}
}
```

### Variables
```hcl
# variables.tf — declare inputs
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "instance_count" {
  description = "Number of instances"
  type        = number
  default     = 1
}

variable "tags" {
  description = "Resource tags"
  type        = map(string)
  default     = {
    ManagedBy = "Terraform"
  }
}
```

### Using variables
```hcl
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.environment}-myapp"
  location = "West Europe"
  tags     = var.tags
}
```

### Setting variable values
```hcl
# terraform.tfvars (auto-loaded)
environment    = "staging"
instance_count = 2
tags = {
  ManagedBy   = "Terraform"
  Environment = "staging"
}
```

Or via CLI: `terraform apply -var="environment=prod"`
Or via env: `export TF_VAR_environment=prod`

### Outputs
```hcl
# outputs.tf — expose values
output "resource_group_name" {
  description = "Name of the resource group"
  value       = azurerm_resource_group.main.name
}

output "public_ip" {
  description = "Public IP of the load balancer"
  value       = azurerm_public_ip.main.ip_address
  sensitive   = true   # hide from logs
}
```

### Locals
```hcl
locals {
  common_tags = merge(var.tags, {
    Environment = var.environment
    Project     = "my-app"
  })
  name_prefix = "${var.environment}-myapp"
}
```

### Data sources (read existing resources)
```hcl
# Look up something that already exists
data "azurerm_resource_group" "existing" {
  name = "rg-shared-services"
}

# Use it
resource "azurerm_storage_account" "main" {
  resource_group_name = data.azurerm_resource_group.existing.name
  location            = data.azurerm_resource_group.existing.location
  # ...
}
```

### Loops
```hcl
# count — for simple repetition
resource "azurerm_virtual_machine" "web" {
  count = var.instance_count
  name  = "vm-web-${count.index}"
  # ...
}

# for_each — for maps/sets (preferred for most cases)
variable "storage_accounts" {
  type = map(object({
    tier = string
  }))
  default = {
    logs    = { tier = "Standard" }
    backups = { tier = "Premium" }
  }
}

resource "azurerm_storage_account" "main" {
  for_each            = var.storage_accounts
  name                = "sa${each.key}${var.environment}"
  account_tier        = each.value.tier
  # ...
}
```

### Conditionals
```hcl
# Create a resource only in production
resource "azurerm_monitor_alert" "high_cpu" {
  count = var.environment == "prod" ? 1 : 0
  # ...
}
```

## 4. State Management

State is Terraform's record of what infrastructure it manages. It maps your `.tf` config to
real cloud resources.

### Remote state (always use this in teams)
```hcl
# Azure backend
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-terraform-state"
    storage_account_name = "satfstate"
    container_name       = "tfstate"
    key                  = "myapp.terraform.tfstate"
  }
}

# AWS backend
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "myapp/terraform.tfstate"
    region         = "eu-west-1"
    dynamodb_table = "terraform-locks"    # state locking
    encrypt        = true
  }
}
```

### State rules
- NEVER edit state files manually
- NEVER commit state files to Git (add `*.tfstate` to `.gitignore`)
- Always use remote state with locking in team environments
- If state gets corrupted, there's `terraform state` commands to fix it (ask a senior first)

## 5. Modules

Modules are reusable Terraform packages. Think of them as functions.

### Using a module
```hcl
module "network" {
  source = "./modules/network"     # local module

  environment  = var.environment
  address_space = "10.0.0.0/16"
}

module "aks" {
  source = "Azure/aks/azurerm"     # from Terraform Registry
  version = "7.0.0"

  resource_group_name = module.network.resource_group_name
  # ...
}
```

### Creating a module
```
modules/network/
├── main.tf        # resources
├── variables.tf   # inputs
├── outputs.tf     # outputs
└── README.md      # documentation
```

## 6. Azure Examples

### Resource Group + AKS Cluster
```hcl
resource "azurerm_resource_group" "main" {
  name     = "rg-${var.environment}-myapp"
  location = "West Europe"
}

resource "azurerm_kubernetes_cluster" "main" {
  name                = "aks-${var.environment}-myapp"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  dns_prefix          = "myapp-${var.environment}"

  default_node_pool {
    name       = "default"
    node_count = var.environment == "prod" ? 3 : 1
    vm_size    = "Standard_D2_v5"
  }

  identity {
    type = "SystemAssigned"
  }
}
```

## 7. AWS Examples

### VPC + EKS Cluster (simplified)
```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "${var.environment}-vpc"
  }
}

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 19.0"

  cluster_name    = "${var.environment}-myapp"
  cluster_version = "1.28"
  vpc_id          = aws_vpc.main.id
  subnet_ids      = module.vpc.private_subnets
}
```

## 8. Best Practices

1. **Always run `plan` before `apply`** — read the plan output carefully
2. **Use remote state with locking** — prevents two people from applying at the same time
3. **Use variables for everything** — no hardcoded values
4. **Tag all resources** — at minimum: Environment, ManagedBy, Project
5. **Use modules for repeated patterns** — DRY (Don't Repeat Yourself)
6. **Pin provider versions** — `~> 3.0` not `>= 3.0`
7. **Format your code** — run `terraform fmt` before committing
8. **Review plans in CI** — `terraform plan` output in PR comments
9. **Separate state per environment** — don't share state between dev and prod
10. **Use `for_each` over `count`** — it's safer when removing items

## 9. Debugging

```bash
# Verbose logging
export TF_LOG=DEBUG               # or: TRACE, INFO, WARN, ERROR
export TF_LOG_PATH=./terraform.log
terraform apply

# Common errors and fixes:
# "Error acquiring the state lock" → someone else is running apply, or a previous
#   run crashed. Use `terraform force-unlock <lock-id>` carefully.
# "Resource already exists" → the resource was created outside Terraform.
#   Use `terraform import` to bring it under management.
# "Provider not found" → run `terraform init`
# "Cycle detected" → two resources reference each other. Break the cycle.
```

## 10. Real-World Scenarios

### "Set up Terraform for a new project"
1. Create the directory structure: `main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`
2. Configure the provider and backend (remote state)
3. Run `terraform init`
4. Start with a resource group / VPC, then build up
5. Commit to Git (but NOT the state file)

### "I need to change something in production"
1. Create a branch
2. Make your changes in `.tf` files
3. Run `terraform plan` and review carefully
4. Open a PR — paste the plan output for review
5. After approval, `terraform apply` (or let CI do it)
6. Verify the change in the cloud console

### "Something was changed manually in the console"
1. Run `terraform plan` — it will show drift
2. Either: import the change (`terraform import`) or let Terraform fix it (`terraform apply`)
3. Talk to whoever made the manual change. Everything should go through Terraform.
