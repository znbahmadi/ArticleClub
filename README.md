# ArticleClub — فاز دوم (Frontend)

سامانه نمونه مدیریت و مطالعه مقالات علمی. این مخزن شامل پیاده‌سازی رابط کاربری فاز دوم با HTML5، CSS3 و JavaScript خالص است.

## ساختار پروژه

```text
ArticleClub_Phase2/
├── index.html
├── assets/
│   ├── css/styles.css
│   ├── js/app.js
│   └── data/data.json
├── docs/
│   ├── Phase2_Documentation.md
│   └── Page_Requirement_Traceability.md
├── .gitignore
└── README.md
```

## اجرا

**روش سریع:** فایل `index.html` را در مرورگر باز کنید. اگر مرورگر بارگذاری JSON را به‌دلیل محدودیت `file://` مسدود کرد، از روش زیر استفاده کنید.

**روش پیشنهادی:** پوشه را در Visual Studio Code باز کنید، افزونه Live Server را نصب کنید و روی `index.html` گزینه **Open with Live Server** را بزنید.

همچنین می‌توان از Python برای اجرای سرور محلی استفاده کرد:

```bash
python -m http.server 8000
```

سپس نشانی `http://localhost:8000` را در مرورگر باز کنید.

## حساب‌های آزمایشی

| نقش | ایمیل | رمز |
|---|---|---|
| پژوهشگر | `researcher@example.com` | `123456` |
| مدیر | `admin@example.com` | `123456` |

## امکانات نسخه Frontend

- ورود آزمایشی و نمایش امکانات بر اساس نقش
- داشبورد و ناوبری بین صفحات
- ثبت، جست‌وجو، فیلتر، مشاهده، ویرایش و حذف مقاله
- فهرست مطالعه شخصی با سه وضعیت
- ثبت خلاصه و یادداشت شخصی
- اشتراک‌گذاری مقاله و ثبت نظر
- مدیریت کاربران و دسته‌بندی‌ها برای مدیر
- گزارش‌های آماری پایه
- طراحی راست‌به‌چپ و واکنش‌گرا

## فناوری‌ها

- HTML5: ساختار صفحات و فرم‌ها
- CSS3: طراحی بصری، Flexbox، Grid و Media Queries
- JavaScript (Vanilla): منطق صفحات، رویدادها، اعتبارسنجی سمت مرورگر و تعاملات
- JSON: داده‌های اولیه نمونه
- localStorage: نگهداری محلی تغییرات آزمایشی در مرورگر

## مستندات

- `docs/Phase2_Documentation.md`: توضیح فنی و محدوده فاز دوم
- `docs/Page_Requirement_Traceability.md`: نگاشت صفحات به نیازمندی‌های FR و Use Case

## تاریخچه توسعه

تاریخچه Commitهای این مخزن، مراحل ساختاردهی، پیاده‌سازی رابط، تعاملات، مدیریت نقش‌ها و مستندسازی را ثبت می‌کند. برای مشاهده آن اجرا کنید:

```bash
git log --oneline --decorate
```

## وضعیت مخزن آنلاین

این بسته شامل مخزن Git محلی و تاریخچه Commit است. برای انتشار آنلاین، یک مخزن خالی در حساب GitHub خود با نام `ArticleClub` بسازید و آدرس واقعی آن را در مستندات جایگزین کنید. الگوی نشانی:

`https://github.com/<YOUR-USERNAME>/ArticleClub`

سپس دستورات زیر را در پوشه پروژه اجرا کنید:

```bash
git remote add origin https://github.com/<YOUR-USERNAME>/ArticleClub.git
git branch -M main
git push -u origin main
```

## محدودیت‌ها

این نسخه صرفاً Frontend آزمایشی است. احراز هویت امن، مجوزدهی سمت سرور، API، Backend با Django، پایگاه داده SQLite و آپلود واقعی فایل در این فاز پیاده‌سازی نشده‌اند. اطلاعات محلی در مرورگر همان دستگاه ذخیره می‌شوند و بین کاربران/دستگاه‌ها همگام نیستند.
