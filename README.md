# kestrel-desk

Static news site for the Arabic news desk (test build).

- `content/articles/*.md` — articles, Markdown + front matter
- `content/pages/*.md` — static pages
- `build.py` — generator (Python 3 standard library only), writes `_site/`
- `assets/` — CSS, JS, logo, covers
- `admin/` — Decap CMS panel at `/admin/`
- `.github/workflows/pages.yml` — builds and deploys to GitHub Pages on every push

Local build:

    python3 build.py

Every page carries `<link rel="canonical">` pointing at the matching
`news.jafarbdran.com` URL, so this copy never competes with the real site in search.
