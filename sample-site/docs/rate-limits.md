# Rate limits

Rate limits depend on your plan.

| Plan | Requests a minute | Requests a day |
| --- | --- | --- |
| Free plan | 5 | 100 |
| Fernway Plus | 30 | 5,000 |
| Fernway Team | 120 | 50,000 |
| Fernway Enterprise | Custom | Custom |

The Basic plan has the same limits as the Free plan.

When you go over a limit, the API returns a 429 error. Our robust retry logic in the SDKs waits and tries again for you.

To see your usage, open the API Dashboard.
