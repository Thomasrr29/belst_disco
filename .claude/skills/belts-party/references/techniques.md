# Techniques — Belts Party

Animation philosophy, interaction patterns, and engineering recipes. Every technique here has been validated against the 4 reference sites (Planetoño, Eventbrite Social Study, Museum of Money, DICH Fashion) and adapted to the Belts Party stack and audience.

---

## Animation Philosophy

**These sites don't animate for decoration. They animate to communicate emotion.**

- Planetoño: scrambled text → order = chaotic energy becoming focused
- DICH: preloader terminal text = you are entering a system
- Eventbrite: counters that grow = proof accumulating in real time
- MoMoney: 3D tilt on hover = tactile, physical, touchable

Every animation in Belts Party must have an **emotional reason**, not just a visual one. Ask before implementing: *what does this animation make the user feel?*

---

## Tool Decision Matrix

| Tool | Use For | Do Not Use For |
|------|---------|---------------|
| **GSAP ScrollTrigger** | Scroll-driven reveals, pin, parallax, scrub | Replacing CSS transitions on simple hover states |
| **Lenis** | Global smooth scroll inertia | Anything else — just initialize and forget |
| **Splitting.js** | Char/word-level text animations | Paragraph body text |
| **CSS transitions** | Hover states, color changes, simple transforms | Complex scroll-driven sequences |
| **requestAnimationFrame** | Counters, cursors, real-time values | Heavy computation |
| **IntersectionObserver** | Lightweight one-time triggers | Scroll-scrub effects (use GSAP for those) |
| **Mapbox GL JS** | Interactive map of Medellín venues | General maps — only for the venue map |
| **Three.js / WebGL** | ❌ NEVER — GPU-heavy, 3–6 week dev time, fails on mid-range Android |

---

## Core Animation Patterns

### 1. Scroll Reveal (standard entrance — every section)

Use GSAP ScrollTrigger instead of IntersectionObserver for precision and stagger control.

```js
gsap.from('.reveal', {
  y: 32,
  opacity: 0,
  duration: 0.9,
  ease: 'power3.out',
  stagger: 0.12,
  scrollTrigger: {
    trigger: '.reveal-section',
    start: 'top 80%',
    once: true,
  }
});
```

**Rule:** `once: true` on all entrance animations. Never re-trigger on scroll up.

---

### 2. Text Scramble (Planetoño technique)

Characters randomize then resolve to the real text. Use on section titles when they first enter viewport. Works on Bebas Neue display headlines only — never on body text.

```js
function scrambleText(el, finalText, duration = 800) {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#&';
  let frame = 0;
  const totalFrames = Math.round(duration / 16.7);
  
  const tick = () => {
    el.textContent = finalText.split('').map((char, i) => {
      if (char === ' ') return ' ';
      // Letters resolve progressively from left to right
      if (i < Math.floor((frame / totalFrames) * finalText.length)) return char;
      return chars[Math.floor(Math.random() * chars.length)];
    }).join('');
    
    frame++;
    if (frame < totalFrames) requestAnimationFrame(tick);
    else el.textContent = finalText;
  };
  
  requestAnimationFrame(tick);
}

// Trigger on scroll enter via ScrollTrigger
ScrollTrigger.create({
  trigger: '.hero-title',
  start: 'top 70%',
  once: true,
  onEnter: () => scrambleText(document.querySelector('.hero-title'), 'BELTS PARTY')
});
```

---

### 3. Counter Animation (Eventbrite technique)

Animated counters that count up from 0 when entering viewport. Use for social proof numbers: events, attendees, DJs.

```js
function animateCounter(el, target, duration = 1200) {
  const start = performance.now();
  const isPlus = el.dataset.suffix === '+';
  
  const tick = (now) => {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    // Exponential ease-out
    const eased = 1 - Math.pow(1 - progress, 4);
    const value = Math.floor(eased * target);
    
    el.textContent = value + (isPlus && progress === 1 ? '+' : '');
    if (progress < 1) requestAnimationFrame(tick);
  };
  
  requestAnimationFrame(tick);
}

// Usage: <span class="counter" data-target="300" data-suffix="+">0</span>
ScrollTrigger.create({
  trigger: '.stats-section',
  start: 'top 70%',
  once: true,
  onEnter: () => {
    document.querySelectorAll('.counter').forEach(el => {
      animateCounter(el, parseInt(el.dataset.target));
    });
  }
});
```

---

### 4. 3D Card Tilt (Museum of Money technique)

Tactile 3D hover effect on cards. Use on DJ cards, event cards. Desktop only.

```js
function initTilt(cards) {
  if ('ontouchstart' in window) return; // mobile skip
  
  cards.forEach(card => {
    card.addEventListener('mousemove', (e) => {
      const rect = card.getBoundingClientRect();
      const x = (e.clientX - rect.left) / rect.width - 0.5;   // -0.5 to 0.5
      const y = (e.clientY - rect.top) / rect.height - 0.5;
      
      card.style.transform = `
        perspective(600px)
        rotateX(${-y * 12}deg)
        rotateY(${x * 12}deg)
        translateZ(8px)
      `;
      // Violet glow follows mouse position
      card.style.boxShadow = `
        ${x * -20}px ${y * -20}px 40px rgba(123,47,255,.15)
      `;
    });
    
    card.addEventListener('mouseleave', () => {
      card.style.transform = 'perspective(600px) rotateX(0) rotateY(0) translateZ(0)';
      card.style.boxShadow = 'none';
      // Spring back via CSS transition
    });
  });
}

// Add CSS: card { transition: transform 0.3s cubic-bezier(.34,1.56,.64,1), box-shadow 0.3s; }
initTilt(document.querySelectorAll('.dj-card, .event-card'));
```

---

### 5. Parallax Typography (DICH technique)

Oversized background text that scrolls at a different speed than foreground content. Creates depth without any 3D library.

```js
// Background title moves at 40% of scroll speed (scrub effect)
gsap.to('.parallax-bg-title', {
  yPercent: -40,
  ease: 'none',
  scrollTrigger: {
    trigger: '.parallax-section',
    start: 'top bottom',
    end: 'bottom top',
    scrub: true,
  }
});

// Foreground content moves at normal scroll speed (default)
```

CSS for the background title:
```css
.parallax-bg-title {
  position: absolute;
  font-family: var(--display);
  font-size: clamp(120px, 20vw, 240px);
  color: rgba(240,235,227, 0.03);
  letter-spacing: .04em;
  pointer-events: none;
  white-space: nowrap;
  user-select: none;
  will-change: transform;
}
```

---

### 6. Splitting.js Text Reveal (char-by-char)

For hero phrases and manifesto lines. Each character animates in independently.

```html
<!-- Add data-splitting to any element -->
<h1 data-splitting class="hero-title">BELTS PARTY</h1>
```

```js
Splitting(); // Initialize — adds .char spans automatically

gsap.from('.hero-title .char', {
  y: '110%',
  opacity: 0,
  duration: 0.7,
  ease: 'power4.out',
  stagger: 0.04,
  scrollTrigger: {
    trigger: '.hero-title',
    start: 'top 80%',
    once: true,
  }
});
```

---

### 7. Smooth Scroll Anchor Navigation

For the stage dots nav (sidebar on desktop). Uses Lenis for smooth scroll-to.

```js
document.querySelectorAll('[data-scroll-to]').forEach(el => {
  el.addEventListener('click', (e) => {
    e.preventDefault();
    const target = document.querySelector(el.dataset.scrollTo);
    lenis.scrollTo(target, { duration: 1.2, easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)) });
  });
});
```

---

### 8. Horizontal Scroll Gallery (CSS only — no JS)

For the Memorias photo gallery. Smooth, touch-friendly, no library needed.

```css
.gallery-track {
  display: flex;
  gap: 16px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none; /* Firefox */
  padding-bottom: 12px;
}
.gallery-track::-webkit-scrollbar { display: none; }
.gallery-item {
  flex-shrink: 0;
  width: clamp(260px, 70vw, 380px);
  scroll-snap-align: start;
}
```

---

### 9. Urgency Banner (MoMoney technique)

Sticky top banner for last-ticket warnings. Uses --amber, sits below the red marquee.

```html
<div class="urgency-banner" id="urgencyBanner">
  <span class="urgency-dot"></span>
  QUEDAN <strong id="spotsLeft">12</strong> CUPOS · ETAPA 2 ACTIVA
  <button onclick="this.parentElement.remove()">×</button>
</div>
```

```css
.urgency-banner {
  position: fixed; top: 26px; /* below marquee */ left: 0; right: 0;
  height: 36px; background: var(--amber); color: #000;
  font-family: var(--body); font-size: 11px; font-weight: 700;
  letter-spacing: .12em; text-transform: uppercase;
  display: flex; align-items: center; justify-content: center; gap: 8px;
  z-index: 99;
}
.urgency-dot {
  width: 6px; height: 6px; background: #000; border-radius: 50%;
  animation: pulse 1s ease-in-out infinite;
}
```

Only show when genuinely applicable. Don't cry wolf — it destroys trust.

---

### 10. Grayscale → Color Card Reveal (DJ cards)

Cards start B&W, color floods in on hover. Adds theatricality to DJ presentation.

```css
.dj-card { position: relative; overflow: hidden; }
.dj-card img {
  filter: grayscale(100%) contrast(1.1);
  transition: filter 0.5s ease;
}
.dj-card:hover img { filter: grayscale(0%) contrast(1); }

.dj-card::after {
  content: '';
  position: absolute; inset: 0;
  background: linear-gradient(to top, var(--void) 0%, transparent 60%);
}
.dj-card .card-border {
  position: absolute; inset: 0;
  border: 1px solid transparent;
  transition: border-color 0.4s ease, box-shadow 0.4s ease;
}
.dj-card:hover .card-border {
  border-color: var(--red);
  box-shadow: 0 0 24px var(--red-glow), inset 0 0 24px var(--red-dim);
}
```

---

### 11. Stage Dots Nav (lateral sidebar — desktop only)

Thin vertical nav on right side. IntersectionObserver marks active stage.

```html
<nav class="stage-nav" aria-label="Navegación por stages">
  <a href="#stage-01" class="sn-dot" data-stage="01" aria-label="Stage 01"></a>
  <a href="#stage-02" class="sn-dot" data-stage="02" aria-label="Stage 02"></a>
  <!-- ... -->
</nav>
```

```css
.stage-nav {
  position: fixed; right: 20px; top: 50%; transform: translateY(-50%);
  display: flex; flex-direction: column; gap: 10px; z-index: 50;
}
@media (max-width: 768px) { .stage-nav { display: none; } }

.sn-dot {
  width: 6px; height: 6px; border-radius: 50%;
  background: var(--border); transition: background .3s, transform .3s;
  display: block;
}
.sn-dot.active { background: var(--red); transform: scale(1.6); }
```

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      document.querySelectorAll('.sn-dot').forEach(d => d.classList.remove('active'));
      document.querySelector(`[data-stage="${entry.target.dataset.stage}"]`)?.classList.add('active');
    }
  });
}, { threshold: 0.5 });

document.querySelectorAll('[data-stage]').forEach(s => observer.observe(s));
```

---

### 12. Section Transition Flash (videogame metaphor)

Subtle between-section transition. Triggered by scroll reaching 90% of the section.

```js
function stageTransition(callback) {
  const flash = document.createElement('div');
  flash.style.cssText = `
    position: fixed; inset: 0; background: var(--red);
    opacity: 0; pointer-events: none; z-index: 999;
  `;
  document.body.appendChild(flash);
  
  gsap.timeline()
    .to(flash, { opacity: 0.15, duration: 0.08 })
    .to(flash, { opacity: 0, duration: 0.08 })
    .to(flash, { opacity: 0.08, duration: 0.06 })
    .to(flash, { opacity: 0, duration: 0.12, onComplete: () => {
      flash.remove();
      callback?.();
    }});
}
```

Use sparingly — only on the initial entry from the game screen to Stage 01. Between content sections, use subtle scroll reveals, not flashes.

---

## Performance Rules

| Rule | Reason |
|------|--------|
| `will-change: transform` on animated elements | GPU layer promotion — no layout recalc |
| Animate only `transform` and `opacity` | Never animate `width`, `height`, `margin`, `top` |
| `once: true` on ScrollTrigger entrance animations | No performance cost on scroll up |
| `pointer-events: none` on all decorative overlays | No event blocking |
| Lazy load images below fold | `loading="lazy"` on all gallery images |
| No autoplay video on mobile | `autoplay` only with `muted playsinline` and prefers-reduced-motion check |
| Grain via SVG data URI, not image file | No HTTP request |
| Test on Galaxy A32 before shipping any animation | Non-negotiable — 70% of audience |

---

## What NOT to Build

These are explicitly decided against. Don't revisit without a strong reason:

- ❌ **Three.js / WebGL** — GPU-heavy, dev time 3–6 weeks, fails mid-range Android
- ❌ **Scroll-blocking heroes** — SEO penalty + terrible mobile UX
- ❌ **Full scroll-hijacking** — Users need to be able to scroll fast to get info
- ❌ **YouTube video as background** — Autoplay blocked on mobile
- ❌ **4K image assets** — Bandwidth is real in Colombia (no unlimited LTE)
- ❌ **Scroll-driven zoom into a photo** — Pixelation + mobile performance issues
- ❌ **Scanlines outside the entry screen** — Dilutes the game metaphor

---

## Reference Sites — Key Learnings

| Site | Core Technique We Borrow |
|------|--------------------------|
| **Planetoño** | Text scramble on entry, grain + dark bg, SVG map markers, audio ambience idea |
| **Eventbrite Social Study** | Counter animation for social proof, sticky editorial nav, horizontal data scroll |
| **Museum of Money** | Urgency banner, marquee, 3D card tilt, grayscale→color reveal |
| **DICH Fashion** | Smooth scroll (Lenis), cursor magnetic, parallax typography, terminal preloader |

**Key insight from all 4:** None use Three.js. Premium perception comes from timing, easing, and texture — not 3D.
