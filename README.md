# Hope Care homepage (static front end)

A responsive, accessible homepage for Hope Care, built from `master-prompt.md`, the Brand Guide, the Site Map and the two wireframes. Plain HTML, CSS and JavaScript: no build step, no frameworks, no third-party requests (Three.js is vendored locally).

## Run it locally

Open `index.html` directly, or serve the folder (recommended, so root-relative links behave):

```bash
npx serve .          # or: python -m http.server 8000
```

Internal links (`/services/…`, `/care-plans/`, …) point to the approved Site Map URLs. Those pages are not part of this task, so they return 404 locally.

## v3 concept

`v3/index.html` is an experimental, WebGL-led version ("Leave a light on"). Serve the project folder (ES modules don't load from `file://`) and open `/v3/`. Details in `docs/PROGRESS.md`.

## Structure

```text
index.html                 14 homepage sections, icon sprite inlined at the top of <body>
assets/css/tokens.css      colours, type scale, spacing, radii, motion, @font-face
assets/css/base.css        reset, typography, container, section backgrounds, utilities
assets/css/components.css  buttons, cards, photo slots, header/nav, forms, accordion, carousel, sticky bar, footer
assets/css/homepage.css    per-section layouts (responsive rules beside each section)
assets/js/config.js        phone, WhatsApp number + messages, Google reviews URL, form endpoint
assets/js/*.js             navigation, accordion, carousel, enquiry-form, whatsapp, sticky-bar, main
assets/js/effects.js       scroll reveal + Kolkata/local clocks
assets/js/scene3d.js       decorative Three.js scenes (hero dot field, NRI globe), lazy-loaded
assets/js/vendor/          three.module.min.js r170 (MIT)
assets/fonts/              Inter + Lora variable WOFF2 (latin subset, OFL)
assets/icons/sprite.svg    Lucide outline icons (ISC) + WhatsApp + Google marks
docs/                      handoff documentation and QA screenshots
```

## Preview flags

Open the page with `?preview` (e.g. `index.html?preview`) to show a yellow banner and dashed “Placeholder” / “Draft” labels next to unconfirmed content. Flags are hidden by default; resolve every item in `docs/CONTENT-PLACEHOLDERS.md` before launch.

Photos are illustrative Pexels stock images (`docs/PHOTO-CREDITS.md`); swap in Hope Care's own photography when available.

## Before launch

1. Supply the assets in `docs/ASSET-REQUIREMENTS.md` (logo, photography, favicon, social image).
2. Resolve `docs/CONTENT-PLACEHOLDERS.md` (figures, rating, plans, testimonials, founder, FAQ answers, callback time).
3. Set `formEndpoint`, `googleReviewsUrl` and the confirmed `whatsappNumber` in `assets/js/config.js`.
4. Re-run the checks in `docs/QA-REPORT.md`, including Lighthouse on the production host.

## Documentation

- `docs/DESIGN-SYSTEM.md`: tokens, components, contrast checks
- `docs/ASSET-REQUIREMENTS.md`: missing assets and image specs
- `docs/CONTENT-PLACEHOLDERS.md`: everything awaiting client approval, including draft copy
- `docs/WORDPRESS-HANDOFF.md`: template parts, content types and fields
- `docs/QA-REPORT.md`: what was tested, results and known limits
- `docs/PROGRESS.md`: build log and the 18 documented discrepancy decisions
