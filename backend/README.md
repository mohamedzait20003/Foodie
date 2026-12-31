# Foodie backend

The JSON API for the Foodie app, built with Laravel 13. Login will use Sanctum tokens.

**Status:** a fresh Laravel install. The team hasn't [chosen a database](../docs/decisions/database.md) yet, so there are no migrations, and login and recipes haven't been built. The planned API is in the [specification](../docs/specifications/technical-specification.md#api).

## Requirements

- PHP 8.4.1 or later, with the `mbstring`, `openssl`, `curl` and `fileinfo` extensions
- Composer

## Set up and run

In PowerShell, from this folder:

```powershell
composer install
if (-not (Test-Path .env)) { Copy-Item .env.example .env; php artisan key:generate }
php artisan serve --host=0.0.0.0 --port=8000
```

Open <http://localhost:8000/up> to check that it's running. API routes are under `/api`.

`--host=0.0.0.0` lets a physical phone on your network reach the server. Leave it out if you only use an emulator.

## Settings

Settings are in `.env`, which is never committed. When you add one, also add it to `.env.example` with a safe placeholder.

Until there is a database, `.env.example` uses these values:

| Setting | Value | Effect |
|---|---|---|
| `SESSION_DRIVER` | `file` | Sessions are saved in `storage/` |
| `CACHE_STORE` | `file` | The cache is saved in `storage/` |
| `QUEUE_CONNECTION` | `sync` | Queued jobs run immediately |

## Checks

```powershell
vendor\bin\pint
php artisan test
```

`pint` fixes formatting. CI runs both checks on every pull request.

## Where things go

| Path | Contents |
|---|---|
| `routes/api.php` | API routes |
| `app/Http/Controllers/Api/` | API controllers (created with the first one) |
| `app/Models/` | Models |
| `tests/Feature/` | Endpoint tests |

See [AGENTS.md](../AGENTS.md#backend-conventions) for the code conventions and [CONTRIBUTING.md](../CONTRIBUTING.md) for the workflow.
