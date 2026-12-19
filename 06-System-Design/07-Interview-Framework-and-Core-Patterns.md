# The System Design Interview Framework & Universal Architectural Patterns

> **Cluster 06 — Module 07**  
> **Level**: Interview Execution Playbook (Mid-Level → Senior → Staff)  
> **Key References**: Hello Interview (Delivery Framework & Core Patterns), *System Design Interview Vol. 1* (Alex Xu, Ch. 3), Exponent (Aced), System Design Primer (Donne Martin), NeetCode, Gaurav Sen

---

## 🌱 0. Why Brilliant Engineers Fail System Design Interviews

The #1 reason smart engineers fail a 45-minute system design interview is **not** lack of technical knowledge—it is **running out of time, rambling on irrelevant details, or drawing a messy diagram without a clear narrative**.

You don't need to reinvent architecture from scratch for every prompt. Top candidates follow a **strict, repeatable, time-boxed Delivery Framework** and instantly recognize **8 repeatable Architectural Patterns** underneath almost every interview question ever asked.

---

## ⏱️ 1. The 45-Minute Battle-Tested Delivery Framework

*(Synthesized from Hello Interview, Alex Xu, System Design Primer & Exponent/Aced)*

```mermaid
flowchart LR
    R["1. Requirements\n(~5 min)\nFunctional + NFRs\n+ Key Numbers"] --> E["2. Core Entities\n(~2 min)\nPrimary Domain Nouns"]
    E --> A["3. API / Interface\n(~4-5 min)\n2-4 Core Endpoints\n+ Pagination/Protocols"]
    A --> H["4. High-Level Design\n(~12-15 min)\nHappy Path End-to-End\nSimple Working System"]
    H --> D["5. Deep Dives\n(~15-18 min)\nSolve Hard NFRs,\nBottlenecks & Failures"]
    D --> W["6. Wrap-Up\n(~2 min)\nObservability, Edge Cases\n& Future Trade-offs"]

    style R fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style E fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style A fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style H fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style D fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style W fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
```

### Minute-by-Minute Playbook (With Exact Phrases You Can Use!)

#### Step 1: Clarify Requirements (~5 minutes)
- **Functional Requirements** (pick **3–4 core features**, explicitly list **out-of-scope** items!):
  - *"To keep us focused within 45 minutes, I'll design [Core Feature 1, 2, 3]. I'll treat [Payments/Auth/Analytics/Admin] as out of scope unless you'd like to dive in."*
- **Non-Functional Requirements (NFRs)** — these literally drive your deep dives later! Always clarify:
  - **Scale**: DAU, read vs. write ratio, peak QPS, storage retention.
  - **Consistency vs. Availability**: *"Do we need strong consistency (no double-booked seats), or is eventual consistency fine (a like count off by 1 for 2 seconds)?"*
  - **Latency**: *"Target p99 under 200 ms for reads? Real-time updates under 500 ms?"*
  - **Durability / Fault Tolerance**: Zero data loss? Multi-region?
- **Quick Capacity Check** (~2 min *only if it changes design* — Hello Interview rule: skip fluff math if it doesn't influence a component choice!).

#### Step 2: Core Entities (~2 minutes)
Simply list the 3–5 primary domain nouns (data tables/objects) before writing APIs. This grounds your entire design!
- Example (Twitter): `User`, `Tweet`, `Follow`, `Timeline`.
- *Notice*: Wait to flesh out full column schemas, indexes, and partition keys until High-Level Design / Deep Dives.

#### Step 3: API / System Interface (~4–5 minutes)
Define 2–4 clean client-facing endpoints matching your functional requirements:
```text
POST   /v1/tweets                       { content, mediaIds[] } -> 201 { tweetId }
DELETE /v1/tweets/{tweetId}             -> 204
POST   /v1/users/{userId}/follow        -> 200
GET    /v1/feed?cursor=...&limit=20     -> 200 { tweets[], nextCursor }
```
- Call out **security/auth** in one quick line (*"userId comes from the verified JWT/session token, never the request body!"*).
- Mention protocol choice only when non-REST (e.g., WebSocket for chat, gRPC internally, SSE for live feed).

#### Step 4: High-Level Design — *One Functional Requirement at a Time* (~12–15 minutes)
- Start **simple and clean**: draw boxes and trace **Requirement 1** end-to-end (Client → LB/API Gateway → Service → Database), then extend cleanly for Requirement 2 and Requirement 3.
- **Keep data flow crystal clear** (number your arrows `1 -> 2 -> 3`!).
- **Do NOT prematurely optimize!** Mention potential issues briefly (*"Later in deep dives, we'll handle celebrity fan-out and cache stampedes"*), park them, and finish a **complete working system** by minute 25!

#### Step 5: Deep Dives & Scaling (~15–18 minutes)
Go straight back to your **Non-Functional Requirements** and proactively identify the 2–3 hardest technical bottlenecks—*don't wait passively for the interviewer to pull them out of you*:
- *"Now that our core functional flow works, let's solve the hardest constraints: (1) high-read latency & hot celebrity keys, (2) preventing double-booking under flash spikes, and (3) fault tolerance if our cache or worker crashes."*
- Always state **at least 2 options + explicit trade-offs** before choosing one! (*"Option A is Fan-out on Write—blazing reads, bad for celebrities. Option B is Fan-out on Read—cheap writes, slower reads. Let's pick a Hybrid..."*)

#### Step 6: Quick Wrap-Up (~2 minutes)
Briefly note monitoring/alerting (RED metrics, lag alerts), security/rate limiting, and one thing you'd improve next—then stop cleanly with time left for questions.

---

## 🧩 2. The 8 Universal Architectural Patterns (Hello Interview Style)

Almost *every* system design interview question is a remix of 2–3 of these 8 core patterns. Recognize them instantly and you'll never freeze on an unfamiliar prompt!

| # | Pattern | Signal in the Prompt | Proven Toolkit / Solution | Appears In |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Scaling Reads** | Read:Write ≥ 20:1, global users, sub-100ms feeds | Indexing, Read Replicas, **Cache-Aside (Redis)**, **CDN**, Denormalization, Materialized Views | URL Shortener, Twitter Feed, Yelp, YouTube |
| **2** | **Scaling Writes** | Massive write QPS (100k+/s), bursty spikes | **Async Queue (Kafka/SQS)**, Batching, **LSM-Tree DB (Cassandra/ScyllaDB)**, **Sharding**, Key Salting, Write-Behind | Chat ingestion, Ad clicks, Uber GPS, Logging/Metrics |
| **3** | **Dealing with Contention** | Double-booking, limited inventory, flash sales | Atomic conditional `UPDATE`, **OCC (`version`)**, **Pessimistic `FOR UPDATE`**, Redis distributed lease + TTL, Virtual Waiting Room | Ticketmaster, Flash Sales, Airline booking, Auctions, Uber Dispatch |
| **4** | **Handling Large Blobs** | Videos, photos, PDFs, backups (MBs–GBs) | **Presigned S3/GCS URLs** (client uploads *directly* to S3—never proxy GBs through API servers!), multipart/resumable upload, CDN delivery | YouTube, Instagram, Google Drive, Dropbox |
| **5** | **Long-Running Tasks** | Video encoding, crawls, reports, ML jobs (seconds–hours) | `202 Accepted` + **Durable Job Queue (SQS/Kafka)** + stateless worker pool + status polling/SSE + DLQ + Temporal for DAGs | YouTube transcoding, Web Crawler, Export CSV, Code Judge |
| **6** | **Real-Time Updates** | Instant UI updates, chat, live presence, AI tokens | Short/Long Polling, **SSE** (1-way server→client), **WebSockets** (2-way) + Redis Pub/Sub / Kafka fan-out + Connection Gateway | WhatsApp, Slack, Discord, Google Docs, Stock Ticker |
| **7** | **Multi-Step Workflows** | Cross-service steps, payments, order fulfillment | **Saga Pattern** (Choreography or Temporal Orchestration), **Transactional Outbox + CDC**, Idempotency Keys, Compensating Transactions | Stripe Payments, E-Commerce Checkout, Uber Trip Lifecycle |
| **8** | **Proximity / Geospatial** | "Find drivers/restaurants within 5 km" | **Geohash** (check 9 cells!), **QuadTree** (static POIs), **Google S2**, **Uber H3** (hexagons), Redis `GEOADD`/`GEOSEARCH`, PostGIS | Uber/Lyft, Yelp, DoorDash, Tinder |

> **Aha Moment**: Notice how "Design Tinder" is literally *Pattern 8 (Proximity/S2)* + *Pattern 4 (Presigned S3 photos)* + *Pattern 6 (WebSocket chat)*! Learn the 8 patterns deeply and *new* prompts stop being scary.

---

## 🎯 3. What Interviewers Actually Grade (By Level)

| Signal | Junior / Entry | Mid-Level (L4) | Senior (L5) | Staff / Principal (L6+) |
| :--- | :--- | :--- | :--- | :--- |
| **Ownership** | Needs heavy guiding hints | Drives core happy path with light nudges | Drives entire 45 min independently | Sets agenda, asks sharp product/business questions |
| **Architecture** | Knows basic LB + App + DB | Gets right components & basic scaling (cache, replicas, queue) | Clean end-to-end design + spots bottlenecks & single points of failure early | Simplest design that meets scale; argues *what NOT to build* |
| **Trade-Offs** | Lists buzzwords ("use Kafka!") | Explains pros/cons when asked | Proactively compares 2 options + justifies choice using NFRs | Connects technical trade-offs to **cost, org complexity, migration, SLOs, and evolution** |
| **Failure Modes** | Assumes happy path | Mentions retries & replication | Covers idempotency, race conditions, cache stampede, DLQ, hot keys | Covers split-brain, multi-region DR, cascading failures, operational runbooks |
| **Data Modeling** | Vague tables | Sensible schema & SQL vs NoSQL | Proper shard keys, indexes, access-pattern modeling, consistency levels | Storage engine internals (LSM vs B-Tree), compaction, tail latency |

---

## 🧰 4. Default "Go-To" Technology Stack (Don't Waste Time Picking!)

As Hello Interview advises: **pick one well-understood default per category** so you spend interview energy on *architecture and trade-offs*, not trivia comparing five nearly identical tools:

| Need | Default Go-To Choice | Swap To When... |
| :--- | :--- | :--- |
| **General OLTP Database** | **PostgreSQL** | **DynamoDB / Cassandra** if extreme horizontal write scale & simple key access; **CockroachDB/Spanner** for global ACID |
| **Cache / Ephemeral State** | **Redis** | **Memcached** only if pure simple multi-threaded string cache |
| **Large Binary Files** | **Amazon S3 (+ CloudFront CDN)** | — (always S3/GCS!) |
| **Full-Text Search / Filters** | **Elasticsearch / OpenSearch** | **Postgres `pg_trgm` / FTS** for small scale |
| **Job / Work Queue** | **AWS SQS** (or RabbitMQ) | **Kafka** if high throughput, replayability, or multiple independent consumer groups |
| **Event Streaming** | **Apache Kafka** | **AWS Kinesis** if managed AWS-only simplicity |
| **Stream Analytics** | **Apache Flink** | **Spark** if batch/hourly latency is acceptable |
| **Durable Multi-Step Workflows**| **Temporal** (or Step Functions) | Simple SQS state machine for 2-step flows |
| **Container / Compute** | Stateless containers (K8s / ECS) | Serverless (Lambda) for spiky/idle cron tasks |
| **Internal Service RPC** | **gRPC** (Protobuf) | **REST** if simplicity & debuggability beat microsecond speed |

---

## 🚩 5. Red Flags vs. Green Flags

| Red Flags (Instant Down-Level) | Green Flags (Strong Hire Signal) |
| :--- | :--- |
| Jumping straight into drawing boxes without clarifying requirements | Asking crisp, targeted questions that narrow scope in 4 minutes |
| Writing "Kafka" or "NoSQL" with zero explanation of *why* | Explaining *"We use Kafka here instead of SQS because 3 independent consumer groups need replayable ordered events"* |
| Routing video/image uploads directly through API servers | Using **presigned S3 URLs** directly from client to object storage |
| Drawing a single DB or single LB and ignoring SPOFs/hot keys | Proactively pointing out single points of failure, celebrity hot keys, and race conditions |
| Freezing in silence or ignoring interviewer hints | Thinking out loud clearly; treating interviewer hints as collaborative signals and adapting fast |
| Over-engineering Day 1 (multi-region active-active for 10k users!) | Matching complexity strictly to the stated load & NFRs |
