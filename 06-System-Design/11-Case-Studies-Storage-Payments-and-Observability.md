# Case Studies Part 4: Cloud Storage, Payment Systems, Analytics & Job Schedulers

> **Cluster 06 — Module 11**  
> **Systems Covered**: (15) Cloud File Sync (Google Drive / Dropbox) · (16) Payment System & Wallet (Stripe / PayPal) · (17) Ad Click Aggregation / Top-K / Metrics · (18) Distributed Job Scheduler & Task Orchestrator  
> **Key References**: *System Design Interview Vol. 1 & Vol. 2* (Alex Xu & Sahn Lam), Stripe Engineering Blog, Hello Interview, System Design Primer, Dropbox Tech Blog

---

## 15. Design Cloud File Storage & Sync (Google Drive / Dropbox)

> **Core Patterns Tested**: Block-Level Chunking & Delta Sync, Deduplication, Presigned S3 Direct Transfer, Metadata Versioning, Conflict Resolution.

### Architecture

```mermaid
flowchart TD
    Client["Desktop / Mobile Sync Client\n(Local Watcher + Chunker + SHA-256)"] -->|1. Split 100MB file into 4MB blocks\nHash each block| API["Metadata / Block API"]
    API -->|2. Check which block hashes missing| MetaDB[("Metadata DB (Postgres / Sharded)\nFiles, Versions, Blocks, ACLs")]
    API -->|3. Presigned S3 URLs\nfor MISSING blocks only!| Client
    Client -->|4. Upload/Download chunks directly| S3[("Block Storage (S3 + CDN)\nKey = SHA-256 hash")]
    Client -->|5. Commit new file version| API
    API -->|6. Notify other devices| Notif["Notification Service\n(Long Polling / SSE / WS)"]
    Notif -.->|Pull metadata delta| Client2["User's Other Devices"]

    style Client fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style Client2 fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style API fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style MetaDB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style S3 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Notif fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
```

### Deep Dives
1. **Block-Level Delta Sync (Huge Bandwidth Win!)**: Editing 1 word in a 500 MB PowerPoint doesn't re-upload 500 MB! The client splits files into **4 MB blocks**, hashes each with **SHA-256**, and uploads **only the changed blocks**.
2. **Global Content Deduplication**: Store blocks keyed by their SHA-256 hash. If 50,000 students upload the exact same textbook PDF, S3 stores **one physical copy** (saving massive cost—note: check per-user encryption/security trade-offs!). *(Bonus: **Content-Defined Chunking / Rabin Fingerprinting** prevents one inserted byte at the start of a file from shifting every subsequent 4 MB boundary!)*
3. **Offline Conflict Resolution**: Two laptops edit `notes.txt` offline. On sync, the **first commit wins** (version `v4 → v5`); the second laptop detects `baseVersion != currentVersion` and saves a safe **conflicted copy** (`notes (conflicted copy - Laptop2).txt`) so **zero user data is ever silently lost**.
4. **Tiered Cold Storage**: Move rarely accessed old blocks/versions to **S3 Glacier / Infrequent Access** to cut storage bills by 70%+.
5. **Fast Client Notifications**: Long-polling or SSE tells other devices *"metadata cursor moved from 104 → 105"*—lightweight, firewall-friendly, instant!

---

## 16. Design a Payment System & Digital Wallet (Stripe / PayPal)

> **Core Patterns Tested**: Double-Entry Bookkeeping Ledger, Idempotency Keys, PSP Integration, Reconciliation, Transactional Outbox + Saga, Exactly-Once Financial Guarantees.

> **Golden Rule of Financial Systems**: **Never lose money, never double-charge, never use floating-point (`float`/`double`)!** Store money as **64-bit integer minor units (cents/paise)** + ISO currency code (`amount: 1999, currency: "USD"`).

### Architecture

```mermaid
flowchart TD
    Buyer["Buyer Checkout"] -->|POST /v1/payments\nIdempotency-Key: uuid| PaySvc["Payment Service\n(Validates, Dedupes, Orchestrates)"]
    PaySvc --> PayDB[("Payment DB (PostgreSQL)\nPayment Events & Status\nUNIQUE(idempotency_key)")]
    PaySvc --> Ledger[("Double-Entry Ledger DB\n(Immutable Append-Only!)")]
    PaySvc --> Fraud["Risk / Fraud Engine\n(Velocity, Geo, ML rules)"]
    PaySvc -->|Retry w/ Same Idempotency Key| PSP["External PSP (Stripe / Adyen)\nCard Networks / Banks"]
    PSP -->|Signed HMAC Webhook| WH["Webhook Handler"]
    WH --> PaySvc
    PaySvc --> Outbox["Transactional Outbox -> Kafka\n(Order, Email, Analytics)"]
    Recon["Daily Reconciliation Job\nCompares PSP Settlement Files vs Ledger"] -.-> Ledger
    Recon -.-> PSP

    style Buyer fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style PaySvc fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style PayDB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Ledger fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Fraud fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style PSP fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style WH fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Outbox fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Recon fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
```

### The 5 Non-Negotiable Financial Design Pillars
1. **Double-Entry Bookkeeping Ledger (Immutable!)**:
   - **Never** store just a mutable `balance` column updated with `UPDATE accounts SET balance = balance - 50`!
   - Record every movement as a **balanced pair of append-only journal rows** that always sum to **0**:
     - `tx_101 | account: buyer_A   | debit  | -10000 ($100)`
     - `tx_101 | account: seller_B  | credit | +9700  ($97)`
     - `tx_101 | account: platform  | credit | +300   ($3 fee)`
   - Refunds create **new reversing entries**—never `DELETE` or `UPDATE` old rows! Every single cent is 100% auditable forever.
2. **End-to-End Idempotency**:
   - Enforce `UNIQUE(idempotency_key)` in PostgreSQL *and* forward the key to the PSP (Stripe/Adyen) so timeouts, client retries, and duplicate webhooks **never double-charge**.
   - Use **two-state payment execution** (`PENDING` → `SUCCEEDED` / `FAILED` / `UNKNOWN`). On ambiguous network timeout, **never blindly assume failed**—reconcile with PSP query/webhook first!
3. **Reconciliation (Your Ultimate Safety Net)**:
   - Asynchronous bank settlements can still drift due to bugs or chargebacks. Run a nightly/hourly **Reconciliation Job** comparing external PSP settlement CSV/API reports against your internal Ledger. Flag any mismatch immediately to Finance/SRE!
4. **PCI-DSS Scope Minimization**:
   - **Never let raw credit card PAN/CVV numbers touch your backend servers!** Use client-side PSP tokenization (Stripe Elements / Checkout)—your API only handles opaque tokens (`tok_visa_4242`).
5. **Dual-Write Prevention**: Use the **Transactional Outbox + CDC** pattern (Module 05) to atomically commit payment state and emit `PaymentSucceeded` events to Kafka.

---

## 17. Design Ad Click Aggregation / Top-K & Distributed Metrics

> **Core Patterns Tested**: High-Throughput Stream Aggregation (Kafka + Flink), Event Time vs. Processing Time, Watermarks, Count-Min Sketch, Batch Reconciliation, Time-Series DBs.

### Architecture (Lambda / Kappa Pattern)

```mermaid
flowchart LR
    Clicks["1M Ad Clicks/sec\n(or Server Metrics)"] --> Kafka["Apache Kafka\n(Partitioned by ad_id)"]
    Kafka --> Flink["Apache Flink (Stream)\n- Dedup by click_id\n- 1-min Tumbling Window\n- Event-Time Watermarks\n- Checkpoints to S3"]
    Flink --> OLAP[("ClickHouse / Druid / TSDB\n(Real-Time Dashboards)")]
    Kafka --> S3["Raw Immutable Log (S3 Parquet)"]
    S3 --> Spark["Apache Spark (Daily Batch)\nExact Reconciliation\n(Late events & fraud audit)"]
    Spark --> OLAP

    style Clicks fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style Kafka fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Flink fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style OLAP fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style S3 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Spark fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
```

### Key Deep Dives
1. **Deduplication & Ad Fraud**: Users double-click or bots hammer ads. Dedup in Flink using a bounded keyed state store (`click_id` Bloom Filter / Redis TTL window) so advertisers aren't overcharged!
2. **Handling Late Data**: Mobile users lose signal and upload clicks 10 minutes late. Use **Event-Time watermarks** + a **late-event grace period** (emitting updates/corrections rather than silently dropping revenue!).
3. **Top-K Trending Items** (YouTube Trending / Twitter Hashtags): Combine a **Count-Min Sketch** (tiny RAM counting millions of distinct items) + a **Min-Heap of size $K$** to track Top-K per shard in $O(1)$ update time, then merge shard Top-K heaps at query time! *(Note: exact Top-K across huge streams uses sharded exact maps or nightly Spark reconciliation.)*
4. **Metrics Collection — Push vs. Pull** (Monitoring System like Datadog/Prometheus):
   - *Pull (Prometheus)*: Server exposes `/metrics`; scraper polls every 15s. Great for knowing instantly when a target is down, no overload on the metrics collector.
   - *Push (CloudWatch / StatsD / Short-lived jobs)*: Apps push batches/UDP gauges—ideal for ephemeral Lambda/batch jobs and servers behind strict NATs.
   - *Downsampling*: Keep **1-second** resolution for 7 days, **1-minute** for 30 days, **1-hour** for 1+ year to keep Time-Series DB costs tiny!

---

## 18. Design a Distributed Job Scheduler / Delayed Task Queue

> **Core Patterns Tested**: Time-Indexed Scheduling, Worker Leases & Heartbeats, Fencing Tokens, At-Least-Once + Idempotency, Retry/Backoff.

*(Frequently asked at Amazon, Uber, Stripe, and Datadog — e.g., "schedule 100M emails, cron jobs, or reminder notifications accurately!")*

```mermaid
flowchart LR
    API["Job Submission API\n(One-off delay / Cron)"] --> DB[("Job Store (Sharded Postgres / DynamoDB)\nPK: (shard_id, run_at)")]
    Poller["Time-Bucket Pollers\n(1 per active shard, leased via etcd)"] -->|"Fetch due jobs\nnext 60s window"| DB
    Poller --> Q["Execution Queue\n(Kafka / SQS)"]
    Q --> Workers["Stateless Worker Pool\n(Heartbeat + Idempotent Execute)"]
    Workers -->|Update status| DB
    Workers -.->|Permanent Failure| DLQ["Dead Letter Queue"]

    style API fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style DB fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Poller fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style Q fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Workers fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style DLQ fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

- **Avoid Polling the Entire DB**: Partition jobs by **`time_bucket`** (e.g., minute `2026-12-19T12:30`) + **`shard_id`** so pollers do clean, tiny sequential index scans for *only* jobs due right now!
- **Exactly-Once Appearance**: Two pollers might grab the same bucket during a failover → protect with **worker leases + fencing tokens** (Module 05), mark row `QUEUED` atomically (`UPDATE ... WHERE status='SCHEDULED'`), and require **idempotent job handlers** (using `executionId`).
- **Recurring Cron Jobs**: After enqueuing the current run, immediately compute and insert the next `run_at` occurrence!
- **Hot Minute Problem** (everyone schedules cron for `00:00` midnight!): Add small random jitter (0–30s) when allowed by SLAs, and over-provision worker autoscaling ahead of top-of-hour spikes.
