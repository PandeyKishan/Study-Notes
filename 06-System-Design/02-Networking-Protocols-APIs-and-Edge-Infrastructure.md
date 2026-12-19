# Networking, Protocols, API Design & Edge Infrastructure

> **Cluster 06 — Module 02**  
> **Level**: Beginner Foundations to Production Architecture Deep Dive  
> **Key References**: System Design Primer, Hello Interview (Networking & API Design), ByteByteGo, Cloudflare Learning Center, RFC 9110/9114 (HTTP & HTTP/3), gRPC Docs

---

## 🌱 0. The Beginner's Mental Model: What Happens When You Type a URL?

Before your backend code executes a single line, a user's request travels across physical fiber-optic cables, domain registries, global edge caches, firewalls, and traffic routers. Understanding this pipeline prevents you from treating "the network" as a magical wire.

### The Real-World Analogy: Calling a Global Corporation's Headquarters

Imagine trying to reach a specialist at a huge international company:
- **DNS** is your phone's **Contacts / Phone Book**—it translates a human name (`api.amazon.com`) into a dialable number (`52.94.236.248`).
- **CDN (Content Delivery Network)** is the **local branch office down the street** holding flyers, catalogs, and pre-printed brochures so you don't fly across the planet just to pick up a static menu.
- **Load Balancer** is the **lobby receptionist** who checks which specialists are free and healthy, then directs you to an open desk.
- **Reverse Proxy / API Gateway** is the **security concierge** who checks your ID badge (auth), limits how many times you can knock per minute (rate limiting), translates outside calls into internal extensions, and handles SSL encryption.

```mermaid
flowchart LR
    User["User Browser\n(Client)"] -->|1. Lookup IP| DNS["DNS\n(Phone Book)"]
    User -->|2. Static Files| CDN["CDN Edge PoP\n(Local Branch)"]
    User -->|3. API Request| LB["Load Balancer\n(L4 / L7 Receptionist)"]
    LB --> GW["API Gateway / Reverse Proxy\n(TLS, Auth, Rate Limit)"]
    GW --> App1["App Server 1"]
    GW --> App2["App Server 2"]
    GW --> App3["App Server 3"]
    CDN -.->|Cache Miss| Origin["Origin / S3 Bucket"]

    style User fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
    style DNS fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style CDN fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style LB fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style GW fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style App1 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style App2 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style App3 fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style Origin fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
```

---

## 📝 1. Transport & Web Protocols: TCP, UDP, QUIC & HTTP

### The Layers You Actually Talk About in System Design

While the OSI model has 7 layers, system design interviews almost exclusively care about two:
- **Layer 4 (Transport Layer)**: Sees IP addresses and TCP/UDP ports (`10.0.0.5:443`). It forwards raw packets quickly without reading HTTP headers or URL paths.
- **Layer 7 (Application Layer)**: Understands full HTTP/gRPC semantics—URL paths (`/api/orders`), headers (`Authorization`), cookies, and HTTP methods (`GET`, `POST`).

### TCP vs. UDP vs. QUIC (HTTP/3)

- **TCP (Transmission Control Protocol)** is a connection-oriented, reliable transport protocol that guarantees ordered, lossless byte delivery using a 3-way handshake, sequence numbers, acknowledgments, and congestion control. Used for REST APIs, database connections, email, and file transfers where dropping a single byte corrupts the message.
- **UDP (User Datagram Protocol)** is a lightweight, connectionless protocol that sends datagrams as fast as possible with no delivery guarantee, ordering, or handshake overhead. Used when **low latency matters more than perfection**—live video calls, voice chat, online multiplayer games, and DNS lookups.
- **QUIC (HTTP/3)** is a modern encrypted transport protocol built on top of UDP that combines TCP-like reliability with **0-RTT/1-RTT fast handshakes**, built-in TLS 1.3, connection migration (switch from Wi-Fi to 5G without dropping your connection!), and **no TCP head-of-line blocking** across multiplexed streams.

| Feature | TCP (HTTP/1.1 & HTTP/2) | UDP | QUIC (HTTP/3) |
| :--- | :--- | :--- | :--- |
| **Reliability & Ordering** | Guaranteed ordered delivery | Best-effort (packets may drop/reorder) | Guaranteed per independent stream |
| **Handshake Overhead** | 1 RTT TCP + 1–2 RTT TLS | 0 RTT (connectionless) | 1 RTT (0 RTT on repeat visit) |
| **Head-of-Line (HoL) Blocking** | Yes (1 lost packet stalls all HTTP/2 streams on same TCP socket!) | No | Eliminated per stream |
| **Connection Migration** | Breaks when client IP changes | N/A | Seamless via Connection ID |
| **Best Use Cases** | Web APIs, DB traffic, chat, payments | VoIP, live gaming, DNS, WebRTC media | Modern mobile/web edge traffic, flaky networks |

### TLS 1.3 & mTLS

- **TLS (Transport Layer Security)** encrypts data in transit between client and server and verifies server identity via digital certificates. TLS 1.3 cut the handshake to **1 round trip** (down from 2 in TLS 1.2) and removed weak legacy ciphers.
- **mTLS (Mutual TLS)** requires *both* the client and the server to present and verify certificates—commonly used for zero-trust service-to-service communication inside Kubernetes/service meshes and high-security banking APIs.

---

## 🌍 2. DNS & Content Delivery Networks (CDNs)

### Domain Name System (DNS)

The **Domain Name System (DNS)** is the hierarchical, globally distributed directory service that translates human-readable domain names (like `api.github.com`) into IP addresses (like `140.82.121.6`) through cached recursive lookups across root, TLD (`.com`), and authoritative name servers.

- **Key Record Types**:
  - `A` / `AAAA`: Maps a domain to an IPv4 / IPv6 address.
  - `CNAME`: Alias pointing one domain name to another domain name.
  - `NS`: Delegates a zone to authoritative name servers.
  - `MX`: Mail server routing.
- **TTL (Time To Live)**: Tells resolvers how long to cache an answer. Long TTLs (hours) mean faster lookups and lower DNS load; short TTLs (30–60s) allow faster failover or blue-green cutovers, at the cost of extra DNS traffic.
- **DNS Traffic Routing Policies**: Round-robin (simple distribution, no health awareness), **Weighted** (canary releases), **Latency-based**, and **GeoDNS** (route European users to Frankfurt and Asian users to Singapore).
- **Anycast Routing**: Multiple geographically dispersed servers advertise the **exact same IP address** via BGP; Internet routers automatically send every user's packets to the topologically nearest PoP (used heavily by Cloudflare, Google DNS `8.8.8.8`, and AWS Global Accelerator).

> **Important Interview Caveat**: DNS caching respects TTLs—and some clients/ISPs ignore short TTLs! So DNS alone is **not** instant failover. Pair DNS with Anycast or health-checked load balancers.

### Content Delivery Networks (CDNs)

A **Content Delivery Network (CDN)** is a globally distributed network of edge proxy servers (**Points of Presence / PoPs**) that caches and delivers content from locations physically close to end users, cutting cross-continent latency and shielding origin servers from traffic spikes.

| CDN Strategy | How It Works | Pros | Cons | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Pull CDN** | Edge fetches content from origin on the **first cache miss**, caches it until TTL expires (Cloudflare, CloudFront default). | Minimal maintenance; stores only content users actually request; easy setup. | First visitor in each PoP pays a cold cache miss penalty; can cause thundering herd if TTL expires simultaneously. | Consumer web apps, social media images, general SaaS |
| **Push CDN** | You proactively upload assets to CDN edge nodes right when content is created or updated. | Zero cold-start cache miss; complete control over what's cached and when. | Higher storage cost (may store rarely viewed files); extra upload pipeline complexity. | Small-to-medium sites with predictable hot assets, blockbuster game patches/releases |

- **Cache Invalidation on CDNs**: The cleanest strategy is **versioned/content-hashed filenames** (`app.a8f39c.js` + `Cache-Control: public, max-age=31536000, immutable`). Active URL purging works too, though global propagation takes seconds to minutes.
- **Dynamic Site Acceleration (DSA)**: Even non-cacheable API calls benefit from CDNs via persistent warm TLS connections, optimized backbone routing, and TCP tuning between the edge PoP and origin.

---

## ⚖️ 3. Proxies, Load Balancers & API Gateways

These three terms overlap slightly in real tools (e.g., NGINX or Envoy can act as all three!), so know the **conceptual distinction**:

- **Forward Proxy**: Sits in front of **clients** to forward outbound requests on their behalf (anonymity, corporate firewalls, outbound filtering, caching). The server sees the proxy's IP, not the user's.
- **Reverse Proxy**: Sits in front of **backend servers** to receive inbound requests, hiding internal topology while handling TLS termination, compression, caching, and request routing. The client doesn't know which backend server responded.
- **Load Balancer (LB)**: A specialized reverse proxy focused on distributing traffic evenly across multiple healthy backend instances, performing continuous **health checks**, and automatically routing around failed servers.
- **API Gateway**: An application-layer entry point (Kong, AWS API Gateway, Envoy Gateway, Spring Cloud Gateway) tailored for microservices—adding authentication/JWT validation, per-user rate limiting, request transformation, protocol translation (REST → gRPC), aggregation, circuit breaking, and billing/analytics.

### L4 vs. L7 Load Balancing

| Dimension | Layer 4 (Transport) Load Balancer | Layer 7 (Application) Load Balancer |
| :--- | :--- | :--- |
| **Inspects** | IP address & TCP/UDP port only | Full HTTP/gRPC headers, URL path, cookies, method |
| **Speed / Overhead** | Ultra-fast, minimal CPU (packet forwarding / DSR) | Slightly higher CPU/RAM (terminates TCP + parses HTTP) |
| **Routing Power** | Simple pool routing only | Smart routing (`/api/videos` → Video tier, `/api/auth` → Auth tier) |
| **TLS Termination** | Pass-through (keeps end-to-end encryption) | Typically terminates TLS once at the edge |
| **Examples** | AWS NLB, IPVS/LVS, HAProxy TCP mode | AWS ALB, NGINX, Envoy, HAProxy HTTP mode |

*Pro Architecture Pattern*: Big tech stacks often put an **L4 Anycast/ECMP load balancer** at the front edge for massive packet throughput, forwarding to a fleet of **L7 load balancers / Envoy proxies** that do smart routing and TLS termination!

### Load Balancing Algorithms

| Algorithm | How It Chooses a Server | Best When | Watch Out For |
| :--- | :--- | :--- | :--- |
| **Round Robin** | Cycles sequentially: S1 → S2 → S3 → S1 | Servers have identical specs and similar request cost | Overloads a server stuck with slow requests |
| **Weighted Round Robin** | Sends proportionally more traffic to stronger servers | Heterogeneous hardware (mix of large/small instances) | Doesn't react to sudden per-node latency spikes |
| **Least Connections** | Picks the server with fewest active connections | Long-lived or variable-duration requests (WebSockets, uploads) | Needs accurate state tracking across LBs |
| **Least Response Time** | Combines active connections + recent latency | Latency-sensitive APIs | Health probe noise can skew routing |
| **IP Hash / Sticky Sessions** | Hashes client IP to pin a user to one server | Legacy stateful apps | Breaks behind corporate NATs; uneven load & fails if node dies |
| **Consistent Hashing** | Maps both servers and keys onto a virtual hash ring | Stateful caches/shards where minimizing re-mapping matters | Slightly more complex setup (use virtual nodes) |

### High Availability for the Load Balancer Itself

Never draw a single load balancer without knowing how *it* stays alive:
- **Active-Passive Failover**: Primary LB handles all traffic while a standby sends heartbeats; if primary dies, the standby claims the **Virtual IP (VIP)** (e.g., via Keepalived / VRRP).
- **Active-Active (ECMP / Multi-LB DNS)**: Multiple LB nodes all handle live traffic simultaneously behind GeoDNS/Anycast or Equal-Cost Multi-Path routing. If one LB fails, traffic instantly shifts to survivors with zero wasted hardware.

---

## 🔌 4. API Design: REST vs. GraphQL vs. gRPC & Production Patterns

| Criterion | REST (HTTP + JSON) | GraphQL (HTTP + Typed Query) | gRPC (HTTP/2 + Protobuf) |
| :--- | :--- | :--- | :--- |
| **Contract Style** | Resource URLs + HTTP verbs (`GET /users/42`) | Single endpoint `/graphql`, client chooses exact fields | Strict `.proto` IDL + generated client/server stubs |
| **Payload Format** | Human-readable JSON | JSON response matching query shape | Compact binary Protobuf (~3–10× smaller & faster) |
| **Browser Support** | Native everywhere + great HTTP caching | Works easily over HTTP POST | Limited natively (needs gRPC-Web proxy) |
| **Streaming** | Basic (SSE / chunked) | Subscriptions (WebSockets) | First-class bi-directional streaming |
| **Main Weakness** | Over-fetching / under-fetching across endpoints | Complex server query caching, N+1 resolver traps, DoS deep-query risk | Not human-readable; tighter schema discipline required |
| **Best Use Case** | Public APIs, CRUD, external partners | Mobile/frontend BFF aggregating many microservices | Internal service-to-service calls, low-latency microservices |

### Four Non-Negotiable Production API Patterns

1. **Pagination — Offset vs. Cursor (Keyset)**:
   - *Offset Pagination* (`?page=500&limit=20` → `OFFSET 10000 LIMIT 20`): Easy to implement and supports jumping to "Page 7", **but** slows down drastically on deep pages (DB scans and discards 10,000 rows) and **duplicates/skips rows** if new records are inserted while scrolling!
   - *Cursor / Keyset Pagination* (`?cursor=eyJpZCI6OTgyMX0&limit=20` → `WHERE id < 9821 ORDER BY id DESC LIMIT 20`): Constant $O(\log N)$ index seek regardless of depth, immune to drift/duplicates on infinite feeds. **Default to cursor pagination in interviews** for feeds, timelines, logs, and large datasets.
2. **Idempotency Keys**:
   - An operation is **idempotent** if calling it multiple times produces the same final system state as calling it once (`GET`, `PUT`, `DELETE` are naturally idempotent; `POST /payments` is **not**!).
   - Networks drop responses *after* servers commit writes. When a client retries a payment, it sends the same `Idempotency-Key: uuid-abc` header. The server stores the key + response in Redis/DB inside a unique constraint and immediately returns the original result instead of charging the card twice!
3. **API Versioning & Backward Compatibility**:
   - Use URL path (`/v1/orders`) or header versioning for breaking changes. Keep changes additive (new optional fields) whenever possible so old mobile apps (which users take months to update!) never crash.
4. **Webhooks**:
   - Instead of making partners poll your API every second ("is the payment done yet?"), let them register an HTTPS callback URL. Your system sends a signed `POST` event with HMAC signature verification (`X-Signature`), exponential backoff retries, and a dead-letter log if their server is temporarily down.

---

## ⚡ 5. Real-Time Client-Server Communication

How do you get updates from the server to a user's screen in real time (chat messages, Uber driver location, stock tickers, live sports scores)?

```mermaid
flowchart TD
    Q{"Need client-to-server\nhigh-frequency messages?"}
    Q -->|Yes: Bi-directional| Q2{"Peer-to-peer audio/video\nwith ultra-low latency?"}
    Q2 -->|Yes| WRTC["WebRTC\n(P2P / SFU over UDP)"]
    Q2 -->|No| WS["WebSockets\n(Persistent Full-Duplex TCP\nChat, Gaming, Collaboration)"]
    Q -->|No: Server -> Client only| Q3{"Updates frequent\n& near-instant?"}
    Q3 -->|Yes| SSE["Server-Sent Events (SSE)\n(One-way over HTTP\nAI streaming, Stock feeds, Live scores)"]
    Q3 -->|No: Occasional| LP["Long Polling / Short Polling\n(Simple HTTP, easy firewalls\nAsync job status)"]

    style Q fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Q2 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style Q3 fill:#fde047,stroke:#b45309,stroke-width:2px,color:#0f172a
    style WRTC fill:#c4b5fd,stroke:#6d28d9,stroke-width:2px,color:#0f172a
    style WS fill:#86efac,stroke:#15803d,stroke-width:2px,color:#0f172a
    style SSE fill:#93c5fd,stroke:#1d4ed8,stroke-width:2px,color:#0f172a
    style LP fill:#e2e8f0,stroke:#334155,stroke-width:2px,color:#0f172a
```

| Mechanism | Direction | Connection Model | Overhead & Complexity | Ideal Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **Short Polling** | Client pulls | New HTTP request every N seconds | High wasted requests if nothing changed; stateless & trivial | Low-frequency status checks ("is export ready?") |
| **Long Polling** | Server delays response | Client opens HTTP; server holds until event or timeout, then client reconnects | Moderate; stateless HTTP, works behind strict proxies | Simple notifications, rare updates (Dropbox metadata sync) |
| **Server-Sent Events (SSE)** | **Server → Client (1-way)** | Single persistent HTTP connection (`text/event-stream`) | Very low; built-in browser auto-reconnect; stateless-friendly HTTP/2 | LLM token streaming (ChatGPT), stock tickers, live dashboards, notifications |
| **WebSockets** | **Full-Duplex (2-way)** | HTTP Upgrade → persistent raw TCP frame socket | Stateful connection! Requires session directory, heartbeats, sticky LB/PubSub routing | Chat (WhatsApp/Slack/Discord), collaborative docs, multiplayer games, Uber rider/driver |
| **WebRTC** | **Peer-to-Peer / SFU (2-way)** | Direct UDP media stream (with STUN/TURN for NAT traversal) | High signaling/infra complexity; sub-100ms latency | Zoom/Google Meet video & voice calls, screen sharing |

> **Senior Interview Distinction**: Don't knee-jerk say "WebSockets!" for every real-time feature. If data only flows **server → client** (like a live scoreboard or AI text stream), **SSE** is simpler, firewall-friendly, supports automatic reconnection out of the box, and plays nicely with standard HTTP/2 load balancers!
