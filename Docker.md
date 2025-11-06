# معماری و داکر

این پروژه از دو سرویس تشکیل شده است:

- ClickHouse: دیتابیس ستونی بسیار سریع
- App (Go/Gin): لایه ساده API برای تعامل با دیتابیس

## فایل `docker-compose.yml`

نکات مهم:

- پورت‌های 8123 (HTTP) و 9000 (Native) برای ClickHouse پابلیک شده‌اند.
- فولدر `clickhouse/init` به مسیر `docker-entrypoint-initdb.d/` مپ شده تا اسکریپت‌های ساخت اسکیما و داده‌ی نمونه خودکار
  اجرا شوند.
- سرویس `app` پس از سالم شدن ClickHouse بالا می‌آید (`depends_on` + `healthcheck`).

## ساخت و اجرا

```bash
docker compose up -d --build
```

## توقف و پاک‌سازی

```bash
docker compose down
# پاک‌سازی کامل دیتای لوکال (اختیاری)
docker volume rm clickhousedb_clickhouse_data
```

> هشدار: حذف ولوم تمام داده‌ها را از بین می‌برد.


