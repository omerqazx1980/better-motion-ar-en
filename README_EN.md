# Interface motion — better-motion (Arabic + English)

An Arabic and English translation of the skill **better-motion**, which decides what should move in an interface and builds it, with exact values for duration, easing, scale and distance, and recipes for enters, exits, icon swaps, shared layout animation and drag.

> **Attribution:** The original skill is by **Jakub Krehel**, from the repository <https://github.com/jakubkrehel/skills>, under the MIT License (13,140 stars for the collection as of 1 December 2026). This is an unofficial community translation, not affiliated with the author and not endorsed by them.
>
> **Note:** This is a third-party skill. Review its files before installing, and install it only if you are comfortable with its source.

Sibling skill: **better-ui** (polishing page interfaces) — translated in the repository [better-ui-ar-en](../better-ui-ar-en/) — completes this one: that one covers surfaces and icons, this one covers motion and transitions.

## What the skill does

Its first question is whether to animate at all — and often the answer is no. When elements do move, it gives the exact values:

- **Duration follows size:** tooltip `150ms`, dropdown `250ms`, modal `350ms`–`450ms`, and the exit always shorter than the enter.
- **Press scales to `0.96`** over `150ms` with `ease-out`, and a disabled button never scales.
- **Springs with no bounce:** `{ type: "spring", duration: 0.3, bounce: 0 }` always, with `cubic-bezier(0.2, 0, 0, 1)` as the CSS stand-in.
- **Staggered entrance:** semantic chunks `100ms` apart, each with opacity, `4px` of blur and `12px` of `translateY` over `300ms`; the exit is `150ms` with `-12px` and `4px` of blur.
- **Icon swaps:** cross-fade with scale from `0.25` to `1`, opacity from `0` to `1` and blur from `4px` to `0px`.
- **Snapping drag:** `dragMomentum={false}`, `dragElastic` at `0.05`, snap points at `116px` and a `58px` threshold.
- **Reduced motion:** every movement, travel and blur sits behind `prefers-reduced-motion: no-preference`, with an opacity cross-fade as the fallback.
- **Performance:** transition only what changes (never `transition: all`), and `will-change` only after a jump is seen.

## Why it helps an Arabic-speaking user

- **Motion that respects the user:** the first rule — "often do not animate" — means calmer, faster interfaces, without extra motion distracting the Arabic reader or slowing their device.
- **Accessibility built in:** the reduced-motion gate is a requirement in every recipe, not an optional extra, so pages respect people who prefer less motion.
- **Values ready to paste:** every number applies directly in CSS, Tailwind or Motion, instead of trying random durations until something "looks right".

## Installation steps (verified)

Manual install of the Arabic version (or the English one — pick one):

```bash
mkdir -p ~/workspace/custom-skills/better-motion
cp SKILL.ar.md ~/workspace/custom-skills/better-motion/SKILL.md
cp -r ar ~/workspace/custom-skills/better-motion/
```

For the English version:

```bash
mkdir -p ~/workspace/custom-skills/better-motion
cp SKILL.en.md ~/workspace/custom-skills/better-motion/SKILL.md
cp -r en ~/workspace/custom-skills/better-motion/
```

Note that the links to supporting files inside each version point at its own folder (`ar/` or `en/`), so copy the folder together with the skill file. The original skill is also available as part of the collection via `npx skills add jakubkrehel/skills`, as the author's repository documents.

## Test result (1 December 2026)

**Pass — the duration and easing values applied to a test page match the skill's exact values.**

What was verified:

- A test HTML page written by the translator (`~/workspace/muse-skills-test/install-test/better-motion-test.html`) was built, and the duration and easing rules from the translated version were applied to it.
- A purpose-written check script verified 13 values on the page, all matching: tooltip `150ms`, dropdown `250ms`, modal `400ms` (within `350ms`–`450ms`), exit `150ms` with `translateY(-12px)` and `4px` blur, press scale `0.96` over `150ms` with the disabled exclusion `:not(:disabled):active`, stagger delays `100ms` and `200ms`, entrance `300ms` with `translateY(12px)` and `4px` blur, icon cross-fade from scale `0.25` and `4px` blur to `0px`, the spring stand-in `cubic-bezier(0.2, 0, 0, 1)`, named changing properties with no `transition: all`, the reduced-motion gate `@media (prefers-reduced-motion: no-preference)`, and high-frequency hover at `100ms` on background color only.
- The eighteen translated files (the skill plus 8 supporting files in Arabic and English) were checked for the same exact values — including `bounce: 0`, `dragMomentum={false}`, `dragElastic`, `0.05`, `layoutId` and `domMax` — plus author attribution and frontmatter at the top of each skill file — result: pass.

What was not tested: visible motion playback in a live browser (the check parses the values applied on the page), and the Motion library's programmatic values (springs, `layoutId`, drag) were checked as text in the translated files only, without running the Motion library.

## Files

| File | Contents |
| --- | --- |
| `SKILL.ar.md` | The full Arabic translation of the skill (links point to `ar/`) |
| `SKILL.en.md` | An English wording written by the translator, with the same instructions and values (links point to `en/`) |
| `ar/transitions.md` | Transition recipes in Arabic |
| `ar/enter-exit.md` | Enter and exit recipes in Arabic |
| `ar/icon-transitions.md` | Icon-swap recipes in Arabic |
| `ar/layout-animation.md` | Shared layout animation and animated height recipes in Arabic |
| `ar/performance.md` | Performance recipes in Arabic |
| `ar/drag.md` | Drag and gesture recipes in Arabic |
| `ar/slow-motion.md` | Slow-motion review recipes in Arabic |
| `ar/reporting.md` | The severity ladder and review format in Arabic |
| `en/` (8 files) | The English versions of the same supporting files |
| `README.md` | The Arabic version of this file |
| `README_EN.md` | This file (English) |
| `LICENSE` | The MIT License with the original author's copyright line (Jakub Krehel) |
| `VIDEO_BRIEF.md` | A ready brief for a short introductory video |

The original source for comparison and review: <https://github.com/jakubkrehel/skills> — the skill lives in `skills/better-motion/`.

## Video: how to download the skill

A tutorial video showing how to download and install the skill step by step is coming — its link will be added here when published.

## License

MIT — see the `LICENSE` file. Original copyright: Copyright (c) 2026 Jakub Krehel.
