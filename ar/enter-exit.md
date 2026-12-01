> **نسبة العمل:** هذه ترجمة مجتمعية غير رسمية لملف من تأليف **Jakub Krehel**، من المستودع الأصلي <https://github.com/jakubkrehel/skills>، برخصة MIT. هذه الترجمة غير تابعة للمؤلف ولا معتمدة منه، وقد تُرجمت من الملف الأصلي `enter-exit.md` مع الحفاظ على كل القيم والرموز الدقيقة كما هي.

# حركات الدخول والخروج

وصفات للدخول المتدرج والخروج الذي يتبعه. ولتغذية الحالة التفاعلية الراجعة انظر [transitions.md](transitions.md)، ولتبديل الأيقونات انظر [icon-transitions.md](icon-transitions.md).

## حركات الدخول

1. **قسّم** إلى مجموعات دلالية مثل العنوان والوصف والإجراءات.
2. **درّج** المجموعات بفاصل `100ms`.
3. **قسّم عنوان عرض قصيراً** إلى كلمات، متدرجة بفاصل `80ms`، حيث يجب أن يُقرأ كلمة كلمة.
4. **اجمع** `opacity` و`blur` و`translateY` لدخول كل مجموعة.

### Motion

```tsx
const item = {
  hidden: { opacity: 0, y: 12, filter: "blur(4px)" },
  visible: {
    opacity: 1,
    y: 0,
    filter: "blur(0px)",
    transition: { duration: 0.3, ease: "easeOut" },
  },
};

function PageHeader() {
  return (
    <motion.div
      initial="hidden"
      animate="visible"
      variants={{ visible: { transition: { staggerChildren: 0.1 } } }}
    >
      <motion.h1 variants={item}>Welcome</motion.h1>
      <motion.p variants={item}>A description of the page.</motion.p>
      <motion.div variants={item}>
        <Button>Get started</Button>
      </motion.div>
    </motion.div>
  );
}
```

وإصدارات Motion الحديثة تهمل `staggerChildren` لصالح `delayChildren: stagger(0.1)`. واستخدم ما توثقه النسخة المثبتة.

### CSS

والحالة المخفية تعيش في إطار `from` المفتاحي، فيبقى العنصر الذي لا تعمل حركته أبداً ظاهراً. وتقليل الحركة يبقي إطار الشفافية المفتاحي فقط.

```css
.stagger-item {
  animation: fade-in 300ms ease-out both;
}

@media (prefers-reduced-motion: no-preference) {
  .stagger-item {
    animation-name: fade-in-up;
  }
}

.stagger-item:nth-child(2) { animation-delay: 100ms; }
.stagger-item:nth-child(3) { animation-delay: 200ms; }

@keyframes fade-in {
  from { opacity: 0; }
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(12px);
    filter: blur(4px);
  }
}
```

### الدخول من display: none

فالنافذة المنبثقة أو الحوار أو العنصر المبدَّل من `display: none` ليس له نمط سابق ينتقل منه. وتوفر `@starting-style` نمطاً، ويبقيه `transition-behavior: allow-discrete` معروضاً خلال الخروج. ومدة حالة الفتح تنطبق عند الدخول ومدة حالة الإغلاق عند الخروج.

```css
[popover] {
  opacity: 0;
  transition-property: opacity, display, overlay;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
  transition-behavior: allow-discrete;
}

[popover]:popover-open {
  opacity: 1;
  transition-duration: 250ms;
}

@starting-style {
  [popover]:popover-open {
    opacity: 0;
  }
}

@media (prefers-reduced-motion: no-preference) {
  [popover] {
    translate: 0 12px;
    transition-property: opacity, translate, display, overlay;
  }

  [popover]:popover-open {
    translate: 0 0;
  }

  @starting-style {
    [popover]:popover-open {
      translate: 0 12px;
    }
  }
}
```

و`@starting-style` وانتقالات `display` المنفصلة أساس 2024 (Baseline 2024). و`overlay` في Chromium فقط، والمتصفحات بلا دعم تعرض وتخفي فوراً.

## الأصل من المشغّل

النافذة المنبثقة تتقيس من الجانب الذي يجلس فيه مشغّلها. وتنشر مكتبات التموضع ذلك الجانب كمتغير، فيتبع الأصل عندما تنقلب النافذة المنبثقة:

```css
/* Base UI */
.popup {
  transform-origin: var(--transform-origin);
}

/* Radix */
.popover-content {
  transform-origin: var(--radix-popover-content-transform-origin);
}
```

وتسمّي Radix المتغير باسم المكون، كما في `--radix-dropdown-menu-content-transform-origin` و`--radix-tooltip-content-transform-origin`. وبدون مكتبة، عيّنه يدوياً، مثل `transform-origin: top left` لقائمة تفتح أسفل الحافة اليسرى لزرها.

## القوائم المفتوحة طوال اليوم

قائمة سياق أو قائمة أوامر تفتح دفعة واحدة ولا تتحرك إلا عند إغلاقها. ومع Base UI، نسّق حالة النهاية واترك حالة البداية كما هي:

```css
.popup {
  transition: opacity 150ms ease-out, scale 150ms ease-out;
}

.popup[data-ending-style] {
  opacity: 0;
  scale: 0.99;
}
```

## حركات الخروج

### خروج خفيف

```tsx
<motion.div
  exit={{
    opacity: 0,
    y: -12,
    filter: "blur(4px)",
    transition: { duration: 0.15, ease: "easeOut" },
  }}
>
  {content}
</motion.div>
```

### خروج كامل

انزلق للخارج بالكامل فقط حيث تحمل الوجهة معنى، مثل بطاقة تعود إلى قائمة أو درج يغلق:

```tsx
<motion.div
  exit={{
    opacity: 0,
    x: "-100%",
    transition: { duration: 0.2, ease: "easeOut" },
  }}
>
  {content}
</motion.div>
```

### جيد وسيئ

```css
/* جيد: خروج خفيف */
.item-exit {
  opacity: 0;
  transform: translateY(-12px);
  transition: opacity 150ms ease-out, transform 150ms ease-out;
}

/* سيئ: خروج درامي يسرق التركيز */
.item-exit {
  opacity: 0;
  transform: translateY(-100%) scale(0.5);
  transition: all 400ms ease-out;
}

/* صحيح أحياناً: أزِل دفعة واحدة عندما لا تضيف الحركة معلومات */
.item-exit {
  display: none;
}
```
