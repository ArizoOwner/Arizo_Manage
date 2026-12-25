<div align="center" dir="rtl">

<a href="https://github.com/ArizoOwner/Arizo_Manage/releases/latest"><img src="docs/assets/readme/hero-fa.webp" width="100%" alt="آریزو منیجر"></a>

<a href="https://arizoteam.ir"><img src="docs/assets/arizo-team.svg" height="76" alt="پروژه‌ای از آریزو تیم"></a>

[![Latest release](https://img.shields.io/github/v/release/ArizoOwner/Arizo_Manage?style=for-the-badge&labelColor=0b1222&color=34d399&label=release)](https://github.com/ArizoOwner/Arizo_Manage/releases/latest)
![platform: Android | iPhone](https://img.shields.io/badge/platform-Android%20%7C%20iPhone-34d399?style=for-the-badge&labelColor=0b1222)
![built with: React 19](https://img.shields.io/badge/built%20with-React%2019-34d399?style=for-the-badge&labelColor=0b1222&logo=react&logoColor=white)
[![license: source-available](https://img.shields.io/badge/license-source--available-34d399?style=for-the-badge&labelColor=0b1222)](LICENSE)

[English](README.md) · **فارسی**

**گاوصندوق مالی شخصی که با هیچ سروری حرف نمی‌زند.**

<a href="https://github.com/ArizoOwner/Arizo_Manage/releases/latest"><img src="docs/assets/readme/button-fa.webp" height="56" alt="دانلود یا باز کردن آریزو منیجر"></a>

</div>

<div dir="rtl">

## معرفی

آریزو منیجر یک گاوصندوق مالی شخصی است که هیچ‌وقت با هیچ سروری حرف نمی‌زند. همهٔ حساب‌ها، تراکنش‌ها، چک‌ها، وام‌ها و فاکتورها روی خود گوشی شما رمزنگاری می‌شوند. نه ثبت‌نامی دارد، نه فضای ابری، نه آمارگیر. از اول برای فارسی ساخته شده (تقویم شمسی، ریال و تومان، راست‌به‌چپ) و کامل به انگلیسی هم کار می‌کند.

یک کد، دو خروجی: **فایل APK امضاشده برای اندروید** و **وب‌اپ آفلاین آیفون** که از Safari به صفحهٔ اصلی اضافه می‌شود.

## نمای برنامه

<div align="center">

| صفحهٔ قفل | داشبورد | دفتر تراکنش | ثبت تراکنش |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/screens/8-lock.png" width="190" alt="صفحهٔ قفل"/> | <img src="docs/assets/screens/3-dashboard.png" width="190" alt="داشبورد"/> | <img src="docs/assets/screens/5-ledger.png" width="190" alt="دفتر تراکنش"/> | <img src="docs/assets/screens/6-entry.png" width="190" alt="ثبت تراکنش با ماشین‌حساب"/> |

| تحلیل مالی | نمودارها | جریان پول | ساخت رمز |
| :---: | :---: | :---: | :---: |
| <img src="docs/assets/screens/analytics-top.png" width="190" alt="خلاصهٔ تحلیل و امتیاز سلامت مالی"/> | <img src="docs/assets/screens/analytics-charts.png" width="190" alt="نمودار جریان نقدی و دسته‌ها"/> | <img src="docs/assets/screens/analytics-flow.png" width="190" alt="نمودار سنکی جریان پول"/> | <img src="docs/assets/screens/1-pin.png" width="190" alt="ساخت رمز"/> |

</div>

## امکانات

<img src="docs/assets/features.svg" alt="امکانات: گاوصندوق رمزنگاری‌شده، موتور پیامک بانکی، چک و وام، تحلیل مالی، فاکتور و چاپ، پشتیبان arizo، تقویم شمسی، بدون شبکه" width="100%"/>

<details>
<summary><b>فهرست امکانات</b></summary>

- **حساب‌ها و دفتر**: کارت بانکی با بررسی لوهن و شبا، انتقال با کارمزد، تراکنش چندبخشی، برچسب، تراکنش تکراری، سطل بازیافت با برگشت، تطبیق موجودی. همهٔ مبالغ عدد صحیح‌اند، هیچ‌جا اعشار شناور نیست.
- **موتور پیامک بانکی** (اندروید): پیامک‌ها و اعلان‌های بانک‌هایی که خودتان انتخاب می‌کنید را می‌خواند، ۳۹ قالب بانکی را می‌شناسد، با لمس عددها قالب تازه یاد می‌گیرد و اختلاف موجودی را نشان می‌دهد. هیچ چیز بدون تأیید شما ثبت نمی‌شود. در آیفون با چسباندن متن یا Shortcuts.
- **چک، وام، بدهی**: وضعیت چک صیادی، جدول اقساط دقیق، طلب و بدهی اشخاص، یادآوری محلی ساعت ۹ صبح.
- **تحلیل مالی**: جریان نقدی، ریز دسته‌ها، نمودار سنکی جریان پول، نقشهٔ حرارتی خرج، ارزش خالص در طول زمان، بودجه با سرعت مصرف، هدف پس‌انداز، امتیاز سلامت مالی، شناسایی اشتراک‌ها و بینش‌های ساده. همه آفلاین در یک worker.
- **فاکتور و چاپ**: فاکتور رسمی فارسی با مالیات بر ارزش افزوده، مبلغ به حروف و QR، کاغذ A4/A5 و چاپگر حرارتی ۵۸/۸۰ میلی‌متری (بلوتوث یا شبکهٔ محلی)، صورتحساب، خروجی Excel و CSV، ورود CSV.
- **پشتیبان**: فایل رمزنگاری‌شدهٔ <code dir="ltr">.arizo</code> که بین اندروید و آیفون جابه‌جا می‌شود، بررسی پیش از بازیابی، جایگزینی یا ادغام هوشمند، نسخه‌های خودکار محلی.

</details>

## شروع

| سکو | روش |
|:---|:---|
| اندروید | فایل APK امضاشده را از [آخرین انتشار](https://github.com/ArizoOwner/Arizo_Manage/releases/latest) دانلود و نصب کنید (اندروید ۱۳ به بالا برای پیامک «اجازهٔ تنظیمات محدود» می‌خواهد). |
| آیفون | [arizoowner.github.io/Arizo_Manage](https://arizoowner.github.io/Arizo_Manage/) را در Safari باز کنید، Share ← Add to Home Screen. بدون App Store و بدون انقضای ۷ روزه. |

راهنمای قدم‌به‌قدم: [docs/distribution_fa.md](docs/distribution_fa.md)

## امنیت

<details>
<summary><b>امنیت در یک نگاه</b></summary>

| لایه | محافظ |
| --- | --- |
| کلیدها | رمز ← Argon2id (۶۴ مگابایت، ۳ دور) ← کلیدی که کلید تصادفی داده‌ها را باز می‌کند. در اندروید کلید داده فقط در حافظهٔ بومی می‌ماند. |
| رکوردها | هر ردیف جدا با AES-256-GCM، گره‌خورده به جدول و شناسه‌اش (جابه‌جا کردن ردیف‌ها شکست می‌خورد). اندروید همه‌چیز را در SQLCipher نگه می‌دارد. |
| دستگاه | `FLAG_SECURE`، اثر انگشت با Keystore/StrongBox، پردهٔ حریم خصوصی، قفل خودکار، تأخیر پس از رمز اشتباه، پاک‌سازی اختیاری، رمز اضطراری (وب و آیفون). |
| شبکه | CSP سخت‌گیر بدون هیچ آدرس بیرونی، دیوار آتش WebView که به هر درخواست بیرونی ۴۰۳ می‌دهد، بدون Firebase و آمارگیر. |
| پیامک | پیامک رمز یک‌بارمصرف و تبلیغاتی پیش از هر ذخیره‌ای دور ریخته می‌شود. متن پیامک هرگز به لاگ، اعلان یا آدرس نمی‌رسد. |
| پشتیبان | فایل <code dir="ltr">.arizo</code>: کلید تصادفی فایل که با عبارت عبور شما (Argon2id) و کلید بازیابی ۲۴ کلمه‌ای اختیاری قفل می‌شود. تغییر حتی یک بیت پیش از نوشتن هر چیزی رد می‌شود. |

مدل تهدید کامل: [docs/security.md](docs/security.md)
</details>

## ساختار

<img src="docs/assets/architecture.svg" alt="معماری: یک کد React، اندروید با Capacitor و افزونه‌های Kotlin، آیفون با وب‌اپ آفلاین، پشتیبان مشترک arizo" width="100%"/>

## توسعه

<div dir="ltr">

```bash
npm install
npm run dev        # Vite dev server
npm test           # 477 unit tests
npm run e2e        # 32 Playwright tests
npm run build      # production build into dist/
npx cap sync android && cd android && ./gradlew assembleRelease
```

</div>

ابزارها: Node 24، JDK 21، Android SDK. جزئیات بیشتر در [docs/architecture.md](docs/architecture.md) و [docs/sms_engine.md](docs/sms_engine.md).

ساخته‌شده با React 19، TypeScript سخت‌گیر و Capacitor 7.

## وضعیت

همهٔ فازهای برنامه‌ریزی‌شده ساخته شده‌اند و تست‌هایشان سبز است. بخش‌های بومی (دریافت پیامک، SQLCipher، اثر انگشت، چاپ) در نسخهٔ debug و release با R8 کامپایل می‌شوند ولی **هنوز روی گوشی، چاپگر یا آیفون واقعی اجرا نشده‌اند**. تا آن زمان این را نسخهٔ پیش‌نمایش بدانید.

## مجوز

**حق نشر © ۲۰۲۶ امیرحسین تیغی (آریزو). همهٔ حقوق محفوظ است.**

این نرم‌افزار **اختصاصی با کد قابل مشاهده** است، نه متن‌باز. می‌توانید کد را بخوانید و یک نسخه را برای استفادهٔ شخصی و غیرتجاری روی دستگاه خودتان اجرا کنید. کپی، تغییر، توزیع دوباره، انتشار نسخهٔ ساخته‌شده، استفادهٔ تجاری، تغییر نام و نشان، و استفاده از کد برای آموزش هوش مصنوعی بدون اجازهٔ کتبی ممنوع است. «آریزو» و «آریزو منیجر» نشان تجاری‌اند. نقض مجوز بر پایهٔ قانون حمایت از حقوق پدیدآورندگان نرم‌افزارهای رایانه‌ای (۱۳۷۹) قابل پیگرد است.

[متن فارسی مجوز](LICENSE.fa.md) · [LICENSE](LICENSE) (متن ملاک) · [NOTICE](NOTICE) · [مجوز اجزای شخص ثالث](THIRD_PARTY_NOTICES.md) · [سیاست امنیتی](SECURITY.md)

</div>

<div align="center" dir="rtl">

<a href="https://arizoteam.ir"><img src="docs/assets/readme/footer.webp" width="100%" alt="Arizo Team"></a>

<sub>© ۲۰۲۶ امیرحسین تیغی (آریزو). همهٔ حقوق محفوظ است.</sub>

</div>
