# NestVita

An immersive health-and-wellbeing website where every topic is a room in a virtual house — you walk in through the front door and explore.

**Live site:** https://nestvita.pages.dev

## What's inside

The house has 20 rooms, each with its own 360° panorama and a full, practical guide:

- **Fitness** — Gym & Strength, Cardio Studio, Swimming Pool, Yoga & Flexibility, Muscle Building, Fat Loss Studio, Home Workout Corner, Sports Hall
- **Food & body** — Diet & Nutrition, Supplements Shelf
- **Mind & rest** — Sleep & Recovery, Mental Health
- **Life stages** — Women's Fitness, Senior Fitness, Children & Parenting
- **Care** — Physiotherapy, Doctor's Chamber, Sexual Health
- **Tools & stories** — Health Calculators (BMI, TDEE, water intake), Success Stories

Every guide covers what to do, how to do it, how much per day, and what it does for you — written in plain language, with fresh content added daily.

## Tech

A single self-contained static site built with plain HTML, CSS and JavaScript — no frameworks, no build step. Hosted on Cloudflare Pages.

Features include:

- 360° panoramas for every room
- Built-in multi-language translation
- A reading lock that steps you through long guides one screen at a time
- Working health calculators
- A "Fresh Today" section with new content every day

## Structure

- `index.html` — the whole site (all rooms, guides and tools)
- `img/` — room panoramas and images (WebP)
- `share/` — lightweight share pages, one per room
- `nestvita-logo.jpg` — the NestVita logo
- `sitemap.xml`, `robots.txt` — for search engines
