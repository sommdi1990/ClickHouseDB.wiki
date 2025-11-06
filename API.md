# رابط برنامه‌نویسی (API)

سرویس اپلیکیشن با زبان Go (فریم‌ورک Gin) برای تعامل ساده با ClickHouse پیاده‌سازی شده است.

## پایانه‌ها

### GET `/health`

- بررسی سلامت و نسخه ClickHouse.

### GET `/students`

- لیست ۱۰۰ هنرجوی آخر.
- پاسخ نمونه:

```json
[
  {
    "student_id": "...",
    "first_name": "محمد",
    "last_name": "رضایی",
    "phone": "0912...",
    "email": "m@example.com",
    "birth_date": "2005-05-12",
    "created_at": "2025-11-06T10:00:00"
  }
]
```

### POST `/students`

- ایجاد هنرجو.
- بدنه نمونه:

```json
{
  "first_name": "سینا",
  "last_name": "کاظمی",
  "phone": "09120009999",
  "email": "sina@example.com",
  "birth_date": "2004-07-21"
}
```

### GET `/courses`

- لیست دوره‌ها.

### POST `/enrollments`

- ثبت‌نام هنرجو در دوره.
- بدنه نمونه:

```json
{
  "student_id": "<uuid>",
  "course_id": "<uuid>",
  "status": "active"
}
```

## مسیر کد

- فایل اصلی: `app/main.go`
- مدیریت وابستگی‌ها: `app/go.mod`


