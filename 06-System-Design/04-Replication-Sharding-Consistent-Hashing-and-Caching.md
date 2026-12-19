# Replication, Sharding, Consistent Hashing & Caching

> **Cluster 06 — Module 04**  
> **Level**: Beginner-Friendly Intuition to Production Distributed Data Scaling  
> **Key References**: *Designing Data-Intensive Applications* (Ch. 5 & 6), *System Design Interview Vol. 1* (Ch. 5: Consistent Hashing), System Design Primer, Hello Interview (Scaling Reads & Writes), Redis & Amazon Dynamo Papers

---

## 🌱 0. The Beginner's Mental Model: Scaling Data Beyond One Machine

Once your database outgrows a single server (either too many reads, too many writes, too much disk, or you can't afford a single-machine outage), you have **three core weapons**:

1. **Replication (Make Copies)**: Put exact photocopies of your library on three shelves. If one shelf catches fire, readers keep reading; if 10,000 readers arrive, spread them across all three copies.
2. **Sharding / Partitioning (Split the Book)**: If the library holds 100 million books and won't fit in one building, put A–H in Building 1, I–P in Building 2, and Q–Z in Building 3.
3. **Caching (Keep Hot Answers on Your Desk)**: If everyone asks for today's top 5 news stories, keep them in a sticky note on your desk (RAM) instead of walking to the warehouse (disk/DB) every time.

---

## 🪞 1. Replication Deep Dive (DDIA Ch. 5)

**Replication** keeps identical copies of the same data across multiple machines (**nodes/replicas**) to achieve high availability, disaster recovery, lower read latency (placing copies near users), and higher read throughput.

### A. Single-Leader (Primary-Replica / Master-Slave) Replication

The most common model (PostgreSQL, MySQL, MongoDB, Redis). **All writes go to the single Leader**; the leader records writes in its log and streams them to **Followers (Read Replicas)**, which serve read-only queries.

```mermaid
flowchart LR
    WriteClient["Write Request"] -->|All Writes| Leader["Leader (Primary)\nAccepts Writes & Reads"]
    Leader -->|Sync or Async Log Stream| F1["Follower 1\n(Read Replica)"]
    Leader -->|Async Log Stream| F2["Follower 2\n(Read Replica)"]
    ReadClient["Read Requests"] --> F1
    ReadClient --> F2

    style WriteClient fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style ReadClient fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Leader fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style F1 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style F2 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
```

- **Synchronous Replication**: Leader waits until the follower confirms the write before returning `200 OK`. Guarantees zero data loss on failover, **but** one dead/slow follower stalls *all* writes!
- **Semi-Synchronous Replication** (common production compromise): Exactly **one** follower is synchronous (guaranteeing ≥2 up-to-date copies), while remaining followers are asynchronous.
- **Asynchronous Replication**: Leader returns `200 OK` immediately after writing locally; followers catch up milliseconds/seconds later (**replication lag**). Fastest writes, **but** if the leader burns down before streaming the last 2 seconds of writes, those committed writes are permanently lost.
- **Failover & Split-Brain Danger**: When the leader dies, a follower must be promoted. If the old leader wasn't actually dead (just suffered a brief network blip or GC pause), **two nodes may both believe they are the leader** and accept conflicting writes—a disaster called **Split-Brain**. Solved via consensus leases and fencing tokens (Module 05).

### B. Replication Lag & The 3 Classic Consistency Anomalies

With asynchronous replicas, users notice bizarre bugs unless you engineer around them:

| Anomaly (What Goes Wrong) | User Story | Concrete Fix |
| :--- | :--- | :--- |
| **Violated Read-Your-Writes** | User updates their profile bio, refreshes the page, reads from a lagging follower, and sees their *old* bio—thinking the save failed! | Route reads of a user's *own* editable data to the **Leader** (or track `lastWriteTimestamp` and pin reads to Leader for ~5 seconds after a write). |
| **Non-Monotonic Reads (Moving Backward in Time)** | Refresh 1 hits Follower A (caught up → shows new comment). Refresh 2 hits Follower B (lagging → comment *vanishes*!). | Route each user consistently to the **same replica** (hash `userId % replicas`), falling back if it dies. |
| **Broken Consistent Prefix Reads** | Observer sees Alice's answer *"Yes, 200!"* **before** seeing Bob's question *"What's the price?"* because partitions replicated at different speeds. | Keep causally related writes in the **same partition/shard**, or track explicit causal sequence numbers. |

### C. Multi-Leader & Leaderless (Dynamo-Style) Replication

| Topology | How Writes Work | Big Win | Big Headache | Examples |
| :--- | :--- | :--- | :--- | :--- |
| **Single-Leader** | One leader accepts writes | Simple, zero write conflicts | Leader is write bottleneck & regional latency for distant users | Postgres, MySQL, MongoDB |
| **Multi-Leader** | Multiple leaders (e.g., 1 per datacenter) accept writes locally & sync asynchronously | Fast local writes in every continent; survives full region outage | **Write conflicts!** Same row edited in US and EU concurrently | CockroachDB (multi-region), CouchDB, Google Docs (offline) |
| **Leaderless (Dynamo)** | Client sends writes directly to **multiple replicas** in parallel; no single leader | Ultra-high availability; zero failover pause | Stale reads, read repair, conflict resolution required | **Amazon DynamoDB**, **Cassandra**, ScyllaDB, Riak |

- **Handling Multi-Leader Conflicts**:
  1. *Last Write Wins (LWW)*: Pick the write with the highest wall-clock timestamp—simple, **but silently loses data** due to clock skew!
  2. *Avoid conflicts*: Route all writes for a given user to their designated home datacenter.
  3. *Merge automatically*: **CRDTs (Conflict-free Replicated Data Types)** mathematically guarantee concurrent edits converge cleanly (used in collaborative apps, Redis Enterprise).
  4. *Let the app/user decide*: Return conflicting sibling versions so the app merges them (classic Amazon shopping cart union).

### D. Leaderless Quorums: $W + R > N$

In a leaderless cluster with **$N$** replicas:
- A write succeeds once **$W$** replicas acknowledge it.
- A read queries **$R$** replicas and returns the version with the highest version number/timestamp.
- As long as **$W + R > N$**, the read set and write set are **guaranteed to overlap on at least 1 replica** containing the latest write!
- *Classic balanced setting*: **$N = 3, W = 2, R = 2$** (tolerates 1 dead node for both reads and writes!).
- *Read-heavy*: $N = 3, W = 3, R = 1$ (fast reads, writes break if 1 node is down).
- *Write-heavy*: $N = 3, W = 1, R = 3$ (blazing writes, slower reads).
- **Healing Stale Replicas**:
  - **Read Repair**: Client detects a stale replica during a read and writes the newer value back to it.
  - **Anti-Entropy (Merkle Trees)**: Background job periodically compares compact cryptographic hash trees (**Merkle Trees**) between replicas to find and sync *only* differing keys without transferring terabytes of data.
  - **Sloppy Quorum & Hinted Handoff**: During a network partition, accept writes temporarily on healthy standby nodes with a "hint" header; once the real owner recovers, hand the data back (maximizes availability, temporarily sacrifices strict $W+R>N$ overlap!).

---

## 🧩 2. Sharding (Partitioning) Deep Dive (DDIA Ch. 6)

**Sharding** (called *partitioning* in DDIA/Kafka/Cassandra) splits a huge dataset across multiple independent database instances so each machine stores only a fraction of the total data and handles only a fraction of the write load.

```mermaid
flowchart TD
    App["App / Query Router"] --> S1["Shard 1\n(Keys 0 - 33M)\nLeader + Replicas"]
    App --> S2["Shard 2\n(Keys 34M - 66M)\nLeader + Replicas"]
    App --> S3["Shard 3\n(Keys 67M - 100M)\nLeader + Replicas"]

    style App fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style S1 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style S2 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style S3 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
```

> **Note**: Always combine sharding *with* replication! Each shard is itself a replica set so losing one shard's hardware doesn't wipe out 1/3 of your customers' data.

### Sharding Strategies

| Strategy | How Shard Is Chosen | Pros | Cons / Pitfalls |
| :--- | :--- | :--- | :--- |
| **Range-Based** | `A–G → S1`, `H–P → S2`, `Q–Z → S3` (or by date range) | **Fast range scans** (nearby keys sit together) | **Severe hotspots** (e.g., all writes today hit the *newest* date shard!) |
| **Hash-Based** | `hash(shardKey) % N` or **Consistent Hashing** | Even random write distribution; eliminates sequential hotspots | Destroys range queries (must scatter-gather across all shards) |
| **Directory-Based** | Lookup service table maps `tenantId → shardId` | Maximum flexibility (move VIP tenants easily, dynamic splits) | Lookup table itself can become SPOF/bottleneck (cache heavily!) |
| **Geo / Entity-Based** | Shard by `region` or `userId` | Data locality, GDPR compliance (EU stays in EU!), single-shard joins | Cross-region/cross-user queries get complex |

### The 4 Hard Real-World Problems of Sharding

1. **Celebrity / Hot Shard Problem**: Even with perfect hashing, if Taylor Swift or Justin Bieber posts, 50 million likes hit the *single shard* storing that `postId`!
   - *Fix — **Key Salting***: Append a random suffix `0..K-1` (`post_99_0`, `post_99_1`, ... `post_99_9`) so writes spread across $K$ shards. When reading the total count, sum all $K$ sub-keys (and cache the aggregated total!).
2. **No Native Cross-Shard Joins**: Joining `users` (sharded by `user_id`) with `orders` (sharded by `order_id`) forces expensive network fan-out. *Fix*: Co-locate related entities under the same shard key (`user_id`), denormalize, or join in application memory.
3. **Secondary Indexes Across Shards**:
   - *Document-Partitioned (Local Index)*: Each shard indexes only its own rows. Fast writes, **but** searching by `email` triggers a **scatter-gather** query across *every* shard (tail latency dominated by the slowest shard!).
   - *Term-Partitioned (Global Index)*: A separate sharded index maps `email → (shard, row)`. Fast targeted reads, **but** complex async cross-shard writes.
4. **Resharding & Rebalancing**: Adding a new server when storage fills up must not move 90% of your keys. That brings us straight to **Consistent Hashing**!

---

## 💍 3. Consistent Hashing (Alex Xu Vol. 1 Ch. 5)

### Why Naive Modulo Hashing Breaks

With `server = hash(key) % N`, suppose you have **4 servers** ($N = 4$). One server dies, so now **$N = 3$**. Almost **75–90% of all keys change their modulo value** simultaneously! If those are cache servers, you suddenly trigger a **catastrophic cache miss storm** that slams your database to death.

### How the Hash Ring Works

1. Arrange the entire hash space (e.g., $0$ to $2^{32}-1$) into a circle (**hash ring**).
2. Hash each **server** (e.g., `Server A`, `Server B`, `Server C`) onto positions on the ring.
3. Hash each **data key** onto the ring and walk **clockwise** until you hit the first server—that server owns the key!
4. When a server is **added or removed**, **only the keys in the single neighboring arc** move (on average, only **$K / N$** keys remap instead of nearly all keys!).

```mermaid
flowchart LR
    subgraph Ring["Consistent Hash Ring (Clockwise Assignment)"]
        direction LR
        SA["Server A\n(pos 10)"] --> K1["Key 1 (pos 25)\n-> Server B"]
        K1 --> SB["Server B\n(pos 120)"]
        SB --> K2["Key 2 (pos 190)\n-> Server C"]
        K2 --> SC["Server C\n(pos 280)"]
        SC --> SA
    end

    style Ring fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a
    style SA fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style SB fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style SC fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style K1 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style K2 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
```

### Virtual Nodes (Vnodes) — Making It Production-Grade

With only 3 physical servers, random hashing produces **wildly uneven arcs** (one server might accidentally own 70% of the ring!).
- **Solution**: Give each physical server **100–200 virtual nodes** scattered randomly around the ring (`ServerA#0`, `ServerA#1`, ..., `ServerA#150`).
- **Two huge wins**:
  1. Load variance shrinks dramatically (nearly uniform key distribution).
  2. You can give a **stronger server** more vnodes proportionally (weighted capacity), and when a node dies, its traffic spreads *evenly* across all surviving nodes instead of crushing a single neighbor!
- **Real-world users**: Amazon Dynamo, Apache Cassandra, Discord, Memcached clients, Akamai CDN. *(Note: **Rendezvous / Highest Random Weight Hashing** is a clean alternative used by some proxies when ring metadata is overkill.)*

---

## ⚡ 4. Caching Deep Dive: Patterns, Eviction & Failure Modes

A **cache** is a high-speed, temporary storage layer (usually RAM like **Redis** or **Memcached**) that keeps frequently accessed results ready so repeated requests avoid slow database queries or expensive recomputations.

### Where Caches Live (Multi-Tier Caching)

`Browser / Mobile Local Cache` → `CDN Edge PoP` → `API Gateway / Reverse Proxy` → `In-Process Local Cache (Caffeine / Guava)` → `Distributed Cache (Redis / Memcached)` → `Database Buffer Pool / OS Page Cache`

### The 5 Core Caching Strategies

| Strategy | Read Path | Write Path | Pros | Cons | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy Loading)** *(Most common!)* | App checks cache → miss → reads DB → populates cache | App writes DB → **deletes** (invalidates) cache key | Simple; only caches actually requested data; Redis outage degrades gracefully to DB | First read pays miss latency; brief stale window under races | General-purpose read-heavy apps (default interview choice!) |
| **Read-Through** | App asks cache; *cache itself* loads from DB on miss | Same as Cache-Aside / Write-Through | Cleaner app code; centralizes loading logic | Tight coupling between cache & DB driver | Frameworks/managed caches (DAX, Hazelcast) |
| **Write-Through** | Hits cache | App writes cache → **synchronously** writes DB before returning | Cache is **always fresh**; zero stale reads | Higher write latency (2 hops); caches unrequested cold data | Financial configs, user profiles needing instant consistency |
| **Write-Behind (Write-Back)** | Hits cache | App writes cache → returns immediately; **async batch** flushes to DB later | **Insane write throughput**; absorbs spikes & coalesces repeated writes | **Risk of data loss** if cache crashes before flushing! | Analytics counters, view counts, likes, gaming state |
| **Write-Around** | Miss loads DB → cache | App writes **directly to DB**, bypassing cache | Prevents write-heavy one-off data from polluting hot cache RAM | First subsequent read is a cache miss | Logs, rarely re-read archive records |

```mermaid
sequenceDiagram
    autonumber
    participant App as App Server
    participant Cache as Redis Cache
    participant DB as PostgreSQL

    Note over App,DB: Cache-Aside Read Path
    App->>Cache: GET user:42
    alt Cache Hit (fast ~1ms)
        Cache-->>App: Return JSON
    else Cache Miss
        Cache-->>App: nil
        App->>DB: SELECT * FROM users WHERE id=42
        DB-->>App: User row
        App->>Cache: SET user:42 JSON EX 300
        App-->>App: Return User
    end

    Note over App,DB: Write Path (Update DB, then DELETE cache — safer than updating cache!)
    App->>DB: UPDATE users SET name='New' WHERE id=42
    App->>Cache: DEL user:42
```

> **Why `DELETE` the cache key on writes instead of `SET`ting it?** If two concurrent writes race (`W1` writes DB first, `W2` writes DB second, yet `W1` updates Redis *after* `W2`), Redis gets stuck serving **stale `W1` data**! Deleting the key ensures the next reader cleanly re-populates fresh state from DB.

### Cache Eviction Policies

When RAM is full, the cache must evict something:
- **LRU (Least Recently Used)**: Evicts the item untouched for the longest time. Built in $O(1)$ using a **Hash Map + Doubly Linked List**. Great default!
- **LFU (Least Frequently Used)**: Evicts the item with fewest accesses. Better when some old items stay consistently popular; slightly slower to react to sudden new trends.
- **FIFO (First In, First Out)**: Evicts oldest inserted item regardless of access frequency—simple, rarely optimal.
- **TinyLFU / W-TinyLFU** (Caffeine): Modern hybrid combining frequency sketch + recency window—resistant to one-time scan pollution!

### The 4 Famous Distributed Cache Failure Modes (and Fixes!)

| Failure Mode | What Happens | Concrete Fix |
| :--- | :--- | :--- |
| **1. Cache Stampede (Thundering Herd)** | A super-hot key expires at 12:00:00. 10,000 concurrent requests *all* miss and slam PostgreSQL simultaneously! | **Single-flight / Request Coalescing / Distributed Lock** (only 1 request rebuilds while others wait/retry), **Stale-While-Revalidate**, or **Probabilistic Early Expiration** (refresh before TTL hits 0). |
| **2. Cache Penetration** | Attackers/bugs repeatedly query non-existent IDs (`user:-9999`). Every request misses cache AND hits DB! | **Cache null/empty sentinel values** with short TTL (e.g., 60s), and/or put a **Bloom Filter** in front of the cache to reject nonexistent keys in RAM instantly. |
| **3. Cache Avalanche** | A huge batch of keys was loaded at the same time with identical TTL (`3600s`)—or the Redis cluster restarts—causing *all* keys to expire at once and melt the DB! | **Add random TTL jitter** (`baseTTL + random(0, 300s)`), multi-region replica failover, and rate-limit/circuit-break DB fallbacks. |
| **4. Hot Key Problem** | 1 celebrity key gets 500k QPS, overwhelming a single Redis shard even though CPU on other 9 shards is 2%! | Replicate the hot key across shards (`hotkey_1..hotkey_N`), AND put a tiny **in-process local cache** (1–5s TTL) right inside every API server! |

### Redis vs. Memcached (Quick Comparison)

- **Memcached**: Pure multi-threaded key-value string cache, ultra-simple memory model, zero persistence, ideal for simple raw horizontal string caching.
- **Redis**: Rich data structures (**Strings, Hashes, Lists, Sets, Sorted Sets (`ZSET` for leaderboards/sliding windows!), Bitmaps, HyperLogLog, Geospatial, Streams**), Lua scripting for atomic ops, Pub/Sub, optional persistence (RDB/AOF), replication & Redis Cluster. **Default choice in 95% of interviews.**
