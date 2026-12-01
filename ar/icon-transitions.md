> **نسبة العمل:** هذه ترجمة مجتمعية غير رسمية لملف من تأليف **Jakub Krehel**، من المستودع الأصلي <https://github.com/jakubkrehel/skills>، برخصة MIT. هذه الترجمة غير تابعة للمؤلف ولا معتمدة منه، وقد تُرجمت من الملف الأصلي `icon-transitions.md` مع الحفاظ على كل القيم والرموز الدقيقة كما هي.

# انتقالات الأيقونات

وصفات العبور التدريجي لأيقونة تتبدل عند تغيير حالة، مع مكتبة حركة وبدونها. ووزن الأيقونة ولونها واتجاهها من اختصاص `better-ui`.

## أي مكتبة

تحقق من `package.json` في المشروع. واستورد من `"motion/react"` عندما تكون `motion` مثبتة، أو من `"framer-motion"` عندما تكون تلك مثبتة. وحيث توجد كلتاهما، اتبع الواردات التي يستخدمها المكون أو أقرب أقرانه أصلاً. وحيث لا توجد أي منهما، استخدم العبور التدريجي بـ CSS ولا تضف اعتماداً أبداً من أجل انتقالات الأيقونات فقط.

## Motion

```tsx
import { AnimatePresence, motion, useReducedMotion } from "motion/react";

function IconButton({ isActive, icon: Icon }) {
  const reduce = useReducedMotion();
  const hidden = reduce ? { opacity: 0 } : { opacity: 0, scale: 0.25, filter: "blur(4px)" };
  const shown = reduce ? { opacity: 1 } : { opacity: 1, scale: 1, filter: "blur(0px)" };
  return (
    <button className="relative">
      <AnimatePresence initial={false} mode="popLayout">
        <motion.span
          className="inline-flex"
          key={isActive ? "active" : "inactive"}
          initial={hidden}
          animate={shown}
          exit={hidden}
          transition={{ type: "spring", duration: 0.3, bounce: 0 }}
        >
          <Icon />
        </motion.span>
      </AnimatePresence>
    </button>
  );
}
```

والغلاف `inline-flex` لأن التحويل لا يفعل شيئاً على صندوق مضمّن. و`initial={false}` يبقي الأيقونة الافتراضية دون تحريك عند التركيب. و`useReducedMotion()` يسقط المقياس والضبابية تحت التفضيل، فيعمل عبور الشفافية التدريجي فقط.

وحيث تقفز الأيقونة بكسلاً مع بدء التبديل أو استقراره، أضف `will-change: transform` إلى الأيقونة وإلى غلاف `motion` الخاص بها.

## CSS، والأيقونتان في DOM

تبقى الأيقونتان مركّبتين في خلية شبكة واحدة، فيتحرك الدخول والخروج كلاهما، والأيقونة الأكبر تحدد الحجم. وأصناف `motion-reduce:` تترك تلاشي الشفافية فقط تحت تقليل الحركة.

```tsx
const layer = cn(
  "[grid-area:1/1] transition-[opacity,filter,scale] duration-300",
  "ease-[cubic-bezier(0.2,0,0,1)]",
  "motion-reduce:scale-100 motion-reduce:blur-[0px]"
);
const shown = "scale-100 opacity-100 blur-[0px]";
const hidden = "scale-[0.25] opacity-0 blur-[4px]";

function IconButton({ isActive, ActiveIcon, InactiveIcon }) {
  return (
    <button>
      <span className="grid place-items-center">
        <span className={cn(layer, isActive ? shown : hidden)}>
          <ActiveIcon />
        </span>
        <span className={cn(layer, isActive ? hidden : shown)}>
          <InactiveIcon />
        </span>
      </span>
    </button>
  );
}
```

وأدوات `scale-*` في Tailwind 4 تكتب خاصية `scale`، فيحرّكها `transition-[...scale]`. وأدوات Tailwind 3 تكتب `transform`، فسمِّ `transform` في الانتقال بدلاً منها.

## أي الأيقونات تتحرك

| تتحرك | لا تتحرك |
| --- | --- |
| تبديلات الحالة غير المتكررة مثل التشغيل إلى الإيقاف المؤقت، أو الإعجاب إلى المعجَب به، أو النسخ إلى المنسوخ | الإجراءات المكشوفة عند التحويم في صفوف القوائم |
| الأيقونات في شريط أدوات يظهر عند التحديد | تبديلات أيقونات التبويبات والتنقل |
| مؤشرات التحميل والنجاح | الأيقونات الزخرفية أو الظاهرة دائماً |
