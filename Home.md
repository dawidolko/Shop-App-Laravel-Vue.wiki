# Shop App

![Shop App: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Shop-App-Laravel-Vue/images/banner.jpg)

Shop App is a full-stack online store: a Vue 3 storefront in `frontend/` and a Laravel JSON API with Sanctum token authentication in `backend/`. Visitors browse the catalogue by category or brand, search, and open product pages. A signed-in user's basket is stored in the database (`user_product`), so it follows the account across devices. Checkout records shipping, invoice and payment details and turns the basket into purchases listed in the account panel.

The catalogue comes from a seeder with 30 demo products.

There is no hosted demo; the app runs locally (see [[Getting Started|Getting-Started]]).

## Features

- Catalogue, categories, brands per category, product pages, search endpoint
- Registration, login, logout and account update with Sanctum tokens
- Database-backed basket: add, change quantity, remove, buy (with a stock check)
- Checkout that stores shipping, invoice and payment details
- Purchase history in the account panel
- Newsletter and contact forms that write to their own tables
- Views for about, help, support, settings and a 404 page; guarded routes for settings, panel and checkout
- An accessibility panel on every page (text size, contrast, font, motion)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), laravel/sanctum ^4.0 |
| Database | MySQL (`shop_app`) |
| Frontend | Vue 3, Vue Router 4, Pinia 2, Vite 5 |
| Styles | W3.CSS (`index.html`), per-view CSS, Sass; Tailwind CSS, PostCSS and Autoprefixer are dev dependencies |
| Local stack | Docker Compose (MySQL 8.0, backend, frontend, phpMyAdmin) |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## License

Application code: MIT, see [LICENSE](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/LICENSE). Product images are demo data or generated placeholders, see [CREDITS.md](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/CREDITS.md).
