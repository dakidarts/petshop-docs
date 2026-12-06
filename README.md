# PetShop documentation site

Static HTML documentation for [PetShop](https://petshop.dakidarts.com), the complete
neighbourhood pet shop platform for Django.

Live: <https://petshop.dakidarts.com>
Demo: <https://demo-petshop.dakidarts.com>

This directory is its own Git repository. It is generated from
`scripts/build_documentation.py` in the main PetShop checkout; do not hand-edit
the generated HTML.

## Publish

Use a static host (Cloudflare Pages or equivalent):

- Repository: `git@github.com:dakidarts/petshop-docs.git`
- Build command: none
- Output directory: repository root
- Custom domain: `petshop.dakidarts.com`

Every push to `main` deploys. The site uses relative links and works from
`file://` or any static host.

## Regenerate

```bash
cd /path/to/petshop
.venv/bin/python scripts/build_documentation.py
# codester edition:
.venv/bin/python scripts/build_documentation.py --edition codester
```

Then commit inside this directory and push.

## Structure

- `index.html` — landing page
- `features.html`, `overview.html`, `installation.html`, `configuration.html`
- `content-studio.html`, `email-studio.html`, `newsletter.html`, `commerce.html`
- `operations.html`, `deployment.html`, `licensing.html`, `distribution.html`, `testing.html`, `reference.html`
- `assets/` — CSS, JS, logos and preview art
- `search-index.json` — client-side search
- `sitemap.xml`, `robots.txt`, `_headers`, `404.html`
