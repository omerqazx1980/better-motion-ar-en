> **نسبة العمل:** هذه ترجمة مجتمعية غير رسمية لملف من تأليف **Jakub Krehel**، من المستودع الأصلي <https://github.com/jakubkrehel/skills>، برخصة MIT. هذه الترجمة غير تابعة للمؤلف ولا معتمدة منه، وقد تُرجمت من الملف الأصلي `performance.md` مع الحفاظ على كل القيم والرموز الدقيقة كما هي.

# الأداء

وصفات لتحديد الانتقال، وتلميحات التركيب، وتحميل Motion على أجزاء.

## حرّك فقط ما يتغير

`transition: all` يحرّك خصائص لم يقصد أحد تحريكها، مثل الألوان عند قلب سمة. وعلى خصائص التخطيط مثل `width` و`padding` يعيد تشغيل التخطيط في كل إطار. و`transition` العاري في Tailwind قائمة منتقاة وليس `all`، وما زال يغطي أكثر مما يغيّره معظم العناصر.

```css
/* جيد: فقط ما يتغير */
.button {
  transition-property: scale, background-color;
  transition-duration: 150ms;
  transition-timing-function: ease-out;
}

/* سيئ: كل شيء */
.button {
  transition: all 150ms ease-out;
}
```

```tsx
// جيد: خصائص صريحة
<button className="transition-[scale,background-color] duration-150 ease-out">

// سيئ: انتقال الكل
<button className="transition-all duration-150 ease-out">
```

وفي Tailwind 4، يغطي `transition-transform` كلاً من `transform, translate, scale, rotate`، وفي Tailwind 3 يغطي `transform` فقط. واستخدمه عند تحريك التحويلات وحدها. وخلط التحويل وخصائص أخرى يأخذ صيغة الأقواس، كما في `transition-[scale,opacity,filter]`.

## استخدم will-change باعتدال

يرقّي `will-change` عنصراً إلى طبقة تركيب خاصة به مسبقاً. وبدونه يرقّي المتصفح عند بدء الحركة، وقد يتقطع ذلك الترقي لمرة واحدة في الإطار الأول. وكل طبقة إضافية تكلف ذاكرة، فلا تضفه أبداً استباقياً.

والترقي نفسه قد يحرّك العنصر أيضاً بمقدار `1px`–`2px` في الإطار الأول أو الأخير، ويظهر أكثر في Safari على iOS. ويبقي `will-change: transform` الطبقة طوال الحركة ويزيل القفزة.

```css
/* جيد: يسمّي الخاصية التي تتحرك */
.animated-card {
  will-change: scale, opacity;
}

/* سيئ: لا تستخدم all أبداً */
.animated-card {
  will-change: all;
}

/* سيئ: هذه لا تتركب أبداً */
.animated-card {
  will-change: background-color, padding;
}
```

| الخاصية | تستحق `will-change` |
| --- | --- |
| `transform` و`translate` و`scale` و`rotate` | نعم |
| `opacity` | نعم |
| `filter` | نعم |
| `clip-path` | نادراً، لأن تركيبه غير موثوق عبر المتصفحات |
| `top` و`left` و`width` و`height` | لا |
| `background` و`border` و`color` | لا |

ويجعل `will-change` على خاصية تحويل أو `filter` العنصرَ كتلة حاوية لأحفاده ذوي `position: fixed`، فيتوقف نموذج أو تلميح ثابت داخله عن تتبع نافذة العرض. وأي قيمة من هذه تنشئ أيضاً سياق تكديس، قد يعيد ترتيب `z-index` مقابل الأشقاء.

## الحركة الكسولة (Lazy Motion)

يحمّل `LazyMotion` ميزات Motion منفصلة عن المكونات، ومكونات `m` هي التي تعمل داخله:

```tsx
import { domMax, LazyMotion, MotionConfig } from "motion/react";
import * as m from "motion/react-m";

<LazyMotion features={domMax}>
  <MotionConfig reducedMotion="user">{children}</MotionConfig>
</LazyMotion>
```

| مجموعة الميزات | تغطي |
| --- | --- |
| `domAnimation` | الحركات والمتغيرات والخروج وإيماءات التحويم والنقر والتركيز |
| `domMax` | كل ما في `domAnimation`، إضافة إلى السحب والتحريك وحركة التخطيط |

واتبع ما يفعله المشروع أصلاً. ولا تضف `LazyMotion` أبداً إلى مشروع يستورد `motion` مباشرة، لأن خلطهما يحمّل الحزمة الكاملة على أي حال.
