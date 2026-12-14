# Migrate from the Folders API

Folders are now Collections. The /v1/folders endpoints stopped working on 1 September 2026.

## What changed

| Folders API | Collections API |
| --- | --- |
| GET /v1/folders | GET /v1/collections |
| folder_id | collection_id |

Every Folder you had is now a Collection with the same notes and the same ID.

## Update your code

Replace folder_id with collection_id, and /v1/folders with /v1/collections.
