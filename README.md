<div dir="rtl" align="center">

# تعريب Don't FOOL ME, Beauties! — لا تخدعني، أيتها الحسناوات

تعريب عربي لِـ Don't FOOL ME, Beauties! (نسخة Steam): نصوص اللعبة بالعربية، مع خط عربي يصل الحروف.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Dont-Fool-Me-Beauties-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0**](https://github.com/yumorgan34-netizen/Dont-Fool-Me-Beauties-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Dont-Fool-Me-Beauties-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Dont-Fool-Me-Beauties-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

قصة رومانسية في فندق غريب: تُطرد في عزّ الشتاء، فتجد عملًا عند مدير بارد القلب وحفيدته، وزملاء لكل منهم قصته. التعريب يغطّي **6,843 نصًا** (منها 6,773 نصًا قابلًا للترجمة): الحوار والقصة والقوائم والأسماء والرسائل، بخط عربي يصل الحروف.

| | |
|---|---|
| **اللعبة** | Don't FOOL ME, Beauties! |
| **المعرّف على Steam** | [3516180](https://store.steampowered.com/app/3516180) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.0 — 2026-12-24 |
| **حجم الحزمة** | 1.8 م.ب |
| **صيغة التوزيع** | حزمة ZIP — ملفات ترجمة فقط |

## ما الذي يشمله

- الحوار والقصة والنصوص التي تظهر أثناء اللعب.
- القوائم والأسماء والرسائل.
- خط عربي يصل الحروف ببعضها.

## قبل التثبيت

- نسخة أصلية من **Don't FOOL ME, Beauties!** على Steam (رقم اللعبة 3516180) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- **Python 3.10 أو أحدث** لتشغيل أداة التثبيت (من python.org). لا تحتاج اتصالًا بالإنترنت.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة في مجلد فارغ.
3. انقر نقرًا مزدوجًا على `TML_Launcher.pyw`.
4. اختر مجلد اللعبة (المجلد الذي فيه `DFMB.exe`)، ثم اضغط **تثبيت التعريب**.
5. افتح اللعبة.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
python apply_patch.py "مسار مجلد اللعبة"
```

الأداة تتحقق من الملفات، تأخذ نسخة احتياطية من الملفات الأصلية، ثم تثبّت التعريب. لا تُلمس ملفات الحفظ.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل الأداة نفسها واضغط **إزالة التعريب**، أو نفّذ:

```bat
python remove_patch.py "مسار مجلد اللعبة"
```

3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخ الاحتياطية داخل مجلد اللعبة تُستخدم للاستعادة عند الإزالة. ملفات الحفظ خارج نطاق التعريب تمامًا.

## التحقق من الحزمة

```bat
certutil -hashfile Dont_Fool_Me_Beauties_Arabic_v1.0.zip SHA256
```

البصمة الصحيحة موجودة في `SHA256SUMS.txt`. وللتحقق من ملفات الحزمة بعد فك الضغط:

```bat
python verify_patch.py
```

## تحذير برامج الحماية

الأداة لا تتصل بالإنترنت، ولا تحتاج صلاحيات مدير، ولا تكتب في سجل النظام. بعض برامج الحماية تنبّه على سكربتات Python غير الموقّعة. لا تعطّل الحماية: استثنِ مجلد الحزمة أو افحص الملف في VirusTotal أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- التعريب يستبدل النصوص الأصلية بالعربية داخل ملفات اللعبة.
- الصور والنصوص المطبوعة فيها تبقى كما هي.
- بعض النصوص الطويلة قد تُقص في الصناديق الضيقة.
- إن ظهرت مربعات مكان الحروف، أرسل صورة الشاشة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.0 — 2026-12-24

- الإصدار الأول: نصوص اللعبة بالعربية (6,843 نصًا، منها 6,773 قابلًا للترجمة) مع خط عربي يصل الحروف.

## الاعتمادات والحقوق

- **اللعبة:** Don't FOOL ME, Beauties! — تطوير ونشر Storytaco.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Don't FOOL ME, Beauties! (Steam): dialogue, story, menus, names and messages in Arabic, with an Arabic font that connects the letters.

Install: close the game, unzip the pack, double-click `TML_Launcher.pyw`, pick the game folder and press **تثبيت التعريب** (install). Requires Python 3.10 or newer. Remove with the same tool; verifying game files in Steam also works. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Dont-Fool-Me-Beauties-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
