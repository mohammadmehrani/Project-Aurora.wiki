# راهنمای رفع اشکال

## مشکلات رایج و راه‌حل‌ها

### مشکلات Terraform

#### `terraform init` با خطای "Error building ARM Config" fail می‌شود

**مشکل:** Terraform نمی‌تواند به Azure احراز هویت کند.

**راه‌حل‌ها:**
۱. مطمئن شوید لاگین کرده‌اید: `az login`
۲. اشتراک خود را بررسی کنید: `az account set --subscription "YOUR_SUB_ID"`
۳. متغیرهای محیطی را بررسی کنید: `echo $ARM_*`
۴. اگر از GitHub Actions استفاده می‌کنید، secrets را بررسی کنید

#### `terraform apply` می‌گوید "Backend not initialized"

**مشکل:** `terraform init` را اجرا نکرده‌اید.

**راه‌حل:** همیشه قبل از `plan` یا `apply`، `terraform init` را اجرا کنید.

#### "Resource group already exists"

**مشکل:** Resource group قبلاً ایجاد شده است.

**راه‌حل‌ها:**
۱. **Import کنید:** `terraform import ...`
۲. **حذف کنید:** `az group delete --name PROJECT-AURORA-DEV-RG`
۳. **از نام متفاوت استفاده کنید**

### مشکلات Azure

#### VMها مدام fail می‌شوند

**مشکل:** VMها ایجاد می‌شوند اما "Unhealthy" نشان می‌دهند.

**علل:**
۱. **خطای اسکریپت extension** — اسکریپت Ansible bootstrap خطا دارد
۲. **محدودیت quota** — به محدودیت vCPU در منطقه خود رسیده‌اید
۳. **SKU در دسترس نیست** — `Standard_B2s` در منطقه شما موجود نیست

**راه‌حل‌ها:**
۱. وضعیت extension را بررسی کنید: پورتال Azure → VMSS → Extensions
۲. لاگ‌ها را بررسی کنید: از Bastion استفاده کنید و `/var/log/aurora-bootstrap.log` را ببینید
۳. افزایش quota: پورتال Azure → Quota → Request increase
۴. تغییر VM SKU: `vm_sku = "Standard_DS1_v2"`

#### Azure Bastion خیلی کند ایجاد می‌شود

**مشکل:** Bastion ۱۰-۱۵ دقیقه برای استقرار زمان می‌برد.

**راه‌حل:** این طبیعی است. Bastion به یک زیرشبکه مخصوص نیاز دارد و Azure آن را در پس‌زمینه مستقر می‌کند.

### مشکلات Ansible

#### اسکریپت "setup.sh" fail می‌شود

**مشکل:** اسکریپت bootstrap در زمان provisioning VM fail می‌شود.

**بررسی لاگ:**
۱. از طریق Bastion به VM SSH بزنید
۲. لاگ bootstrap را ببینید: `sudo cat /var/log/aurora-bootstrap.log`

**شکست‌های رایج:**
- `wget` fail می‌شود — متغیر `GITHUB_REPO` را بررسی کنید
- `ansible-playbook` fail می‌شود — خطای syntax در playbook
- `unzip` fail می‌شود — فایل دانلودی خراب است

### مشکلات CI/CD

#### GitHub Action در "Terraform Plan" fail می‌شود

**بررسی:**
۱. storage account بک‌اند وجود دارد
۲. Azure secrets در GitHub تنظیم شده‌اند
۳. پیکربندی backend در `providers.tf` با storage account شما مطابقت دارد

#### Checkov خطاهای امنیتی گزارش می‌دهد

**راه‌حل:** برخی خطاها طبیعی هستند (مثلاً اسرار بدون تاریخ انقضا). اینها با `continue-on-error: true` مشخص شده‌اند.

### مشکلات شبکه

#### نمی‌توانم به وب‌سایت دسترسی داشته باشم

**مشکل:** مرورگر به IP لود بالانسر وصل نمی‌شود.

**بررسی:**
۱. IP لود بالانسر را دریافت کنید: `terraform output`
۲. ۵-۱۰ دقیقه صبر کنید
۳. health probe را بررسی کنید: پورتال Azure → Load Balancer → Backend pools
۴. قوانین NSG را بررسی کنید
۵. VMها را بررسی کنید: پورتال Azure → VM Scale Set → Instances

#### لود بالانسر "Unhealthy" نشان می‌دهد

**راه‌حل‌ها:**
۱. از طریق Bastion به VM SSH بزنید
۲. endpoint سلامت را بررسی کنید: `curl http://localhost/health`
۳. Nginx را بررسی کنید: `sudo nginx -t`

### مشکلات هزینه

#### هزینه‌های غیرمنتظره بالا

**راه‌حل‌ها:**
۱. Azure Cost Management را بررسی کنید
۲. مقیاس را کم کنید: `vm_max_instance_count = 2`
۳. Bastion را غیرفعال کنید: `enable_bastion = false`
۴. Backup را غیرفعال کنید: `enable_backup = false`
۵. محیط dev را حذف کنید: `make destroy ENVIRONMENT=dev`

## دریافت کمک

اگر هنوز مشکل دارید:

۱. [سوالات متداول](07-FAQ-fa) را بررسی کنید
۲. یک Issue در GitHub باز کنید
۳. Issueهای مشابه را جستجو کنید

## گزارش باگ

هنگام گزارش باگ، موارد زیر را ذکر کنید:
- محیط (dev، staging، prod)
- نسخه Terraform (`terraform version`)
- نسخه Azure CLI (`az version`)
- پیام خطای دقیق
- مراحل بازتولید
- خروجی `terraform plan` (بدون اطلاعات حساس)
