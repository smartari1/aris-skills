# Micro-Interactions — Complete Reference

## 1. Magnetic Button

Button moves toward cursor when hovering nearby, snaps back elastically on leave.

```tsx
"use client";
import { useRef, useState } from "react";
import { motion, useMotionValue, useSpring } from "framer-motion";

export function MagneticButton({
  children,
  className,
  strength = 0.3,
}: {
  children: React.ReactNode;
  className?: string;
  strength?: number;
}) {
  const ref = useRef<HTMLButtonElement>(null);
  const x = useMotionValue(0);
  const y = useMotionValue(0);

  const springX = useSpring(x, { stiffness: 300, damping: 20 });
  const springY = useSpring(y, { stiffness: 300, damping: 20 });

  const handleMouseMove = (e: React.MouseEvent) => {
    const rect = ref.current!.getBoundingClientRect();
    const centerX = rect.left + rect.width / 2;
    const centerY = rect.top + rect.height / 2;
    x.set((e.clientX - centerX) * strength);
    y.set((e.clientY - centerY) * strength);
  };

  const handleMouseLeave = () => {
    x.set(0);
    y.set(0);
  };

  return (
    <motion.button
      ref={ref}
      className={className}
      style={{ x: springX, y: springY }}
      onMouseMove={handleMouseMove}
      onMouseLeave={handleMouseLeave}
    >
      {children}
    </motion.button>
  );
}
```

---

## 2. Custom Cursor Follower

Replace native cursor with branded visual that morphs on interactive elements.

```tsx
"use client";
import { useEffect, useRef, useState } from "react";
import { motion, useMotionValue, useSpring } from "framer-motion";

export function CursorFollower() {
  const cursorX = useMotionValue(0);
  const cursorY = useMotionValue(0);
  const [isHovering, setIsHovering] = useState(false);
  const [cursorText, setCursorText] = useState("");

  const springX = useSpring(cursorX, { stiffness: 500, damping: 28 });
  const springY = useSpring(cursorY, { stiffness: 500, damping: 28 });

  useEffect(() => {
    // Don't show on touch devices
    if (window.matchMedia("(pointer: coarse)").matches) return;

    const handleMove = (e: MouseEvent) => {
      cursorX.set(e.clientX);
      cursorY.set(e.clientY);
    };

    const handleEnter = (e: Event) => {
      const target = e.target as HTMLElement;
      setIsHovering(true);
      setCursorText(target.dataset.cursorText || "");
    };

    const handleLeave = () => {
      setIsHovering(false);
      setCursorText("");
    };

    window.addEventListener("mousemove", handleMove);

    // Auto-detect interactive elements
    const interactives = document.querySelectorAll(
      "a, button, [data-cursor], input, textarea, [role='button']"
    );
    interactives.forEach((el) => {
      el.addEventListener("mouseenter", handleEnter);
      el.addEventListener("mouseleave", handleLeave);
    });

    return () => {
      window.removeEventListener("mousemove", handleMove);
      interactives.forEach((el) => {
        el.removeEventListener("mouseenter", handleEnter);
        el.removeEventListener("mouseleave", handleLeave);
      });
    };
  }, []);

  // Only render on non-touch devices
  if (typeof window !== "undefined" &&
      window.matchMedia("(pointer: coarse)").matches) {
    return null;
  }

  return (
    <motion.div
      className="fixed top-0 left-0 pointer-events-none z-[9999] mix-blend-difference"
      style={{ x: springX, y: springY }}
    >
      <motion.div
        className="flex items-center justify-center rounded-full bg-white"
        animate={{
          width: isHovering ? 60 : 8,
          height: isHovering ? 60 : 8,
          marginLeft: isHovering ? -30 : -4,
          marginTop: isHovering ? -30 : -4,
        }}
        transition={{ type: "spring", stiffness: 300, damping: 20 }}
      >
        {cursorText && (
          <span className="text-xs font-medium text-black">
            {cursorText}
          </span>
        )}
      </motion.div>
    </motion.div>
  );
}
```

Usage: Add `data-cursor` to interactive elements, `data-cursor-text="View"` for labeled cursor.

**Important**: Hide native cursor when custom cursor is active:
```css
@media (pointer: fine) {
  * { cursor: none !important; }
}
```

---

## 3. Hover Effects

### Diagonal Background Wipe

```css
.btn-wipe {
  position: relative;
  overflow: hidden;
  transition: color 0.3s;
}
.btn-wipe::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--green-500);
  transform: translateX(-101%);
  transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}
.btn-wipe:hover::before {
  transform: translateX(0);
}
.btn-wipe:hover {
  color: white;
}
/* RTL: reverse direction */
[dir="rtl"] .btn-wipe::before {
  transform: translateX(101%);
}
[dir="rtl"] .btn-wipe:hover::before {
  transform: translateX(0);
}
```

### Underline Slide (for Links)

```css
.link-underline {
  position: relative;
}
.link-underline::after {
  content: '';
  position: absolute;
  bottom: -2px;
  right: 0; /* RTL: starts from right */
  width: 0;
  height: 2px;
  background: currentColor;
  transition: width 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
.link-underline:hover::after {
  width: 100%;
}
```

### Card Hover Lift

```tsx
<motion.div
  whileHover={{
    y: -8,
    boxShadow: "0 20px 60px rgba(0,0,0,0.12)",
  }}
  transition={{ type: "spring", stiffness: 400, damping: 25 }}
  className="rounded-xl p-6 bg-white shadow-md"
>
  {children}
</motion.div>
```

### Image Zoom on Card Hover

```tsx
<div className="group overflow-hidden rounded-xl">
  <img
    src={src}
    alt={alt}
    className="transition-transform duration-500 ease-out group-hover:scale-105"
  />
</div>
```

---

## 4. Form Interactions

### Floating Label

```tsx
function FloatingInput({ label, ...props }) {
  const [focused, setFocused] = useState(false);
  const [hasValue, setHasValue] = useState(false);

  return (
    <div className="relative">
      <input
        {...props}
        className="peer w-full border-b-2 border-warm-300 bg-transparent py-3 px-0 text-warm-900 outline-none transition-colors focus:border-green-500"
        onFocus={() => setFocused(true)}
        onBlur={(e) => {
          setFocused(false);
          setHasValue(e.target.value !== '');
        }}
      />
      <label
        className={`absolute right-0 transition-all duration-200 pointer-events-none ${
          focused || hasValue
            ? 'top-[-8px] text-xs text-green-500'
            : 'top-3 text-base text-warm-400'
        }`}
      >
        {label}
      </label>
    </div>
  );
}
```

### Input Focus Ring

```css
input:focus-visible {
  outline: none;
  box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.2);
  border-color: var(--green-500);
}
```

---

## 5. Success States

### Checkmark Draw Animation

```tsx
<motion.svg
  viewBox="0 0 50 50"
  className="w-16 h-16"
>
  <motion.circle
    cx="25" cy="25" r="20"
    fill="none"
    stroke="var(--green-500)"
    strokeWidth="2"
    initial={{ pathLength: 0 }}
    animate={{ pathLength: 1 }}
    transition={{ duration: 0.5 }}
  />
  <motion.path
    d="M14 27 L22 35 L37 18"
    fill="none"
    stroke="var(--green-500)"
    strokeWidth="3"
    strokeLinecap="round"
    strokeLinejoin="round"
    initial={{ pathLength: 0 }}
    animate={{ pathLength: 1 }}
    transition={{ duration: 0.3, delay: 0.5 }}
  />
</motion.svg>
```

---

## 6. Button Ripple Effect

```tsx
function RippleButton({ children, ...props }) {
  const [ripples, setRipples] = useState<{ x: number; y: number; id: number }[]>([]);

  const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    const rect = e.currentTarget.getBoundingClientRect();
    const ripple = {
      x: e.clientX - rect.left,
      y: e.clientY - rect.top,
      id: Date.now(),
    };
    setRipples((prev) => [...prev, ripple]);
    setTimeout(() => {
      setRipples((prev) => prev.filter((r) => r.id !== ripple.id));
    }, 600);
  };

  return (
    <button className="relative overflow-hidden" onClick={handleClick} {...props}>
      {ripples.map((ripple) => (
        <span
          key={ripple.id}
          className="absolute rounded-full bg-white/30 animate-ripple"
          style={{ left: ripple.x, top: ripple.y }}
        />
      ))}
      {children}
    </button>
  );
}
```

```css
@keyframes ripple {
  from {
    width: 0;
    height: 0;
    opacity: 0.5;
    transform: translate(-50%, -50%);
  }
  to {
    width: 300px;
    height: 300px;
    opacity: 0;
    transform: translate(-50%, -50%);
  }
}
.animate-ripple {
  animation: ripple 0.6s ease-out forwards;
}
```

---

## 7. Loading Skeleton with Shimmer

```css
.skeleton {
  background: linear-gradient(
    90deg,
    var(--warm-200) 0%,
    var(--warm-100) 50%,
    var(--warm-200) 100%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: 8px;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

---

## 8. Tooltip Animation

```tsx
<div className="group relative">
  <button>Hover me</button>
  <div className="
    absolute bottom-full left-1/2 -translate-x-1/2 mb-2
    px-3 py-1.5 rounded-lg bg-warm-900 text-white text-sm
    opacity-0 translate-y-2 pointer-events-none
    group-hover:opacity-100 group-hover:translate-y-0
    transition-all duration-200
  ">
    Tooltip text
    <div className="absolute top-full left-1/2 -translate-x-1/2 border-4 border-transparent border-t-warm-900" />
  </div>
</div>
```

---

## Golden Rules for Micro-Interactions

1. **200ms is the sweet spot** for hover transitions
2. **Only animate `transform` and `opacity`** — these are GPU-composited, everything else triggers layout
3. **Spring physics > linear easing** — Framer Motion springs feel more natural
4. **Don't animate everything** — Pick 3-5 key interactions per page
5. **Disable on mobile** — Touch interactions are fundamentally different from hover
6. **Respect `prefers-reduced-motion`** — Skip all non-essential animations
7. **Cursor effects are desktop-only** — Always check `(pointer: fine)` media query
