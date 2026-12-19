<div dir="rtl" lang="ar">

<a name="arabic"></a>

<h1 align="center">بحثي في فك تشفير ملفات معايرة وحدات التحكم بالمحرك</h1>

<p align="center">
  <strong>أحمد الخالدي</strong><br>
  بحث شخصي مستقل في إلكترونيات السيارات<br>
  ١٩ ديسمبر ٢٠٢٦
</p>

<p align="center">
  <a href="#results-ar">الأنظمة والنتائج</a> · <a href="#english" lang="en" dir="ltr">Read in English</a>
</p>

## سؤال البحث

هل يمكنني استعادة بيانات المعايرة من ملف مشفّر مع الحفاظ على القيم التي ضبطها المبرمج؟ وهل يستطيع برنامج الشركة المصنّعة قراءة هذه القيم بعد استعادتها؟

درستُ هذين السؤالين في مشروع شخصي شمل ملفات معايرة من خمس شركات مصنّعة لوحدات التحكم بالمحرك (ECU). ركّزتُ على سلامة قيم الجداول وإعدادات المحرك بعد استعادة البيانات.

<a name="results-ar"></a>

## الأنظمة التي فككتُ تشفير ملفاتها

**نجحتُ في فك تشفير عيّنات من ملفات المعايرة لكل نظام وارد في الجدول.** أذكر اسم برنامج المعايرة بجانب عائلة وحدة التحكم حين يكون ذلك مفيدًا لتحديد نطاق التجربة.

| الشركة | النظام أو برنامج المعايرة | النتيجة في اختباراتي |
|---:|---:|---:|
| **Haltech** | NSP | فككتُ تشفير ملفات معايرة NSP واستعدتُ بياناتها. |
| **Haltech** | ESP | فككتُ تشفير ملفات معايرة ESP واستعدتُ بياناتها. |
| **MaxxECU** | MaxxECU | فككتُ تشفير ملفات المعايرة واستعدتُ الإعدادات المحفوظة فيها. |
| **MoTeC** | Gold Box | فككتُ تشفير عيّنات المعايرة الخاصة بعائلة Gold Box. |
| **MoTeC** | M1 / M1 Tune | فككتُ تشفير ملفات M1 وفتحتُ الملفات الناتجة في برنامج M1 Tune الرسمي. |
| **Link ECU** | G4X | فككتُ تشفير ملفات المعايرة الخاصة بعائلة G4X. |
| **FuelTech** | FuelTech | فككتُ تشفير عيّنات من ملفات معايرة FuelTech. |

## ما تعلّمته من تجربة MoTeC M1

كانت عائلة **MoTeC M1** أكثر مراحل البحث تعقيدًا بالنسبة لي. شملت تجاربي ملفات مجانية وأخرى مدفوعة من MoTeC، إلى جانب عيّنات شاركها معي متطوعون من دول مختلفة.

في هذه التجربة فرّقتُ بين نتيجتين. الأولى أن يفتح برنامج **M1 Tune** الرسمي الملف الناتج، والثانية أن تتطابق قيم المعايرة التي راجعتُها مع القيم الأصلية. تحققتُ من الأمرين في العيّنات التي نجحت في اختباراتي.

هذا الفرق مهم لأن فتح الملف وحده لا يثبت سلامة كل قيمة فيه. وعندما أتحدث عن التطابق، أقصد بيانات المعايرة التي قارنتُها، وقد يختلف الملفان عند المقارنة بايتًا ببايت.

## حدود النتائج والنشر

- **نطاق التجربة** يقتصر على الملفات والإصدارات التي اختبرتُها شخصيًا. لا أعمّم النتائج على جميع طرازات الشركات المذكورة أو إصداراتها.
- **مصدر النتائج** هو اختباراتي الشخصية. لم تخضع هذه الخلاصة لتحكيم علمي أو تحقق مستقل.
- **أغلقتُ المشروع** وأبقيتُ هذه الصفحة سجلًا للنتائج. لا أستقبل ملفات ولا أقدّم خدمة لفك التشفير.

لا أنشر الشيفرة المصدرية أو المفاتيح أو تفاصيل التنفيذ أو ملفات المشاركين.

## التعاون البحثي والتواصل

باب التعاون البحثي مفتوح مع الشركات المهتمة بحماية ملفات المعايرة والحفاظ على سلامة بياناتها، بما فيها الشركات المصنّعة لوحدات التحكم بالمحرك.

لمناقشة فرص التعاون، يمكنكم التواصل معي عبر [صفحتي الشخصية](https://ahmad0dev.github.io/).

**أحمد الخالدي** · [العودة إلى أعلى الصفحة](#arabic)

</div>

---

<div dir="ltr" lang="en">

<a name="english"></a>

<h1 align="center">My Research on ECU Calibration File Decryption</h1>

<p align="center">
  <strong>Ahmed Al-Khaldi</strong><br>
  Independent personal research in automotive electronics<br>
  19 December 2026
</p>

<p align="center">
  <a href="#results-en">Systems and findings</a> · <a href="#arabic" lang="ar" dir="rtl">النسخة العربية</a>
</p>

## Research question

Could I recover calibration data from an encrypted file while preserving the values set by the tuner? Could the manufacturer’s software read those values after recovery?

I explored these questions in a personal project covering engine control unit (ECU) calibration files from five manufacturers. I focused on whether individual table values and engine settings remained intact after recovery.

<a name="results-en"></a>

## ECU systems and decryption results

**I successfully decrypted calibration file samples for every system listed below.** Where relevant, I include the calibration software alongside the ECU family to clarify what I tested.

| Manufacturer | System or calibration software | Result of my tests |
|:---|:---|:---|
| **Haltech** | NSP | I decrypted NSP calibration files and recovered their data. |
| **Haltech** | ESP | I decrypted ESP calibration files and recovered their data. |
| **MaxxECU** | MaxxECU | I decrypted calibration files and recovered the settings stored in them. |
| **MoTeC** | Gold Box | I decrypted calibration samples from the Gold Box family. |
| **MoTeC** | M1 / M1 Tune | I decrypted M1 files and opened the resulting files in the official M1 Tune software. |
| **Link ECU** | G4X | I decrypted calibration files from the G4X family. |
| **FuelTech** | FuelTech | I decrypted FuelTech calibration file samples. |

## What I learned from MoTeC M1

**MoTeC M1** was the most challenging part of my research. My tests covered free and paid files from MoTeC, along with samples contributed by volunteers from several countries.

I evaluated two outcomes separately. First, could the official **M1 Tune** software open the resulting file? Second, did the calibration values I reviewed match the originals? I confirmed both outcomes for the samples that passed my tests.

The distinction matters because opening a file alone cannot establish that every value is intact. When I refer to a match, I mean the calibration data I compared. The two files may still differ at the byte level.

## Scope and publication

- **Scope.** My findings apply to the files and versions I personally tested. I cannot generalize them to every model or release from these manufacturers.
- **Evidence.** These are my own observations. This account has not undergone peer review or independent verification.
- **Project status.** I have closed the project and kept this page as a record of my findings. I do not accept files or offer decryption services.

I do not publish source code, keys, implementation details or contributed files.

## Research collaboration and contact

I welcome research collaborations with ECU manufacturers and other companies interested in protecting calibration files and preserving the integrity of their data.

To discuss a potential collaboration, please contact me through [my personal website](https://ahmad0dev.github.io/).

**Ahmed Al-Khaldi** · [Back to the English section](#english)

</div>
