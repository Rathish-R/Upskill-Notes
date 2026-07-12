## Topic: Scalability Basics
**Status:** ✅ Completed | Est. Time: 45 min

### Notes

**Vertical scaling (scale up):** add more power (CPU/RAM/disk) to a single machine.
- Pros: no architecture changes needed
- Cons: hard ceiling (max machine size), single point of failure (SPOF), downtime during upgrades, disproportionately expensive per unit of compute at large sizes

**Horizontal scaling (scale out):** add more machines, distribute load across them.
- Gives fault tolerance + elastic capacity (vertical gives neither)
- Requires **statelessness** as a prerequisite

**Stateless vs Stateful:**
- Stateless: each request self-contained (e.g., auth token carries identity)
- Stateful: server remembers something between requests (in-memory session, local file, WebSocket pinned to a server)

**Hidden state traps that break horizontal scaling:**
1. **In-memory session storage** — session lives only on the instance that created it. Next request may hit a different instance → user appears logged out.
   - Fix: externalize to Redis (proper fix) or sticky sessions (workaround — breaks load distribution, session lost if instance fails)
2. **Local disk storage** — e.g., uploaded files saved to instance's local filesystem. A later request landing on a different instance can't find the file → 404/error.
   - Fix: externalize to S3 / Azure Blob Storage (or shared network drive)
   - Same logic applies to local-only log files — centralize logging instead

**When vertical scaling is still the pragmatic choice:**
- Stateful legacy app, moderate load, limited engineering bandwidth to re-architect
- Treat as a stopgap, not a permanent architecture — plan to externalize state so horizontal scaling becomes viable later

**.NET-specific gotcha:** `IMemoryCache` doesn't scale across instances — use `IDistributedCache` (Redis-backed) once horizontal.

---

### Q&A Bank

**Q1:** .NET API stores session in