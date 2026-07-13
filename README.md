# Sundial — Coming Soon Page (GSAP)

A single-file "coming soon" waitlist page for **Sundial**, a fictional minimal daily planner. Built with **GSAP** (GreenSock Animation Platform) and plain custom CSS — no framework, no build step. Open the HTML file in a browser and it just works.

## Live demo

Open `sundial-coming-soon.html` directly in any modern browser. GSAP core is loaded from a CDN (`cdnjs`), so there's nothing to install.

## What's inside

- A single centered card — no nav, no scrolling sections, no multi-column layout
- A sun icon with slowly rotating rays
- An eyebrow label, headline, and short description
- An email waitlist form with a working submit → confirmation state (front-end only, no backend)
- Fine print under the form

This page is intentionally minimal — it's meant to demonstrate that GSAP can be used for a couple of well-placed touches rather than a full choreography of scroll-triggered effects.

## Why GSAP here — and why so little of it

Compared to a heavier GSAP build, this page uses only three animations total:

| Animation | GSAP method | What it does |
|---|---|---|
| Icon entrance | `gsap.from()` with `back.out(2)` ease | The sun icon scales/fades in with a slight overshoot on load |
| Staggered text reveal | `gsap.from()` with `stagger` | The eyebrow, headline, description, form, and fine print fade up one after another |
| Continuous ray rotation | `gsap.to()` with `repeat: -1` | The sun's rays rotate slowly and endlessly — the one "living" element on an otherwise static page |

No `ScrollTrigger` is used here since there's nothing to scroll — the whole page fits in one viewport by design.

## Interactivity

A small vanilla JavaScript block handles the form:
- Prevents default submission
- Fades the form out with `gsap.to()`
- Swaps in a confirmation message, which fades in

## Customizing

### Colors and fonts
Colors are plain CSS values (not custom properties) scattered through the `<style>` block — the palette is warm cream (`#FFF6E9`, `#FBEFE0`, `#F3E4D2`) with terracotta accents (`#C97B3D`) and a dark ink color (`#2E2620`) for text. Headline uses `Fraunces` (serif); body text uses `Inter`.

### Copy
Edit the text directly inside the `.card` markup — eyebrow (`#el1`), headline (`#el2`), description (`#el3`), and fine print (`#el4`).

### Animation timing
All animation values live in the `<script>` block at the bottom:

```js
gsap.from(['#el1', '#el2', '#el3', 'form', '#el4'], {
  opacity: 0,
  y: 14,
  duration: 0.6,
  stagger: 0.12,   // ← time between each element's fade-up
  delay: 0.2,
  ease: 'power2.out'
});
```

Increase `stagger` for a slower cascading reveal, or set `duration` on the ray rotation (currently `24` seconds per full spin) for faster/slower motion.

### Accessibility
A `prefers-reduced-motion` media query is included, which disables all CSS transition/animation durations for users who have that system setting on. Note this covers CSS-based motion; the GSAP-driven JS animations still run at reduced but non-zero speed by default, since GSAP doesn't automatically respect this media query — for a fully motion-safe version, wrap the GSAP calls in a `matchMedia` check if needed.

## File structure

```
sundial-coming-soon.html   → markup, styles, and GSAP script all in one file
README.md                  → this file
```

## Known limitations

- The waitlist form doesn't send anywhere — wire `<form id="waitForm">` up to a real email service (e.g. Mailchimp, ConvertKit, Formspree) for production use.
- No page routing or additional sections — this is deliberately a one-screen page.
- GSAP animations are not fully gated behind `prefers-reduced-motion`; see the accessibility note above if strict motion-reduction compliance is required.
