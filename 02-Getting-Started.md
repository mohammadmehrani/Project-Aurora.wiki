# Getting Started

This guide walks you through deploying Project Aurora from scratch. No prior Azure experience? No problem — we'll go step by step.

## Prerequisites

Before you start, make sure you have:

1. **An Azure subscription** — [Create a free account](https://azure.microsoft.com/free) (get $200 credit)
2. **Azure CLI installed** — [Download here](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
3. **Terraform installed** (≥ 1.6) — [Download here](https://developer.hashicorp.com/terraform/downloads)
4. **Git installed** — [Download here](https://git-scm.com/downloads)
5. **A GitHub account** — [Sign up](https://github.com/signup)

## Step 1: Fork or Clone the Repository

```bash
# Clone the repo
git clone https://github.com/YOUR-USERNAME/Project-Aurora.git
cd Project-Aurora
```

Or fork it first from GitHub, then clone your fork.

## Step 2: Authenticate to Azure

Log in to Azure CLI:

```bash
az login
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
```

Don't know your subscription ID? Run `az account list --output table` to see all your subscriptions.

## Step 3: Create a Terraform State Backend

Terraform needs a place to store its state file (which tracks what resources it created). We'll use an Azure Storage Account for this.

First, choose names for:
- **Resource group** — e.g., `my-tfstate-rg`
- **Storage account** — e.g., `mytfstate$(Get-Random)` (must be globally unique, 3-24 chars, lowercase letters + numbers)
- **Location** — Choose an Azure region near you, e.g., `eastus`, `westeurope`, `uksouth`

Then run:

```bash
# Replace these with YOUR values
az group create --name YOUR_TFSTATE_RG --location YOUR_LOCATION
az storage account create --name YOUR_TFSTATE_SA --resource-group YOUR_TFSTATE_RG --sku Standard_LRS --allow-blob-public-access false
az storage container create --name tfstate --account-name YOUR_TFSTATE_SA
```

## Step 4: Update Backend Configuration

Open `terraform/providers.tf` and update the backend block with your names:

```hcl
backend "azurerm" {
  resource_group_name  = "YOUR_TFSTATE_RG"      # Replace with your RG name
  storage_account_name = "YOUR_TFSTATE_SA"      # Replace with your SA name
  container_name       = "tfstate"
  key                  = "project-aurora.tfstate"
}
```

## Step 5: Deploy the Infrastructure

### Using Make (recommended)

```bash
# Initialize Terraform
make init

# Preview the changes
make plan ENVIRONMENT=dev BRANCH_NAME=main

# Apply the changes
make apply ENVIRONMENT=dev BRANCH_NAME=main
```

### Using Terraform directly

```bash
cd terraform

# Initialize
terraform init

# Preview
TF_VAR_environment=dev TF_VAR_branch_name=$(git rev-parse --abbrev-ref HEAD) TF_VAR_github_repository=YOUR_USER/YOUR_REPO terraform plan

# Apply
TF_VAR_environment=dev TF_VAR_branch_name=$(git rev-parse --abbrev-ref HEAD) TF_VAR_github_repository=YOUR_USER/YOUR_REPO terraform apply
```

## Step 6: Access Your Website

After deployment completes, get the Load Balancer IP:

```bash
make output
# Or: cd terraform && terraform output
```

Open `http://<LOAD_BALANCER_IP>` in your browser. You should see the Nginx welcome page.

## Step 7: Clean Up (When Done)

To avoid ongoing costs, destroy the infrastructure when you're done:

```bash
make destroy ENVIRONMENT=dev
# Or: cd terraform && terraform destroy
```

## Environment Names

| Environment | Purpose | When to Use |
|-------------|---------|-------------|
| `dev` | Development & testing | While learning and experimenting |
| `staging` | Pre-production validation | Before going to production |
| `prod` | Production workloads | For real traffic |

## Next Steps

- Learn about the [Terraform Modules](03-Terraform-Modules)
- Understand the [Ansible Configuration](04-Ansible)
- Explore the [CI/CD Pipeline](05-CI-CD)
- Review [Security Best Practices](06-Security)

## Troubleshooting

Having issues? Check the [Troubleshooting Guide](08-Troubleshooting) or [FAQ](07-FAQ).
