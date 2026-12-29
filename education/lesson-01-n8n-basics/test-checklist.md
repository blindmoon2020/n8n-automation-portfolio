# چک‌لیست آزمون درس ۱

تاریخ ثبت نتیجه: 2026-12-29  
نسخه n8n: 2.50.20  
نام Workflow: 01 - First Test Workflow  
محیط: اجرای محلی در مرورگر، localhost:5678

| شناسه | آزمون | نتیجه مورد انتظار | نتیجه واقعی | وضعیت |
|---|---|---|---|---|
| T01 | اجرای Manual Trigger | شروع اجرای Workflow | اجرای Workflow با کلیک روی Execute workflow آغاز شد. | قبول |
| T02 | اجرای Edit Fields | تولید فیلد message | در Output تعداد 1 item نمایش داده شد و مقدار message برابر با Hello from my first n8n workflow بود. | قبول |
| T03 | تغییر متن message | نمایش متن جدید | مقدار Value به My first automation is working تغییر کرد؛ Output شامل 1 item و message با همین مقدار جدید بود. | قبول |
| T04 | حذف اتصال Nodeها | مرحله دوم ورودی نگیرد | پس از حذف اتصال و اجرای کل Workflow با Execute workflow، Node اول (Manual Trigger) سبز شد و Node دوم اجرا نشد. | قبول |
| T05 | اتصال مجدد و اجرا | اجرای موفق مجدد | اتصال Manual Trigger به Edit Fields دوباره برقرار شد؛ اجرای کل Workflow خروجی 1 item با مقدار message برابر My first automation is working تولید کرد. | قبول |

## شواهد آزمون‌های انجام‌شده

خروجی واقعی آزمون T02:
```text
Output
1 item
message
Hello from my first n8n workflow
```

خروجی واقعی آزمون T03:
```text
Output
1 item
message
My first automation is working
```

شاهد آزمون T04:
- اتصال بین Manual Trigger و Edit Fields قطع بود.
- کل Workflow با دکمه Execute workflow اجرا شد.
- Manual Trigger سبز شد.
- Node دوم اجرا نشد و خروجی جدیدی تولید نکرد.

شاهد آزمون T05:
- اتصال بین Manual Trigger و Edit Fields دوباره برقرار شد.
- کل Workflow با دکمه Execute workflow اجرا شد.
- خروجی Node دوم شامل 1 item بود.
- مقدار message برابر My first automation is working بود.

در بخش ورودی Trigger پیام زیر دیده شد:
```text
No fields - node executed, but no items were sent on this branch
```
این پیام در این سناریو خطا نیست؛ Manual Trigger داده ورودی ارسال نکرده و Edit Fields فیلد خروجی را ساخته است.

## قالب ثبت خطا
- زمان:
- شناسه آزمون:
- پیام خطا:
- علت احتمالی:
- اقدام اصلاحی:
- نتیجه اجرای مجدد:

## معیار پایان
همه آزمون‌ها باید واقعاً در محیط محلی اجرا و نتیجه واقعی در ستون «نتیجه واقعی» ثبت شود. آزمون‌های اجرا نشده باید در وضعیت «در انتظار» باقی بمانند.
