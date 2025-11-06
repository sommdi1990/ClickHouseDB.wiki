# کارایی و تیونینگ

## الگوهای درج

- درج‌های Batch بزرگ‌تر (۱k–100k ردیف) → قطعات کمتر → Merge سریع‌تر
- اجتناب از پارتیشن‌بندی ریزدانه

## طراحی کلید

- ستون‌های فیلتر پرتکرار را در `ORDER BY` بگنجانید
- از `LowCardinality(String)` برای ابعاد کم‌مقدار استفاده کنید

## تنظیمات مهم کوئری

```sql
SET max_threads = 8;
SET max_bytes_before_external_group_by = '2Gi';
SET prefer_localhost_replica = 1;
```

## ایندکس‌های داده‌گریز و پروجکشن

- ایندکس‌های `bloom_filter` برای جست‌وجوی زیررشته/مقادیر نادر
- Projection برای الگوهای تحلیلی پرتکرار

## اجتناب از جهش‌های پرهزینه

- به‌جای `ALTER ... UPDATE/DELETE` از MV و جداول مرحله‌ای استفاده کنید

## منابع سیستمی

- دیسک سریع (NVMe)، فایل‌سیستم XFS/EXT4، بدون overcommit شدید
- تنظیم `vm.max_map_count` مناسب و محدودیت ulimit بالا

## راهکارهای توزیع‌شده

- کلید شارد پایدار و یکنواخت انتخاب کنید
- از `Distributed` با `prefer_localhost_replica=1` برای locality بهره ببرید


