# MoveUp Studio: landing page prototypes

Prototypes of the Google Ads landing pages for MoveUp Studio, aimed at software and tech teams in Australia. On every page, every button leads to one action: sending a brief.

| Page | What it promotes | Live link | Hero variants |
|---|---|---|---|
| **Vision** | Explainer films (main product) | https://pedroalves05.github.io/moveup-lp/ | `?v=explainer` (default), `?v=motion` |
| **Cadence** | Monthly ad videos, made and run for you | https://pedroalves05.github.io/moveup-lp/cadence/ | `?v=ads` (default), `?v=performance` |
| **All services** | Studio overview: Vision first, then Cadence, Immersion, Momentum and add-ons | https://pedroalves05.github.io/moveup-lp/all-services/ | — |

> These are visual and structural references, not production code. The forms do not send anything and there are no tracking tags. The production versions are meant to live on moveupstudio.co.nz at `/lp/<name>`.

## What's in this repository

| Path | What it is |
|---|---|
| [`index.html`](index.html) | Vision page: HTML, CSS and a few lines of JavaScript in one file |
| [`cadence/index.html`](cadence/index.html) | Cadence page, same design system |
| [`all-services/index.html`](all-services/index.html) | All-services page, same design system |
| [`DEVELOPER-BRIEF.md`](DEVELOPER-BRIEF.md) | Spec for building them: design tokens, sections, hero variants, form fields, tracking events, thank-you page and open items. Written for the Vision page; the other two share the same tokens, form and tracking |
| [`assets/`](assets) | Fonts, logo, film thumbnails, ad stills, client logos and photos, all taken from moveupstudio.co.nz |

## Page structure

**Vision:** header · hero with the Crossware film · client logos · Vision card and where one film works · how it works · six explainer films · the founders · Google reviews · questions · brief form · footer.

**Cadence:** header · hero with a Crossware ad video · client logos · Cadence card with the four ad shapes and a typical month · plan, make, run, report · ad videos by client · the founders · Google reviews · questions · brief form · footer.

**All services:** header · brand hero with proof strip · client logos · all products in one grid (Vision first) · how a Vision film is made · work from every product · the founders · Google reviews · questions · brief form · footer.

After the form, each page is meant to send people to a thank-you page where they can book a call with the founders.

## Run it locally

Download the repository (**Code → Download ZIP**) and open any `index.html` in a browser. No build step.
