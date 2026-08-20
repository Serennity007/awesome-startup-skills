[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

# Awesome Startup Skills

<!-- الشارات -->
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![CI](https://github.com/liangzhengtao/awesome-startup-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/awesome-startup-skills/actions/workflows/ci.yml)

> **من الفكرة إلى الاكتتاب العام. 12 مهارة ذكاء اصطناعي يحتاجها كل مؤسس.**

---

مجموعة منتقاة من المهارات المدعومة بالذكاء الاصطناعي للمؤسسين والمطورين المستقلين وبناء المشاريع الجانبية. كل مهارة هي دليل تشغيل كامل وقابل للتنفيذ — مع أطر عمل وقوالب وحالات دراسية ومزالق يجب تجنبها.

**لمن هذا؟**

- المؤسسون لأول مرة الذين يُصادقون على فكرة شركتهم الناشئة
- المطورون المستقلون الذين يبنون مشاريع جانبية
- مديرو المنتجات في الشركات الناشئة المبكرة
- أي شخص يريد بناء ونمو وتمويل وتوسيع منتج

## المهارات

### تحقق المنتج

| المهارة | الوصف | المسار |
|-------|-------------|------|
| بناء MVP | أطلق MVP خلال 72 ساعة — بدون كود أو كود قليل أو كود كامل | [`skills/产品验证/mvp-building.md`](skills/产品验证/mvp-building.md) |
| أبحاث المستخدمين | مقابلات منظمة وتوليف واتخاذ قرارات | [`skills/产品验证/user-research.md`](skills/产品验证/user-research.md) |
| التحقق من السوق | هرم تحقق من 5 مستويات من وجود السوق إلى الدفع | [`skills/产品验证/market-validation.md`](skills/产品验证/market-validation.md) |

### هاكينغ النمو

| المهارة | الوصف | المسار |
|-------|-------------|------|
| تسويق المحتوى | إطار هرم المحتوى وإعادة الاستخدام والتوزيع | [`skills/增长黑客/content-marketing.md`](skills/增长黑客/content-marketing.md) |
| نمو SEO | بحث الكلمات المفتاحية وتقنيات SEO وبناء الروابط للشركات الناشئة | [`skills/增长黑客/seo-growth.md`](skills/增长黑客/seo-growth.md) |
| بناء المجتمع | ترس مجتمعي وطقوس مشاركة وبرامج السفراء | [`skills/增长黑客/community-building.md`](skills/增长黑客/community-building.md) |

### جمع التمويل

| المهارة | الوصف | المسار |
|-------|-------------|------|
| عرض المستثمرين | قصة مستثمرين من 12 شريحة مع قوالب وحالات دراسية | [`skills/融资谈判/pitch-deck.md`](skills/融资谈判/pitch-deck.md) |
| التواصل مع المستثمرين | بناء خط أنابيب والحصول على توصيات وإدارة حملة التمويل | [`skills/融资谈判/investor-outreach.md`](skills/融资谈判/investor-outreach.md) |
| ورقة الشروط | شروط اقتصادية وشروط تحكم واستراتيجيات تفاوض | [`skills/融资谈判/term-sheet.md`](skills/融资谈判/term-sheet.md) |

### الحزمة التقنية

| المهارة | الوصف | المسار |
|-------|-------------|------|
| بنية SaaS | تعدد المستأجرين والمصادقة والفوترة وأنماط تصميم API | [`skills/技术选型/saas-architecture.md`](skills/技术选型/saas-architecture.md) |
| حزمة MVP التقنية | مصفوفة قرارات لاختيار الحزمة المناسبة حسب نوع المنتج | [`skills/技术选型/mvp-tech-stack.md`](skills/技术选型/mvp-tech-stack.md) |
| استراتيجية التوسع | نموذج توسع من 4 مراحل من 0 إلى أكثر من 1M مستخدم | [`skills/技术选型/scaling-strategy.md`](skills/技术选型/scaling-strategy.md) |

## البدء السريع

```bash
# استنساخ المستودع
git clone https://github.com/liangzhengtao/awesome-startup-skills.git
cd awesome-startup-skills

# تصفح المهارات حسب الفئة
ls skills/

# قراءة مهارة معينة
cat skills/产品验证/mvp-building.md
```

**أو تصفح مباشرة على GitHub.** كل ملف مهارة متكامل يحتوي على:

- **متى تستخدم** — شروط تشغيل واضحة
- **إطار العمل** — المنهجية الأساسية
- **دليل خطوة بخطوة** — تعليمات قابلة للتنفيذ
- **قوالب** — قوائم مراجعة وأوراق عمل جاهزة
- **حالات دراسية** — قصص شركات ناشئة حقيقية (Airbnb، Stripe، Notion، إلخ)
- **المزالق** — أخطاء شائعة وكيفية تجنبها

## ترتيب القراءة الموصى به

```
رحلة المؤسس لأول مرة:

1. market-validation.md    → هل تستحق هذه الفكرة المتابعة؟
2. user-research.md        → من هم مستخدموني؟
3. mvp-building.md         → كيف أبني النسخة الأولى؟
4. mvp-tech-stack.md       → ما التقنية التي يجب أن أستخدمها؟
5. content-marketing.md    → كيف أحصل على أول مستخدمين؟
6. seo-growth.md           → كيف أبني حركة مرور عضوية؟
7. community-building.md   → كيف أبني قاعدة مستخدمين مخلصين؟
8. pitch-deck.md           → كيف أحصل على تمويل؟
9. investor-outreach.md    → كيف أجد مستثمرين؟
10. term-sheet.md          → كيف أُقيّم عرضهم؟
11. saas-architecture.md   → كيف أصمم للتوسع؟
12. scaling-strategy.md    → كيف أتعامل مع النمو؟
```

## انظر أيضًا

مجموعات ممتازة أخرى للمؤسسين والبناة:

- [awesome-startup](https://github.com/kailashahirwar/awesome-startup) — موارد للشركات الناشئة
- [awesome-entrepreneurship](https://github.com/nicholasgasior/awesome-entrepreneurship) — موارد ريادة الأعمال
- [awesome-indie](https://github.com/mezod/awesome-indie) — موارد للمطورين المستقلين
- [awesome-saas](https://github.com/relferreira/awesome-saas) — أدوات وموارد SaaS
- [awesome-design-tools](https://github.com/LisaDziuba/Awesome-Design-Tools) — أدوات تصميم للشركات الناشئة
- [awesome-cto](https://github.com/kuchin/awesome-cto) — موارد لمسؤولي التكنولوجيا
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) — بدائل الاستضافة الذاتية
- [awesome-scalability](https://github.com/binhnguyennus/awesome-scalability) — أنماط قابلية التوسع
- [awesome-pitch-decks](https://github.com/jamesmurdza/awesome-pitch-decks) — أمثلة عروض المستثمرين
- [awesome-open-source-businesses](https://github.com/opencompany/awesome-open-source-businesses) — أعمال مفتوحة المصدر
- [awesome-product-management](https://github.com/dend/awesome-product-management) — موارد إدارة المنتجات
- [awesome-growth-hacking](https://github.com/benthehuman/awesome-growth-hacking) — موارد هاكينغ النمو

## المساهمة

مرحب بالمساهمات! يرجى قراءة [دليل المساهمة](CONTRIBUTING.md) أولاً.

انظر أيضًا: [قواعد السلوك](CODE_OF_CONDUCT.md) | [سياسة الأمان](SECURITY.md)

## الترخيص

[MIT](LICENSE) © [liangzhengtao](https://github.com/liangzhengtao)
