<div dir="rtl">

# التثبيت

[English](EN-Installation) · التالي: [البدء السريع](AR-Quick-Start)

**تحتاج:** Windows 10 أو 11 (64-bit)، وRPCS3 موجود عندك على الجهاز. ما تحتاج تثبّت أي شيء ثاني؛ .NET موجود داخل البرنامج.

## 1. نزّل البرنامج

ادخل على [آخر إصدار](https://github.com/HAKAMIQ/R3Config/releases/latest) ونزّل ملف ZIP، مثل `R3Config-1.0.0-win-x64-portable.zip`.

## 2. تأكد من الملف (يُفضّل)

بنفس صفحة الإصدار تلقى كود SHA-256 خاص بالملف. افتح PowerShell في مجلد التنزيلات واكتب:

</div>

```powershell
Get-FileHash .\R3Config-1.0.0-win-x64-portable.zip -Algorithm SHA256
```

<div dir="rtl">

إذا طلع الناتج نفس الكود اللي في صفحة الإصدار فالملف سليم. وإذا اختلف، احذف الملف ونزّله من جديد.

## 3. فك الضغط وشغّل

فك ضغط الملف في أي مكان، واضغط مرتين على `R3Config.exe`، وبتفتح لك هذي النافذة:

![R3Config أول تشغيل](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-01-first-run.png)

لو طلعت لك شاشة زرقاء من Windows مكتوب فيها "Windows protected your PC"، فهذا طبيعي لأن البرنامج غير موقّع رقمياً. إذا كان الكود في الخطوة 2 مطابق، اضغط **More info** ثم **Run anyway**.

وبس، لا فيه مثبّت ولا إعدادات تثبيت.

<details>
<summary>وين يحفظ R3Config ملفاته؟ وكيف أحذفه؟</summary>

- تفضيلات البرنامج: `%LOCALAPPDATA%\R3Config`
- النسخ الاحتياطية لملفات RPCS3: `<مجلد RPCS3>\config\R3Bkp`

للحذف: احذف مجلد R3Config، وتقدر تحذف `%LOCALAPPDATA%\R3Config` بعد. النسخ الاحتياطية تبقى لين تحذفها أنت.

</details>

---

التالي: **[البدء السريع ←](AR-Quick-Start)**

</div>
