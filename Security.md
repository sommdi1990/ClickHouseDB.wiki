# امنیت و دسترسی

## RBAC با دستورات SQL

```sql
CREATE USER analyst IDENTIFIED BY 'strongpass';
CREATE ROLE readonly;
GRANT SELECT ON music_school.* TO readonly;
GRANT readonly TO analyst;
```

## پروفایل‌ها و سهمیه‌ها

```sql
CREATE SETTINGS PROFILE low_mem SETTINGS max_memory_usage=1e9 TO ROLE readonly;
CREATE QUOTA hourly FOR INTERVAL 1 HOUR MAX QUERIES 1000 TO ROLE readonly;
```

## TLS و شبکه

- در تولید پورت‌ها را پشت LB داخلی یا VPN مخفی کنید
- از TLS روی HTTP/Native استفاده کنید و دسترسی IP را محدود سازید

## اسرار و کرنشیال

- از متغیر محیطی/Secret Manager برای رمزها استفاده کنید؛ نه در ریپو


