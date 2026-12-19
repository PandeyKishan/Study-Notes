# Case Studies Part 1: Core Infrastructure Systems

> **Cluster 06 — Module 08**  
> **Systems Covered**: (1) URL Shortener · (2) Distributed Rate Limiter · (3) Unique ID Generator (Snowflake) · (4) Distributed Key-Value Store (Dynamo) · (5) Distributed Cache · (6) Notification System  
> **Key References**: *System Design Interview Vol. 1* (Alex Xu), System Design Primer, Hello Interview, NeetCode, Amazon Dynamo Paper

---

## 1. Design a URL Shortener (TinyURL / Bit.ly)

> **Core Patterns Tested**: Scaling Reads (100:1), Hashing vs. Encoding, Caching, Unique IDs, HTTP Redirect Semantics.

### Requirements & Quick Math
- **Functional**: Given long URL → return short URL (`bit.ly/3xK9pQ2`); hitting short URL redirects to long URL; optional custom alias & expiration TTL; optional basic click count.
- **Non-Functional**: High availability (reads cannot fail), low latency (**<10–50 ms** redirect), short links unguessable (or unique), **100:1 read:write ratio**.
- **Scale** (5-year retention):
  - **100M new URLs/day** $\rightarrow$ $100\text{M} / 10^5 = \mathbf{1,000\text{ writes/s}}$ (peak 3,000/s).
  - **10B redirects/day** $\rightarrow$ $\mathbf{100,000\text{ reads/s}}$ (peak 300,000/s!).
  - **Storage**: $100\text{M/day} \times 365 \times 5 \approx \mathbf{182\text{B records}} \times 500\text{ B} \approx \mathbf{90\text{ TB}}$ (fits nicely across sharded DBs/DynamoDB!).
  - **Short code length**: Using **Base62** (`[a-zA-Z0-9]` = 62 chars):
    - $62^6 \approx 56\text{ billion}$ (too tight for 182B!).
    - $62^7 \approx \mathbf{3.5\text{ trillion}}$ — **7 characters** easily lasts ~100 years!

### High-Level Architecture

```mermaid
flowchart LR
    Client["Client Browser"] --> LB["Load Balancer / CDN"]
    LB -->|POST /v1/urls| WriteSvc["URL Service\n(Write Path)"]
    LB -->|GET /3xK9pQ2| ReadSvc["Redirect Service\n(Read Path)"]
    WriteSvc --> IDGen["ID / Token Range Allocator\n(ZooKeeper / DB Hi-Lo Ranges)"]
    WriteSvc --> DB[(DB: DynamoDB / Sharded Postgres\nPK: short_code)]
    WriteSvc -.->|Invalidate / Warm| Cache[(Redis Cluster)]
    ReadSvc --> Cache
    Cache -.->|Miss| DB
    ReadSvc -.->|Async Click Event| Kafka["Kafka -> Analytics\n(Click Counts)"]

    style Client fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style LB fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style WriteSvc fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style ReadSvc fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style IDGen fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Cache fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style DB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Kafka fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
```

### Key Deep Dives & Interview Winning Points

1. **Generating the 7-Char Code — 3 Approaches**:
   - *Hash (MD5/SHA-256) + Truncate first 7 chars*: Simple, **but** truncation causes **collisions**! Requires DB lookup + salt/retry loop (extra latency, awkward under load).
   - *Global Auto-Increment ID + Base62 Encoding*: Guaranteed zero collisions! A single DB counter is a bottleneck, **so use Range Allocation (Hi-Lo / ZooKeeper / Redis `INCRBY 10000`)**—each app server reserves a block of 10,000 IDs in RAM and encodes them locally with zero network round trips!
   - *Security bonus (prevents scraping/guessing volume)*: Shuffle bits using a **bijective Feistel cipher / Sqids / Hashids** or random pre-generated Key Generation Service (KGS) tokens stored in a DB table!
2. **HTTP `301` vs. `302` Redirect**:
   - **`301 Moved Permanently`**: Browser **caches** the mapping forever and skips your server on future clicks. **Cheaper & faster**, **but** breaks click analytics and prevents changing/expiring the destination!
   - **`302 Found` (Temporary)** (or `307`): Browser hits your server *every time*. **Required if you track analytics, A/B test, or support dynamic link edits/expiration!**
3. **Cache & Negative Caching**: Cache hot short codes in Redis (80/20 rule—plus a tiny local LRU inside redirect servers for viral links!). Cache `"NOT_FOUND"` sentinels briefly (or check Bloom Filter) so malicious probes don't flood the DB.
4. **Analytics Offload**: Never run `UPDATE urls SET clicks = clicks + 1` synchronously during a redirect! Push a lightweight event to Kafka and aggregate in batches / Redis counters.

---

## 2. Design a Distributed Rate Limiter

> **Core Patterns Tested**: Algorithms, Edge Architecture, Atomic Redis Lua, Concurrency & Fail-Open vs. Fail-Closed.

### Requirements
- **Functional**: Limit requests per `userId`, `IP`, or `API key` using configurable rules (e.g., `100 req/min`, `10 req/sec`); return **`HTTP 429 Too Many Requests`** with `X-Ratelimit-Remaining` & `Retry-After` headers.
- **Non-Functional**: Ultra-low added latency (**<1–5 ms**), high availability, minimal memory footprint, accurate enough across distributed gateways.

### Where to Place It & Architecture

Place the rate limiter at the **API Gateway / Edge Proxy** (Envoy/NGINX/Kong) *before* expensive auth/DB calls—rejecting bad traffic as early as possible.

```mermaid
flowchart LR
    Client["Client"] --> GW["API Gateway Fleet\n(Local In-Memory Cache +\nRate Limiter Middleware)"]
    GW -->|Atomic Lua Script\nCheck + Increment| Redis[("Redis Cluster\n(Sharded by userId/IP)")]
    GW -->|Allowed| Svc["Backend Microservices"]
    GW -->|Blocked| Err["HTTP 429 Too Many Requests\n+ Retry-After header"]
    Rules["Rules DB / Config Service"] -.->|Pull periodically| GW

    style Client fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style GW fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Redis fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Svc fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Err fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style Rules fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
```

### Deep Dives
1. **Algorithm Choice**: Pick **Token Bucket** (allows clean short bursts, $O(1)$ memory) or **Sliding Window Counter** (avoids fixed-window boundary spike, $O(1)$ memory). *(Full comparison in Module 06.)*
2. **Atomic Redis Execution (Prevent Race Conditions)**: Never do separate `GET` + `SET` calls across the network. Run a single **Redis Lua script** (executes atomically on Redis's single thread) implementing Token Bucket: read `{tokens, lastRefill}`, refill based on Redis `TIME`, decrement if ≥1, write back with TTL.
3. **Scaling Across Multiple Data Centers**: Users routed globally may bounce between regions. **Don't** run synchronous cross-continent Redis calls on every request! Use **local region Redis** + asynchronous periodic delta sync (or GeoDNS pinning + slightly relaxed global quotas).
4. **Failure Policy**: If Redis crashes, **Fail-Open** (let requests through, alert SREs immediately!) for normal browsing so a limiter outage doesn't take down the entire company; **Fail-Closed** only for sensitive endpoints like password reset/OTP/payment attempts.
5. **Memory Sizing**: 10M active users × ~64 bytes/user (key + 2 numbers + overhead) $\approx$ **640 MB**—easily fits inside a tiny Redis cluster!

---

## 3. Design a Distributed Unique ID Generator (Twitter Snowflake)

> **Core Patterns Tested**: Distributed Coordination, Time-Sorted 64-bit IDs, Clock Skew, B-Tree Friendliness.

### Requirements
- Globally unique across hundreds of servers, **roughly sortable by creation time**, strictly fits in a **64-bit integer** (fast B-Tree indexing, half the size of 128-bit UUID!), high throughput (**≥10,000 IDs/s per node**), no single point of failure.

### Comparing Approaches
| Approach | 64-bit? | Time-Sorted? | Decentralized? | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **DB Auto-Increment** | Yes | Yes | No (SPOF!) | Only fine for small single-DB apps |
| **Multi-Master Ticket Server** (Flickr: odd/even step) | Yes | Poorly across servers | Partial | Awkward to scale from 2 → 50 nodes |
| **UUID v4 (Random)** | **No (128-bit)** | **No!** (destroys B-Tree page locality) | Yes | Simple, bad as InnoDB clustered PK |
| **UUID v7 / ULID** | No (128-bit) | **Yes!** (ms timestamp prefix) | Yes | Great modern choice when 128-bit is fine |
| **Twitter Snowflake** | **Yes (64-bit)** | **Yes!** | **Yes!** (zero runtime coordination!) | **Gold standard!** |

### The 64-Bit Snowflake Layout

```mermaid
flowchart LR
    S["Sign Bit\n1 bit\n(Always 0 = positive)"] --- T["Timestamp (ms since custom epoch)\n41 bits\n(~69 years!)"]
    T --- DC["Datacenter ID\n5 bits\n(32 DCs)"]
    DC --- M["Machine / Worker ID\n5 bits\n(32 machines/DC = 1,024 total)"]
    M --- Q["Sequence Counter\n12 bits\n(4,096 IDs/ms/machine!)"]

    style S fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style T fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style DC fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style M fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Q fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
```

- **Capacity Math**: $4,096\text{ IDs/ms} \times 1,000\text{ ms} = \mathbf{4.096\text{M IDs/sec per machine}}$!
- **Critical Deep Dive — Clock Drift (NTP moves backward!)**:
  - If current `ts < lastTs` by a **tiny amount (<5 ms)**: briefly sleep/spin until clock catches up.
  - If backward jump is **large**: **refuse to generate IDs** and raise an alert (or reserve 1–2 bits as a rollover epoch counter), preventing silent duplicate ID collisions!
- **Assigning Worker IDs**: Assign unique `(dcId, workerId)` once at boot via ZooKeeper/etcd/ConfigMap—zero network calls during actual ID generation!

---

## 4. Design a Distributed Key-Value Store (Dynamo / Cassandra)

> **Core Patterns Tested**: Consistent Hashing, Tunable Quorum ($W+R>N$), Gossip, Hinted Handoff, Merkle Trees, LSM-Trees.

*(Synthesizes the iconic Amazon Dynamo 2007 paper & Alex Xu Vol. 1 Ch. 6!)*

### Architecture of Every Dynamo-Style Node

- **API**: Simple `put(key, context, value)` and `get(key)` (coordinator node routes request to the **first $N$ distinct physical servers clockwise** on the consistent hash ring!).
- **Partitioning**: Consistent hashing with **virtual nodes (vnodes)** for uniform distribution.
- **Replication & Tunable Consistency**: Write to $W$ replicas, read from $R$ replicas (`N=3, W=2, R=2` for strong overlap; `W=1, R=1` for ultra-low-latency eventual).
- **Failure Detection (No Central Master!)**: **Gossip Protocol**—every second, each node sends its heartbeat table to a few random peers. If a node's heartbeat stalls across peers for a timeout, it's marked suspected/down.
- **Temporary Failures**: **Sloppy Quorum + Hinted Handoff**—accept writes on the next healthy node outside the top-$N$ preference list, tagged with a hint; replay back once the real node recovers.
- **Permanent Failures (Anti-Entropy)**: Background sync compares **Merkle Trees** of each shard range to detect and copy *only* divergent keys.
- **Conflict Resolution**: **Vector Clocks** (or client-side CRDT/merge) preserve concurrent versions instead of silently dropping writes with LWW.
- **Local Storage Engine**: **WAL + Memtable + SSTables (LSM-Tree)** + Bloom Filters (Module 03) for blazing sequential write speed!

```mermaid
flowchart TD
    Client["Client Request (put/get key)"] --> Coord["Coordinator Node\n(Routes via Hash Ring)"]
    Coord --> N1["Node A (Primary Owner)"]
    Coord --> N2["Node B (Replica 2)"]
    Coord --> N3["Node C (Replica 3)"]
    N1 -.->|Gossip Heartbeats| N2
    N2 -.->|Gossip Heartbeats| N3
    N3 -.->|Merkle Tree Anti-Entropy| N1
    N3 -.->|Hinted Handoff if N2 Down| N4["Node D (Temp Standby)"]

    style Client fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style Coord fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style N1 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style N2 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style N3 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style N4 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
```

---

## 5. Design a Distributed Cache (Redis Cluster / Memcached)

> **Core Patterns Tested**: LRU Internals, Consistent Hashing, Hot Keys, Cache Failure Modes, HA Replication.

### Key Components
1. **Single-Node Engine**: Hash Map (`key → DLL Node pointer`) + Doubly Linked List (Head = MRU, Tail = LRU) gives **$O(1)$ `GET`, `PUT`, and eviction**. Add a min-heap or timing wheel for lazy + periodic active TTL expiration.
2. **Sharding & Routing**: Consistent hashing ring with vnodes (Memcached: smart client hashes directly; Redis Cluster: **16,384 hash slots** via `CRC16(key) % 16384` mapped across primaries, returning `MOVED` redirect if client hits wrong slot!).
3. **High Availability**: Each shard has **1 primary + 1–2 async replicas** (Redis Sentinel or Cluster gossip election promotes a replica in seconds if primary fails).
4. **Dealing with Real Production Traps**:
   - *Hot keys*: Replicate key (`k#1..k#N`) + small L1 local Caffeine cache inside app servers.
   - *Big keys*: Avoid storing 50 MB blobs/sets in one single-threaded Redis key—blocks the event loop for everyone!
   - *Eviction*: `allkeys-lru` / `volatile-lru` (or W-TinyLFU).
   - *Cache stampede/penetration/avalanche*: Coalescing locks, Bloom filter, TTL jitter (Module 04).

---

## 6. Design a Notification System (Push, SMS & Email)

> **Core Patterns Tested**: Pluggable Adapters, Priority Queues, Deduplication, Rate Limiting, DLQ & Opt-Out Preferences.

### Architecture

```mermaid
flowchart TD
    Producers["Order / Social / Billing\nMicroservices"] -->|"POST /v1/notifications\nor Kafka Event"| NotifSvc["Notification Service\n1. Auth & Validate\n2. User Opt-In / DND Check\n3. Rate Limit & Dedup\n4. Template Render"]
    NotifSvc --> UserDB[(User Preferences &\nDevice Tokens DB)]
    NotifSvc --> PQ["Priority Kafka / SQS Queues\n(High: OTP/Fraud | Low: Marketing)"]
    PQ --> WPush["Push Workers\n(APNs / FCM)"]
    PQ --> WSMS["SMS Workers\n(Twilio / SNS)"]
    PQ --> WEmail["Email Workers\n(SendGrid / SES)"]
    WPush & WSMS & WEmail -.->|Failed after N retries| DLQ["Dead Letter Queue\n(Alert + Replay)"]
    WPush & WSMS & WEmail -.-> Log["Notification Log &\nAnalytics DB (Click/Open)"]

    style Producers fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style NotifSvc fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style UserDB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style PQ fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style WPush fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style WSMS fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style WEmail fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style DLQ fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style Log fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
```

### Critical Design Details
1. **Separate Queues by Channel & Priority**: Never let a 10M-user marketing email blast sit *ahead of* a user's **OTP login SMS**! Isolate topics/queues per channel *and* priority (`critical` vs. `bulk`).
2. **Prevent Duplicate Notifications**: Include a unique `notificationId` / `eventId` stored in Redis/DB with TTL so worker retries on network blips don't spam users twice (at-least-once + dedup!).
3. **User Respect**: Check opt-out settings, quiet hours (time zone aware!), and per-user frequency caps ("max 5 promos/day").
4. **Vendor Fallback**: Wrap Twilio/SendGrid/FCM behind an adapter interface so if Primary SMS provider goes down, traffic automatically fails over to Backup Provider.
5. **Security & Compliance**: Unsubscribe links (`RFC 8058`), GDPR opt-out audit log, authenticated internal service-to-service callers only (prevent SMS pumping fraud!).
