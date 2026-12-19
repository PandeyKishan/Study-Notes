# System Design Foundations: Scaling, Reliability & Back-of-the-Envelope Estimation

> **Cluster 06 — Module 01**  
> **Level**: Complete Beginner to Staff-Level Distributed Systems Intuition  
> **Key References**: *Designing Data-Intensive Applications* (Martin Kleppmann, Ch. 1), *System Design Interview Vol. 1* (Alex Xu, Ch. 1–2), System Design Primer (Donne Martin), Google SRE Book, ByteByteGo, Gaurav Sen, Jordan has no life

---

## 🌱 0. The Beginner's Mental Model: What Is System Design Really?

When beginners hear "System Design," they often picture intimidating whiteboards covered in boxes labeled *Kafka*, *Redis*, *Cassandra*, and *Consistent Hashing*. In reality, system design is simply **the art of answering one practical question**: *"How do we make an application stay fast, correct, and online as it grows from 1 user to 100 million users—without going bankrupt or waking engineers up at 3 AM?"*

Every large-scale system on Earth—YouTube, Uber, WhatsApp, Amazon, Netflix—started as a tiny program running on a single machine. You do not memorize complex architectures up front. Instead, you learn to **spot the next bottleneck**, apply the simplest tool that removes it, and **reason honestly about the trade-off** you just introduced.

### The Real-World Analogy: The Neighborhood Bakery That Went Global

Imagine you open a tiny bakery with **one baker and one oven** (a single server running your web app and database):

1. **10 customers a day**: One baker takes orders, bakes bread, and rings up cash. Life is simple and fast.
2. **100 customers a day**: You hire a faster baker and buy a bigger oven (**Vertical Scaling / Scale Up**). Eventually, there is a physical limit—no single oven fits inside your shop or costs less than a house.
3. **1,000 customers a day**: You hire five more bakers and buy five ovens (**Horizontal Scaling / Scale Out**). Now you need a **host at the door** to send each customer to the shortest line (**Load Balancer**).
4. **Customers keep ordering the exact same croissants**: You keep a warm tray of pre-baked croissants right beside the cash register so bakers don't run to the oven every time (**Caching**).
5. **The recipe book gets huge and slow to search**: You separate the pantry into organized shelves and keep an exact copy of the ledger in a back room in case of fire (**Replication & Indexing**).
6. **You open branches in New York, London, and Tokyo**: You put a bakery closer to each neighborhood so fresh bread arrives in minutes instead of shipping across oceans (**CDN / Multi-Region Deployment**).
7. **Wedding cake orders take 4 hours**: Instead of making the whole line wait while one cake bakes, the cashier writes a ticket, pins it to a rack, and gives the customer a buzzer (**Asynchronous Message Queue**).

That entire story *is* system design. Every fancy distributed systems word you will learn across this cluster maps directly back to one of those seven moves.

---

## 📝 1. Comprehensive Study Notes: From Zero to 10 Million Users

### What Is System Design?

System design is the structured process of defining the architecture, components, interfaces, data models, and operational trade-offs of a software system so that it satisfies both its functional requirements and its non-functional quality goals (scale, reliability, latency, security, and cost).

Unlike algorithm interviews—where there is usually one optimal answer and a clean Big-O complexity—system design is open-ended. Two brilliant engineers might design slightly different architectures for Twitter or Uber, and both can be completely valid as long as each engineer clearly justifies their choices, acknowledges bottlenecks, and explains what breaks under load.

### The Core Pillars: Reliability, Scalability, and Maintainability

In *Designing Data-Intensive Applications*, Martin Kleppmann frames every healthy data-intensive system around three pillars:

- **Reliability**: The system continues to work correctly—performing the expected function at the expected performance level—even when things go wrong (hardware faults, software bugs, and human errors). A *fault* is one component deviating from its spec; a *failure* is the whole system stopping service to the user. Good systems are **fault-tolerant**: they prevent faults from turning into failures.
- **Scalability**: The system's ability to cope with increased load (more users, more requests per second, more stored data, or higher read/write fan-out) gracefully by adding resources, without degrading user experience disproportionately. You always define scalability in terms of **load parameters** first—never just "make it scalable."
- **Maintainability**: The ease with which engineers can keep the system running smoothly (**operability**), help new teammates understand it (**simplicity**), and adapt it safely as requirements evolve (**evolvability**).

### Key Vocabulary Every Beginner Must Lock In

- **Performance vs. Scalability**: A system has a *performance* problem if it is slow for a single user; it has a *scalability* problem if it is fast for a single user, yet becomes slow under heavy load.
- **Latency**: The time required to perform one action or produce one result, measured in units of time (e.g., 45 ms to load a profile page).
- **Response Time vs. Latency**: Response time is what the client actually sees end-to-end (processing time + network delays + queuing delays), whereas latency strictly refers to the time a request waits before being handled (though in interviews people often use latency to mean end-to-end duration).
- **Throughput**: The number of actions or requests a system completes per unit of time (e.g., 12,000 requests/second or 400 MB/s).
- **Vertical Scaling (Scale Up)**: Adding more CPU cores, RAM, or faster NVMe storage to an existing single server. It is simple and requires zero code changes, but hits a hard hardware ceiling, costs grow exponentially near the top, and leaves a single point of failure.
- **Horizontal Scaling (Scale Out)**: Adding more independent machines to a pool and distributing traffic across them. It scales almost infinitely using commodity hardware and removes single points of failure, but introduces distributed coordination complexity (state sharing, load balancing, consistency).
- **Single Point of Failure (SPOF)**: Any component whose failure causes the entire system to become unavailable. Eliminating SPOFs is one of your first reflexes in every architecture diagram.

### The Evolution of an Architecture: 1 User to 10 Million Users

The diagram below traces the classic step-by-step growth path popularized by *System Design Interview* (Alex Xu, Chapter 1). Read it from top to bottom—never jump to the bottom diagram unless your requirements demand it.

```mermaid
flowchart TD
    S1["Stage 1: Single Server\nWeb App + DB + Cache on 1 box\nGood for prototypes & ~100s of users"]
    S2["Stage 2: Separate Web & DB Tiers\nStateless App Server + Dedicated DB\nScale each tier independently"]
    S3["Stage 3: Load Balancer + Multiple Web Servers\nEliminates Web SPOF + Horizontal Scaling\nUsers connect via Public LB IP"]
    S4["Stage 4: DB Replication (Primary + Read Replicas)\nWrites -> Primary | Reads -> Replicas\nAdds Read Throughput & Failover"]
    S5["Stage 5: Cache (Redis) + CDN\nHot data served in <2ms from RAM\nStatic assets served from global edge PoPs"]
    S6["Stage 6: Stateless Web Tier + External Session Store\nSessions in Redis / JWT tokens\nAuto-scaling becomes trivial"]
    S7["Stage 7: Multi-Data-Center + Message Queues\nGeoDNS routes users to closest region\nKafka/SQS decouples slow async jobs"]
    S8["Stage 8: Database Sharding + Monitoring\nSplit massive DBs across shards\nMetrics, logs & tracing catch failures early"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8

    style S1 fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style S2 fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style S3 fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style S4 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style S5 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style S6 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style S7 fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style S8 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
```

### Stateless vs. Stateful Web Tiers

A **stateless** server keeps no user session data in its own RAM or local disk between requests. Whether a user's request 1 lands on Server A and request 2 lands on Server C makes zero difference—shared session state lives externally (in Redis, a database, or inside a signed JWT). A **stateful** server remembers client data locally (such as an active WebSocket TCP connection in a chat app or a sticky HTTP session).

Always push state *out* of the web/API tier whenever possible. Stateless services can be auto-scaled up during traffic spikes and killed safely during deployments.

---

## ⚡ 2. Before vs. After: Single Server vs. Scalable Architecture

| Dimension | Before (Single Server Monolith) | After (Layered Distributed System) | Practical Impact |
| :--- | :--- | :--- | :--- |
| **Traffic Capacity** | Hits CPU/RAM wall at a few hundred/thousand concurrent users. | Horizontal app servers + cache + replicas handle millions of QPS. | Smooth growth without emergency rewrites. |
| **Failure Blast Radius** | One hardware fault or OOM crash takes the entire site offline. | Redundant servers across Availability Zones auto-heal behind load balancers. | 99.99% uptime instead of multi-hour outages. |
| **Global User Speed** | Users in Tokyo wait 250+ ms for assets hosted in Virginia. | CDN PoPs serve images/videos from ~10–25 ms away. | Snappy UX and dramatically lower origin load. |
| **Slow Background Work** | User waits 10s while email, PDF, and analytics run inline. | API returns `202 Accepted` in 15 ms; workers consume from a queue asynchronously. | Resilient spikes and happy users. |
| **Operational Complexity** | Almost zero—SSH in and read one log file. | High—requires observability, CI/CD, consistency reasoning, and cost controls. | Only add distributed complexity when scale justifies it. |

---

## 📊 3. Measuring Latency Correctly: Why Averages Lie

If 99 users experience a 10 ms response and 1 user experiences a 10,000 ms (10 second) response, the **average (mean)** response time is roughly **110 ms**—completely hiding the fact that 1 in 100 requests is catastrophically slow.

In real production systems and interviews, always talk in **percentiles**:

- **p50 (Median)**: Half of all requests are faster than this, half are slower. Shows the *typical* user experience.
- **p95**: 95% of requests finish faster than this; 5% are slower.
- **p99 (Tail Latency)**: 99% of requests finish faster; the slowest 1% exceed this. Often maps directly to your highest-value power users (users with the largest carts, most friends, or longest histories!).
- **p99.9**: 1 in 1,000 requests—critical for high-volume services like Amazon checkout or financial trading engines.

### Tail Latency Amplification (Fan-Out Penalty)

Suppose a single home page load fans out to **10 backend microservices in parallel**, and each service has a great **p99 of 100 ms** (1% chance of being slow). What is the chance that *at least one* of the 10 calls hits the slow tail and delays the entire page?

$$P(\text{user experiences slow call}) = 1 - (0.99)^{10} \approx 9.6\%$$

If a page fans out to **100 microservices**, that jumps to:

$$1 - (0.99)^{100} \approx 63.4\%$$

More than half of your users now experience tail latency! This is why staff engineers care deeply about **hedged requests** (sending a duplicate request to a backup replica if the primary hasn't responded past p95), aggressive timeouts, and bounding fan-out depth.

---

## 🛡️ 4. Availability, Reliability & The "Nines"

**Availability** is the percentage of time a system remains operational and able to serve requests:

$$\text{Availability} = \frac{\text{Uptime}}{\text{Uptime} + \text{Downtime}}$$

Memorize this table—interviewers love seeing you translate "99.99%" into real downtime instantly:

| Availability | Downtime per Year | Downtime per Month | Downtime per Day | Typical Real-World Tier |
| :--- | :--- | :--- | :--- | :--- |
| **99% (Two Nines)** | 3.65 days | 7.31 hours | 14.4 minutes | Internal tools, prototypes |
| **99.9% (Three Nines)** | 8.77 hours | 43.8 minutes | 1.44 minutes | Standard consumer SaaS |
| **99.95%** | 4.38 hours | 21.9 minutes | 43.2 seconds | Enterprise web apps |
| **99.99% (Four Nines)** | 52.6 minutes | 4.38 minutes | 8.64 seconds | E-commerce, payments, major APIs |
| **99.999% (Five Nines)** | 5.26 minutes | 26.3 seconds | 0.86 seconds | Telecom, core cloud infrastructure, banking ledgers |

### Combining Component Availabilities (Series vs. Parallel)

- **In Series** (request requires Component A **AND** Component B to both be up—e.g., Auth Service *and* Database):
  $$A_{\text{total}} = A_1 \times A_2$$
  Two 99.9% services in series give $0.999 \times 0.999 = 99.8\%$ (**worse** than either alone!).
- **In Parallel** (redundant replicas—request succeeds if Component A **OR** Component B is up):
  $$A_{\text{total}} = 1 - (1 - A_1)(1 - A_2)$$
  Two independent 99% servers in parallel give $1 - (0.01 \times 0.01) = 99.99\%$ (**much better**—assuming failures are truly independent, e.g., different Availability Zones and power feeds!).

### SLA, SLO, SLI, and Error Budgets (Google SRE Book)

- **SLI (Service Level Indicator)**: The actual quantitative metric being measured—for example, "percentage of HTTP GET requests returning 200 within 200 ms over the last 5 minutes."
- **SLO (Service Level Objective)**: The internal target value or range for an SLI—for example, "99.9% of requests succeed within 200 ms over a rolling 30-day window."
- **SLA (Service Level Agreement)**: The legally binding contract with customers containing an SLO plus business consequences (such as billing credits or refunds) if the target is missed. Your internal SLO should always be **stricter** than your external SLA.
- **Error Budget**: $100\% - \text{SLO}$. If your 30-day SLO is 99.9%, your error budget is **43.8 minutes** of allowed failure. When budget remains, ship features fast; when budget is exhausted, freeze risky launches and invest in reliability.

---

## 🧮 5. Back-of-the-Envelope Estimation (Made Effortless)

Back-of-the-envelope estimation is quick, approximate math used to determine whether your design fits on one machine or needs 100 shards, how much disk and RAM to budget, and whether bandwidth—not CPU—is your real bottleneck. Interviewers do **not** expect calculator precision; they expect **clean order-of-magnitude sanity checks** rounded aggressively so you don't waste precious minutes.

### A. Powers of Two & Data Sizes (Memorize These)

| Power | Exact Value | Approximate | Unit | Mental Anchor |
| :--- | :--- | :--- | :--- | :--- |
| $2^{10}$ | 1,024 | ~1 thousand ($10^3$) | **1 KB** | A short paragraph of text |
| $2^{20}$ | 1,048,576 | ~1 million ($10^6$) | **1 MB** | A high-res JPEG or 1 min MP3 |
| $2^{30}$ | ~1.07 billion | ~1 billion ($10^9$) | **1 GB** | ~30 min of 1080p compressed video |
| $2^{40}$ | ~1.10 trillion | ~1 trillion ($10^{12}$) | **1 TB** | A consumer laptop SSD |
| $2^{50}$ | ~1.13 quadrillion | ~$10^{15}$ | **1 PB** | ~500 billion pages of text |

### B. Essential Time & Traffic Conversion Shortcuts

- **1 day** = $24 \times 60 \times 60 = 86,400\text{ seconds} \approx \mathbf{10^5\text{ seconds}}$ (the single most useful rounding trick in system design!).
- **1 month** $\approx 2.5 \times 10^6\text{ seconds}$.
- **1 year** $\approx 3.15 \times 10^7\text{ seconds} \approx 30\text{ million seconds}$.
- **1 million requests/day** $\div 10^5 \approx \mathbf{12\text{ QPS}}$ (use **~10–12 QPS** for mental math).
- **100 million requests/day** $\approx \mathbf{1,200\text{ QPS}}$.
- **Peak QPS** rule of thumb: **$2\times$ to $3\times$ average QPS** (up to $10\times$–$50\times$ for flash sales, breaking news, or live sports).
- **Typical character sizes**: 1 ASCII char = **1 byte**; 1 UTF-8 emoji/CJK char = **up to 4 bytes**; UUID = **16 bytes** raw (36 bytes string); Unix timestamp / 64-bit ID = **8 bytes**; typical small image thumbnail = **100–200 KB**; typical photo = **1–3 MB**; 1 minute of 1080p video = **~30–100 MB** depending on bitrate.

### C. Modern Hardware Latency Numbers Every Engineer Should Know

*(Updated from Jeff Dean / Peter Norvig's classic table for modern DDR5 RAM, PCIe NVMe SSDs, and cloud networking.)*

| Operation | Typical Latency | Human-Scale Analogy (if 1 ns = 1 sec) | Engineering Takeaway |
| :--- | :--- | :--- | :--- |
| **L1 cache reference** | ~0.5 – 1 ns | 1 second | Basically free |
| **L2 cache reference** | ~4 – 7 ns | 5 seconds | Still blazingly fast |
| **Mutex lock/unlock** | ~17 – 25 ns | 20 seconds | Contention hurts under high concurrency |
| **Main memory (RAM) reference** | ~70 – 100 ns | ~1.5 minutes | **~100× slower than L1** |
| **Compress 1 KB (Snappy/LZ4)** | ~2 – 3 µs | ~40 minutes | Cheap; saves huge network bandwidth |
| **NVMe SSD 4 KB random read** | ~15 – 20 µs | ~4.5 hours | Huge leap over spinning HDDs! |
| **Read 1 MB sequentially from RAM** | ~0.1 – 0.25 ms | ~2 days | Memory bandwidth is massive |
| **Same-AZ / Data Center RTT** | ~0.2 – 0.5 ms | ~6 days | Microservice hops add up fast |
| **Cross-AZ RTT (same cloud region)** | ~1 – 2 ms | ~20 days | Keep chatty calls inside same AZ when possible |
| **Read 1 MB sequentially from NVMe SSD** | ~1 ms | ~12 days | ~1–7 GB/s sequential streaming |
| **HDD disk seek (spinning disk)** | ~10 ms | ~4 months | **Avoid random seeks on HDDs!** |
| **Cross-Region RTT (e.g., US-East ↔ US-West)** | ~60 – 70 ms | ~2 years | Speed of light in fiber; cache locally |
| **Cross-Continent RTT (US ↔ Europe/Asia)** | ~150 – 250 ms | ~5–8 years | Physics wins—use CDNs & regional cells! |

```mermaid
flowchart LR
    L1["L1 Cache\n~1 ns"] -->|100x slower| RAM["RAM\n~100 ns"]
    RAM -->|200x slower| NVMe["NVMe SSD (4KB)\n~20 us"]
    NVMe -->|25x slower| DC["Same-DC Network\n~0.5 ms"]
    DC -->|20x slower| HDD["HDD Seek\n~10 ms"]
    HDD -->|15x slower| Cross["Cross-Continent RTT\n~150 ms"]

    style L1 fill:#bbf7d0,stroke:#15803d,stroke-width:2px,color:#0f172a
    style RAM fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style NVMe fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style DC fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style HDD fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    style Cross fill:#fecaca,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
```

### D. Practical Single-Server Capacity Benchmarks (Sanity Checks)

When deciding "how many servers do I need?", use these ballpark figures (explicitly stating your assumptions to the interviewer):

| Component | Conservative Ballpark Capacity (Single Modern Node) |
| :--- | :--- |
| **Stateless REST API Server** (light CPU, I/O bound) | ~1,000 – 10,000 QPS (higher with async/virtual threads) |
| **PostgreSQL / MySQL** (well-indexed OLTP) | ~2,000 – 10,000 writes/s; ~10,000 – 50,000 simple PK reads/s |
| **Redis (single shard, RAM)** | ~50,000 – 100,000+ simple ops/s; up to ~64–128 GB usable RAM |
| **Kafka (single broker)** | ~100s MB/s throughput; hundreds of thousands of msgs/s batched |
| **WebSocket Server** (tuned Linux epoll) | ~50,000 – 500,000+ concurrent idle/light connections |
| **Disk Storage (single SSD volume)** | ~1 – 16 TB comfortably (above ~5 TB, start thinking about partitioning/sharding) |

### E. Worked Example: Estimating a Twitter-Scale Microblog

**Assumptions** (always state them out loud!):
- **DAU (Daily Active Users)**: 100 million.
- **Writes**: 20% of users post 1 tweet/day $\rightarrow$ 20 million tweets/day.
- **Reads**: Each user fetches their timeline 10 times/day $\rightarrow$ 1 billion reads/day.
- **Payload**: Text + metadata $\approx$ **500 bytes**; 10% of tweets attach a **1 MB** image.
- **Retention**: **5 years**.

**Step-by-step math**:
1. **Write QPS**: $20\text{M} / 10^5 = \mathbf{200\text{ writes/s}}$ (Peak $3\times \approx \mathbf{600\text{ writes/s}}$).
2. **Read QPS**: $1\text{B} / 10^5 = \mathbf{10,000\text{ reads/s}}$ (Peak $3\times \approx \mathbf{30,000\text{ reads/s}}$). Notice the **50:1 read-to-write ratio** $\rightarrow$ caching and read replicas are huge wins!
3. **Storage (Metadata)**: $20\text{M tweets/day} \times 500\text{ B} = \mathbf{10\text{ GB/day}} \approx 3.65\text{ TB/year} \approx \mathbf{18\text{ TB over 5 years}}$ (comfortably fits on a handful of sharded DB nodes—especially with replicas).
4. **Storage (Media Blobs)**: $2\text{M images/day} \times 1\text{ MB} = \mathbf{2\text{ TB/day}} \approx 730\text{ TB/year} \approx \mathbf{3.65\text{ PB over 5 years}}$ $\rightarrow$ **must** go to Object Storage (S3/GCS), never inside SQL!
5. **Ingress Bandwidth**: $2\text{ TB/day} \div 10^5\text{ s} = \mathbf{20\text{ MB/s}}$ (160 Mbps).
6. **Cache Memory (80/20 Rule)**: If 20% of today's hot tweets cover 80% of reads: $20\% \times 10\text{ GB} = \mathbf{2\text{ GB}}$ for tweet bodies alone (easily fits in a single Redis instance with room to spare!).

> Notice the magic insight from doing that 2-minute calculation: **text fits easily in a small cluster, while media storage is 200× larger!** That single insight immediately tells the interviewer where to spend deep-dive time (CDN, S3 presigned uploads, and read fan-out).

---

## 🎯 6. High-Yield Interview Tips & Common Beginner Mistakes

1. **Don't over-engineer Day 1**: Never draw Kafka, Kubernetes, and 4 databases before asking how many users the system has. If it's 500 writes/day, one PostgreSQL database is the *right* answer.
2. **Don't burn 10 minutes on exact math**: Round `86,400` to `100,000` (`10^5`), state the rounding, and move on to architecture. Always *connect* every number you calculate to a concrete design decision ("Since reads outnumber writes 50:1, we'll add a Redis cache-aside layer").
3. **Always separate read path and write path**: Read-heavy (100:1, e.g., URL shortener, news feed), write-heavy (e.g., IoT telemetry, chat ingestion, GPS updates), and balanced systems demand totally different databases and caching strategies.
4. **Check your units**: The #1 silly mistake in interviews is confusing **Bits (Mbps)** with **Bytes (MB/s)** ($1\text{ Byte} = 8\text{ bits}$), or forgetting to multiply by replicas ($3\times$ storage factor).
