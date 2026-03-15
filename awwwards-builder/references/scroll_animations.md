# Scroll Animations — GSAP ScrollTrigger Complete Reference

## ScrollTrigger Fundamentals

### Basic Reveal

```ts
gsap.from(".element", {
  y: 60,
  opacity: 0,
  duration: 0.8,
  ease: "power3.out",
  scrollTrigger: {
    trigger: ".element",        // element that triggers animation
    start: "top 80%",           // trigger top hits 80% of viewport
    end: "bottom 20%",          // trigger bottom hits 20% of viewport
    toggleActions: "play none none reverse",
    // onEnter onLeave onEnterBack onLeaveBack
  },
});
```

### toggleActions Values
- `"play"` — play forward
- `"pause"` — pause
- `"resume"` — resume from paused
- `"reverse"` — play backward
- `"restart"` — jump to start and play
- `"reset"` — jump to start without playing
- `"complete"` — jump to end
- `"none"` — do nothing

Common patterns:
- `"play none none reverse"` — play in, reverse out (most natural)
- `"play none none none"` — play once, never reverse
- `"restart none none reverse"` — replay every time

### Scrub (Tied to Scroll Position)

```ts
gsap.to(".parallax-layer", {
  y: 200,
  ease: "none",
  scrollTrigger: {
    trigger: ".section",
    start: "top bottom",
    end: "bottom top",
    scrub: true,         // directly tied to scroll (instant)
    // scrub: 1,         // 1 second smoothing between scroll and animation
  },
});
```

---

## Batch Reveals (Cards, Lists)

Most performant way to reveal many elements:

```ts
ScrollTrigger.batch(".card", {
  onEnter: (elements) => {
    gsap.to(elements, {
      opacity: 1,
      y: 0,
      stagger: 0.15,
      duration: 0.6,
      ease: "power2.out",
    });
  },
  start: "top 90%",
});

// Set initial state
gsap.set(".card", { opacity: 0, y: 40 });
```

**Why batch over individual ScrollTriggers**: One ScrollTrigger instance manages all elements. Much more performant for 20+ elements.

---

## Parallax Layers

### Simple Image Parallax

```tsx
function ParallaxImage({ src, alt, speed = 0.3 }) {
  const container = useRef(null);

  useGSAP(() => {
    gsap.to(".parallax-img", {
      y: () => speed * 200,
      ease: "none",
      scrollTrigger: {
        trigger: container.current,
        start: "top bottom",
        end: "bottom top",
        scrub: true,
      },
    });
  }, { scope: container });

  return (
    <div ref={container} className="overflow-hidden">
      <img
        src={src}
        alt={alt}
        className="parallax-img w-full scale-[1.2]" // extra height for movement
      />
    </div>
  );
}
```

### Multi-Speed Layer Parallax

```ts
document.querySelectorAll('[data-parallax]').forEach((layer) => {
  const speed = parseFloat(layer.dataset.parallax || '0.5');
  gsap.to(layer, {
    y: () => speed * ScrollTrigger.maxScroll(window) * 0.1,
    ease: "none",
    scrollTrigger: {
      trigger: layer.closest('section'),
      start: "top bottom",
      end: "bottom top",
      scrub: true,
    },
  });
});
```

Usage: `<div data-parallax="0.3">Slow</div>` `<div data-parallax="0.8">Fast</div>`

---

## Horizontal Scroll Sections

```ts
const track = document.querySelector('.horizontal-track');
const trackWidth = track.scrollWidth;

gsap.to(track, {
  x: () => -(trackWidth - window.innerWidth),
  ease: "none",
  scrollTrigger: {
    trigger: ".horizontal-container",
    pin: true,                    // pin the container while scrolling
    start: "top top",
    end: () => `+=${trackWidth}`, // scroll distance = track width
    scrub: 1,
    invalidateOnRefresh: true,    // recalculate on resize
  },
});
```

```html
<div class="horizontal-container h-screen overflow-hidden">
  <div class="horizontal-track flex h-full">
    <div class="panel w-screen h-full flex-shrink-0">Panel 1</div>
    <div class="panel w-screen h-full flex-shrink-0">Panel 2</div>
    <div class="panel w-screen h-full flex-shrink-0">Panel 3</div>
  </div>
</div>
```

---

## Pinned Storytelling Sections

Content changes while section stays pinned:

```ts
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: ".story-section",
    pin: true,
    start: "top top",
    end: "+=3000",     // 3000px of scroll for this pinned section
    scrub: 1,
  },
});

tl.from(".step-1", { opacity: 0, y: 50 })
  .to(".step-1", { opacity: 0, y: -50 }, "+=0.3")
  .from(".step-2", { opacity: 0, y: 50 })
  .to(".step-2", { opacity: 0, y: -50 }, "+=0.3")
  .from(".step-3", { opacity: 0, y: 50 });
```

---

## Reading Progress Bar

```tsx
"use client";
import { useGSAP, gsap, ScrollTrigger } from "@/lib/gsap-config";
import { useRef } from "react";

function ReadingProgress() {
  const bar = useRef<HTMLDivElement>(null);

  useGSAP(() => {
    gsap.to(bar.current, {
      scaleX: 1,
      ease: "none",
      scrollTrigger: {
        trigger: "article",
        start: "top top",
        end: "bottom bottom",
        scrub: true,
      },
    });
  });

  return (
    <div
      ref={bar}
      className="fixed top-0 left-0 right-0 h-1 bg-green-500 origin-left z-50"
      style={{ transform: "scaleX(0)" }}
    />
  );
}
```

---

## Section Background Color Transition

Smoothly transition page background as user scrolls between sections:

```ts
const sections = gsap.utils.toArray<HTMLElement>('.color-section');

sections.forEach((section) => {
  const bg = section.dataset.bg; // e.g., data-bg="#1a1a16"
  const text = section.dataset.text; // e.g., data-text="#fafaf8"

  gsap.to("body", {
    backgroundColor: bg,
    color: text,
    scrollTrigger: {
      trigger: section,
      start: "top 60%",
      end: "top 20%",
      scrub: true,
    },
  });
});
```

---

## SVG Path Draw on Scroll

```ts
const path = document.querySelector('.draw-path');
const pathLength = path.getTotalLength();

gsap.set(path, {
  strokeDasharray: pathLength,
  strokeDashoffset: pathLength,
});

gsap.to(path, {
  strokeDashoffset: 0,
  ease: "none",
  scrollTrigger: {
    trigger: path,
    start: "top 80%",
    end: "bottom 40%",
    scrub: true,
  },
});
```

---

## Responsive Scroll Animations

Different behavior on mobile vs desktop:

```ts
gsap.matchMedia().add(
  {
    isDesktop: "(min-width: 1024px)",
    isMobile: "(max-width: 1023px)",
  },
  (context) => {
    const { isDesktop } = context.conditions!;

    if (isDesktop) {
      // Parallax and pinning only on desktop
      gsap.to(".hero-image", {
        y: 200,
        scrollTrigger: {
          trigger: ".hero",
          scrub: true,
          pin: true,
        },
      });
    } else {
      // Simple fade only on mobile
      gsap.from(".hero-image", {
        opacity: 0,
        scrollTrigger: {
          trigger: ".hero",
          start: "top 80%",
          toggleActions: "play none none none",
        },
      });
    }

    // Returned cleanup runs when media query no longer matches
    return () => {
      // gsap.context handles this automatically via useGSAP
    };
  }
);
```

---

## ScrollTrigger Refresh Timing

Call `ScrollTrigger.refresh()` after:
- Images load (layout shifts)
- Dynamic content renders
- Fonts load (text reflow)
- Route changes in SPA

```ts
// After images
window.addEventListener("load", () => ScrollTrigger.refresh());

// After fonts
document.fonts.ready.then(() => ScrollTrigger.refresh());

// After Next.js route change
useEffect(() => {
  ScrollTrigger.refresh();
}, [pathname]);
```

---

## Performance Tips

1. **Limit ScrollTriggers**: Use `ScrollTrigger.batch()` for many elements instead of individual triggers
2. **Use `scrub` carefully**: `scrub: true` is cheaper than `scrub: 0.5` (smoothing adds computation)
3. **Avoid animating layout properties**: Stick to `transform` and `opacity` (GPU-composited)
4. **Use `will-change` sparingly**: Only on elements about to animate, remove after
5. **Set `limitCallbacks: true`** in ScrollTrigger config
6. **Disable on mobile**: Use `gsap.matchMedia()` to skip heavy animations on small screens
7. **Lazy load GSAP**: Dynamic import after first paint if not needed immediately
