# راهنمای شروع

این راهنما شما را گام به گام در استقرار پروژه آرورا راهنمایی می‌کند. تجربه قبلی Azure نیاز نیست.

## پیش‌نیازها

قبل از شروع، مطمئن شوید که:

۱. **یک اشتراک Azure** — [ساخت حساب رایگان](https://azure.microsoft.com/free) (۲۰۰ دلار اعتبار)
۲. **Azure CLI نصب شده** — [دانلود](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
۳. **Terraform نصب شده** (≥ ۱.۶) — [دانلود](https://developer.hashicorp.com/terraform/downloads)
۴. **Git نصب شده** — [دانلود](https://git-scm.com/downloads)
۵. **یک حساب GitHub** — [ثبت نام](https://github.com/signup)

## گام ۱: فورک یا کلون کردن مخزن

```bash
git clone https://github.com/YOUR-USERNAME/Project-Aurora.git
cd Project-Aurora
```

## گام ۲: احراز هویت به Azure

```bash
az login
az account set --subscription "<YOUR_SUBSCRIPTION_ID>"
```

نمی‌دانید subscription ID شما چیست؟ اجرا کنید: `az account list --output table`

## گام ۳: ایجاد بک‌اند Terraform State

Terraform برای ذخیره فایل state خود به یک Storage Account نیاز دارد.

ابتدا نام‌ها را انتخاب کنید:
- **Resource group** — مثلاً `my-tfstate-rg`
- **Storage account** — مثلاً `mytfstate$(Get-Random)` (باید globally unique باشد)
- **Location** — یک منطقه Azure نزدیک خود انتخاب کنید، مثلاً `eastus`، `westeurope`

سپس اجرا کنید:

```bash
az group create --name YOUR_TFSTATE_RG --location YOUR_LOCATION
az storage account create --name YOUR_TFSTATE_SA --resource-group YOUR_TFSTATE_RG --sku Standard_LRS --allow-blob-public-access false
az storage container create --name tfstate --account-name YOUR_TFSTATE_SA
```

## گام ۴: به‌روزرسانی پیکربندی بک‌اند

فایل `terraform/providers.tf` را باز کنید و بلاک backend را با نام‌های خود به‌روز کنید.

## گام ۵: استقرار زیرساخت

### با Make (توصیه شده)

```bash
make init
make plan ENVIRONMENT=dev BRANCH_NAME=main
make apply ENVIRONMENT=dev BRANCH_NAME=main
```

### با Terraform مستقیم

```bash
cd terraform
terraform init
TF_VAR_environment=dev TF_VAR_branch_name=main TF_VAR_github_repository=YOUR_USER/YOUR_REPO terraform plan
TF_VAR_environment=dev TF_VAR_branch_name=main TF_VAR_github_repository=YOUR_USER/YOUR_REPO terraform apply
```

## گام ۶: دسترسی به وب‌سایت

پس از اتمام استقرار، IP لود بالانسر را دریافت کنید:

```bash
make output
```

در مرورگر به آدرس `http://<LOAD_BALANCER_IP>` بروید. صفحه خوش‌آمدگویی Nginx را خواهید دید.

## گام ۷: پاکسازی

برای جلوگیری از هزینه‌های اضافی، زیرساخت را پس از اتمام کار حذف کنید:

```bash
make destroy ENVIRONMENT=dev
```

## محیط‌ها

| محیط | کاربرد |
|-------------|---------|
| `dev` | توسعه و تست |
| `staging` | اعتبارسنجی پیش از تولید |
| `prod` | بارکاری واقعی |

## قدم‌های بعدی

- درباره [ماژول‌های Terraform](03-Terraform-Modules-fa) بیشتر بدانید
- [تنظیمات Ansible](04-Ansible-fa) را درک کنید
- [خط لوله CI/CD](05-CI-CD-fa) را بررسی کنید
- [بهترین روش‌های امنیتی](06-Security-fa) را مرور کنید
