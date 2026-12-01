> **نسبة العمل:** هذه ترجمة مجتمعية غير رسمية لملف من تأليف **Jakub Krehel**، من المستودع الأصلي <https://github.com/jakubkrehel/skills>، برخصة MIT. هذه الترجمة غير تابعة للمؤلف ولا معتمدة منه، وقد تُرجمت من الملف الأصلي `layout-animation.md` مع الحفاظ على كل القيم والرموز الدقيقة كما هي.

# حركة التخطيط

وصفات للحركة المشتركة للتخطيط وأوضاع `AnimatePresence` والارتفاع المتحرك مع Motion. وقيم الدخول والخروج في [enter-exit.md](enter-exit.md).

## الحركة المشتركة للتخطيط

كل حالة تعرض عنصرها الخاص، ويشترك العنصران في `layoutId`. وتقيس Motion كليهما وتحرك من أحدهما إلى الآخر، فلا يُنقل شيء باليد.

```tsx
function Card({ expanded }) {
  return expanded ? (
    <motion.div className="absolute inset-4" layoutId="card" />
  ) : (
    <motion.div className="size-16" layoutId="card" />
  );
}
```

ويمكن لعدة عناصر أن تتحرك دفعة واحدة عندما يكون لكل زوج معرّفه الخاص، كما في `circle-1` و`circle-2` و`circle-3`. والعناصر غير المرتبطة التي تشترك في معرّف تتحرك إلى داخل بعضها، فابنِ المعرفات في قائمة من مفتاح العنصر.

### القيم التي تختلف بين الحالتين

الموضع والحجم يأتيان من أصناف كل حالة. والقيمة التي يجب على Motion أن تستكملها خلال الحركة، مثل نصف القطر، تمر عبر `animate`:

```tsx
<motion.div
  animate={{ borderRadius: expanded ? "8px" : "32px" }}
  className={cn("absolute bg-surface", expanded ? "inset-4" : "size-8")}
  layoutId="card"
/>
```

### مع AnimatePresence

المحتوى الذي يتلاشى أثناء تحرك العنصر المشترك يجلس داخل `AnimatePresence`. والعنصر المشترك الذي يتبدل من حالة إلى أخرى يجلس خارجها:

```tsx
<AnimatedCircle layoutId="circle-1" />

<AnimatePresence>
  {showArrows && (
    <motion.div
      animate={{ opacity: 1, filter: "blur(0px)" }}
      exit={{ opacity: 0, filter: "blur(4px)" }}
      initial={{ opacity: 0, filter: "blur(4px)" }}
      key="arrows"
    />
  )}
</AnimatePresence>

<AnimatedCircle layoutId="circle-2" />
```

وعنصر `layoutId` يشغّل `initial` و`exit` الخاصين به أثناء الحركة، وخروج شفافية يجعله يتلاشى في منتصف الطيران. فلا تعطه أياً منهما.

### مؤشر التبويب

اعرض المؤشر فقط داخل التبويب النشط ودع المعرف المشترك يحمله عبر التبويبات. والتسمية تجلس فوقه:

```tsx
<div role="tablist">
  {tabs.map((tab) => (
    <button
      aria-selected={active === tab}
      className="relative"
      key={tab}
      onClick={() => setActive(tab)}
      role="tab"
      type="button"
    >
      {active === tab && (
        <motion.div
          className="absolute inset-0 rounded-xl bg-surface-active"
          layoutId="tab-indicator"
          transition={{ type: "spring", duration: 0.4, bounce: 0 }}
        />
      )}
      <span className="relative z-10">{tab}</span>
    </button>
  ))}
</div>
```

ومجموعتا تبويبات على صفحة واحدة تحتاجان معرّفين مختلفين.

### من بطاقة إلى حوار

البطاقة والنافذة المنبثقة للحوار مكونان منفصلان يشتركان في `layoutId`، والبطاقة تبقى مركّبة خلف الحوار. وتعبر Motion تدريجياً بين عنصرين مركّبين يشتركان في معرّف. ويبقي `AnimatePresence` النافذة المنبثقة في DOM عند الإغلاق حتى تتحرك عائدة إلى البطاقة:

```tsx
<motion.button layoutId={`card-${id}`} onClick={() => setOpen(true)} />

<AnimatePresence>
  {open && <motion.div layoutId={`card-${id}`} />}
</AnimatePresence>
```

والنافذة المنبثقة لا تأخذ خاصيتي `initial` أو `exit`. وأبقِ بدائية الحوار الخاصة بالمشروع للتركيز والإغلاق، واعرض النافذة المنبثقة كعنصر `motion`.

## أوضاع الحضور

وفي `sync` يشغل الطفلان مساحة أثناء تداخلهما، ولهذا يحتاج طفلان في المكان نفسه إلى `popLayout`.

والعبور التدريجي بين خطوات حوار واحد يستخدم `popLayout` والشفافية ومقياساً صغيراً:

```tsx
<AnimatePresence initial={false} mode="popLayout">
  <motion.div
    animate={{ opacity: 1, scale: 1 }}
    exit={{ opacity: 0, scale: 0.98 }}
    initial={{ opacity: 0, scale: 0.98 }}
    key={step}
  >
    <StepContent step={step} />
  </motion.div>
</AnimatePresence>
```

و`popLayout` يضع الطفل الخارج موضعاً مطلقاً، فيحتاج الأب إلى `position` غير `static`. والمكون المخصص المستخدم كطفل مباشر يجب أن يمرّر `ref` الخاص به إلى عقدة DOM.

## الارتفاع المتحرك

العنصر الخارجي يتحرك إلى رقم مقاس، والغلاف الداخلي هو ما يُقاس:

```tsx
const [ref, bounds] = useMeasure({ offsetSize: true });

<motion.div animate={{ height: step === "default" ? 388 : bounds.height }}>
  <div ref={ref}>{content}</div>
</motion.div>
```

و`bounds.height` هو `0` حتى يُركَّب المحتوى ويُقاس. وحوار يفتح على ارتفاع مقاس ينمو إذن من لا شيء، ولهذا تأخذ الحالة الأولى أعلاه رقماً ثابتاً.

وحيث لا توجد في المشروع خطاف قياس، فهذا يكفي:

```tsx
import { useEffect, useState } from "react";

export function useMeasure<T extends HTMLElement>({ offsetSize = false } = {}) {
  const [node, setNode] = useState<T | null>(null);
  const [bounds, setBounds] = useState({ width: 0, height: 0 });

  useEffect(() => {
    if (!node) return;

    const update = () => {
      if (offsetSize) {
        setBounds({ width: node.offsetWidth, height: node.offsetHeight });
        return;
      }
      const { width, height } = node.getBoundingClientRect();
      setBounds({ width, height });
    };

    update();
    const observer = new ResizeObserver(update);
    observer.observe(node);
    return () => observer.disconnect();
  }, [node, offsetSize]);

  return [setNode, bounds] as const;
}
```

و`offsetSize` يقرأ حجم التخطيط. و`getBoundingClientRect` يقرأ الحجم المرسوم، وهو خاطئ أثناء تقيس سلف.
