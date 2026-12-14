# Collections API

A collection is a group of notes and files. Use collections to choose what Assistant can read.

Collections were called Folders until March 2026. The old /v1/folders endpoints were removed in September 2026.

## List collections

`GET /v1/collections`

## Create a collection

`POST /v1/collections`

| Parameter | Type | Description |
| --- | --- | --- |
| name | string | The collection's name. |
| private | boolean | Only you can see a private collection. |

## Move a note

To move a note to another Folder, update its collection_id.
