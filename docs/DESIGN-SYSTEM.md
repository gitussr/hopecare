# Hope Care design system

Source: Brand Guide v1.0 and `master-prompt.md` §6. Tokens live in `assets/css/tokens.css`; never hard-code a value that has a token.

## Colour

| Token | Value | Use |
|---|---|---|
| `--color-primary` | #0F5C5C Hope Teal | Links, outline buttons, icons, metrics/NRI backgrounds |
| `--color-primary-dark` | #0B4545 Deep Teal | Footer, hover states |
| `--color-primary-soft` | #E8F3F2 Soft Teal | Services, Why, FAQ backgrounds; icon badges |
| `--color-accent` | #B45309 Warm Amber | **Primary conversion actions only** (Book / Enquire / Request a callback) |
| `--color-whatsapp` | #15803D | **WhatsApp actions only** |
| `--color-text` | #1F2933 Ink | Body text, headings |
| `--color-text-muted` | #5F6B76 Slate | Secondary text, **meaningful** form borders |
| `--color-background-warm` | #FAF6EF Warm Sand | Hero, Care plans, Enquiry |
| `--color-border` | #C9D3D8 Border Grey | **Decorative** borders only (1.52:1) |
| `--color-error` | #B42318 | Validation |

Derived (not in the Brand Guide): `--color-accent-on-dark` #F5D3A6 for eyebrows/headings on teal (Warm Amber fails there), `--color-on-dark-muted` #DCE9E8 for secondary text on teal, hover shades `--color-accent-hover` #9E4908 and `--color-whatsapp-hover` #116B33.

The teal values are **provisional**. The logo on hopecare.services uses purple #462664 and red #9A2023, not teal, so the client needs to decide whether to keep teal alongside the logo or move the palette towards the logo colours. If they change, update the three teal tokens and re-run the contrast table below. The logo itself must never be recoloured.

### Contrast (WCAG 2.1, computed)

| Foreground / background | Ratio | Result |
|---|---|---|
| White on Warm Amber | 5.02:1 | AA |
| White on WhatsApp Green | 5.02:1 | AA |
| White on Hope Teal | 7.76:1 | AAA |
| White on Deep Teal | 10.76:1 | AAA |
| Ink on white | 14.76:1 | AAA |
| Slate on white / Warm Sand / Soft Teal | 5.45 / 5.06 / 4.81:1 | AA |
| Hope Teal on Soft Teal / Warm Sand | 6.85 / 7.20:1 | AA |
| On-dark muted on Hope Teal / Deep Teal | 6.23 / 8.64:1 | AA |
| Accent-on-dark on Hope Teal | 5.45:1 | AA |
| Error red on white | 6.57:1 | AA |
| Border Grey on white | 1.52:1 | decorative only |

## Typography

Lora (headings, numerals) and Inter (everything else), self-hosted variable WOFF2 with `font-display: swap`, preloaded.

| Role | Mobile | Desktop (≥1024) |
|---|---|---|
| H1 | 32/40 bold | 48/56 bold |
| H2 | 26/34 semibold | 36/44 semibold |
| H3 | 20/28 | 24/32 |
| Lead | 18/28 | 20/32 |
| Body | 16/26 | 17/28 |
| Caption | 14/20 | 14/20 |
| Card title (`.card-title`) | 16–18 Lora | 20/28 Lora |

Eyebrows are written in sentence case in the HTML and uppercased by CSS, so screen readers and the CMS keep normal case. Reserve Noto Sans Bengali for future Bengali pages.

## Layout

- Container 1200px + page margin (16 / 32 / 40px). Gutter 16px mobile, 24px from 768.
- Breakpoints: 768 (tablet), 1024 (desktop type + multi-column layouts), 1280 (full navigation).
- Section padding: 48px mobile, 96px desktop (`--section-space`).
- Spacing scale `--space-1`…`--space-9`: 4, 8, 12, 16, 24, 32, 48, 64, 96.
- Radii: cards 16, buttons/inputs 12, the only pill is the “Most chosen” badge.

## Components (components.css)

| Component | Classes | Notes |
|---|---|---|
| Button | `.btn` + `--primary` `--outline` `--teal` `--whatsapp`, `--block` | 52px high; `aria-busy` shows spinner |
| Text link | `.link-arrow` | 48px touch height, arrow nudges on hover |
| Icon badge | `.icon-badge` (`--sm`, `--lg`) | 24px outline icon in a Soft Teal circle |
| Card | `.card`, `.card--link` + `.card__link` | Whole-card link: the title link stretches over the card; focus ring drawn on the card |
| Photo slot | `.photo-slot` (`--cool`, `--compact`), `--ratio` | Labelled placeholder until approved photography arrives |
| Header | `.site-header`, `.primary-nav`, `.nav-dropdown`, `.mobile-menu` | Fixed height (64/72/80); shadow on scroll |
| Form | `.field`, `.field__label`, `.input`, `.field__hint`, `.field__error`, `.form-status--info/error/success` | Labels always visible; Slate borders; error = icon + text |
| Accordion | `.accordion__*` | Native buttons, `aria-expanded`, labelled regions |
| Carousel | `.carousel`, `.carousel__track`, `.carousel__slide` | Scroll-snap on mobile, grid on desktop; arrows + dots built by JS; no autoplay |
| Sticky bar | `.sticky-bar` | Below 1024px; hidden while a form field has focus |
| Floating WhatsApp | `.wa-float` | 1024px and up |
| Footer | `.site-footer`, `.footer-*` | Logo on a white tile until a white logo exists |
| Preview flags | `.dev-banner`, `.dev-flag` | Only visible with `html.is-preview` |

## Motion

150–250ms transitions on colour, border and small transforms. All durations drop to 0 under `prefers-reduced-motion`, and smooth scrolling is only enabled when motion is allowed. No parallax, counters, autoplay or scroll animations.

## Focus

3px Hope Teal outline, 2px offset; white outline inside `.on-dark` sections and the footer.
