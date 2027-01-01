# أوبتي كور | موقع الوكالة

<div dir="ltr">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

</div>

🌐 [English](README.md)

موقع أوبتي كور، استوديو صغير لتطوير الويب وتقوية الأمن وأتمتة سير العمل: سبع صفحات ثابتة، وواجهة بلغتين، ونموذج تواصل بلا سيرفر.

**[افتح النسخة الحية](https://mohamedalnatsh.github.io/OptiCore/)**

---

## نظرة عامة

أوبتي كور موقع ثابت بلا إطار عمل وبلا خطوة بناء. يعرض ثلاثة خطوط خدمة (أمن الأصول، الحضور الرقمي، أتمتة سير العمل)، ومعرض أعمال، والصفحات القانونية التي يتوقعها العميل، بالعربية والإنجليزية. الملف `script.js` يحمل قاموس الترجمة وزر تبديل اللغة ومنطق نموذج التواصل، والنموذج يرسل إلى Cloudflare Worker يعيد توجيه الرسالة بالبريد، فلا يظهر مفتاح أو صندوق بريد في الصفحة.

## المميزات

- **واجهة بلغتين**: كل نص ظاهر يحمل مفتاح `data-i18n`، والزر يبدّل بين العربية والإنجليزية، والاختيار يُحفظ في `localStorage` تحت `opticore-language`.
- **تنسيق بمتغيّرات CSS**: الألوان والحواف والمسافات من متغيّرات `:root` في `style.css`، فيتغيّر المظهر من مكان واحد.
- **معرض مشاريع** (`OurProjects.html`): البوتات وأدوات الأمن وواجهات الويب المنجزة، لكل واحد صورة مصغّرة.
- **نموذج تواصل بلا سيرفر**: تحقق في المتصفح ثم POST بصيغة JSON إلى Cloudflare Worker يرسل الرسالة عبر Resend.
- **مجموعة صفحات كاملة**: الرئيسية، المشاريع، التواصل، الدعم والأسئلة الشائعة، الشروط، الخصوصية، وصفحة 404 خاصة.
- **أساسيات SEO**: `robots.txt` و`sitemap.xml` وعناوين وأوصاف مناسبة لكل صفحة.

## التقنيات المستخدمة

| المجال | التقنيات |
| :--- | :--- |
| البنية | HTML5 |
| التنسيق | CSS3 بمتغيّرات مخصّصة |
| المنطق | JavaScript (ES6+) |
| الأيقونات | Font Awesome 6.5.2 |
| الخلفية | Cloudflare Workers |
| البريد | Resend API |
| الاستضافة | GitHub Pages |

## كيف يعمل

نموذج التواصل هو الجزء الحيّ الوحيد في الموقع، وليس له سيرفر خاص به:

```text
الزائر يعبّي النموذج
        |
        v
script.js يتحقق من الحقول ويرسل JSON
        |
        v
Cloudflare Worker: CORS والتحقق وحدّ الطلبات
        |
        v
Resend API  ->  بريد الاستوديو
```

وما تبقّى ملفات ثابتة يقدّمها GitHub Pages.

## التشغيل والإعداد

لا خطوة بناء ولا مكتبات. استنسخ المستودع:

```bash
git clone https://github.com/mohamedalnatsh/OptiCore.git
cd OptiCore
```

افتح `index.html` مباشرة، أو شغّل سيرفراً محلياً:

```bash
python -m http.server 8000
```

ثم افتح <http://localhost:8000>.

### خلفية نموذج التواصل

كود الـWorker ليس جزءاً من هذا المستودع. لتشغيل إرسال الرسائل:

1. انشر Cloudflare Worker يستقبل JSON ويرسله عبر Resend.
2. اضبط `RESEND_API_KEY` والمرسل والمستلم في متغيّرات بيئة الـWorker.
3. وجّه نقطة النهاية في `script.js` إلى رابط الـWorker.

## ملاحظات

نصوص العربية والإنجليزية كلها في `script.js`؛ إضافة لغة تعني إضافة عمود إلى القاموس، لا تعديل كل صفحة.

## المساهمة

تقارير الأخطاء والإصلاحات الصغيرة مرحّب بها. افتح issue أولاً لأي تغيير أكبر من تصحيح خطأ، ثم أرسل pull request من فرع غير `main`، حتى لا يتغيّر الموقع الحيّ بالخطأ.

## هيكل المشروع

```text
OptiCore/
├── index.html            # الخدمات والمنهجية ودعوة للتواصل
├── OurProjects.html      # معرض المشاريع
├── contact.html          # نموذج التواصل
├── support.html          # الأسئلة الشائعة والدعم
├── terms.html
├── privacy.html
├── 404.html
├── style.css             # متغيّرات المظهر وتنسيق الصفحات
├── script.js             # قاموس الترجمة والتبديل ومنطق النموذج
├── images/               # صور الخدمات والمشاريع (webp)
├── robots.txt
└── sitemap.xml
```

## المؤلف

**محمد عبد النبي (النتشة)**، مطوّر واجهات أمامية وبرمجيات.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- الموقع الشخصي: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- البريد: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## الترخيص

المستودع لا يحتوي على ملف ترخيص. راجع المؤلف قبل إعادة استخدام الكود.
