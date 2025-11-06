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
- Tabix (رابط وب ClickHouse): `http://localhost:8080`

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

## استفاده از رابط گرافیکی وب (Tabix)

- آدرس دسترسی: `http://localhost:8080`
- ایجاد اتصال جدید در Tabix:
    - System/Driver: `HTTP`
    - Host: `clickhouse` (اگر از داخل شبکه Docker هستید) یا `localhost`
    - Port: `8123`
    - User: `default`
    - Password: خالی در حالت پیش‌فرض لوکال (یا مقدار تنظیم‌شده توسط شما)
    - Database: `music_school`

نکته‌ها:

- اگر برای کاربر `default` رمز تعریف کرده‌اید، همان را وارد کنید.
- در صورتی که از سرویس‌های دیگر در همان شبکه Docker به ClickHouse متصل می‌شوید، مقدار Host را `clickhouse` قرار دهید.

## کلاینت‌ها و روش‌های اتصال

- HTTP:

```bash
curl 'http://localhost:8123/?query=SELECT%201'    # پاسخ: 1
```

- Native (باینری) با `clickhouse-client` داخل کانتینر:

```bash
docker exec -it music_school_clickhouse clickhouse-client -q "SELECT version()"
```

- درایورها: Go (`github.com/ClickHouse/clickhouse-go/v2`)، Python (`clickhouse-connect`) و ...

## فرمت‌های ورودی/خروجی رایج

- `CSV`, `TSV`, `JSONEachRow`, `Parquet`

مثال درج سریع با HTTP و JSONEachRow:

```bash
curl -sS 'http://localhost:8123/?query=INSERT%20INTO%20students%20FORMAT%20JSONEachRow' \
  --data-binary '{"student_id":"00000000-0000-0000-0000-000000000001","first_name":"علی","last_name":"مرادی","phone":"0912","email":"a@m","birth_date":"2006-01-01"}'
```

## نکات امنیت پایه‌ای در لوکال

- در محیط توسعه معمولاً کاربر پیش‌فرض `default` بدون رمز عبور است. برای تولید، از RBAC استفاده کنید.
- راه‌اندازی سریع رمز برای کاربر پیش‌فرض (نمونه، برای لوکال):

```bash
docker exec -it music_school_clickhouse clickhouse-client -q "ALTER USER default IDENTIFIED BY 'devpass'"
```

- پورت‌ها را در محیط تولید پابلیک نکنید؛ از شبکه داخلی و TLS استفاده کنید.

## پراپرتی‌ها و تنظیمات متداول اجرا

- تغییر تعداد رشته‌ها در کوئری:

```bash
curl 'http://localhost:8123/?max_threads=4&query=SELECT%20count()%20FROM%20students'
```

- محدودیت حافظه:

```bash
curl 'http://localhost:8123/?max_memory_usage=1e9&query=SELECT%20count()%20FROM%20students'
```

