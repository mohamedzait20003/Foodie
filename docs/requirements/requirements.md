# Requirements

**Status:** draft, for the team to review

Foodie is a mobile app for finding, saving and sharing food recipes. This document says what the first version must do. The [product specification](../specifications/product-specification.md) describes how it behaves, and the [technical specification](../specifications/technical-specification.md) describes how it's built.

## Users

| User | Can do |
|---|---|
| Guest | Browse, search and read recipes |
| Member | Everything a guest can, plus save favorites |
| Author | Create and manage recipes. Who counts as an author is an [open decision](../decisions/recipe-publishing.md). |

## Functional requirements

**Must** means the first version can't ship without it. **Should** means it's wanted, but can follow soon after.

### Accounts

| ID | Requirement | Priority |
|---|---|---|
| ACC-1 | A guest can register with a name, email and password | Must |
| ACC-2 | A member can log in and log out | Must |
| ACC-3 | A member stays logged in after closing the app | Must |
| ACC-4 | A member can reset a forgotten password by email | Should |
| ACC-5 | A member can delete their account from the app | Must |

### Finding recipes

| ID | Requirement | Priority |
|---|---|---|
| FIND-1 | Anyone can browse recipes, with more loading as they scroll | Must |
| FIND-2 | Anyone can filter recipes by category | Must |
| FIND-3 | Anyone can search by recipe name or ingredient | Must |

### Reading recipes

| ID | Requirement | Priority |
|---|---|---|
| READ-1 | A recipe shows its title, photo, ingredients, steps, cooking time and servings | Must |
| READ-2 | Each recipe controls its own layout, including the order of its content and the position of its images | Must |
| READ-3 | A recipe's layout can change without releasing a new version of the app | Must |
| READ-4 | The app still shows a recipe that contains content types it doesn't recognize, leaving those parts out | Must |

### Favorites

| ID | Requirement | Priority |
|---|---|---|
| FAV-1 | A member can add a recipe to their favorites and remove it | Must |
| FAV-2 | A member can see all their favorites in one list | Must |

### Managing recipes

| ID | Requirement | Priority |
|---|---|---|
| MAN-1 | An author can create a recipe with photos, ingredients and a layout | Must |
| MAN-2 | An author can edit and delete their own recipes, but not anyone else's | Must |

## Quality requirements

| ID | Requirement |
|---|---|
| QUAL-1 | The app runs on Android and iOS |
| QUAL-2 | Layouts adapt to different phone sizes without cutting off content |
| QUAL-3 | Every screen that loads data has loading, empty and error states, and errors offer a retry |
| QUAL-4 | Passwords are stored hashed, and login tokens are kept in the phone's secure storage |
| QUAL-5 | Production traffic uses HTTPS |
| QUAL-6 | The app works with screen readers and larger text sizes, and images have descriptions |
| QUAL-7 | Automated tests cover every API endpoint and run on every pull request |

## Not in the first version

- Ratings and comments
- Meal plans and shopping lists
- Push notifications
- Offline reading
- Payments

## Open decisions

Some requirements depend on choices the team hasn't made yet. They're listed in [decisions](../decisions/README.md).
