# [yourname].github.io

Personal project portfolio — a static GitHub Pages site showcasing CS coursework and systems projects from IIIT Delhi.

**Live site:** https://yourusername.github.io

---

## What's here

A single-page portfolio displaying four projects with tech stack tags, guide attribution, and links to each repo. No frameworks, no build step — just HTML/CSS served directly by GitHub Pages.

---

## Adding a project

Open `index.html` and copy one of the `<article class="project-card">` blocks inside the `.projects-grid` div. Fill in:

| Field | Where |
|---|---|
| Emoji icon | `<div class="card-icon">` |
| Repo link | `href` on `.card-link` |
| Project title | `<h2 class="card-title">` |
| Guide name | `<p class="card-guide">` |
| Description | `<p class="card-desc">` — wrap key metrics in `<strong>` |
| Tech tags | `.card-tags` — use `tag-lang`, `tag-db`, or `tag-tool` class |

### Tag classes

```html
<span class="tag tag-lang">Python</span>   <!-- blue  — languages -->
<span class="tag tag-db">MySQL</span>       <!-- amber — databases -->
<span class="tag tag-tool">Docker</span>    <!-- green — tools/frameworks -->
```

Update the count in `.section-count` when you add projects.

---

## Personalizing

All changes are in `index.html` — no config files.

- **Your name / nav logo** — search for `your.dev` and `Your Name`
- **Hero tagline** — edit the `<h1>` and `.hero-bio` paragraph
- **Eyebrow label** — change `CS Student · IIIT Delhi` to match your institution
- **GitHub URL** — replace all instances of `yourusername`
- **Email** — replace `you@email.com`
- **Footer** — update the name and repo link

---

## Deploying

This repo is already set up for GitHub Pages. Push to `main` and the site updates automatically.

If you haven't enabled Pages yet:

1. Go to **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / `root`
4. Save — live in ~60 seconds

---

## Structure

```
yourusername.github.io/
├── index.html      ← everything lives here
└── README.md
```

No dependencies to install. No build step. Edit and push.

---

## License

Code is MIT. Project descriptions and content are your own.
