## Topic: Caching
**Status:** ✅ Completed | Est. Time: 1 hr

### Notes

**Cache-Aside (Lazy Loading)** — most common pattern:
- App checks cache first → hit: return cached data → miss: fetch from DB, write to cache, return
- Pros: only requested data gets cached, cache failure doesn't break app (falls back to DB)
- Cons: first request for any key is always a miss (cold start / thundering herd risk); stale data possible until eviction/expiry
- **Read-through**: functionally similar to cache-aside, but miss-handling logic lives inside the caching layer/library itself rather than in app code — app only ever talks to the cache

**Write-Through:**
- Every write goes to cache AND DB synchronously before the write is considered complete
- Pros: cache always consistent with DB — no stale-read risk, no window of inconsistency
- Cons: higher write latency (two writes), may cache data that's never read
- Best for: correctness-critical data (e.g., banking/financial transactions) where staleness is unacceptable

**Write-Behind (Write-Back):**
- Write goes to cache first, DB write happens asynchronously later (batched)
- Pros: very fast writes
- Cons: **risk of data loss** if cache crashes before DB write completes
- Best for: non-critical, loss-tolerant data (analytics, view counters, logging) — never for financial/critical data

**Eviction Policies:**
- **LRU (Least Recently Used)** — evicts item not accessed in longest time. Default choice. Handles a single very-hot item well (its position keeps refreshing). Weakness: a large one-time sequential scan can flush out genuinely popular items since LRU only tracks recency, not frequency.
- **LFU (Least Frequently Used)** — evicts item with fewest total accesses. Stronger than LRU against scan-type access patterns, since it protects based on cumulative frequency.
- **TTL (Time To Live)** — items expire after fixed duration regardless of usage; often combined with LRU/LFU.

**CDN (Content Delivery Network):**
- Geographically distributed cache for static content (images, JS/CSS, video)
- Edge nodes near the user serve content, reducing latency and origin server load
- Not ideal for highly dynamic per-user data (though some CDNs now support short-TTL edge caching of API responses)

**Cache Invalidation** (the classic hard problem):
- TTL-based expiry — simplest, accepts a staleness window
- Explicit invalidation — actively delete/update cache key on data change — more consistent, more complexity
- Write-through — sidesteps the problem by keeping cache always in sync

**Interview framing**: the real tension in caching design is always **consistency vs performance** — don't just say "use caching," justify the strategy against that trade-off.

---

### Q&A Bank

**Q1:** Product catalog — infrequent writes (~daily), very high read volume (thousands/min). Which strategy?

**Interview-ready answer:**
> I'd use cache-aside here. Writes are infrequent, so there's no strong case for write-through's consistency guarantee — the overhead of writing to the cache on every write isn't worth it when reads vastly outnumber writes. Cache-aside fits: reads check the cache first, and only fetch from the DB on a miss, then populate the cache for subsequent reads. Given the read volume, most reads after initial cache population will be cache hits — exactly the workload cache-aside is optimized for. I'd pair this with a TTL so stale price/stock data doesn't linger too long between updates.

---

**Q2:** Banking app — account balance, frequent writes, user must never see stale balance. Which strategy, and why is cache-aside/write-behind risky?

**Interview-ready answer:**
> Write-through is correct here. Every transaction writes to the cache and DB synchronously before being considered complete, so the two are never out of sync — which directly satisfies the requirement that a user never sees a stale balance. Write-behind would be dangerous: it writes to cache immediately but defers the DB write asynchronously, so if the cache crashes before that DB write completes, the transaction is lost entirely — unacceptable for financial data, where every transaction needs a durable, immediate record. The extra write latency write-through introduces is an acceptable trade-off given correctness is non-negotiable for balance data.

---

**Q3:** LRU cache, 1000 item capacity, product pages. A flash-sale item gets 10,000 hits/min while other items get a handful each. What happens under LRU, and is there a better policy?

**Interview-ready answer:**
> In this specific scenario, LRU actually handles it well — the hot product page gets accessed so frequently that its position is constantly refreshed to "most recently used," so it's effectively protected from eviction. LRU's real weakness shows up in a different case: a large one-time sequential scan (e.g., a bot crawling through thousands of products once each) would evict genuinely popular items — including this flash-sale item — purely because they haven't been touched in the last few seconds, even though they're accessed far more often overall. That's where LFU is stronger, since it tracks total access frequency rather than recency, so a consistently popular item survives a scan that would otherwise flush it out under LRU.