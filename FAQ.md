# FAQ

### The storefront shows no products outside Docker.

The Vue code calls relative `/api/...` URLs, and `frontend/vite.config.js` proxies `/api` to `http://backend:80`, the Docker service name. Outside Docker that host does not exist. Change the proxy target to `http://127.0.0.1:8000` (or wherever `php artisan serve` runs).

### Product images are broken.

Image URLs are built as `http://localhost:8000` plus the stored path, in several views (`MainSection.vue`, `CategoryView.vue`, `BrandView.vue`, `CartView.vue`, `ProductDetailView.vue`, `PanelView.vue`). The backend must answer on port 8000 and `php artisan storage:link` must have been run.

### `GET /api/products/search` returns "Product not found".

In `routes/api.php` the `/products/{id}` route is registered before `/products/search`, so Laravel matches `search` as an id and `ProductController::show` returns 404. Move the search route above the `{id}` route (or add a numeric constraint) to use it.

### Is the payment real?

No. Checkout stores the card number, holder, expiry date and CCV as plain strings in `payment_details`; nothing is charged. Use dummy data only.

### Do contact and newsletter work without an account?

No. `/api/subscribe` and `/api/contact` are inside the `auth:sanctum` group.

### Why did my Docker data reset?

The backend entrypoint runs `php artisan migrate:fresh --seed --force` on every start.

### Which ports are used?

Locally: API 8000, Vite 5173. Docker: frontend 5173, backend 8000, phpMyAdmin 8080, MySQL 3307.

### Which Laravel version is it?

`composer.json` requires `laravel/framework ^12.0` and the lockfile resolves to 12.x. The README says Laravel 11.
