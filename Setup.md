# شروع و نصب

این صفحه راه‌اندازی سریع پروژه را پوشش می‌دهد.

## پیش‌نیازها

- Docker و Docker Compose
- پورت‌های آزاد: 8123, 9000, 8000

## راه‌اندازی سریع

1. در ریشه پروژه دستور زیر را اجرا کنید:

```bash
docker compose up -d --build
```

2. بررسی سلامت سرویس‌ها:

- ClickHouse HTTP: `http://localhost:8123/`
- سرویس API (Go/Gin): `http://localhost:8000/health`

3. پس از بالا آمدن کانتینرها، اسکریپت‌های `clickhouse/init` به صورت خودکار اجرا شده و دیتابیس `music_school`، جداول و
   داده‌های نمونه ایجاد می‌شوند.

## تست سریع API

- دریافت سلامت:

```bash
curl http://localhost:8000/health
```

- لیست هنرجوها:

```bash
curl http://localhost:8000/students
```

- ایجاد هنرجو:

```bash
curl -X POST http://localhost:8000/students \
  -H 'Content-Type: application/json' \
  -d '{
        "first_name": "سینا",
        "last_name": "کاظمی",
        "phone": "09120009999",
        "email": "sina@example.com",
        "birth_date": "2004-07-21"
      }'
```

> توجه: در ClickHouse کلیدها به صورت UUID تولید می‌شوند و درج رکورد بسیار سریع است.


