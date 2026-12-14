# Build a Slack bot

This guide builds a Slack bot that answers questions in a thread with Fernway Assistant.

Create an API key in the Developer Console.

## Reply in the thread

When someone mentions the bot, read the thread and send it to Assistant as one question. Post the answer as a reply in the same thread.

Keep each thread's thread_ts, so a follow-up in the thread continues the same conversation.

## Handle errors

If Assistant returns a 403 error, Routines or Assistant are disabled for the workspace. Post a short reply that says so.
