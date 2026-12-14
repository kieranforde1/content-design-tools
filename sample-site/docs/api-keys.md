# API keys

Every request to the Fernway API needs an API key. Each key belongs to one workspace.

## Create a key

1. Open the **Developer Console**.
2. Click **Create API Key**.
3. Give the key a name, such as "Production".
4. Click **Create**.

Create an API key in the Developer Console. Copy it straight away, because it's shown only once.

## Rotate a key

Rotate a key if you think someone else has seen it. Create a new key, update your app, then disable the old key.

A disabled API Key stops working at once. Requests that use it return a 401 error.

## Master keys

Workspaces on Fernway Enterprise can create a master key that can manage other keys. Only a workspace admin can create one.

## Allowed IP addresses

To accept requests only from your servers, add their addresses to the IP whitelist in the Developer Console.
