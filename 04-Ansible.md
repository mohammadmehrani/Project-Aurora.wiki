# Ansible Configuration

Ansible handles **configuration management** — installing and configuring software on the VM instances after they're deployed by Terraform.

## How It Works

1. Terraform deploys the VM Scale Set
2. The Custom Script Extension runs `setup.sh` on each VM
3. `setup.sh` installs Ansible and dependencies
4. Ansible runs the `install-nginx.yml` playbook
5. The playbook configures Nginx with security hardening

## Bootstrap Script

**File:** `ansible/setup.sh`

This script runs on each VM at boot time. It:

1. Updates system packages
2. Installs Ansible, curl, wget, and other tools
3. **Hardens SSH** — Disables root login
4. **Configures auto-updates** — Automatic security updates
5. Downloads the Ansible playbook from GitHub
6. Runs the playbook
7. Sets up a health check endpoint

## Playbook

**File:** `ansible/playbooks/install-nginx.yml`

The main Ansible playbook that configures Nginx.

### Role: nginx-setup

**File:** `ansible/playbooks/roles/nginx-setup/`

This role:

1. **Installs Nginx** from the official repository
2. **Creates a custom index page** with system metadata
3. **Configures security headers**:
   - X-Frame-Options: DENY
   - X-Content-Type-Options: nosniff
   - X-XSS-Protection: 1; mode=block
   - Referrer-Policy: strict-origin-when-cross-origin
   - Content-Security-Policy: restricted
   - Strict-Transport-Security: max-age=31536000
4. **Enables Gzip compression** for faster page loads
5. **Configures rate limiting** to prevent abuse
6. **Adds request logging** with custom format

### Templates

**`aurora-site.conf.j2`** — Nginx virtual host configuration:
- Listens on port 80
- Serves the custom index page
- Adds security headers
- Enables compression
- Configures rate limiting zones
- Logs requests in custom format

**`index.html.j2`** — Custom welcome page:
- Shows server hostname
- Shows environment name
- Displays current date/time
- Professional styling

## Security Hardening

| Feature | Implementation |
|---------|---------------|
| Root SSH login | Disabled |
| Auto security updates | Enabled (daily) |
| SSL/TLS headers | Strict Transport Security |
| XSS protection | Enabled via headers |
| Rate limiting | 10 requests/second per IP |
| Gzip compression | Enabled (safe types only) |

## Health Check

Each VM has a `/health` endpoint that returns:
```json
{"status":"healthy","service":"nginx","timestamp":"2024-01-01T00:00:00Z"}
```

The Load Balancer uses this endpoint to check if VMs are healthy.

## Customization

To change the Nginx configuration:

1. Edit the template files in `ansible/playbooks/roles/nginx-setup/templates/`
2. Modify task variables in `ansible/playbooks/roles/nginx-setup/tasks/main.yml`
3. Re-deploy (new VMs will get the updated config)

For existing VMs, you can run Ansible manually:

```bash
ansible-playbook ./ansible/playbooks/install-nginx.yml --extra-vars "environment=dev"
```
