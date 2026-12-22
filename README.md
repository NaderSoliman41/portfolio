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

Push to `main` and GitHub Pages updates automatically.
