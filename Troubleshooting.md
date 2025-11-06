# اشکال‌زدایی و حل مشکلات

## ClickHouse بالا نمی‌آید

- پورت 8123/9000 آزاد نیست: پورت‌ها را آزاد کنید یا map را تغییر دهید.
- لاگ کانتینر را ببینید:

```bash
docker logs -f music_school_clickhouse
```

## API به دیتابیس وصل نمی‌شود

- متغیرهای محیطی سرویس `app` را بررسی کنید (`CLICKHOUSE_HOST=clickhouse`).
- کانتینرها داخل همان شبکه Compose هستند؛ از نام سرویس استفاده کنید نه `localhost`.

## خطا در اجرای اسکریپت‌های init

- مطمئن شوید فایل‌ها در `clickhouse/init` با پسوند `.sql` و با دسترسی خواندن برای کانتینر هستند.
- ترتیب نام‌گذاری فایل‌ها (مثل `01_*.sql`, `02_*.sql`) حفظ شود.

## پاک‌سازی کامل دیتا و شروع مجدد

```bash
docker compose down
docker volume rm clickhousedb_clickhouse_data
docker compose up -d --build
```


