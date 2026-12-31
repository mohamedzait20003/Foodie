# Foodie

Food recipe app: a Laravel JSON API in `backend/` and a Flutter client in `mobile/`. See `backend/README.md` and `mobile/README.md` for setup.

This is the only agent guide in the repository. Don't add separate ones to `backend/` or `mobile/`. The same goes for `.gitattributes` and `.gitignore`, except the small `.gitignore` files that keep Laravel's `storage/` and `bootstrap/cache/` folders in Git.

## Current state

- `backend/` is a fresh Laravel 13 install with Sanctum. The only API route is the default `GET /api/user`, which can't work until there is a database.
- There is no database and there are no migrations. Sessions and cache use files, and queued jobs run immediately.
- Laravel Boost, which gives agents Laravel-specific guidance, is not installed. Ask before adding it, because its installer creates its own agent files.
- `mobile/` is the default Flutter counter app. The packages under "Mobile conventions" are not installed yet.
- Everything under "Planned design" is unbuilt. Check the code before assuming any of it exists, and update this file as it gets built.

## Commands

Development is on Windows with PowerShell 5.1, where `&&` doesn't work.

Run from `backend/`:

| Task | Command |
|---|---|
| Serve the API | `php artisan serve --host=0.0.0.0 --port=8000` |
| Run all tests | `php artisan test` |
| Run one test | `php artisan test --filter=TestName` |
| Format changed files | `vendor\bin\pint --dirty` |
| List API routes | `php artisan route:list --path=api` |

Run from `mobile/`:

| Task | Command |
|---|---|
| Run on the Android emulator | `flutter run --dart-define=API_URL=http://10.0.2.2:8000/api` |
| Analyze | `flutter analyze` |
| Test | `flutter test` |
| Format | `dart format .` |

## Backend conventions

- Put API routes in `routes/api.php` and controllers in `app/Http/Controllers/Api/`.
- Validate with Form Request classes, and return Eloquent API Resources instead of raw models.
- Use Sanctum bearer tokens, with `auth:sanctum` on protected routes. The `User` model needs the `HasApiTokens` trait before `createToken()` works.
- Check ownership with policies. Only a recipe's owner may update or delete it.
- Paginate list endpoints, and eager load relationships to avoid N+1 queries.
- Models use PHP attributes such as `#[Fillable]` and `#[Hidden]`, not the `$fillable` and `$hidden` properties. Follow `app/Models/User.php`.
- Tests are PHPUnit classes, not Pest. Give every endpoint a feature test that covers success, validation errors and, where relevant, unauthorized access.

## Mobile conventions

- Packages: `dio` for HTTP, `flutter_riverpod` for state, `go_router` for navigation, `flutter_secure_storage` for the auth token.
- Organize by feature in `lib/features/<feature>/`, with shared code in `lib/core/`.
- Read the API address with `String.fromEnvironment('API_URL')`. Never hardcode it.
- Send `Accept: application/json` on every request, so Laravel returns errors as JSON instead of redirects or HTML.
- Handle loading, empty and error states on every screen that fetches data.

## Planned design

| File in `docs/` | Contents |
|---|---|
| `requirements/requirements.md` | What the first version must do |
| `specifications/product-specification.md` | Screens and user-facing behavior |
| `specifications/technical-specification.md` | Recipe layout format, API and testing |
| `architecture/architecture.md` | The parts and how they fit together |
| `data/data-models.md` | Entities, fields and relationships |
| `decisions/` | One file per decision, open or made |
| `roadmap/roadmap.md` | Order of work and progress |

Keep each fact in one document and link to it from the others. Suggestions in `decisions/` are not decisions: check the status, and never mark one as decided yourself unless the user says so.

The database, recipe publishing, image storage and languages are all undecided. Ask before adding a database, migrations, models or recipe creation.

## Commits and pull requests

Commit or push only when asked, and never directly to `main`. Name branches `feature/`, `fix/`, `docs/` or `chore/` plus a short description.

Commit messages:

```text
Add recipe search endpoint

Search matches recipe titles and ingredient names, because users
often look for something to cook with what they have.

Closes #12
```

- Start the subject with a verb such as Add, Fix or Remove. Keep it under 72 characters, with no full stop.
- Explain why in the body when the subject isn't enough. Leave the body out for simple changes.
- Put one logical change in each commit.

Pull request descriptions:

```markdown
## What changed and why

Closes #12

## How to test it

Steps a reviewer can follow, with screenshots for screen changes.

## Checklist

- [ ] Tests cover the change
- [ ] Formatting, analysis and tests pass locally
- [ ] `docs/` is updated if behavior, the API or a requirement changed
- [ ] No secrets, `.env` files or signing keys are included
```

Only tick what you have actually done.

## Rules

- Never commit `.env` files, signing keys or tokens. When you add an environment variable, add it to `.env.example` with a safe placeholder.
- Ask before adding a dependency that isn't named in this file.
- Ask before running `migrate:fresh`, `migrate:refresh` or `db:wipe`, because they erase the development database.
- Once a migration has been committed, add a new one instead of editing it.
- When an API response changes, update the Flutter code that reads it in the same change.
- When behavior, the API or the layout format changes, update `docs/` in the same change.
- Keep the commit and pull request formats here and in `CONTRIBUTING.md` the same.
- Before calling work finished, run the checks in `CONTRIBUTING.md` for each part you changed. CI (`.github/workflows/ci.yml`) runs the same ones.
