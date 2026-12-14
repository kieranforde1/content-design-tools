# Errors

The Fernway API uses standard HTTP status codes. Every error response includes a message that explains what went wrong.

```json
{"error": {"code": "file_too_large", "message": "File too large. Maximum size is 50MB."}}
```

| Code | Meaning |
| --- | --- |
| 400 | The request is missing a required field. |
| 401 | The API key is missing, wrong or disabled. |
| 403 | This feature is disabled for your workspace. |
| 404 | The collection or note doesn't exist. |
| 413 | The file is larger than the 50 MB limit. |
| 429 | You've sent too many requests. Wait and try again. |

## 403: feature disabled

```json
{"error": {"code": "feature_disabled", "message": "Routines are disabled for this workspace. Contact your administrator."}}
```

Contact your workspace admin to enable Routines.

## 429: too many requests

Wait for the time in the Retry-After header, then try again. To raise your limit, upgrade to Fernway Team.

## Killed requests

A request that runs longer than 60 seconds is killed. Ask a shorter question or use a Routine.
