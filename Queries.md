# نمونه پرس‌وجوها (Queries)

## 1) آخرین ۱۰ هنرجو

```sql
SELECT first_name, last_name, email, created_at
FROM students
ORDER BY created_at DESC
LIMIT 10;
```

## 2) تعداد ثبت‌نام‌ها به تفکیک وضعیت

```sql
SELECT status, count() AS c
FROM enrollments
GROUP BY status
ORDER BY c DESC;
```

## 3) برنامه جلسات یک دوره در بازه‌ی زمانی

```sql
SELECT l.scheduled_at, l.duration_min, t.first_name || ' ' || t.last_name AS teacher
FROM lessons AS l
LEFT JOIN teachers AS t ON l.teacher_id = t.teacher_id
WHERE l.course_id = {course_id:String}
  AND l.scheduled_at BETWEEN toDateTime('2025-01-01') AND toDateTime('2025-12-31')
ORDER BY l.scheduled_at;
```

## 4) مجموع تمرین روزانه هنرجو (از جدول تجمیعی)

```sql
SELECT practiced_at, total_minutes
FROM practice_daily_agg
WHERE student_id = {student_id:String}
ORDER BY practiced_at DESC
LIMIT 30;
```

## 5) مجموع پرداخت‌ها در ماه جاری

```sql
SELECT toStartOfMonth(paid_at) AS month, sum(amount) AS total_amount
FROM payments
WHERE toStartOfMonth(paid_at) = toStartOfMonth(now())
GROUP BY month;
```

> نکته: پارامتر `{...:String}` را با مقدار UUID مناسب جایگزین کنید.

## 6) انواع Join در ClickHouse

- `ANY`/`ALL`، `ASOF` برای سری‌های زمانی

```sql
SELECT l.scheduled_at, t.first_name
FROM lessons AS l
ANY LEFT JOIN teachers AS t ON l.teacher_id = t.teacher_id;
```

## 7) توابع آرایه و نگاشت

```sql
SELECT
  length(notes) AS n,
  arrayFilter(x -> x > 10, notes) AS gt10
FROM practice_logs;
```

## 8) توابع تقریبی و حالت‌های تجمعی

```sql
SELECT uniqExact(student_id) AS exact_u, uniqCombined(student_id) AS approx_u FROM enrollments;

-- نگه‌داری حالت و تجمیع دوباره
CREATE TABLE enroll_agg ENGINE = AggregatingMergeTree ORDER BY course_id AS
SELECT course_id, countState() AS cst FROM enrollments GROUP BY course_id;

SELECT course_id, countMerge(cst) FROM enroll_agg GROUP BY course_id;
```

## 9) Window Functions

```sql
SELECT
  student_id,
  paid_at,
  amount,
  sum(amount) OVER (PARTITION BY student_id ORDER BY paid_at ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM payments;
```

## 10) نماها و Materialized View

```sql
CREATE MATERIALIZED VIEW practice_daily_agg_mv
TO practice_daily_agg AS
SELECT student_id, toDate(practiced_at) AS practiced_at, sum(minutes) AS total_minutes
FROM practice_logs
GROUP BY student_id, practiced_at;
```

## 11) تنظیمات در سطح کوئری

```sql
SET max_threads = 4; -- فقط برای این سشن
SELECT /*+ SETTINGS max_threads=4 */ count() FROM practice_logs;
```


