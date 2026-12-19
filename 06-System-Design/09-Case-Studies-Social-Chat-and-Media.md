# Case Studies Part 2: Social Feeds, Real-Time Chat, Video & Collaboration

> **Cluster 06 — Module 09**  
> **Systems Covered**: (7) News Feed / Timeline (Twitter / Instagram) · (8) Chat System (WhatsApp / Discord / Slack) · (9) Video Streaming (YouTube / Netflix) · (10) Collaborative Editor (Google Docs)  
> **Key References**: *System Design Interview Vol. 1* (Alex Xu), Hello Interview, Gaurav Sen, Discord Engineering Blog (How Discord Stores Trillions of Messages), Netflix TechBlog, ByteByteGo

---

## 7. Design a News Feed / Home Timeline (Twitter / X & Instagram)

> **Core Patterns Tested**: Fan-out on Write (Push) vs. Fan-out on Read (Pull) vs. Hybrid Celebrity Model, Cursor Pagination, Timeline Caching.

### Requirements & Scale
- **Functional**: Post tweets/photos, follow/unfollow users, view chronologically (or ranked) home timeline with infinite scroll.
- **Non-Functional**: Feed load **<200 ms p99**, high availability (eventual consistency OK—seeing a friend's post 2 seconds later is totally fine!), heavy read bias (**100M+ DAU**).

### The Core Architectural Dilemma: Push vs. Pull vs. Hybrid

```mermaid
flowchart TD
    Post["User Posts a Tweet"] --> Check{"Author Follower Count\n> 50k (Celebrity)?"}
    Check -->|No: Normal User| Push["Fan-out on Write (PUSH)\nWorker reads followers from Social Graph\nPrepends tweetId into each follower's Redis timeline list"]
    Check -->|Yes: Celebrity e.g. 50M followers| Pull["Fan-out on Read (PULL)\nDo NOT write 50M Redis entries!\nStore once in author's Tweet DB/Cache"]
    Read["User Requests GET /v1/feed"] --> Merge["Feed Service:\n1. Read pre-computed Redis timeline (O(1)!)\n2. Fetch recent posts from celebrities user follows\n3. Merge, sort by Snowflake ID/Rank, hydrate post objects"]

    style Post fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Check fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Push fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Pull fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style Read fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style Merge fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
```

| Model | Write Cost | Read Cost | Weakness |
| :--- | :--- | :--- | :--- |
| **Fan-out on Write (Push)** | High (writes to $F$ follower timelines!) | **Ultra-fast $O(1)$** (precomputed Redis list) | **Celebrity Hot Key**: 50M followers = 50M Redis writes per tweet (minutes of lag!). Wastes RAM pushing to inactive users. |
| **Fan-out on Read (Pull)** | **Tiny $O(1)$** (1 DB insert) | **Slow** (joins/queries tweets of *all* 500 followed users on every refresh!) | Hard to hit <200 ms p99 under heavy read traffic. |
| **Hybrid (Industry Winner!)** | Fast for normal users, $O(1)$ for celebrities | Fast (merge precomputed list + small list of followed celebrities) | Slightly more merge logic on read path. |

### Key Deep Dives
1. **Store Only IDs in Timeline Cache!** Store `(tweetId, authorId)` (16 bytes) in Redis Sorted Set/List capped at ~500–800 recent items per active user—**not** full tweet JSON bodies! Hydrate tweet bodies & author avatars separately (tiny RAM, edits/deletes propagate automatically!).
2. **Skip Inactive Users**: Don't waste Redis RAM maintaining precomputed timelines for users who haven't opened the app in 30 days; build their timeline via Pull if they suddenly return.
3. **Media Handling**: Upload images/videos directly via **presigned S3 URLs** + serve via CloudFront CDN.
4. **Algorithmic Ranking**: If adding "For You" ranking instead of pure chronology, feed candidates (~1,000 posts from push + pull + interest graph) into a lightweight **ML Ranking Service** before returning the top 20.
5. **Follow / Unfollow**: On unfollow, don't scan Redis immediately—filter or remove lazily; on follow, optionally backfill author's last 20 tweets.

---

## 8. Design a Real-Time Chat System (WhatsApp / Slack / Discord)

> **Core Patterns Tested**: Stateful WebSocket Gateways, Message Routing via Presence/Session Directory, Group Fan-Out, LSM-Tree Storage Modeling, Ordering & Delivery Receipts.

### Architecture (1-on-1 & Group Messaging)

```mermaid
flowchart LR
    A["User A (Phone)"] <-->|WebSocket| WS1["Chat Gateway 1\n(Stateful TCP)"]
    B["User B (Phone)"] <-->|WebSocket| WS2["Chat Gateway 2\n(Stateful TCP)"]
    WS1 --> MsgSvc["Chat / Message Service"]
    MsgSvc --> ID["Snowflake ID Gen\n(Per-Channel Ordering)"]
    MsgSvc --> DB[("Message Store\nCassandra / ScyllaDB\nPK: (channel_id, bucket)")]
    MsgSvc --> Session["Session / Presence Service\n(Redis: userId -> gatewayId)"]
    MsgSvc --> PubSub["Kafka / Redis Pub/Sub\n(Deliver to User B's Gateway)"]
    PubSub --> WS2
    MsgSvc -.->|If User B Offline| Push["Push Notif Service\n(APNs / FCM)"]

    style A fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style B fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style WS1 fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style WS2 fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style MsgSvc fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style ID fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style DB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Session fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style PubSub fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Push fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

### Deep Dives That Separate Senior Candidates
1. **Why Cassandra / ScyllaDB for Messages? (Discord's Real Evolution!)**:
   - Chat is **write-heavy + append-only + read recent messages per channel**.
   - Partition Key: **`(channel_id, bucket)`** (where `bucket` = 10-day window!). Clustering Key: **`message_id` (Snowflake, DESC)**.
   - *Why add `bucket`?* Without bucketing, a busy Discord server running for 5 years creates a **100 GB unbounded hot partition** that ruins Cassandra performance! (Discord famously moved from MongoDB → Cassandra → **ScyllaDB** in C++ to crush JVM GC pauses and tail latency, adding **request coalescing** when 100k users read the same channel simultaneously!)
2. **Message Ordering**: Never trust clients' phone clocks! Assign monotonic **Snowflake / per-channel sequence IDs** server-side.
3. **Delivery Guarantees & Double-Checkmarks (Sent / Delivered / Read)**:
   - *Single tick (Sent)*: Server persisted message to DB and sent `ACK` to sender.
   - *Double tick (Delivered)*: Recipient's device received message over WS and sent `DELIVERED` ack.
   - *Blue tick (Read)*: Recipient opened chat → client sends `last_read_message_id` (watermark, **not** 1 row per message in groups!).
   - *Idempotency*: Client attaches a `clientMessageId` (UUID) so retrying after a subway tunnel drop never creates duplicate messages!
4. **Online Presence ("Green Dot")**: Client sends heartbeat every **5–10 seconds** to Presence Service (Redis key with **30s TTL**). **Never broadcast online status changes to all 5,000 friends on every flap!** Use **fan-out only to currently open chat screens** or pull on demand with brief caching.
5. **Small Group vs. Giant Channel**:
   - Small group (≤500 members, WhatsApp): Store **1 copy per message** + per-user inbox sync cursor (or fan-out directly to online members' gateways).
   - Giant server (100k+ members, Discord/Slack): **Never fan-out write to 100k personal inboxes!** Clients subscribe to `channel_id` and pull/receive via multiplexed channel pub/sub.
6. **Multi-Device Sync**: Track `last_synced_msg_id` per device (`userId + deviceId`); on reconnect, client queries `WHERE channel_id = X AND message_id > last_synced_msg_id`.

---

## 9. Design a Video Streaming Platform (YouTube / Netflix)

> **Core Patterns Tested**: Presigned Resumable Large-Blob Uploads, DAG Transcoding Pipeline, Adaptive Bitrate Streaming (HLS/DASH), Tiered CDN Edge Caching.

### Upload & Processing Pipeline (Write Path)

```mermaid
flowchart LR
    Creator["Creator Browser"] -->|1. Request Upload URL| API["Upload / Metadata API"]
    API -->|2. Return Presigned URL| Creator
    Creator -->|"3. Direct Multipart / Resumable\nUpload - Chunked"| RawS3["Raw Video Bucket\n(S3 / GCS)"]
    RawS3 -->|4. ObjectCreated Event| Queue["Kafka / SQS"]
    Queue --> DAG["Transcoding Workers (DAG)\nSplit -> Encode 240p/720p/1080p/4K\n-> Audio -> Thumbnails -> Captions"]
    DAG --> EncS3["Encoded Segments Bucket\n(HLS .ts/.m4s + .m3u8 manifest)"]
    EncS3 --> CDN["Global CDN Edge PoPs\n(Open Connect / CloudFront)"]
    DAG --> MetaDB[(Video Metadata DB\nPostgres + Read Cache)]

    style Creator fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style API fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style RawS3 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Queue fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style DAG fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style EncS3 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style CDN fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style MetaDB fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
```

### Deep Dives
1. **Never Proxy Raw Video Through API Servers**: A 4 GB upload kills server bandwidth and memory. Issue **presigned S3 multipart upload URLs** (5–10 MB chunks) with **resumable uploads** so a Wi-Fi drop at 90% only retries chunk 412—not the whole file!
2. **Parallel Chunked Transcoding**: Split raw video into **Group of Pictures (GOP)** segments (~4–6 seconds each) and encode resolutions (`360p`, `720p`, `1080p`, `4K`) & codecs (`H.264`, `VP9`, `AV1`) **in parallel** across a worker DAG (via Temporal or AWS MediaConvert). A 2-hour movie encodes in minutes instead of hours!
3. **Adaptive Bitrate Streaming (HLS / MPEG-DASH)**: Player downloads a tiny **manifest playlist (`.m3u8` / `.mpd`)** listing available bitrates and chunk URLs. As the user walks into an elevator and bandwidth drops, the player seamlessly switches the *next* 4-second chunk from `1080p` → `480p` with zero buffering spinner!
4. **Tiered Caching & Netflix Open Connect**: Popular videos (top 5% = 80%+ of views) sit in ISP-local CDN appliances right inside Comcast/AT&T networks, pre-populated overnight during off-peak hours! Long-tail rare videos fall back to S3 origin.
5. **View Counts & Likes**: Buffer in local memory / Redis / Kafka → flush periodically to DB (eventual consistency saves millions of hot-row locks!).

---

## 10. Design a Collaborative Document Editor (Google Docs / Notion)

> **Core Patterns Tested**: WebSockets, Operational Transformation (OT) vs. CRDTs, Operation Log + Snapshotting, Presence Cursors.

### The Core Problem: Concurrent Edits Converging Identically
Document starts as `"ABC"`.
- **Alice** inserts `"X"` at index `1` → `"AXBC"`.
- **Bob** concurrently deletes index `2` (`"C"`) → `"AB"`.
If both servers blindly apply the raw index operations in different orders, Alice ends up with `"AXB"` and Bob ends up with `"AXC"`—**permanently corrupted diverged documents!**

### The Two Famous Solutions

| Approach | How It Works | Strengths | Weaknesses | Used By |
| :--- | :--- | :--- | :--- | :--- |
| **Operational Transformation (OT)** | A **central authoritative server** transforms incoming operations' indices against concurrent ops that arrived first, then broadcasts transformed ops to everyone! | Compact history, mature, lower RAM for huge docs | **Notoriously tricky to write bug-free**; requires a central server ordering mutations | **Google Docs**, Microsoft Word Web |
| **CRDTs (Conflict-free Replicated Data Types)** | Every character receives a **globally unique fractional/Lamport ID** instead of a fragile array index (`"A" < id(0.5)="X" < "B"`). Mathematical commutativity guarantees **all replicas converge automatically regardless of arrival order!** | Works **offline-first & peer-to-peer** without a central coordinator! Easier math than OT | Higher memory overhead (tombstones for deleted chars); periodic garbage collection/compaction needed | **Figma**, **Notion** (variants), Apple Notes, Yjs / Automerge |

### Production Architecture Highlights
- **Sticky Doc Routing**: Route all collaborators of `doc_123` to the **same regional Collaboration Server** (via consistent hashing / service registry) so it keeps the active doc state in RAM and coordinates low-latency edits (~20–50 ms).
- **Storage = Append-Only Op Log + Periodic Snapshots**: Persist every operation to a durable log (WAL/Kafka/Cassandra) and write a full compressed snapshot to **S3** every ~500 ops or 30s so opening a doc never replays 100,000 ancient keystrokes!
- **Cursor / Selection Presence**: Broadcast ephemeral cursor positions over WebSocket with throttling—**never persist cursors to disk!**
- **Permissions**: Check ACLs (`Owner`, `Editor`, `Viewer`) in a fast relational DB + Redis cache *before* upgrading a WebSocket connection.
