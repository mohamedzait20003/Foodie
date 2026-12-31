# Database

**Status:** open

## Question

Where do we store users, recipes and favorites?

## What matters

- Recipes, users, categories and favorites are linked to each other.
- Each recipe has its own flexible layout.
- Users search by recipe name and ingredient.

## Options

| | Laravel + SQL | Laravel + MongoDB | Firebase |
|---|---|---|---|
| Laravel backend | Keep | Keep | Mostly not needed |
| Login | Sanctum | Sanctum, with extra setup | Built in |
| Flexible layouts | JSON column | Natural fit | Natural fit |
| Linked data | Easiest | More manual work | More manual work |
| Search | Straightforward | Good, best with Atlas Search | Limited, often needs another service |
| Offline use | Build it ourselves | Build it ourselves | Built in |
| Running it | Host the API and database | Host the API and database | No server to run, pay by usage |

For MongoDB, first check that its PHP extension and Laravel package support our PHP and Laravel versions.

## Suggestion

Laravel + SQL, with the layout in a JSON column. It suits the linked data and still allows a different layout for each recipe. The team hasn't agreed to this yet.

## Decision

Not made yet.

- **Date:**
- **Choice:**
- **Reason:**
