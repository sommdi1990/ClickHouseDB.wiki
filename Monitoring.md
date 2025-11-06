# مانیتورینگ و مشاهده‌پذیری

## جدول‌های سیستم

- `system.parts`: وضعیت پارت‌ها
- `system.merges`: ادغام‌های در حال اجرا
- `system.mutations`: جهش‌ها و وضعیت آن‌ها
- `system.query_log` / `system.query_thread_log`: لاگ کوئری‌ها

نمونه‌ها:

```sql
SELECT table, count() AS parts, sum(rows) AS r FROM system.parts WHERE active GROUP BY table ORDER BY r DESC;
SELECT * FROM system.merges ORDER BY elapsed DESC LIMIT 10;
SELECT query_id, type, query, read_rows, read_bytes, memory_usage FROM system.query_log ORDER BY event_time DESC LIMIT 50;
```

## متریک‌ها

- اکسپورت Prometheus از `http://host:9363/metrics` (در ایمیج‌های رسمی)

## لاگ‌ها

- `clickhouse-server` لاگ‌های خطی دارد؛ سطح لاگ را با تنظیمات افزایش دهید


