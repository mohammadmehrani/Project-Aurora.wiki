# ماژول‌های Terraform

پروژه آرورا از **معماری ماژولار** استفاده می‌کند — هر منبع Azure در یک ماژول Terraform جداگانه قرار دارد. این کار کد را قابل استفاده مجدد، قابل تست و آسان برای فهم می‌کند.

## نمای کلی ماژول‌ها

| ماژول | هدف | منابع اصلی |
|--------|---------|---------------|
| Resource Group | ظرف همه منابع | `azurerm_resource_group` |
| VNet & Subnet | ایزوله‌سازی شبکه | `azurerm_virtual_network`, `azurerm_subnet` |
| NSG | قوانین فایروال | `azurerm_network_security_group` |
| Storage Account | ذخیره‌ساز رمزنگاری‌شده | `azurerm_storage_account` |
| Key Vault | مدیریت اسرار | `azurerm_key_vault`, `azurerm_key_vault_secret` |
| LB & PIP | بالانسر ترافیک | `azurerm_lb`, `azurerm_public_ip` |
| VMSS | نمونه‌های محاسباتی | `azurerm_linux_virtual_machine_scale_set` |
| VMSS Extension | پیکربندی VM | `azurerm_virtual_machine_scale_set_extension` |
| Bastion | دسترسی امن مدیریتی | `azurerm_bastion_host` |
| Monitoring | مشاهده‌پذیری | `azurerm_log_analytics_workspace`, `azurerm_application_insights` |
| Backup | محافظت از VM | `azurerm_recovery_services_vault` |

## جزئیات ماژول‌ها

### Resource Group
یک ماژول ساده که یک Resource Group با tags ایجاد می‌کند.

### VNet & Subnet
یک شبکه مجازی با یک یا چند زیرشبکه ایجاد می‌کند. از زیرشبکه‌های اضافی از طریق متغیر `additional_subnets` پشتیبانی می‌کند.

### NSG
یک NSG با قوانین امنیتی کمترین دسترسی ایجاد می‌کند. پورت‌های ۲۲ (SSH)، ۸۰ (HTTP) و ۴۴۳ (HTTPS) مجاز هستند و بقیه مسدود می‌شوند.

### Storage Account
یک ذخیره‌ساز رمزنگاری‌شده با بهترین روش‌های امنیتی ایجاد می‌کند:
- رمزنگاری دوگانه زیرساخت
- TLS 1.2 حداقل
- HTTPS-only
- نسخه‌گذاری بلاب
- خط مشی‌های نگهداری

### Key Vault
یک Key Vault برای مدیریت اسرار ایجاد می‌کند:
- احراز هویت RBAC
- Soft delete با ۹۰ روز نگهداری
- Purge protection
- ذخیره کلید خصوصی SSH، کلید عمومی و رمز عبور admin

### LB & PIP
یک Load Balancer Standard SKU ایجاد می‌کند با:
- IP عمومی zone-redundant
- Backend pool
- Health probe (HTTP:۸۰/)
- قانون بالانسر (HTTP:۸۰)

### VMSS
پیچیده‌ترین ماژول. یک VM Scale Set ایجاد می‌کند با:
- Ubuntu 24.04 LTS
- Premium SSD (۶۴ GB)
- ارتقاء خودکار rolling
- خود-متغیر (scale-out >۷۵٪، scale-in <۳۰٪)
- یکپارچه‌سازی با Load Balancer
- Boot diagnostics
- بدون IP عمومی

### VMSS Extension
سه افزونه روی VMها نصب می‌کند:
۱. **Custom Script Extension** — اسکریپت Ansible bootstrap
۲. **Azure Monitor Agent** (اختیاری) — جمع‌آوری metrics
۳. **Dependency Agent** (اختیاری) — نگاشت وابستگی‌ها

### Bastion
Azure Bastion برای دسترسی امن به VMها بدون IP عمومی. نیاز به زیرشبکه `AzureBastionSubnet` دارد.

### Monitoring
یک مانیتورینگ کامل ایجاد می‌کند:
- Log Analytics Workspace
- Application Insights
- Metric Alerts (CPU بالا/پایین)
- Action Group (اطلاع‌رسانی ایمیلی)

### Backup
یک Recovery Services Vault با خط مشی پشتیبان جامع ایجاد می‌کند:
- روزانه: ۳۰ روز
- هفتگی: ۱۲ هفته
- ماهانه: ۱۲ ماه
- سالانه: ۵ سال

## اتصال ماژول‌ها

فایل ریشه `main.tf` همه ماژول‌ها را به ترتیب صحیح orchestrate می‌کند:

```
resource_group → vnet → nsg → storage → key_vault → lb → vmss → extension → bastion → monitoring → backup
```
