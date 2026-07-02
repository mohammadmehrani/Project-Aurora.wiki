# Troubleshooting Guide

## Common Issues and Solutions

### Terraform Issues

#### `terraform init` fails with "Error building ARM Config"

**Problem:** Terraform can't authenticate to Azure.

**Solutions:**
1. Make sure you're logged in: `az login`
2. Check your subscription: `az account set --subscription "YOUR_SUB_ID"`
3. Verify environment variables aren't overriding CLI auth: `echo $ARM_*`
4. If using GitHub Actions, verify secrets are configured

#### `terraform apply` says "Backend not initialized"

**Problem:** You skipped `terraform init`.

**Solution:** Always run `terraform init` before `plan` or `apply`.

#### "Resource group already exists"

**Problem:** The resource group was created manually or by a previous deployment.

**Solutions:**
1. **Import it:** `terraform import module.resource_group.azurerm_resource_group.main /subscriptions/.../resourceGroups/...`
2. **Delete it:** `az group delete --name PROJECT-AURORA-DEV-RG`
3. **Use a different name:** Change the `name` in `main.tf`

### Azure Issues

#### VM instances keep failing to deploy

**Problem:** VMs are created but show as "Unhealthy" or keep cycling.

**Causes:**
1. **Extension script fails** — The Ansible bootstrap script has an error
2. **Quota limits** — You've hit a vCPU quota in your region
3. **SKU unavailable** — `Standard_B2s` isn't available in your region

**Solutions:**
1. Check extension status: Azure portal → VMSS → Extensions
2. View extension logs: Use Bastion to SSH in and check `/var/log/aurora-bootstrap.log`
3. Request quota increase: Azure portal → Quota → Request increase
4. Change VM SKU: Set `vm_sku = "Standard_DS1_v2"` in variables

#### Azure Bastion creation is very slow

**Problem:** Bastion takes 10-15 minutes to deploy.

**Solution:** This is normal. Bastion requires a dedicated subnet and Azure deploys it in the background. Wait for it to complete.

#### Storage account name already taken

**Problem:** The storage account name (from `random_string`) is already in use.

**Solution:** Run `terraform apply` again — it generates a new random name.

### Ansible Issues

#### "setup.sh" script fails

**Problem:** The bootstrap script fails during VM provisioning.

**Check logs:**
1. SSH into the VM via Bastion
2. View the bootstrap log: `sudo cat /var/log/aurora-bootstrap.log`

**Common failures:**
- `wget` fails — Check the `GITHUB_REPO` variable; the repo might not exist or be private
- `unzip` fails — The downloaded file might be corrupted
- `ansible-playbook` fails — There's a syntax error in the playbook

#### Nginx isn't serving the custom page

**Problem:** Default Nginx page shows instead of the custom one.

**Solutions:**
1. Check Nginx is running: `sudo systemctl status nginx`
2. Check config syntax: `sudo nginx -t`
3. Check the site is enabled: `ls -la /etc/nginx/sites-enabled/`
4. Reload Nginx: `sudo systemctl reload nginx`

### CI/CD Issues

#### GitHub Action fails on "Terraform Plan"

**Problem:** The CI pipeline fails at the plan stage.

**Check:**
1. The backend storage account exists
2. Azure secrets are configured in GitHub
3. The backend config in `providers.tf` matches your storage account

#### Checkov reports security violations

**Problem:** Checkov scans show "X" marks.

**Solution:** Some violations are expected (e.g., secrets with no expiry date, storage logging). These are marked with `continue-on-error: true` in the pipeline. Review them and decide if they're relevant to your use case.

#### Trivy scan fails

**Problem:** Trivy finds vulnerabilities in the repository.

**Solution:** Update any dependencies with known vulnerabilities. Trivy results are uploaded to GitHub Security for tracking.

### Network Issues

#### Can't access the website via Load Balancer IP

**Problem:** Browsing to the Load Balancer IP shows no response.

**Troubleshooting:**
1. Get the LB IP: `terraform output` or check Azure portal
2. Wait 5-10 minutes after deployment for DNS/Bastion to fully provision
3. Check health probe: In Azure portal → Load Balancer → Backend pools → check if instances are healthy
4. Verify NSG rules allow HTTP traffic from the internet
5. Check if VMs are running: Azure portal → VM Scale Set → Instances

#### Load Balancer shows "Unhealthy" backends

**Problem:** The health probe is failing.

**Solutions:**
1. SSH into a VM via Bastion
2. Check Nginx health endpoint: `curl http://localhost/health`
3. Verify health check endpoint exists: `cat /var/www/html/health`
4. Check Nginx configuration: `sudo nginx -t`

### Cost Issues

#### Unexpected high costs

**Solutions:**
1. Check Azure Cost Management for resource breakdown
2. Scale down: Set `vm_max_instance_count = 2` in variables
3. Disable Bastion: Set `enable_bastion = false`
4. Disable Backup: Set `enable_backup = false`
5. Destroy dev environments when not in use: `make destroy ENVIRONMENT=dev`

## Getting Help

If you're still stuck:

1. Check the [FAQ](07-FAQ) for common questions
2. Open a GitHub Issue in the repository
3. Search for similar issues in the repository's issue tracker

## Reporting Bugs

When reporting a bug, include:
- Environment (dev, staging, prod)
- Terraform version (`terraform version`)
- Azure CLI version (`az version`)
- The exact error message
- Steps to reproduce
- Your `terraform plan` output (with sensitive values redacted)
