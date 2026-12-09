# Digital Verto — About Us Page

A standalone, responsive editorial **About Us** landing page built for **Digital Verto** (Vijayawada, India) using semantic HTML5, Tailwind CSS (CDN), vanilla JavaScript, and a dedicated `.dv-about-`-prefixed stylesheet.

---

## Project Structure

```text
digitalverto-about/
├── index.html          # Standalone About Us page markup & inline vanilla JS
├── css/
│   └── about.css       # Custom .dv-about-* styles, motion curves, and reduced-motion rules
└── images/             # Hero video (hero-bg.mp4), CEO & studio photos, CTA visual, and 17 team portraits
```

---

## Tech Stack

- **HTML5** — Semantic structure with ARIA roles/attributes (`carousel`, `tablist`, `region`, `aria-expanded`)
- **Tailwind CSS (CDN)** — Responsive utility styling with custom Digital Verto theme tokens (`dv-iris`, `dv-aubergine`, `dv-aqua`, `dv-dark`)
- **Custom CSS (`css/about.css`)** — Exclusively `.dv-about-*` prefixed classes, glass/glow overlays, card hover states, timeline tracks, carousel slots, FAQ grid accordion, and `prefers-reduced-motion` support
- **Vanilla JavaScript (Inline in `index.html`)** — Zero external runtime dependencies
- **Typography** — Google Fonts **Montserrat** (weights `400`–`900`)

---

## Page Sections (In Order)

No global navbar or footer is included—the page flows directly across **10 standalone sections**:

1. **Hero (`#hero`)** — Full-screen dark video backdrop (`images/hero-bg.mp4`), interactive canvas particle/wave layer, brand title lockup, agency intro copy, and `DISCOVER OUR STORY` smooth-scroll trigger.
2. **CEO Message (`#ceo-message`)** — Editorial split layout featuring Founder & CEO **Prasad Naik** (`images/ceo.png`) linked to his profile (`https://prasadnaik.me/`).
3. **Why Choose Us (`#why-choose-us`)** — Agency expertise overview, 4 strategic highlight cards, and 3 elevated pillar cards (**Strategic**, **Creative**, **Results**).
4. **Who We Are & What We Do (`#who-we-are`)** — Studio overview paired with team visual (`images/companyteam.png`) and **8 core service capabilities**:
   - Digital Marketing
   - Social Media Management
   - Branding & Creative Design
   - Video Production & Reels
   - Political Campaigns
   - Digital Advertising
   - Website Development
   - Lead Generation & Growth
5. **Our Process (`#our-process`)** — **6-D workflow** (`01. Discover`, `02. Design`, `03. Deploy`, `04. Define`, `05. Develop`, `06. Deliver`) with white-to-dark interactive hover cards.
6. **Mission & Vision (`#mission-vision`)** — Balanced dual-panel **Our Mission** and **Our Vision** cards.
7. **Our Journey (`#our-journey`)** — Responsive alternating center-spine vertical timeline spanning **DEC 2020** through **2025 – PRESENT** with Iris Blue hexagon milestone nodes.
8. **Meet Our Team (`#meet-our-team`)** — Interactive 17-member portrait carousel (`B. Prasad Naik` through `Ameer Shaik`) featuring auto-advance with hover/focus pause, left/right controls, keyboard navigation, touch swipe, and tablet/desktop pagination dots (hidden cleanly on mobile).
9. **Frequently Asked Questions (`#faq`)** — 8-item accessible FAQ accordion with smooth CSS grid transitions and keyboard arrow/Home/End support.
10. **Final CTA (`#final-cta`)** — Full-bleed dark closing banner (`images/cta-bg.jpg`) with configurable `START A PROJECT →` destination.

---

## Brand Design System

| Token | Color | Hex |
| :--- | :--- | :--- |
| Iris Blue | Primary Brand Accent | `#00b1af` |
| Aubergine | Dark Surface / Ink | `#231f20` |
| Luminous Aqua | Highlight / Glow Accent | `#3de0dd` |
| Dark Showcase | Deep Section Background | `#0d1010` |
| White | Light Surface & Contrast | `#ffffff` |
| Motion Easing | Smooth Transition Curve | `cubic-bezier(0.22, 1, 0.36, 1)` |

---

## Getting Started & Customization

### Local Preview
Open `index.html` directly in a browser or serve the `digitalverto-about/` folder with any static file server (e.g. VS Code Live Server or `npx serve .`).

### Configuration (`index.html`)
Edit the inline configuration blocks inside the main `<script>` at the bottom of `index.html`:

- **Configurable Links (`DV_ABOUT_CONFIG`)**:
  - `ceoProfileUrl`: External CEO profile destination (currently `https://prasadnaik.me/`)
  - `finalCtaUrl`: Closing CTA button destination (currently `#start-project-placeholder`)
- **Team Members (`DV_TEAM_MEMBERS`)**:
  - Update member `name`, `designation`, or relative portrait `image` path inside `images/` (supports `.png`, `.jpg`, `.jpeg`, `.webp`, with automatic SVG fallback if an image fails to load).

---

## Accessibility & Performance Notes

- Keyboard accessible accordion triggers (`ArrowUp`, `ArrowDown`, `Home`, `End`, `Enter`/`Space`) and team carousel (`ArrowLeft`, `ArrowRight`, `Home`, `End`).
- Honors `@media (prefers-reduced-motion: reduce)` by disabling continuous animations, scroll transitions, parallax offsets, and carousel autoplay.
- Uses `overflow-x: clip` and responsive breakpoints across mobile, tablet, laptop, and desktop screens.
