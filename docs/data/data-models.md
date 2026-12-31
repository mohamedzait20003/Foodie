# Data models

**Status:** proposed. Nothing is stored yet, because the [database](../decisions/database.md) is undecided.

These models describe what we store, not how. Tables or collections will be designed once the database is chosen.

## Relationships

```text
User      1 --- many  Recipe       (as author)
Category  1 --- many  Recipe
Recipe    1 --- many  Ingredient
User   many --- many  Recipe       (through Favorite)
```

## User

| Field | Type | Notes |
|---|---|---|
| name | text | |
| email | text | Unique |
| password | text | Hashed, and never returned by the API |

## Category

| Field | Type | Notes |
|---|---|---|
| name | text | |
| slug | text | Unique, used in URLs |
| image | URL | Optional |

## Recipe

| Field | Type | Notes |
|---|---|---|
| author | User | |
| category | Category | |
| title | text | Searchable |
| description | text | Short summary for lists |
| image | URL | Photo for lists |
| prep_minutes | whole number | |
| cook_minutes | whole number | |
| servings | whole number | |
| difficulty | `easy`, `medium` or `hard` | |
| layout_version | whole number | Starts at 1 |
| blocks | ordered list | See the [layout format](../specifications/technical-specification.md#recipe-layout-format) |

Cooking steps are part of `blocks`, not a separate model.

## Ingredient

| Field | Type | Notes |
|---|---|---|
| recipe | Recipe | |
| name | text | Searchable |
| quantity | decimal | Optional, for ingredients such as "salt to taste" |
| unit | text | Optional, such as `g` or `cup` |
| position | whole number | Order in the list |

Ingredients are separate from `blocks` so they can be searched.

## Favorite

| Field | Type | Notes |
|---|---|---|
| user | User | |
| recipe | Recipe | Each user can save a recipe only once |
| created_at | date and time | Used to show the newest first |

## Still to define

- What happens to an author's recipes when they delete their account
- What happens to recipes when their category is deleted
