# پشتیبان‌گیری و بازیابی

## BACKUP/RESTORE داخلی

```sql
BACKUP TABLE music_school.students TO Disk('backups', 'bk_2025_11_06');
RESTORE TABLE music_school.students FROM Disk('backups', 'bk_2025_11_06');
```

## بکاپ به S3

```sql
BACKUP DATABASE music_school TO S3('https://bucket.s3.amazonaws.com/clickhouse/bk1', 'AKIA...', 'SECRET');
```

## Freeze/Unfreeze (قدیمی‌تر)

```sql
ALTER TABLE payments FREEZE WITH NAME 'snap_2025_11';
-- کپی پوشه snapshot روی Object Storage
```

## توصیه‌ها

- از بکاپ سطح کل دیتابیس + تست دوره‌ای RESTORE استفاده کنید
- هماهنگی با ریپلیکیشن: ترجیحاً روی Replica ثانویه بکاپ بگیرید


