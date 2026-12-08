# Contributing to NestVita

Thanks for helping. Corrections, clearer wording and small fixes are welcome — open a pull request. New to the project? Issues labelled **good first issue** are small, self-contained tasks and a friendly place to start.

## Run it locally

There is no build step and nothing to install. Either open `index.html` straight in a browser, or serve the folder with any static server:

```bash
python3 -m http.server
# or
npx serve .
```

Then visit http://localhost:8000 (or the port your server prints). All asset paths are relative, so the site also works from a subfolder — a GitHub Pages project site such as `username.github.io/nestvita/` is fine.

## How the single-file structure works

The whole site lives in one HTML file. Its CSS and JavaScript are written inline, so there are no frameworks, no build tools and no backend.

- `index.html` — the entire site: all 20 rooms, guides, calculators and tools
- `img/` — the room panoramas and images (WebP)
- `share/` — small standalone share pages, one per room, for social links

The [README](README.md) lists the rest of the files (`nestvita-logo.jpg`, `sitemap.xml` and `robots.txt`).

## Open a pull request

1. Fork this repository and clone your fork.
2. Create a branch from `main` for your change.
3. Make a small, focused change, and check it locally with the steps above.
4. Push the branch to your fork and open a pull request against `main` in [PROFESSORNT7-PB/nestvita](https://github.com/PROFESSORNT7-PB/nestvita). Say which issue it addresses.

The project is released under the [MIT Licence](LICENSE).
