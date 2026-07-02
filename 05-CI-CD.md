# CI/CD Pipeline

Project Aurora includes a **fully automated CI/CD pipeline** using GitHub Actions. Every push triggers security scanning, infrastructure validation, and optional deployment.

## Pipeline Overview

```
Push to GitHub
      │
      ▼
┌─────────────────────┐
│ Security & QA Scan  │  ← Checkov + Trivy + Terraform fmt
└──────────┬──────────┘
           │ (pass)
           ▼
┌─────────────────────┐
│ Terraform Plan      │  ← Preview infrastructure changes
└──────────┬──────────┘
           │ (push to dev or main)
           ▼
┌─────────────────────┐
│ Terraform Apply     │  ← Deploy to Dev
└──────────┬──────────┘
           │ (on main only)
           ▼
┌─────────────────────┐
│ Terraform Apply     │  ← Deploy to Staging
└──────────┬──────────┘
           │ (manual approval)
           ▼
┌─────────────────────┐
│ Terraform Apply     │  ← Deploy to Production
└─────────────────────┘
```

## Jobs

### 1. Security & Quality Scan

**Trigger:** Every push and pull request

This job runs in parallel with all others and does NOT need Azure credentials:

- **Terraform Init** — Initializes providers (without backend)
- **Terraform Format** — Checks that all `.tf` files are properly formatted
- **Terraform Validate** — Validates configuration syntax
- **Checkov** — Scans for IaC security misconfigurations
- **Trivy** — Scans the entire repository for vulnerabilities

### 2. Terraform Plan (Dev)

**Trigger:** After security scan passes

Generates a detailed plan of what Terraform will create/change/delete. The plan is:
- Saved as an artifact for the apply job
- Posted as a comment on pull requests

### 3. Terraform Apply (Dev)

**Trigger:** Push to `dev` or `main` branch

Applies the infrastructure changes to the dev environment.

### 4. Terraform Apply (Staging)

**Trigger:** Push to `main` branch

Applies changes to the staging environment for pre-production validation.

### 5. Terraform Apply (Production)

**Trigger:** Push to `main` branch + **Manual approval required**

This job requires a human to approve the deployment in the GitHub Actions UI before it runs.

## Setting Up Secrets

For the pipeline to work, you need to configure these secrets in your GitHub repository:

**Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | Description |
|-------------|-------------|
| `ARM_CLIENT_ID` | Azure Service Principal App ID |
| `ARM_CLIENT_SECRET` | Azure Service Principal password |
| `ARM_SUBSCRIPTION_ID` | Azure Subscription ID |
| `ARM_TENANT_ID` | Azure Tenant ID |

### Creating an Azure Service Principal

```bash
az ad sp create-for-rbac --name "Project-Aurora-CI" --role Contributor --scopes /subscriptions/YOUR_SUB_ID
```

This will output JSON with the values you need for the secrets.

## Environment Protection Rules

The production environment uses GitHub's **required reviewers** feature. To set it up:

1. Go to **Settings → Environments → production**
2. Add **Required reviewers** (e.g., your team leads)
3. The pipeline will pause at the production step until someone approves

## Local Development

You can run the same checks locally:

```bash
# Format Terraform files
make fmt

# Validate
make validate

# Security scan
make security-check

# Full plan
make plan ENVIRONMENT=dev BRANCH_NAME=main
```
