# Animation Architecture — Next.js 15 App Router

## Dependencies

```bash
npm install gsap @gsap/react framer-motion lenis
```

As of 2025, GSAP (including ScrollTrigger, SplitText, all plugins) is completely free for all uses including commercial, following Webflow's acquisition of GreenSock.

---

## 1. GSAP Configuration (Centralized)

Create a single registration file. Never re-register plugins per component.

```ts
// lib/gsap-config.ts
"use client";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(ScrollTrigger, useGSAP);
ScrollTrigger.config({ limitCallbacks: true });

export { gsap, ScrollTrigger, useGSAP };
```

---

## 2. useGSAP Hook (The Correct Way)

`useGSAP` from `@gsap/react` replaces manual `useEffect` + `gsap.context()`. It auto-cleans all animations and ScrollTriggers on unmount.

```tsx
"use client";
import { useRef } from "react";
import { gsap, ScrollTrigger, useGSAP } from "@/lib/gsap-config";

export function AnimatedSection() {
  const container = useRef<HTMLDivElement>(null);

  useGSAP(
    () => {
      // Selector text is scoped to container descendants only
      gsap.from(".fade-up", {
        y: 60,
        opacity: 0,
        duration: 0.8,
        stagger: 0.15,
        ease: "power3.out",
        scrollTrigger: {
          trigger: container.current,
          start: "top 80%",
          end: "bottom 20%",
          toggleActions: "play none none reverse",
        },
      });

      ScrollTrigger.refresh();
    },
    { scope: container }
  );

  return (
    <div ref={container}>
      <h2 className="fade-up">Title</h2>
      <p className="fade-up">Content</p>
    </div>
  );
}
```

### contextSafe for Event-Driven Animations

Animations created outside the `useGSAP` callback (in click handlers, timeouts, etc.) must use `contextSafe` to be tracked for cleanup:

```tsx
const { contextSafe } = useGSAP({ scope: container });

const handleClick = contextSafe(() => {
  gsap.to(".box", { rotation: 360, duration: 0.6 });
});
```

---

## 3. Lenis Smooth Scroll Provider

The old `@studio-freight/lenis` is deprecated. Use `lenis` directly.

```tsx
// components/providers/lenis-provider.tsx
"use client";

import { createContext, useContext, useEffect, useState } from "react";
import Lenis from "lenis";

const LenisContext = createContext<Lenis | null>(null);

export function LenisProvider({ children }: { children: React.ReactNode }) {
  const [lenis, setLenis] = useState<Lenis | null>(null);

  useEffect(() => {
    const instance = new Lenis({
      autoRaf: false,   // we drive it from GSAP ticker for tighter sync
      duration: 1.2,
      easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
      syncTouch: false, // better mobile performance
    });
    setLenis(instance);
    return () => {
      instance.destroy();
      setLenis(null);
    };
  }, []);

  return (
    <LenisContext.Provider value={lenis}>{children}</LenisContext.Provider>
  );
}

export function useLenis() {
  return useContext(LenisContext);
}
```

### Required CSS

```css
/* globals.css */
html.lenis, html.lenis body {
  height: auto;
}
.lenis.lenis-smooth {
  scroll-behavior: auto !important;
}
```

### Lenis ↔ GSAP ScrollTrigger Bridge

Critical: without this bridge, ScrollTrigger won't know about Lenis's virtual scroll position.

```tsx
// components/providers/scroll-bridge.tsx
"use client";

import { useEffect } from "react";
import { gsap, ScrollTrigger } from "@/lib/gsap-config";
import { useLenis } from "./lenis-provider";

export function ScrollBridge({ children }: { children: React.ReactNode }) {
  const lenis = useLenis();

  useEffect(() => {
    if (!lenis) return;

    lenis.on("scroll", ScrollTrigger.update);

    const update = (time: number) => {
      lenis.raf(time * 1000);
    };
    gsap.ticker.add(update);
    gsap.ticker.lagSmoothing(0);

    return () => {
      lenis.off("scroll", ScrollTrigger.update);
      gsap.ticker.remove(update);
    };
  }, [lenis]);

  return <>{children}</>;
}
```

### Lenis Route Change Handler

Reset scroll position on navigation:

```tsx
"use client";
import { usePathname } from "next/navigation";
import { useEffect } from "react";
import { useLenis } from "./lenis-provider";

export function LenisRouteHandler() {
  const lenis = useLenis();
  const pathname = usePathname();

  useEffect(() => {
    if (!lenis) return;
    lenis.scrollTo(0, { immediate: true });
  }, [pathname, lenis]);

  return null;
}
```

Use `data-lenis-prevent` attribute on elements that need native scroll (modals, dropdowns).

---

## 4. Page Transitions with Framer Motion

The App Router unmounts old pages immediately on navigation, breaking exit animations. The FrozenRouter pattern preserves the previous router context during exit.

```tsx
// components/page-transition.tsx
"use client";

import { AnimatePresence, motion } from "framer-motion";
import { useSelectedLayoutSegment } from "next/navigation";
import { LayoutRouterContext } from "next/dist/shared/lib/app-router-context.shared-runtime";
import { useContext, useEffect, useRef } from "react";

function usePreviousValue<T>(value: T): T | undefined {
  const ref = useRef<T>();
  useEffect(() => {
    ref.current = value;
    return () => { ref.current = undefined; };
  });
  return ref.current;
}

function FrozenRouter({ children }: { children: React.ReactNode }) {
  const context = useContext(LayoutRouterContext);
  const prevContext = usePreviousValue(context) || null;
  const segment = useSelectedLayoutSegment();
  const prevSegment = usePreviousValue(segment);

  const changed =
    segment !== prevSegment &&
    segment !== undefined &&
    prevSegment !== undefined;

  return (
    <LayoutRouterContext.Provider value={changed ? prevContext : context}>
      {children}
    </LayoutRouterContext.Provider>
  );
}

export function PageTransition({
  children,
  className,
}: {
  children: React.ReactNode;
  className?: string;
}) {
  const segment = useSelectedLayoutSegment();

  return (
    <AnimatePresence mode="wait" initial={false}>
      <motion.div
        key={segment}
        className={className}
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -20 }}
        transition={{ duration: 0.3, ease: [0.4, 0, 0.2, 1] }}
      >
        <FrozenRouter>{children}</FrozenRouter>
      </motion.div>
    </AnimatePresence>
  );
}
```

**Caveat:** This imports `LayoutRouterContext` from Next.js internals. Pin your Next.js version and test on upgrades.

### Alternative: GSAP TransitionLink

For GSAP-driven exit animations, create a custom Link that plays animation before navigating:

```tsx
"use client";
import { useRouter } from "next/navigation";
import { gsap } from "@/lib/gsap-config";

export function TransitionLink({
  href,
  children,
  ...props
}: {
  href: string;
  children: React.ReactNode;
} & React.AnchorHTMLAttributes<HTMLAnchorElement>) {
  const router = useRouter();

  const handleClick = (e: React.MouseEvent) => {
    e.preventDefault();
    gsap.timeline({ onComplete: () => router.push(href) })
      .to("main", { opacity: 0, y: -20, duration: 0.3 });
  };

  return <a href={href} onClick={handleClick} {...props}>{children}</a>;
}
```

### Alternative: Native View Transitions API (Lightest)

```js
// next.config.js
module.exports = {
  experimental: {
    viewTransition: true,
  },
};
```

Supported in Chrome 111+, Safari 18+, Firefox 126+. Zero-library page transitions with cross-fade and morph effects. Use `view-transition-name` CSS property for element-level morph between pages.

---

## 5. Motion Provider (Accessibility + Bundle Size)

```tsx
// components/providers/motion-provider.tsx
"use client";

import { LazyMotion, domAnimation, MotionConfig } from "framer-motion";

export function MotionProvider({ children }: { children: React.ReactNode }) {
  return (
    <MotionConfig reducedMotion="user">
      <LazyMotion features={domAnimation} strict>
        {children}
      </LazyMotion>
    </MotionConfig>
  );
}
```

- `reducedMotion="user"` — automatically disables transform/layout animations when OS preference is set, preserves opacity/color.
- `LazyMotion` with `domAnimation` — 17KB vs 32KB for `domMax`. Use `m.div` instead of `motion.div` inside LazyMotion.
- Only use `domMax` if you need layout animations or drag.

### GSAP Reduced Motion Check

```ts
// In your scroll bridge or app initialization
if (typeof window !== 'undefined') {
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if (prefersReduced) {
    gsap.globalTimeline.timeScale(0);
    // Or skip GSAP setup entirely
  }
}
```

---

## 6. SSR Safety Rules

1. **All animation components must be Client Components** (`"use client"`).
2. **Never read `window`, `document`, `localStorage` during render**. Only in `useEffect` / `useGSAP`.
3. **Use `initial={false}`** on AnimatePresence for no entrance animation on first load.
4. **Content is always in the SSR HTML**. Animation components wrap content, never generate it.

### Hydration-Safe Pattern

```tsx
"use client";
import { useState, useEffect } from "react";
import { m } from "framer-motion";

export function HeroAnimation({ children }: { children: React.ReactNode }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);

  return (
    <m.div
      initial={{ opacity: 0, y: 30 }}
      animate={mounted ? { opacity: 1, y: 0 } : false}
      transition={{ duration: 0.6, ease: "easeOut" }}
    >
      {children}
    </m.div>
  );
}
```

### Dynamic Import for Heavy Components

```tsx
import dynamic from "next/dynamic";
const ParticleBackground = dynamic(
  () => import("@/components/particle-background"),
  { ssr: false }
);
```

---

## 7. Complete Layout Assembly

```tsx
// app/layout.tsx
import { MotionProvider } from "@/components/providers/motion-provider";
import { LenisProvider } from "@/components/providers/lenis-provider";
import { ScrollBridge } from "@/components/providers/scroll-bridge";
import { LenisRouteHandler } from "@/components/providers/lenis-route-handler";
import { PageTransition } from "@/components/page-transition";
import { Navbar } from "@/components/navbar";
import { Footer } from "@/components/footer";
import "lenis/dist/lenis.css";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <MotionProvider>
          <LenisProvider>
            <ScrollBridge>
              <LenisRouteHandler />
              <Navbar />
              <PageTransition className="min-h-screen">
                {children}
              </PageTransition>
              <Footer />
            </ScrollBridge>
          </LenisProvider>
        </MotionProvider>
      </body>
    </html>
  );
}
```

---

## 8. Bundle Strategy

```
Critical path (loaded immediately):
  Next.js runtime
  LazyMotion (domAnimation) ........... 17 KB gzipped
  Lenis ................................ 5 KB gzipped
  App CSS (Tailwind, purged) .......... ~10 KB gzipped

Deferred (loaded after first paint via dynamic import):
  GSAP core + ScrollTrigger ........... 23 KB gzipped
  SplitText plugin .................... 5 KB gzipped
  Heavy animation components .......... varies
```

Load GSAP lazily — it's only needed when the user starts scrolling:

```tsx
"use client";
import { useEffect, useState } from "react";

export function useGSAPLazy() {
  const [loaded, setLoaded] = useState(false);

  useEffect(() => {
    import("@/lib/gsap-config").then(() => setLoaded(true));
  }, []);

  return loaded;
}
```
