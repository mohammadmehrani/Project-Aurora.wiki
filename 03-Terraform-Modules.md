# Terraform Modules

Project Aurora uses a **modular architecture** — each Azure resource is wrapped in its own Terraform module. This makes the code reusable, testable, and easy to understand.

## Module Overview

| Module | Purpose | Key Resources |
|--------|---------|---------------|
| Resource Group | Container for all resources | `azurerm_resource_group` |
| VNet & Subnet | Network isolation | `azurerm_virtual_network`, `azurerm_subnet` |
| NSG | Firewall rules | `azurerm_network_security_group`, `azurerm_subnet_network_security_group_association` |
| Storage Account | Encrypted blob storage | `azurerm_storage_account`, `azurerm_storage_container` |
| Key Vault | Secrets management | `azurerm_key_vault`, `azurerm_key_vault_secret` |
| LB & PIP | Load balancing | `azurerm_lb`, `azurerm_public_ip`, `azurerm_lb_backend_address_pool`, `azurerm_lb_probe`, `azurerm_lb_rule` |
| VMSS | Compute instances | `azurerm_linux_virtual_machine_scale_set` |
| VMSS Extension | VM configuration | `azurerm_virtual_machine_scale_set_extension` |
| Bastion | Secure admin access | `azurerm_bastion_host` |
| Monitoring | Observability | `azurerm_log_analytics_workspace`, `azurerm_application_insights`, `azurerm_monitor_metric_alert`, `azurerm_monitor_action_group` |
| Backup | VM protection | `azurerm_recovery_services_vault`, `azurerm_backup_policy_vm` |

## Module Details

### Resource Group

**File:** `terraform/modules/resource_group/`

A simple module that creates an Azure Resource Group with tags.

```hcl
module "resource_group" {
  source   = "./modules/resource_group"
  name     = "MyApp-dev-rg"
  location = "uksouth"
  tags     = { Environment = "dev" }
}
```

### VNet & Subnet

**File:** `terraform/modules/vnet_and_subnet/`

Creates a Virtual Network with one or more subnets. Supports additional subnets via the `additional_subnets` variable.

Key features:
- Creates the primary subnet automatically
- Supports additional subnets (e.g., AzureBastionSubnet)
- Configurable address spaces
- Service endpoints for Storage and Key Vault

### NSG (Network Security Group)

**File:** `terraform/modules/nsg/`

Creates an NSG with least-privilege security rules. Default rules include:

| Rule | Source | Destination | Port | Allow |
|------|--------|-------------|------|-------|
| SSH | VirtualNetwork | VirtualNetwork | 22 | Yes |
| HTTP | Internet | VirtualNetwork | 80 | Yes |
| HTTPS | Internet | VirtualNetwork | 443 | Yes |
| All inbound | Any | Any | Any | **Denied** |

### Storage Account

**File:** `terraform/modules/storage_account/`

Creates an encrypted storage account with security best practices:

- Infrastructure double encryption enabled
- TLS 1.2 minimum
- HTTPS-only traffic
- Blob versioning and change feed
- Retention policies for deleted blobs and containers
- Network ACLs

### Key Vault

**File:** `terraform/modules/key_vault/`

Creates a Key Vault for secrets management:

- RBAC authorization (no access policies needed)
- Soft delete with 90-day retention
- Purge protection enabled
- Network ACLs (default deny, allow Azure services)
- Stores SSH private key, public key, and admin password as secrets

### LB & PIP (Load Balancer & Public IP)

**File:** `terraform/modules/lb_and_pip/`

Creates a Standard SKU Load Balancer with:

- Zone-redundant Public IP
- Backend address pool
- Health probe (HTTP :80/)
- Load balancing rule (HTTP :80)
- All configurable names

### VMSS (Virtual Machine Scale Set)

**File:** `terraform/modules/vmss/`

The most complex module. Creates a VM Scale Set with:

- Ubuntu 24.04 LTS
- Premium SSD OS disk (64 GB)
- Automatic rolling upgrades
- Auto-scaling (CPU-based, scale-out >75%, scale-in <30%)
- Health probe integration with Load Balancer
- Boot diagnostics
- Fault domains for high availability
- No public IPs on instances

#### Auto-scaling Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Scale-out threshold | 75% CPU | Add instance when CPU > 75% for 5 min |
| Scale-in threshold | 30% CPU | Remove instance when CPU < 30% for 5 min |
| Min instances | 1 | Never scale below this |
| Max instances | 10 | Never scale above this |

### VMSS Extension

**File:** `terraform/modules/vmss_extension/`

Installs extensions on all VM instances:

1. **Custom Script Extension** — Downloads and runs the Ansible bootstrap script
2. **Azure Monitor Agent** (optional) — Collects metrics and logs
3. **Dependency Agent** (optional) — Map service dependencies

### Bastion

**File:** `terraform/modules/bastion/`

Creates Azure Bastion for secure VM access without public IPs. Requires a subnet named `AzureBastionSubnet`.

### Monitoring

**File:** `terraform/modules/monitoring/`

Creates a complete monitoring stack:

- Log Analytics Workspace for centralized logs
- Application Insights for app performance
- Metric alerts for CPU, memory, and health
- Action group for email notifications

### Backup

**File:** `terraform/modules/backup/`

Creates a Recovery Services Vault with a comprehensive backup policy:

| Retention Rule | Keep Duration |
|----------------|---------------|
| Daily | 30 days |
| Weekly | 12 weeks |
| Monthly | 12 months |
| Yearly | 5 years |

## How Modules Connect

The root `main.tf` orchestrates all modules in the correct order:

```
resource_group → vnet_and_subnet → nsg
                                   ↓
                              storage_account
                                   ↓
                              key_vault
                                   ↓
                              lb_and_pip → vmss → vmss_extension
                                                     ↓
                                               bastion → monitoring → backup
```

Each module receives its dependencies' outputs (e.g., the VMSS receives the subnet ID from the VNet module and the backend pool ID from the LB module).
