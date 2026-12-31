# Contributing to Foodie

Set up the [backend](backend/README.md) and [mobile app](mobile/README.md) first. The [project docs](README.md#documentation) describe what we're building and how, and the [roadmap](docs/roadmap/roadmap.md) shows what comes next.

## Workflow

1. Pick an issue, or open one, and assign it to yourself so nobody duplicates the work.
2. Create a branch from an up-to-date `main`:
   ```powershell
   git switch main
   git pull
   git switch -c feature/recipe-search
   ```
3. Make the change, with tests.
4. Run the checks below.
5. Push the branch and open a pull request.
6. Merge once CI passes and a teammate has approved it.

Don't push directly to `main`. Keep each pull request to one change, because small ones get reviewed faster.

## Branches

| Branch prefix | Use for |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `docs/` | Documentation only |
| `chore/` | Dependencies, CI and tooling |

## Commit messages

```text
Add recipe search endpoint

Search matches recipe titles and ingredient names, because users
often look for something to cook with what they have.

Closes #12
```

- Start the subject with a verb such as Add, Fix or Remove. Keep it under 72 characters, with no full stop.
- Explain why in the body when the subject isn't enough. Leave the body out for simple changes.
- Put one logical change in each commit.

## Pull requests

Copy this into the description:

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

## Checks

CI runs these on every pull request. Run the ones for the parts you changed before pushing.

Backend, from `backend/`:

```powershell
vendor\bin\pint
php artisan test
```

Mobile, from `mobile/`:

```powershell
dart format .
flutter analyze
flutter test
```

## Code and docs

- Follow the backend and mobile conventions in [AGENTS.md](AGENTS.md). They apply to people as well as AI agents.
- Give every new API endpoint a feature test, and every bug fix a test that would have caught the bug.
- Update the [technical specification](docs/specifications/technical-specification.md) in the same pull request when you change the API or the recipe layout format.
- Record team choices in [decisions](docs/decisions/README.md).
- Discuss new dependencies in the issue before adding them.
- Commit `composer.lock` and `pubspec.lock` when dependencies change.

## Secrets

Never commit `.env` files, API keys or signing keys. If you do by accident, tell the team straight away and replace the key. Deleting it in a later commit isn't enough, because it stays in Git history.

## Reviewing

- Check that the change does what the issue asks and that tests cover it.
- Run the app for changes to its screens.
- Say which comments must be fixed and which are only suggestions.
