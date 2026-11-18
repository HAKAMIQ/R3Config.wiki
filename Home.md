# R3Config

**مساعد إعدادات وباتشات RPCS3 لنظام Windows — مجاني ومفتوح المصدر.**

R3Config is a free, open-source Windows companion for RPCS3: per-game settings recommendations, Game / Canary / Artemis patches, compatibility checks, and a backup before every change.

> ⚠️ **R3Config ليس تابعاً لمشروع RPCS3**، ولا يتضمّن المحاكي ولا برامج تشغيل PlayStation ولا الألعاب.
> R3Config is not affiliated with the RPCS3 project and does not include RPCS3, PlayStation firmware, or games.

---

## التحميل · Download

نزّل آخر إصدار من صفحة [Releases](https://github.com/HAKAMIQ/R3Config/releases/latest)، وفك ضغط ملف ZIP في أي مكان، ثم شغّل `R3Config.exe`. **لا يحتاج تثبيتاً.**

Download the latest release, extract the portable ZIP anywhere, and run `R3Config.exe`. No installation is needed.

### تحقّق من الملف قبل تشغيله · Verify before running

الحزمة **غير موقّعة رقمياً**، فقد يظهر تحذير SmartScreen. لا تتجاوزه قبل التحقق:

1. في صفحة الإصدار ستجد بصمة **SHA-256** في ملاحظات الإصدار، وفي ملف مرفق باسم ملف ZIP نفسه مضافاً إليه `.sha256`<br>(مثال: `R3Config-0.1.1-win-x64-portable.zip.sha256`).
2. احسب بصمة الملف الذي نزّلته في PowerShell:

```powershell
Get-FileHash .\R3Config-0.1.1-win-x64-portable.zip -Algorithm SHA256
```

3. طابق الناتج مع البصمة المنشورة. إذا تطابقا، اختر **More info** ثم **Run anyway**.

The package is not code-signed. If SmartScreen appears, verify the ZIP against its published SHA-256 first, then choose **More info** and **Run anyway**.

---

## المتطلبات · Requirements

- **Windows 10 أو 11 (x64)**
- **نسخة RPCS3 مثبتة على الجهاز** · a local RPCS3 installation

الحزمة **مستقلة (self-contained)** وتتضمّن بيئة تشغيل .NET، فلا حاجة لتثبيت .NET بشكل منفصل.

---

## البدء السريع · Quick start

1. اضغط **«استعراض» / Browse** وحدّد مجلد RPCS3.
2. اضغط **«تحليل بيانات RPCS3» / Analyze RPCS3 data**.
3. اختر اللعبة، وراجع التوصيات، وطبّق ما تريد من إعدادات أو باتشات.
4. شغّل اللعبة من RPCS3 — **لا يمكن استخدام R3Config أثناء تشغيل المحاكي**.
5. أغلق RPCS3، ثم ارجع واضغط **«تحليل بيانات RPCS3»** مرة أخرى.

**لماذا الخطوة الخامسة مهمة؟** إعادة التحليل تقرأ ما سجّله RPCS3 أثناء التشغيل — مثل **بصمة PPU** للعبة وأي **تعطل جديد** في السجل — حتى تُطابَق الباتشات بالبصمة الصحيحة وتظهر التشخيصات المحدّثة. تخطّي هذه الخطوة يعني أن R3Config يعمل على بيانات قديمة.

---

## الأمان · Safety

ثلاث ضمانات أساسية:

| الضمان | التفصيل |
| --- | --- |
| **ملفات الألعاب لا تُمسّ** | لا يُعدَّل أي ملف لعبة، ولا ملف `patch.yml` الرسمي. |
| **مطابقة هوية صارمة** | الباتش لا يُطبَّق إلا بعد اختيارك له **و** تطابق الـ serial والإصدار وبصمة الملف التنفيذي. |
| **نسخة احتياطية قبل كل كتابة** | كل ملف موجود يُنسخ احتياطياً قبل أي تعديل، ويمكن استرجاعه. |

**التوصيات اقتراحات لا أوامر.** R3Config يعرض التوصية وأنت تقرر. وهو غير مربوط بعتاد مطوّره ولا بإعداداته.

---

## الباتشات · Patches

يدير R3Config ثلاثة أنواع:

- **Game** — باتشات الألعاب المعتادة.
- **Canary** — باتشات تجريبية/مبكرة؛ التفاصيل في [`CANARY.md`](https://github.com/HAKAMIQ/R3Config/blob/main/CANARY.md).
- **Artemis** — أكواد من مكتبة Artemis / NetCheat.

اكتشاف أكواد Artemis **مغلق افتراضياً (fail-closed)**: لا يظهر الكود إلا بتطابق **الـ Serial وإصدار التطبيق** تماماً، ثم يتطلب التحويل كوداً ثابتاً موثّقاً (أو كود خيارات اخترت قيمه بنفسك)، و**مفتاح تشغيل PPU دقيقاً**، ودليل نطاق عناوين `PT_LOAD` من RPCS3. أي هوية ناقصة أو ملتبسة **لا تُرقّى** إلى قائمة الأكواد المتوافقة.

تفاصيل مصادر المكتبة وبصماتها في [`NCL.md`](https://github.com/HAKAMIQ/R3Config/blob/main/NCL.md) و[`CHEATS.md`](https://github.com/HAKAMIQ/R3Config/blob/main/CHEATS.md).

---

## للمطوّرين · Build

```powershell
.\Script\RelTest.cmd -Configuration Release
.\Script\PortPub.cmd -Rpcs3Path "C:\path\to\rpcs3"
```

التفاصيل الكاملة في [`docs/Build.md`](https://github.com/HAKAMIQ/R3Config/blob/main/docs/Build.md).

---

## روابط · Links

- [آخر إصدار · Latest release](https://github.com/HAKAMIQ/R3Config/releases/latest)
- [ملاحظات الإصدار · Release notes](https://github.com/HAKAMIQ/R3Config/blob/main/RN.md)
- [سجل التغييرات · Changelog](https://github.com/HAKAMIQ/R3Config/blob/main/Changes.md)
- [الإبلاغ عن مشكلة · Report an issue](https://github.com/HAKAMIQ/R3Config/issues)
- [إشعارات الطرف الثالث · Third-party notices](https://github.com/HAKAMIQ/R3Config/blob/main/THIRD-PARTY-NOTICES.md)

---

## الترخيص · License

Copyright © 2026 HAKAMIQ — مرخّص بموجب **GNU GPL v3** أو أي إصدار لاحق.
المواد المضمّنة من أطراف ثالثة تحتفظ بتراخيصها الخاصة؛ انظر `THIRD-PARTY-NOTICES.md`.