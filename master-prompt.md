# PROJECT: Hope Care — Premium Homepage Design & Development

## 1. Your role

Act as a senior UI/UX designer, creative director, design system architect, accessibility specialist and front-end developer with extensive experience in premium healthcare and service-based websites.

Your task is to design and develop a complete, high-fidelity, responsive homepage for Hope Care, an in-home elder care service provider based in Kolkata, India.

The final website must look like a professionally designed, custom Figma design implemented by an experienced front-end development team.

It must not look like a generic AI-generated website, a Bootstrap template or a traditional hospital website.

## 2. Mandatory reference files

Before writing any code, thoroughly inspect the following client-provided files:

- `HopeCare_Brand_Guide.docx`
- `HopeCare_Site_Map.docx`
- `HopeCare_Homepage_Wireframe_Desktop.webp`
- `HopeCare_Homepage_Wireframe_Mobile.webp`

Use these files as the primary source of truth.

Reference priority:

1. Brand Guide for colours, typography, spacing, components, accessibility and visual identity.
2. Desktop and mobile wireframes for homepage structure, content hierarchy, placement and responsive behaviour.
3. Site Map for navigation, internal URLs, user journeys and future CMS architecture.

Where the references differ, document the discrepancy and use the Brand Guide for visual styling and the wireframes for homepage composition.

Do not silently change approved requirements.

The mobile wireframe is one continuous scrolling page presented in four columns. Do not implement it as four separate pages or columns.

## 3. Scope of work

Design and develop the homepage only.

Create a reusable design system that can later be extended to the remaining pages.

Do not develop all the internal pages at this stage. However, use the correct internal URLs from the supplied Site Map.

The final website will be integrated into WordPress. Keep the frontend modular, reusable and easy to migrate into WordPress templates and custom content types.

Inspect the existing project structure before selecting technologies. Preserve the existing framework if one is already configured.

If the project is empty, use:

- Semantic HTML5
- Modern CSS3
- CSS custom properties
- CSS Grid and Flexbox
- Vanilla JavaScript
- Lucide SVG icons or another single approved outline icon family

Do not introduce React, Next.js, Tailwind CSS, Bootstrap or unnecessary dependencies unless the existing project requires them.

## 4. Brand understanding

Hope Care provides coordinated medical and non-medical support for senior citizens living at home in Kolkata.

Services include doctor visits, nursing, dementia care, rehabilitation, emergency assistance, companionship, wellness and everyday support.

The brand's core differentiator is a dedicated care manager who coordinates care and keeps families informed.

Target audiences:

- Adult children living in Kolkata.
- Families living elsewhere in India.
- NRIs and families living abroad.
- Senior citizens who need support at home.

The website should make visitors feel that their parents will receive respectful, dependable and coordinated care.

Brand personality:

- Caring, but not sentimental.
- Credible, but not corporate.
- Premium, but not luxurious.
- Calm, but not visually boring.
- Local, authentic and human.
- Professional, but approachable.

Avoid fear-based marketing, exaggerated claims and unnecessary medical jargon.

## 5. Visual design direction

Create a warm, premium, editorial healthcare website with a clear conversion hierarchy.

Use:

- Authentic Indian and Bengali senior-care photography.
- Warm natural lighting.
- Refined serif headings.
- Carefully balanced typography.
- Generous whitespace.
- Structured content grids.
- Subtle borders.
- Consistent iconography.
- Natural visual rhythm between sections.
- Carefully considered image crops.
- Clear, accessible call-to-action buttons.

Avoid:

- Generic hospital stock photographs.
- Western senior-care imagery that does not reflect Kolkata.
- Excessive rounded pill-shaped components.
- Glassmorphism.
- Neon colours.
- Large decorative gradients.
- Heavy shadows.
- Random floating decorative elements.
- Excessive animations.
- Oversized headings that break the approved typography scale.
- Repetitive, monotonous card layouts.
- Unnecessary badges and promotional labels.
- Fake awards, certifications or trust claims.

The final design should feel deliberately art-directed rather than automatically assembled.

## 6. Build the design system first

Create a dedicated design token stylesheet before implementing the homepage.

### Colour tokens

```css
:root {
    --color-primary: #0F5C5C;
    --color-primary-dark: #0B4545;
    --color-primary-soft: #E8F3F2;

    --color-accent: #B45309;
    --color-whatsapp: #15803D;

    --color-text: #1F2933;
    --color-text-muted: #5F6B76;

    --color-background: #FFFFFF;
    --color-background-warm: #FAF6EF;

    --color-border: #C9D3D8;
    --color-error: #B42318;

    --font-heading: "Lora", Georgia, serif;
    --font-body: "Inter", system-ui, sans-serif;

    --container-width: 1200px;

    --radius-card: 16px;
    --radius-button: 12px;
    --radius-input: 12px;
    --radius-pill: 999px;

    --shadow-soft: 0 4px 16px rgba(15, 92, 92, 0.08);

    --space-1: 4px;
    --space-2: 8px;
    --space-3: 12px;
    --space-4: 16px;
    --space-5: 24px;
    --space-6: 32px;
    --space-7: 48px;
    --space-8: 64px;
    --space-9: 96px;
}
```

The teal palette is provisional until the master logo colours are confirmed. Do not independently recolour or redraw the existing logo.

Colour distribution:

- Approximately 60% white and Warm Sand.
- Approximately 25% teal and teal tints.
- Approximately 10% Ink text.
- No more than 5% Warm Amber.

Warm Amber is reserved for primary conversion actions.

WhatsApp Green must only be used for WhatsApp-related actions.

Use Slate for meaningful form borders. Border Grey is for decorative borders only.

### Typography

Use Lora for headings and Inter for body text, navigation, buttons and forms.

Desktop:

- H1: 48px / 56px, weight 700.
- H2: 36px / 44px, weight 600.
- H3: 24px / 32px, weight 600.
- Large body: 20px / 32px.
- Body: 17px / 28px.
- Buttons: 17px, weight 600.
- Captions: 14px / 20px.

Mobile:

- H1: 32px / 40px.
- H2: 26px / 34px.
- H3: 20px / 28px.
- Large body: 18px / 28px.
- Body: 16px / 26px.
- Buttons: 16px.
- Captions: 14px / 20px.

Use sentence case.

Keep reading text left-aligned and approximately 60–75 characters per line where practical.

Self-host WOFF2 fonts with `font-display: swap` where font assets are available.

Reserve Noto Sans Bengali for future Bengali-language pages.

### Grid and spacing

- Desktop maximum content width: 1200px.
- Desktop reference viewport: 1440px.
- Desktop grid: 12 columns.
- Desktop gutter: 24px.
- Tablet grid: 8 columns.
- Mobile grid: 4 columns.
- Mobile horizontal margin: 16px.
- Mobile reference viewport: 390px.
- Minimum supported width: 360px.
- Desktop section spacing: approximately 96px vertically.
- Mobile section spacing: approximately 48px vertically.

Breakpoints:

- 360px
- 768px
- 1024px
- 1280px

Use the approved spacing scale consistently.

## 7. Homepage section-by-section implementation

Preserve the following 14-section sequence exactly.

### SECTION 01 — Header and navigation

Create a clean white header with the existing Hope Care logo aligned left.

Desktop navigation:

- Home
- Services
- Care Plans
- NRI & Families
- About
- Blog
- Contact

Right-side actions:

- Call now — teal outlined button with phone icon.
- Book a free assessment — Warm Amber button.

The Services menu must contain an accessible dropdown linking to all six service pages.

Use the exact sitemap URLs.

Desktop header should be approximately 80px high, subject to accessibility and logo clear-space requirements.

Mobile header:

- Logo on the left.
- Visible telephone icon.
- Hamburger menu icon.
- Expandable Services submenu.
- Assessment CTA inside the mobile menu.

Do not redesign, stretch or recolour the logo.

If the master logo is missing, use a clearly identified temporary placeholder and report the missing asset.

### SECTION 02 — Hero

Background: Warm Sand.

Create a balanced two-column desktop layout.

Left column:

Eyebrow:

ELDER CARE IN KOLKATA

H1:

Trusted in-home elder care in Kolkata

Supporting copy:

Doctors, nurses and caregivers at your parents’ home, coordinated by one dedicated care manager.

Primary action:

Book a free assessment

Secondary actions:

- Call now
- WhatsApp us

Below the buttons, include the compact trust-information row from the wireframe.

The Google rating must be treated as pending verification.

Right column:

A large, authentic photograph of an Indian senior citizen interacting naturally with a professional caregiver inside a comfortable Kolkata home.

Photography should feel warm, reassuring and realistic.

Include the small overlapping care-manager information card shown in the desktop wireframe.

Do not add unnecessary decorative elements.

Mobile behaviour:

- Eyebrow and headline first.
- Supporting copy.
- Full-width primary CTA.
- Call and WhatsApp buttons side by side.
- Trust information.
- Hero photograph below the content.

No hero carousel, background video or autoplay.

Keep the hero image below 150KB in its production WebP format.

### SECTION 03 — Trust metrics

Create a full-width Hope Teal section containing five trust metrics.

Metrics:

- Years of care.
- Families served.
- Care visits.
- Emergencies handled.
- Google rating.

Desktop:

Display all five metrics in one horizontal row using evenly balanced tiles.

Mobile:

- First four metrics in a two-column grid.
- Google rating in a full-width final tile.

Use large Lora numerals and concise Inter labels.

The wireframe contains placeholder numbers such as XX+, X,XXX+ and 4.8.

Do not treat these as verified business statistics.

Keep them clearly marked as placeholders in the development preview and configurable through future CMS fields.

### SECTION 04 — Who is it for?

Background: White.

Heading:

Care for your parents, wherever you are

Supporting line:

Choose the path that fits your family.

Create three audience cards:

1. Living in Kolkata
   - CTA: Book assessment

2. Elsewhere in India
   - CTA: Request a callback

3. Living abroad (NRI)
   - CTA: See how NRI care works

Each card contains:

- Relevant outline icon.
- Heading.
- Short, respectful supporting description.
- Text action with arrow.

Desktop: three equal columns.

Mobile: vertically stacked cards with the icon positioned beside the content where practical.

The NRI card links to `/nri-elder-care/`.

### SECTION 05 — Services overview

Background: Soft Teal.

Heading:

Everything your parents need, at home

Supporting line:

Medical, non-medical, emergency and wellness support, under one care plan.

Create six service cards:

1. Doctor at Home
2. Nursing Care
3. Dementia Care
4. Rehabilitation & Physio
5. Emergency & Ambulance
6. Companionship & Non-Medical

Each service card includes:

- Consistent 24px outline icon.
- Service name.
- One or two lines of supporting copy on desktop.
- Learn more action.
- Accessible whole-card link.

Desktop: three columns and two rows.

Mobile: two columns and three rows, following the supplied wireframe.

Mobile cards may use a compact presentation with service title, icon and arrow.

Use white cards, 16px corner radius and subtle borders.

Bottom action:

View all services

Link to `/services/`.

Do not create a seventh Wellness service page. Wellness belongs within Companionship and Non-Medical and the Services hub.

### SECTION 06 — How it works

Background: White.

Heading:

How it works

Create a three-step process:

1. Free assessment
2. Personalised care plan
3. Care begins, family stays informed

Desktop:

- Three horizontal steps.
- Numbered teal circles.
- Subtle connecting line.
- Short descriptions below each step.

Mobile:

- Vertical timeline.
- Numbered circles on the left.
- Content on the right.
- Vertical connecting line.

Bottom primary CTA:

Book a free assessment

Keep the process reassuring, straightforward and visually clear.

### SECTION 07 — Care plans

Background: Warm Sand.

Heading:

Care plans that fit your family

Supporting copy:

Explain that care requirements and pricing are agreed after a free, face-to-face assessment.

Create three plan cards.

Each card contains:

- Plan name.
- Who the plan suits.
- Four or five inclusion rows with check icons.
- Enquire button.

The centre plan is visually emphasised with:

- Hope Teal border.
- Soft Teal “Most chosen” badge.
- Warm Amber Enquire button.

Other plan buttons use the teal outline style.

Desktop: three cards in one row.

Mobile:

- Horizontally scrollable, touch-friendly cards.
- Centre plan initially visible.
- Partial next card visible where appropriate.
- Accessible pagination controls.
- No autoplay.

Bottom link:

Compare all plans

Link to `/care-plans/`.

Plan names, inclusions, prices and the “Most chosen” designation are provisional until confirmed by the client.

Do not invent pricing or imply an unverified plan is actually the most popular.

### SECTION 08 — NRI and families banner

Background: Hope Teal.

Desktop: two-column content and image composition.

Left content:

Eyebrow:

FOR NRIs AND FAMILIES OUTSIDE KOLKATA

Heading:

Living abroad? Your parents in Kolkata are not alone.

Supporting copy:

Regular updates, 24x7 emergency response and one person to call. We work in your time zone.

Actions:

- Request a callback (any time zone).
- WhatsApp us.

Right image:

An authentic Indian senior couple video-calling their adult children living abroad, in a comfortable home environment.

Use white text, Warm Amber primary CTA and WhatsApp Green secondary action.

Mobile:

- Content first.
- Stacked full-width buttons.
- Photograph below.

The callback action should direct visitors to the enquiry form and support a preferred callback time or time zone.

### SECTION 09 — Testimonials and Google reviews

Background: White.

Heading:

Families trust Hope Care

Supporting line:

Real stories and live Google reviews.

Desktop layout:

- Google review summary card.
- Three testimonial cards, including a video-testimonial format where approved assets exist.

Google review summary:

- Google brand mark.
- Rating.
- Star display.
- Review count.
- Read reviews on Google action.

Testimonial cards:

- Quotation.
- Customer name.
- Relationship.
- Location.
- Service received.
- Photo or initials.
- Optional video thumbnail.

Mobile:

- Google review summary first.
- Swipeable testimonial cards.
- Accessible pagination indicators.
- See all stories link.

Link to `/testimonials/`.

Do not fabricate testimonials, names, review counts, ratings or customer photographs.

If verified content is unavailable, display clearly labelled development placeholders.

Do not simulate a live Google review integration.

### SECTION 10 — Why families choose Hope Care

Background: Soft Teal.

Heading:

Why families choose Hope Care

Create four feature cards:

- Dedicated care manager.
- Doctor on call.
- 24x7 emergency support.
- Verified, trained caregivers.

Each feature includes:

- Consistent outline icon.
- Feature heading.
- Short supporting explanation.

Desktop: four cards in one row.

Mobile: two-column grid.

Below the feature cards, add a founder statement panel.

Include:

- Founder photograph or approved placeholder.
- Short founder statement.
- Founder name and designation.

Do not invent the founder’s identity or quotation.

### SECTION 11 — Guides for families

Background: White.

Heading:

Guides for families

Desktop header includes:

View all articles

Create three editorial article cards with:

- Featured photograph.
- Category label.
- Article title.
- Short excerpt.
- Read more action.

Use the approved blog categories:

- Care guides.
- Dementia.
- NRI guides.
- Health tips.

Desktop: three columns.

Mobile:

- Compact horizontal article cards.
- Thumbnail on the left.
- Category, title and content on the right.
- View all articles link below.

Link the section to `/blog/`.

Use approved article content when available. Otherwise, mark example articles as draft content.

### SECTION 12 — Frequently asked questions

Background: Soft Teal.

Desktop:

- Left column contains heading, supporting text and WhatsApp CTA.
- Right column contains accordion questions.

Heading:

Common questions

Questions:

1. How does the free assessment work?
2. How are caregivers verified?
3. What happens in an emergency?
4. Can I arrange care from abroad?
5. How are plans priced?

Use white accordion panels with subtle borders and plus/minus icons.

The first item may be open initially, matching the wireframe.

Mobile:

- Heading above accordion.
- Full-width accordion panels.
- Large touch targets.

Implement accessible accordion behaviour using native buttons, `aria-expanded` and associated content regions.

Do not invent medical policies, response guarantees or caregiver verification procedures.

Use approved answers or clearly identified draft answers.

Only include FAQ structured data when corresponding approved answers are visible on the page.

### SECTION 13 — Enquiry and contact

Background: Warm Sand.

Desktop: two-column layout.

Left column:

Heading:

Talk to a care manager

Supporting copy:

Tell us a little about your parents. We will call back within [X] hours.

Contact details:

Phone: +91 8240065815

Email: info@hopecare.services

Address: 13 Green Park, Block B, Kolkata 700089, India

WhatsApp: Chat with the founder.

Include a map panel below the contact details.

Right column:

White enquiry form card.

Form heading:

Book a free assessment

Fields:

- Your name.
- Phone / WhatsApp.
- Who needs care?
- Service needed.
- City / country.
- Best time to call.
- Message (optional).

Primary submit button:

Book a free assessment

Include the privacy reassurance line below the button.

Form requirements:

- Persistent labels above all inputs.
- Minimum 52px input height.
- Slate input borders.
- 12px input radius.
- Accessible select fields.
- Appropriate telephone input type.
- Clear required-field indicators.
- Inline validation.
- Error messages with text and icon.
- Keyboard-accessible interaction.
- Loading and success states.

Mobile:

- Heading and supporting text.
- Form first.
- Contact details below the form.
- Map at the end.

Use a real submission endpoint only if one already exists or is explicitly supplied.

Otherwise, implement frontend validation and document the backend integration requirement. Do not falsely display a successful submission.

When connected to a real backend, successful submissions should lead to `/thank-you/`.

Do not invent the callback response time.

### SECTION 14 — Footer

Background: Deep Teal.

Create a clean, structured footer.

Desktop columns:

1. Logo and short brand description.
2. Services.
3. Company.
4. Contact.

Services links:

- Doctor at Home.
- Nursing Care.
- Dementia Care.
- Rehabilitation & Physiotherapy.
- Emergency & Ambulance.
- Companionship & Non-Medical.

Company links:

- About.
- Care Plans.
- NRI & Families.
- Testimonials.
- FAQ.
- Blog.

Contact:

- Phone.
- Email.
- Address.

Include social links and newsletter functionality as required by the Site Map, provided approved accounts and integration details are available.

Bottom row:

- Copyright.
- Privacy & Terms.

Mobile:

- Logo and description first.
- Services and Company links in two columns.
- Contact details below.
- Copyright and legal links last.

Use the supplied white logo variant only if available. Otherwise, use the original logo on an appropriate light background.

## 8. Sticky mobile conversion bar

Implement a fixed bottom action bar on mobile.

Three actions:

- Call.
- WhatsApp.
- Enquire.

Visual styling:

- Call: white background with Hope Teal outline.
- WhatsApp: WhatsApp Green.
- Enquire: Warm Amber.

Requirements:

- Approximately 56px high, plus safe-area padding.
- Minimum 48px touch targets.
- Visible throughout the mobile homepage.
- Respect `env(safe-area-inset-bottom)`.
- Do not cover content, footer links, form inputs or cookie notices.
- Adjust visibility or positioning when a mobile keyboard is active.

Call action:

`tel:+918240065815`

Enquire action:

Scroll to the enquiry form and move focus appropriately.

WhatsApp action:

Use a configurable, client-confirmed WhatsApp number and a relevant prefilled message.

On desktop, implement the floating WhatsApp action specified in the Site Map.

## 9. Approved internal URL structure

Use these exact paths:

```text
/
/about/
/services/
/services/doctor-at-home/
/services/nursing-care/
/services/dementia-care/
/services/rehabilitation-physiotherapy/
/services/emergency-ambulance/
/services/companionship-non-medical/
/care-plans/
/nri-elder-care/
/testimonials/
/faq/
/contact/
/legal/
/blog/
/blog/[slug]/
/thank-you/
```

Do not invent alternative slugs.

Do not build the remaining pages as part of this homepage task.

## 10. Photography and asset direction

Use approved local assets whenever available.

If photography is missing, create a documented asset requirement list rather than using random remote image URLs.

Required image directions:

Hero image:
Authentic Indian senior receiving respectful support from a caregiver in a Kolkata home. Natural daylight, genuine expressions, warm neutral interiors.

NRI banner:
Indian senior parents having a video conversation with their adult children abroad.

Founder image:
Professional, approachable portrait of the actual founder.

Testimonial images:
Actual approved family photographs, or initials where consent is unavailable.

Blog image 01:
A caregiver supporting a senior citizen during a routine home health check.

Blog image 02:
A respectful everyday interaction with an older adult receiving dementia support.

Blog image 03:
An Indian senior using a phone or tablet to communicate with family abroad.

All imagery must follow a consistent, subtle warm colour grade.

Avoid excessive staged smiles, hospital corridors, artificial medical scenes and imagery portraying seniors as helpless.

Technical requirements:

- WebP format.
- Responsive image sources.
- Explicit width and height attributes.
- Hero image below 150KB.
- Other images below 80KB where practical.
- Lazy-load below-the-fold imagery.
- Descriptive alt text.
- No lazy loading on the primary hero image.

Never present generated or stock photography as actual Hope Care clients or staff.

## 11. Interaction and motion

Keep interactions subtle and purposeful.

Implement:

- Desktop Services dropdown.
- Mobile navigation drawer.
- Expandable mobile Services submenu.
- FAQ accordion.
- Mobile care-plan slider.
- Mobile testimonial slider.
- Smooth enquiry-section navigation.
- Form validation.
- Click-to-call.
- Configurable WhatsApp actions.
- Accessible hover and focus states.

Use short transitions of approximately 150–250ms.

Respect `prefers-reduced-motion`.

No autoplay carousels, parallax effects, animated counters or unnecessary scroll animations.

## 12. Accessibility requirements

Comply with WCAG 2.1 AA.

Mandatory:

- One H1 per page.
- Logical heading hierarchy.
- Semantic landmarks.
- Skip-to-content link.
- Visible keyboard focus.
- 3px Hope Teal focus outline with 2px offset, or an equivalent contrasting focus treatment on dark backgrounds.
- Minimum 48px touch targets.
- At least 8px between touch targets.
- Body text no smaller than 16px.
- Minimum 4.5:1 contrast for normal text.
- Minimum 3:1 contrast for large text and meaningful UI components.
- Persistent form labels.
- Accessible error messages.
- Meaningful image alt text.
- Full keyboard navigation.
- No disabled pinch-to-zoom.
- Support 200% text resizing.

The design must be comfortable for older adults, not only younger visitors.

## 13. SEO requirements

Implement a clean, semantic homepage structure.

Include:

- A draft SEO title targeting in-home elder care in Kolkata.
- A draft meta description.
- Canonical URL configuration.
- Open Graph metadata.
- Social sharing image configuration.
- Appropriate heading hierarchy.
- Descriptive internal links.
- Structured data based only on approved business information.

Prepare suitable organisation or local-business structured data using verified information.

Do not publish fabricated aggregate-rating schema.

Do not add hidden FAQ content solely for SEO.

## 14. Performance requirements

Optimise for mobile users on 4G connections.

Targets, subject to final production hosting and integrations:

- Lighthouse Performance: 90+.
- Lighthouse Accessibility: 95+.
- Lighthouse SEO: 95+.
- LCP: below 2.5 seconds.
- CLS: below 0.1.
- INP: below 200ms.

Avoid unnecessary libraries, icon fonts, large scripts, render-blocking resources and third-party widgets.

Prefer inline SVG icons, local assets and lightweight JavaScript.

Use progressive enhancement wherever possible.

Do not claim performance scores unless actually measured.

## 15. Recommended project structure

If the project is empty, use a clean structure similar to:

```text
hope-care/
├── index.html
├── assets/
│   ├── css/
│   │   ├── tokens.css
│   │   ├── base.css
│   │   ├── components.css
│   │   ├── homepage.css
│   │   └── responsive.css
│   ├── js/
│   │   ├── main.js
│   │   ├── navigation.js
│   │   ├── accordion.js
│   │   ├── carousel.js
│   │   └── enquiry-form.js
│   ├── images/
│   ├── icons/
│   └── fonts/
├── references/
├── docs/
│   ├── DESIGN-SYSTEM.md
│   ├── ASSET-REQUIREMENTS.md
│   ├── CONTENT-PLACEHOLDERS.md
│   ├── WORDPRESS-HANDOFF.md
│   └── QA-REPORT.md
└── README.md
```

Adapt this structure if an existing framework or WordPress theme is already present.

Keep components isolated and reusable.

Do not modify unrelated existing files.

## 16. WordPress integration readiness

The final website will use WordPress.

Prepare the frontend for reusable WordPress template parts:

- Header.
- Footer.
- Hero.
- Trust metrics.
- Audience cards.
- Services grid.
- Process timeline.
- Care plans.
- NRI banner.
- Testimonials.
- Why Hope Care.
- Blog cards.
- FAQ.
- Enquiry form.
- Mobile sticky bar.

Future CMS-managed content types:

- Services.
- Care Plans.
- Testimonials.
- Team.
- Blog.

Keep dynamic content separate from component styling and interaction logic.

Do not require a specific paid WordPress plugin unless explicitly approved.

Document how the static frontend can be converted into WordPress templates and editable content fields.

## 17. Content integrity

The wireframes contain placeholder text and unconfirmed business information.

Do not fabricate:

- Years of operation.
- Number of families served.
- Number of care visits.
- Number of emergencies handled.
- Google ratings or review counts.
- Founder name or quotation.
- Testimonials.
- Plan names and prices.
- Plan popularity.
- Caregiver credentials.
- Response-time guarantees.
- Partner organisations.
- Certifications.
- Social account URLs.

Create a `CONTENT-PLACEHOLDERS.md` file listing all information that needs client approval.

Preserve the wireframe's approved headings and CTA labels.

Where supporting content is missing, write concise draft copy consistent with the Brand Guide and clearly identify it as draft content in the handoff documentation.

## 18. Development workflow

Follow this order:

Phase 1 — Reference analysis

Inspect all four client files and the existing project.

Create a concise implementation plan, identify discrepancies and list missing assets.

Phase 2 — Design system

Implement colour tokens, typography, spacing, buttons, form controls, icons, card styles and responsive layout foundations.

Phase 3 — Desktop composition

Implement all 14 homepage sections using the 1440px desktop wireframe as the visual structure.

Phase 4 — Responsive implementation

Implement the mobile-first behaviour shown in the 390px wireframe and adapt intermediate tablet and laptop layouts.

Phase 5 — Interactions

Implement navigation, dropdowns, accordions, sliders, form validation and sticky conversion actions.

Phase 6 — Visual quality assurance

Run the website locally.

Inspect full-page screenshots and refine typography, alignment, spacing, visual balance and image placement.

Do not stop after generating the initial code.

Phase 7 — Technical quality assurance

Check accessibility, responsive layouts, links, console errors, form behaviour and performance.

Phase 8 — Handoff

Provide documentation, asset requirements, content placeholders and WordPress integration notes.

## 19. Responsive testing

Test the completed homepage at:

- 360px.
- 390px.
- 430px.
- 768px.
- 1024px.
- 1280px.
- 1440px.
- 1920px.

Verify:

- No unintended horizontal overflow.
- No overlapping elements.
- No broken images.
- No clipped text.
- No inaccessible buttons.
- No inconsistent card heights within rows.
- No sticky bar covering content.
- No broken dropdowns.
- No inaccessible accordion states.
- No layout shifts from images.
- No JavaScript console errors.
- No dead or misleading conversion actions.

Use Playwright or available browser-testing tools to capture full-page screenshots at 1440px and 390px.

Compare those screenshots with the supplied wireframes.

Do not claim browser testing was completed if browser tools are unavailable.

## 20. Final acceptance criteria

The final homepage must:

1. Preserve the exact 14-section sequence.
2. Follow the supplied desktop and mobile wireframes.
3. Use the approved Brand Guide.
4. Look professionally designed by an experienced human UI/UX designer.
5. Communicate warmth, trust, dignity and credibility.
6. Use consistent design tokens and components.
7. Be fully responsive and accessible.
8. Prioritise assessment, telephone and WhatsApp conversions.
9. Avoid fabricated business information.
10. Be ready for future WordPress integration.
11. Include complete source code and documentation.
12. Include a list of missing assets and unconfirmed content.
13. Include actual QA results and screenshots where tools permit.

Do not merely provide a design explanation or implementation plan.

After analysing the references, proceed with the actual homepage design and development.

Make the best reasonable design decisions within the approved constraints, document any deviations, and refine the implementation until it meets the acceptance criteria.
