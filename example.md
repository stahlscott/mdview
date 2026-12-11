# Drafts for Thursday

Three drafts from today's session. Nothing here has been sent.

> [!NOTE]
> Written by the release-prep session at 10:40. Notes like this one are for you, and Copy leaves them out.

## 1. Reply to Priya in #platform

> [!NOTE]
> **Goes to:** the #platform thread under Priya's 9:12 question. You post it.

Hi Priya, the retry change is ready for review: https://github.com/example/api/pull/482

- It caps retries at **3**, with jittered backoff
- Timeouts now return `503` instead of hanging
  - The client SDK already handles `503`, so it needs no change

Could you take a look _before_ Friday's deploy?

## 2. Weekly update for #eng-leads

**Checkout errors are down 92% since the retry fix.**

| Service | Requests | Errors before | Errors after |
|---|---:|---:|---:|
| checkout | 1.2M | 4,310 | 344 |
| search | 880K | 120 | 118 |
| accounts | 310K | 46 | 41 |

### Next steps

1. Roll the same change out to `search` on Monday
2. Remove the old circuit breaker once errors stay flat for a week

## 3. For you to review: the query behind the numbers

```sql
select service, count(*) filter (where status >= 500) as errors
from requests
where created_at > now() - interval '7 days'
group by service;
```

> These come from the request log, not the dashboard, which samples 10% of traffic.
