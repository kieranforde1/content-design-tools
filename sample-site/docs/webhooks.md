# Webhooks

Fernway sends a webhook when a Routine finishes or a collection changes.

Create an API key in the Dev Portal, then add your webhook URL under **Webhooks**.

## Events

| Event | When it's sent |
| --- | --- |
| routine.finished | A Routine has an answer. |
| collection.updated | A note in a collection changed. |
| connector.failed | A connector stopped syncing. |

## Verify a webhook

Every webhook carries a signature. Check it with your signing secret before you trust the payload.

Our webhooks deliver events seamlessly to any HTTPS endpoint.
