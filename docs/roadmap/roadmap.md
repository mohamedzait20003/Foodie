# Roadmap

This shows the order of work, not dates. Codes refer to the [requirements](../requirements/requirements.md).

| Phase | Status | Waiting for |
|---|---|---|
| 1. Project setup | In progress | |
| 2. Recipe layouts with sample data | Not started | |
| 3. Accounts | Not started | [Database](../decisions/database.md) |
| 4. Browse and search | Not started | [Database](../decisions/database.md) |
| 5. Favorites | Not started | Phases 3 and 4 |
| 6. Managing recipes | Not started | [Publishing](../decisions/recipe-publishing.md), [image storage](../decisions/image-storage.md) |
| 7. Release | Not started | Phases 1 to 6 |

## 1. Project setup

- [x] Laravel and Flutter starter projects
- [x] CI workflow and documentation
- [ ] Repository on GitHub, with `main` protected
- [ ] Team decisions on the database, publishing, image storage and languages

## 2. Recipe layouts with sample data

This doesn't need a database, so it can start now.

- [ ] App structure, navigation and theme
- [ ] One widget for each layout block (READ-2, READ-3)
- [ ] Unknown blocks are skipped safely (READ-4)
- [ ] Recipe screen (READ-1)

## 3. Accounts

- [ ] Database setup
- [ ] Register, log in and log out (ACC-1 to ACC-3)
- [ ] Delete account (ACC-5)
- [ ] Reset password (ACC-4, can follow later)

## 4. Browse and search

- [ ] Recipes and categories in the API, with sample recipes
- [ ] Home screen with categories (FIND-1, FIND-2)
- [ ] Search (FIND-3)

## 5. Favorites

- [ ] Add and remove favorites (FAV-1)
- [ ] Favorites screen (FAV-2)

## 6. Managing recipes

- [ ] Create recipes with photos and a layout (MAN-1)
- [ ] Edit and delete own recipes (MAN-2)

## 7. Release

- [ ] Quality requirements checked (QUAL-1 to QUAL-7)
- [ ] API hosted over HTTPS
- [ ] App signed and submitted to the stores

## Later

Ratings and comments, meal plans, shopping lists, push notifications and offline reading.
