# Quickstart

Make your first request to the Fernway API in five minutes.

## Before you start

You need a Fernway account on any plan. The API is available on all paid plans, and the Free plan includes 100 requests a day.

## Get an API key

Create an API key in the Developer Console.

Copy the key and keep it somewhere safe. You can't see it again after you close the dialog.

## Make a request

Send a question to Fernway Assistant. The answer comes from the notes and files in your workspace.

```bash
curl https://api.fernway.example/v1/ask \
  -H "Authorization: Bearer $FERNWAY_API_KEY" \
  -d '{"question": "What did we decide about the launch date?"}'
```

The response includes the answer and links to the notes it used.

## Next steps

- Read about [Collections](https://fernway.example/docs/collections-api) to limit which notes Assistant can read.
- Set up a [Routine](https://fernway.example/docs/routines-api) to ask the same question every morning.
- Simply leverage the SDKs to get started even faster.
