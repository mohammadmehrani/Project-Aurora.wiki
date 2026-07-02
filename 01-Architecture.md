# Architecture

## High-Level Overview

Project Aurora deploys a complete, production-ready web infrastructure on Azure. Here's the architecture at a glance:

```
Azure Load Balancer (Standard, HA)
        │
        ▼
┌─────────────────────────────────┐
│  VM Scale Set (Ubuntu 24.04)   │
│  Auto-scale: 1–10 instances    │
│  Premium SSD, health probes    │
└─────────────────────────────────┘
        │
        ├── Azure Monitor (Metrics, Logs, Alerts)
        ├── Azure Key Vault (Secrets, SSH keys)
        ├── Azure Bastion (Secure admin access)
        ├── Azure Backup (Daily retention)
        └── Log Analytics + App Insights
```

## Components Explained

### Resource Group
All resources are deployed into a single Resource Group named `Project-Aurora-{environment}-rg`. This makes it easy to manage, monitor, and clean up the entire infrastructure.

### Virtual Network (VNet)
The VNet provides network isolation. It includes multiple subnets:
- **Main subnet** — Hosts the VM Scale Set and Load Balancer
- **AzureBastionSubnet** — Dedicated subnet for Azure Bastion (must be named exactly this)
- **Application Gateway subnet** (optional) — For future WAF/SSL termination

### Network Security Group (NSG)
The NSG acts as a firewall, controlling traffic at the subnet level. Rules follow the principle of **least privilege** — only necessary ports are opened:
- **SSH** (port 22) — Bastion-only access
- **HTTP** (port 80) — From Load Balancer
- **HTTPS** (port 443) — From Load Balancer

### Storage Account
Provides encrypted blob storage for:
- **Boot diagnostics** — VM boot logs for troubleshooting
- **Blob versioning** — Protects against accidental deletion
- **Infrastructure encryption** — Double encryption at rest

### Key Vault
Centralized secrets management:
- SSH private/public key pairs (4096-bit RSA)
- Random admin password (32 characters)
- RBAC authorization
- Network ACLs (deny all except Azure services)

### Load Balancer
Standard SKU Load Balancer with:
- Health probes (HTTP on port 80)
- Backend pool (VM Scale Set instances)
- Inbound NAT rules (Bastion access)
- High availability across fault domains

### VM Scale Set
The heart of the infrastructure:
- **Ubuntu 24.04 LTS** — Latest LTS release
- **Auto-scaling** — CPU-based: scale out at >75%, scale in at <30%
- **Automatic upgrades** — Rolling upgrades with health checks
- **Premium SSD** — 64 GB OS disk
- **No public IPs** — All traffic goes through the Load Balancer

### Azure Bastion
Secure, browser-based VM access through the Azure portal — no public IPs required on the VMs.

### Monitoring
Comprehensive observability:
- **Log Analytics Workspace** — Centralized logging
- **Application Insights** — Application performance monitoring
- **Metric Alerts** — High CPU, low CPU, unhealthy hosts
- **Action Group** — Email notifications

### Backup
Recovery Services Vault with:
- Daily backup with 30-day retention
- Weekly backup with 12-week retention
- Monthly backup with 12-month retention
- Yearly backup with 5-year retention

## Data Flow

1. User sends request → Load Balancer IP
2. Load Balancer checks health probe → forwards to healthy VM
3. VM processes request → serves Nginx page
4. Azure Monitor collects metrics → triggers alerts if needed
5. Backup runs daily → stores in Recovery Services Vault

## Network Diagram

```
Internet
    │
    ▼
┌──────────────┐
│ Load Balancer│  (Public IP, port 80/443)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│    NSG       │  (Firewall rules)
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│   VM Scale Set       │  (Private subnet, 10.0.1.0/24)
│   ┌───┐ ┌───┐ ┌───┐ │
│   │VM1│ │VM2│ │VM3│ │
│   └───┘ └───┘ └───┘ │
└──────────────────────┘
       │
       ├── Azure Bastion (10.0.2.0/24) — Admin access
       ├── Key Vault — Secrets
       ├── Storage — Boot diagnostics
       └── Monitoring — Logs & alerts
```
