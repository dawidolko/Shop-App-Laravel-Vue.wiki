# FAQ

### The storefront shows no products outside Docker.

`frontend/vite.config.js` passes `/api` and `/storage` on to `http://backend:80`, the name of the API in the Docker network. Outside Docker start the front end with `VITE_API_TARGET=http://127.0.0.1:8000 npm run dev`.

### Product images are broken.

Most pictures are files in `frontend/public`. The others are served by Laravel from `/storage`, so `php artisan storage:link` must have been run.

### Is the payment real?

No. Nothing is charged. The checkout keeps the holder, the date and the last four digits of the card and never the number or the security code; use dummy data only. The public demo has no card form at all.

### Do contact and newsletter work without an account?

No. `/api/subscribe` and `/api/contact` are inside the `auth:sanctum` group.

### Why did my Docker data reset?

The backend entrypoint runs `php artisan migrate:fresh --seed --force` on every start.

### Which ports are used?

Locally: API 8000, Vite 5173. Docker: frontend 5173, backend 8000, phpMyAdmin 8080, MySQL 3307.

### Which Laravel version is it?

`composer.json` requires `laravel/framework ^12.0` and the lockfile resolves to 12.x.
