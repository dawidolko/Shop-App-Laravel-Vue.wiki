# Getting Started

## Option A: Docker

```bash
git clone https://github.com/dawidolko/Shop-App-Laravel-Vue.git
cd Shop-App-Laravel-Vue/.tools/docker
docker compose up -d       # or ./start.sh, start.bat, make up
```

Storefront on http://localhost:5173, API on http://localhost:8000, phpMyAdmin on http://localhost:8080, MySQL on 3307. See [[Deployment]].

## Option B: local PHP, MySQL and Node

Prerequisites: PHP 8.2 or newer (`"php": "^8.2"`) with Composer, Node.js with npm (README: 18 or newer), MySQL 8 or MariaDB.

### Backend

```bash
cd Shop-App-Laravel-Vue/backend
composer install
cp .env.example .env
php artisan key:generate
```

Set the `DB_*` values (database `shop_app`), then:

```bash
php artisan storage:link        # product images are served from /storage
php artisan migrate --seed      # ProductsTableSeeder adds the catalogue
php artisan serve               # http://127.0.0.1:8000
```

`backend/start.sh` / `start.bat` run the same steps with XAMPP's MySQL client, plus `composer require laravel/sanctum` and `migrate:fresh --seed`.

### Frontend

Outside Docker tell Vite where the API runs with `VITE_API_TARGET`; the default is the name it has in the Docker network.

```bash
cd ../frontend
npm install
VITE_API_TARGET=http://127.0.0.1:8000 npm run dev      # http://localhost:5173
```

| Command | Script |
| --- | --- |
| `npm run dev` / `npm start` | `vite` |
| `npm run build` | `vite build` |
| `npm run preview` | `vite preview` |
| `npm test` | `node --test tests/*.test.js` |

## Tests

```bash
cd backend
php artisan test
```

The tests cover the catalogue, the cart, orders, accounts and the demo. `npm test` in `frontend/` checks the rules of the filters, the labels and the delivery.
