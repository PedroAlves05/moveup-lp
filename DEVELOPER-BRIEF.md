# Landing page — developer brief · MoveUp Vision

Prototype: `index.html` (open it in a browser). It is a visual and structural reference for the Google Ads landing page, not production code. The form does not submit and there are no tags in it.

**Purpose:** destination for Google Ads search traffic in Australia, for **Vision only** (explainer films). It must load fast, match the search term in the headline and convert to **one action: a sent brief**. There is no Cal.com on this page: booking comes after the brief, on a thank-you page (see [After the form](#after-the-form-thank-you-page)).

**Core argument:** *Your buyers get it before the first call.* The hero states it; the Vision card shows what the client gets.

**Production path:** `/lp/<name>` on moveupstudio.co.nz (for example `/lp/explainer-videos`), marked `noindex`. It loads the same scripts as the rest of the site (the GTM loader, `tags.js` and `cta.js`), so tags, cookies and the visitor's source (UTMs, gclid) carry over without extra set-up.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--concrete` | `#F2F2F2` | Light section background |
| `--ink` | `#000000` | Text; dark section background |
| `--white` | `#FFFFFF` | Text on dark; cards, table and inputs |
| `--mid` | `#6B6B6B` | Secondary text |
| `--alto` | `#D9D9D9` | Rules and dividers on light |
| `--line-dark` | `rgba(255,255,255,.16)` | Rules on dark |
| `--gold` | `#C79744` | Review stars only |

**Fonts** (files in `assets/fonts/`, taken from the current site):
- General Sans 400 / 600 for everything. Free under the ITF Free Font License (Fontshare).
- TGS Perfect Condensed 700 for the footer "MOVEUP" wordmark only. Check that the licence covers this use.

**Headings:** weight 400, letter-spacing `-0.045em`, line-height 0.95.
- Hero: `clamp(40px, 4.8vw, 72px)`
- Section (L): `clamp(36px, 5.2vw, 80px)`
- Sub-section (M): `clamp(24px, 2.4vw, 36px)`

**Spacing scale:** 8 / 16 / 24 / 32 / 48 / 64 / 80.

**Section padding (vertical):** 64 mobile · 96 tablet · 128 desktop.

**Side padding:** 20 · 32 · 40.

**Content width:** 1320px.

**Buttons:** square corners (no radius).
- Primary: black with `#F2F2F2` text; inverted on dark sections, except inside the white form card.
- Secondary: underlined link.

## Breakpoints

Written mobile-first, with `min-width: 768px` (tablet) and `min-width: 1025px` (desktop) only. The layout is Flexbox throughout.

## Sections

| # | Section | Background | Layout (desktop) | Notes |
|---|---|---|---|---|
| 1 | Header | Light, sticky | Logo · anchor nav (Vision, Process, Work, FAQ) · Send your brief | Nav hidden below 1025px; CTA stays |
| 2 | Hero | Light | Text (42%) beside the Crossware film (53%) | Fits the first screen on desktop (`min-height: 100vh − nav − 100px`), so the logo strip peeks below. Checked at 1366×768, 1440×900, 1920×1080 and 390×844 |
| 3 | Logos | Dark | Full-width infinite marquee | CSS only, 40s loop, pauses on hover, faded edges. List rendered twice; the copy is `aria-hidden`. Static with `prefers-reduced-motion` |
| 4 | Vision | Light | One card: PayFast film still (55%) · name, short description, 4-row format list, CTA. Below it, "Where one film works": 3 text columns (website, sales calls, ads) | Content from `/our-works/vision-explainer-videos` and `/pricing`. No packages or prices on the LP |
| 5 | How it works | White | 4 steps + 3 facts + mid-page CTA | Step names match the Vision page |
| 6 | Work | Dark | 3 × 2 grid of explainer films, links to Vimeo | |
| 7 | Founders | Light | Photo (sticky) · bios | |
| 8 | Reviews | Dark | 5.0 + 3 Google reviews | Real reviews, all about explainers |
| 9 | FAQ | Light | Title · native `<details>` accordion | Answers taken from the Vision page |
| 10 | Brief | Dark | Text + 3 steps + direct contacts (38%) · white form card (54%) | The only conversion point |
| 11 | Footer | Light | One line · copyright · wordmark | No links |

**CTAs:** every "Send your brief" scrolls to `#brief`. They are in the header, the hero, the Vision card and after the process. Each has `data-cta="brief"` and a `data-cta-location` (`header`, `hero`, `vision`, `mid`). The submit button has `data-cta-location="form"`.

## Hero variants (one per ad group)

Swapped with `?v=`. The active variant also fills the hidden `lp_variant` field.

| `?v=` | Ad group | H1 | Lede |
|---|---|---|---|
| `explainer` (default) | Explainer | Explainer videos for software and tech brands | One film that shows what your product does, cut into short versions for your ads. Your buyers get it before the first call. |
| `motion` | Motion graphics / product video | Motion design for software and tech brands | One animated film, drawn for your brand and cut into short versions for your ads. Your buyers get the product before the first call. |

## The form (production)

Same pattern as the brief form on `/contact-us` (Netlify Forms):

| Field | Name | Type | Notes |
|---|---|---|---|
| Your name | `name` | text, required | |
| Work email | `email` | email, required | Used for Enhanced Conversions / Meta advanced matching, never sent to GA4 |
| What are you after? | `product` | select, required | Same values as the site: `Vision` (pre-selected), `Cadence`, `Add-on`, `Not sure yet`. Feeds `product_interest` |
| When do you need it? | `timeline` | select, required | In the next month · In 1 to 3 months · In 3 months or more · Just exploring |
| What's hard to explain? | `message` | textarea, required | |

**Hidden fields**, present in the published HTML (Netlify only accepts fields that exist there):
`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `gclid`, `gbraid`, `wbraid`, `fbclid`, `li_fat_id`, `landing_page`, `lp_variant`.

In production, `cta.js` fills the hidden fields. The prototype only reads the URL.

**Form attributes:** `name="brief"` and `data-form-id="brief_form"`. Also add the site's `form-name` and `bot-field` honeypot.

**Events:**
- `form_start` on the first interaction.
- `generate_lead` only after Netlify answers OK, with `product_interest` and `lead_id`.
- `film_play` on clicks on the hero film, the PayFast film and the work cards (they carry `data-film`).
- `faq_click` comes from the GTM, through `<summary>`.

## After the form: thank-you page

After Netlify answers OK, fire `generate_lead`, then send the visitor to a thank-you page (for example `/lp/<name>/thanks`, also `noindex`).

| Element | Content |
|---|---|
| Confirmation | Short line that the brief is with Greg and Hannah |
| Next step | "Book a call with the founders": a 30-minute call |
| Booking | The founders' Cal.com calendar (`clarity-call`), **embedded** on the page as on `/contact-us`, not opened in a new tab, so `booked_call` is measured and the booking keeps the UTMs and gclid |

The prototype does not redirect: it shows a short thank-you message in place of the form.

## Performance

- No WebGL or scroll-driven animation. The only motion is the hero fade-up and the logo marquee; both respect `prefers-reduced-motion`.
- The hero preview video is 98 KB, muted and looping, with a poster. Full films open on Vimeo.
- Lazy-load every image below the hero. The prototype loads them eagerly so they show in review screenshots.
- Target: LCP under 2.5s on mobile 4G.

## Assets

| File | What it is |
|---|---|
| `img/logo-moveup-on-light.png` / `-on-dark.png` | MoveUp mark, black / white versions |
| `video/crossware-preview.mp4` + `work/crossware-explainer.webp` | Hero film preview and poster |
| `video/wordmark-fill-poster.webp` | Texture inside the footer wordmark |
| `work/*.webp` | Explainer film thumbnails |
| `process/*.webp` | Pearl Diver styleframe, storyboard and animation frames |
| `logos/*.webp` | Client logos, white |
| `img/founders-greg-hannah.webp`, `reviews/*.webp` | Founders and reviewer photos |

All taken from moveupstudio.co.nz. The logo is a 367×240 PNG; an SVG would look sharper in the header.

## Open items

- [ ] **Prices and packages:** public on `/pricing` (Good / Better / Best). This LP leaves them out by decision; the FAQ says there are three packages.
- [ ] **Award name:** confirm the exact wording ("2026 Telly Silver, B2B category").
- [ ] **AspectPT claim** ("conversion doubled after the video"): use only with client approval.
- [ ] **Client logos** (Xero, Samsung, Nokia, Volkswagen, TSB…): confirm each can appear in paid traffic.
- [ ] **"About 6 weeks":** comes from the home page. Confirm it still holds for the new packages.
- [ ] **Thank-you page:** confirm its URL and the exact wording.
