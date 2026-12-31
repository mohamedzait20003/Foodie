# Architecture

**Status:** proposed. Only the starter Laravel and Flutter projects exist so far.

## Overview

```text
Flutter app  --HTTPS, JSON-->  Laravel API  -->  Database (undecided)
                                            -->  Image storage (undecided)
```

| Part | Responsible for |
|---|---|
| Flutter app (`mobile/`) | Drawing screens and recipe layouts, navigation, storing the login token |
| Laravel API (`backend/`) | Login, permissions, validation, search, reading and saving data |
| Database | Users, recipes and favorites. See the [open decision](../decisions/database.md). |
| Image storage | Recipe photos. See the [open decision](../decisions/image-storage.md). |

The app never connects to the database directly. Choosing Firebase would change this, because the app would then talk to Firebase instead of Laravel for most things.

## Backend

A request goes through these steps:

1. A **route** in `routes/api.php` receives it, and Sanctum checks the token if the route is protected.
2. A **form request** validates the input.
3. A **policy** checks that the user is allowed to do it.
4. A **controller** reads or saves the data.
5. An **API resource** turns the result into JSON.

## Mobile

| Folder | Contents |
|---|---|
| `lib/core/` | API client, navigation, theme and other shared code |
| `lib/features/<feature>/` | The screens, state and API calls for one feature |

| Need | Package |
|---|---|
| HTTP | `dio` |
| State | `flutter_riverpod` |
| Navigation | `go_router` |
| Token storage | `flutter_secure_storage` |

These packages aren't installed yet.

## Recipes that control their own layout

The API sends each recipe as a list of blocks, and the app has one widget for each block type. Reordering blocks or moving an image therefore doesn't need an app release. Only a new block type does.

The format is in the [technical specification](../specifications/technical-specification.md#recipe-layout-format).

## Login

1. The app sends an email and password to the API.
2. The API returns a Sanctum token.
3. The app keeps the token in the phone's secure storage and sends it with each request.
4. Logging out revokes the token on the server and deletes it from the phone.
