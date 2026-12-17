# GitHub upload guide (Persian)

این پوشه برای آپلود در یک مخزن GitHub آماده شده است. چهار پروژه در چهار پوشهٔ مستقل قرار دارند.

## روش پیشنهادی: یک مخزن برای هر چهار پروژه

1. در GitHub وارد حساب خود شوید و از صفحهٔ https://github.com/new یک مخزن جدید بسازید.
2. نام مخزن را `computational-physics-projects` بگذارید.
3. توضیح مخزن: `Undergraduate computational physics coursework: Ising, percolation, DLA, and deposition simulations.`
4. مخزن را `Public` انتخاب کنید، فقط در صورتی که با انتشار عمومی کدها و فایل‌ها موافق هستید.
5. هنگام ساخت مخزن، گزینهٔ افزودن README، `.gitignore` و License را فعال نکنید؛ این بسته خودش README و `.gitignore` دارد. License را فعلاً انتخاب نکنید مگر اینکه آگاهانه بخواهید برای دیگران مجوز استفاده تعیین کنید.
6. مخزن را بسازید. سپس در صفحهٔ مخزن، گزینهٔ `Add file` و بعد `Upload files` را بزنید.
7. محتویات همین پوشه را (فایل `README.md` و چهار پوشهٔ پروژه) در صفحهٔ آپلود بکشید و رها کنید. خود فایل ZIP را به‌تنهایی آپلود نکنید.
8. در بخش پیام commit بنویسید: `Add computational physics coursework projects` و `Commit changes` را بزنید.
9. پس از آپلود، صفحهٔ اصلی مخزن را بازبینی کنید و روی هر چهار README کلیک کنید تا مطمئن شوید تصاویر و مسیرها درست نمایش داده می‌شوند.

## روش ترمینال لینوکس (پیشنهادی برای استفادهٔ مداوم)

پس از ساخت مخزن خالی در GitHub، در ترمینال وارد همین پوشه شوید:

```bash
cd computational-physics-projects
git init
git add .
git commit -m "Add computational physics coursework projects"
git branch -M main
git remote add origin https://github.com/USERNAME/computational-physics-projects.git
git push -u origin main
```

به‌جای `USERNAME` نام کاربری GitHub خودتان را قرار دهید. اگر Git نام و ایمیل شما را خواست، آن را با دستورهای `git config --global user.name` و `git config --global user.email` تنظیم کنید. برای احراز هویت از روش رسمی GitHub (مرورگر، Git Credential Manager یا SSH) استفاده کنید؛ رمز حساب خود را داخل فایل‌ها یا دستورهای commit قرار ندهید.

## نکات پیش از Public کردن

- شماره دانشجویی از نسخهٔ آماده‌شدهٔ Notebookها حذف شده است تا اطلاعات شخصی عمومی نشود.
- کد و پارامترهای شبیه‌سازی را بررسی کنید و مطمئن شوید انتشار همهٔ فایل‌ها مجاز است.
- این پروژه‌ها به‌عنوان coursework معرفی شده‌اند؛ در CV نیز همین‌طور بنویسید.
- اگر بعداً License می‌افزایید، ابتدا نوع مجوز را آگاهانه انتخاب کنید.
- فایل‌های Notebook را از داخل GitHub هم می‌توان مشاهده کرد؛ برای اجرای آن‌ها محیط Python و وابستگی‌های درج‌شده در `requirements.txt` لازم است.
