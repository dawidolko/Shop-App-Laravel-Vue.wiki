# Deployment

## The public demo

[shop.dawidolko.pl](https://shop.dawidolko.pl) runs from the folder [`deploy/`](https://github.com/dawidolko/Shop-App-Laravel-Vue/tree/main/deploy): one container of at most 160 MB with nginx, PHP-FPM and one SQLite file. The file starts over with the 30 products at every start and every night at 02:00 UTC, so there is nothing to back up. `release.sh` builds a commit, starts it, checks two pages and goes back when they do not answer. The steps are in [`deploy/README.md`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/deploy/README.md).

A visitor who orders becomes a guest on the way. The checkout there has the way of delivery and one button, without a field for personal data; registration, the newsletter and the contact form are off.

There is no CI workflow in the repository.

## Local Docker stack

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/.tools/docker/docker-compose.yml):

| Service | Image / build | Host port |
| --- | --- | --- |
| `mysql` | mysql:8.0 | 3307 |
| `backend` | `Dockerfile.backend` | 8000 |
| `frontend` | `Dockerfile.frontend`, runs `npm run dev -- --host 0.0.0.0` | 5173 |
| `phpmyadmin` | phpmyadmin:latest | 8080 |

[`backend-entrypoint.sh`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/.tools/docker/backend-entrypoint.sh) creates `.env` from `.env.example` if missing, runs `composer install`, `key:generate`, `storage:link`, then `php artisan migrate:fresh --seed --force`, and copies product images into the storage volume. Scripts: `start.sh` / `start.bat`, `stop.sh` / `stop.bat`, `test.sh`, and a [`Makefile`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/.tools/docker/Makefile) (`up`, `down`, `logs`, `migrate`, `seed`, `fresh`, `test`, `backup`, `restore` and more). Notes in [`.tools/docker/README.md`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/.tools/docker/README.md) and [`MANUAL.md`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/.tools/docker/MANUAL.md).

## Environment variables

From [`backend/.env.example`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/backend/.env.example) (standard Laravel set):

| Name | Purpose |
| --- | --- |
| `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_TIMEZONE` | Application basics |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE`, `APP_FAKER_LOCALE` | Locale |
| `APP_MAINTENANCE_DRIVER`, `APP_MAINTENANCE_STORE`, `BCRYPT_ROUNDS` | Maintenance mode, hashing cost |
| `LOG_CHANNEL`, `LOG_STACK`, `LOG_DEPRECATIONS_CHANNEL`, `LOG_LEVEL` | Logging |
| `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | MySQL connection (`shop_app`) |
| `SESSION_*`, `CACHE_STORE`, `CACHE_PREFIX`, `BROADCAST_CONNECTION`, `FILESYSTEM_DISK`, `QUEUE_CONNECTION` | Laravel drivers |
| `MEMCACHED_HOST`, `REDIS_*`, `MAIL_*`, `AWS_*` | Optional services (not used by the app code) |
| `VITE_APP_NAME` | App name for Vite |
| `DEMO_MODE`, `DEMO_INDEX` | The public demo |

The front end reads `VITE_API_TARGET` (the API in development), `VITE_API_URL` (the API of a build on another host) and `VITE_DEMO` (the build of the public demo).
