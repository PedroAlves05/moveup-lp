# MoveUp Studio: landing page prototypes

Prototypes of the Google Ads landing pages for MoveUp Studio, aimed at software and tech teams in Australia. On every landing page, every button leads to one action: sending a brief. After the brief, people land on a thank-you page where they can book a call.

| Page | What it promotes | Live link | Hero variants |
|---|---|---|---|
| **Vision** | Explainer films (main product) | https://pedroalves05.github.io/moveup-lp/ | `?v=explainer` (default), `?v=motion` |
| **Cadence** | Monthly ad videos, made and run for you | https://pedroalves05.github.io/moveup-lp/cadence/ | `?v=ads` (default), `?v=performance` |
| **All services** | Studio overview: Vision first, then Cadence, Immersion, Momentum and add-ons | https://pedroalves05.github.io/moveup-lp/all-services/ | — |
| **Immersion** | Interactive websites and demos | https://pedroalves05.github.io/moveup-lp/immersion/ | `?v=website` (default), `?v=demo` |
| **Video** | All services, short version: one video and a step-by-step form in a popup | https://pedroalves05.github.io/moveup-lp/video/ | — |
| **Video thanks** | Where the Video page form leads: book a call | https://pedroalves05.github.io/moveup-lp/video/thanks/ | — |
| **Thank you** | Where the other forms lead: next steps and a call booking with the founders | https://pedroalves05.github.io/moveup-lp/thank-you/ | — |

> These are visual and structural references, not production code. The forms do not send anything and there are no tracking tags. The calendar on both thank-you pages is the real Cal.com booking page, so please don't book test calls. The production versions are meant to live on moveupstudio.co.nz at `/lp/<name>`.

## What's in this repository

| Path | What it is |
|---|---|
| [`index.html`](index.html) | Vision page: HTML, CSS and a few lines of JavaScript in one file |
| [`cadence/index.html`](cadence/index.html) | Cadence page, same design system |
| [`all-services/index.html`](all-services/index.html) | All-services page, same design system |
| [`immersion/index.html`](immersion/index.html) | Immersion page, same design system |
| [`video/index.html`](video/index.html) | Video page. `FORM_ENDPOINT` at the top of its script sets where the form is sent |
| [`video/thanks/index.html`](video/thanks/index.html) | Thanks page for the Video page |
| [`thank-you/index.html`](thank-you/index.html) | Thank-you page, same design system |
| [`DEVELOPER-BRIEF.md`](DEVELOPER-BRIEF.md) | Spec for building them: design tokens, sections, hero variants, form fields, tracking events, thank-you page and open items. Written for the Vision page; the other pages share the same tokens, form and tracking |
| [`assets/`](assets) | Fonts, logo, film thumbnails, ad stills, client logos and photos, all taken from moveupstudio.co.nz |

## Page structure

**Vision:** header · hero with the Crossware film · client logos · Vision card and where one film works · how it works · six explainer films · the founders · Google reviews · questions · brief form · footer.

**Cadence:** header · hero with a Crossware ad video · client logos · Cadence card with the four ad shapes and a typical month · plan, make, run, report · ad videos by client · the founders · Google reviews · questions · brief form · footer.

**All services:** header · brand hero with proof strip · client logos · all products in one grid (Vision first) · how a Vision film is made · work from every product · the founders · Google reviews · questions · brief form · footer.

**Immersion:** header · hero with a scroll through the MoveUp site · client logos · Immersion card with three tabs (website, demo, with a film) · from sitemap to launch · films that can live on a site · the founders · Google reviews · questions · brief form · footer.

**Video:** logo · headline, paragraph and brand video on one screen · button that opens a four-step form (service, industry, start, contact) · then its own thanks page with the Cal.com calendar.

**Thank you:** header · thanks and what happens next, with a slot for a short welcome video from the founders · Cal.com calendar to book a 30-minute call · a few films to watch while waiting · footer.

Only the Video page moves on to its thanks page. The other forms don't redirect yet; in production, each one sends people to the thank-you page after the brief is sent.

## Run it locally

Download the repository (**Code → Download ZIP**) and open any `index.html` in a browser. No build step.
