# گزارش آزمون اجرایی — پروژه ۱: Lead Management Mini CRM

تاریخ اجرا: 2026-12-30 و 2026-12-31  
محیط: n8n محلی، نسخه 2.50.20  
Workflow: `01 - Lead Management CRM`

> تمام داده‌های زیر ساختگی هستند و برای تمرین استفاده شده‌اند.

## ساختار فعلی Workflow

`Manual Trigger → Edit Fields → Normalize Customer Data → IF`

در IF پنج شرط با اتصال `AND` تنظیم شده‌اند:
- `{{$json.email}}` → String: `is not empty`
- `{{$json.full_name}}` → String: `is not empty`
- `{{$json.phone}}` → String: `is not empty`
- `{{$json.email}}` → String: `matches regex`
- `{{$json.phone}}` → String: `matches regex`

الگوی Regex ایمیل:

```regex
^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$
```

الگوی Regex تلفن:

```regex
^\+[1-9]\d{7,14}$
```

این دو الگو فقط اعتبارسنجی اولیهٔ قالب را انجام می‌دهند؛ وجود واقعی ایمیل، فعال بودن شماره یا مالکیت آن‌ها را اثبات نمی‌کنند.

## داده آزمایشی

| فیلد | مقدار معتبر آزمایشی |
|---|---|
| full_name | Ali Ahmadi |
| email | ali@example.com |
| phone | +989121234567 |

## نتایج آزمون‌های اجراشده

| شناسه | سناریو | نتیجه مورد انتظار | نتیجه مشاهده‌شده | وضعیت |
|---|---|---|---|---|
| CRM-T01 | اجرای Manual Trigger | اجرای موفق Node | Node سبز شد | قبول |
| CRM-T02 | ساخت اطلاعات در Edit Fields | تولید یک Item با نام و ایمیل | یک Item با مقادیر صحیح مشاهده شد | قبول |
| CRM-T03 | افزودن شماره تماس | نمایش سه فیلد نام، ایمیل و تلفن | هر سه مقدار مشاهده شدند | قبول |
| CRM-T04 | ایمیل غیرخالی در IF | یک Item در True | True Branch: 1 item | قبول |
| CRM-T05 | ایمیل خالی در IF | یک Item در False | False Branch: 1 item؛ True خالی | قبول |
| CRM-T06 | بازگرداندن ایمیل معتبر | بازگشت به مسیر True | کاربر بازگشت مقدار و تأیید نتیجه را اعلام کرد | قبول |
| CRM-T07 | نام خالی، با حفظ کلید full_name | یک Item در False | False Branch: 1 item | قبول |
| CRM-T08 | نام کامل و ایمیل و تلفن کامل | یک Item در True | True Branch: 1 item | قبول |
| CRM-T09 | تلفن خالی، با حفظ کلید phone | یک Item در False | کاربر تأیید کرد شرط سوم درست عمل کرد | قبول |
| CRM-T10 | بازگرداندن تلفن معتبر و اجرای مجدد | یک Item در True | کاربر نتیجه را تأیید کرد | قبول |
| CRM-T11 | هر سه شرط هم‌زمان با داده کامل | True: یک Item؛ False: صفر | کاربر نتیجه را تأیید کرد | قبول |
| CRM-T12 | ایمیل معتبر `ali@example.com` با Regex | یک Item در True | True Branch: 1 item | قبول |
| CRM-T13 | ایمیل نامعتبر `abc` | یک Item در False | False Branch: 1 item | قبول |
| CRM-T14 | ایمیل نامعتبر `ali@` | یک Item در False | False Branch: 1 item | قبول |
| CRM-T15 | بازگرداندن ایمیل معتبر `ali@example.com` | یک Item در True | کاربر اجرای موفق را تأیید کرد | قبول |
| CRM-T16 | شماره معتبر `+989121234567` با Regex | یک Item در True | کاربر نتیجه را تأیید کرد | قبول |
| CRM-T17 | شماره نامعتبر `09121234567` | یک Item در False | False Branch: 1 item | قبول |
| CRM-T18 | شماره نامعتبر `+0123456789` | یک Item در False | False Branch: 1 item | قبول |
| CRM-T19 | بازگرداندن شماره معتبر `+989121234567` | یک Item در True | کاربر اجرای موفق را تأیید کرد | قبول |
| CRM-T20 | اتصال Edit Fields1 به خروجی True و تنظیم `validation_status=VALID` با حفظ ورودی‌های دیگر | عبور داده معتبر و حفظ نام، ایمیل و تلفن | خروجی یک Item با هر سه فیلد و `VALID` مشاهده شد | قبول |
| CRM-T21 | اتصال Edit Fields2 به خروجی False و تنظیم `validation_status=INVALID` با حفظ ورودی‌های دیگر | عبور داده نامعتبر و حفظ فیلدهای ورودی | با ایمیل `abc` خروجی یک Item شامل نام، ایمیل، تلفن و `INVALID` مشاهده شد | قبول |
| CRM-T22 | اجرای دوباره با ایمیل معتبر `ali@example.com` و بررسی شاخه True | True Branch: یک Item؛ خروجی نهایی `VALID` | True Branch یک Item داشت و خروجی Edit Fields1 مقدار `VALID` نشان داد | قبول |
| CRM-T23 | پاک‌سازی ورودی خام شامل فاصله‌های اضافی، حروف بزرگ ایمیل و فاصله‌های شماره تلفن | نام `Ali Ahmadi`، ایمیل `ali@example.com` و تلفن `+989121234567` | کاربر تأیید کرد هر سه مقدار در خروجی Normalize Customer Data دقیقاً درست هستند | قبول |
| CRM-T24 | عبور داده پاک‌سازی‌شده و معتبر از شاخه True | حفظ نام، ایمیل و تلفن پاک‌سازی‌شده و افزودن `VALID` | کاربر خروجی شاخه True را با هر چهار مقدار مورد انتظار تأیید کرد | قبول |
| CRM-T25 | عبور ایمیل نامعتبر `abc` از شاخه False پس از روشن کردن Include Other Input Fields | حفظ نام، ایمیل و تلفن و افزودن `INVALID` | کاربر تأیید کرد خروجی شاخه False شامل هر سه فیلد و مقدار `INVALID` است | قبول |

## پاک‌سازی داده‌ها

Node با نام `Normalize Customer Data` پیش از IF قرار دارد و این Expressionها را اجرا می‌کند:

```javascript
{{ ($json.full_name ?? '').trim().replace(/\\s+/g, ' ') }}
{{ ($json.email ?? '').trim().toLowerCase() }}
{{ ($json.phone ?? '').trim().replace(/[\\s()-]/g, '') }}
```

گزینه `Include Other Input Fields` در این Node روشن است. آزمون CRM-T23 با ورودی‌های دارای فاصله و حروف بزرگ انجام شد و هر سه خروجی پاک‌سازی‌شده مطابق انتظار بودند.

## مسیرهای نهایی اعتبارسنجی

ساختار فعلی:

`Manual Trigger → Edit Fields → Normalize Customer Data → IF`

- خروجی **True** به `Edit Fields1` متصل است؛ فیلد `validation_status` با مقدار `VALID` تنظیم شده و گزینه `Include Other Input Fields` روشن است.
- خروجی **False** به `Edit Fields2` متصل است؛ فیلد `validation_status` با مقدار `INVALID` تنظیم شده و گزینه `Include Other Input Fields` روشن است.
- در اجرای داده معتبر، True Branch یک Item داشت و خروجی Edit Fields1 شامل `VALID` بود.
- در اجرای داده نامعتبر با ایمیل `abc`، False Branch یک Item داشت و خروجی Edit Fields2 شامل `INVALID` بود.
- در هر دو Node شاخه True و False، گزینه `Include Other Input Fields` روشن است؛ آزمون‌های CRM-T24 و CRM-T25 حفظ داده‌ها را تأیید کردند.
- فیلد `validation_status` از Node ورودی اولیه حذف شده است؛ وضعیت فقط در Nodeهای انتهایی شاخه‌ها تعیین می‌شود.
- پس از آزمون شاخه False، ایمیل ورودی به مقدار معتبر ` Ali@Example.COM ` بازگردانده و Workflow ذخیره شد.
- هنگام بررسی اجرای معتبر، خاکستری بودن شاخه False طبیعی بود؛ چون اجرای جاری از شاخه True عبور کرده بود.

## نکات و محدودیت‌ها

- این آزمون‌ها در n8n محلی و با داده ساختگی انجام شده‌اند.
- Regexها قالب رایج ایمیل و شماره بین‌المللی را به‌صورت اولیه بررسی می‌کنند؛ اعتبار واقعی یا مالکیت آن‌ها را تضمین نمی‌کنند.
- هنوز ورودی Webhook، ذخیره‌سازی پایدار، جلوگیری از رکورد تکراری، دسته‌بندی و گزارش‌گیری پیاده‌سازی نشده‌اند.
- فایل Export از Workflow و تصاویر شواهد هنوز به مخزن اضافه نشده‌اند.
- وضعیت «قبول» فقط به سناریوهای اجراشده در جدول مربوط است و به معنی تکمیل کل پروژه نیست.

## گام بعدی

پس از بازبینی و ثبت Export نهایی Workflow، طراحی و آزمون ذخیره‌سازی پایدار محلی و جلوگیری از ثبت Lead تکراری انجام می‌شود.
