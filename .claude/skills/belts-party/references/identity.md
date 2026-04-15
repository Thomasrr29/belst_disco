# Identity — Belts Party

## What Is Belts Party

**Roaming nightlife events company. Medellín, Colombia. No fixed venue.**

Every event happens in a surprise location announced days or hours before. Past venues: parking lots, rooftops, malls, event centers, bars. The venue is irrelevant. Belts Party turns any space into the best party in Medellín.

- **Instagram:** @beltsparty
- **WhatsApp CTA:** https://wa.me/573053742178
- **Domain:** beltsparty.co
- **Primary CTA:** "Conseguir boletas" → WhatsApp or ticketing platform
- **Secondary CTA:** "Ver eventos"

---

## CSS Tokens (copy into every file — never deviate)

```css
:root {
  /* --- Backgrounds --- */
  --void:      #080810;   /* Primary bg — near-black, slight blue */
  --night:     #0F0F1A;   /* Section alternates */
  --surface:   #13131F;   /* Content areas */
  --card:      #191928;   /* Cards, components */
  --border:    #252538;   /* Default borders */
  --border-hi: #3D3D5C;   /* Hover borders */

  /* --- Brand Colors --- */
  --red:       #FF2D55;           /* PRIMARY — CTAs, accents, energy */
  --red-dim:   rgba(255,45,85,.14);
  --red-glow:  rgba(255,45,85,.35);
  --violet:    #7B2FFF;           /* Mystery, hover states, depth */
  --amber:     #FF8C00;           /* Urgency — last tickets, warnings */
  --teal:      #00E5BE;           /* Countdown timer ONLY */

  /* --- Text --- */
  --cream:     #F0EBE3;   /* Primary text */
  --silver:    #A0A0B0;   /* Secondary text */
  --dusk:      #5A5A7A;   /* Muted / labels */

  /* --- Gradients --- */
  --grad-hero: linear-gradient(135deg, #FF2D55 0%, #7B2FFF 100%);
  --grad-card: linear-gradient(180deg, #191928 0%, #0F0F1A 100%);

  /* --- Typography --- */
  --display: 'Bebas Neue', sans-serif;
  --body:    'Space Grotesk', sans-serif;

  /* --- Radius --- */
  --r-sm: 4px; --r-md: 8px; --r-lg: 12px; --r-pill: 999px;
}
```

---

## Typography Scale

| Role | Font | Size | Weight | Usage |
|------|------|------|--------|-------|
| Display | Bebas Neue | clamp(56px, 12vw, 148px) | 400 | Hero titles, massive moments |
| H1 | Bebas Neue | clamp(40px, 8vw, 96px) | 400 | Section titles |
| H2 | Bebas Neue | clamp(28px, 5vw, 56px) | 400 | Sub-sections |
| Body L | Space Grotesk | clamp(15px, 1.8vw, 18px) | 500 | Manifesto, quotes |
| Body M | Space Grotesk | clamp(13px, 1.4vw, 15px) | 400 | Paragraphs |
| Label | Space Grotesk | 9–11px | 600 | Eyebrows, tags, metadata |

**Rule:** Bebas Neue = impact and display. Space Grotesk = everything readable.

---

## Color Usage Logic

- **Red `#FF2D55`** → All CTAs, active states, alert states, marquee bar background, key words in manifesto copy. Never purely decorative.
- **Violet `#7B2FFF`** → Hover effects, mystery, depth. Background glows, stage transitions.
- **Teal `#00E5BE`** → **Countdown timer ONLY.** Its power comes from exclusivity — don't dilute it.
- **Amber `#FF8C00`** → Last tickets warning, urgency banners only.
- **Never** use bright colors on white. This site is dark mode only, always.

---

## Visual Identity

**Mascot:** Angel/cupid character — baby with wings, wearing Jordans, with a chain. Appears on event flyers as the Belts Party brand avatar. Comic/cartoon style with bold outlines, flat colors, energetic poses.

**Textures always present:**
- **Grain** (mandatory every section) — SVG noise filter at 4.5% opacity
- **Scanlines** (entry screen only) — repeating gradient stripes, 6% opacity

**Graphic language:**
- Octagonal clip-paths on primary buttons (game UI aesthetic)
- Partial corner borders (HUD / visor framing)
- Pulsing glow on CTAs (beating heart energy)
- Red/violet gradient on hero headline

---

## Mandatory Components

### Grain Texture (every section)
```css
.section { position: relative; }
.section::after {
  content: '';
  position: absolute; inset: 0; pointer-events: none; z-index: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.045'/%3E%3C/svg%3E");
  opacity: .5;
}
```

### Scanlines (entry screen only)
```css
.game-screen::before {
  content: ''; position: absolute; inset: 0; z-index: 2; pointer-events: none;
  background: repeating-linear-gradient(
    0deg,
    rgba(0,0,0,0) 0px, rgba(0,0,0,0) 2px,
    rgba(0,0,0,0.06) 2px, rgba(0,0,0,0.06) 4px
  );
}
```

### Marquee Bar (fixed top, always present)
```css
.marquee-wrap {
  position: fixed; top: 0; left: 0; right: 0; height: 26px;
  background: var(--red); z-index: 100; overflow: hidden;
}
/* Font: Bebas Neue 12px, letter-spacing .14em, color #fff, animation 28s linear infinite */
```
Content: `BELTS PARTY · MEDELLÍN · EL MEJOR PERREO · SIN DIRECCIÓN FIJA · ABRIL 18 · SKY CENTER · THE CHURCH · SELINA · LA URBANA · PROJECT BELT 4 · DEUCES · BELT'S GAMES`

### Primary Button
```css
.btn-primary {
  padding: 12px 30px; background: var(--red); color: #fff;
  font-family: var(--body); font-size: 10px; font-weight: 700;
  letter-spacing: .18em; text-transform: uppercase; border: none; cursor: pointer;
  transition: transform .3s cubic-bezier(.34,1.56,.64,1), box-shadow .3s;
}
.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 26px var(--red-glow);
}
```

### Game Button (entry screen)
```css
.btn-game {
  clip-path: polygon(6px 0%, calc(100% - 6px) 0%, 100% 6px, 100% calc(100% - 6px),
    calc(100% - 6px) 100%, 6px 100%, 0% calc(100% - 6px), 0% 6px);
  padding: 16px 52px; background: var(--red); color: #fff;
  font-family: var(--display); font-size: clamp(22px, 3vw, 28px);
  letter-spacing: .18em; border: none; cursor: pointer;
  animation: btn-pulse 2.5s ease-in-out 2.5s infinite;
}
@keyframes btn-pulse {
  0%,100% { box-shadow: 0 0 18px var(--red-dim); }
  50% { box-shadow: 0 0 36px var(--red-glow), 0 0 60px rgba(255,45,85,.15); }
}
```

### Custom Cursor (desktop only)
```css
body { cursor: none; }
.cursor-dot {
  position: fixed; width: 8px; height: 8px; background: var(--red);
  border-radius: 50%; pointer-events: none; z-index: 9999;
  transform: translate(-50%,-50%); mix-blend-mode: screen;
}
.cursor-ring {
  position: fixed; width: 32px; height: 32px;
  border: 1px solid rgba(255,45,85,.5); border-radius: 50%;
  pointer-events: none; z-index: 9999; transform: translate(-50%,-50%);
  transition: transform .15s cubic-bezier(.25,.46,.45,.94);
}
```
```js
if (!('ontouchstart' in window)) {
  const dot = document.querySelector('.cursor-dot');
  const ring = document.querySelector('.cursor-ring');
  document.addEventListener('mousemove', e => {
    dot.style.left = e.clientX + 'px'; dot.style.top = e.clientY + 'px';
    ring.style.left = e.clientX + 'px'; ring.style.top = e.clientY + 'px';
  });
}
```

### Tag / Badge Styles
```css
.tag {
  display: inline-flex; align-items: center; gap: 4px;
  padding: 3px 10px; border-radius: var(--r-pill);
  font-size: 9px; font-weight: 600; letter-spacing: .12em; text-transform: uppercase;
}
.tag-red    { background: var(--red-dim); color: var(--red); border: 1px solid rgba(255,45,85,.3); }
.tag-violet { background: rgba(123,47,255,.12); color: var(--violet); border: 1px solid rgba(123,47,255,.3); }
.tag-amber  { background: rgba(255,140,0,.12); color: var(--amber); border: 1px solid rgba(255,140,0,.3); }
.tag-teal   { background: rgba(0,229,190,.1);  color: var(--teal);  border: 1px solid rgba(0,229,190,.2); }
.tag-ghost  { background: transparent; color: var(--silver); border: 1px solid var(--border-hi); }
```

---

## Voice & Copy Rules

### Tone Pillars
1. **Urgency of living** — "Esta noche no se repite." Never tomorrow. Only now.
2. **Mystery** — Don't reveal everything. Location drops last minute. FOMO is the marketing.
3. **Community conspiracy** — "Esto lo hacemos entre todos." Inclusive but exclusive simultaneously.
4. **Direct & unfiltered** — No corporate language. Talk like someone inside the party, not outside.

### ✓ Belts Party voice:
- "Esta noche no tiene dirección. Tiene coordenadas."
- "Hemos convertido parqueaderos en pistas de baile."
- "No importa el lugar. Nosotros lo hacemos el mejor."
- "Pocas personas se atreven a vivir esto."
- "La rumba no tiene dirección."
- "Medellín entera es nuestra discoteca."
- "¿Te atreves?"

### ✗ Never use:
- "Ven a nuestra fiesta y pásala bien con los mejores DJs"
- "Ambiente único y exclusivo en Medellín"
- "La mejor discoteca te espera esta noche"

---

## Consumer Psychology Principles (apply in every section)

| Principle | How to apply |
|-----------|-------------|
| **Escasez + Urgencia** | "QUEDAN 12 CUPOS" in --amber. Countdown in --teal. Ticket stage pricing creates pressure. |
| **FOMO** | Show gallery of real past events before the CTA. They must see others living it first. |
| **Social Proof** | Animated counters: "300+ personas · 8 eventos · 15 DJs". Count up from 0 on scroll enter. |
| **Gamification** | Stage metaphor — user is the player, advancing levels. Stage label before every section. |
| **Sensory immersion** | Smooth scroll inertia (Lenis), grain texture, cursor custom. Premium perception = zero extra weight. |
| **Authority** | Past venues as proof. Medellín map showing "we've been everywhere." |

---

## Ticket Pricing Structure

All events use staged pricing — reward early, punish waiting:

| Stage | Price |
|-------|-------|
| Lanzamiento / Preventa | 20K COP |
| Etapa 1 | 25–30K COP |
| Etapa 2 | 30–35K COP |
| Sitio (door) | 40–70K COP |

Active tier highlighted in --red. Past tiers grayed out. Upcoming tiers shown as locked.

---

## Social Proof (real testimonials)

> "Fui al Project Belt 4 en Sky Center sin saber qué esperar. El DJ leyó el cuarto como si nos conociera de toda la vida. Salí diferente." — Salomé C.

> "Lo de Deuces fue de otro planeta. Estás bailando con 300 personas en un lugar donde normalmente hay silencio." — Juan M.

> "Las Beltcembrinas en Eminence. El barrio Colombia transformado. Una fiesta no necesita un lugar de moda para ser histórica." — Valentina R.

> "Llegué sin conocer a nadie. Me fui con seis amigos nuevos y el número de alguien que no pensaba conocer." — Isabella M.

---

## Events History

| Evento | Venue | Barrio |
|--------|-------|--------|
| Project Belt 4 | Sky Center | Itagüí |
| Deuces No Love Party | La Urbana | Parque Lleras |
| Deuces No Love Party | Mall Bora Bora | Las Palmas |
| Belta Gamma | The Church | Cr 50 |
| Jingle Belt's | Bivra Club | Cl 25 |
| Beltcembrinas | Eminence | Barrio Colombia |
| Belt's Games | Selina Medellín | El Poblado |
| Belt's Beach 2 | The Church | Cr 50 |
| Belts Party (Cupid's Ed.) | Hype | Laureles |

**Mapbox venue coordinates:**
```js
const venues = [
  { name: "Sky Center",      event: "Project Belt 4",    coords: [-75.5925, 6.1749] },
  { name: "The Church",      event: "Belta Gamma / Beach", coords: [-75.5722, 6.2424] },
  { name: "Selina Medellín", event: "Belt's Games",      coords: [-75.5678, 6.2088] },
  { name: "Mall Bora Bora",  event: "Deuces No Love",    coords: [-75.5695, 6.1823] },
  { name: "Eminence",        event: "Beltcembrinas",     coords: [-75.5748, 6.2476] },
  { name: "La Urbana",       event: "Deuces No Love",    coords: [-75.5671, 6.2176] },
  { name: "Bivra Club",      event: "Jingle Belt's",     coords: [-75.5721, 6.2466] },
  { name: "Hype Laureles",   event: "Cupid's Edition",   coords: [-75.5887, 6.2389] },
];
```

---

## Medellín Skyline SVG

Used in hero backgrounds and map section. Full path in `references/skyline-path.txt`.

```svg
<svg viewBox="0 0 1440 320" preserveAspectRatio="xMidYMax slice">
  <path class="sky-fill" fill="rgba(8,8,16,0.8)" d="M0,258 L0,228 L18,228 ...L1440,278 L1440,320 L0,320 Z"/>
  <path class="sky-line" fill="none" stroke="rgba(240,235,227,0.09)" stroke-width="1.1"
    filter="drop-shadow(0 0 4px rgba(255,45,85,.2))" d="M0,258 L0,228 ...L1440,278"/>
  <line x1="0" y1="278" x2="1440" y2="278" stroke="rgba(255,45,85,.12)" stroke-width=".8"/>
</svg>
```
