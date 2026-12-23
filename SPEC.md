# SPEC.md — VELTRA Motors Landing

## 1. Source

- Reference: original direction (no external reference). Brief: "landing page sobre venta de vehículos con three.js".
- Captured on: 2026-12-22
- Viewports: 1440 / 768 / 390
- Keep: premium showroom mood, big display type, dark stage for the 3D car.
- Replace: real brand/assets (all content is fictional demo copy).
- 3D assets: `CarConcept.glb` (Khronos glTF-Sample-Assets, CC-BY 4.0, derived from a CC0 model by Unity Fan) and `studio_small_03_1k.hdr` (Poly Haven, CC0). Attribution in the footer.

## 2. Section Map

| # | Section | Purpose | Content |
| --- | --- | --- | --- |
| 1 | Nav | Orientation + CTA | brand, 4 links, CTA, mobile toggle |
| 2 | Hero | First impression + 3D | eyebrow, h1, sub, 2 CTAs, paint swatches, 3D canvas |
| 3 | Marquee | Energy | 5 repeating specs |
| 4 | Modelos | Commercial core | 3 cards: GT / Terra / Nova |
| 5 | Experiencia | Trust + difference | 4 numbered features |
| 6 | Financiación | Remove friction | headline, 3 bullets, CTA |
| 7 | Testimonio | Social proof | quote + author |
| 8 | Reserva | Conversion | form: nombre, email, modelo |
| 9 | Footer | Close | brand, 3 link columns, legal |

## 3. Design Tokens

### Colour roles

| Role | Value | Usage |
| --- | --- | --- |
| `--bg` | `#08080A` | page |
| `--surface` | `#101014` | cards, inputs |
| `--surface-2` | `#16161B` | hover, raised |
| `--text` | `#F4F4F5` | primary |
| `--muted` | `#8A8A93` | secondary |
| `--accent` | `#FF5A1F` | CTAs, 3D rim light, highlights |
| `--accent-ink` | `#1A0A04` | text on accent |
| `--border` | `rgba(255,255,255,.08)` | dividers, cards |

### Type

- Display: Space Grotesk 500/600/700. Body: Inter 300/400/500/600.
- `--display`: clamp(48px, 7.6vw, 104px) / .95 / -0.04em
- `--h2`: clamp(32px, 4.4vw, 56px) / 1.02 / -0.03em
- `--h3`: 20px / 1.2 / -0.01em
- `--body`: 16px / 1.65
- `--caption`: 12px / 1.4 / .14em uppercase

### Layout

- Container 1200px, gutter 24px.
- Spacing scale: 4/8/12/16/24/32/48/64/96/128.
- Radii: pill 999px, card 20px, input 12px.
- Section padding: clamp(72px, 10vw, 128px).

## 4. Components

| Component | Variants | States |
| --- | --- | --- |
| Button | solid, ghost, sm | hover lift, focus-visible ring, active |
| Card | model | hover lift + accent border |
| Swatch | 4 paints | default, hover, `aria-pressed` ring |
| Input / Select | — | default, focus, error, success |
| Nav link | — | hover underline, active |

## 5. Motion

| Element | Trigger | Property | From → To | Duration | Easing | Delay |
| --- | --- | --- | --- | --- | --- | --- |
| Hero copy | load | opacity, translateY | 0/24px → 1/0 | 700ms | cubic-bezier(.22,1,.36,1) | 0/80/160ms |
| 3D car | idle | rotateY | continuous | — | linear-ish | — |
| 3D car | scroll | rotateY | +0 → +0.9π | tied to scroll | — | — |
| 3D car | pointer | camera x/y | ±0.35 / ±0.15 | lerp .05 | — | — |
| Sections | scroll 15% | opacity, translateY | 0/18px → 1/0 | 600ms | ease-out | 60ms stagger |
| Nav | scroll > 40px | bg, blur | transparent → blurred | 200ms | linear | — |
| Marquee | loop | translateX | 0 → -50% | 30s | linear | — |
| Card | hover | translateY, border | 0 → -6px | 200ms | ease-out | — |

Reduced motion: no car rotation, no marquee, no reveals (content visible), transitions removed.

## 6. 3D Scene

- Vehicle: CarConcept GLB (Khronos glTF-Sample-Assets, CC-BY 4.0), normalized to 3.3 units and grounded on the platform.
- Environment: studio_small_03 HDRI (Poly Haven, CC0) through PMREM, `environmentIntensity` 0.9 for paint reflections.
- Stage: flat dark platform with a canvas radial gradient, a `ShadowMaterial` shadow catcher and a thin emissive accent ring.
- Lighting: warm key with soft shadows, orange rim light, cool fill.
- Paint: swatches recolor the model's `Paint 1*` materials via the `veltra:paint` event; the initial color matches the active swatch.
- DPR capped at 2 (1.5 on narrow screens); rendering pauses when the hero leaves the viewport.
- WebGL failure: canvas hidden, CSS glow remains.

## 7. Responsive

- 1440: two-column hero, text left / car right, 3 model cards.
- 768: hero stacks, canvas behind text at reduced opacity, cards 1 column, experience stacks.
- 390: single column, display type clamps, nav becomes drawer, form fields full width.

## 8. Acceptance

- [ ] Single self-contained `index.html`, no build step
- [ ] three.js via import map, car visible and rotatable, swatches repaint it
- [ ] Tokens only, no raw hex in components
- [ ] Reveals, nav blur, marquee, hover states
- [ ] `prefers-reduced-motion` respected
- [ ] 390/768/1440 without horizontal overflow
- [ ] Semantic HTML, labels, focus-visible, skip link
- [ ] Form validates name/email and shows success state
