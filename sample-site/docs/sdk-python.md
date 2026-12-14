# Python SDK

Install the SDK with pip.

```bash
pip install fernway
```

Create an API key in the Developer Console and set it as FERNWAY_API_KEY.

```python
from fernway import Fernway

client = Fernway()
answer = client.ask("What did we decide about the launch date?")
print(answer.text)
```

The SDK retries a request that fails with a 429 error, up to three times.

To use Deep Search, pass deep_search=True.
