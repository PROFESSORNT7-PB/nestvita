# NestVita

NestVita is a health and wellbeing website built like a house. Instead of a
list of articles, you walk through a front door and explore twenty rooms —
every room is a health topic, with its own 360° panorama and a full, friendly
guide covering what to do, how to do it, how much of it you need each day, and
what it actually does for you.

**Live site:** https://nestvita.pages.dev

## The rooms

- **Moving** — Gym & Strength, Cardio Studio, Swimming Pool, Yoga & Flexibility, Muscle Building Room, Fat Loss Studio, Home Workout Corner, Sports Hall
- **Eating** — Diet & Nutrition, Supplements Shelf
- **Resting** — Sleep & Recovery Room, Mental Health Room
- **Every stage of life** — Women's Fitness Studio, Senior Fitness Room, Children & Parenting Wing
- **Care** — Physiotherapy Room, The Doctor's Chamber, Sexual Health Wing
- **Tools & stories** — Calculators Room, Success Stories Gallery

## Features

- A 360° panorama in every room, so each topic feels like a place, not a page
- A goal finder on the home page — pick what you want to improve and it walks you to the right room
- Built-in translation into 100+ languages, no plugins or page reloads
- A reading lock that steps you through long guides one screen at a time, so nothing gets skimmed past
- Working health calculators: BMI, TDEE (daily calories) and daily water intake
- Fresh content in every room, every day, plus a "Fresh Today" feature on the home page
- The site is supported by unobtrusive advertising (Adsterra) — no popunders, nothing that jumps in your face

## Run it locally

There is no build step and nothing to install. Either open `index.html`
straight in a browser, or serve the folder with any static server:

```bash
python3 -m http.server
# or
npx serve .
```

Then visit http://localhost:8000 (or the port your server prints). All asset
paths are relative, so the site also works from a subfolder — a GitHub Pages
project site such as `username.github.io/nestvita/` is fine.

## Deploy it

Upload the folder as-is to any static host — Cloudflare Pages, GitHub Pages,
Netlify, Vercel — with no build command and the root of this repo as the
output directory. The production site runs on Cloudflare Pages.

## Technology

The whole site is a single self-contained HTML file with its CSS and
JavaScript written inline — no frameworks, no build tools, no backend, no
database. Images are WebP to keep the panoramas light. The 360° viewer
(Pannellum) loads from a CDN; everything else is hand-written vanilla code.
Comments run on Disqus, the newsletter on Brevo, and analytics on GA4.

## Project structure

- `index.html` — the entire site: all 20 rooms, guides, calculators and tools
- `img/` — the room panoramas and images (WebP)
- `share/` — small standalone share pages, one per room, for social links
- `nestvita-logo.jpg` — the NestVita logo
- `sitemap.xml` — the page list for search engines
- `robots.txt` — crawler rules

## Contributing

Corrections, clearer wording and small fixes are all welcome — open a pull
request. New to the project? Issues labelled **good first issue** are small,
self-contained tasks that are a friendly place to start.

## Licence

Released under the [MIT Licence](LICENSE). Use it, learn from it, build on it.
