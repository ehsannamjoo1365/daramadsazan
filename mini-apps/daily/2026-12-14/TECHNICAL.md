# Technical specification — SpecCompare

پیشنهاد، نه پیاده‌سازی. ابتدا PHP 8.x/MySQL موجود مخزن را بررسی و نسخه local-first بدون حساب کاربری بساز. هیچ وابستگی جدید یا endpoint تا بررسی ساختار و محدودیت هاست اضافه نشود.

طرح داده آینده: comparison(id, title, created_at), comparison_item(id, comparison_id, label), attribute(id, item_id, key, value, source_label, observed_at). ورودی‌ها محدود و escape شوند؛ هر مقایسه فقط در اختیار مالک باشد.

API آینده: POST /api/comparisons، GET /api/comparisons/:id، DELETE /api/comparisons/:id. هنوز ساخته نشده‌اند. CSRF، auth، ownership checks، rate limit، validation و حذف امن پیش‌نیازند.

تست: مقادیر خالی/بزرگ، escape HTML، 2–4 محصول، export، حذف داده، keyboard-only و contrast. هیچ deploy انجام نمی‌شود.
