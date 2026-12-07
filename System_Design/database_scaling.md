## Topic: Database Scaling
**Status:** ✅ Completed | Est. Time: 1.5 hr

### Notes

**Replication** — copying data across multiple DB servers, mainly to scale reads.

**Master-Replica (Primary-Replica):**
- One primary handles all writes
- One or more replicas receive copied data, handle reads
- Reads get load-balanced across replicas; writes always go to primary

**Why it helps**: read traffic is usually far higher than write traffic — replication scales reads horizontally without touching the write path.

**Replication lag / read-your-own-writes inconsistency**: replicas apply changes slightly after the primary (async replication). A read immediately after a write can hit a replica that hasn't caught up yet → stale read.
- Fix: route that specific read to primary right after a write, or use synchronous replication (safer, slower writes)
- Risk is workload-dependent: low-write-volume systems (e.g., a blog) have negligible odds of hitting this window; high-write systems need to actively guard against it

**Multi-primary replication**: multiple nodes accept writes, requires conflict resolution — complex, rarely the first answer in interviews, mention it exists but don't over-invest.

**Sharding (Horizontal Partitioning)** — splitting a table's rows across multiple DB servers by a shard key (e.g., user_id).
- Solves what replication can't: **write throughput** and **storage**, since data itself is split, not copied everywhere
- Reads/writes *within* a single shard perform normally — the real cost is specifically **cross-shard operations**

**Sharding strategies:**
- **Range-based** — split by ranges of shard key. Simple, but risks hotspots (e.g., sequential IDs mean all new signups land on one shard, and new users are typically more active than old ones — so that shard gets disproportionate traffic even with balanced user counts).
- **Hash-based** — hash the shard key before assigning to a shard. Distributes evenly, breaks sequential/temporal hotspot correlation. Trade-off: range queries (e.g., "users who signed up this month") no longer map to a single shard.
- **Directory-based** — lookup table maps keys to shards. Flexible, but the lookup table itself becomes a dependency/bottleneck.

**Cross-shard queries** — the #1 complexity cost of sharding. Joins/aggregates spanning multiple shards can't run as a single query; app must query each relevant shard and merge results itself. This is why sharding is a "last resort," not a default first move.

**Resharding pain**: rebalancing data across shards later (e.g., if one shard grows too hot) is a risky, painful migration — another reason to treat sharding as a serious commitment.

**Partitioning** (broader term) — sharding is horizontal partitioning (across servers, by rows). **Vertical partitioning** splits a table by columns instead (e.g., moving rarely-used large columns to a separate table) to keep the hot table smaller/faster.

**Interview framing — typical scaling order:**
1. Single DB
2. Add read replicas when read load grows (cheap, low complexity)
3. Add caching in front of DB to reduce read load further
4. Only shard when write throughput or storage genuinely can't fit on one primary — because of sharding's complexity cost

Jumping straight to "I'd shard the database" without justifying why replication/caching aren't enough is a red flag in interviews.

---

### Q&A Bank

**Q1:** Blog platform — heavy reads, rare writes. Replication or sharding first?

**Interview-ready answer:**
> Replication is the right first move here. This workload is heavily read-skewed — lots of article browsing, only a handful of new posts per day. Replication lets me distribute that read load across replicas while all writes go to the primary, without needing sharding's complexity that this workload doesn't need in the first place — writes and storage volume aren't the bottleneck here, reads are. On staleness: replication does introduce a small window where replicas lag behind the primary, so a read immediately after a write could theoretically see stale data. But with writes this infrequent, the odds of a read landing on a replica during that brief lag window are negligible — so the trade-off is well worth it for the read-scaling benefit.

---

**Q2:** Ride-sharing app — massive write volume (location pings), table too large for one server. Would replication solve this? What instead, and what's the #1 complexity cost?

**Interview-ready answer:**
> Replication alone won't solve this, because it copies the full dataset to every node — it doesn't reduce per-node storage, and all writes still go through a single primary, so it doesn't help write throughput either. This scenario has both a storage bottleneck and a write-throughput bottleneck, which is exactly what sharding is designed to solve — splitting the data by a shard key (e.g., driver_id) across multiple servers spreads both storage and write load horizontally. The main complexity cost is cross-shard operations: queries that need data spanning multiple shards can no longer run as a single query. The app has to query each relevant shard and merge results itself, which is why sharding is treated as a serious architectural commitment rather than a default first move.

---

**Q3:** Range-based sharding by user_id. Shard C (newest users) is getting hammered despite similar user counts across shards. What's going wrong, and how would you fix it?

**Interview-ready answer:**
> This is a classic hotspot problem with range-based sharding. Since user_ids are assigned sequentially at signup, Shard C holds all the newest users — and newly signed-up users are typically far more active than older ones: they're setting up profiles, exploring the app, generating writes and reads at a higher rate than users who signed up long ago and now log in occasionally. So even though each shard has a similar user count, the traffic distribution is heavily skewed toward the shard holding new signups. The fix is to switch to hash-based sharding: hashing the user_id before assigning it to a shard breaks the sequential/temporal correlation, so new signups get distributed roughly evenly across all shards instead of concentrating on one. The trade-off is that hash-based sharding makes range queries harder, but for this hotspot problem, that's a trade worth making.