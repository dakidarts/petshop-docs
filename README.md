<p align="center">
  <img src="assets/mark.svg" alt="PetShop" width="72" height="72">
</p>

<h1 align="center">PetShop Documentation</h1>

<p align="center"><strong>The complete neighbourhood pet shop platform for Django.</strong><br>
Storefront, bookings, commerce, content studio, email studio and a staff console in one product.</p>

<p align="center">
  <a href="https://petshop.dakidarts.com"><img alt="Documentation" src="https://img.shields.io/badge/docs-petshop.dakidarts.com-344f1d?style=flat-square"></a>
  <a href="https://demo-petshop.dakidarts.com"><img alt="Live demo" src="https://img.shields.io/badge/demo-live-c48a2c?style=flat-square"></a>
  <a href="https://dakidarts.com/shop/petshop/"><img alt="Product" src="https://img.shields.io/badge/product-Dakid%20Arts-007a55?style=flat-square"></a>
  <img alt="Django 5.2" src="https://img.shields.io/badge/Django-5.2-0c4b33?style=flat-square">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776ab?style=flat-square">
  <img alt="Responsive" src="https://img.shields.io/badge/responsive-yes-2f6f4e?style=flat-square">
  <img alt="RTL ready" src="https://img.shields.io/badge/RTL-ready-8a6d1f?style=flat-square">
</p>

---

## A complete shop, not a starter template

PetShop is a production Django application for a neighbourhood pet business:
a CMS-driven storefront, service bookings, physical products, invoices and
deposits, newsletter campaigns, transactional email, support, rewards,
analytics, licensing and a permissioned `/space/` staff console.

- **Content Studio** – every public page is a database row composed from typed,
  reusable sections with live preview, translations, revisions and scheduling.
- **Email Studio** – a visual block editor for campaign and transactional
  email, with media-library images, real template previews and per-key
  overrides of every built-in message.
- **Banner Studio** – announcement, popup, hero and checkout placements with
  layout templates, images, video, scheduling, A/B variants and telemetry.
- **Media library** – folders, uploads with variants, usage tracking, a details
  drawer, local disk or S3 + CloudFront delivery, CDN-only mode and a
  local-to-CDN sync command.
- **Commerce** – products, variants, orders, payments, returns, gift cards,
  coupons, shipping and purchasing.
- **Care** – bookings, service requests, proposals, milestones, invoices and
  deposits.
- **One design system** – Outfit and Nunito Sans, light and dark themes,
  keyboard-first controls, WCAG-minded markup and full RTL support for Arabic.

<p align="center">
  <img src="assets/storefront-dark.jpg" alt="PetShop storefront" width="820">
</p>

## Screenshots

| Storefront | Content Studio |
| --- | --- |
| ![Storefront](assets/preview.jpg) | ![Content Studio](assets/content-studio.jpg) |

| Email Studio | Email editor |
| --- | --- |
| ![Email Studio](assets/email-studio-templates.jpg) | ![Email editor](assets/email-studio-editor.jpg) |

| Media library | Banner studio |
| --- | --- |
| ![Media library](assets/media-library-drawer.jpg) | ![Banner studio](assets/banner-studio.jpg) |

| Account portal | Console overview |
| --- | --- |
| ![Account portal](assets/account-portal.jpg) | ![Console overview](assets/console-overview-light.jpg) |

| Bookings | Products |
| --- | --- |
| ![Bookings](assets/bookings-console.jpg) | ![Products console](assets/products-console.jpg) |

| Rewards | Settings |
| --- | --- |
| ![Rewards](assets/rewards.jpg) | ![Commerce settings](assets/settings-commerce.jpg) |

More screens: `assets/booking.jpg`, `assets/comments.jpg`,
`assets/content-health.jpg`, `assets/license.jpg`, `assets/profile.jpg`,
`assets/search.jpg`, `assets/shipping-console.jpg`, `assets/updates.jpg`.

## Documentation map

| Start here | Product | Operate |
| --- | --- | --- |
| [Overview](overview.html) | [Features](features.html) | [Operations](operations.html) |
| [Installation](installation.html) | [Content Studio](content-studio.html) | [Deployment](deployment.html) |
| [Configuration](configuration.html) | [Email Studio](email-studio.html) | [Licensing](licensing.html) |
| [Testing & QA](testing.html) | [Newsletter](newsletter.html) | [Distribution](distribution.html) |
| [Reference](reference.html) | [Commerce](commerce.html) | [One-click updates](updates.html) |

## Quick start

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # set SECRET_KEY and your database
python manage.py migrate
python manage.py seed_petshop --demo --refresh-pages
python manage.py runserver 8001
```

Open <http://127.0.0.1:8001/> for the storefront and
<http://127.0.0.1:8001/space/> for the staff console.

Full prerequisites, environment variables and the first-run checklist live in
[Installation](installation.html) and [Configuration](configuration.html).

## Editions

- **Dakidarts** – production build with LicenseHub activation, domain locking
  and the one-click updater.
- **Codester** – marketplace build without the licensing client; the
  marketplace licence still applies.
- **Demo** – `PETSHOP_ENV=demo` runs any installation read-only for a hosted
  preview; it is an environment, not a separate distribution.

## Repository layout

```
index.html            landing page
*.html                one page per documentation topic
assets/               stylesheet, script, logos and screenshots
search-index.json     client-side search index
sitemap.xml robots.txt _headers 404.html
```

## Contributing to these docs

The HTML pages are generated from the application checkout:

```bash
cd /path/to/petshop
.venv/bin/python scripts/build_documentation.py
```

Do not hand-edit the generated HTML. Edit `docs/*.md` (and the builder for
layout changes), regenerate, then review the diff before committing.

---

<p align="center"><sub>Built by <a href="https://dakidarts.com">Dakid Arts</a> · Django 5.2 · Made for neighbourhood pet businesses.</sub></p>
