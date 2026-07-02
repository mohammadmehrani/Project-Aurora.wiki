# پروژه آرورا — صفحه اصلی

**پروژه آرورا** یک **قالب زیرساخت به‌عنوان کد (IaC)** در سطح تولید برای استقرار یک زیرساخت وب مقاوم، خود-متغیر (auto-scaling) و کاملاً مانیتورشده روی **Microsoft Azure** است.

## این پروژه برای چه کسانی مناسب است؟

- **مهندسین DevOps** که به دنبال یک قالب آماده زیرساخت Azure هستند
- **توسعه‌دهندگان** که می‌خواهند IaC (Terraform + Ansible) را یاد بگیرند
- **تیم‌ها** که به یک راه‌اندازی امن و مقیاس‌پذیر برای میزبانی وب روی Azure نیاز دارند
- **مبتدیان** که می‌خواهند بفهمند زیرساخت ابری چطور کار می‌کند

## چه کاری انجام می‌دهد؟

با یک دستور، پروژه آرورا استقرار می‌دهد:

| مؤلفه | هدف |
|-----------|---------|
| VM Scale Set | سرورهای وب خود-متغیر (۱ تا ۱۰ نمونه) |
| Load Balancer | توزیع ترافیک، بررسی سلامت |
| Key Vault | مدیریت اسرار، کلیدهای SSH، رمزها |
| Azure Bastion | دسترسی امن به VM بدون IP عمومی |
| Azure Backup | پشتیبان‌گیری روزانه با نگهداری بلندمدت |
| Monitoring | مانیتورینگ، هشدارها |
| Ansible | نصب و تنظیم Nginx، امن‌سازی |

## لینک‌های سریع

- [معماری](01-Architecture-fa) — نحوه اتصال مؤلفه‌ها
- [راهنمای شروع](02-Getting-Started-fa) — راهنمای گام به گام برای مبتدیان
- [ماژول‌های Terraform](03-Terraform-Modules-fa) — توضیح همه ماژول‌ها
- [تنظیمات Ansible](04-Ansible-fa) — مدیریت پیکربندی
- [خط لوله CI/CD](05-CI-CD-fa) — استقرار خودکار
- [امنیت](06-Security-fa) — ویژگی‌های امنیتی و بهترین روش‌ها
- [سوالات متداول](07-FAQ-fa) — پرسش‌های رایج
- [رفع اشکال](08-Troubleshooting-fa) — مشکلات رایج و راه‌حل‌ها

---

## English Documentation

English versions of all pages are available without the `-fa` suffix:

- [Home](Home)
- [Architecture](01-Architecture)
- [Getting Started](02-Getting-Started)
- [Terraform Modules](03-Terraform-Modules)
- [Ansible](04-Ansible)
- [CI/CD Pipeline](05-CI-CD)
- [Security](06-Security)
- [FAQ](07-FAQ)
- [Troubleshooting](08-Troubleshooting)
