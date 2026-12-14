# Routines API

A Routine asks Fernway Assistant a question on a schedule and sends you the answer.

Routines were called Automations. Existing Automations moved to Routines automatically.

## Create a routine

`POST /v1/routines`

| Parameter | Type | Description |
| --- | --- | --- |
| question | string | The question to ask each time. |
| schedule | string | A cron expression, in UTC. |
| deliver_to | string | email, slack or webhook. |

Create an API key in the Developer Console before you call this endpoint.

## Stop a routine

To kill a routine, delete it. To pause it, set paused to true.

Routines must be enabled by your workspace admin.
