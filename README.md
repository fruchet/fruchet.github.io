# fruchet.github.io

Source of my personal academic website: <https://fruchet.github.io>

It is a [Jekyll](https://jekyllrb.com/) site hosted on GitHub Pages, based on the
[Academic Pages](https://github.com/academicpages/academicpages.github.io) template
(itself a fork of [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes)).

## Site content

| Page | Source | Notes |
|---|---|---|
| Home (About me + News + recent research) | `_pages/about.md` | News comes from `_data/news.yml`, recent items from `_data/publications.yml` |
| Research | `_pages/research.html` | Served at `/research/` (`/publications/` redirects here); list generated from `_data/publications.yml` |
| Teaching | `_pages/teaching.md` | |
| CV | `files/cv.pdf` | Linked from the top navigation |
| Sitemap, 404 | `_pages/sitemap.md`, `_pages/404.md` | |

Other places to know:

- `_config.yml`: site title, description, sidebar author info (bio, employer, social links).
- `_data/navigation.yml`: items of the top navigation bar.
- `_includes/seo.html`: page `<title>` and meta tags. A page can set `seo_title:` in its front matter to override the `<title>`, `og:title` and `twitter:title`.

## Common tasks

### Add a news item

Add an entry at the top of `_data/news.yml`:

```yaml
- date: "Month YYYY"
  text: "Markdown is allowed, e.g. a [link](https://example.org)."
```

The home page shows the 6 most recent items.

### Add a publication

1. Add a BibTeX entry to `_data/publications.bib`. Optional extra fields: `pdf`, `arxiv`, `code`, `url`, `note`, `abstract`.
2. Push to `main`. The `Build publications` GitHub Action runs `scripts/build_publications.py`, regenerates `_data/publications.yml` (newest first) and commits it.

Do not edit `_data/publications.yml` by hand: it is overwritten. To regenerate it locally:

```bash
pip install "bibtexparser<2" pyyaml
python scripts/build_publications.py
```

### Update the CV

Replace `files/cv.pdf`.

## Run locally

With Docker (uses `Dockerfile`, `docker-compose.yaml` and `_config_docker.yml`):

```bash
docker compose up
```

Or with Ruby and Bundler:

```bash
bundle install
bundle exec jekyll serve -l -H localhost
```

The site is then available at <http://localhost:4000>. Changes to `_config.yml` require restarting the server.

## JavaScript

`assets/js/main.min.js` is built from `assets/js/_main.js`, `assets/js/theme.js` and the jQuery plugins. It only needs rebuilding if you change those files:

```bash
npm install
npm run build:js
```

## Deployment

GitHub Pages builds and publishes the site automatically on every push to `main`.

## Credits and license

Built on the Academic Pages / Minimal Mistakes template by Michael Rose and contributors, released under the MIT license (see [LICENSE](LICENSE)).
