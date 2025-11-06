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


