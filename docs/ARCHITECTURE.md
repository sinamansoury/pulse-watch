<div dir="rtl">

# معماری فنی PulseWatch

این مستند نمای کلی معماری سرویس‌ها، تفکیک لایهٔ پایشگر شبکه و جریان پردازش غیرهمزمان در سامانهٔ PulseWatch را نمایش می‌دهد.

---

## نمودار کلی سرویس‌ها

</div>

<div dir="ltr">

```mermaid
flowchart LR
    User["کاربر / مرورگر"] --> Nginx["frontend (React + Vite + Nginx)"]
    Nginx --> API["backend (Django / DRF + Gunicorn)"]
    API --> PG[("postgres (PostgreSQL 16)")]
    API --> Redis[("redis (Redis 7: Cache & Broker)")]
    API -->|"HTTP داخلی با توکن"| Probe["probe (FastAPI Network Worker)"]

    Beat["celery-beat"] --> Redis
    Redis --> WFast["celery-realtime"]
    Redis --> WSlow["celery-slow"]

    WFast --> PG
    WFast --> Probe
    WSlow --> PG

    Probe -->|"HTTP / TCP / DNS / Ping / SMTP / SSL"| Target["سرویس‌های تحت پایش"]
    WFast -->|"REST API + Playbook Fallback"| Gemini["Google Gemini API"]
    WFast -->|"بله، تلگرام، ایمیل، SMS، Webhook امضاشده"| Notify["کانال‌های هشدار"]
```

</div>

<div dir="rtl">

---

## طراحی و تفکیک مسئولیت‌ها

1. **جداسازی کامل پایشگر شبکه:** تمامی درخواست‌های شبکه شامل <code dir="ltr">HTTP/HTTPS</code> و <code dir="ltr">TCP</code> و <code dir="ltr">DNS</code> و <code dir="ltr">Ping</code> و <code dir="ltr">SMTP</code> و <code dir="ltr">SSL/TLS</code> به‌جای اجرای مستقیم داخل پردازش وب بک‌اند، از طریق سرویس ایزولهٔ <code dir="ltr">probe</code> مبتنی بر FastAPI انجام می‌شوند تا گلوگاه‌های شبکه روی پاسخ‌گویی API و پنل کاربری اثر نگذارند. ارتباط داخلی با متغیر <code dir="ltr">PROBE_INTERNAL_TOKEN</code> محافظت می‌شود.
2. **صف‌های دوگانهٔ Celery:** صف فوری <code dir="ltr">celery-realtime</code> وظیفهٔ اجرای پایش‌های با اولویت بالا، ثبت وضعیت رخدادها، ارسال هشدارها و تحلیل هوشمند قطعی را بر عهده دارد. صف <code dir="ltr">celery-slow</code> کارهای زمان‌بر و تجمیع‌های دوره‌ای مثل آمار روزانه و پاک‌سازی داده‌های منقضی را بر اساس دورهٔ نگهداری هر پلن اجرا می‌کند.
3. **هوش مصنوعی با لایهٔ پشتیبان قطعی:** هنگام بروز قطعی، ایجنت عیب‌یاب داده‌های تشخیصی لایه‌های DNS، TCP، SSL و HTTP را جمع‌آوری کرده و برای تحلیل علت ریشه‌ای از سرویس Gemini API استفاده می‌کند. در صورت بروز خطا، محدودیت نرخ، اتمام سهمیه یا نبود کلید API، سامانه به دفترچهٔ تحلیل خطای داخلی سوئیچ می‌کند تا کاربر همچنان گزارش عملیاتی قابل اتکا دریافت کند.
4. **محاسبهٔ آپتایم و پنجرهٔ نگهداری:** بررسی‌های انجام‌شده داخل پنجره‌های نگهداری تعریف‌شده از محاسبهٔ آپتایم ۲۴ ساعته کنار گذاشته می‌شوند و با وضعیت خنثی نمایش داده می‌شوند تا آمار SLA دچار خطای کاذب نشود.
5. **بومی‌سازی و جداسازی داده‌های کاربران:** داده‌های هر کاربر در تمام اندپوینت‌ها ایزوله شده‌اند؛ پردازش زمان‌بندی‌ها و محدودیت‌های روزانه با منطقهٔ زمانی <code dir="ltr">Asia/Tehran</code> هماهنگ است و رابط کاربری از تاریخ شمسی و چیدمان راست‌به‌چپ پشتیبانی می‌کند.

---

## ماژول‌های بک‌اند

| ماژول Django | مسئولیت اصلی |
| :---: | ---: |
| <code dir="ltr">accounts</code> | احراز هویت JWT و OTP، تأیید مالکیت تماس، مدیریت پلن‌ها و سهمیه‌ها |
| <code dir="ltr">monitors</code> | مدیریت مانیتورهای HTTP و TCP و DNS و Ping و SMTP و تنظیم بازه‌های پایش |
| <code dir="ltr">heartbeats</code> | پایش دوره‌ای کران‌جاب‌ها و تشخیص تأخیر یا از دست رفتن پینگ |
| <code dir="ltr">incidents</code> | چرخهٔ عمر رخدادها، لینک تأیید رؤیت یک‌کلیکی و ثبت وضعیت بازیابی |
| <code dir="ltr">maintenance</code> | زمان‌بندی پنجره‌های نگهداری و جداسازی آن‌ها از آمار آپتایم |
| <code dir="ltr">alerts</code> | مدیریت کانال‌های بله، تلگرام، ایمیل، پیامک و وب‌هوک امضاشده با HMAC |
| <code dir="ltr">agent</code> | ایجنت تحلیل ریشه‌ای Gemini، دفترچهٔ تحلیل خطا و کنترل سهمیهٔ AI |
| <code dir="ltr">status_pages</code> | صفحات وضعیت عمومی سرویس‌ها و صفحهٔ سلامت زندهٔ سامانه در مسیر <code dir="ltr">/status</code> |
| <code dir="ltr">analytics</code> | تحلیل‌گر محصول سمت سرور و گزارش قیف تبدیل برای مدیران |

</div>
