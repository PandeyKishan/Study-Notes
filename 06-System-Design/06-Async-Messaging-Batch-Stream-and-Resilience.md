# Async Messaging, Stream Processing, Resilience & Operations

> **Cluster 06 — Module 06**  
> **Level**: Beginner Decoupling Patterns to Production-Grade Fault Tolerance  
> **Key References**: *Designing Data-Intensive Applications* (Ch. 10, 11 & 12), *Release It!* (Michael Nygard), AWS Builders' Library (Timeouts, Retries & Jitter; Shuffle Sharding), Alex Xu Vol. 1 (Rate Limiter), ByteByteGo, Hello Interview

---

## 🌱 0. The Beginner's Mental Model: Synchronous vs. Asynchronous

- **Synchronous (`REST / gRPC`)** is a **phone call**: you wait on the line doing nothing until the other person answers. If they put you on hold for 30 seconds or hang up, you're stuck.
- **Asynchronous (`Message Queue / Event Stream`)** is **sending a text message or email**: you drop it in their inbox and immediately move on with your life. They read it when they're free—even if their phone was switched off for 2 hours!

---

## 📬 1. Message Queues, Pub/Sub & Event Streaming

### Point-to-Point Queue vs. Event Stream vs. Pub/Sub

| Pattern / Tech | Retention Model | Consumers | Replay History? | Ideal For |
| :--- | :--- | :--- | :--- | :--- |
| **Task / Work Queue** (RabbitMQ, AWS SQS) | Message **deleted after acknowledgment** | Competing workers share the load (1 msg → 1 worker) | No | Background jobs: send email, generate PDF, transcode video, resize image |
| **Pub/Sub Fan-Out** (AWS SNS, Redis Pub/Sub) | Fire-and-forget broadcast (SNS often fans out into SQS queues!) | Every subscriber gets its own copy | No (Redis Pub/Sub drops msgs if offline!) | Broadcast notifications, cache invalidation pings, live UI fan-out |
| **Distributed Event Log** (Apache Kafka, Apache Pulsar, AWS Kinesis) | **Immutable append-only log** retained for days/weeks/forever | Multiple independent consumer groups read at their own offset | **Yes!** Rewind offset to replay/recompute | Event sourcing, analytics pipelines, CDC, high-throughput microservice events, real-time Flink processing |

*(Note: For Kafka internals—partitions, zero-copy `sendfile()`, ISR, KRaft, rebalancing, and Spring Boot patterns—see Cluster [`03-Apache-Kafka`](../03-Apache-Kafka/).)*

### Delivery Guarantees, Idempotency & Failure Handling

- **At-Most-Once**: Fire-and-forget (commit offset before processing). Zero duplicates, **may lose messages**. Good for non-critical telemetry.
- **At-Least-Once** *(Standard production default!)*: Retry until consumer acknowledges (commit offset *after* processing). Zero lost messages, **may produce duplicates** if consumer crashes after processing but before committing ack.
- **Effectively-Once (At-Least-Once + Idempotent Consumer)**: The practical gold standard! Combine at-least-once delivery with **idempotency** (deduplicate by unique `eventId` in a DB/Redis table inside the same write transaction) so processing a message twice causes zero harm.
- **Visibility Timeout (SQS)**: When a worker grabs a message, it becomes invisible to other workers for e.g. 30 seconds. If the worker crashes without deleting it, it automatically reappears for retry!
- **Dead Letter Queue (DLQ)**: A **poison pill** message (corrupt JSON, invalid schema, permanent bug) would otherwise crash workers in an infinite loop forever. After $N$ retries (e.g., 3–5), route it to a DLQ for inspection and alerting while healthy traffic keeps flowing.
- **Backpressure**: When producers overwhelm consumers, buffer safely up to a limit—then slow producers down (`429 Too Many Requests` / bounded queues / reactive demand) rather than letting RAM explode into OOM crashes!

---

## 🌊 2. Batch Processing vs. Stream Processing (DDIA Ch. 10–12)

- **Batch Processing** (MapReduce, **Apache Spark**): Operates on **bounded** datasets already sitting on disk (e.g., "calculate yesterday's revenue across 5 TB of Parquet files"). High throughput, minutes-to-hours latency.
- **Stream Processing** (**Apache Flink**, Kafka Streams): Operates continuously on **unbounded** live event streams as they arrive. Sub-second latency, maintains rolling state across time windows.

### Critical Stream Processing Concepts

- **Event Time vs. Processing Time**: *Event time* is when the action actually happened on the user's phone; *processing time* is when your server received it (mobile users on airplanes send events hours late!). Always aggregate by **Event Time** for accurate analytics.
- **Watermarks**: A moving timestamp declaring "we believe all events older than time $T$ have arrived; close the window and emit results" (with a grace period for late stragglers).
- **Windowing Types**:
  - *Tumbling Window*: Fixed, non-overlapping buckets (`[10:00–10:05)`, `[10:05–10:10)`).
  - *Sliding (Hopping) Window*: Overlapping buckets (e.g., "clicks in the last 5 minutes, updated every 1 minute").
  - *Session Window*: Dynamic gaps grouped per user activity (e.g., closes after 30 min of inactivity).

### Modern Data Architectures: Lambda, Kappa, CQRS & Event Sourcing

- **Lambda Architecture**: Runs *both* a batch layer (accurate, slow) and a speed/stream layer (approximate, fast), merging results at query time. Accurate, **but** forces maintaining duplicate business logic in two codebases!
- **Kappa Architecture**: Eliminates the batch engine—uses **one unified stream pipeline (Kafka + Flink)** where historical recomputation simply replays the retained Kafka log from offset 0!
- **Event Sourcing**: Instead of storing only the *current mutable state* (`balance = $80`), store the **immutable log of events** that led there (`+100`, `-20`). Enables perfect audit trails, debugging, and time-travel queries—often paired with periodic **snapshots** so rebuilding state is fast.
- **CQRS (Command Query Responsibility Segregation)**: Separate the **Write Model** (normalized PostgreSQL optimized for ACID commands) from the **Read Model** (Elasticsearch / Redis / denormalized views updated asynchronously via events). Huge win when reads and writes have wildly different shapes!

---

## 🚦 3. Rate Limiting Algorithms (Alex Xu Vol. 1 Ch. 4)

A **rate limiter** rejects excess requests (`HTTP 429 Too Many Requests` + `Retry-After` header) to protect against DDoS, cascading overload, runaway client bugs, and API billing abuse.

| Algorithm | How It Works | Memory | Burst Handling | Main Trade-Off |
| :--- | :--- | :--- | :--- | :--- |
| **Token Bucket** *(AWS/Stripe standard!)* | Bucket holds up to $B$ tokens, refilling at $R$ tokens/sec. Request consumes 1 token; empty bucket → drop! | Tiny ($O(1)$: 2 numbers/user) | **Smoothly allows controlled bursts** up to $B$ | Tuning both capacity $B$ and refill rate $R$ |
| **Leaking Bucket** (Queue) | Requests enter a fixed-size FIFO queue and leak out at a **constant smooth rate** | Small ($O(Q)$) | Smooths traffic strictly; bursts wait or overflow | Old queued requests can become stale/time out |
| **Fixed Window Counter** | Increment counter per fixed window (`12:00–12:01`). Reject if $> L$. | Tiny ($O(1)$) | **Boundary Spike Bug!** 100 reqs at `12:00:59` + 100 at `12:01:01` = **200 reqs in 2 seconds!** | Simple, flawed at edges |
| **Sliding Window Log** | Stores exact timestamps of every request in a sorted set (`ZSET`); drops old entries, checks cardinality | **High** ($O(L)$ per user!) | **100% accurate** | Expensive RAM for millions of users |
| **Sliding Window Counter** *(Cloudflare favorite!)* | Weighted blend: `prevWindowCount * overlap% + currWindowCount` | Tiny ($O(1)$: 2 counters/user) | Smooths boundary spike accurately (~99.9% precise) | Tiny approximation error (usually negligible) |

### Distributed Rate Limiting Gotchas
- **Race Condition**: Two API servers do `GET count` → both see `99` → both allow and `INCR` to `101`! **Fix**: Execute check-and-increment atomically in **Redis using a single Lua script**.
- **Global Synchronization Latency**: For ultra-low-latency multi-region gateways, batch-sync local in-memory counters with Redis every ~50–100 ms (accepting slight overshoot for 10× lower latency), and prefer **fail-open** (allow traffic) for non-critical user features if Redis goes down—or **fail-closed** for sensitive payment/auth brute-force endpoints.

---

## 🛡️ 4. Resilience, Fault Tolerance & High-Availability Patterns

```mermaid
flowchart TD
    Req["Incoming Request"] --> RL["1. Rate Limiter / Load Shedding\nReject overload early (429 / 503)"]
    RL --> BH["2. Bulkhead\nIsolated thread/conn pools per dep"]
    BH --> CB["3. Circuit Breaker\nFast-fail when downstream is sick"]
    CB --> TO["4. Aggressive Timeout\nNever wait forever!"]
    TO --> RT["5. Bounded Retry + Exp Backoff + Jitter\nHeal transient blips without retry storms"]
    RT --> Down["Downstream Service"]
    CB -.->|Open / Failed| FB["Graceful Degradation / Fallback\nServe stale cache / default response"]

    style Req fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style RL fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style BH fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style CB fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style TO fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style RT fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Down fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style FB fill:#bbf7d0,stroke:#15803d,stroke-width:2px,color:#0f172a
```

- **Timeouts Everywhere**: Without timeouts, one hung dependency freezes every thread in the caller. Set connect timeouts tight (e.g., 1s) and read timeouts slightly above p99 (e.g., 2–3s).
- **Retries with Exponential Backoff + Full Jitter**: Retrying immediately creates a **retry storm** that knocks a recovering service flat! Wait `random(0, min(cap, base * 2^attempt))`. **Only retry idempotent requests** and cap attempts (usually 2–3)—never retry at *every* layer of a 5-service call chain (amplifies $3^5 = 243\times$ load!).
- **Circuit Breaker**: Tracks failure/slow-call ratio (`CLOSED` → `OPEN` fast-fail → `HALF-OPEN` canary probe → `CLOSED`).
- **Bulkhead Pattern** (named after ship compartments): Give each downstream dependency its own bounded thread/connection pool so a slow Recommendations API cannot steal threads from Checkout.
- **Load Shedding**: When CPU/queue depth hits 90%, proactively drop low-priority traffic (analytics, recommendations) with `503` so core checkout stays fast for 100% of remaining users.
- **Graceful Degradation**: Serve cached/popular items or disable personalization instead of showing a blank error screen (Netflix serves a pre-baked generic movie carousel when personalized ML fails!).
- **Cell-Based Architecture & Shuffle Sharding** (AWS): Split a massive fleet into independent blast-radius **cells** (e.g., 10% of customers per cell). With **shuffle sharding**, each tenant gets a unique random combination of workers—even a poison-pill tenant crashing 2 nodes leaves healthy tenants unaffected!

---

## 🔭 5. Observability, Security & Multi-Region Disaster Recovery

### Observability: The 3 Pillars
1. **Metrics** (Prometheus / CloudWatch / Datadog): Numeric aggregates over time.
   - **RED Method** (for services): **R**ate, **E**rrors, **D**uration (p50/p95/p99).
   - **USE Method** (for hardware/infra): **U**tilization, **S**aturation, **E**rrors.
2. **Logs** (Loki / Elasticsearch / Splunk): Structured JSON logs carrying `traceId`, `userId`, `service`, `errorCode`—never log passwords, PII, or full credit card numbers!
3. **Distributed Tracing** (OpenTelemetry / Jaeger / Tempo): Tracks a single request across 20 microservices using a shared `traceId` and per-hop `spanId` to pinpoint exact bottlenecks.

### Security Essentials to Mention in Interviews (Bonus Points!)
- **In Transit**: TLS 1.3 externally, mTLS internally between services.
- **At Rest**: AES-256 encryption on databases/S3; keys managed via KMS with automatic rotation.
- **AuthN / AuthZ**: OAuth 2.0 + OIDC + short-lived JWT access tokens + refresh token rotation; RBAC/ABAC enforced at API Gateway *and* service boundaries.
- **Secrets**: Never hardcode keys in code or env dumps—use Vault / AWS Secrets Manager.
- **Edge Protection**: WAF, DDoS shielding (Cloudflare/AWS Shield), strict input validation, parameterized SQL (zero SQL injection), HMAC webhook verification.

### Multi-Region Disaster Recovery: RPO vs. RTO

- **RPO (Recovery Point Objective)**: Maximum acceptable **data loss** measured in time (e.g., RPO = 5 min means you can afford to lose at most the last 5 min of writes).
- **RTO (Recovery Time Objective)**: Maximum acceptable **downtime** to restore service (e.g., RTO = 10 min).

| DR Strategy | Cost | RPO / RTO | How It Works |
| :--- | :--- | :--- | :--- |
| **Backup & Restore** | Lowest | Hours / Hours | Periodic snapshots shipped to another region in S3. |
| **Pilot Light** | Low | Minutes / Tens of min | Core DB replicates cross-region; compute tier stays off until failover. |
| **Warm Standby** | Medium | Seconds / Minutes | Scaled-down copy of the full stack runs live in Region B, ready to scale up. |
| **Active-Active Multi-Region** | Highest | ~0 / ~Seconds | Both regions serve live traffic simultaneously behind GeoDNS/Anycast! |
