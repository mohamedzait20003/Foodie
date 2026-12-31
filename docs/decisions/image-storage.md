# Image storage

**Status:** open

## Question

Where do we keep recipe photos?

## Options

| | On the API server | Cloud storage |
|---|---|---|
| Setup | Simplest | Needs an account and access keys |
| Backups | We manage them | Files are kept separately from the server |
| More than one server | Needs shared storage | Works without changes |
| Cost | Part of the server | Usually by storage and downloads |

Laravel can use either one through the same code. If we choose Firebase as the [database](database.md), its own storage service is the natural fit.

## Suggestion

Local files during development, and cloud storage in production. The team hasn't agreed to this yet.

## Decision

Not made yet.

- **Date:**
- **Choice:**
- **Reason:**
