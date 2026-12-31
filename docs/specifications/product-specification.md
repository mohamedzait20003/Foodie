# Product specification

**Status:** proposed, not built yet

This describes how Foodie behaves for the people using it. Codes such as FIND-1 refer to the [requirements](../requirements/requirements.md). The API and layout format are in the [technical specification](technical-specification.md).

## Screens

| Screen | Requirements | Who can open it |
|---|---|---|
| Home | FIND-1, FIND-2 | Everyone |
| Search | FIND-3 | Everyone |
| Recipe | READ-1 to READ-4, FAV-1 | Everyone |
| Favorites | FAV-1, FAV-2 | Members |
| Login and register | ACC-1 to ACC-4 | Guests |
| Profile | ACC-2, ACC-5 | Members |

### Home

- Shows the categories, then a list of recipes. Each recipe shows its photo, title and total time.
- Choosing a category filters the list. Choosing it again clears the filter.
- More recipes load as the user scrolls.

### Search

- Finds recipes whose title or ingredients match the text.
- If nothing matches, the screen says so and suggests trying another word.

### Recipe

- Shows the title, times, servings and a favorite button, followed by the recipe's own layout.
- Each recipe decides the order of its content and where its images go, so two recipes can look different.
- Steps are numbered automatically.
- Content the app doesn't recognize is left out, and the rest of the recipe still shows.

### Favorites

- Lists the member's saved recipes, with the most recently saved first.
- When it's empty, it explains how to save a recipe.

### Login and register

- Errors appear next to the field they belong to.
- After logging in, the user returns to what they were doing.

### Profile

- Shows the member's name and email, with options to log out and delete the account.
- Deleting an account asks for confirmation first, because it can't be undone.

## Saving a favorite as a guest

1. A guest taps the favorite button on a recipe.
2. The app asks them to log in or register.
3. After logging in, they return to the recipe, and it's saved.

## Managing recipes

How authors create and edit recipes (MAN-1, MAN-2) depends on [who can publish](../decisions/recipe-publishing.md).

## Every screen that loads data

| State | What the user sees |
|---|---|
| Loading | A loading indicator |
| Empty | A short explanation and what to do next |
| Error | What went wrong in plain words, with a retry button |
