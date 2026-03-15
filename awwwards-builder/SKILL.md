---
name: awwwards-builder
description: Build award-winning websites with stunning animations, modern design patterns, and production-grade performance. Covers GSAP ScrollTrigger, Framer Motion, Lenis smooth scroll, page transitions, parallax, glassmorphism, kinetic typography, micro-interactions, and SEO-safe progressive enhancement. Use when building visually impressive sites, adding scroll animations, creating page transitions, designing hero sections, or implementing awwwards-level UI polish on Next.js / React projects.
---

# Awwwards Website Builder

Expert skill for building visually stunning, award-worthy websites using Next.js, GSAP, Framer Motion, and Lenis. Every technique is production-tested, accessible, SEO-safe, and performant.

## When To Use This Skill

- Building a new site that needs to look visually impressive
- Adding scroll-driven animations to an existing site
- Implementing page transitions in Next.js App Router
- Creating hero sections, parallax effects, or kinetic typography
- Designing section backgrounds (gradients, grain, glassmorphism)
- Adding micro-interactions (magnetic buttons, cursor followers, hover effects)
- Reviewing animation code for performance and accessibility
- Planning animation architecture for a project

## Quick Reference: Library Responsibilities

| Use Case | Use This |
|---|---|
| Page transitions (enter/exit) | Framer Motion `AnimatePresence` |
| Scroll-triggered reveals | GSAP `ScrollTrigger` |
| Parallax, pinning, scrub | GSAP `ScrollTrigger` |
| Smooth scroll | Lenis |
| Hover, tap, drag interactions | Framer Motion |
| Layout/shared element animations | Framer Motion `layoutId` |
| Complex multi-step timelines | GSAP `gsap.timeline()` |
| SVG morphing, path draw | GSAP |
| Number counters | GSAP |
| Text splitting (per-char/word) | GSAP SplitText |
| Simple entrance animations | Framer Motion |

**CRITICAL RULE: Never animate the same CSS property on the same DOM element with both GSAP and Framer Motion. They use separate animation loops and will fight.**

---

## Architecture: Animation Provider Stack

For Next.js 15 App Router, set up providers in this order:

```tsx
// app/layout.tsx (Server Component)
<html dir="ltr" lang="en">
  <body>
    <MotionProvider>           {/* MotionConfig + LazyMotion */}
      <LenisProvider>          {/* Smooth scroll instance */}
        <ScrollBridge>         {/* Lenis ↔ GSAP sync */}
          <Navbar />
          <PageTransition>     {/* AnimatePresence + FrozenRouter */}
            {children}         {/* Server Components = crawlable */}
          </PageTransition>
          <CursorFollower />   {/* Desktop only */}
          <Footer />
        </ScrollBridge>
      </LenisProvider>
    </MotionProvider>
  </body>
</html>
```

All animation providers are Client Components. Page content remains Server Components for SEO.

---

## Reference Documentation

Comprehensive guides are available in the `references/` directory:

### Animation Architecture
Full guide: `references/animation_architecture.md`
- GSAP + Framer Motion provider setup for Next.js App Router
- Lenis smooth scroll integration with ScrollTrigger
- FrozenRouter pattern for page transitions
- SSR-safe animation patterns (no hydration mismatch)
- `prefers-reduced-motion` accessibility
- Bundle optimization (LazyMotion, dynamic imports)
- GSAP `useGSAP` hook patterns with scope and contextSafe

### Design Patterns
Full guide: `references/design_patterns.md`
- Typography: fluid scales, kinetic text, split-text reveals
- Hero sections: split layouts, video backgrounds, mesh gradients
- Section backgrounds: gradients, grain textures, glassmorphism, wave dividers
- Color theory: gradient trends, chromatic effects, dark sections
- Card patterns: glass cards, 3D tilt, hover lifts
- Navigation: sticky hide/reveal, hamburger animations, mega menus
- Partner logos: infinite marquee with grayscale→color hover
- Stats counters: number count-up on scroll

### Scroll Animations
Full guide: `references/scroll_animations.md`
- ScrollTrigger fundamentals (trigger, start, end, toggleActions, scrub)
- Batch reveals for card grids
- Parallax layers (multi-speed)
- Horizontal scroll sections
- Pinned storytelling sequences
- Reading progress bars
- Section background color transitions on scroll
- Responsive animations (desktop vs mobile via `gsap.matchMedia`)
- RTL direction handling for scroll animations

### Micro-Interactions
Full guide: `references/micro_interactions.md`
- Magnetic buttons (cursor attraction with elastic snapback)
- Custom cursor follower (morph on interactive elements)
- Hover effects (diagonal wipe, underline slide, card lift)
- Form interactions (floating labels, input focus animations)
- Success states (confetti, checkmark draw)
- Button ripple effects
- Loading skeletons with shimmer
- Tooltip animations

### Performance & SEO
Full guide: `references/performance_seo.md`
- Performance budget targets (LCP, CLS, FID)
- Bundle size strategy (critical path vs deferred)
- SSR-first content rendering
- Progressive enhancement (content visible without JS)
- JSON-LD structured data patterns
- Image optimization with next/image
- Font loading strategy (next/font, display: swap)
- Core Web Vitals protection while animating

### RTL & Internationalization
Full guide: `references/rtl_animations.md`
- CSS logical properties for layout
- Animation direction multiplier pattern
- RTL-aware slide/reveal directions
- Hebrew typography best practices
- Mirroring rules (what to flip, what not to flip)

---

## Reusable Component Library

When building awwwards sites, create these reusable components:

### `<RevealOnScroll>` — GSAP ScrollTrigger
Wraps any content, reveals when scrolled into viewport.
```tsx
<RevealOnScroll direction="up" delay={0.1} stagger={0.15}>
  <h2>Title</h2>
  <p>Content</p>
</RevealOnScroll>
```

### `<ParallaxImage>` — GSAP ScrollTrigger
Image that moves at a different speed than scroll.
```tsx
<ParallaxImage src="/hero.jpg" alt="..." speed={0.3} />
```

### `<MagneticButton>` — Framer Motion
Button that attracts toward cursor within radius.
```tsx
<MagneticButton>Click Me</MagneticButton>
```

### `<SplitTextReveal>` — GSAP SplitText
Per-word or per-character staggered text reveal.
```tsx
<SplitTextReveal as="h1" trigger="scroll">Award Winning</SplitTextReveal>
```

### `<CounterNumber>` — GSAP
Animated number counter on scroll.
```tsx
<CounterNumber target={500} suffix="+" trigger="scroll" />
```

### `<MarqueeLogos>` — CSS
Infinite horizontal scroll of logos.
```tsx
<MarqueeLogos items={logos} speed={30} pauseOnHover />
```

### `<GlassCard>` — CSS + Framer Motion
Glassmorphism card with hover animations.
```tsx
<GlassCard hover="lift">{children}</GlassCard>
```

### `<PageTransition>` — Framer Motion
AnimatePresence wrapper with FrozenRouter for App Router.
```tsx
<PageTransition>{children}</PageTransition>
```

---

## Performance Checklist

Before shipping, verify:

- [ ] **LCP < 2.5s** — Hero content server-rendered, fonts preloaded
- [ ] **CLS < 0.1** — Image dimensions reserved, no layout shifts from animations
- [ ] **Total JS < 150KB gzipped** — LazyMotion (17KB) + GSAP (23KB) + app code
- [ ] **Lighthouse 95+** — Run on mobile throttling
- [ ] **Reduced motion** — `MotionConfig reducedMotion="user"` + GSAP check
- [ ] **No content hidden** — All text in SSR HTML, animations are enhancement only
- [ ] **Fonts loaded** — `next/font` with `display: swap`
- [ ] **Images optimized** — `next/image` with WebP/AVIF
- [ ] **GSAP cleanup** — Every `useGSAP` has proper scope and auto-reverts
- [ ] **No layout thrashing** — Only animate `transform` and `opacity` (GPU-composited)
