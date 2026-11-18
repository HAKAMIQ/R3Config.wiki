<div dir="rtl">

# الإعدادات والأدوات

[English](EN-Settings) · السابق: [البدء السريع](AR-Quick-Start) · التالي: [حل المشكلات](AR-Troubleshooting)

نظرة سريعة على كل تبويب ووش فايدته.

## الشريط العلوي

- **الأدوات المتقدمة**: النسخ الاحتياطية، والتشخيص، والتحديثات، ومحرر الباتشات.
- **EN / AR**: لتغيير اللغة.
- المفتاح اللي جنبه: للوضع الفاتح أو الداكن.

## إعدادات اللعبة

الإعدادات الموصى بها للعبتك. حدّد اللي تبيه واضغط **تطبيق الإعدادات**.

![إعدادات اللعبة](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-02-game-settings.png)

- السطر اللي فوق يقولك من وين RPCS3 ياخذ إعدادات هذي اللعبة حالياً.
- ملاحظات ويكي RPCS3 تحت القائمة، و**عرض التفاصيل والأصل الإنجليزي** يعرض لك النص كامل.
- **استعادة الافتراضي** يشيل إعدادات الويكي اللي أضافها R3Config لهذي اللعبة.

## الباتشات

باتشات RPCS3 الرسمية للعبتك. حدّد واضغط **تفعيل**.

![الباتشات](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-03b-patches-selected.png)

- **تعطيل** يطفي الباتش مرة ثانية.
- **تحديث الباتشات الرسمية** يفتح RPCS3 عشان تحدّث قائمة باتشاته.

## باتشات Canary

باتشات تجريبية من المجتمع، وما تشتغل إلا إذا طابقت نسختك من اللعبة بالضبط.

![باتشات Canary](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-04-canary.png)

يطلع لك **بصمة مفقودة**؟ اضغط **تشغيل اللعبة والتحقق**: R3Config يشغّل اللعبة، وينتظر دقيقة، ويسكّر RPCS3، ويحفظ بصمة لعبتك. بعدها تقدر تفعّل الباتشات.

## شفرات أرتميس

شفرات (cheats) للعبتك.

![شفرات أرتميس](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-05-artemis.png)

- بعض الشفرات مكتوب معها إنها تحتاج شفرة ثانية، يعني لازم تفعّل الثانية معها.
- **خيارات الشفرات** فيها **تحديد الكل** و**إلغاء التحديد** و**شفرات NCL**.

## بيئة التشغيل والتوافق

معلومات آخر جلسة لعب في RPCS3: الإصدار، وكرت الشاشة، والنظام، وأي مشكلة في السجل.

![بيئة التشغيل والتوافق](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-06-runtime.png)

RPCS3 يحفظ سجل آخر جلسة بس، فشيّك هنا على طول بعد ما تلعب.

## الأدوات المتقدمة

### محرر H-Canary

تسوي فيه باتشاتك الخاصة. اضغط **إنشاء باتش جديد** وامشِ مع الخطوات.

![محرر H-Canary](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-07-adv-hcanary.png)

### الاسترداد

كل نسخك الاحتياطية. تقدر تسترجع نسخة، أو تحذف وحدة، أو تحذف القديمة (ويبقى أحدث 10).

![الاسترداد](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-08-adv-recovery.png)

### التشخيص

المسارات وسجل الجلسة. **نسخ السجل** ينسخه لك عشان تلصقه إذا طلبت مساعدة.

![التشخيص](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-09-adv-diagnostics.png)

### تحديث التوصيات

يحدّث التوصيات من مصادر RPCS3 الرسمية. يكون شغّال من البداية ويفحص مرة باليوم. إذا ما تبيه شيل علامة الصح، وتقدر تضغط **فحص الآن** متى ما بغيت.

![تحديث التوصيات](https://raw.githubusercontent.com/wiki/HAKAMIQ/R3Config/img-ar-10-adv-data-updates.png)

ينزّل بيانات RPCS3 العامة بس، وما يرسل قائمة ألعابك، ولا يغيّر إعداداتك من نفسه.

<details>
<summary>للفضوليين: وش الملفات اللي يلمسها R3Config؟</summary>

المسارات داخل مجلد RPCS3.

| الملف | وش يصير فيه |
| --- | --- |
| `patches\patch.yml` | قراءة بس، ما يتغير أبداً |
| `config\patch_config.yml` | هنا تتفعّل الباتشات وتتعطّل |
| `config\custom_configs\config_<SERIAL>.yml` | إعدادات اللعبة الخاصة |
| `patches\imported_patch.yml` | باتشات Canary وH-Canary |
| `patches\<TITLE_ID>_patch.yml` | شفرات أرتميس للعبة وحدة |
| `config\R3Bkp\` | النسخ الاحتياطية |

ملفات اللعبة نفسها ما تنلمس أبداً.

</details>

---

التالي: **[حل المشكلات ←](AR-Troubleshooting)**

</div>
