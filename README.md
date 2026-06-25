# TiddlyTech

Marketing site for **TiddlyTech** — a small, independent web & app studio.
Live at **[tiddlytech.com](https://tiddlytech.com)**.

Built from a [Claude Design](https://claude.ai/design) prototype (`TiddlyTech.dc.html`)
and implemented as a fast, dependency-free static site.

## Stack

- Plain **HTML + CSS** in a single `index.html` — no build step, no framework.
- Vanilla JS for the footer year and reveal-on-scroll animation
  (degrades gracefully without JS and respects `prefers-reduced-motion`).
- Google Fonts: Space Grotesk, Hanken Grotesk, JetBrains Mono.
- Hosted on **Cloudflare Pages**.

## Structure

```
.
├── index.html          # the whole site
├── 404.html            # branded not-found page
├── robots.txt
├── sitemap.xml
└── assets/
    ├── favicon.svg
    ├── og.png          # social share image (1200×630)
    ├── gaabuilder.webp # project screenshots
    ├── wcpool.webp
    └── aoe.webp
```

## Local preview

It's static — open `index.html` directly, or serve the folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy

Cloudflare Pages builds on every push to `main`:

- **Build command:** _(none)_
- **Output directory:** `/` (repository root)

Custom domain `tiddlytech.com` is attached in the Pages project settings.

## Editing content

All copy, the three project cards, and the six service blurbs live inline in
`index.html`. Project screenshots are in `assets/` — replace the `.webp` files
(keep the names) to update them. The accent colour is the `--accent` CSS
variable (`#2dd4a7`) at the top of the stylesheet.
