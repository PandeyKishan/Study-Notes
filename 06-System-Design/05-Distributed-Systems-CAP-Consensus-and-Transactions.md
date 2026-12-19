# Distributed Systems Theory: CAP, Consistency, Consensus & Transactions

> **Cluster 06 — Module 05**  
> **Level**: Clear Beginner Intuition to Staff/DDIA Distributed Systems Mastery  
> **Key References**: *Designing Data-Intensive Applications* (Ch. 7, 8 & 9), Raft Paper (Ongaro & Ousterhout), Jordan has no life (Distributed Systems 2.0), Martin Kleppmann (How to Do Distributed Locking), Jepsen Analyses, Gaurav Sen

---

## 🌱 0. The Beginner's Mental Model: Why Distributed Systems Are Brutally Hard

On a single computer, memory is shared, one CPU clock ticks cleanly, and a crash either kills everything or nothing. **Across a network of 1,000 servers, none of those comforts exist**:
- Networks silently drop, delay, duplicate, or reorder packets.
- Servers freeze for 15 seconds during a garbage collection pause, wake up, and think no time has passed.
- Two servers' wall clocks disagree by milliseconds—or seconds.
- **Partial failure** is normal: Server 7 can talk to Server 3, Server 3 can talk to Server 5, yet Server 7 cannot talk to Server 5!

Every topic in this module exists to let unreliable machines **agree safely on truth**.

---

## 🔒 1. Transactions & Concurrency Control (DDIA Ch. 7)

A **transaction** groups multiple reads and writes into one logical unit of work that satisfies **ACID**:
- **Atomicity**: All-or-nothing—if step 3 fails, steps 1 and 2 are completely rolled back.
- **Consistency**: Application-defined invariants stay valid before and after (e.g., total money across accounts stays balanced). *(Note: this "C" is different from the "C" in CAP!)*
- **Isolation**: Concurrent transactions do not corrupt each other—ideally appearing as if they ran one after another (**serializability**).
- **Durability**: Once committed, data survives crashes and power loss (via WAL / replication).

### The 6 Classic Concurrency Anomalies

| Anomaly | What Goes Wrong | Example |
| :--- | :--- | :--- |
| **Dirty Read** | Tx A reads uncommitted data written by Tx B, which later rolls back. | Reading a half-updated balance that never officially existed. |
| **Dirty Write** | Tx A overwrites uncommitted data from Tx B, scrambling multi-table updates. | Buyer 1 gets the car, Buyer 2 gets the invoice! |
| **Non-Repeatable Read (Read Skew)** | Tx A reads the same row twice and sees different values because Tx B committed in between. | Account transfer sees `$500` in Checking and `$0` in Savings mid-transfer! |
| **Phantom Read** | Tx A runs a range/aggregate query twice; Tx B inserts a brand-new row matching the `WHERE` clause. | Booking check sees 0 meetings, inserts one; another room booking slips in! |
| **Lost Update** | Two transactions read `count = 10`, both compute `10 + 1`, both write `11` (one increment vanishes!). | Concurrent likes, inventory decrements, balance updates. |
| **Write Skew** | Two transactions read overlapping data, check a precondition, and update **different** rows—breaking an invariant together! | Two doctors on call both see `on_call_count == 2`, both mark *themselves* off call → **0 doctors on call!** |

### Isolation Levels Compared

| Isolation Level | Dirty Read | Dirty Write | Read Skew | Lost Update | Write Skew / Phantom | Default In |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Allowed | Prevented | Allowed | Allowed | Allowed | Rarely used |
| **Read Committed** | Prevented | Prevented | Allowed | Allowed | Allowed | **PostgreSQL**, Oracle |
| **Snapshot Isolation / Repeatable Read (MVCC)** | Prevented | Prevented | Prevented | Prevented in PG (check MySQL!) | **Allowed** (Write Skew!) | **MySQL InnoDB** |
| **Serializable** | Prevented | Prevented | Prevented | Prevented | **Prevented** | CockroachDB (explicit in PG) |

- **MVCC (Multi-Version Concurrency Control)**: Databases keep multiple timestamped versions of each row so **readers never block writers, and writers never block readers**—every transaction reads from a consistent point-in-time snapshot!

### Locking Strategies for Contention (Ticketmaster / Inventory / Payments)

1. **Pessimistic Concurrency Control (`SELECT ... FOR UPDATE`)**: Locks the target row up front until commit. Guarantees no wasted retries under **very high contention** (e.g., 1,000 people fighting for 1 concert seat), **but** holds DB connections and risks deadlocks if locks are acquired in inconsistent order.
2. **Optimistic Concurrency Control (OCC)**: Reads without locking, keeping a `version` column:
   ```sql
   UPDATE seats SET status = 'BOOKED', version = version + 1
   WHERE id = 42 AND status = 'AVAILABLE' AND version = 7;
   ```
   Check `rows_affected == 1`; if `0`, someone else won—retry or return `409 Conflict`. Zero lock overhead under **low-to-medium contention**!
3. **Atomic Conditional Update**: `UPDATE inventory SET qty = qty - 1 WHERE sku = 'X' AND qty > 0;` — super fast single-statement safety without a separate read-then-write race!
4. **Serializable Snapshot Isolation (SSI)**: Modern optimistic serializability (PostgreSQL) that tracks read/write dependency conflicts and aborts only conflicting transactions—getting serializable safety near Snapshot Isolation speed.

### Distributed Locks & Fencing Tokens (Critical Senior Topic!)

Sometimes you need mutual exclusion *across* servers (e.g., only one cron leader charges renewals):
- **Simple Redis Lease**: `SET lock:job1 <unique_token> NX PX 30000` (acquire only if missing, auto-expire in 30s so a crashed worker doesn't hold the lock forever). Release safely via a **Lua script** verifying `<unique_token>` matches before `DEL`!
- **Why Leases Alone Can Still Fail (Martin Kleppmann's GC Pause Scenario)**:
  1. Worker 1 acquires lock (30s TTL).
  2. Worker 1 hits a **35-second GC pause**! Its lock expires.
  3. Worker 2 acquires the lock and writes valid new data to storage.
  4. Worker 1 wakes up, **still thinking it holds the lock**, and blindly overwrites Worker 2's data!
- **The Fix — Fencing Tokens**: The lock service (ZooKeeper, etcd, or DB sequence) returns a **strictly increasing token number** (`33`, then `34`). The storage server tracks the highest token seen so far and **rejects any stale write carrying token `33` after seeing `34`**!

```mermaid
sequenceDiagram
    autonumber
    participant W1 as Worker 1
    participant Lock as Lock Service (etcd / ZK)
    participant W2 as Worker 2
    participant Store as Storage Server (Checks Token)

    W1->>Lock: Acquire lock
    Lock-->>W1: OK (Fencing Token = 33, Lease 30s)
    Note over W1: STOP-THE-WORLD GC PAUSE (35s)! Lease expires!
    W2->>Lock: Acquire lock
    Lock-->>W2: OK (Fencing Token = 34, Lease 30s)
    W2->>Store: Write(data="B", token=34)
    Store-->>W2: Accepted (highest token = 34)
    Note over W1: Wakes up thinking it owns lock!
    W1->>Store: Write(data="A", token=33)
    Store-->>W1: REJECTED (33 < 34)! Data stays safe!
```

*(Side note: Martin Kleppmann also critiqued Redis **Redlock** for relying on wall-clock assumptions without fencing tokens—for strict correctness locks, prefer **ZooKeeper / etcd** or PostgreSQL advisory locks with fencing!)*

---

## 🕰️ 2. The Trouble with Distributed Systems (DDIA Ch. 8)

1. **Unreliable Networks**: When a request times out, you **cannot tell** whether (a) the request was dropped before arriving, (b) the server died mid-execution, or (c) the server succeeded and only the response was dropped! This ambiguity is why **idempotency keys** are mandatory.
2. **Unreliable Clocks**:
   - **Time-of-day (Wall) Clocks**: Synced via NTP—can **jump backward** during NTP adjustments or leap seconds! **Never use wall clocks to measure elapsed durations or blindly order distributed writes (`LWW`).**
   - **Monotonic Clocks**: Guaranteed to move only forward—use for timeouts, latency measurement, and leases within a single machine.
   - **Logical Clocks (No Wall Time Needed!)**:
     - *Lamport Timestamps*: Simple integer counter capturing happens-before causality ($A \to B \implies L(A) < L(B)$), but can't detect *concurrent* events alone.
     - *Vector Clocks*: Array of counters (one per node) that precisely distinguishes causal ordering vs. true concurrent conflicts (classic Amazon Dynamo shopping cart!).
     - *Hybrid Logical Clocks (HLC)*: Combines physical clock + logical counter (used by CockroachDB, MongoDB, YugabyteDB).
     - *Google TrueTime* (Spanner): GPS + atomic clocks inside every datacenter give tight bounded uncertainty intervals (`[earliest, latest]`)—letting Spanner wait out the tiny uncertainty window (commit-wait, ~5 ms) for global linearizability!
3. **Fault Models**:
   - *Crash-stop / Crash-recovery*: Nodes fail honestly by stopping (standard assumption in backend/cloud systems—Kafka, Postgres, Raft).
   - *Byzantine Faults*: Nodes actively lie or send malicious conflicting messages (blockchains, aerospace, untrusted multi-party networks).

---

## ⚖️ 3. CAP Theorem, PACELC & Consistency Models

### The CAP Theorem

When a **Network Partition (P)** occurs in a distributed data store (servers cannot talk to each other), you must choose between:
- **C — Consistency (Linearizability)**: Every read receives the **most recent committed write** or returns an error (acts like a single up-to-date copy of the data).
- **A — Availability**: Every request received by a non-failing node returns a **non-error response** (even if it might be stale!).
- **P — Partition Tolerance**: The system continues operating even when messages between nodes are dropped or delayed.

> **Crucial Truth**: In any real network across racks or regions, **partitions WILL happen**, so you can **never** sacrifice P. The real choice is **CP** vs. **AP** *during a partition*:
> - **CP Systems** (choose consistency, reject writes/reads on minority side): ZooKeeper, etcd, HBase, CockroachDB, Spanner, banking ledgers, Ticketmaster seat locks.
> - **AP Systems** (stay available, allow divergence and reconcile later): Apache Cassandra, DynamoDB (default eventual mode), CouchDB, DNS, shopping carts.

### PACELC Theorem (More Realistic Than CAP!)

CAP only describes what happens *during rare partitions*. **PACELC** adds what happens the other 99.9% of the time (**Else**):
- **If P** (Partition): choose **A** (Availability) or **C** (Consistency).
- **E**lse (normal healthy operation): choose **L** (low Latency) or **C** (Consistency).

| System | Classification | Meaning in Plain English |
| :--- | :--- | :--- |
| **DynamoDB (default) / Cassandra** | **PA/EL** | Always prioritizes availability & fast latency over strong consistency |
| **ZooKeeper / etcd / HBase / Spanner** | **PC/EC** | Always prioritizes strong consistency, paying latency & partition pauses |
| **DynamoDB (strongly consistent reads)** | **PC/EC** (tunable!) | Opt-in strong consistency per read |
| **MongoDB (default)** | **PA/EC** | Primary reads keep consistency normally, relaxes under certain failover configs |

### The Consistency Spectrum (Strongest → Weakest)

```mermaid
flowchart LR
    Lin["Linearizability\n(Strongest / Atomic)\nGlobal real-time single-copy illusion\ne.g. etcd, Spanner, Bank Balance"]
    Seq["Sequential\nAll nodes see same order,\nnot bound to real wall clock"]
    Cau["Causal Consistency\nCausally linked events ordered\n(Question before Answer)"]
    Ev["Eventual Consistency\n(Weakest)\nConverges when writes stop\ne.g. DNS, View Counts, Likes"]

    Lin --> Seq --> Cau --> Ev

    style Lin fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style Seq fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Cau fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Ev fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
```

---

## 🤝 4. Consensus Algorithms: Raft, Paxos & Coordination (DDIA Ch. 9)

**Consensus** is the problem of getting multiple independent machines to **agree on a single value or ordered log of values** reliably even if some machines crash or messages are lost. It powers leader election, distributed locks, metadata stores (**etcd** inside Kubernetes, **KRaft** inside Kafka, **CockroachDB**, **TiKV**), and failover.

### Raft Consensus (Understandable Breakdown)

Every node in a Raft cluster (usually **3 or 5 nodes** so a majority quorum $Q = \lfloor N/2 \rfloor + 1$ tolerates $F = \lfloor (N-1)/2 \rfloor$ failures—i.e., **3 nodes survive 1 crash; 5 nodes survive 2 crashes!**) is in one of three states: **Follower**, **Candidate**, or **Leader**. Time is divided into monotonically increasing **Terms** (acting as logical epochs).

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate : Election timeout expires (no leader heartbeat)
    Candidate --> Leader : Receives majority (quorum) of votes
    Candidate --> Follower : Sees higher Term or loses election
    Leader --> Follower : Discovers node with higher Term
```

1. **Leader Election**: All nodes start as Followers with randomized election timeouts (e.g., 150–300 ms to avoid infinite split votes!). If a Follower hears no heartbeat from a Leader, it increments its Term, becomes a **Candidate**, votes for itself, and requests votes from peers. First to get a majority wins and sends regular heartbeats to assert authority.
2. **Log Replication**: Every write goes to the **Leader**. The Leader appends the command to its log and sends `AppendEntries` RPCs to all Followers. Once a **majority quorum** writes it to disk, the Leader marks it **committed**, applies it to its state machine, and replies `OK` to the client. (It notifies Followers to commit on the next heartbeat.)
3. **Why Odd Numbers (3, 5, 7)?** Going from 3 → 4 nodes increases the quorum from 2 → 3, still tolerating **only 1 failure**—zero extra fault tolerance, yet *more* write overhead!

- **Paxos**: Earlier foundational consensus protocol invented by Leslie Lamport—mathematically equivalent in safety to Raft, famously harder to implement cleanly (Multi-Paxos is widely used inside Google Chubby/Spanner).
- **Coordination Services (ZooKeeper, etcd, Consul)**: Small, CP, strongly consistent clusters storing *tiny critical metadata* (configuration, service discovery, cluster membership, leader election leases)—**never** store large business payloads in etcd or ZooKeeper!

---

## 🔄 5. Distributed Transactions: 2PC, Saga & Outbox Pattern

When an action spans **two separate microservices or databases** (e.g., `Order DB` + `Payment Service` + `Inventory DB`), a local `@Transactional` rollback cannot undo a remote commit!

| Pattern | How It Works | Consistency | Availability / Coupling | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Two-Phase Commit (2PC)** | Coordinator sends **Prepare** (all lock rows & vote YES/NO). If all YES, sends **Commit**; else **Abort**. | Strong (atomic) | **Blocking!** If coordinator crashes after Prepare, participants hold locks indefinitely; poor latency across services | Single-vendor sharded DBs (Spanner/CockroachDB internals), **avoid across microservices!** |
| **Saga Pattern** | Sequence of **local transactions** linked by events/orchestrator. If step 3 fails, run **compensating transactions** (`RefundPayment`, `ReleaseStock`) to undo steps 1–2! | Eventual consistency (no isolation—need semantic locks like `PENDING`!) | **Non-blocking, high availability**, scales across microservices | E-commerce checkout, travel booking (flight + hotel + car) |
| **Transactional Outbox + CDC** | Write business record AND an `outbox` event row inside the **exact same local DB transaction**. A relay (or **Debezium CDC**) publishes outbox rows to Kafka and marks them sent! | Atomic DB+Event (**no dual-write bug!**) | Decoupled, ultra-reliable | Reliable microservice event publishing (Order → Kafka) |
| **TCC (Try-Confirm-Cancel)** | Phase 1 reserves resources (`TRY`); Phase 2 confirms (`CONFIRM`) or releases (`CANCEL`). | Strong business-level isolation | High performance, requires 3 APIs per service | High-value financial holds, airline seat reservations |

### Saga: Choreography vs. Orchestration

- **Choreography** (Event-driven): Services react to each other's Kafka events directly (`OrderCreated` → Payment charges → `PaymentCompleted` → Inventory reserves). Great for **2–4 simple steps**; becomes hard to trace/debug ("pinball spaghetti") at 10+ steps.
- **Orchestration** (Central workflow engine like **Temporal / AWS Step Functions**): A central orchestrator tells each service what to do next and triggers compensations on failure. Much easier to monitor, retry, add timeouts, and reason about for **complex business workflows**.

### Eliminating the Dual-Write Bug (Transactional Outbox)

```mermaid
flowchart LR
    Svc["Order Service"] -->|Single ACID TX| DB["PostgreSQL\n1. INSERT INTO orders\n2. INSERT INTO outbox_events"]
    DB -->|"WAL / CDC - Debezium\nor Polling Relay"| Kafka["Apache Kafka\nTopic: orders.v1"]
    Kafka -->|At-Least-Once\nIdempotent Consumer| Downstream["Payment / Notification\nServices"]

    style Svc fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style DB fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Kafka fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Downstream fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
```

> **Why never write to Postgres AND call `kafka.send()` directly?** If Postgres commits and the pod crashes before `kafka.send()` finishes, the event is **lost forever**. If `kafka.send()` succeeds and Postgres rolls back, downstream services process a **ghost order**. The Outbox Pattern eliminates this bug completely!

---

## 🧰 6. Essential Probabilistic & Distributed Data Structures

Senior interviewers love when you drop the *exact* right data structure to save 95% of RAM:

| Data Structure | Problem Solved | Key Property / Guarantee | Real-World Use Case |
| :--- | :--- | :--- | :--- |
| **Bloom Filter** | "Is element X definitely NOT in this huge set?" | Tiny bit array + $k$ hash functions. **Zero false negatives**, small tunable false positive rate (cannot delete without Counting Bloom Filter). | Skip missing SSTables in Cassandra/RocksDB, block malicious cache penetration, crawler URL dedup, Chrome Safe Browsing. |
| **HyperLogLog (HLL)** | "How many **unique** users visited today?" | Counts **billions of distinct items** in **~12 KB of RAM** with ~0.81% error! (Redis `PFADD` / `PFCOUNT`) | Unique daily visitors, unique video viewers, unique search queries. |
| **Count-Min Sketch** | "What are the frequency counts / Top-K heavy hitters in a massive stream?" | Tiny 2D counter array; never undercounts (small possible overcount). | Trending hashtags, ad click heavy hitters, DDoS IP detection. |
| **Merkle Tree** | "Which tiny chunk differs between two 10 TB replicas?" | Binary hash tree of data blocks; compare root hashes → recurse only into mismatched branches in $O(\log N)$ bandwidth! | Cassandra/Dynamo anti-entropy sync, Git commits, BitTorrent, blockchains. |
| **Trie (Prefix Tree)** | "Give top suggestions starting with `'sys'`" | Shared prefix paths; $O(L)$ lookup where $L$ = query length. | Search autocomplete / typeahead. |
| **Skip List** | Fast sorted in-memory structure with simpler concurrency than RB-Trees | $O(\log N)$ insert/search/range scan via probabilistic express lanes. | **Redis Sorted Sets (`ZSET`)**, RocksDB/LevelDB Memtables. |
