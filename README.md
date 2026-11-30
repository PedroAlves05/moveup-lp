# MoveUp Vision: landing page prototype

Prototype of the Google Ads landing page for **MoveUp Vision** (explainer films), aimed at software and tech teams in Australia. Every button on the page leads to one action: sending a brief.

**View it live:** https://pedroalves05.github.io/moveup-lp/

| Hero variant | Ad group | Link |
|---|---|---|
| `explainer` (default) | Explainer videos | https://pedroalves05.github.io/moveup-lp/ |
| `motion` | Motion graphics / product video | https://pedroalves05.github.io/moveup-lp/?v=motion |

> This is a visual and structural reference, not production code. The form does not send anything and there are no tracking tags. The production version is meant to live on moveupstudio.co.nz at `/lp/<name>`.

## What's in this repository

| Path | What it is |
|---|---|
| [`index.html`](index.html) | The whole page: HTML, CSS and a few lines of JavaScript in one file |
| [`DEVELOPER-BRIEF.md`](DEVELOPER-BRIEF.md) | Spec for building it: design tokens, sections, hero variants, form fields, tracking events, thank-you page and open items |
| [`assets/`](assets) | Fonts, logo, film thumbnails, client logos and photos, all taken from moveupstudio.co.nz |

## Page structure

1. Header with one button: Send your brief
2. Hero with the Crossware film
3. Client logos
4. Vision: what you get, and where one film works
5. How it works
6. Work: six explainer films
7. The founders
8. Google reviews
9. Questions
10. Brief form (the only conversion point), followed by a thank-you page to book a call
11. Footer

## Run it locally

Download the repository (**Code → Download ZIP**) and open `index.html` in a browser. No build step.
