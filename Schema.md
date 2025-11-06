# طراحی دیتابیس و اسکیما

این پروژه از ClickHouse برای ذخیره‌ی داده‌های تحلیلی-عملیاتی استفاده می‌کند. جداول اصلی:

## جداول بُعدی

- `students`: اطلاعات هنرجو
- `teachers`: اطلاعات استاد
- `instruments`: سازها
- `rooms`: اتاق‌ها
- `courses`: دوره‌ها (مرتبط با ساز)

## جداول رویدادی/واقعیت

- `enrollments`: ثبت‌نام هنرجو در دوره‌ها (با وضعیت)
- `lessons`: جلسات کلاس (زمان، مدرس، اتاق، مدت)
- `attendance`: حضور/غیاب هنرجو در جلسه
- `payments`: پرداخت‌های هنرجو
- `practice_logs`: لاگ تمرین روزانه هنرجو

## تجمیع‌ها

- `practice_daily_agg`: مجموع دقایق تمرین روزانه برای هر هنرجو (با MV)

## مسیر اسکریپت‌ها

- ساخت اسکیما: `clickhouse/init/01_schema.sql`
- داده نمونه: `clickhouse/init/02_seed.sql`

## نکات طراحی

- کلیدها UUID هستند تا درج سریع و امن باشد.
- برای گزارش تمرین روزانه از `SummingMergeTree` و `Materialized View` استفاده شده است.
- ClickHouse روابط را enforce نمی‌کند؛ در لایه اپلیکیشن صحت داده بررسی می‌شود.

## انواع داده‌ی پرکاربرد در ClickHouse

- اعداد: `Int8..Int64`, `UInt8..UInt64`, `Float32/64`
- تاریخ/زمان: `Date`, `Date32`, `DateTime`, `DateTime64(3)`
- متنی: `String`, `FixedString(N)`
- ساختاری: `Array(T)`, `Map(K,V)`, `Tuple(...)`
- ویژه: `UUID`, `Decimal(P,S)`, `IPv4/IPv6`, `Nullable(T)`, `LowCardinality(String)`

> نکته: برای ستون‌های متنی با تعداد مقادیر تکراری کم از `LowCardinality(String)` استفاده کنید.

## طراحی کلید و پارتیشن در MergeTree

- `ORDER BY`: ترتیب فیزیکی داده و کلید جست‌وجو/پرش (data skipping)
- `PRIMARY KEY`: پیش‌فرض همان `ORDER BY` است؛ می‌توان زیرمجموعه باشد
- `PARTITION BY`: تقسیم فیزیکی به پارتیشن (معمولاً بر اساس ماه/سال زمان)
- `SAMPLE BY`: نمونه‌برداری سریع برای کوئری‌های نمونه‌ای

نمونه طراحی جدول واقعیت با پارتیشن ماه و کلید زمانی-شناسه:

```sql
CREATE TABLE payments
(
  payment_id UUID,
  student_id UUID,
  amount Decimal(12,2),
  paid_at DateTime,
  meta Map(String, String)
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(paid_at)
ORDER BY (student_id, paid_at)
SETTINGS index_granularity = 8192;
```

## TTL، پروجکشن‌ها و ایندکس‌های کمکی

- `TTL` برای حذف یا جابه‌جایی داده به دیسک/ولوم ارزان‌تر:

```sql
ALTER TABLE payments MODIFY TTL paid_at + INTERVAL 365 DAY DELETE;
```

- Projection‌ها snapshotهای از پیش مرتب/تجمیع‌شده برای شتاب‌دهی به برخی کوئری‌ها
- ایندکس‌های داده‌گریز (data-skipping) مانند `minmax`, `set`, `bloom_filter` روی ستون‌های فیلتر متداول

## خانواده‌ی MergeTree مورد استفاده

- `SummingMergeTree`: جمع ستون‌های عددی هم‌نام در ادغام پارت‌ها
- `AggregatingMergeTree`: نگه‌داری حالت‌های تجمعی (`AggregateFunction`) برای کوئری‌های تحلیلی
- `ReplacingMergeTree`: یک ردیف جدید جایگزین نسخه‌ی قدیمی می‌شود (بر اساس کلید)

> هشدار: `ALTER ... UPDATE/DELETE` در ClickHouse پرهزینه است؛ تا حد ممکن طرحی انتخاب کنید که نیاز به جهش (mutation) کم
> باشد.


