# تنظیمات Ansible

Ansible کار **مدیریت پیکربندی** را انجام می‌دهد — نصب و تنظیم نرم‌افزار روی VMها پس از استقرار توسط Terraform.

## نحوه کار

۱. Terraform VM Scale Set را مستقر می‌کند
۲. Custom Script Extension اسکریپت `setup.sh` را روی هر VM اجرا می‌کند
۳. `setup.sh` Ansible و وابستگی‌ها را نصب می‌کند
۴. Ansible playbook `install-nginx.yml` را اجرا می‌کند
۵. playbook Nginx را با امن‌سازی پیکربندی می‌کند

## اسکریپت Bootstrap

**فایل:** `ansible/setup.sh`

این اسکریپت روی هر VM در زمان بوت اجرا می‌شود:

۱. به‌روزرسانی بسته‌های سیستم
۲. نصب Ansible و ابزارهای مورد نیاز
۳. **امن‌سازی SSH** — غیرفعال کردن root login
۴. **تنظیم به‌روزرسانی خودکار** — امنیتی خودکار
۵. دانلود Ansible playbook از GitHub
۶. اجرای playbook
۷. تنظیم endpoint بررسی سلامت

## Playbook

**فایل:** `ansible/playbooks/install-nginx.yml`

### نقش: nginx-setup

این نقش:

۱. **Nginx را نصب می‌کند** از مخزن رسمی
۲. **یک صفحه index سفارشی** با metadata سیستم ایجاد می‌کند
۳. **هدرهای امنیتی** را تنظیم می‌کند:
   - X-Frame-Options: DENY
   - X-Content-Type-Options: nosniff
   - X-XSS-Protection: ۱; mode=block
   - Referrer-Policy: strict-origin-when-cross-origin
   - Content-Security-Policy: محدود
   - Strict-Transport-Security: max-age=۳۱۵۳۶۰۰۰
۴. **فشرده‌سازی Gzip** را فعال می‌کند
۵. **محدودیت نرخ** را برای جلوگیری از سوءاستفاده تنظیم می‌کند
۶. **لاگ‌گیری درخواست** را با فرمت سفارشی اضافه می‌کند

### قالب‌ها

**`aurora-site.conf.j2`** — پیکربندی virtual host Nginx:
- گوش دادن روی پورت ۸۰
- سرو صفحه index سفارشی
- افزودن هدرهای امنیتی
- فعال‌سازی فشرده‌سازی
- تنظیم محدودیت نرخ

**`index.html.j2`** — صفحه خوش‌آمدگویی سفارشی:
- نمایش hostname سرور
- نمایش نام محیط
- نمایش تاریخ/زمان فعلی
- ظاهر حرفه‌ای

## امن‌سازی

| ویژگی | پیاده‌سازی |
|---------|---------------|
| Root SSH login | غیرفعال |
| به‌روزرسانی امنیتی خودکار | فعال (روزانه) |
| هدرهای SSL/TLS | HSTS فعال |
| محافظت XSS | فعال از طریق هدرها |
| محدودیت نرخ | ۱۰ درخواست/ثانیه به ازای هر IP |
| فشرده‌سازی Gzip | فعال (فقط انواع امن) |

## بررسی سلامت

هر VM یک endpoint `/health` دارد که برمی‌گرداند:
```json
{"status":"healthy","service":"nginx","timestamp":"..."}
```

Load Balancer از این endpoint برای بررسی سلامت VMها استفاده می‌کند.

## سفارشی‌سازی

برای تغییر پیکربندی Nginx:

۱. فایل‌های قالب را در `ansible/playbooks/roles/nginx-setup/templates/` ویرایش کنید
۲. متغیرهای تسک را در `ansible/playbooks/roles/nginx-setup/tasks/main.yml` تغییر دهید
۳. دوباره مستقر کنید (VMهای جدید پیکربندی به‌روز را دریافت می‌کنند)
