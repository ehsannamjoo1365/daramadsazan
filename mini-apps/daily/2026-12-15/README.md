# Product Fit Comparison Cards

**تاریخ طرح:** 2026-12-15  
**وضعیت:** ایده و مشخصات پیشنهادی؛ هنوز کد MVP، تست یا استقرار انجام نشده است.

## مسئله و ارزش پیشنهادی
کاتالوگ نمونه به تنهایی به خریدار کمک نمی‌کند چند محصول را بر اساس معیارهای کاربردی مقایسه کند.

ساخت کارت مقایسه محلی با معیارهای قابل تنظیم (کاربرد، اندازه، جنس، ویژگی) و shareable summary؛ هیچ stock یا قیمت واقعی فرض نمی‌شود.

## مخاطب و سن مناسب
۱۸+؛ خریداران آنلاین و فروشندگان خرد

## تحقیق بازار و رقبا
رقابت از ابزارهای فروشگاه‌ساز و مقایسه‌گر محصول است؛ تقاضای تبدیل مشخصات محصول به تصمیم خرید باید با فروشندگان تست شود. این ایده روی داده‌های واردشده توسط مدیر تمرکز دارد.

**رقبا:** Shopify product comparison apps، WooCommerce comparison plugins، جدول‌های مقایسه فروشگاه‌ها؛ تمایز احتمالی تجربه فارسی RTL و کاتالوگ نمونه.

## جریان صفحات و UX
انتخاب دسته → افزودن ۲ تا ۴ محصول نمونه → انتخاب معیار → جدول مقایسه → ذخیره/اشتراک متن → بازگشت به کاتالوگ.

## ویژگی‌های MVP و مرزبندی قابلیت‌ها
فرانت‌اند و داده نمونه؛ مقایسه client-side؛ برچسب demo؛ بدون cart/checkout/inventory/payment/referral attribution.

## مدل درآمد و قیمت‌گذاری
هزینه راه‌اندازی یا اشتراک B2B برای فروشندگان پس از اعتبارسنجی؛ رایگان برای خریدار. درگاه هنوز موجود نیست.

## هزینه، ریسک و حریم خصوصی
کم؛ UI محلی و بدون API. ریسک گمراهی با قیمت/مشخصات غیرواقعی؛ نمایش منبع و زمان بروزرسانی داده لازم.

## معیارهای موفقیت
تعداد مقایسه تکمیل‌شده، نرخ share، زمان تصمیم، درصد فیلدهای ناقص، بازخورد فروشنده.

## مشخصات فنی و معماری
Frontend فعلی؛ schema داده محصولات موجود را فقط پس از بررسی تطبیق دهید؛ compare state در حافظه/localStorage؛ بدون backend.

## دیتابیس و API
بدون DB جدید؛ مدل مفهومی ProductAttribute(key,label,value,source,updatedAt). API ندارد.

## نقشه راه
۱) مدل معیارهای دسته‌بندی؛ ۲) جدول responsive؛ ۳) نشان داده نمونه؛ ۴) تست RTL و دسترس‌پذیری؛ ۵) مصاحبه فروشنده؛ ۶) بررسی backend فقط پس از اعتبارسنجی.

## منابع تحقیق
- Sprout Social, 2026 Social Media Content Strategy Report: https://sproutsocial.com/insights/data/2026-social-media-content-strategy-report/
- Telegram Mini Apps Terms: https://telegram.org/tos/mini-apps
- Telegram Bot Features and Monetization: https://core.telegram.org/bots/features/
- Telegram Stars payments for digital goods: https://core.telegram.org/bots/payments-stars
- CoinGecko wallet tracking explainer: https://www.coingecko.com/learn/coingecko-wallet-tracking
- Coldhold watch-only product: https://coldhold.app/about/

منابع عمومی بالا فقط برای جهت‌دهی به مسئله/رقابت استفاده شده‌اند؛ آمار بازار اختصاصی، willingness-to-pay و تبدیل فروش هنوز اندازه‌گیری نشده و باید با مصاحبه و pilot بدون هزینه بررسی شود.

## محدودیت اجرا
هیچ secret یا داده حساس لازم نیست. هیچ تراکنش، درگاه، خرید، اشتراک، deploy یا انتشار انجام نشده است. هر پرداخت دیجیتال درون Telegram باید با سیاست رسمی Stars تطبیق داده شود. این سند ادعای قابلیت پیاده‌سازی‌شده ندارد.
