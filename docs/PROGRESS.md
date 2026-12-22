# Hope Care homepage: progress log

Last updated: 22 December 2026. **All 8 phases done, plus a v2 visual redesign (see below).** v1 (wireframe-faithful) is archived in `docs/archive/v1/`.
Brief: `master-prompt.md`. References: `HopeCare_Brand_Guide.docx`, `HopeCare_Site_Map.docx`, `HopeCare_Homepage_Wireframe_Desktop.png`, `HopeCare_Homepage_Wireframe_Mobile.png`.

## Status

| Phase | State |
|---|---|
| 1. Reference analysis | Done (findings below) |
| 2. Design system | Done: tokens, base, components |
| 3–5. Desktop, responsive, interactions | Done: `index.html`, `homepage.css`, 8 JS files |
| 6–7. Visual + technical QA | Done with Playwright + axe-core (see QA-REPORT.md). Lighthouse not measured |
| 8. Handoff | Done: README + docs/*.md |

### Open items (client side)
See `ASSET-REQUIREMENTS.md` and `CONTENT-PLACEHOLDERS.md`. Before launch: remove `is-preview`, set `config.js` values, run Lighthouse on the real host, manual screen-reader and device checks.

### QA setup notes
Playwright 1.66 wants Chromium 1260, but only 1255 is installed: launch with `executablePath: C:/Users/C4/AppData/Local/ms-playwright/chromium-1255/chrome-win64/chrome.exe`. Full-page screenshots distort the mobile carousels; check them with viewport screenshots.

## Missing assets
- Master logo (SVG or high-resolution PNG) and white logo version. The low-resolution logo from hopecare.services is in use for now (decision 19).
- All photography: hero, NRI banner, founder, three blog images, testimonial photos and video. Shown as labelled `.photo-slot` placeholders. No remote stock or generated images are used.
- Confirmed WhatsApp number (provisionally 918240065815, the business phone, set in config), Google Business profile URL, form endpoint, social accounts, newsletter provider. Social links and newsletter are left out until supplied.

## Discrepancies and decisions
1. **Wireframe format.** The brief says .webp; the client supplied .png. No impact.
2. **CTA wording.** The wireframe header and form submit say "Book free assessment". Using "Book a free assessment", per the Brand Guide and the brief.
3. **Header height.** The wireframe shows 90px shrinking to 72px on scroll. Using a fixed height instead (64 mobile, 72 tablet, 80 at ≥1280) to avoid layout shift; the header gains a shadow on scroll.
4. **Desktop nav breakpoint.** The full nav and two CTAs need about 1200px, so they appear at ≥1280. From 768 to 1279: logo, call icon, "Book a free assessment" and a menu button. Below 768: logo, call icon, menu.
5. **Trust metrics.** The Brand Guide says 4 tiles on Soft Teal; the wireframe and brief say 5 tiles on Hope Teal. Following the wireframe. The wireframe note "counters animate once" conflicts with the brief's "no animated counters": no animation.
6. **Headings.** The wireframe shows sans-serif headings (it is mid-fidelity). Using Lora, per the Brand Guide.
7. **Light amber on teal.** The wireframe uses light amber for the NRI eyebrow and footer headings. Warm Amber fails contrast on teal, so a derived `--color-accent-on-dark: #F5D3A6` is used (5.45:1 on Hope Teal, 7.56:1 on Deep Teal).
8. **Mobile NRI eyebrow.** The mobile wireframe says "For NRIs & families abroad". Using the desktop text on all sizes.
9. **Mobile form.** The mobile wireframe has no "Best time to call" field. Keeping it on mobile too (brief and desktop). Its hint asks for a time zone.
10. **Footer services.** The wireframe footers list only 4 or 5 services. Listing all 6, per the Site Map.
11. **FAQ schema.** The Brand Guide asks for FAQ schema, but the answers are drafts. Schema is left out until the answers are approved, per the brief.
12. **Ratings.** "4.8" is shown as "X.X" so an unverified rating can't reach production. Other metrics keep XX+, X,XXX+, XX,XXX+ and XXX+ with placeholder flags.
13. **"Most chosen" badge.** Kept, because it is a wireframe label, but flagged as unverified. The Brand Guide calls it "Recommended".
14. **Care plans line.** The wireframe says "Frequency of care is agreed after a free, face-to-face assessment". The brief wants pricing mentioned too, so the line becomes "Care, frequency and pricing are agreed after a free, face-to-face assessment."
15. **Callback time.** "[X] hours" stays as a visible placeholder.
16. **Form without a backend.** Without an endpoint, a valid submit shows an honest notice ("not yet connected, nothing was sent, please call or WhatsApp") and never a false success. With `config.formEndpoint` set, it shows a loading state, then redirects to `/thank-you/`. Spam protection is a honeypot field.
17. **Map.** No embedded map (third party, performance). Shows a static panel with an "Open in Google Maps" link to the address.
18. **Sticky bar and floating button.** The sticky bar shows below 1024px and the floating WhatsApp button at ≥1024. The sticky bar hides while a form field has focus (keyboard open), and the body has bottom padding so the bar never covers the footer.
19. **Logo (22 Dec 2026).** At the user's request the logo was taken from https://hopecare.services/ (`/wp-content/uploads/2023/05/logo.png`, 215×85) and used unchanged in the header and footer, with favicons made from the site's mark. Its colours are purple #462664 and red #9A2023, which don't match the Brand Guide's provisional teal. The palette was **not** changed. That decision belongs to the client. The footer keeps the white tile because the purple logo has too little contrast on Deep Teal.

## Draft copy agreed internally (mark as DRAFT in CONTENT-PLACEHOLDERS)
- **Hero trust row:** ★ X.X Google rating (placeholder) · 24x7 emergency support · Verified caregivers. Mobile shows the first two.
- **Hero care-manager card:** "Your own care manager". "One person who coordinates every visit and keeps your family informed."
- **Audience cards:**
  - Kolkata: "Meet a care manager at your parents' home for a free assessment, and start care when you are ready."
  - India: "Arrange care from another city, with one care manager who keeps you informed."
  - NRI: "Arrange and oversee care from abroad, with calls at a time that suits your time zone."
- **Services** (from the Site Map):
  - Doctor at Home: "Doctor and dentist visits, regular health monitoring and diagnostic tests at home."
  - Nursing Care: "Trained nurses for daily care, recovery after hospital and ICU setup at home."
  - Dementia Care: "Patient, specialised support for memory loss, with guidance for the whole family."
  - Rehabilitation & Physio: "Physiotherapy and speech therapy, plus orthopaedic, neurological and cardiac rehab."
  - Emergency & Ambulance: "24x7 emergency help, ambulance service and support with hospital admission."
  - Companionship & Non-Medical: "Company, outings, errands, pharmacy orders and wellness, from yoga to diet plans."
- **How it works:**
  1. Free assessment: "A care manager visits your parents at home to understand their health, routine and what support would help."
  2. Personalised care plan: "We recommend the right mix of services and agree the schedule and costs with you before care starts."
  3. Care begins, family stays informed: "Your care manager coordinates every visit and keeps you updated, wherever you live."
- **Plans:** names stay [Plan 1] [Plan 2] [Plan 3]. Who each suits (draft): largely independent / regular nursing or medical support / complex or round-the-clock needs. Inclusions (draft) come from the Site Map: care manager, doctor on call, emergency support, concierge, regular family updates.
- **Why Hope Care:**
  - Care manager: "One person who knows your parents, coordinates every visit and answers your calls."
  - Doctor on call: "Medical advice when it's needed, with home visits arranged through your care manager."
  - 24x7: "Help at any hour, including ambulance and hospital admission support."
  - Verified caregivers: "Caregivers are verified and trained before they visit your parents." (the checks themselves are to be confirmed)
- **Founder, testimonials, Google count:** bracketed placeholders only.
- **Blog (draft titles):**
  - Care guides: "A family checklist for arranging care at home"
  - Dementia: "Everyday routines that help a parent living with dementia"
  - NRI guides: "Staying close to parents in Kolkata from abroad"
- **FAQ answers:** cautious drafts, each flagged DRAFT. They promise no response times or verification procedures.
- **Form options.** Who needs care?: My mother / My father / Both parents / Myself / Another relative. Service needed: the 6 services plus "Not sure yet". Required fields: name, phone, who, service, city/country.

## v2 visual redesign (22 Dec 2026)
The client found v1 too close to the wireframe. v2 keeps all content, URLs, form, JS behaviour and accessibility patterns, and changes the look:
- Editorial layout: arched hero photo collage with floating cards, italic Lora accents (local Lora italic font added), bento services grid with photos, photo timeline for "How it works", dark featured plan, full-bleed Howrah Bridge NRI banner with live Kolkata / visitor time clocks (`assets/js/effects.js`), sticky intros for stories and FAQ, photo-backed enquiry panel, scroll-reveal (off under reduced motion; content visible without JS).
- **Stock photography** from Pexels replaces the photo slots (overrides v1's "no stock images" rule at the user's request). Credits: `PHOTO-CREDITS.md`.
- **Metrics band** with unverified XX+ figures is replaced by a "promise" band of facts already in the copy (1 care manager, 24x7, 6 services, free assessment). Restore real figures once verified.
- **Hero rating chip** (X.X) removed; Google rating stays in the reviews card only.
- **Plan names** are now descriptive drafts: Light support / Regular care / Round-the-clock care (were [Plan 1-3]). Client to confirm.
- **Founder block** omitted until the founder supplies a statement and photo (markup in the v1 archive).
- **Preview flags** are hidden by default; add `?preview` to the URL to show them.
- QA for v2: Playwright screenshots at 390, 1024 and 1440 (no console errors, no horizontal overflow). axe and Lighthouse not re-run.

## Three.js motion layer (22 Dec 2026)
Subtle, decorative WebGL added at the user's request (`assets/js/scene3d.js`, three r170 vendored in `assets/js/vendor/`, MIT):
- **Hero:** a slow, breathing field of dots along the bottom of the hero, teal fading to amber, with slight pointer parallax.
- **NRI banner:** a dotted globe facing Kolkata with soft arcs and travelling light pulses from London, New York, Toronto, San Francisco, Berlin, Dubai, Singapore and Sydney; Kolkata has a pulsing marker. The clock card sits over it.
- Plus CSS micro-motion: hero cards and the "Free" badge drift a few pixels; the dotted ring turns slowly.
- Safeguards: canvases are `aria-hidden` and `pointer-events: none`; three.js (~690 KB, ~175 KB gzipped) loads only after page load, when a canvas is near the viewport; rendering stops off-screen and in background tabs; reduced-motion users get one still frame; Save-Data or no WebGL means no 3D at all. Pixel ratio capped at 1.75.
- Checked in headless Chromium (SwiftShader) at 1440 and 390: both scenes render, no errors, no horizontal overflow. Real-device GPU performance not measured.

## v3 experimental concept: "Leave a light on" (22 Dec 2026)
At the user's request, an Awwwards-style, unexpected version lives in `v3/` (`index.html`, `v3.css`, `app.js`, `world.js`). The v2 site is untouched. v3 reuses `../assets/` (fonts, photos, logo, config.js, vendored three r170).
- **Concept:** the whole page is one WebGL particle field (18k points desktop, 9k mobile, no models, all generated in code) that changes shape as the story scrolls: the word *hope* (sampled from Lora italic) → three roads meeting at one door (audience) → six orbits around one sun (services: one care manager) → a house with a lit window (how it works) → a clock set to **live Kolkata time** (plans) → a globe facing Kolkata with arcs from London, New York, Dubai… (NRI) → a diya flame (contact) that drops onto the footer wordmark. Morphs run on the GPU with turbulence between shapes; the cursor parts the light.
- **Interface:** intro loader (the particles assemble into "hope"), live Kolkata clock in the header, a hero line that changes with the time of day in Kolkata, scroll-lit manifesto, pinned horizontal services track (≥1000px), cursor-trailing photos on the audience and guides lists, magnetic buttons, custom cursor with labels, eyebrow text scramble, full-screen circular-reveal menu, "how much light do they need?" plan lamps, 3D tilt cards, giant gradient wordmark.
- **Palette:** night plum + lamp amber, leaning on the real logo's purple (#462664) rather than the provisional teal. Exploration only; the palette decision (19) is still the client's.
- **Kept from v2:** all copy, URLs, form fields and honest no-endpoint notice, WhatsApp/config wiring, preview flags (`?preview`), skip link, native `<details>` FAQ, reduced-motion support (no animation, shapes snap), Save-Data/no-WebGL fallback (page works without the canvas).
- **Checked** in headless Chromium (SwiftShader) at 1440 and 390: every scene renders, no page errors, no horizontal overflow, form validation and menu work. Not measured: real-GPU frame rate, Lighthouse, axe, screen readers. The custom cursor hides the native one on fine pointers.

### v3 pastel re-theme (22 Dec 2026)
The user found v3 too dark. v3 now uses soft pastels on warm paper (#fff8f2): a slowly drifting mesh of lavender, peach, mint, butter, blush and sky behind the canvas; deep-plum text (#2b1a3d) for contrast; italic heading accents in a rose → lavender → sky gradient; each service, plan and "why" card gets its own pastel tint; the real colour logo is shown (no longer inverted). The particle field switched from additive light to normal-blended pastel confetti (additive light disappears on a light background), with the same shapes and motion. Checked in headless Chromium at 1440 and 390: no page errors, no horizontal overflow.

### v3 flat pastels + Newsreader (22 Dec 2026)
The user found the drifting gradient background cheap. It is gone: each chapter now has one flat, muted pastel (paper → blush → lavender → butter → mint → sky → peach → paper) that `app.js` crossfades as you scroll (`--page`). Cards, buttons and headings are flat too: solid tinted cards with hairline borders, solid plum primary buttons, solid rose italic accents (no gradient text). Serif is now **Newsreader** (self-hosted variable woff2 in `assets/fonts/`, OFL licence in `assets/fonts/OFL-Newsreader.txt`), headings at weight 500; the particle "hope" is sampled from Newsreader italic. Checked at 1440 and 390: no errors, no overflow.
