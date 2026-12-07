## Topic: Load Balancing
**Status:** ✅ Completed | Est. Time: 45 min

### Notes

**L4 (Transport layer) load balancing:**
- Operates on IP address + port only (TCP/UDP level)
- Cannot inspect request content — no visibility into HTTP path, headers, etc.
- Fast, low overhead — "dumb pipe"

**L7 (Application layer) load balancing:**
- Understands HTTP — can read headers, cookies, URL paths, request body
- Enables content-based routing (e.g., `/images/*` → static/CDN servers, `/api/*` → app servers)
- Enables SSL termination (decrypt HTTPS at LB so backend servers don't each need certs)
- Slightly more overhead due to request parsing
- Most modern web apps (AWS ALB, NGINX) use L7 — flexibility outweighs the overhead cost

**Load Balancing Algorithms:**
1. **Round Robin** — rotates requests across servers in order. No awareness of current server load — a busy server still gets its turn on schedule.
2. **Least Connections** — routes to the server with fewest active connections. Best for mixed/uneven request durations, since it actively avoids piling work onto an already-busy server.
3. **Weighted Round Robin / Weighted Least Connections** — same as above, but accounts for server capacity (bigger machines get proportionally more traffic).
4. **IP Hash** — hashes client IP to consistently route to the same server; this is how sticky sessions are implemented at the LB level (ties back to Scalability Basics — a workaround, not a true fix).
5. **Least Response Time** — picks server with fastest recent response time + fewest connections; more adaptive, more tracking overhead.

**Health Checks:**
- LB periodically polls a dedicated endpoint (e.g., `/health`) on each server
- Must be an **application-level check** expecting a 200 OK (often verifying dependencies like DB/cache too) — a basic TCP-level check (is the port open) is insufficient, since a degraded server can still accept connections and respond with errors (e.g., 500s from a memory leak)
- If a server fails the check (non-200 or timeout), LB marks it unhealthy and stops routing traffic to it until it recovers
- This is what gives horizontal scaling its fault tolerance

---

### Q&A Bank

**Q1:** Mixed request costs (5ms lightweight vs 8s heavy report generation). Round Robin or Least Connections?

**Interview-ready answer:**
> I'd use Least Connections here. Round Robin distributes requests purely by rotation, with no awareness of how busy each server actually is — so a server stuck processing an 8-second report can still be handed the next request in sequence, while a free server sits idle. Least Connections tracks active connections per server and routes new requests to whichever has the fewest — so it naturally avoids piling heavy, long-running requests onto an already-busy server. This matters especially with mixed request costs, where request count per server doesn't reflect actual load.

---

**Q2:** E-commerce app — route `/images/*` to CDN-backed static servers, everything else to app servers. L4 or L7?

**Interview-ready answer:**
> This needs L7 load balancing. Routing decisions here depend on the URL path (`/images/*` vs `/api/*` vs `/checkout/*`), which means the load balancer has to inspect the actual HTTP request — the headers, path, and so on. L4 only operates on IP address and port; it has no visibility into request content, so it can't distinguish request types at all. Only L7 can read the path and route accordingly, which is exactly why most modern web apps use L7 load balancers like an AWS ALB or NGINX.

---

**Q3:** A server develops a memory leak and returns 500s on every request but is still accepting TCP connections. What LB feature should catch this, and how?

**Interview-ready answer:**
> Health checks should have caught this, but only if configured correctly. A basic TCP-level check (is the port open) would pass here, since the server is still up and responding — just with errors. What's needed is an application-level health check: the LB periodically hits a dedicated endpoint like `/health`, and expects a 200 OK response, often with a body confirming key dependencies (DB, cache, etc.) are also healthy. If the server returns anything other than 200 — or times out — the LB marks it unhealthy and stops routing traffic to it until it passes checks again.