# Technical specification

**Status:** proposed, not built yet

This describes the recipe layout format, the API and the testing approach. See [architecture](../architecture/architecture.md) for how the parts fit together and [data models](../data/data-models.md) for what is stored.

The [database](../decisions/database.md) is undecided. If the team chooses Firebase, the API section will need to be replaced.

## Recipe layout format

A recipe has an ordered list of blocks. The app draws them from top to bottom, using one widget for each block type.

```json
{
  "layout_version": 1,
  "blocks": [
    { "type": "image", "url": "https://example.com/hero.jpg", "alt": "Shawarma on a plate", "position": "full_width" },
    { "type": "text", "text": "A quick weeknight version." },
    { "type": "ingredients" },
    { "type": "step", "text": "Marinate the chicken.", "image": { "url": "https://example.com/1.jpg", "alt": "Chicken in a bowl", "position": "right" } },
    { "type": "tip", "text": "Leave it overnight for more flavor." }
  ]
}
```

| Block | Fields | Shows |
|---|---|---|
| `image` | `url`, `alt`, `position` | A photo |
| `text` | `text` | A paragraph |
| `ingredients` | none | The recipe's ingredient list |
| `step` | `text`, optional `image` with `url`, `alt` and `position` | A cooking step. The app numbers steps in order. |
| `tip` | `text` | A highlighted note |

`position` is `left`, `right` or `full_width`.

### Layout rules

- Use named positions, never pixel coordinates, so layouts adapt to every screen size.
- The API rejects unknown block types, missing fields and invalid positions when a recipe is saved.
- The app skips block types it doesn't recognize, and treats an unknown `position` as `full_width`.
- Adding a block type doesn't change `layout_version`. Increase it only for changes that older apps can't display safely.

## API

All routes start with `/api` and use JSON. Protected routes need an `Authorization: Bearer <token>` header.

| Method | Route | Access | Purpose |
|---|---|---|---|
| POST | `/register` | Public | Create an account and return a token |
| POST | `/login` | Public | Return a token |
| POST | `/logout` | Member | Revoke the current token |
| GET | `/user` | Member | Get the logged-in user |
| DELETE | `/user` | Member | Delete the account |
| GET | `/categories` | Public | List categories |
| GET | `/recipes` | Public | List recipes, without blocks |
| GET | `/recipes/{id}` | Public | Get one recipe, with ingredients and blocks |
| POST | `/recipes` | Author | Create a recipe |
| PUT | `/recipes/{id}` | Owner | Update a recipe |
| DELETE | `/recipes/{id}` | Owner | Delete a recipe |
| GET | `/favorites` | Member | List the member's favorites |
| POST | `/recipes/{id}/favorite` | Member | Add a favorite. Repeating it has no effect. |
| DELETE | `/recipes/{id}/favorite` | Member | Remove a favorite |

Password reset and image upload routes still need to be designed.

### Listing recipes

`GET /recipes` accepts these optional parameters, which can be combined:

| Parameter | Meaning |
|---|---|
| `search` | Text to find in recipe titles and ingredient names |
| `category` | A category slug |
| `page` | Page number, starting at 1 |

### Responses

A single item is returned inside `data`. Paginated lists also include Laravel's standard `links` and `meta`.

| Status | Meaning |
|---|---|
| 401 | Not logged in, or the token is invalid |
| 403 | Logged in, but not allowed |
| 404 | Not found |
| 422 | Validation failed. `errors` lists the messages for each field. |
| 429 | Too many requests |

`/login` and `/register` are rate limited to slow down password guessing.

## Testing

- **Backend:** feature tests for each endpoint, covering success, validation errors and permissions.
- **Mobile:** unit tests for reading API data, including unknown blocks, and widget tests for each block type and main screen.
- **CI:** GitHub Actions checks formatting and runs all tests on every pull request.
