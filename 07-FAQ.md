# FAQ

## General

### What is Project Aurora?
A production-grade Infrastructure-as-Code template for Azure that deploys a complete web infrastructure with auto-scaling, monitoring, backup, and security — all with one command.

### Do I need to know Terraform?
Basic familiarity helps, but the documentation is written for beginners. You can deploy everything by following the [Getting Started](02-Getting-Started) guide.

### How much will this cost on Azure?
Costs vary by region and usage. Rough estimates:
- **Dev environment** (~$50-100/month) — 1-2 VM instances, minimal traffic
- **Production** (~$200-500/month) — 3-10 instances with full monitoring

Use the [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) for accurate estimates.

### Can I use this for production?
Yes! That's exactly what it's designed for. It follows production best practices: high availability, auto-scaling, backups, monitoring, and security hardening.

## Terraform

### Why does `terraform init` fail?
If you see "Error building ARM Config", it means Terraform can't authenticate to Azure. Make sure:
1. You've run `az login`
2. Your Azure subscription has the resources you're trying to create
3. Your service principal has the right permissions

### What's the backend for?
Terraform stores its state file (a map of what resources it created) in Azure Storage. This allows multiple people to manage the same infrastructure safely.

### Can I use local state instead?
For testing, yes. Change to `backend "local" {}` in `providers.tf`. But for production, always use remote state.

### Why can't I use variables in the backend block?
Terraform doesn't support variables in backend configuration. This is a known limitation. Use `terraform init -backend-config="key=value"` to pass values dynamically, or edit `providers.tf` directly.

## Ansible

### What does Ansible do that Terraform doesn't?
Terraform provisions cloud resources (VMs, networks, etc.). Ansible configures the software ON those VMs (install Nginx, apply security settings). You need both.

### How do I update the Nginx config?
Edit the template files in `ansible/playbooks/roles/nginx-setup/templates/`, then re-deploy. For existing VMs, run Ansible manually:
```bash
ansible-playbook ansible/playbooks/install-nginx.yml --extra-vars "environment=dev"
```

### Can I use a different web server?
Replace the Nginx role with your own Ansible role, or add additional roles to the playbook.

## CI/CD

### Why is the pipeline failing?
Common causes:
1. **Azure secrets not configured** — Add them in GitHub Settings → Secrets
2. **Backend doesn't exist** — Create the storage account first
3. **Terraform format error** — Run `terraform fmt` locally

### How do I skip the staging/production deployments?
Only push to `dev` branch. The staging and production jobs only trigger on pushes to `main`.

### Can I add more environments?
Yes! Copy the job block and update the environment name and secrets.

## Security

### Is it safe to have SSH keys in Key Vault?
Yes. Key Vault is designed for this — it's encrypted, access-controlled, and audited.

### Why no public IPs on VMs?
It's a security best practice. All traffic goes through the Load Balancer. Admin access is through Azure Bastion.

### What if I need to SSH directly to a VM?
Use Azure Bastion from the Azure portal — no public IP needed.

## Costs

### How do I minimize costs?
- Use `Standard_B2s` VMs (or smaller)
- Set `enable_backup = false` if you don't need backups
- Set `enable_monitoring = false` to skip Log Analytics
- Destroy dev environments when not in use

### Can I use spot instances?
Modify the VMSS module to add `priority = "Spot"`. Be aware that spot instances can be terminated anytime.

## Troubleshooting

### The deployment is stuck on "Creating"
Some Azure resources take 5-10 minutes to create:
- VM Scale Set: ~3-5 minutes
- Azure Bastion: ~5-10 minutes
- Recovery Services Vault: ~2-3 minutes

Check the Azure portal for progress.

### The website shows "502 Bad Gateway"
The Load Balancer is running but no VMs are healthy. Check:
1. VM instances are running (Azure portal → VMSS → Instances)
2. Nginx is running on the VMs (use Bastion to SSH in and check)
3. Health probe is configured correctly (port 80, /health endpoint)

### Terraform says "Resource already exists"
Run `terraform import` to bring existing resources under Terraform management, or delete them manually from the Azure portal.
