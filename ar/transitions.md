> **نسبة العمل:** هذه ترجمة مجتمعية غير رسمية لملف من تأليف **Jakub Krehel**، من المستودع الأصلي <https://github.com/jakubkrehel/skills>، برخصة MIT. هذه الترجمة غير تابعة للمؤلف ولا معتمدة منه، وقد تُرجمت من الملف الأصلي `transitions.md` مع الحفاظ على كل القيم والرموز الدقيقة كما هي.

# الانتقالات

وصفات للانتقالات القابلة للمقاطعة وتغذية الضغط الراجعة ونابض مشترك وسلوك أول عرض وتبديل السمات والبديل عند تقليل الحركة. والدخول المتدرج والخروج في [enter-exit.md](enter-exit.md)، وتبديل الأيقونات في [icon-transitions.md](icon-transitions.md).

## حركات قابلة للمقاطعة

| | انتقالات CSS | حركات الإطارات المفتاحية في CSS |
| --- | --- | --- |
| **السلوك** | تستكمل نحو أحدث حالة | تعمل على خط زمني ثابت |
| **عند المقاطعة** | تعيد الاستهداف في منتصف الطيران وتعكس | تقفز أو تعيد البدء من البداية |
| **تُستخدم لـ** | التحويم والتبديل والفتح والإغلاق | التسلسلات التي تعمل مرة واحدة، مثل الدخول والتحميل |

```css
/* جيد: النقر مجدداً في منتصف الحركة يعكس بسلاسة */
.drawer {
  transform: translateX(-100%);
  transition: transform 350ms ease-out;
}
.drawer.open {
  transform: translateX(0);
}

/* سيئ: الإغلاق في منتصف الحركة يقفز */
.drawer.open {
  animation: slideIn 350ms ease-out forwards;
}
```

## المقياس عند الضغط

```css
.button {
  transition-property: scale;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}

.button:not(:disabled):active {
  scale: 0.96;
}
```

```tsx
// Tailwind
<button className="transition-transform duration-150 ease-out enabled:active:scale-[0.96]">
  Click me
</button>

// Motion
<motion.button
  whileTap={disabled ? undefined : { scale: 0.96 }}
  transition={{ duration: 0.15, ease: "easeOut" }}
  disabled={disabled}
>
  Click me
</motion.button>
```

`:enabled` لا يطابق رابطاً أبداً. والزر الذي قد يُعرض كـ `<a>` يستخدم `:not(:disabled):active`، أو `not-disabled:active:` في Tailwind 4.

### نمط الخاصية static

حيث لا توجد في الزر واجهة متغيرات تحمل خيار الخروج، طبّق صنف المقياس شرطياً على خاصية `static`:

```tsx
const tapScale = "enabled:active:scale-[0.96]";

function Button({ static: isStatic, className, children, ...props }) {
  return (
    <button
      className={cn(
        "transition-transform duration-150 ease-out",
        !isStatic && tapScale,
        className,
      )}
      {...props}
    >
      {children}
    </button>
  );
}

// الاستخدام
<Button>Click me</Button>           {/* يتقيس عند الضغط */}
<Button static>Submit</Button>       {/* بلا مقياس */}
```

## انتقال واحد للسطح

يضبط `MotionConfig` الانتقال الافتراضي لكل عنصر `motion` داخله. ويتجاوزه الطفل فقط حيث يختلف، كما يفعل مؤشر تبويب عند `0.4`:

```tsx
<MotionConfig transition={{ type: "spring", duration: 0.3, bounce: 0 }}>
  <Dialog />
</MotionConfig>
```

## تخطَّ الحركة عند تحميل الصفحة

وصفة الأيقونة في [icon-transitions.md](icon-transitions.md#motion) تعرض استخدام `initial={false}` الصحيح. وهو يناسب تبديل الأيقونات والتبديلات والتبويبات وعناصر التحكم المجزأة، أي شيء له حالة افتراضية عند تحميل الصفحة.

وتعيينه حول دخول لأول مرة يتخطى ذلك الدخول بالكامل. فتحقق من المكون عند تحديث كامل للصفحة قبل إضافته.

```tsx
// سيئ: initial={false} يتخطى الدخول المتدرج للصفحة
<AnimatePresence initial={false}>
  <motion.div initial="hidden" animate="visible" variants={...}>
    ...
  </motion.div>
</AnimatePresence>
```

## كتم الانتقالات عند تبديل السمة

احقن ورقة أنماط توقف كل انتقال، وافرض مسحاً للأنماط حتى تُثبَّت الألوان الجديدة أثناء تطبيقها، ثم أزِلها بعد الإطار التالي:

```tsx
"use client";

import { useEffect } from "react";

export function DisableThemeTransitions() {
  useEffect(() => {
    const mql = window.matchMedia("(prefers-color-scheme: dark)");

    const handleChange = () => {
      const style = document.createElement("style");
      style.append(
        document.createTextNode(
          "*,*::before,*::after{transition:none !important}"
        )
      );
      document.head.append(style);

      void document.body.offsetHeight; // يفرض مسحاً متزامناً للأنماط

      requestAnimationFrame(() => {
        requestAnimationFrame(() => style.remove());
      });
    };

    mql.addEventListener("change", handleChange);
    return () => mql.removeEventListener("change", handleChange);
  }, []);

  return null;
}
```

وتتحلل السمة الجديدة أثناء بقاء التجاوز في المستند، فلا يبدأ أي انتقال. وتزيل `requestAnimationFrame` المتداخلة التجاوز فقط بعد ذلك الرسم.

وهذا يغطي تغيير مستوى نظام التشغيل. أما مبدّل داخل التطبيق فيحتاج الخطوات نفسها حول قلبه الخاص: طبّق التجاوز، وغيّر السمة، وامسح، وأزِل. وتشحن `next-themes` هذا كـ `disableTransitionOnChange`.

## الحركة عالية التكرار

```css
/* جيد: تحويم عالي التكرار يحصل على انتقال أدنى */
.row:hover {
  background-color: var(--surface-hover);
  transition: background-color 100ms ease-out;
}

/* سيئ: كل تحويم يعيد تشغيل دخول كامل */
.row:hover .row-icon {
  animation: bounceIn 500ms;
}
```

## البديل عند تقليل الحركة

التلاشي الشفاف يعمل للجميع، وتنضم إليه الحركة والمقياس والضبابية فقط دون التفضيل:

```css
.panel {
  transition: opacity 150ms ease-out;
}

@media (prefers-reduced-motion: no-preference) {
  .panel {
    transition-property: opacity, translate, scale, filter;
    transition-duration: 300ms;
  }
}
```

وفي Tailwind، ابدأ أدوات الحركة والمقياس والضبابية بالبادئة `motion-safe:`. وفي Motion، لفّ التطبيق في `<MotionConfig reducedMotion="user">`. فهو يوقف حركات التحويل والتخطيط تحت التفضيل ويبقي الشفافية. والضبابية ما زالت تعمل هناك، لذا فرّع على `useReducedMotion()` حيث تحرّك وصفة `filter`.
