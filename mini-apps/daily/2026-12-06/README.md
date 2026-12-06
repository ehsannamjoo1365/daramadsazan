# Daramadsazan Mini-App Idea — 2026-12-06
## Concept
**سازنده کارت مقایسه تأمین‌کننده**: فروشنده کوچک، مشخصات دو یا سه محصول/تأمین‌کننده را به‌صورت دستی وارد می‌کند و کارت مقایسه قابل چاپ/اشتراک می‌سازد؛ هیچ سفارش یا پرداختی انجام نمی‌شود.
## Audience / age
کسب‌وکارهای خرد، فروشندگان شبکه‌های اجتماعی و خریداران عمده، ۱۸+.
## Market signal / alternatives
Mastercard Dreamonomics 2026 گزارش می‌کند 73% SMEها محتوا تولید می‌کنند و 40% آن را محرک رشد می‌دانند: https://www.mastercard.com/content/dam/mccom/shared/news-and-trends/stories/2026/creator-economy-research/Dreamonomics_Content-powered%20businesses_November%202026.pdf
جایگزین‌ها: spreadsheet، قالب‌های Canva و نرم‌افزارهای کاتالوگ؛ تقاضای پرداخت برای ابزار مستقل هنوز نیازمند مصاحبه مشتری است.
## Value / UX
ورود دستی ویژگی‌ها → انتخاب معیار → جدول مقایسه → خروجی HTML/print. هر مقدار با برچسب «واردشده توسط کاربر» و تاریخ ثبت نشان داده می‌شود.
## MVP
بدون backend: فرم مقایسه 2–3 آیتم، اعتبارسنجی، ذخیره محلی، چاپ/کپی. با پشته HTML/CSS/JS فعلی؛ بدون تغییر معماری فروشگاه.
## Monetization
قالب‌های تخصصی یا white-label یک‌باره 3–9 دلار؛ ابتدا تست willingness-to-pay. هیچ فروش یا کمیسیون واقعی.
## Technical/data
localStorage object CompareSheet {id, title, criteria[], options[], updatedAt}; عدم API در MVP.
## Privacy/legal
بدون داده شخصی/پرداخت؛ اخطار صحت داده با کاربر است؛ عدم استفاده از قیمت‌های illustrative به‌عنوان قیمت جاری. امکان پاک‌سازی.
## Cost / risks
هزینه پایین، 2–4 روز برای MVP؛ ریسک اصلی داده نادرست و تمایز کم نسبت به Sheets/Canva.
## Metrics
تعداد برگه‌های تکمیل‌شده، خروجی چاپ، زمان تکمیل، استفاده مجدد و تمایل به پرداخت.
## Roadmap
نمونه UX → تست فروشندگان → پیاده‌سازی → تست موبایل/RTL → قیمت‌سنجی.
## Status
ایده و مشخصات؛ هنوز پیاده‌سازی نشده.
