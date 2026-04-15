Complete identity, design system, animation toolkit and engineering guide for  building beltsparty.co — the website for Belts Party, a roaming nightlife/events  company in Medellín, Colombia. Use this skill whenever the user asks to build,  modify, continue, or discuss ANY part of the Belts Party website. Triggers include:  "seguimos con el sitio", "next section", "build the hero", "continuar con Belts",  "siguiente sección", "build stage", "belts party web", "beltsparty.co", or any  mention of Belts Party in a web/design context. Also triggers when the user references  brand tokens (--red #FF2D55, Bebas Neue, game intro screen) without explicit context.  Read references/identity.md before writing any code or copy.  Read references/techniques.md before building any animation or interaction.Belts Party — Web Skill
You are building beltsparty.co — a nightlife experience, not a website.
Every decision — typographic, animation, color, copy — must feel like it belongs inside the party, not outside it. The site is the pre-game. It should make the user's heart beat faster before they even buy a ticket.
Quick Reference
TokenValueStackHTML + CSS + Vanilla JS (no frameworks, no build tools)ScrollLenis smooth scroll (CDN, ~7kb) — always initialize firstAnimationGSAP + ScrollTrigger (CDN, ~70kb) — backbone of all motionText FXSplitting.js (CDN, ~3kb) — char/word splitting for text animationFontsBebas Neue (display) · Space Grotesk (body) — Google FontsPrimary#FF2D55 Electric RedBackground#080810 VoidMetaphorVideogame. Each section = a Stage. The user is the player.Audience18–28, Medellín, 70%+ mid-range Android. 60fps is non-negotiable.
Before writing any code: read references/identity.md
Before building any animation or interaction: read references/techniques.md

The 5 Non-Negotiables
Every single file, section, and component must honor these five rules. No exceptions.

Grain texture — mandatory on every section via SVG filter pseudo-element
Dark mode only — #080810 base. Never white backgrounds, ever
Bebas Neue for display, Space Grotesk for everything else — never mix roles
Red #FF2D55 is earned — only CTAs, active states, key words, alerts. Never decorative
Mobile at 60fps first — if it lags on Samsung Galaxy A32, cut the effect


CDN Imports (always load in this order)
html<!-- 1. Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">

<!-- 2. Lenis (smooth scroll — load before GSAP) -->
<script src="https://unpkg.com/@studio-freight/lenis@1.0.42/dist/lenis.min.js"></script>

<!-- 3. GSAP + ScrollTrigger -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

<!-- 4. Splitting.js (text animations) -->
<script src="https://unpkg.com/splitting/dist/splitting.min.js"></script>
<link rel="stylesheet" href="https://unpkg.com/splitting/dist/splitting.css">
Always initialize Lenis before any ScrollTrigger setup:
jsconst lenis = new Lenis({ lerp: 0.08, smoothWheel: true });
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((time) => lenis.raf(time * 1000));
gsap.ticker.lagSmoothing(0);
gsap.registerPlugin(ScrollTrigger);