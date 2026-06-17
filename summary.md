# wedding_web1 — Ethereal Events

## Overview
A static, multi-page **wedding & event planning service website** for a fictional boutique agency called **Ethereal Events** ("Creating moments that last a lifetime"). Soft, romantic, pastel tone — selling bespoke luxury wedding planning and coordination. Front-end demo only (each page notes *"This is a demo website created for example purposes only."*).

## Tech Stack
- **Plain static HTML/CSS/JS** — no framework or build step.
- Shared `styles.css` (CSS variables) and `script.js`.
- **Fonts:** Dancing Script (script display headings) + Montserrat (body) via Google Fonts.
- Forms simulated client-side (no backend).

## Design System
- **Palette (`:root`):** soft pastels — pink `#FAE3E3` (cards), pale blue `#B5E2FA` (header), mint green `#C4E0D9` (buttons), near-white `#FFF9F9` background, gentle grey text.
- Large rounded corners (16px), radial-gradient hero, decorative dividers (❦, ✨) and emoji motifs (🤍 🕊️ 🌸 🦢) — a delicate, airy "soft luxury" feel.
- Container width 1000px; responsive `auto-fit` grids.

## Pages
| File | Title | Purpose |
|------|-------|---------|
| `index.html` | Home | Hero ("Creating moments that last a lifetime") + service highlights (Bespoke Design, Full Coordination, Timeless Decor), a "Love Stories" section and a consultation CTA ("Say Hello"). |
| `about.html` | Our Story | Founder/brand story (Clara Thorne, est. 2020) and core promises (Absolute Purity, Gentle Guidance, Timeless Grace). |
| `services.html` | Services | Three tiered packages: **The Morning Dew** (Day-of Coordination, from $1,500), **The Soft Sunset** (Partial Planning, from $3,200, "Most Cherished"), **The Ethereal Dream** (Full Planning & Design, from $6,000) — each with feature lists and "Inquire Now", plus an à la carte note for micro-weddings/showers. |

Nav on every page: **Home · Our Story · Services**. Footer tagline: *"Spreading love and creating magic since 2020. ✨"*

## JavaScript Behavior (`script.js`, ~52 lines)
- **Mobile hamburger menu** toggle.
- **Smooth reveal** animations for sections on scroll.
- **Form simulation** — submit intercepted with a client-side confirmation (no real inquiry sent).

## Notes
- Founder, packages, and pricing are placeholder content; no real booking, CRM, or payment.
- A gentle, reusable template for a wedding/event-planning or other soft-luxury service brand.
