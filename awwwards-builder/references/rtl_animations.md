# RTL & Internationalization — Animations for Right-to-Left Sites

## Layout Fundamentals

### Root Setup

```html
<html dir="rtl" lang="he">
```

### CSS Logical Properties (Always Use These)

Replace physical properties with logical ones:

| Physical (Don't Use) | Logical (Use This) |
|---|---|
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `padding-left` | `padding-inline-start` |
| `padding-right` | `padding-inline-end` |
| `left` | `inset-inline-start` |
| `right` | `inset-inline-end` |
| `text-align: left` | `text-align: start` |
| `text-align: right` | `text-align: end` |
| `border-left` | `border-inline-start` |
| `float: left` | `float: inline-start` |
| `border-top-left-radius` | `border-start-start-radius` |

### Flexbox and Grid

Flexbox and Grid automatically respect `dir="rtl"`:
- `flex-direction: row` renders right-to-left
- `justify-content: flex-start` aligns to the right
- Grid columns flow right-to-left

No changes needed for layout — just use logical properties for spacing.

---

## Animation Direction Multiplier

CSS transforms do NOT have logical property equivalents. Use a multiplier pattern:

### CSS Custom Property Approach

```css
:root {
  --dir-multiplier: 1;
}
[dir="rtl"] {
  --dir-multiplier: -1;
}
```

### In GSAP Animations

```ts
// Get direction multiplier
const isRTL = document.documentElement.dir === 'rtl';
const dirMultiplier = isRTL ? -1 : 1;

// Slide in from the correct side
gsap.from(".slide-in", {
  x: 100 * dirMultiplier,  // Slides from right in LTR, from left in RTL
  opacity: 0,
  duration: 0.6,
});

// Horizontal scroll direction
gsap.to(".horizontal-track", {
  x: () => (trackWidth - window.innerWidth) * dirMultiplier * -1,
  scrollTrigger: { /* ... */ },
});
```

### In Framer Motion

```tsx
const isRTL = typeof document !== 'undefined' && document.documentElement.dir === 'rtl';
const dir = isRTL ? -1 : 1;

<motion.div
  initial={{ opacity: 0, x: 50 * dir }}
  animate={{ opacity: 1, x: 0 }}
  exit={{ opacity: 0, x: -50 * dir }}
/>
```

### React Hook

```tsx
"use client";
import { useEffect, useState } from "react";

export function useDirection() {
  const [isRTL, setIsRTL] = useState(false);

  useEffect(() => {
    setIsRTL(document.documentElement.dir === 'rtl');
  }, []);

  return {
    isRTL,
    dir: isRTL ? -1 : 1,
    startSide: isRTL ? 'right' : 'left',
    endSide: isRTL ? 'left' : 'right',
  };
}
```

---

## RTL-Specific Animation Patterns

### Underline Slide (Right-to-Left)

```css
/* LTR: underline grows from left */
/* RTL: underline grows from right */
.link-underline::after {
  content: '';
  position: absolute;
  bottom: -2px;
  inset-inline-end: 0;  /* Starts from the reading-start side */
  width: 0;
  height: 2px;
  background: currentColor;
  transition: width 0.3s ease;
}
.link-underline:hover::after {
  width: 100%;
}
```

### Background Wipe (Correct Direction)

```css
.btn-wipe::before {
  transform: translateX(calc(101% * var(--dir-multiplier)));
}
.btn-wipe:hover::before {
  transform: translateX(0);
}
```

### Page Transition Direction

```tsx
// Pages slide in from the reading-start direction
<motion.div
  initial={{ opacity: 0, x: 30 * dir }}   // From right in RTL
  animate={{ opacity: 1, x: 0 }}
  exit={{ opacity: 0, x: -30 * dir }}      // Exit to left in RTL
/>
```

### Marquee / Infinite Scroll

```css
/* LTR: scroll left */
@keyframes marquee-ltr {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}

/* RTL: scroll right */
@keyframes marquee-rtl {
  from { transform: translateX(0); }
  to { transform: translateX(50%); }
}

[dir="ltr"] .marquee { animation: marquee-ltr 30s linear infinite; }
[dir="rtl"] .marquee { animation: marquee-rtl 30s linear infinite; }
```

### Horizontal Scroll Section (RTL)

```ts
const isRTL = document.documentElement.dir === 'rtl';

gsap.to('.horizontal-track', {
  x: () => {
    const distance = trackWidth - window.innerWidth;
    return isRTL ? distance : -distance; // Reverse direction for RTL
  },
  scrollTrigger: {
    trigger: '.horizontal-container',
    pin: true,
    scrub: 1,
  },
});
```

---

## What to Mirror vs. What NOT to Mirror

### DO Mirror (Automatically via dir="rtl")
- Text alignment
- Navigation order (logo right, hamburger left)
- Card grid flow direction
- List bullet/number positions
- Form label alignment
- Breadcrumb direction
- Carousel navigation arrows (< > swap positions)
- Progress bars (fill from right)
- Sidebar position

### DO NOT Mirror
- Logo / brand mark (keep original orientation)
- Phone numbers
- Video playback controls
- Maps
- Music player controls
- Checkmark / success icons
- Loading spinners
- Media playback direction
- Mathematical operators
- Slashes in dates (15/03/2026)

### Selective Mirror with CSS

```css
/* Mirror directional icons */
[dir="rtl"] .icon-arrow,
[dir="rtl"] .icon-chevron {
  transform: scaleX(-1);
}

/* Don't mirror these */
[dir="rtl"] .icon-check,
[dir="rtl"] .icon-spinner,
[dir="rtl"] .logo {
  /* No transform */
}
```

---

## Hebrew Typography Best Practices

### Font Recommendations

| Purpose | Font | Why |
|---------|------|-----|
| Headlines | Heebo (variable) | Clean, modern, excellent Hebrew, variable weight 100-900 |
| Body text | Frank Ruhl Libre | Serif, elegant, great readability at body sizes |
| Alternative headline | Rubik | Rounded, friendly feel |
| Alternative body | Assistant | Clean sans-serif, good for UI |
| Numbers/English | Inter | Pairs well with Hebrew fonts |

### Typography Rules for Hebrew

1. **Avoid bold for body text** — Hebrew characters are complex, bold reduces readability
2. **Avoid italic** — Hebrew italics are rarely used and look awkward
3. **Increase line-height** — Use 1.7-1.8 for body text (vs 1.5 for English)
4. **Increase font size slightly** — Hebrew characters are denser, 16px minimum for body
5. **Right-align all text blocks** — Natural for RTL
6. **Use `word-break: normal`** — Hebrew doesn't hyphenate like English

### Font Loading for Hebrew

```tsx
import { Heebo, Frank_Ruhl_Libre } from "next/font/google";

const heebo = Heebo({
  subsets: ["hebrew", "latin"],  // Include both subsets
  variable: "--font-heading",
  display: "swap",
  weight: ["300", "400", "500", "700", "900"],
});

const frankRuhl = Frank_Ruhl_Libre({
  subsets: ["hebrew", "latin"],
  variable: "--font-body",
  display: "swap",
  weight: ["400", "500", "700"],
});
```

---

## Tailwind CSS RTL Utilities

Tailwind v3+ supports RTL via `rtl:` variant:

```tsx
<div className="mr-4 rtl:mr-0 rtl:ml-4">
  {/* Or better: use logical properties */}
</div>

{/* Better approach: Tailwind logical properties (v3.3+) */}
<div className="ms-4">   {/* margin-inline-start */}
<div className="me-4">   {/* margin-inline-end */}
<div className="ps-4">   {/* padding-inline-start */}
<div className="pe-4">   {/* padding-inline-end */}
<div className="start-0"> {/* inset-inline-start */}
<div className="end-0">   {/* inset-inline-end */}
```

Always prefer `ms-`, `me-`, `ps-`, `pe-`, `start-`, `end-` over `rtl:` variant. They work in both directions automatically.

---

## Testing RTL

1. **Browser DevTools**: Toggle `dir` attribute on `<html>` to spot layout issues
2. **Visual regression**: Screenshot in both LTR and RTL
3. **Check animations**: Verify slide-ins come from the correct direction
4. **Check marquees**: Verify scroll direction matches reading direction
5. **Check icons**: Arrows and chevrons should be mirrored, logos should not
6. **Check forms**: Labels and inputs should be right-aligned
7. **Check scrollbars**: Should appear on the left side in RTL
