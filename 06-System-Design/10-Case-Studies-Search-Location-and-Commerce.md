# Case Studies Part 3: Search, Web Crawlers, Ride-Sharing & High-Contention Booking

> **Cluster 06 — Module 10**  
> **Systems Covered**: (11) Search Autocomplete / Typeahead · (12) Distributed Web Crawler · (13) Proximity & Ride-Sharing (Uber / Lyft / Yelp) · (14) Ticket Booking / Flash Sale (Ticketmaster)  
> **Key References**: *System Design Interview Vol. 1 & Vol. 2* (Alex Xu & Sahn Lam), Hello Interview (Uber & Ticketmaster Deep Dives), System Design Primer, Uber Engineering (H3)

---

## 11. Design Search Autocomplete / Typeahead

> **Core Patterns Tested**: Trie Data Structure, Precomputed Top-K Caching, Async Log Aggregation, Prefix Sharding, Client Debouncing.

### Requirements & Scale
- Return **top 5 most popular search queries** matching a prefix as the user types.
- **Latency**: **<100 ms** end-to-end (feels instant!).
- **Traffic**: 10B searches/day $\approx$ 100,000 QPS × ~5 keystrokes per search = **500,000 QPS peak**!

### Architecture (Write/Analytics Path vs. Read Path)

```mermaid
flowchart LR
    subgraph Offline["Offline / Near-Real-Time Build Pipeline"]
        Logs["Search Query Logs\n(Kafka)"] --> Agg["Batch / Stream Aggregator\n(Spark / Flink)\nHourly/Daily counts"]
        Agg --> TrieBuild["Trie Builder\nPrecomputes Top-5 per node!"]
        TrieBuild --> S3["Trie Snapshot (S3 / DB)"]
    end

    subgraph Online["Ultra-Fast Read Path (<100ms)"]
        User["User Typing 'sys...'"] -->|Debounce 150ms + Browser Cache| CDN["CDN / Edge Cache"]
        CDN --> API["Autocomplete Servers\n(In-Memory Read-Only Trie)"]
    end

    S3 -.->|Atomic Blue-Green\nSnapshot Swap| API

    style Offline fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a
    style Online fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a
    style Logs fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Agg fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style TrieBuild fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style S3 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style User fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style CDN fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style API fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
```

### Key Deep Dives
1. **The Secret Optimization — Precompute Top-5 at Every Trie Node**: Naive DFS traversal from `"a"` visits millions of descendant nodes! Instead, store the **top-5 `(query, score)` list right inside every node** (cap prefix depth at e.g. 50 chars). Lookup becomes strictly **$O(L)$** (just 3–10 pointer hops—microseconds!).
2. **Never Mutate the Serving Trie Live**: Rebuild immutable trie snapshots offline (hourly/daily) and swap cleanly in memory (no read/write locks!). For **breaking trending news** (e.g., an earthquake or live game), overlay a tiny real-time **Flink/Redis Trending Boost Layer**!
3. **Slash Read QPS by 70%+ Before It Hits Your Servers**:
   - **Client debouncing** (wait 100–200 ms between keystrokes).
   - **Browser local caching** (typing `"sy"` → `"sys"` → backspace `"sy"` hits RAM locally!).
   - **CDN caching** for common short prefixes (`"a"`, `"we"`, `"how"`)—they barely change!
4. **Sharding the Trie** (if it exceeds 1 machine's RAM): Partition by **first 1–2 characters** (`a–c`, `d–f`, ...) using historical traffic distribution (because `"s"` gets far more traffic than `"z"`!).
5. **Filtering & Personalization**: Strip profanity/unsafe queries in the offline build pipeline; optionally blend regional/language tries (`en-US`, `hi-IN`).

---

## 12. Design a Distributed Web Crawler

> **Core Patterns Tested**: URL Frontier (Politeness + Priority), Deduplication (Bloom Filter / SimHash), Distributed Workers, Trap Avoidance.

### Architecture

```mermaid
flowchart LR
    Seed["Seed URLs"] --> Frontier["URL Frontier\n- Priority Queues (PageRank/Freshness)\n- Politeness Queues (1 req/sec per host!)"]
    Frontier --> Workers["Distributed Fetcher Workers"]
    Workers --> DNS["Local DNS Cache\n(Custom Resolver)"]
    Workers -->|Fetch HTML| Web((Internet))
    Workers --> Parse["HTML Parser\n(Extract Text + Links)"]
    Parse --> ContentDedup["Content Dedup\n(Hash / SimHash for near-dupes)"]
    ContentDedup --> Blob["Raw Page Storage (S3)"]
    Parse --> URLDedup["URL Seen Filter\n(Bloom Filter + RocksDB)"]
    URLDedup -.->|Unseen Valid URLs| Frontier

    style Seed fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style Frontier fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Workers fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style DNS fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Web fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style Parse fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style ContentDedup fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Blob fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style URLDedup fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
```

### The 5 Classic Pitfalls (Interview Checklist!)
1. **Politeness** (don't DDoS small websites!): Group URLs into **per-host queues** so *only one* fetcher hits `example.com` at a time with a configurable delay (`Crawl-delay` in `robots.txt`).
2. **DNS Bottleneck**: Standard synchronous OS DNS lookups choke crawlers! Run dedicated async local **DNS cache servers** inside the crawl cluster.
3. **URL & Content Deduplication**: Billions of URLs won't fit raw in RAM. Use a **Bloom Filter** (plus persistent RocksDB) to track seen URLs, and **Content Hash / SimHash** to skip near-duplicate mirrored pages!
4. **Spider Traps**: Infinite dynamic calendars (`/cal/2099/12/31/...`) or recursive query strings. Cap max URL length, max path depth, and per-domain page budget.
5. **Freshness & Robots.txt**: Cache `robots.txt` per domain; re-crawl high-priority news sites hourly and static blogs monthly.

---

## 13. Design Uber / Lyft (Ride-Sharing & Proximity Matching)

> **Core Patterns Tested**: High-Frequency Location Ingestion, Geospatial Indexing (Geohash / H3 / S2), Concurrency / Atomic Driver Dispatch Locking, Real-Time WebSocket Updates.

### Scale & Why It's Unique
- **1M active drivers** sending GPS updates **every 4 seconds** $\rightarrow$ **250,000 location writes/sec!**
- **100k ride requests/min** (bursty during rush hour/rain!).
- Notice: driver locations are **ephemeral & constantly overwritten** (no need to write every 4s GPS ping to Postgres!).

### High-Level Architecture

```mermaid
flowchart TD
    Driver["Driver App\n(GPS every 4s)"] -->|WS / HTTP| LocSvc["Location Ingestion Service"]
    LocSvc --> GeoIdx[("Live Location Store\nRedis Geo / Sharded H3 Index\n(TTL 15s = auto-expire offline!)")]
    LocSvc -.->|Async Batch| TSDB["Trip History / Analytics\n(Kafka -> S3 / Cassandra)"]

    Rider["Rider App"] -->|POST /v1/rides| RideSvc["Ride / Trip Service"]
    RideSvc --> Match["Matching & Dispatch Service\n1. Query nearby drivers (H3/Geohash k-ring)\n2. Rank by ETA (Routing Service)\n3. Lock driver atomically (TTL 15s!)"]
    Match --> GeoIdx
    Match --> TripDB[(Trip DB - PostgreSQL\nACID State Machine)]
    Match -->|Push Ride Offer| Notif["WebSocket / Push Gateway"]
    Notif --> Driver

    style Driver fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style Rider fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style LocSvc fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style GeoIdx fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style TSDB fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style RideSvc fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Match fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style TripDB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Notif fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
```

### Critical Deep Dives
1. **Live Geo Storage & Geospatial Index**: Store only active *available* drivers in **Redis Geo (`GEOADD` / `GEOSEARCH`)** or sharded in-memory **Uber H3 hexagonal index** (sharded by city/region cell!). Give every driver key a **15s TTL** so drivers who lose battery/signal automatically disappear from search! *(Note: for Yelp/Google Maps static business search, **QuadTree + Elasticsearch** shines instead because locations barely move.)*
2. **Preventing Double-Dispatch (Two Riders Offered the Same Driver!)**:
   - Before sending a ride offer to Driver `D7`, acquire an **atomic lock / state transition**: `SET driver_lock:D7 <rideId> NX EX 15` (expires in 15s if driver ignores the offer!).
   - Better yet: keep the authoritative trip & driver assignment in **PostgreSQL** with `UPDATE drivers SET status='OFFERED', active_ride_id=? WHERE id=D7 AND status='AVAILABLE'` (`rows_affected == 1`)!
   - If the driver rejects or times out (15s), move to the next candidate sequentially (or use **offer timeout + background retry**).
3. **Real ETA vs. Straight-Line Distance**: Straight-line ("as the crow flies") picks a driver across a river with a 20-minute bridge detour! First grab **top 10–20 nearest candidates** via H3/Geohash (cheap), then call the **Routing / ETA Service** (Contraction Hierarchies on road graph) to rank the *real fastest driver*.
4. **Live Tracking During Active Ride**: Once matched, push driver location updates over WebSocket to the rider (~every 4s) via Redis Pub/Sub channel `ride:{rideId}`.
5. **City Sharding & Dynamic Surge Pricing**: Shard dispatch naturally by city/metro area (a ride in NYC never matches a driver in Chicago!). Track supply (available drivers) vs. demand (rider opens) per **H3 hexagon** in Flink to compute surge multipliers dynamically.

---

## 14. Design Ticketmaster / Flash Sale Booking System

> **Core Patterns Tested**: Extreme Contention, Preventing Overselling, Temporary Seat Hold with TTL, Virtual Waiting Room, Idempotent Payments.

### The Core Nightmare
Taylor Swift drops 50,000 stadium tickets at 10:00 AM. **2,000,000 fans** click *"Buy Seat A12"* in the exact same second!
- **Absolute Non-Negotiable Rule**: **NEVER double-sell the same seat**, and **NEVER charge someone who didn't get a seat!**
- **Read vs. Write Split**: Browsing event pages & venue layouts is **massive read-heavy** (CDN + Redis cache). *Reserving/paying for a seat* is **ultra-high-contention ACID write**!

### Architecture

```mermaid
flowchart TD
    Fans["2M Fans at 10:00 AM"] --> VWR["1. Virtual Waiting Room\n(Queue-it / Redis FIFO Queue)\nAdmits e.g. 5,000 users/sec"]
    VWR --> API["Booking Service"]
    API -->|Browse Event / Seat Map| Cache[("Redis Cache + CDN\n(Eventual OK for map view)")]
    API -->|2. Reserve Seat 10-min Hold| Lock["Redis Atomic Lock / Hold\nSET seat:E1:A12 userId NX EX 600"]
    API -->|3. Final ACID Booking| DB[("PostgreSQL (Sharded by event_id)\nSeat Table: AVAILABLE / HELD / BOOKED\nUNIQUE constraint + OCC / FOR UPDATE")]
    API -->|"4. Charge Card - Idempotency Key"| PSP["Stripe / Payment PSP"]
    Sweeper["Expiry Sweeper / Delayed SQS"] -.->|Unpaid after 10 min| DB

    style Fans fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style VWR fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style API fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Cache fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Lock fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style DB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style PSP fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Sweeper fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

### The Winning Multi-Layer Defense Against Overselling
1. **Layer 1 — Virtual Waiting Room** (smooths the 2M spike!): Instead of letting 2M browsers crush Postgres simultaneously, grant timed admission tokens (WebSocket/SSE queue position) letting e.g. 5,000 users/sec into the checkout room.
2. **Layer 2 — Two-Step Reserve → Pay Flow**:
   - **Step A (Reserve / Hold for 10 min)**: User clicks Seat A12. Run an atomic conditional SQL update (or Redis fast-reject lease backed by Postgres source of truth!):
     ```sql
     UPDATE seats
     SET status = 'HELD', held_by = :userId, held_until = NOW() + INTERVAL '10 minutes'
     WHERE event_id = :eventId AND seat_id = :seatId
       AND (status = 'AVAILABLE' OR (status = 'HELD' AND held_until < NOW()));
     ```
     **Only 1 request gets `rows_affected == 1`!** Everyone else instantly receives `409 Conflict — Seat just taken`. Notice the `held_until < NOW()` clause—seats **automatically self-heal** even if the expiry sweeper lags!
   - **Step B (Confirm & Pay)**: User enters credit card with an **`Idempotency-Key`**. Verify `held_by == :userId AND held_until > NOW()` **both before charging and when finalizing `status = 'BOOKED'`**. (If the user paid at minute 10:01 after losing the hold, automatically trigger an idempotent refund!)
3. **Why PostgreSQL Over Redis-Only Locks?** Redis holds are great as a *fast shield* absorbing 99% of duplicate clicks, **but** async Redis failover can lose a lock! Always make **PostgreSQL (with atomic `UPDATE` / `UNIQUE` constraint)** the final authoritative ledger for ticket ownership.
4. **General Admission (No Assigned Seats — e.g., Flash Sale iPhones)**: Use **Inventory Bucketing / Sharded Counters** (split 50,000 units into 100 rows of 500 each) so concurrent buyers don't serialize on a single hot DB row!
5. **Search & Browse Scale**: Sync event metadata to **Elasticsearch** for keyword/city/date filtering and cache seat maps heavily (~2–5s TTL + SSE live seat-taken diffs).
