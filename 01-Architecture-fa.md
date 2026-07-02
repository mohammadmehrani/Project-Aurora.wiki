# معماری

## نمای کلی

پروژه آرورا یک زیرساخت وب کامل و آماده تولید روی Azure مستقر می‌کند. معماری در یک نگاه:

```
Azure Load Balancer (Standard, HA)
        │
        ▼
┌─────────────────────────────────┐
│  VM Scale Set (Ubuntu 24.04)   │
│  خود-متغیر: ۱ تا ۱۰ نمونه      │
│  Premium SSD, health probes    │
└─────────────────────────────────┘
        │
        ├── Azure Monitor (Metrics, Logs, Alerts)
        ├── Azure Key Vault (Secrets, SSH keys)
        ├── Azure Bastion (دسترسی امن مدیریتی)
        ├── Azure Backup (پشتیبان روزانه)
        └── Log Analytics + App Insights
```

## مؤلفه‌ها

### Resource Group
همه منابع در یک Resource Group به نام `Project-Aurora-{environment}-rg` مستقر می‌شوند. این کار مدیریت و پاکسازی را آسان می‌کند.

### شبکه مجازی (VNet)
VNet ایزوله‌سازی شبکه را فراهم می‌کند و شامل چند زیرشبکه است:
- **زیرشبکه اصلی** — میزبان VM Scale Set و Load Balancer
- **AzureBastionSubnet** — زیرشبکه مخصوص Azure Bastion
- **زیرشبکه Application Gateway** (اختیاری) — برای WAF/SSL در آینده

### NSG (فایروال)
NSG مانند یک فایروال عمل می‌کند که ترافیک را در سطح زیرشبکه کنترل می‌کند. قوانین بر اساس اصل **کمترین دسترسی** هستند:
- **SSH** (پورت ۲۲) — دسترسی فقط از طریق Bastion
- **HTTP** (پورت ۸۰) — از Load Balancer
- **HTTPS** (پورت ۴۴۳) — از Load Balancer

### Storage Account
ذخیره‌ساز رمزنگاری‌شده برای:
- **Boot diagnostics** — لاگ‌های بوت VM
- **Blob versioning** — محافظت در برابر حذف تصادفی
- **Infrastructure encryption** — رمزنگاری دوگانه

### Key Vault
مدیریت متمرکز اسرار:
- کلیدهای SSH (4096-bit RSA)
- رمز عبور admin (۳۲ کاراکتر)
- احراز هویت RBAC
- ACL شبکه

### Load Balancer
Standard SKU با:
- بررسی سلامت (HTTP روی پورت ۸۰)
- Backend pool برای VMها
- High availability

### VM Scale Set
قلب زیرساخت:
- **Ubuntu 24.04 LTS** — آخرین نسخه LTS
- **خود-متغیر** — scale-out در >۷۵٪ CPU، scale-in در <۳۰٪ CPU
- **ارتقاء خودکار** — rolling upgrade با بررسی سلامت
- **Premium SSD** — ۶۴ GB
- **بدون IP عمومی** — همه ترافیک از طریق Load Balancer

### Azure Bastion
دسترسی امن و مبتنی بر مرورگر به VMs از طریق پورتال Azure — بدون نیاز به IP عمومی.

### مانیتورینگ
مشاهده‌پذیری جامع:
- Log Analytics Workspace برای لاگ‌های متمرکز
- Application Insights برای مانیتورینگ عملکرد
- Metric Alerts برای CPU بالا/پایین و میزبان ناسالم
- Action Group برای اطلاع‌رسانی ایمیلی

### پشتیبان
Recovery Services Vault با:
- پشتیبان روزانه با نگهداری ۳۰ روز
- پشتیبان هفتگی با نگهداری ۱۲ هفته
- پشتیبان ماهانه با نگهداری ۱۲ ماه
- پشتیبان سالانه با نگهداری ۵ سال

## جریان داده

۱. کاربر درخواست می‌فرستد → IP لود بالانسر
۲. لود بالانسر سلامت را بررسی می‌کند → به VM سالم ارسال می‌کند
۳. VM درخواست را پردازش می‌کند → صفحه Nginx را سرو می‌دهد
۴. Azure Monitor metrics را جمع‌آوری می‌کند → در صورت نیاز آلرت می‌زند
۵. پشتیبان روزانه اجرا می‌شود → در Recovery Services Vault ذخیره می‌کند

## نمودار شبکه

```
اینترنت
    │
    ▼
┌──────────────┐
│ Load Balancer│  (IP عمومی، پورت ۸۰/۴۴۳)
└──────┬───────┘
       │
       ▼
┌──────────────┐
│    NSG       │  (قوانین فایروال)
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│   VM Scale Set       │  (زیرشبکه خصوصی، ۱۰.۰.۱.۰/۲۴)
│   ┌───┐ ┌───┐ ┌───┐ │
│   │VM1│ │VM2│ │VM3│ │
│   └───┘ └───┘ └───┘ │
└──────────────────────┘
       │
       ├── Azure Bastion (۱۰.۰.۲.۰/۲۴) — دسترسی مدیریتی
       ├── Key Vault — اسرار
       ├── Storage — Boot diagnostics
       └── Monitoring — لاگ‌ها و آلرت‌ها
```
