# R3Config

<div dir="rtl">

**مساعد إعدادات وباتشات RPCS3 لنظام Windows — مجاني ومفتوح المصدر.**

</div>

R3Config is a free, open-source Windows companion for RPCS3: per-game settings recommendations, Game / Canary / Artemis patches, compatibility checks, and a backup before every change.

> ⚠️ **R3Config is not affiliated with the RPCS3 project** and does not include RPCS3, PlayStation firmware, or games.
>
> ⚠️ **R3Config ليس تابعاً لمشروع RPCS3** ولا يتضمّن المحاكي ولا برامج تشغيل PlayStation ولا الألعاب.

---

## التحميل · Download

Download the latest release from [Releases](https://github.com/HAKAMIQ/R3Config/releases/latest), extract the portable ZIP anywhere, and run `R3Config.exe`. No installation is needed.

<div dir="rtl">

نزّل آخر إصدار من صفحة [Releases](https://github.com/HAKAMIQ/R3Config/releases/latest)، وفك ضغط ملف ZIP في أي مكان، ثم شغّل `R3Config.exe`. **لا يحتاج تثبيتاً.**

</div>

### تحقّق من الملف قبل تشغيله · Verify before running

The package is not code-signed, so SmartScreen may warn you. Verify the ZIP against its published SHA-256 first, then choose **More info** and **Run anyway**.

<div dir="rtl">

الحزمة **غير موقّعة رقمياً**، فقد يظهر تحذير SmartScreen. لا تتجاوزه قبل التحقق:

1. بصمة **SHA-256** منشورة في صفحة الإصدار: داخل ملاحظات الإصدار، وفي ملف مرفق يحمل اسم ملف ZIP نفسه مع لاحقة sha256 (مثال: `R3Config-0.1.1-win-x64-portable.zip.sha256`).
2. احسب بصمة الملف الذي نزّلته في PowerShell:

</div>

```powershell
Get-FileHash .\R3Config-0.1.1-win-x64-portable.zip -Algorithm SHA256
```

<div dir="rtl">

3. طابق الناتج مع البصمة المنشورة. إذا تطابقا، اختر **More info** ثم **Run anyway**.

</div>

---

## المتطلبات · Requirements

- **Windows 10 or 11 (x64)**
- A local **RPCS3** installation
- The package is **self-contained** and includes the .NET runtime — no separate .NET install needed.

<div dir="rtl">

- **Windows 10 أو 11 (x64)**
- نسخة **RPCS3** مثبتة على الجهاز
- الحزمة **مستقلة (self-contained)** وتتضمّن بيئة تشغيل .NET، فلا حاجة لتثبيت .NET بشكل منفصل.

</div>

---

## البدء السريع · Quick start

<div dir="rtl">

1. اضغط **«استعراض» / Browse** وحدّد مجلد RPCS3.
2. اضغط **«تحليل بيانات RPCS3» / Analyze RPCS3 data**.
3. اختر اللعبة، وراجع التوصيات، وطبّق ما تريد من إعدادات أو باتشات.
4. شغّل اللعبة من RPCS3 — **لا يمكن استخدام R3Config أثناء تشغيل المحاكي**.
5. أغلق RPCS3، ثم ارجع واضغط **«تحليل بيانات RPCS3»** مرة أخرى.

**ليش الخطوة الخامسة مهمة؟** إعادة التحليل تقرأ ما سجّله RPCS3 أثناء التشغيل — مثل **بصمة PPU** للعبة وأي **تعطل جديد** في السجل — حتى تُطابَق الباتشات بالبصمة وتظهر التشخيصات المحدّثة. تخطّي هذه الخطوة يعني أن R3Config يشتغل على بيانات قديمة.

</div>

1. Click **Browse** and select your RPCS3 folder.
2. Click **Analyze RPCS3 data**.
3. Pick a game, review the recommendations, and apply the settings or patches you want.
4. Launch the game from RPCS3 — R3Config cannot be used while RPCS3 is running.
5. Close RPCS3, then go back and click **Analyze RPCS3 data** again.

Step 5 matters: the re-analysis reads what RPCS3 recorded during the run — the game's PPU hash and any new crash in its log — so hash-matched patches and diagnostics stay up to date.

---

## الأمان · Safety

<div dir="rtl">

| الضمان | التفصيل |
| --- | --- |
| **ملفات الألعاب لا تُمسّ** | لا يُعدَّل أي ملف لعبة، ولا ملف `patch.yml` الرسمي. |
| **مطابقة هوية صارمة** | الباتش لا يُطبَّق إلا بعد اختيارك له **و** تطابق الـ serial والإصدار وبصمة الملف التنفيذي. |
| **نسخة احتياطية قبل كل كتابة** | كل ملف موجود يُنسخ احتياطياً قبل أي تعديل، ويمكن استرجاعه. |

**التوصيات اقتراحات لا أوامر.** R3Config يعرض التوصية وأنت تقرر.

</div>

- Game files and the official `patch.yml` are never modified.
- Patches are applied only after you select them **and** the serial, version, and executable hash match.
- Existing files are backed up before every write and can be restored.

---

## الباتشات · Patches

<div dir="rtl">

يدير R3Config ثلاثة أنواع:

- **Game** — باتشات الألعاب المعتادة.
- **Canary** — باتشات تجريبية/مبكرة؛ التفاصيل في [`CANARY.md`](https://github.com/HAKAMIQ/R3Config/blob/main/CANARY.md).
- **Artemis** — أكواد من مكتبة Artemis / NetCheat؛ التفاصيل في [`CHEATS.md`](https://github.com/HAKAMIQ/R3Config/blob/main/CHEATS.md) و[`NCL.md`](https://github.com/HAKAMIQ/R3Config/blob/main/NCL.md).

اكتشاف أكواد Artemis **مغلق افتراضياً (fail-closed)**: لا يظهر الكود إلا بتطابق **الـ Serial وإصدار التطبيق** تماماً، ثم يتطلب التحويل كوداً ثابتاً موثّقاً، و**مفتاح تشغيل PPU دقيقاً**، ودليل نطاق عناوين `PT_LOAD` من RPCS3. أي هوية ناقصة أو ملتبسة **لا تُرقّى** إلى قائمة الأكواد المتوافقة.

</div>

---

## للمطوّرين · Build

```powershell
.\Script\RelTest.cmd -Configuration Release
.\Script\PortPub.cmd -Rpcs3Path "C:\path\to\rpcs3"
```

Full details: [`docs/Build.md`](https://github.com/HAKAMIQ/R3Config/blob/main/docs/Build.md).

---

## روابط · Links

- [Latest release · آخر إصدار](https://github.com/HAKAMIQ/R3Config/releases/latest)
- [Release notes · ملاحظات الإصدار](https://github.com/HAKAMIQ/R3Config/blob/main/RN.md)
- [Changelog · سجل التغييرات](https://github.com/HAKAMIQ/R3Config/blob/main/Changes.md)
- [Report an issue · الإبلاغ عن مشكلة](https://github.com/HAKAMIQ/R3Config/issues)
- [Third-party notices · إشعارات الطرف الثالث](https://github.com/HAKAMIQ/R3Config/blob/main/THIRD-PARTY-NOTICES.md)

---

## الترخيص · License

Copyright © 2026 HAKAMIQ — licensed under the **GNU GPL v3** or later.
Bundled third-party materials keep their own licenses; see `THIRD-PARTY-NOTICES.md`.