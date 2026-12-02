<div align="center">

# Encrypted ECU File Research

### Reverse Engineering · Encrypted File Analysis · Calibration Data Recovery

**أبحاث تحليل وفك تشفير ملفات وحدات التحكم الإلكترونية واستعادة بيانات المعايرة**

**Independent Technical Research Overview · ملخص بحث تقني مستقل**

[العربية](#arabic) &nbsp;|&nbsp; [English](#english)

</div>

---

| Research information | Details |
|:---|:---|
| **Researcher / الباحث** | **Ahmed Al-Khaldi · أحمد الخالدي** |
| **Field / المجال** | Automotive ECU file formats, reverse engineering, encrypted calibration data |
| **Systems examined / الأنظمة** | **Haltech NSP / ESP · MaxxECU · MoTeC Gold Box · MoTeC M1 Tune** |
| **Publication type / نوع المنشور** | Independent technical research overview; **not peer-reviewed** |
| **Disclosure / الإفصاح** | Architectural and research-level description; **implementation remains proprietary** |
| **Last revised / آخر تحديث** | 2 December 2026 |
| **Research contact / التواصل البحثي** | **[ahmad0dev.github.io](https://ahmad0dev.github.io)** |

> **Publication notice / تنويه:** This repository documents independent technical research. It does **not** offer file-unlocking services, accept customer files, or distribute decryption tools.  
> يوثّق هذا المستودع أبحاثًا تقنية مستقلة، ولا يقدّم خدمات فك ملفات، ولا يستقبل ملفات العملاء أو يوزّع أدوات فك التشفير.

---

<a id="arabic"></a>

# النسخة العربية

## الملخص البحثي

أجريت أبحاثًا في **الهندسة العكسية وفك تشفير ملفات معايرة وحدات ECU**، وطوّرت محركات متخصصة لكل عائلة ملفات لمعالجة المحتوى وإعادة إنتاج ملفات قابلة للاستخدام في برامج الشركات الأصلية. تشمل أبحاثي **Haltech NSP/ESP وMaxxECU وMoTeC Gold Box وMoTeC M1 Tune**.

نجحتُ في تجاوز تشفير ملفات **MoTeC Gold Box** المتوافقة خلال ثوانٍ وبالمنهجية الهندسية العامة نفسها المستخدمة مع Haltech وMaxxECU وبسهولة مماثلة. أما **MoTeC M1** فكان الأكثر تعقيدًا في مرحلة البحث والتطوير؛ لكنني خفضت زمن فك تشفير الملفات المتوافقة من **14 يوم عمل (V1)** إلى **72 ساعة (V2)**، ثم إلى **3–8 ثوانٍ (V3)**.

اختبرتُ محرك M1 على **ملفات مدفوعة ومجانية متاحة من MoTeC**، وكذلك **عينات قدمها متبرعون من أنحاء مختلفة حول العالم**، ونجح المحرك في فك تشفير العينات المتوافقة ضمن زمن الإصدار الثالث. ويمكن للمحرك **إنتاج ملفات تحتفظ بمحتوى المعايرة الأصلي للملف المستهدف وتُفتح وتعمل في برنامج MoTeC M1 Tune الرسمي** وفق اختباراتي الشخصية.

أؤكد، بالنسبة إلى الملفات المتوافقة التي اجتازت اختباراتي، **الحفاظ على 100% من بيانات المعايرة الأصلية**. ويقصد بهذا تطابق **محتوى المعايرة**، وليس بالضرورة التطابق الثنائي لكل بايت في الحاوية المشفرة. لا أنشر في هذا التقرير تفاصيل محركات فك التشفير أو شيفراتها.

**الكلمات المفتاحية:** ECU؛ الهندسة العكسية؛ تشفير ملفات المعايرة؛ سلامة البيانات؛ إعادة بناء الملفات؛ Haltech؛ MaxxECU؛ MoTeC.

## 1. نطاق الدراسة

| المنصة | الملفات | الإنجاز | أساس النتائج |
|:---|:---|:---|:---|
| **Haltech** | NSP / ESP | محركات لتحليل الملفات وإعادة بناء المخرجات المتوافقة | مراجعة ساكنة للشيفرة |
| **MaxxECU** | ملفات المعايرة والإعدادات المحمية | محرك متخصص لمعالجة المحتوى وإعادة تمثيل البيانات | مراجعة ساكنة للشيفرة |
| **MoTeC Gold Box** | ملفات معايرة Gold Box | **تجاوزت التشفير خلال ثوانٍ وبالسهولة والمنهجية العامة نفسيهما المستخدمتين في Haltech وMaxxECU** | اختباراتي الشخصية؛ المحرك خاص |
| **MoTeC M1 Tune** | ملفات المعايرة المشفرة | **V1: 14 يوم عمل → V2: 72 ساعة → V3: 3–8 ثوانٍ**؛ معالجة عينات دولية وإنتاج ملفات تُفتح في **M1 Tune الرسمي** | اختباراتي الشخصية؛ المحرك الأساسي خاص |

**الفرق بين Gold Box وM1:** يستخدم **Gold Box** سير العمل العام نفسه المستخدم مع Haltech وMaxxECU وحقق أزمنة بالثواني. أما **M1** فتطلّب بحثًا أوليًا أكثر تعقيدًا، لكن **المحرك V3 نفسه يستغرق 3–8 ثوانٍ** للعينات المتوافقة؛ ولا ينبغي الخلط بين **زمن تطوير الآلية** وزمن **تشغيلها بعد تطويرها**. قد تحتاج ملفات غير مدعومة إلى بحث إضافي.

لا تعني هذه النتائج توافقًا مع جميع الإصدارات أو تطابق آليات الحماية بين الشركات.

## 2. السؤال البحثي والأهداف

**السؤال المركزي:** كيف يمكن تحليل ملفات معايرة ECU المشفرة، وفهم خصائص الحماية المرتبطة بصيغتها، واستعادة المعلومات وإعادة إنتاج ملف قابل للاستخدام، دون تغيير غير مقصود في بيانات المعايرة؟

تركز الدراسة على خمسة أهداف:

1. تصنيف عائلات ملفات ECU بالاستناد إلى بنيتها، وليس إلى امتداد اسم الملف وحده.
2. توصيف خصائص التشفير أو الحماية ومستواها عندما تسمح الأدلة الفنية بذلك.
3. استعادة بيانات الملفات المتوافقة بواسطة **محرك متخصص لكل عائلة**.
4. إعادة إنشاء ملف ناتج متسق مع البنية التي تتوقعها برامج المعايرة الأصلية.
5. التحقق من سلامة البيانات وفصل حالات النجاح وعدم التوافق والفشل.

## 3. المنهجية والمعمارية العامة

تستخدم المنظومة تصميمًا معياريًا يفصل بين الطبقة المشتركة لإدارة المعالجة والمحركات الخاصة بكل صيغة.

```text
Authorized input file
        |
        v
Input validation and preservation
        |
        v
File-family identification
        |
        v
Structural and protection characterization
        |
        v
Dedicated file-family processing engine
        |
        v
Output reconstruction
        |
        v
Integrity / compatibility checks
        |
        v
Validated output or documented failure
```

**3.1. التحقق من الإدخال:** فحص نوع الملف وحجمه وبنيته الأولية، مع الحفاظ على النسخة الأصلية للمقارنة.

**3.2. تحديد العائلة:** اختيار مسار Haltech أو MaxxECU أو MoTeC الملائم، بناءً على خصائص الملف التي يمكن التعرف عليها.

**3.3. التحليل البنيوي:** دراسة أقسام البيانات والعلاقات الداخلية ومؤشرات الاتساق، دون نشر البصمات الدقيقة أو إجراءات تجاوز الحماية.

**3.4. المعالجة المتخصصة:** استخدام محرك منفصل للتعامل مع الملفات المتوافقة من العائلة المختارة. تظل تفاصيل هذه المحركات ملكية تقنية خاصة.

**3.5. إعادة البناء:** إعداد ملف ناتج وفق متطلبات الصيغة المدروسة، مع مراعاة الحفاظ على بيانات المعايرة.

**3.6. فحوص النتائج:** مراجعة سلامة البنية ومؤشرات التكافؤ وإظهار حالة المعالجة، مع التمييز بين النجاح والملفات غير المدعومة.

> **حد الإفصاح:** يوضح هذا القسم وظائف المنظومة ومراحلها فقط. لا يتضمن شيفرة أو مفاتيح أو خوارزميات أو تفاصيل تسمح باستنساخ آلية فك الحماية.

## 4. النتائج والقدرات البحثية

### 4.1. محركات متخصصة وقابلة للتوسع

طوّرت محركات مخصصة لكل عائلة ملفات، مع توحيد إدارة الإدخال والتصنيف والتحقق وإعادة بناء الناتج. تختلف التفاصيل الداخلية حسب الصيغة، ولا أفترض تطابق تقنيات التشفير بين الشركات.

### 4.2. التعرف على الحماية

تتعرف المنظومة على نوع الملف وبعض خصائص الحماية ومستواها عندما تسمح البيانات الفنية بذلك، ثم توجّه الملفات المتوافقة إلى المحرك المناسب.

### 4.3. MoTeC M1 — مراحل تطوير المحرك

| الإصدار | المدة في اختباراتي | مرحلة التطور |
|:---|---:|:---|
| **V1** | **14 يوم عمل** | أول تنفيذ فعلي |
| **V2** | **72 ساعة** | تحسينات جوهرية |
| **V3** | **3–8 ثوانٍ** | نسخة محسّنة للعينات المتوافقة |

تمثّل هذه النتائج أزمنة اختباراتي وليست ضمانًا لكل ملف لم يخضع للفحص أو لكل إصدار جديد.

### 4.4. الاختبارات العملية والعينات الدولية

نجحت في فك تشفير **عدة ملفات M1 مدفوعة ومجانية متاحة من MoTeC**، إلى جانب **عينات قدّمها متبرعون من أنحاء مختلفة حول العالم**. وحققتُ في الإصدار **V3** مدة **3 إلى 8 ثوانٍ** عند معالجة العينات المتوافقة، ثم فحصت النتائج والبيانات المستعادة بنفسي.

### 4.5. إنتاج ملفات مطابقة في المحتوى وفتحها في M1 Tune الأصلي

لا يكتفي المحرك باستخراج البيانات؛ بل يمكنه **إعادة إنتاج ملف يحافظ على محتوى المعايرة الأصلي للملف المستهدف**. وتحققتُ بنفسي من إمكانية **فتح الملفات الناتجة وتشغيلها داخل برنامج MoTeC M1 Tune الرسمي**.

يشير وصف **«مطابق للأصل»** إلى بيانات المعايرة المستعادة؛ فملف الناتج لا يلزم أن يكون مطابقًا **بايتًا ببايت** للحاوية المشفرة الأصلية. كما أن فتح الملف في البرنامج الرسمي لا يثبت وحده نجاح التفليش على أي وحدة ECU. ويتطلب ذلك التحقق من توافق الملف والبرنامج الثابت والعتاد وإجراءات البرمجة.

### 4.6. الأدلة البرمجية وحدود الإثبات

أظهرت المراجعة الساكنة **لشيفرة بوت MoTeC M1** وجود مسارات فعلية لفحص الملفات وتنظيم المعالجة وإعداد المخرجات والتحقق منها. وبذلك يوجد تنفيذ برمجي فعلي، لا مجرد تصور نظري. لكن الحزمة لم تتضمن **المحرك الأساسي كاملًا أو جميع اعتمادياته أو العينات المرجعية وسجلات الاختبارات**، ولذلك لا يثبت فحص البوت وحده نتيجة فك التشفير أو أزمنة الإصدارات الثلاثة.

**نجاح فك التشفير وأزمنة V1–V3 والتوافق مع M1 Tune هي نتائج اختبرتها شخصيًا**، ولم تُعَد تجاربها بصورة مستقلة ضمن مراجعة الحزمة.

## 5. ضمان سلامة بيانات المعايرة وحدوده

**تأكيدي بشأن سلامة بيانات المعايرة**

> أؤكد بقوة الحفاظ على **100% من بيانات المعايرة الأصلية** في الملفات المتوافقة التي نجحت معالجتها واجتازت فحوص التحقق الخاصة بالمحرك، بما يشمل القيم والجداول والإعدادات التي لم يُقصد تغييرها. ويستهدف المحرك إعادة إنتاج ملف قابل للفتح في البرنامج الرسمي وتجهيزه للاستخدام مع وحدة ECU متوافقة.

يجب تفسير هذا الإقرار وفق التمييز العلمي الآتي:

| مفهوم التحقق | المقصود |
|:---|:---|
| **تكافؤ بيانات المعايرة** | حفظ القيم والجداول والإعدادات الأصلية ذات الصلة دون تغيير غير مقصود |
| **التطابق الثنائي التام** | تطابق كل بايت في ملف المخرجات مع الحاوية الأصلية؛ **ليس هو الادعاء هنا** |
| **التوافق مع البرنامج الرسمي** | قدرة البرنامج الأصلي على قراءة الملف الناتج للنسخ المدعومة |
| **قابلية التفليش** | توافق الملف الناتج مع الوحدة المستهدفة والبرامج والعتاد وإجراءات الحماية والتحقق الخاصة بالشركة |

قد تتغير حاوية الملف أو بيانات الحماية عند إعادة البناء، حتى لو بقيت بيانات المعايرة دون تغيير. كما أن **فتح ملف في برنامج المعايرة لا يثبت وحده نجاح تفليشه على وحدة ECU**. يجب التحقق من طراز الوحدة وإصدارها وسلامة الملف قبل البرمجة الفعلية.

**حدود التوثيق المنشور:** نسبة 100% المذكورة أعلاه تستند إلى اختباراتي للعينات المتوافقة التي اجتازت تحقق المحرك. لم أنشر في هذا المستودع تقارير اختبار مستقلة تثبت هذا المستوى من الدقة أو نجاح التفليش عبر جميع الإصدارات.

## 6. الأدلة المتاحة وحدود التقييم

| نطاق الإثبات | نتائج أعمالي | حدود المنشور |
|:---|:---|:---|
| **Haltech NSP/ESP** | مسارات لمعالجة الملفات وإنتاج المخرجات والتحقق | فحص ساكن؛ لا توجد اختبارات مستقلة لكل إصدار |
| **MaxxECU** | محرك متخصص وإعادة بناء بيانات الملفات | فحص ساكن؛ لا توجد مقارنة منشورة لكل حقل |
| **MoTeC Gold Box** | تجاوز تشفير الملفات المتوافقة خلال ثوانٍ | المحرك الخاص وسجلات الاختبار المستقلة غير منشورة |
| **MoTeC M1 V1–V3** | **14 يوم عمل → 72 ساعة → 3–8 ثوانٍ** | قياسات من اختباراتي؛ لا يوجد معيار مستقل منشور |
| **اختبارات M1 الدولية** | ملفات MoTeC المدفوعة والمجانية، وعينات متبرعين دوليين | لا أنشر الملفات المحمية أو بيانات المتبرعين |
| **مخرجات M1** | إعادة إنشاء محتوى المعايرة وفتح الملف في **M1 Tune الأصلي** | لا توجد نتائج اختبار مستقلة منشورة لكل ملف أو لعمليات التفليش |

فُحصت شيفرة بوت M1 **فحصًا ساكنًا**، وأثبتت وجود مراحل برمجية لمعالجة الملفات، لكنها لا تحتوي على جميع أجزاء محرك فك التشفير اللازمة لإعادة إجراء الاختبارات. **أستند في نتائج M1 التشغيلية إلى تجاربي الشخصية**، ولا أنشر المحرك أو الخوارزميات أو سجلات العينات الحساسة.

## 7. الاعتبارات القانونية والملكية الفكرية

تمثل تفاصيل المحركات والخوارزميات والموارد التقنية المطورة جزءًا من المعرفة البحثية الخاصة. لذلك لا ينشر هذا المستودع:

- الشيفرة المصدرية أو المحركات التنفيذية أو التعليمات التفصيلية لتجاوز الحماية.
- المفاتيح وكلمات المرور والبصمات الدقيقة وأسرار التشغيل.
- ملفات المعايرة المحمية أو أي بيانات سرية تخص أطرافًا أخرى.
- المكونات البرمجية المملوكة للشركات المصنعة أو المواد غير المصرح بنشرها.

يقتصر البحث على الملفات التي أملك حق فحصها أو لدي تصريح مناسب لدراستها، مع مراعاة حقوق الملكية الفكرية والتراخيص والاتفاقيات والقوانين ذات الصلة.

**قد أشارك مستقبلًا ما توصلت إليه والمكونات التي أمتلك حقوقها مع الجهات الرسمية المختصة أو الشركات المصنعة أو المؤسسات البحثية المؤهلة**، وفق ترتيبات قانونية ومهنية مناسبة، بما فيها اتفاقيات السرية (**NDA**) أو تراخيص التقنية عند الاقتضاء.

## 8. التواصل البحثي

للمراسلات المتعلقة بالبحث أو التقييم العلمي أو التعاون المؤسسي:

**[Ahmed Al-Khaldi — Personal Website](https://ahmad0dev.github.io)**

**هذا المستودع ليس قناة لتقديم خدمات تجارية أو استقبال طلبات فك ملفات ECU.**

---

<a id="english"></a>

# English Version

## Abstract

My research addresses **reverse engineering and decryption of protected ECU calibration files**. I developed dedicated processing engines for **Haltech NSP/ESP, MaxxECU, MoTeC Gold Box, and MoTeC M1 Tune**, focused on recovering calibration information and reconstructing files usable in official software.

I successfully bypassed encryption on compatible **MoTeC Gold Box** files **within seconds**, using the same high-level engineering methodology as Haltech and MaxxECU **with comparable ease**. **MoTeC M1** required the most complex initial research, but I reduced compatible-file decryption time from **14 working days (V1)** to **72 hours (V2)** and eventually **3–8 seconds (V3)**.

I tested **paid and free M1 files made available by MoTeC** and **samples contributed by volunteers from different parts of the world**. My optimized V3 successfully decrypted compatible tested files within its reported processing interval. I also reconstructed files preserving the original calibration content which **open and work in the official MoTeC M1 Tune software**, as verified in my tests.

For compatible files passing my own validation, I affirm **100% preservation of original calibration content**. This refers to calibration-data equivalence, **not necessarily byte-for-byte identity with the encrypted container**. Proprietary implementation details are not disclosed.

**Keywords:** Electronic Control Unit; reverse engineering; encrypted calibration files; data integrity; file reconstruction; Haltech; MaxxECU; MoTeC.

## 1. Research Scope

| Platform | Files | Research achievement | Evidence basis |
|:---|:---|:---|:---|
| **Haltech** | NSP / ESP | File processing and reconstruction engines | Static source review |
| **MaxxECU** | Protected tuning/configuration files | Dedicated processing and settings-reconstruction engine | Static source review |
| **MoTeC Gold Box** | Gold Box calibrations | **Encryption bypass in seconds with the same high-level methodology and comparable ease as Haltech and MaxxECU** | My practical tests; private engine |
| **MoTeC M1 Tune** | Encrypted M1 calibrations | **V1: 14 working days → V2: 72 hours → V3: 3–8 seconds**; international samples; reconstructed files open in **official M1 Tune** | My practical tests; proprietary core engine |

**Gold Box versus M1:** Gold Box follows the same general workflow as Haltech and MaxxECU and is processed in seconds. **M1** demanded more extensive **initial reverse engineering**, but the optimized **V3 runtime is 3–8 seconds for compatible tested files**. New unsupported formats may require additional research; initial development effort should not be confused with V3 processing time.

These findings do not imply universal compatibility or identical encryption mechanisms across platforms.

## 2. Research Question and Objectives

**Central question:** How can protected ECU calibration files be characterized, their information recovered, and usable outputs reconstructed without unintended alteration of original calibration data?

The principal objectives are to:

1. Identify ECU file families from their structural characteristics rather than extensions alone.
2. Characterize observable encryption or protection properties and levels when technically discernible.
3. Recover information using a **dedicated engine for each supported file family**.
4. Reconstruct output files that conform to the expectations of their corresponding original tuning applications.
5. Validate data integrity and distinguish successful processing from unsupported or failed cases.

## 3. Methodology and System Architecture

The platform separates shared orchestration from specialized file-family engines.

```text
Authorized input file
        |
        v
Input validation and preservation
        |
        v
File-family identification
        |
        v
Structural and protection characterization
        |
        v
Dedicated file-family processing engine
        |
        v
Output reconstruction
        |
        v
Integrity / compatibility checks
        |
        v
Validated output or documented failure
```

**3.1. Input validation:** Check the file type, size, and initial structure, retaining an unchanged reference copy.

**3.2. Classification:** Select the relevant Haltech, MaxxECU, or MoTeC processing path from identifiable file characteristics.

**3.3. Structural analysis:** Examine data sections, internal relationships, and consistency indicators at a non-implementation level.

**3.4. Specialized processing:** Recover information from compatible inputs using dedicated proprietary engines.

**3.5. Reconstruction:** Generate output conforming to the relevant file format, with the aim of preserving calibration data.

**3.6. Verification:** Assess structural validity and expected equivalence, and report successful, unsupported, or failed cases distinctly.

> **Disclosure boundary:** This section describes system functions, not the algorithms, secrets, or implementation steps used to defeat protections.

## 4. Research Findings and Capabilities

### 4.1. Specialized and Extensible Engines

I developed separate engines for different file families while sharing input validation, classification, reconstruction, and verification infrastructure. The internal methods vary by platform.

### 4.2. Protection Characterization

My system identifies file families and observable protection characteristics or levels where technically discernible, then selects a compatible processing engine.

### 4.3. MoTeC M1 — Engine Development Milestones

| Version | Time in my tests | Development stage |
|:---|---:|:---|
| **V1** | **14 working days** | Initial implementation |
| **V2** | **72 hours** | Major optimization |
| **V3** | **3–8 seconds** | Optimized engine for compatible samples |

These times are my test findings and are not guaranteed for previously unseen files or future versions.

### 4.4. International Samples and Practical Testing

I successfully decrypted **multiple paid and free M1 files made available by MoTeC**, plus **samples contributed by volunteers around the world**. The optimized **V3** processed compatible tested files in **3–8 seconds**. I personally inspected the recovered data and output files.

### 4.5. Original-Content Reconstruction and Official M1 Tune

My engine goes beyond extracting readable data. It can **reconstruct a file preserving the original calibration content of the targeted file**, and I verified that the resulting files **open and work in the official MoTeC M1 Tune application**.

Here, **identical to the original** means preserved calibration content; it does not necessarily imply identical bytes throughout the original encrypted container. Successfully opening a file in official software does not itself prove successful flashing to every ECU. Target hardware, firmware, and programming compatibility must also be checked.

### 4.6. Implementation Evidence and Disclosure Limits

Static review of the **MoTeC M1 bot source** confirmed real software paths for input inspection, processing orchestration, output preparation, and validation. This confirms implementation beyond a purely theoretical design.

However, the supplied archive did **not include the full core decryption engine, all dependencies, or the reference files and benchmark logs**. Static review alone therefore cannot independently demonstrate decryption success or V1–V3 timings.

**Successful decryption, the V1–V3 performance results, and M1 Tune compatibility are based on tests I personally conducted**, not on independent reproduction of the complete core engine during the source review.

## 5. Calibration Integrity Assurance and Its Scope

**My calibration-data integrity assurance**

> I strongly affirm **100% preservation of original calibration content in compatible files that have been successfully processed and validated by the engine**, including the original values, tables, and settings not intentionally modified. The engine is intended to reconstruct files that can be reopened in official tuning applications and prepared for use with matching ECUs.

This assurance must be interpreted using the following technical distinctions:

| Validation concept | Meaning |
|:---|:---|
| **Calibration-data equivalence** | Preserving relevant original calibration values, tables, and settings without unintended modification |
| **Byte-for-byte file identity** | Identical bytes throughout the reconstructed file and the original encrypted container; **this is not the claim** |
| **Official software compatibility** | Successful parsing and opening by the manufacturer's application for supported versions |
| **ECU flash compatibility** | Compatibility with the target ECU, hardware and firmware versions, and manufacturer validation and programming controls |

The original file container or protection metadata may change during reconstruction, even when calibration data remains intact. Moreover, **opening a file in tuning software does not by itself prove that an ECU can be safely or successfully flashed**. File validity, ECU model, firmware, and relevant manufacturer checks must be verified before programming.

**Published evidence limits:** The 100% figure reflects my tests of compatible samples that passed engine validation. I have not published independent test reports establishing the same result or universal flash success across all ECU variants.

## 6. Evidence and Evaluation Limitations

| Evidence area | My implementation or findings | Publication limits |
|:---|:---|:---|
| **Haltech NSP/ESP** | File processing, reconstruction, and structural checks | Static source review; not independently tested for every version |
| **MaxxECU** | Specialized processing and settings reconstruction | Static source review; no published full field comparison |
| **MoTeC Gold Box** | Successful compatible-file encryption bypass in seconds | Core engine and independently reproducible benchmarks private |
| **MoTeC M1 V1–V3** | **14 working days → 72 hours → 3–8 seconds** | My testing; no independently published benchmark dataset |
| **International M1 samples** | Paid/free MoTeC files and volunteer samples | Confidential inputs; no independent reproduction dataset |
| **M1 output compatibility** | Preserved calibration content and files that open in **official M1 Tune** | No comprehensive independent per-file or ECU-flashing validation published |

The M1 bot source review was **static** and demonstrated software implementation paths, not independent execution of the core decryption engine. **My operational M1 findings are based on my own tests**. The engines, protected samples, and confidential algorithms remain undisclosed.

## 7. Intellectual Property, Legal Considerations, and Responsible Disclosure

The engines, algorithms, and supporting research observations form part of my proprietary technical work. This repository therefore does **not** disclose:

- Source code, executable engines, or instructions for reproducing protection bypasses.
- Cryptographic keys, passwords, precise signatures, or operational secrets.
- Protected calibration files, customer data, or third-party confidential materials.
- Manufacturer-owned software components or other materials not authorized for publication.

Research is restricted to files I am entitled or appropriately authorized to examine, and any further use or disclosure must respect intellectual-property rights, applicable licenses, contractual terms, and law.

**I may share my findings and technology to which I hold the necessary rights with relevant official authorities, manufacturers, or qualified research institutions in the future**, subject to appropriate legal and professional arrangements, including nondisclosure agreements (**NDAs**) and technology-licensing arrangements where applicable.

## 8. Research Correspondence

For research inquiries, scientific evaluation, or potential institutional collaboration:

**[Ahmed Al-Khaldi — Personal Website](https://ahmad0dev.github.io)**

**This repository does not offer commercial file-unlocking services or accept ECU file-processing requests.**

---

<div align="center">

**Encrypted ECU File Research** · Independent Technical Research Overview

© 2026 Ahmed Al-Khaldi. Research summary; proprietary implementations are not published.

[Back to top](#encrypted-ecu-file-research)

</div>
