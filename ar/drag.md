> **نسبة العمل:** هذه ترجمة مجتمعية غير رسمية لملف من تأليف **Jakub Krehel**، من المستودع الأصلي <https://github.com/jakubkrehel/skills>، برخصة MIT. هذه الترجمة غير تابعة للمؤلف ولا معتمدة منه، وقد تُرجمت من الملف الأصلي `drag.md` مع الحفاظ على كل القيم والرموز الدقيقة كما هي.

# السحب والإيماءات

وصفات لسحب ينغلق بمفصلة، وإجراءات يكشفها البعد، وخصائص إيماءات Motion. والبديل أحادي المؤشر الذي يحتاجه كل سحب من اختصاص `better-accessibility`.

## صف ينغلق بمفصلة

الحاوية الخارجية تقصّ بـ `overflow: clip`، الذي يخفي الفائض دون جعله قابلاً للتمرير. والصف الداخلي يحمل السحب وقيمة حركة واحدة لإزاحته:

```tsx
const SNAP = { left: -116, center: 0, right: 116 };
const THRESHOLD = 58;
const SPRING = { type: "spring", duration: 0.3, bounce: 0 } as const;

function Row({ children }) {
  const x = useMotionValue(0);

  const handleDragEnd = () => {
    const current = x.get();
    if (Math.abs(current) > THRESHOLD) {
      animate(x, current > 0 ? SNAP.right : SNAP.left, SPRING);
    } else {
      animate(x, SNAP.center, SPRING);
    }
  };

  return (
    <div className="overflow-clip">
      <motion.div
        drag="x"
        dragConstraints={{ left: SNAP.left, right: SNAP.right }}
        dragElastic={0.05}
        dragMomentum={false}
        onDragEnd={handleDragEnd}
        style={{ x }}
      >
        {children}
      </motion.div>
    </div>
  );
}
```

| الخاصية | ما تضبطه |
| --- | --- |
| `drag="x"` | يقفل السحب على محور واحد |
| `dragConstraints` | أبعد ما يسافر إليه الصف، وهنا نقطتا المفصلة الخارجيتان |
| `dragElastic` | مدى تمدد الصف بعد قيد، حيث يسمح `0.05` بلا تمدد تقريباً |
| `dragMomentum={false}` | يزيل القذف، فيقرر موضع الإفلات وحده المفصلة |

وأبقِ نقطتي المفصلة والعتبة ثوابت بكسل مسماة. فهي القيم التي تُضبط بالعين.

## إجراءات يكشفها البعد

اكشف كل إجراء مع تجاوز الصف عتبته الخاصة، لا كلها دفعة واحدة أبداً. وخزّن عدد الإجراءات الظاهرة لا الإزاحة الخام أبداً، فيعيد الصف عرضه فقط عند عبور عتبة:

```tsx
const [revealed, setRevealed] = useState(0);
useMotionValueEvent(x, "change", (latest) => {
  setRevealed(latest > 88 ? 2 : latest > 44 ? 1 : 0);
});

<ActionButton isVisible={revealed >= 1} label="Set reminder" />
<ActionButton isVisible={revealed >= 2} label="Mark as unread" />
```

```tsx
<motion.button
  animate={{ opacity: isVisible ? 1 : 0, scale: isVisible ? 1 : 0.5 }}
  aria-label={label}
  inert={!isVisible}
  initial={{ opacity: 0, scale: 0.5 }}
/>
```

والإجراء عند `opacity: 0` ما زال يأخذ التركيز والنقرات، فيزيله `inert` من ترتيب التبويب ومنطقة النقر حتى يظهر. وReact قبل 19 يسقط `inert` المنطقي، فاستخدم `disabled` هناك.

ونقطة حالة تظهر بعد اكتمال الإجراء تتقيس من زاويتها الخاصة:

```tsx
<AnimatePresence>
  {isUnread && (
    <motion.div
      animate={{ opacity: 1, scale: 1 }}
      className="origin-bottom-right"
      exit={{ opacity: 0, scale: 0.75 }}
      initial={{ opacity: 0, scale: 0.75 }}
      key="unread"
      transition={{ type: "spring", duration: 0.3, bounce: 0 }}
    />
  )}
</AnimatePresence>
```

## خصائص الإيماءات

| الخاصية | تُطلق | جدير بالمعرفة |
| --- | --- | --- |
| `whileHover` | أثناء وجود مؤشر فوق العنصر | تتجاهل اللمس، فلا تلتصق أبداً بعد نقرة |
| `whileTap` | من الضغط إلى الإفلات على العنصر نفسه | تُطلق أيضاً عند مفتاح Enter |
| `whileDrag` | أثناء سحب العنصر | تحتاج خاصية `drag` |
| `whileFocus` | أثناء امتلاك العنصر التركيز | تتبع قواعد `:focus-visible` |
| `whileInView` | أثناء وجود العنصر في نافذة العرض | يضبط `viewport={{ amount: 0.5 }}` مقدار ما يجب أن يظهر |
| `onPan` | بعد تحرك المؤشر `3px` أثناء الضغط | بلا خاصية `while`، فعيّن الحالة في `onPanStart` و`onPanEnd` |

وأبقِ حركة `whileFocus` صغيرة. فهي تدعم مؤشر التركيز الذي يتطلبه `better-accessibility` ولا تحل محله أبداً.

وإبهام منزلق، أو أي شيء آخر يتبع المؤشر ثم يستقر، يأخذ نابضاً.
