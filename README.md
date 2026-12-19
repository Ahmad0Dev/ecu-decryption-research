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

## خلاصة بحثي

طوّرتُ في إطار بحث شخصي مستقل محركًا لفك تشفير ملفات معايرة وحدات التحكم بالمحرك (ECU). اختبرتُ عدة ملفات من كل شركة من الشركات الخمس التي شملها البحث، وهي **Haltech وMaxxECU وMoTeC وLink ECU وFuelTech**.

**نجح المحرك في فك تشفير كل ملف اختبرتُه، دون استثناء.**

وبناءً على تجربتي في تطوير المحرك واختباره، أقدّر أنه قادر على فك تشفير أي ملف معايرة من الشركات الخمس المذكورة دون استثناء. هذا استنتاجي الشخصي بشأن نطاق قدرة المحرك، ولم يخضع هذا التعميم لتحقق مستقل.

<a name="results-ar"></a>

## الأنظمة التي فككتُ تشفير ملفاتها

| الشركة | عائلة وحدات التحكم أو برنامج المعايرة |
|---:|---:|
| **Haltech** | NSP |
| **Haltech** | ESP |
| **MaxxECU** | MaxxECU |
| **MoTeC** | Gold Box |
| **MoTeC** | M1 / M1 Tune |
| **Link ECU** | G4X |
| **FuelTech** | FuelTech |

## سلامة بيانات المعايرة في ملفات MoTeC M1

كانت **MoTeC M1** أكثر عائلات وحدات التحكم تعقيدًا في بحثي. اختبرتُ ملفات مجانية ومدفوعة من MoTeC، وملفات شاركني بها متطوعون من دول مختلفة.

كان سؤالي بعد فك التشفير هو ما إذا كانت قيم الجداول وإعدادات المحرك قد بقيت كما ضبطها المبرمج. فتحتُ الملفات الناتجة في برنامج **M1 Tune** الرسمي، ووجدتُ أن كل قيمة راجعتُها طابقت قيمتها الأصلية. هذا التطابق يخصّ بيانات المعايرة التي قارنتُها، وقد يختلف الملفان على مستوى البايتات.

## توثيق البحث وخصوصية الملفات

أوثّق هنا نتائج اختباراتي الشخصية. لم يخضع هذا البحث لتحكيم علمي. وأحافظ على خصوصية المشاركين بإبقاء ملفاتهم خارج هذا المنشور، كما لا أنشر الشيفرة المصدرية أو المفاتيح أو تفاصيل التنفيذ.

أغلقتُ المشروع وأبقيتُ هذه الصفحة سجلًا لنتائجه. لا أستقبل ملفات ولا أقدّم خدمة لفك التشفير.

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

## Research summary

As part of an independent personal research project, I developed a decryption engine for engine control unit (ECU) calibration files. I tested multiple files from each of five manufacturers — **Haltech, MaxxECU, MoTeC, Link ECU and FuelTech**.

**The engine successfully decrypted every file I tested, without exception.**

Based on my experience developing and testing the engine, I believe it can decrypt any calibration file from these five manufacturers, without exception. This broader conclusion is my own assessment and has not been independently verified.

<a name="results-en"></a>

## Systems whose files I decrypted

| Manufacturer | ECU family or calibration software |
|:---|:---|
| **Haltech** | NSP |
| **Haltech** | ESP |
| **MaxxECU** | MaxxECU |
| **MoTeC** | Gold Box |
| **MoTeC** | M1 / M1 Tune |
| **Link ECU** | G4X |
| **FuelTech** | FuelTech |

## Calibration data integrity in MoTeC M1 files

**MoTeC M1** was the most complex ECU family in my research. I tested free and paid files from MoTeC, along with files contributed by volunteers from several countries.

After decryption, I wanted to know whether the table values and engine settings remained as the tuner had set them. I opened the resulting files in the official **M1 Tune** software and found that every calibration value I checked matched its original value. This comparison concerns the data I reviewed. The files may still differ at the byte level.

## Research record and privacy

This page documents my own test results. The research has not undergone peer review. To protect contributors’ privacy, I keep their files out of this publication. I also keep the source code, keys and implementation details private.

I have closed the project and kept this page as a record of its findings. I do not accept files or offer decryption services.

## Research collaboration and contact

I welcome research collaborations with ECU manufacturers and other companies interested in protecting calibration files and preserving the integrity of their data.

To discuss a potential collaboration, please contact me through [my personal website](https://ahmad0dev.github.io/).

**Ahmed Al-Khaldi** · [Back to the English section](#english)

</div>
