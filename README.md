# اپ سازمانی مدیریت شرکت

این ریپو فقط ویترین معرفی یک پروژه است؛ کد اصلی خصوصی و متعلق به شرکت است و اینجا منتشر نشده.

## این پروژه چیست؟

یک اپ سازمانی برای مدیریت یک شرکت درمانی است که دو برند را با یک پنل داخلی یکپارچه مدیریت می‌کند. این پنل مسیر کامل کار را از اولین پیام مشتری تا پایان خدمت کنار هم نگه می‌دارد تا هیچ پرونده‌ای بین تیم فروش، مالی و بخش تخصصی گم نشود.

من، [تورج محسنی](https://torajmohseni.ir)، مدیر تکنولوژی این پروژه‌ام و طراحی، توسعه و نگهداری پنل با من است.

## پنل چه کار می‌کند؟

- **مدیریت سرنخ و فروش:** ثبت و پخش سرنخ‌ها بین کارشناسان، پیگیری پرونده و گفت‌وگو با مشتری از داخل همان پرونده
- **مسیر مشتری:** از مشاوره و رزرو تا انجام خدمت و پیگیری‌های بعد از آن، با وضعیت روشن در هر مرحله
- **مالی با تأیید پرداخت:** تأیید نهایی فقط بعد از بررسی و تأیید پرداخت‌ها در بخش مالی انجام می‌شود
- **بات تلگرام مشتریان:** پیام‌های تلگرام به‌صورت خودکار به پروندهٔ مشتری وصل می‌شوند و کارشناس از داخل پنل جواب می‌دهد
- **دسترسی امن برای ایجنت‌ها:** یک اتصال فقط‌خواندنی (MCP) برای خواندن سوابق، با توکن جداگانه برای هر کاربر و امکان لغو فوری؛ پیش‌فرض خاموش است
- **انتشار نسخه‌ای:** هر تغییر با تست و شمارهٔ نسخهٔ مشخص منتشر می‌شود و گزارش کامل قبل از تأیید ارائه می‌شود

## تکنولوژی

TypeScript و Next.js، پایگاه دادهٔ PostgreSQL و استقرار با Docker. رابط کاربری کاملاً فارسی و راست‌چین است.

## چرا کد اینجا نیست؟

این پنل سیستم داخلی یک شرکت است و با اطلاعات مشتریان کار می‌کند؛ به همین دلیل کد و داده‌هایش خصوصی می‌مانند. این صفحه فقط برای معرفی خود پروژه و نقش من در آن است.

بقیهٔ پروژه‌هایم را در [torajmohseni.ir](https://torajmohseni.ir) ببینید.

---

## English summary

An enterprise management app for a medical company, running two brands on one internal panel that covers the full customer journey: lead and sales management, case tracking, finance approval only after payment verification, a customer Telegram bot wired into each case, a read-only records MCP for agents (off by default, per-user revocable tokens), and versioned, test-gated releases. I am the project's technical manager. The code is private company software handling customer data, so this repository is a showcase only — no source code is published here. More of my work: [torajmohseni.ir](https://torajmohseni.ir).
