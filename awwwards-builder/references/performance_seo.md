# Performance & SEO — Animations That Don't Kill Your Score

## Performance Budget

| Metric | Target | Why |
|--------|--------|-----|
| LCP (Largest Contentful Paint) | < 2.5s | Hero must render fast — defer animation libs |
| FID (First Input Delay) | < 100ms | Keep main thread free during initial load |
| CLS (Cumulative Layout Shift) | < 0.1 | Reserve dimensions, no animation-caused shifts |
| Total JS (gzipped) | < 150 KB | LazyMotion (17KB) + GSAP (23KB) + app |
| Lighthouse (mobile) | 95+ | Test with throttling |

---

## Bundle Strategy

### Critical Path (loaded immediately)
```
Next.js runtime ..................... ~80 KB gzipped
LazyMotion (domAnimation) ........... 17 KB gzipped
Lenis ................................ 5 KB gzipped
App CSS (Tailwind, purged) .......... ~10 KB gzipped
```

### Deferred (loaded after first paint)
```
GSAP core + ScrollTrigger ........... 23 KB gzipped
SplitText plugin .................... 5 KB gzipped
Heavy animation components .......... varies
```

### How to Defer GSAP

```tsx
"use client";
import { useEffect, useState } from "react";

export function useGSAPLazy() {
  const [ready, setReady] = useState(false);

  useEffect(() => {
    // Only load GSAP when user starts scrolling or after 2s
    const load = () => {
      import("@/lib/gsap-config").then(() => setReady(true));
      window.removeEventListener("scroll", load);
    };

    window.addEventListener("scroll", load, { once: true, passive: true });
    const timeout = setTimeout(load, 2000); // fallback

    return () => {
      window.removeEventListener("scroll", load);
      clearTimeout(timeout);
    };
  }, []);

  return ready;
}
```

### LazyMotion (Framer Motion)

```tsx
import { LazyMotion, domAnimation } from "framer-motion";

// Use m.div instead of motion.div inside LazyMotion
import { m } from "framer-motion";

export function MotionProvider({ children }) {
  return (
    <LazyMotion features={domAnimation} strict>
      {children}
    </LazyMotion>
  );
}
```

- `domAnimation`: 17 KB — covers most use cases (opacity, transforms, springs, AnimatePresence)
- `domMax`: 32 KB — adds layout animations, drag, shared layout. Only use if needed.

---

## SSR-First Content Rendering

### The Golden Rule

**All text content lives in Server Components. Animation components wrap content, never generate it.**

```tsx
// page.tsx — Server Component (crawlable, in initial HTML)
export default function HomePage() {
  return (
    <main>
      <section>
        <h1>Award Winning Design</h1>          {/* In SSR HTML */}
        <p>This content is always crawlable</p> {/* In SSR HTML */}
      </section>
      <AnimatedStats>                            {/* Client wrapper */}
        <StatCard value={500} label="Users" />   {/* Content in HTML */}
        <StatCard value={99} label="Score" />     {/* Content in HTML */}
      </AnimatedStats>
    </main>
  );
}
```

```tsx
// AnimatedStats.tsx — Client Component (adds animation only)
"use client";
export function AnimatedStats({ children }) {
  const ref = useRef(null);
  useGSAP(() => {
    gsap.from(".stat-card", {
      y: 40, opacity: 0, stagger: 0.15,
      scrollTrigger: { trigger: ref.current, start: "top 80%" },
    });
  }, { scope: ref });

  return <div ref={ref}>{children}</div>;
}
```

### What Crawlers See

Google's crawler renders JavaScript, but:
1. Initial HTML is crawled first (before JS execution)
2. Content hidden behind `display: none` or `opacity: 0` (set by JS) may be deprioritized
3. Content loaded via client-side fetch is crawled later (and may be missed)

### Progressive Enhancement CSS Pattern

```css
/* Default: content is visible (for SSR, crawlers, no-JS) */
.reveal-element {
  opacity: 1;
  transform: translateY(0);
}

/* After JS loads: set initial hidden state for animation */
.js-loaded .reveal-element {
  opacity: 0;
  transform: translateY(50px);
}
```

```tsx
// Set .js-loaded class after hydration
useEffect(() => {
  document.documentElement.classList.add('js-loaded');
}, []);
```

This way:
- Crawlers see fully visible content
- No-JS users see fully visible content
- JS users get the animated reveal experience

---

## Image Optimization

### next/image (Always Use This)

```tsx
import Image from "next/image";

<Image
  src="/hero.jpg"
  alt="Descriptive alt text"
  width={1200}
  height={630}
  priority              // For above-the-fold images (hero)
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 1200px"
  className="object-cover"
/>
```

- Automatically serves WebP/AVIF
- Generates responsive srcset
- Lazy loads by default (disable with `priority` for hero)
- Prevents CLS with width/height attributes

### For Animated Images (Parallax)

```tsx
// Wrap next/image in overflow-hidden container
<div className="overflow-hidden">
  <motion.div style={{ y: parallaxY }}> {/* or GSAP-driven */}
    <Image
      src="/photo.jpg"
      alt="..."
      width={1200}
      height={800}
      className="scale-[1.2]" // extra height for parallax movement
    />
  </motion.div>
</div>
```

---

## Font Loading

```tsx
// app/layout.tsx — next/font handles optimal loading
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",      // Show fallback font immediately, swap when loaded
  variable: "--font-sans",
});

// For Hebrew:
import { Heebo } from "next/font/google";

const heebo = Heebo({
  subsets: ["hebrew", "latin"],
  display: "swap",
  variable: "--font-heading",
});
```

- `next/font` self-hosts fonts (no external requests)
- `display: "swap"` prevents invisible text during load
- Variable fonts = one file for all weights

---

## JSON-LD Structured Data

Always render server-side for crawlers:

```tsx
// components/structured-data.tsx (Server Component)
export function OrganizationSchema() {
  const schema = {
    "@context": "https://schema.org",
    "@type": "Organization",
    name: "Your Company",
    url: "https://example.com",
    logo: "https://example.com/logo.png",
    description: "...",
    contactPoint: {
      "@type": "ContactPoint",
      email: "contact@example.com",
    },
  };

  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(schema) }}
    />
  );
}
```

Common schemas for awwwards sites:
- `Organization` — homepage
- `Person` — team/profile pages
- `Article` — blog posts
- `BreadcrumbList` — all inner pages
- `FAQPage` — FAQ sections
- `WebSite` with `SearchAction` — if you have site search

---

## Core Web Vitals Protection During Animation

### Avoid Layout Shifts from Animations

```tsx
// BAD: Animating height/width causes layout shift
gsap.from(".card", { height: 0 }); // CLS!

// GOOD: Use transform and opacity only
gsap.from(".card", { y: 40, opacity: 0 }); // No layout shift
```

### Avoid LCP Delay

```tsx
// BAD: Hero text hidden by animation, delays LCP
<h1 style={{ opacity: 0 }}>Title</h1> // LCP counts this as not painted

// GOOD: Text is visible in SSR, animation starts after hydration
<h1>Title</h1> // LCP counts this immediately
// Then useEffect/useGSAP adds the animation
```

### will-change Usage

```css
/* GOOD: Apply before animation, auto-remove */
.about-to-animate {
  will-change: transform, opacity;
}

/* BAD: Apply to everything permanently */
* {
  will-change: transform; /* Creates too many GPU layers */
}
```

GSAP handles this automatically via `force3D: true` (default).

---

## Animation & SEO Checklist

- [ ] All heading tags (h1-h6) are in Server Components and in the initial HTML
- [ ] All images have descriptive `alt` text
- [ ] JSON-LD structured data is server-rendered
- [ ] `<title>` and `<meta description>` are set per page
- [ ] Content is visible without JavaScript (check with JS disabled)
- [ ] No important content behind `display: none` that requires JS to show
- [ ] Fonts use `display: swap` and are self-hosted via `next/font`
- [ ] Hero images use `priority` prop on `next/image`
- [ ] Dynamic sitemap.xml is generated
- [ ] robots.txt allows crawling
- [ ] Open Graph tags and Twitter cards are set
- [ ] GSAP animations only animate `transform` and `opacity`
- [ ] No CLS from animation setup (initial state matches SSR output)
- [ ] Animation libraries are deferred or lazy-loaded
