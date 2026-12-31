# Foodie

A mobile app for finding, saving and sharing food recipes. This repository holds the Laravel API and the Flutter app that uses it.

**Status:** early development. Both parts are starter projects, the database hasn't been chosen, and the recipe features haven't been built yet.

## Planned for the first version

- Sign up and log in
- Browse recipes by category, and search by name or ingredient
- View a recipe's photo, ingredients, steps, cooking time and servings
- Save favorite recipes
- Recipes that control their own layout, such as content order and image positions
- Create and manage recipes

## Get started

| Folder | Contents | Setup |
|---|---|---|
| `backend/` | REST API, built with Laravel 13 | [Backend README](backend/README.md) |
| `mobile/` | Android and iOS app, built with Flutter | [Mobile README](mobile/README.md) |

Set up the backend first, because the app will get its data from it.

## Documentation

| Document | Answers |
|---|---|
| [Requirements](docs/requirements/requirements.md) | What must the first version do? |
| [Product specification](docs/specifications/product-specification.md) | How does each screen behave for users? |
| [Technical specification](docs/specifications/technical-specification.md) | What are the API and the recipe layout format? |
| [Architecture](docs/architecture/architecture.md) | What are the parts, and how do they fit together? |
| [Data models](docs/data/data-models.md) | What do we store? |
| [Decisions](docs/decisions/README.md) | What have we decided, and what is still open? |
| [Roadmap](docs/roadmap/roadmap.md) | What do we build, and in what order? |
| [Contributing](CONTRIBUTING.md) | How do we work on branches, commits and pull requests? |

Each fact should live in one document. Link to it from the others instead of copying it.
