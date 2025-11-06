# ورود داده و یکپارچه‌سازی

## INSERT با فرمت‌های مختلف

```sql
INSERT INTO students FORMAT JSONEachRow
{"student_id":"...","first_name":"...","last_name":"..."}
```

- فرمت‌ها: `CSV`, `TSV`, `JSONEachRow`, `Parquet`

## Async Inserts

```sql
SET async_insert = 1, wait_for_async_insert = 1;
INSERT INTO practice_logs VALUES (...);
```

## Kafka Engine

```sql
CREATE TABLE raw_kafka
(
  key String, value String, ts DateTime
)
ENGINE = Kafka SETTINGS kafka_broker_list='kafka:9092', kafka_topic_list='topic1', kafka_group_name='cg1', kafka_format='JSONEachRow';

CREATE MATERIALIZED VIEW raw_to_logs TO practice_logs AS
SELECT ... FROM raw_kafka;
```

## S3 Engine و پارکت

```sql
SELECT * FROM s3('https://bucket.s3.amazonaws.com/data/*.parquet');
```

## فایل‌های محلی

```sql
SELECT * FROM file('data.csv', 'CSV');
```


