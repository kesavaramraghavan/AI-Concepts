# Retries, Timeouts, and Rate Limits

These practices help AI applications handle temporary failures and busy services more reliably.

## Retries

Retries mean trying a failed request again when the problem may be temporary. Exponential backoff waits longer between attempts, while jitter adds a small random delay so many clients do not retry at once. Keep retries limited to avoid extra costs or overloading a service.

## Timeouts

A timeout sets how long an application waits for a response. It prevents requests from waiting indefinitely. An overall deadline may also be needed to limit the time spent across multiple attempts.

## Rate Limits

Rate limits control how many requests or tokens a service can handle over a period.

| Term | Meaning |
|---|---|
| RPM | Requests per minute |
| TPM | Tokens per minute |
| RPD | Requests per day |
| HTTP 429 | Too many requests or a related quota issue |

Spacing requests can manage request frequency, while a semaphore limits how many tasks run at once. Limiting simultaneous tasks does not by itself enforce an RPM or TPM limit.

## Handling common errors

| Error | Typical action |
|---|---|
| 400 — Invalid request | Fix the request |
| 401 — Authentication failure | Check the credentials or configuration |
| 429 — Temporary rate limit | Wait and retry |
| 429 — Exhausted quota | Resolve the quota issue |
| 500 — Server error | Retry a limited number of times |
| 503 — Service unavailable | Retry carefully or use a fallback |
| Timeout | Retry within the deadline or use a fallback |

## Key takeaway

Handle errors according to their cause: fix invalid requests or authentication, retry temporary limits and service errors carefully, and use timeouts to keep waiting bounded.