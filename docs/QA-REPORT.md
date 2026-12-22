# QA report

Date: 22 December 2026. Tool: Playwright 1.66 driving Chromium 159 (local build), page served from a local static server. axe-core 4 for automated accessibility.

## Responsive screenshots

Full-page screenshots in `docs/screenshots/`: `full-360.png`, `full-390.png`, `full-430.png`, `full-768.png`, `full-1024.png`, `full-1280.png`, `full-1440.png`, `full-1920.png`, plus `form-err-390.png` (validation state).

> Note: in the full-page captures the mobile carousels can appear offset, because Playwright resizes the viewport to capture the whole page. In a normal viewport the centre plan is centred (verified with a viewport screenshot).

| Check | 360 | 390 | 430 | 768 | 1024 | 1280 | 1440 | 1920 |
|---|---|---|---|---|---|---|---|---|
| No horizontal overflow (scrollWidth = viewport) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| JavaScript console errors | 0 | 0 | – | – | – | – | 0 | – |

Wireframe comparison (1440 and 390): section order, backgrounds and layouts match the wireframes, with the documented deviations in `docs/PROGRESS.md` (fixed header height, nav breakpoint at 1280, Lora headings, 6 footer services, etc.).

## Issues found and fixed during QA

1. Mobile overflow: long preview flags (`white-space: nowrap`) and the testimonial track inside a grid item. Fixed (flags wrap; grid children get `min-width: 0`).
2. Carousel side padding was ignored because `ul[role="list"]` reset had higher specificity. Fixed (`.carousel .carousel__track`).
3. Metric numerals overflowed at 360 and in the 5-up row at 768–1023. Fixed (smaller numerals below 390; 3 + 2 tablet grid; 32px numerals at 1024–1279).
4. Hero buttons wrapped at 1440. Fixed (content column 7/12). At 1024–1279 the WhatsApp button still wraps to a second line; this is intentional.
5. axe: invalid roles on slides inside `<ul>`, a scrollable region without keyboard access, content outside landmarks. Fixed (div-based track/slides, `tabindex="0"` added to the track only while it scrolls, banner and floating button in `<aside>` landmarks).

## Interaction tests (automated)

| Test | Result |
|---|---|
| Exactly one H1 | ✔ (390 and 1440) |
| Desktop Services dropdown opens on click, closes on Escape | ✔ |
| Mobile drawer opens, Services submenu expands, Escape closes and returns focus | ✔ |
| Care-plan slider starts on the centre plan; Next moves to plan 3 and updates the current dot | ✔ |
| FAQ item toggles `aria-expanded` and its region | ✔ |
| “Book a free assessment” scrolls to the form and focuses “Your name” | ✔ |
| Sticky bar hides while a form field has focus | ✔ |
| Empty submit: 5 required fields marked `aria-invalid`, text + icon errors, summary, focus on first error | ✔ |
| Valid submit with no endpoint: info notice “not connected yet, nothing was sent”, no false success | ✔ |
| WhatsApp links rebuilt from config with a context message (NRI message checked) | ✔ |

## Accessibility

- axe-core (WCAG 2 A/AA, 2.1 AA, best practice) at 390 and 1440: **0 violations** after fixes.
- Contrast: computed ratios in `docs/DESIGN-SYSTEM.md`; all text pairs pass AA.
- Touch targets: buttons, nav and form controls are ≥ 48px. Inline links inside cards rely on the whole-card link. Footer links are 36px with a mouse and 48px on coarse pointers.
- Keyboard: skip link, visible 3px focus rings (white on dark), native buttons for every toggle.
- Reduced motion: transitions and smooth scrolling are disabled.

## Not tested / not measured

- **Lighthouse and Core Web Vitals were not measured.** They depend on the final host, real images and integrations. Expected to be favourable (≈ 75 KB of uncompressed CSS+JS, two preloaded fonts, no third-party requests), but no scores are claimed.
- No manual screen-reader pass (NVDA/VoiceOver) and no real-device testing (iOS Safari keyboard behaviour, safe-area insets). Recommended before launch.
- 200% text zoom was not tested automatically. Layouts use rem-based type and wrapping flex/grid, so it should hold; please check manually.
- Firefox and Safari were not run (Chromium only).
- Internal pages do not exist yet, so internal links 404 locally by design.
