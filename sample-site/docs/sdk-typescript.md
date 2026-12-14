# TypeScript SDK

Install the SDK with npm.

```bash
npm install fernway
```

Create an API key in the Dev Portal and set it as FERNWAY_API_KEY.

```typescript
import Fernway from "fernway";

const client = new Fernway();
const answer = await client.ask("What did we decide about the launch date?");
```

The SDK works in Node 18 and above, and in the browser with a test key.

Leveraging the SDK gives you comprehensive type safety.
