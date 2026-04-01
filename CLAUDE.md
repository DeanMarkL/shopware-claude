# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Shopware 6.7.8.2** full-stack e-commerce installation running on Symfony + PHP 8.5. Development happens entirely inside Docker containers. The application is not a plugin or theme — it is a complete platform installation.

## Development Commands

All commands run via Docker Compose. Use `make` targets or call `docker compose exec web` directly.

```bash
# Start/stop environment
make up
make down
make stop

# Open a shell in the web container
make shell

# First-time setup (installs deps, creates/resets the database)
make setup

# Build assets
make build-storefront
make build-administration

# Live reload during development
make watch-storefront      # Storefront on port 9998 (proxied from 9999)
make watch-admin           # Admin on port 5173

# Symfony console (run inside container)
docker compose exec web bin/console <command>
```

## Environment

| Service     | URL / Port                        |
|-------------|-----------------------------------|
| Storefront  | http://localhost:8000             |
| Admin       | http://localhost:8080/admin       |
| MailPit UI  | http://localhost:8025             |
| Adminer     | http://localhost:8080 (adminer)   |
| MariaDB     | localhost:3306                    |

Key env vars live in `.env`. Override locally with `.env.local` (gitignored).

- `APP_URL=http://127.0.0.1:8000`
- `DATABASE_URL=mysql://root:root@localhost/shopware`
- `APP_ENV=prod` (change to `dev` for Symfony debug mode)

## Architecture

### Backend (PHP/Symfony)
- Entry point: `public/index.php`
- Custom application code lives in `src/` under the `App\` PSR-4 namespace
- Symfony bundles configured in `config/bundles.php`
- Service/route config in `config/packages/` and `config/routes/`
- Shopware core, admin, and storefront are Composer dependencies (not in this repo)

### Frontend
- **Storefront** — Twig templates + SCSS + vanilla JS, built with npm (webpack). Live reload via `bin/watch-storefront.sh`.
- **Administration** — React-based SPA, live reload via `bin/watch-administration.sh`. Vite dev server on port 5173.
- Build scripts: `bin/build-storefront.sh`, `bin/build-administration.sh`

### Extensions
| Path                   | Purpose                              |
|------------------------|--------------------------------------|
| `custom/plugins/`      | Shopware plugins (Composer-managed, symlinked) |
| `custom/static-plugins/` | Plugins not managed by Composer    |
| `custom/apps/`         | Shopware App System apps             |

Plugins follow Shopware's plugin structure (each has its own `composer.json`, `src/`, and optionally `Resources/` for views/assets).

### Key Shopware Console Commands

```bash
# Plugin management
bin/console plugin:install --activate MyPlugin
bin/console plugin:deactivate MyPlugin
bin/console plugin:refresh

# Cache
bin/console cache:clear

# Database migrations
bin/console database:migrate --all
bin/console database:migrate-destructive --all

# Theme
bin/console theme:compile
bin/console theme:change
```
