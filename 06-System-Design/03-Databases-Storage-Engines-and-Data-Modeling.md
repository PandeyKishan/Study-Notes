# Databases, Storage Engines & Data Modeling

> **Cluster 06 — Module 03**  
> **Level**: Beginner SQL vs. NoSQL Intuition to DDIA Storage Engine Internals  
> **Key References**: *Designing Data-Intensive Applications* (Ch. 2, 3 & 4), *System Design Interview* (Alex Xu), Jordan has no life (LSM vs B-Tree & Databases), Hello Interview (Key Technologies), Postgres & Cassandra Architecture Docs

---

## 🌱 0. The Beginner's Mental Model: Choosing the Right Filing Cabinet

Storing all data in one kind of database is like storing groceries, wedding photos, tax returns, and frozen pizza inside the exact same cardboard box. You can technically do it at tiny scale, but the moment life gets busy, everything breaks.

- **Relational DB (PostgreSQL / MySQL)**: A **strictly structured Excel workbook** with linked sheets, formulas, and integrity rules—if money moves out of Account A, it *must* land in Account B.
- **Key-Value Store (Redis / DynamoDB)**: A **numbered coat check**—hand over ticket `#49281`, get your coat back in under a millisecond.
- **Wide-Column Store (Cassandra / ScyllaDB)**: A **giant warehouse shelf ordered by timestamp**—built to absorb millions of appends per second across hundreds of trucks.
- **Document Store (MongoDB)**: A **folder of self-contained JSON dossiers**—great when every product or profile has slightly different fields.
- **Search Index (Elasticsearch / OpenSearch)**: The **index at the back of a textbook**—look up the word "distributed" and instantly jump to every page containing it.
- **Object / Blob Storage (S3 / GCS)**: A **massive shipping yard** for raw videos, images, PDFs, and backups—cheap, durable, never meant for random cell edits.

> **The Golden Rule of Data Modeling**: Choose your database based on your **access patterns** (how you read and write data), consistency requirements, and data shape—not hype. **When in doubt in an interview, start with PostgreSQL** and justify why you'd introduce a specialized store.

---

## 📝 1. The Complete Database Landscape: SQL vs. NoSQL & Beyond

### When to Choose Each Storage System

| Database Type | Representative Tech | Data Model | Strengths | Weaknesses | Classic Interview Use Cases |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Relational (SQL)** | PostgreSQL, MySQL, Oracle, CockroachDB / Spanner (NewSQL) | Normalized tables, rows, foreign keys | Strong ACID transactions, complex joins, rich ad-hoc queries, mature tooling | Harder horizontal write scaling (traditional single-leader) | Banking/payments, orders, Ticketmaster bookings, users, metadata |
| **Key-Value** | Redis, Memcached, DynamoDB, etcd | Key → Opaque Value (or Redis structures) | Ultra-low latency, massive horizontal scale, simple O(1) lookups | No complex joins or arbitrary ad-hoc filters | Caching, sessions, rate limiters, shopping carts, leaderboards |
| **Document** | MongoDB, Firestore, Couchbase | Nested JSON/BSON documents | Flexible evolving schemas, natural object mapping, good locality for self-contained records | Multi-document joins expensive; schema drift if undisciplined | Product catalogs, CMS content, user profiles, config docs |
| **Wide-Column** | Apache Cassandra, ScyllaDB, HBase, Bigtable | Partition Key + Clustering Key → sorted sparse columns | Blazing write throughput, linear horizontal scaling, tunable consistency, no SPOF | **Query-first modeling** required; no joins; poor ad-hoc queries; tombstone traps | Chat message history (Discord/Slack), IoT telemetry, time-ordered feeds, activity logs |
| **Search Engine** | Elasticsearch, OpenSearch, Meilisearch | **Inverted Index** (token → posting list of doc IDs) | Full-text search, fuzzy matching, typo tolerance, faceted aggregations, geo filters | Eventually consistent; high RAM/disk overhead; **never use as primary source of truth** | Product search (Amazon), log search (ELK), Yelp filtering |
| **Graph** | Neo4j, Amazon Neptune | Nodes, directed edges, properties | Instant multi-hop traversals (`friends of friends of friends`) | Hard to shard cleanly across nodes ("edge cuts") | Social recommendations, fraud rings, knowledge graphs |
| **Time-Series** | InfluxDB, TimescaleDB, Prometheus, VictoriaMetrics | `(metric, tags, timestamp, value)` | High-ingest compression, downsampling, retention policies, range aggregations | Poor for random relational updates | Server metrics, stock ticks, sensor streams, APM dashboards |
| **Object / Blob** | Amazon S3, GCS, Azure Blob, MinIO | Immutable binary objects in buckets | Virtually infinite scale, 11 nines durability (`99.999999999%`), dirt cheap | High single-object latency (~20–100 ms); immutable (no in-place byte edits) | Videos, photos, PDFs, DB backups, data lake Parquet files |
| **Vector DB** | pgvector, Pinecone, Milvus, Qdrant | High-dimensional embedding vectors | Approximate Nearest Neighbor (ANN) semantic similarity search (HNSW / IVF) | Recall vs. latency trade-off; heavy memory footprint | AI RAG retrieval, semantic search, image/recommendation similarity |

### Normalization vs. Denormalization

- **Normalization** organizes relational data into separate tables linked by foreign keys (eliminating redundancy and update anomalies—updating a user's email happens in *one* row). Great for **write-heavy consistency**.
- **Denormalization** intentionally duplicates selected fields across tables or documents (e.g., copying `authorName` into every `comment` row) to eliminate expensive runtime joins. Great for **read-heavy scale**—at the cost of extra disk space and update complexity when the duplicated field changes.

---

## ⚙️ 2. Storage Engine Internals (DDIA Ch. 3): B-Trees vs. LSM-Trees

This is the single biggest differentiator between someone who only memorizes tool names and someone who truly understands databases (highlighted heavily by *DDIA* and *Jordan has no life*). Every database writes to disk using one of two fundamental engine families:

### A. Log-Structured Merge-Trees (LSM-Trees) & SSTables

Used by **Cassandra, ScyllaDB, RocksDB, LevelDB, Bigtable, HBase, and InfluxDB**.

**How a write works (100% sequential, blazing fast)**:
1. Incoming write is appended sequentially to an on-disk **Write-Ahead Log (WAL)** for crash durability.
2. It is simultaneously inserted into an in-memory balanced sorted structure called the **Memtable** (e.g., Red-Black tree or Skip List).
3. When the Memtable exceeds a threshold (e.g., 64 MB), it is flushed sequentially to disk as an immutable, sorted file called an **SSTable (Sorted String Table)**.
4. Background threads periodically run **Compaction**, merging smaller SSTables together, keeping only the latest value per key, and discarding deleted keys (marked with special **Tombstone** records!).

**How a read works**:
1. Check the in-memory Memtable.
2. Check SSTables from **newest to oldest** using a sparse index (and **Bloom Filters** in RAM to skip SSTables that definitely *don't* contain the key!).

```mermaid
flowchart TD
    Write["Incoming Write (SET k=v)"] --> WAL["1. Append to WAL (Disk)\nCrash Durability"]
    Write --> Mem["2. Insert into Memtable (RAM)\nSorted Skip List / RB-Tree"]
    Mem -->|Full e.g. 64MB| L0["Flush to Level 0 SSTables\n(Immutable Sorted Disk Files)"]
    L0 -->|Background Compaction| L1["Level 1 SSTables (Merged & Deduped)"]
    L1 -->|Background Compaction| L2["Level 2 SSTables (Larger, Non-Overlapping)"]

    Read["Incoming Read (GET k)"] --> Mem
    Read -.-> BF["Check Bloom Filter\n(Skips SSTables missing key!)"]
    BF -.-> L0 & L1 & L2

    style Write fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style Read fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style WAL fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style Mem fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style BF fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style L0 fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style L1 fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style L2 fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
```

- **Compaction Strategies**:
  - *Size-Tiered Compaction (STCS)*: Merges similarly sized SSTables—great for write-heavy workloads, but requires up to 50% extra free disk space temporarily (**high space amplification**).
  - *Leveled Compaction (LCS)*: Organizes SSTables into levels with non-overlapping key ranges—much faster reads and tighter disk usage, at the cost of extra background write I/O.

### B. B-Trees (and B+Trees)

Used by **PostgreSQL, MySQL (InnoDB), Oracle, SQL Server, and SQLite**.

Instead of immutable segments, a B-Tree breaks the database file into **fixed-size pages** (typically 4 KB–16 KB) and **overwrites pages in place**. Every key points down a balanced tree (branching factor of hundreds of keys per page), so even a **256 TB database** needs only **3 to 4 page hops** to find any key!

- **B+Tree Variant** (MySQL InnoDB / Postgres): Stores actual row data (or pointers) *only* in **leaf pages**, and links leaf pages together in a doubly-linked list—making range scans (`WHERE created_at BETWEEN x AND y`) blisteringly fast!
- **Crash Safety**: Before mutating a page in place, B-Trees append the intended change to a **WAL / Redo Log** so a sudden power loss mid-write never leaves half-corrupted pointers.

### C. B-Tree vs. LSM-Tree Head-to-Head Trade-Off Matrix

*(The classic RUM conjecture: Read, Update/Write, and Memory/Space amplification.)*

| Criterion | LSM-Tree (Cassandra, RocksDB) | B-Tree / B+Tree (PostgreSQL, MySQL) |
| :--- | :--- | :--- |
| **Write Throughput** | **Extremely high** (sequential appends only; no random disk seeks) | Good, lower at extreme write scale (random in-place page writes + WAL) |
| **Read Latency** | Slower worst-case (may inspect multiple SSTables; Bloom filters help) | **Predictably fast** (exactly one location per key, $O(\log N)$) |
| **Compression / Disk Space** | **Better** (immutable sorted SSTables compress tightly; less fragmentation) | Lower (page fragmentation & half-empty pages) |
| **Transaction / Lock Support** | Trickier for complex multi-row locks | **Excellent** (each key lives in one exact page—easy row locking!) |
| **Main Operational Danger** | Compaction I/O spikes can stall tail latency; **tombstone buildup** slows reads | Page splits & random I/O amplification under heavy random UUID inserts |

> **Why Sequential UUIDs (UUIDv7 / Snowflake) Matter for B+Trees**: Inserting random **UUIDv4** primary keys into a MySQL InnoDB clustered B+Tree forces random page lookups and constant page splits (killing write throughput and bloating disk!). Using time-ordered IDs (**Snowflake, UUIDv7, ULID**) turns inserts into clean right-edge appends!

---

## 🔍 3. Indexing Deep Dive

An **index** is an auxiliary data structure maintained alongside your table so queries locate rows quickly without scanning the entire dataset (**Full Table Scan**). **Every index speeds up reads and slows down writes** (because writes must update both the table and every index).

- **Clustered Index**: Determines the actual physical storage order of rows on disk (e.g., MySQL InnoDB primary key). A table can have **only one** clustered index.
- **Secondary Index**: A separate lookup structure mapping indexed columns back to the primary key (or physical tuple pointer `ctid` in Postgres).
- **Composite Index & Leftmost Prefix Rule**: An index on `(country, city, age)` accelerates queries filtering on `(country)`, `(country, city)`, or `(country, city, age)`—**not** `(city)` alone or `(age)` alone! Always put equality columns before range columns.
- **Covering Index**: An index that contains *all* columns requested by a query (`SELECT email FROM users WHERE username = 'bob'`), allowing an **Index-Only Scan** without ever touching the main table heap.
- **Inverted Index**: Maps every **word/token** to the sorted list of document IDs containing it (the engine behind Elasticsearch/OpenSearch).
  - `"distributed"` → `[doc_3, doc_19, doc_42]`
  - `"consensus"` → `[doc_19, doc_88]`
  - Query `"distributed AND consensus"` simply intersects the two sorted lists → `[doc_19]`!
- **Partial Index** (Postgres): Indexes only a filtered subset of rows (e.g., `WHERE status = 'PENDING'`)—tiny footprint, instant lookups on hot queues.

---

## 📊 4. OLTP vs. OLAP & Column-Oriented Storage

| Dimension | OLTP (Online Transaction Processing) | OLAP (Online Analytical Processing) |
| :--- | :--- | :--- |
| **Purpose** | Run the live app (checkout, login, chat) | Business intelligence, dashboards, ML analytics |
| **Query Shape** | Fetch/update **a few rows** by key (`SELECT * FROM orders WHERE id=9`) | Aggregate **millions/billions of rows** over **a few columns** (`AVG(amount) GROUP BY region`) |
| **Storage Layout** | **Row-oriented** (all fields of row 1 stored contiguously) | **Column-oriented** (all `amount` values stored contiguously → massive compression via RLE/dictionary encoding!) |
| **Latency Target** | Single-digit milliseconds | Seconds to minutes |
| **Examples** | PostgreSQL, MySQL, DynamoDB | ClickHouse, Snowflake, BigQuery, Redshift, Apache Parquet |

- **Data Warehouse**: Curated, structured, schema-on-write OLAP store for BI dashboards (Snowflake, BigQuery).
- **Data Lake**: Raw, cheap object storage (S3) holding structured + unstructured data (logs, JSON, images), schema-on-read.
- **Data Lakehouse**: Combines cheap object storage with ACID table formats (**Apache Iceberg, Delta Lake**) so analytics engines query S3 safely with snapshots and time travel.

---

## 📦 5. Encoding & Schema Evolution (DDIA Ch. 4)

In distributed systems, rolling deployments mean **old code and new code run simultaneously** while reading/writing messages and database records written weeks ago. You need both:
- **Backward Compatibility**: **Newer** code can read data written by **older** code (usually easy—make new fields optional with defaults).
- **Forward Compatibility**: **Older** code can read data written by **newer** code (trickier—older code must safely ignore unknown new fields instead of crashing).

| Format | Human-Readable? | Size / Speed | Schema Evolution | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **JSON** | Yes | Larger, slower parsing; no distinct int/float/binary | Flexible, but risky (silent typos, number precision bugs for 64-bit IDs!) | Public REST APIs, browser frontends |
| **Protocol Buffers (Protobuf)** | No (binary) | Compact, very fast | Field **tag numbers** (`= 1`, `= 2`) allow safe evolution—**never reuse deleted tag numbers!** | gRPC microservices, internal APIs |
| **Apache Avro** | No (binary) | Most compact (no field tags per record!) | Uses writer schema + reader schema from a **Schema Registry** | Kafka streaming pipelines, Hadoop/Parquet data lakes |
| **Thrift** | No (binary) | Compact, fast | Similar to Protobuf via field IDs | Legacy/Meta/Uber RPC stacks |

---

## 🗺️ 6. Geospatial Indexing (Essential for Uber, Yelp & DoorDash!)

Standard SQL `WHERE lat BETWEEN x1 AND x2 AND lon BETWEEN y1 AND y2` performs poorly at scale because 1D B-Trees cannot index two independent dimensions efficiently. Four core structures solve proximity search:

```mermaid
flowchart LR
    G1["Geohash\nDivides world into base32 strings\ne.g. '9q8yy' (shared prefix = nearby)\nGreat for Redis/SQL prefix queries"]
    G2["QuadTree\nAdaptive tree splitting dense grids\n(NYC split deep, ocean barely split)\nGreat for in-memory static Yelp/Maps"]
    G3["Google S2\nProjects sphere onto cube + Hilbert curve\nAccurate spherical geometry\nUsed by Google Maps & Tinder"]
    G4["Uber H3\nHierarchical hexagonal grid\nAll 6 neighbors equidistant!\nUsed by Uber dynamic pricing & dispatch"]

    style G1 fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style G2 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style G3 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style G4 fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
```

- **Geohash Gotcha (Boundary Edge Case)**: Two points 10 meters apart across a grid boundary can have totally *different* prefixes! **Always query the target cell AND its 8 neighboring cells.**
- **Why Uber Picked Hexagons (H3) Over Squares**: With squares, diagonal neighbors are $\sqrt{2}\times$ farther away than horizontal/vertical neighbors. With hexagons, **every single neighbor center is the exact same distance away**—making radius expansion, smoothing, and surge pricing far cleaner!
- **QuadTree vs. Geohash**: QuadTrees live well in memory and naturally adapt to population density (splitting dense downtown blocks finely while keeping deserts coarse), making them great for **static/slow-changing POIs (Yelp)**. Geohash/H3 excels for **constantly moving drivers (Uber)** because computing a cell ID from `(lat, lon)` is pure $O(1)$ math with zero tree rebalancing locks!
