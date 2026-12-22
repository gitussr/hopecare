# WordPress handoff

The static build is organised so each homepage section becomes a theme template part, and repeated content becomes a custom post type or option. No paid plugins are required; ACF (free) or native block patterns both work.

## Theme layout

```text
hope-care/
  functions.php            enqueue CSS/JS, register CPTs, menus, image sizes, theme options
  header.php               <head>, skip link, sprite include, template-parts/header
  footer.php               template-parts/footer, sticky bar, floating WhatsApp, wp_footer()
  front-page.php           calls the section template parts in order
  template-parts/
    header.php  hero.php  trust-metrics.php  audience-cards.php  services-grid.php
    process-timeline.php  care-plans.php  nri-banner.php  testimonials.php
    why-hope-care.php  blog-cards.php  faq.php  enquiry-form.php  footer.php  sticky-bar.php
  assets/                  copy assets/ unchanged
```

Each `<!-- ===== NN Section ===== -->` block in `index.html` maps 1:1 to a template part. CSS and JS need no changes; just enqueue them in the same order (`tokens → base → components → homepage`; scripts deferred, `config.js` first).

## Enqueue and config

```php
wp_enqueue_script('hc-config', get_theme_file_uri('assets/js/config.js'), [], HC_VER, ['strategy' => 'defer']);
// Replace the static config with theme options:
wp_add_inline_script('hc-config', 'Object.assign(window.HOPECARE_CONFIG, ' . wp_json_encode([
  'whatsappNumber'   => get_option('hc_whatsapp'),
  'googleReviewsUrl' => get_option('hc_google_reviews_url'),
  'formEndpoint'     => rest_url('hopecare/v1/enquiry'),
  'thankYouUrl'      => home_url('/thank-you/'),
]) . ');');
```

Inline the sprite once with `include get_theme_file_path('assets/icons/sprite.svg');` right after `<body>`.

## Menus

- `primary`: Home, Services (with the six service children), Care Plans, NRI & Families, About, Blog, Contact. A custom walker outputs the existing `.primary-nav__link` / `.nav-dropdown` markup and the Services `<button aria-expanded>`.
- `footer_services`, `footer_company`, `legal`.

## Content types and fields

| Type | Fields | Used in |
|---|---|---|
| **Service** (CPT, slug `services`) | title, short description (≤ 110 chars), icon (select from sprite ids), order | Services grid, header dropdown, footer, form options |
| **Care Plan** (CPT) | name, who it suits, inclusions (repeater, 4–5), featured (bool), badge label, CTA label, order | Care plans |
| **Testimonial** (CPT) | quote, name, relationship, location, service (relation), photo (optional, consent checkbox required), initials, video URL + poster (optional), approved (bool) | Testimonials (approved only) |
| **Team** (CPT) | name, role, photo, statement, is_founder | Founder panel |
| **Post** (core) | featured image, category (Care guides / Dementia / NRI guides / Health tips), excerpt | Guides: latest 3 |
| **FAQ** (CPT or options repeater) | question, answer, approved (bool), show on homepage, order | FAQ accordion + FAQPage schema (approved only) |

### Homepage options (ACF options page or Customizer)

- Hero: eyebrow, H1, supporting copy, image (with mobile/desktop crops), trust row items, care-manager card text.
- Trust metrics: 5 × {value, label, verified (bool)}. **Only render a metric when `verified` is true**; otherwise hide the band or show the preview flag.
- Google: rating, review count, profile URL, verified (bool). No AggregateRating schema unless sourced live and allowed.
- Audience cards: 3 × {icon, title, text, link label, link URL}.
- Process: 3 × {title, text}.
- NRI banner: eyebrow, heading, copy, image.
- Enquiry: heading, intro, callback hours (placeholder until confirmed), contact details, map URL.
- Global: phone, WhatsApp number and prefilled messages, email, address, social URLs, newsletter embed.

## Form backend

The front end POSTs `FormData` (`name, phone, who, service, city, best_time, message, source, website`) and expects a 2xx to redirect to `/thank-you/`.

- Register a REST route (`hopecare/v1/enquiry`) or use a free form plugin with the same field names.
- Reject if `website` (honeypot) is filled. Add rate limiting; add a CAPTCHA only if spam appears.
- Validate server-side with the same rules as `enquiry-form.js`, store the enquiry (CPT, private), email the care team, and never echo personal data in URLs.
- Without an endpoint the front end shows an honest “not connected, nothing was sent” notice. Keep that behaviour on staging.

## Structured data

Keep the `LocalBusiness` JSON-LD from `index.html`, generated from the global options. Add `FAQPage` only from approved FAQ items that are visible on the page. Never output ratings that are not verified.

## Preview flags

Output `class="is-preview"` on `<html>` only on staging (e.g. `wp_get_environment_type() !== 'production'`).
