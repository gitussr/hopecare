# Asset requirements

No remote, stock or generated images are used. Every missing image is shown as a labelled `.photo-slot` placeholder. Generated or stock photography must never be presented as real Hope Care clients or staff.

## Brand

| Asset | Format | Where | Status |
|---|---|---|---|
| Master logo | SVG (or PNG ≥ 600px wide, transparent) | Header, footer | **Interim in use**: `assets/images/brand/hope-care-logo.png`, the 215×85 PNG from hopecare.services. It is soft on high-density screens (shown at 44–60px high), so the master SVG is still needed |
| Logo colour values | HEX/RGB from the master file | `tokens.css` | Sampled from the website logo: purple **#462664**, red **#9A2023**. Client to confirm, and to decide whether the site palette should follow (see PROGRESS.md decision 19) |
| White / reversed logo | SVG | Footer on Deep Teal | **Missing**: the full-colour logo sits on a white tile |
| Favicon set | SVG + 32px PNG + 180px apple-touch | `<head>` | **Interim in use**: `favicon-32.png` / `favicon-96.png`, made by padding the 91×85 site favicon to a square. Apple-touch icon still needed from the master file |
| Social sharing image | 1200×630 JPG, < 200 KB | `og:image` → `/assets/images/og-hope-care.jpg` | **Missing** |

## Photography

All images: WebP, consistent subtle warm grade, natural light, real Kolkata homes. Avoid hospital corridors, staged smiles and portraying seniors as helpless. Provide 2× source files; we export the responsive sizes.

| Slot | Direction | Crop / sizes | Budget | Loading |
|---|---|---|---|---|
| Hero | Indian senior receiving respectful support from a caregiver at home in Kolkata; genuine expressions, warm neutral interior | 4:5 desktop (~560×700), 4:3 mobile, 16:10 tablet; export 480/768/1120w | **< 150 KB** | eager, `fetchpriority="high"`, no lazy |
| NRI banner | Indian senior couple video-calling their adult children abroad, at home | 4:3; 480/960w | < 80 KB | lazy |
| Founder | Professional, approachable portrait of the actual founder | 1:1, shown as a circle; 256w | < 40 KB | lazy |
| Testimonials | Approved family photos with written consent, otherwise initials | 1:1, 88w | < 15 KB | lazy |
| Video testimonial | Approved video + poster frame; host to be agreed (self-hosted MP4 or a privacy-enhanced embed, loaded on click only) | 16:9 poster 640w | poster < 60 KB | click-to-load |
| Blog 01 (Care guides) | Caregiver supporting a senior during a routine home health check | 16:10 desktop, 1:1 mobile thumb; 208/400/800w | < 80 KB | lazy |
| Blog 02 (Dementia) | Respectful everyday moment with an older adult receiving dementia support | same | < 80 KB | lazy |
| Blog 03 (NRI guides) | Indian senior using a phone or tablet to talk to family abroad | same | < 80 KB | lazy |

### Replacing a photo slot

```html
<picture>
  <source type="image/webp"
          srcset="/assets/images/hero-480.webp 480w, /assets/images/hero-768.webp 768w, /assets/images/hero-1120.webp 1120w"
          sizes="(min-width: 1024px) 560px, 100vw">
  <img class="hero__img" src="/assets/images/hero-768.webp" width="1120" height="1400"
       alt="A caregiver helps an elderly woman with her morning tea in her Kolkata home"
       fetchpriority="high" decoding="async">
</picture>
```

Give every image explicit `width`/`height`, `loading="lazy"` below the fold, descriptive alt text, and keep the slot's aspect ratio (`object-fit: cover; border-radius: var(--radius-card)`).

## Integrations

| Item | Where | Status |
|---|---|---|
| WhatsApp number | `config.js → whatsappNumber` | Provisional: 918240065815 (business phone). Client to confirm |
| Google Business Profile URL | `config.js → googleReviewsUrl` | **Missing**: “Read reviews on Google” stays hidden until set |
| Form endpoint | `config.js → formEndpoint` | **Missing**: form validates but sends nothing and says so |
| Social accounts | Footer | **Missing**: links omitted |
| Newsletter provider | Footer | **Missing**: omitted |
| Map | Enquiry section | Static panel + “Open in Google Maps” link (no embed, by decision) |
