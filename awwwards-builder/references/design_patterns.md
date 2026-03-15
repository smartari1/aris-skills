# Awwwards Design Patterns — 2025/2026

## 1. Typography

### Fluid Scale with clamp()

```css
--text-hero:    clamp(3.5rem, 10vw, 9rem);     /* 56px → 144px */
--text-display: clamp(2.5rem, 6vw, 5rem);       /* 40px → 80px */
--text-h1:      clamp(2rem, 4vw, 3.5rem);        /* 32px → 56px */
--text-h2:      clamp(1.5rem, 3vw, 2.5rem);      /* 24px → 40px */
--text-h3:      clamp(1.25rem, 2vw, 1.75rem);    /* 20px → 28px */
--text-body:    clamp(1rem, 1.2vw, 1.25rem);     /* 16px → 20px */
```

### Font Pairing Patterns
- **Primary**: Variable sans-serif (headings) + modern serif (body) = premium feel
- **Display fonts**: Used sparingly for hero/campaign sections only
- **Trend**: Warm, slightly imperfect typefaces — deliberate human touch over AI-polished aesthetics
- Variable fonts are standard — animate `font-weight` and `font-width` with CSS `@property` or GSAP

### Kinetic Typography

**Split-text reveal** (most impactful):
```tsx
// GSAP SplitText — break headline into words, stagger per word on scroll
gsap.from(splitInstance.words, {
  y: 60,
  opacity: 0,
  stagger: 0.08,
  duration: 0.8,
  ease: "power3.out",
  scrollTrigger: { trigger: heading, start: "top 80%" },
});
```

**Negative-space cutout type**: Text as clipping mask revealing video/imagery:
```css
.cutout-text {
  background: url('/hero-video.mp4');
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

---

## 2. Hero Sections

### Split Layout (Most Common Awwwards Pattern)
```
┌────────────────────┬────────────────────┐
│                    │                    │
│  Oversized Title   │  [Media:           │
│  Subtitle          │   Video / 3D /     │
│                    │   Illustration]    │
│  [CTA Button]      │                    │
│                    │                    │
└────────────────────┴────────────────────┘
```
- CSS Grid: `grid-template-columns: 1fr 1fr`
- Overlap elements using negative margins or shared grid rows
- On mobile: stack vertically, media on top

### Full-Bleed Type Hero (Trending)
- No imagery — just oversized typography fills the viewport
- Font size: `clamp(3.5rem, 10vw, 9rem)`
- Background: mesh gradient or grain texture
- CTA below the fold, scroll indicator animated

### Video Background Hero
```html
<div class="hero relative overflow-hidden">
  <video
    autoplay muted playsinline loop preload="metadata"
    class="absolute inset-0 w-full h-full object-cover"
  >
    <source src="/hero.mp4" type="video/mp4" />
  </video>
  <div class="absolute inset-0 bg-black/45" /> <!-- overlay -->
  <div class="relative z-10">
    <h1>Title</h1>
  </div>
</div>
```
- Use `preload="metadata"` not `"auto"` (performance)
- Compress to <5MB, 720p is sufficient for background

### Scroll Indicator
```tsx
<motion.div
  animate={{ y: [0, 8, 0] }}
  transition={{ duration: 1.5, repeat: Infinity, ease: "easeInOut" }}
  className="absolute bottom-8 left-1/2 -translate-x-1/2"
>
  <ChevronDown />
</motion.div>
```

---

## 3. Section Backgrounds

### Mesh Gradient
Multi-point radial gradients layered:
```css
.mesh-gradient {
  background:
    radial-gradient(at 20% 30%, rgba(99,102,241,0.15) 0%, transparent 50%),
    radial-gradient(at 80% 70%, rgba(59,130,246,0.12) 0%, transparent 50%),
    radial-gradient(at 50% 50%, rgba(168,85,247,0.08) 0%, transparent 50%);
  background-color: #fafafa;
}
```
- Generate with [CSS Hero Mesher](https://csshero.org/mesher/)
- Animate gradient positions subtly on mouse move for interactivity

### Grain/Noise Texture Overlay
```css
.grain::after {
  content: '';
  position: absolute;
  inset: 0;
  opacity: 0.06;
  pointer-events: none;
  mix-blend-mode: multiply;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
}
```

### Glassmorphism
```css
.glass {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 16px;
}
```
- Works best over colorful gradient backgrounds
- 2026 dominant trend: minimalism + translucency
- Use for: cards, modals, navbars, hero overlays

### Wave Section Dividers
```tsx
<svg viewBox="0 0 1440 100" className="w-full" preserveAspectRatio="none">
  <path
    d="M0,40 C360,100 720,0 1440,60 L1440,100 L0,100 Z"
    fill="currentColor"
    className="text-white"
  />
</svg>
```

### Scroll-Linked Background Color Transition
```ts
gsap.to("body", {
  backgroundColor: "#1a1a16", // dark section color
  scrollTrigger: {
    trigger: ".dark-section",
    start: "top 80%",
    end: "top 20%",
    scrub: true,
  },
});
```

---

## 4. Card Patterns

### Glass Card with Hover Lift
```tsx
<motion.div
  className="glass rounded-xl p-6"
  whileHover={{ y: -8, boxShadow: "0 20px 60px rgba(0,0,0,0.16)" }}
  transition={{ type: "spring", stiffness: 300, damping: 20 }}
>
  {children}
</motion.div>
```

### 3D Tilt Card (on hover)
```tsx
function TiltCard({ children }) {
  const ref = useRef<HTMLDivElement>(null);

  const handleMouseMove = (e: React.MouseEvent) => {
    const rect = ref.current!.getBoundingClientRect();
    const x = (e.clientX - rect.left) / rect.width - 0.5;
    const y = (e.clientY - rect.top) / rect.height - 0.5;
    ref.current!.style.transform =
      `perspective(800px) rotateX(${y * -10}deg) rotateY(${x * 10}deg)`;
  };

  const handleMouseLeave = () => {
    ref.current!.style.transform = 'perspective(800px) rotateX(0) rotateY(0)';
  };

  return (
    <div
      ref={ref}
      onMouseMove={handleMouseMove}
      onMouseLeave={handleMouseLeave}
      style={{ transition: 'transform 0.1s ease' }}
    >
      {children}
    </div>
  );
}
```

---

## 5. Navigation

### Sticky Hide/Reveal Navbar
```tsx
"use client";
import { useState, useEffect } from "react";

export function Navbar() {
  const [hidden, setHidden] = useState(false);
  const [scrolled, setScrolled] = useState(false);

  useEffect(() => {
    let lastY = 0;
    const handler = () => {
      const y = window.scrollY;
      setHidden(y > lastY && y > 80); // hide on scroll down past 80px
      setScrolled(y > 20);
      lastY = y;
    };
    window.addEventListener("scroll", handler, { passive: true });
    return () => window.removeEventListener("scroll", handler);
  }, []);

  return (
    <nav className={`
      fixed top-0 inset-x-0 z-50 transition-all duration-300
      ${hidden ? '-translate-y-full' : 'translate-y-0'}
      ${scrolled ? 'glass shadow-md' : 'bg-transparent'}
    `}>
      {/* nav content */}
    </nav>
  );
}
```

### Mobile Menu (Full-Screen Overlay)
```tsx
<AnimatePresence>
  {isOpen && (
    <motion.div
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
      className="fixed inset-0 z-50 bg-warm-900 flex flex-col items-center justify-center"
    >
      {links.map((link, i) => (
        <motion.a
          key={link.href}
          href={link.href}
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: i * 0.1 }}
          className="text-4xl text-white py-4"
        >
          {link.label}
        </motion.a>
      ))}
    </motion.div>
  )}
</AnimatePresence>
```

---

## 6. Partner Logo Marquee

```tsx
function MarqueeLogos({ logos, speed = 30 }) {
  return (
    <div className="overflow-hidden group">
      <div
        className="flex gap-16 animate-marquee group-hover:[animation-play-state:paused]"
        style={{ '--speed': `${speed}s` } as React.CSSProperties}
      >
        {/* Duplicate for seamless loop */}
        {[...logos, ...logos].map((logo, i) => (
          <img
            key={i}
            src={logo.src}
            alt={logo.name}
            className="h-12 w-auto grayscale opacity-60 hover:grayscale-0 hover:opacity-100 transition-all duration-300"
          />
        ))}
      </div>
    </div>
  );
}
```

```css
@keyframes marquee {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}
.animate-marquee {
  animation: marquee var(--speed) linear infinite;
}
/* RTL: reverse direction */
[dir="rtl"] .animate-marquee {
  animation: marquee var(--speed) linear infinite reverse;
}
```

---

## 7. Stats Counter

```tsx
function CounterNumber({ target, suffix, duration = 2 }) {
  const ref = useRef<HTMLSpanElement>(null);
  const container = useRef<HTMLDivElement>(null);

  useGSAP(() => {
    const counter = { value: 0 };
    gsap.to(counter, {
      value: target,
      duration,
      ease: "power2.out",
      scrollTrigger: {
        trigger: container.current,
        start: "top 80%",
        toggleActions: "play none none none",
      },
      onUpdate: () => {
        ref.current!.textContent = Math.round(counter.value).toLocaleString();
      },
    });
  }, { scope: container });

  return (
    <div ref={container}>
      <span ref={ref} className="text-display font-bold">0</span>
      {suffix && <span className="text-h3 mr-2">{suffix}</span>}
    </div>
  );
}
```

---

## Trends to AVOID (2025-2026)

1. **Bento grid layouts** — Oversaturated, feels repetitive
2. **Heavy full-page animation sequences** — Performance cost, users skip them
3. **Over-polished AI-generated aesthetics** — Trend is toward deliberate imperfection and warmth
4. **Excessive parallax** — One or two layers max, not every element
5. **Auto-playing audio** — Still universally hated
6. **Skeleton screens for everything** — Only use where loading actually takes time
