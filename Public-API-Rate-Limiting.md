# Public API Rate Limiting

## Overview

The Xakia Public API enforces rate limiting on requests made by API Clients. The rate limit is applied **per location**. All API Clients associated with the same Xakia location share a single quota.

Rate limits are dynamic and may change over time without notice. Rather than designing your client around a specific number, the best practice is to **respond to the signals the API provides**: honour the `429 Too Many Requests` response and the accompanying `Retry-After` header.

---

## Response When Rate Limited

When your client exceeds the rate limit, the API responds with:

```
HTTP/1.1 429 Too Many Requests
Retry-After: <seconds>
```

- The status code is `429 Too Many Requests`.
- The `Retry-After` header contains a **positive integer** — the number of seconds your client should wait before sending another request.
- No response body is guaranteed; do not depend on one.

---

### Key rules

1. **Always read `Retry-After`.** Never hardcode a fixed back-off interval — use the value the API returns, as it reflects exactly how long you need to wait.
2. **Do not retry immediately.** Requests sent during the back-off period will continue to be rejected with a 429.
3. **Add jitter.** If you run multiple instances of your integration, add random jitter (e.g. ±20 % of the wait) to avoid all instances retrying simultaneously.
4. **Batch where possible.** Prefer fewer, richer API calls over many fine-grained ones to reduce your overall request rate.
5. **Spread load over time.** If you have a known batch of work (e.g. a nightly sync), pace requests evenly rather than sending them all at once.

---

## Frequently Asked Questions

**Q: Does the limit apply per user or per location?**  
A: Per location. All API Clients associated with the same Xakia location share one quota. Adding more API Clients to your location does not increase your effective rate limit.

**Q: Can I check how many requests I have remaining?**  
A: No — the API does not expose `X-RateLimit-Remaining` or similar headers. Design your client to pace itself and handle 429s gracefully rather than relying on quota counters.

**Q: What happens if I keep sending requests after receiving a 429?**  
A: Each additional request over the limit is also rejected with a 429. Sending requests during the back-off period does not reset or reduce your wait time.

**Q: Will the rate limit change?**  
A: Rate limits may be adjusted at any time. Clients that honour the `Retry-After` header will adapt automatically to any changes without requiring code updates.

**Q: Does traffic from normal users affect the rate limiting?**
A: No, only requests from API Clients is rate limited.
