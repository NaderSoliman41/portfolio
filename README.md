# Nader Soliman — Portfolio

Interactive, bilingual (**Arabic RTL** & **English LTR**) portfolio built for showcasing real-world small business systems, dashboards, and ordering apps.

## Live Site
Hosted via **GitHub Pages**:  
`https://nadersoliman41.github.io/portfolio/`

## Structure
- `index.html` — Single-page responsive portfolio (dark forest-teal & warm cream themes, interactive live product previews, filterable case studies, before/after workflow toggle, tech-to-project highlighting, and Upwork brief builder).
- `projects.json` — Structured bilingual project catalog loaded dynamically by `index.html`.

## Adding or Updating a Project
Edit `projects.json` and append/update an entry following the existing schema:

- `id`, `type` (`shipped` or `prototype`), `categoryKey`, `isLiveDot`
- `category`, `title`, `status`, `description`, `problem`, `solution` (each with `en` and `ar` keys)
- `metrics` (array of `{ num, label: { en, ar } }`)
- `roles` (`{ en: [...], ar: [...] }`)
- `features` (`{ en: [...], ar: [...] }`)
- `stack` (array of technology names)
- optional `liveUrl` (public demo link, shown as an "Open live demo" button)
- optional `screenshots` (array of `{ src, caption: { en, ar } }`; images live in `assets/projects/<id>/`, 1280×800 WebP). The first one is shown large on the card, the rest as thumbnails, and all open in a lightbox.

`index.html` keeps an inline copy of the catalog as a fallback for `file://`; keep it in sync with `projects.json`.

Push to `main` and GitHub Pages updates automatically.

## Two versions, one source
- **Upwork version:** `https://nadersoliman41.github.io/portfolio/` (this repo). No phone number here, ever.
- **Contact version (WhatsApp / call):** `https://nadersoliman41.github.io/contact/` (repo `NaderSoliman41/contact`). It loads this page when it opens and only swaps the Upwork button for WhatsApp and call.

So a new project goes in this repo only (`projects.json` plus the inline copy in `index.html`), and both versions show it.
