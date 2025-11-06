# تکرار و شاردینگ

## Keeper (زی‌کیپر/کلیکهوس-کیپر)

- نگه‌دارنده متادیتا برای ریپلیکیشن MergeTree
- می‌توانید از ClickHouse Keeper به‌جای ZooKeeper استفاده کنید

## ReplicatedMergeTree

```sql
CREATE TABLE lessons_local ON CLUSTER cluster_name
(
  lesson_id UUID,
  scheduled_at DateTime,
  teacher_id UUID
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/lessons_local', '{replica}')
PARTITION BY toYYYYMM(scheduled_at)
ORDER BY (teacher_id, scheduled_at);
```

- هر شارد چند Replica؛ نوشتن روی یک Replica، بازمیرسد به بقیه

## توزیع و شاردینگ

- شاردینگ بر اساس کلید هش: یکنواختی بار و تعادل اندازه پارتیشن‌ها
- جدول `Distributed` برای اجرای کوئری در همه شاردها و ادغام نتایج

استراتژی‌های معمول کلید:

- شناسه کاربر/هنرجو (`sipHash64(student_id)`)
- بازه زمانی (برای بارهای append-only)

## نکته‌ها

- تعداد زیاد پارت‌های کوچک سرعت Merge را کم می‌کند؛ اندازه batch درج را افزایش دهید
- در دسترس‌بودن: حداقل 2 Replica در هر شارد


