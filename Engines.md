# موتورهای ذخیره‌سازی (Engines)

## خانواده MergeTree

- `MergeTree`: پایه همه جداول تولیدی؛ پارتیشن، کلید مرتب‌سازی، ایندکس داده‌گریز
- `ReplacingMergeTree`: جایگزینی نسخه جدید با قدیم (با یا بدون ستون ورژن)
- `SummingMergeTree`: جمع خودکار ستون‌های عددی هم‌نام هنگام Merge
- `AggregatingMergeTree`: نگه‌داری حالت‌های تجمعی (`AggregateFunction`)
- `CollapsingMergeTree`: مدل up/down برای حذف-افزودن رویدادها
- `VersionedCollapsingMergeTree`: مشابه قبلی با نسخه

نمونه:

```sql
CREATE TABLE practice_daily_agg
(
  student_id UUID,
  practiced_at Date,
  total_minutes UInt32
)
ENGINE = SummingMergeTree
PARTITION BY toYYYYMM(practiced_at)
ORDER BY (student_id, practiced_at);
```

## موتورهای سبک

- `TinyLog`/`Log`: ساده و بدون ایندکس؛ برای تست/حجم کم
- `StripeLog`: میانگین بین Log و MergeTree
- `Memory`: فقط حافظه، موقتی

## موتورهای یکپارچه‌سازی

- `Kafka`: مصرف مستقیم از Kafka به‌همراه MV برای sink به MergeTree
- `S3`, `HDFS`, `File`: خواندن/نوشتن روی ذخیره‌سازهای خارجی
- `JDBC`/`ODBC`: دسترسی به دیتابیس‌های خارجی

## موتورهای توزیع‌شده

- `Distributed`: پراکسی خواندن/نوشتن بین شاردها/ریپلیک‌ها

```sql
CREATE TABLE events_dist AS events_local
ENGINE = Distributed(cluster_name, db, events_local, sipHash64(user_id));
```

## نماها و دیکشنری‌ها

- `View`/`MaterializedView`: محاسبه‌ی مشتق‌شده از جدول منبع
- `Dictionary`: ساختار Lookup در حافظه/دیسک برای Join بسیار سریع


