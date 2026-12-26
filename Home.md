# Shop App

![Shop App: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Shop-App-Laravel-Vue/images/banner.jpg)

Shop App is a sample online shop: a Vue 3 storefront in `frontend/` and a Laravel JSON API with Sanctum tokens in `backend/`. The look has one idea, a shop shelf: every product stands on the same line against the same wall, and the price sits on the edge of the shelf as a label. The catalogue holds 30 sample products from a seeder.

**Live demo:** [shop.dawidolko.pl](https://shop.dawidolko.pl) · **Version:** 2.0.0, see the [changelog](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/CHANGELOG.md)

## Features

- Filters by department, price, rating and brand with the number of products beside each, six ways to sort and a search; all of it lives in the address
- Product pages with pictures to switch and enlarge, stock, delivery times and products close in price
- Cart drawer over the open page; a removed product can be put back. The cart of a guest is kept in the browser and moves to the account after signing in
- Checkout with courier or parcel point; every order has a number and can be ordered again
- Registration, login and account settings with Sanctum tokens that last 30 days
- Light and dark theme, own styles on top of the Tailwind reset
- Newsletter and contact forms that write to their own tables
- An accessibility panel on every page (text size, contrast, font, motion)

![The list of products with the filters beside the shelves](https://raw.githubusercontent.com/dawidolko/Shop-App-Laravel-Vue/main/docs/readme/products.webp)

![The page of one product in the dark theme](https://raw.githubusercontent.com/dawidolko/Shop-App-Laravel-Vue/main/docs/readme/product-dark.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), laravel/sanctum ^4.0 |
| Database | MySQL (`shop_app`); the public demo uses SQLite |
| Frontend | Vue 3, Vue Router 4, Pinia 2, Vite 5 |
| Styles | Own style sheet (`src/assets/styles/main.css`) on top of the Tailwind reset, Archivo served from the project |
| Local stack | Docker Compose (MySQL 8.0, backend, frontend, phpMyAdmin) |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## License

Application code: MIT, see [LICENSE](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/LICENSE). The pictures of the public demo come from Wikimedia Commons with their authors and licences in [CREDITS.md](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/CREDITS.md).
