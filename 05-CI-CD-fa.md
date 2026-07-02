# خط لوله CI/CD

پروژه آرورا شامل یک **خط لوله CI/CD کاملاً خودکار** با استفاده از GitHub Actions است. هر push باعث اسکن امنیتی، اعتبارسنجی زیرساخت و استقرار اختیاری می‌شود.

## نمای کلی خط لوله

```
Push به GitHub
      │
      ▼
┌─────────────────────┐
│ Security & QA Scan  │  ← Checkov + Trivy + Terraform fmt
└──────────┬──────────┘
           │ (پاس)
           ▼
┌─────────────────────┐
│ Terraform Plan      │  ← پیش‌نمایش تغییرات زیرساخت
└──────────┬──────────┘
           │ (push به dev یا main)
           ▼
┌─────────────────────┐
│ Terraform Apply     │  ← استقرار در Dev
└──────────┬──────────┘
           │ (فقط main)
           ▼
┌─────────────────────┐
│ Terraform Apply     │  ← استقرار در Staging
└──────────┬──────────┘
           │ (تأیید دستی)
           ▼
┌─────────────────────┐
│ Terraform Apply     │  ← استقرار در Production
└─────────────────────┘
```

## وظایف (Jobs)

### ۱. Security & Quality Scan

**فعال‌ساز:** هر push و pull request

این job به **مدارک Azure نیاز ندارد**:
- **Terraform Init** — مقداردهی providerها (بدون backend)
- **Terraform Format** — بررسی قالب‌بندی فایل‌های tf
- **Terraform Validate** — اعتبارسنجی syntax
- **Checkov** — اسکن امنیتی IaC
- **Trivy** — اسکن vulnerability کل مخزن

### ۲. Terraform Plan (Dev)

**فعال‌ساز:** بعد از پاس شدن security scan

یک plan دقیق از تغییراتی که Terraform ایجاد می‌کند تولید می‌کند:
- به عنوان artifact برای job apply ذخیره می‌شود
- به عنوان کامنت روی pull requestها ارسال می‌شود

### ۳. Terraform Apply (Dev)

**فعال‌ساز:** Push به `dev` یا `main`

تغییرات زیرساخت را در محیط dev اعمال می‌کند.

### ۴. Terraform Apply (Staging)

**فعال‌ساز:** Push به `main`

تغییرات را در محیط staging برای اعتبارسنجی اعمال می‌کند.

### ۵. Terraform Apply (Production)

**فعال‌ساز:** Push به `main` + **تأیید دستی**

این job نیاز به تأیید انسانی در GitHub Actions UI دارد.

## تنظیم Secrets

برای کار کردن خط لوله، باید این secrets را در GitHub تنظیم کنید:

**Settings → Secrets and variables → Actions → New repository secret**

| نام Secret | توضیح |
|-------------|---------|
| `ARM_CLIENT_ID` | Azure Service Principal App ID |
| `ARM_CLIENT_SECRET` | Azure Service Principal password |
| `ARM_SUBSCRIPTION_ID` | Azure Subscription ID |
| `ARM_TENANT_ID` | Azure Tenant ID |

### ایجاد Azure Service Principal

```bash
az ad sp create-for-rbac --name "Project-Aurora-CI" --role Contributor --scopes /subscriptions/YOUR_SUB_ID
```

## توسعه محلی

می‌توانید همان بررسی‌ها را محلی اجرا کنید:

```bash
make fmt          # قالب‌بندی Terraform
make validate     # اعتبارسنجی
make security-check  # اسکن امنیتی
make plan ENVIRONMENT=dev BRANCH_NAME=main
```
