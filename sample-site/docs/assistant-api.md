# Assistant API

Ask Fernway Assistant a question and get an answer from your workspace.

Fernway Assistant is an AI agent that searches your team's notes and files and answers your question.

## Before you start

Create a new API key in the API Dashboard.

## Ask a question

`POST /v1/ask`

| Parameter | Type | Description |
| --- | --- | --- |
| question | string | The question to ask. |
| collection_id | string | Only read notes in this collection. |
| deep_search | boolean | Use Deep Search for a longer, more thorough answer. |
| thread_id | string | Continue an earlier conversation. |

## Deep search

Set deep_search to true to turn on Deep search. It reads more notes and takes up to a minute. DeepSearch is available on Fernway Plus and above.

## Conversations

Pass a thread_id to ask a follow-up in the same conversation. Each thread keeps its history for 30 days.
