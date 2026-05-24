# System Design & Capacity Planning: LinkedIn-Scale Social Network

This document presents a comprehensive, production-grade system design, back-of-the-envelope calculations, architectural blueprints, and deployment strategies for a LinkedIn-like professional networking platform hosting **1 Billion users**.

---

## 1. Scale & Back-of-the-Envelope Estimations

To design a system of this magnitude, we must first mathematically define our throughput, storage, bandwidth, and memory requirements.

### Core Metrics & User Behavior Assumptions
*   **Total Registered Users ($U_{total}$)**: $1 \text{ Billion}$
*   **Monthly Active Users ($U_{mau}$)**: $400 \text{ Million}$ (40% of total)
*   **Daily Active Users ($U_{dau}$)**: $150 \text{ Million}$ (15% of total)
*   **Average Connection Density**: 500 connections per user (creating a social graph of 500 Billion edges)
*   **Daily User Actions per DAU**:
    *   **Feed Reads**: 10 pages/day (1 page = 10 posts)
    *   **Profile Views**: 5 profiles/day
    *   **Searches**: 3 queries/day
    *   **Direct Messages**: 10 messages/day
    *   **Post Creation**: 0.05 posts/day (5% of DAUs publish text, images, or videos daily)

---

### A. Traffic & Throughput Calculations

We calculate the Queries Per Second (QPS) for core services, factoring in a **Peak-to-Average Spike Ratio of 2.5x** to handle high-traffic windows (e.g., business morning hours).

#### 1. Feed Read QPS
$$\text{Daily Feed Reads} = 150\text{M DAU} \times 10 \text{ reads/day} = 1.5 \text{ Billion reads/day}$$
$$\text{Average QPS} = \frac{1,500,000,000}{86,400 \text{ seconds}} \approx 17,361 \text{ QPS}$$
$$\text{Peak QPS} = 17,361 \times 2.5 \approx \mathbf{43,403 \text{ QPS}}$$

#### 2. Post Write QPS (Ingestion)
$$\text{Daily Posts} = 150\text{M DAU} \times 0.05 \text{ posts/day} = 7.5 \text{ Million posts/day}$$
$$\text{Average QPS} = \frac{7,500,000}{86,400 \text{ seconds}} \approx 87 \text{ QPS}$$
$$\text{Peak QPS} = 87 \times 2.5 \approx \mathbf{218 \text{ QPS}}$$

#### 3. Direct Messaging (Chat) QPS
$$\text{Daily Messages} = 150\text{M DAU} \times 10 \text{ messages/day} = 1.5 \text{ Billion messages/day}$$
$$\text{Average QPS} = \frac{1,500,000,000}{86,400 \text{ seconds}} \approx 17,361 \text{ QPS}$$
$$\text{Peak QPS} = 17,361 \times 2.5 \approx \mathbf{43,403 \text{ QPS}}$$

#### 4. Search QPS
$$\text{Daily Searches} = 150\text{M DAU} \times 3 \text{ searches/day} = 450 \text{ Million searches/day}$$
$$\text{Average QPS} = \frac{450,000,000}{86,400 \text{ seconds}} \approx 5,208 \text{ QPS}$$
$$\text{Peak QPS} = 5,208 \times 2.5 \approx \mathbf{13,020 \text{ QPS}}$$

---

### B. Storage & Capacity Calculations

We calculate storage for metadata, connection graphs, posts, and media files, establishing a **5-year retention plan**.

#### 1. User Profiles & Metadata
*   *Assumption*: 1 Billion users. A rich profile (biography, work history, skills, education) is roughly $100\text{ KB}$ of metadata.
*   **Total Metadata Database Storage**:
    $$1,000,000,000 \text{ users} \times 100 \text{ KB} = 100,000,000,000 \text{ KB} = \mathbf{100 \text{ TB}}$$

#### 2. Connection/Social Graph Storage
*   *Assumption*: $1 \text{ Billion}$ nodes, average of $500$ connections per node = $500 \text{ Billion}$ directional edges.
*   *Edge data size*: (User A ID: $8\text{B}$, User B ID: $8\text{B}$, Status/Time: $16\text{B}$) = $32\text{ Bytes}$ per edge.
*   **Total Graph Edge Storage**:
    $$500,000,000,000 \text{ edges} \times 32 \text{ Bytes} = 16,000,000,000,000 \text{ Bytes} = \mathbf{16 \text{ TB}}$$
    *(Graph indexes must reside entirely in-memory across a cluster to achieve sub-millisecond edge traversals).*

#### 3. Post Content & Media Storage (Daily & 5-Year Outlook)
*   *Assumption*: $7.5 \text{ Million}$ daily posts.
    *   **Text-only posts** (78% of posts): $2\text{ KB}$ text content.
    *   **Image posts** (20% of posts): $1 \text{ MB}$ compressed high-quality image.
    *   **Video posts** (2% of posts): $20 \text{ MB}$ optimized MP4/H.264 video.
*   **Daily Storage Calculations**:
    *   **Text**: $7.5\text{M} \times 0.78 \times 2 \text{ KB} \approx 11.7 \text{ GB/day}$
    *   **Images**: $7.5\text{M} \times 0.20 \times 1 \text{ MB} = 1.5 \text{ TB/day}$
    *   **Videos**: $7.5\text{M} \times 0.02 \times 20 \text{ MB} = 3 \text{ TB/day}$
    *   **Total Daily Storage Ingestion**: $11.7 \text{ GB} + 1,500 \text{ GB} + 3,000 \text{ GB} \approx \mathbf{4.51 \text{ TB/day}}$
*   **5-Year Media Storage Requirement**:
    $$4.51 \text{ TB/day} \times 365 \text{ days} \times 5 \text{ years} \approx \mathbf{8.23 \text{ PB}}$$
    *(Needs to be deployed on cold-tier distributed object storage (S3/GCS) fronted by aggressive multi-tiered Content Delivery Networks (CDNs) to reduce egress costs).*

---

### C. Network Bandwidth Estimations

#### 1. Ingress (Data uploaded by users)
*   **Total Daily Ingress Volume**: $4.51 \text{ TB/day}$
*   **Average Ingress Bandwidth**:
    $$\text{Average Ingress} = \frac{4.51 \times 10^{12} \text{ Bytes}}{86,400 \text{ seconds}} \approx 52.2 \text{ MB/s} = \mathbf{417.6 \text{ Mbps}}$$
*   **Peak Ingress Bandwidth**: $417.6 \text{ Mbps} \times 2.5 \approx \mathbf{1.04 \text{ Gbps}}$

#### 2. Egress (Data consumed by users)
*   *Assumption*: $1.5\text{ Billion}$ feed reads per day. Each feed load downloads a set of posts (text, styling, and a portion of images/videos), averaging $300\text{ KB}$ of payload.
*   **Total Daily Egress Volume**:
    $$1,500,000,000 \text{ reads/day} \times 300 \text{ KB} = 450 \text{ TB/day}$$
*   **Average Egress Bandwidth**:
    $$\text{Average Egress} = \frac{450 \times 10^{12} \text{ Bytes}}{86,400 \text{ seconds}} \approx 5.2 \text{ GB/s} = \mathbf{41.6 \text{ Gbps}}$$
*   **Peak Egress Bandwidth**: $41.6 \text{ Gbps} \times 2.5 \approx \mathbf{104 \text{ Gbps}}$
    *(CDN caching at Edge nodes must offload at least 92-95% of this egress traffic from our core servers).*

---

### D. Feed Generation Cache RAM Requirements

We employ a **hybrid push/pull model** where we keep active users' timelines in high-speed RAM.
*   *Target Group*: Monthly Active Users ($400 \text{ Million}$).
*   *Timeline Buffer Size*: We pre-compute and store only the top 200 post IDs in memory for each user's feed.
*   *ID size*: 8 bytes (Post ID) + 8 bytes (Author ID) = 16 bytes.
*   **Total Cache Memory Needed**:
    $$400,000,000 \text{ users} \times 200 \text{ posts} \times 16 \text{ Bytes} = 1.28 \text{ TB of pure cache data}$$
*   *With Overhead*: Factoring in Redis/Memcached metadata overhead, lookup keys, index margins, and 2x replication factor:
    $$\text{Total Cache Provisioning} = 1.28 \text{ TB} \times 3 \approx \mathbf{3.84 \text{ TB of Redis Cluster RAM}}$$

---

## 2. High-Level Component Architecture

The following diagram illustrates the complete modular microservices ecosystem designed to handle millions of active connections reliably.

```mermaid
graph TB
    %% Clients
    classDef client fill:#3b82f6,stroke:#1d4ed8,color:#fff,font-weight:bold;
    classDef edge fill:#10b981,stroke:#047857,color:#fff,font-weight:bold;
    classDef gateway fill:#8b5cf6,stroke:#6d28d9,color:#fff,font-weight:bold;
    classDef service fill:#f59e0b,stroke:#b45309,color:#fff,font-weight:bold;
    classDef db fill:#ef4444,stroke:#b91c1c,color:#fff,font-weight:bold;
    classDef queue fill:#6b7280,stroke:#374151,color:#fff,font-weight:bold;

    UserMobile[Mobile Client - iOS/Android]:::client
    UserWeb[Desktop Browser - Web SPA]:::client

    %% Edge
    Route53[GeoDNS & Traffic Manager]:::edge
    CDN[Anycast CDN - Cloudflare/Akamai]:::edge
    WAF[Web Application Firewall]:::edge

    %% Gateway
    APIGateway[Envoy Proxy / API Gateway Cluster]:::gateway

    %% Microservices
    AuthSvc[Auth & Session Service]:::service
    ProfileSvc[Profile & Identity Service]:::service
    GraphSvc[Social Graph Service]:::service
    PostSvc[Content & Ingestion Service]:::service
    FeedSvc[Feed & Timeline Service]:::service
    SearchSvc[Elasticsearch Search Service]:::service
    ChatSvc[WebSocket Chat Service]:::service
    NotifSvc[Notification Push Service]:::service

    %% Storage & Queues
    SessionStore[(Redis Session Cache)]:::db
    ProfileDB[(Sharded PostgreSQL Profile DB)]:::db
    GraphDB[(LI-Graph / Neo4j Graph DB)]:::db
    PostDB[(Cassandra / ScyllaDB Document DB)]:::db
    BlobStorage[(S3 / MinIO Object Storage)]:::db
    FeedCache[(Redis Feed Cluster)]:::db
    Kafka[Apache Kafka Messaging Backbone]:::queue
    ESCluster[(Elasticsearch Search Cluster)]:::db
    ChatDB[(Cassandra Direct Message Store)]:::db

    %% Real-time / ML Pipeline
    SparkML[Apache Spark & Flink Streaming Analytics]:::service
    GraphEngine[Colleague Recommendations / PageRank Engine]:::service

    %% Client Routing
    UserMobile --> Route53
    UserWeb --> Route53
    Route53 --> CDN
    CDN --> WAF
    WAF --> APIGateway

    %% Gateway Routing
    APIGateway --> AuthSvc
    APIGateway --> ProfileSvc
    APIGateway --> GraphSvc
    APIGateway --> PostSvc
    APIGateway --> FeedSvc
    APIGateway --> SearchSvc
    APIGateway --> ChatSvc

    %% Service connections
    AuthSvc --> SessionStore
    ProfileSvc --> ProfileDB
    GraphSvc --> GraphDB
    
    PostSvc --> PostDB
    PostSvc --> BlobStorage
    PostSvc --> Kafka
    
    FeedSvc --> FeedCache
    FeedSvc --> GraphSvc
    
    SearchSvc --> ESCluster
    ChatSvc --> ChatDB
    ChatSvc --> NotifSvc
    
    %% Analytics & Feed Fan-out
    Kafka --> SparkML
    SparkML --> GraphEngine
    GraphEngine --> GraphDB
    SparkML --> ESCluster
    
    %% Fan out pipeline
    Kafka --> |Fan-Out Worker| FeedCache
```

---

## 3. Deep-Dive Component Specifications

### 1. Social Graph Service (Connections & 3 Degrees of Separation)
LinkedIn's defining feature is its professional network. The system must query connections up to the third degree ($1\text{st}$, $2\text{nd}$, $3\text{rd}$ degree connections) within milliseconds.
*   **Database Choice**: A distributed, in-memory graph database (e.g., custom C++ graph server like LinkedIn's `LI-Graph` or a clustered `Neo4j`).
*   **Adjacency List Structure**: Each node (User ID) points to a sorted list of adjacent neighbors (Connection IDs) kept in a local RAM index.
*   **Degrees of Separation Search (BFS Algorithm)**:
    *   To get $1\text{st}$ degree: Direct lookup of `UserA` neighbors (500 entries).
    *   To get $2\text{nd}$ degree: Union of neighbors' neighbors ($500 \times 500 = 250,000$ potential nodes).
    *   To get $3\text{rd}$ degree: BFS traversal is bounded to prevent combinatorial explosion. We perform a bidirectional search or intercept paths by checking common interests/companies first, utilizing a Bloom Filter in-memory to verify if a node has already been visited.

---

### 2. Timeline & Feed Generation Service
The feed generates a personalized timeline of posts from connections, followed companies, and sponsored channels, sorted by relevance using machine learning.

#### The Hybrid Feed Generation Strategy
To handle both regular users and high-influence users (celebrities/influential CEOs with 10M+ followers), we use a hybrid Push/Pull model:

```
                  ┌────────────────────── Post Creation ──────────────────────┐
                  │                                                           │
                  ▼                                                           ▼
        [Author has < 25k followers]                               [Author has 25k+ followers]
             (PUSH / FAN-OUT)                                           (PULL / ON-DEMAND)
                  │                                                           │
                  ▼                                                           ▼
       Retrieve Author's Followers                              Write Post to global PostDB
                  │                                                           │
       Write Post ID into EVERY                                                │
      follower's Redis Cache List                                              │
                  │                                                           │
                  ▼                                                           ▼
      Follower opens Feed  ──────────────────────────► Follower merges dynamic Push lists 
      (Fast O(1) Redis Read)                            with active Pull streams at runtime
```

1.  **Push Model (Fan-Out on Write)**:
    *   *Mechanism*: When User A posts, the system fetches their 500 connections from the **Graph DB**. For each connection, the post ID is pushed directly into their Redis-based feed cache list (`LPUSH feed:user_id post_id`).
    *   *Pros*: Feed reads are extremely fast ($O(1)$ from Redis cache).
    *   *Cons*: Write heavy for users with huge connection counts.
2.  **Pull Model (Fan-Out on Read)**:
    *   *Mechanism*: If a user has more than 25,000 followers (e.g., Bill Gates), we do **not** push their posts to all followers' feeds. Instead, their posts are written once to the **Post DB**.
    *   *Cons*: When a follower loads their feed, their client initiates an on-demand pull query, fetching the latest posts from celebrity accounts they follow and merging them with their pre-cached Redis timeline.
3.  **Feed Ranking Engine**:
    *   Once raw posts are loaded, they pass through a ranking service scoring posts based on Affinity (interaction history), Weight (likes, comments, media type), and Time Decay ($Score = \frac{U_{score}}{T^{1.8}}$).

---

### 3. Messaging & Chat Service
High-throughput, real-time message routing with low latency ($<100\text{ms}$ delivery confirmation).
*   **Protocol**: WebSockets over HTTP/2 for persistent, full-duplex client-server communication.
*   **WebSocket Gateway Cluster**: A fleet of stateful Go-based server nodes maintaining active TCP connections.
*   **Database Choice**: **Apache Cassandra / ScyllaDB** to store message history. Cassandra is a wide-column store offering rapid writes and highly consistent sequential scan performance on partitioned tables by `conversation_id`.
*   **Message Delivery Flow**:
    1.  User A sends message to WebSocket Gateway node.
    2.  Gateway writes message to Cassandra asynchronously.
    3.  Gateway queries Redis pub/sub to find which node hosts the WebSocket session for User B.
    4.  If User B is online, the message is routed immediately to their WebSocket node and pushed.
    5.  If offline, a Push Notification payload is published to **Apache Kafka**, triggering a job for the **Notification Service** (via APNS/FCM).

---

### 4. Elasticsearch Search Service
Fast, full-text, faceted search across three indexes: Profiles, Jobs, and Posts.
*   **Data Synchronization**: When a user updates their profile or writes a post, a transaction event is published to **Kafka**. The **ES Ingestion Worker** consumes this event, formats the document, and pushes it to Elasticsearch asynchronously. This ensures that database writes are unblocked by search indexing.
*   **Query Ranking**: Custom Elasticsearch queries prioritize hits based on:
    *   *Profile Match*: Strict matching on `title` and `skills`.
    *   *Degree of Connection*: Custom scripting plugins in ES boost search results if the matching user is a $1\text{st}$ or $2\text{nd}$ degree connection of the searcher.

---

## 4. Database Schema Design (Crucial Entities)

The data tier is highly sharded to guarantee linear scalability. Below are the structural schemas of core tables.

### User Profile Database (Sharded PostgreSQL)
Profiles are sharded horizontally using the hash of `user_id` as the sharding key.

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    headline VARCHAR(255),
    current_company VARCHAR(255),
    location VARCHAR(100),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE experience (
    exp_id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(user_id) ON DELETE CASCADE,
    company_name VARCHAR(255) NOT NULL,
    role_title VARCHAR(100) NOT NULL,
    start_date DATE NOT NULL,
    end_date DATE,
    description TEXT,
    is_current BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_exp_user ON experience(user_id);
```

### Social Graph Database (Schema-less or Relational Edge representation)
We use this schema to represent the graph relations in a sharded MySQL edge-store if a custom graph DB isn't used.

```sql
CREATE TABLE connections (
    user_id_a BIGINT NOT NULL,
    user_id_b BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL, -- 'PENDING', 'CONNECTED', 'BLOCKED'
    connected_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id_a, user_id_b)
);

-- Compound index to query connection graph from both directions
CREATE INDEX idx_connection_reverse ON connections (user_id_b, user_id_a);
```

### Direct Message Store (Cassandra / ScyllaDB Schema)
Message queries require retrieving all messages in a specific chat thread sorted in descending order of time.

```sql
CREATE KEYSPACE messenger WITH replication = {
    'class': 'NetworkTopologyStrategy', 
    'us-east': 3, 
    'us-west': 3
};

CREATE TABLE messenger.messages (
    conversation_id uuid,
    message_id timeuuid,
    sender_id bigint,
    content text,
    media_url text,
    PRIMARY KEY (conversation_id, message_id)
) WITH CLUSTERING ORDER BY (message_id DESC);
```

---

## 5. Global Deployment & Infrastructure Topology

To support 1 Billion users globally with sub-200ms latency, the infrastructure must be deployed in an **Active-Active Multi-Region** arrangement across at least three geographic regions (e.g., US-East, EU-West, AP-East).

### Multi-Region Infrastructure Mapping
```
                     ┌─────────────────── Anycast IP / DNS ───────────────────┐
                     │                                                        │
                     ▼                                                        ▼
         ┌───────────────────────┐                                ┌───────────────────────┐
         │       Region 1        │                                │       Region 2        │
         │       (US-East)       │                                │       (EU-West)       │
         └───────────────────────┘                                └───────────────────────┘
            │                 │                                      │                 │
            ▼                 ▼                                      ▼                 ▼
      [K8s Cluster]     [Cache Tier]                           [K8s Cluster]     [Cache Tier]
       API Gateway      Redis Sessions                          API Gateway      Redis Sessions
      Microservices      Redis Feeds                           Microservices      Redis Feeds
            │                 │                                      │                 │
            ▼                 ▼                                      ▼                 ▼
     ┌───────────────────────────────┐                       ┌───────────────────────────────┐
     │         Data Tier             │◄─── Kafka Mirror ────►│         Data Tier             │
     │ PostgreSQL (Sharded Spanner)  │    DB Replication     │ PostgreSQL (Sharded Spanner)  │
     │ ScyllaDB & Graph Databases    │                       │ ScyllaDB & Graph Databases    │
     └───────────────────────────────┘                       └───────────────────────────────┘
```

### Components of the Global Infrastructure Tier

#### 1. Global Load Balancing (GSLB) & Edge Network
*   **Anycast DNS (AWS Route 53 / Cloudflare)**: Directs the user's browser traffic to the nearest regional data center using latency-based routing.
*   **Content Delivery Network (CDN)**: Caches high-bandwidth assets (user photos, compressed post videos, React/Javascript bundles) at hundreds of edge locations globally.

#### 2. Stateful Gateway & Stateless Kubernetes Compute
*   **EKS / GKE Clusters (Kubernetes)**: Each region runs a completely isolated, autoscaling Kubernetes cluster hosting the microservices fleet. The compute pods are stateless; all configurations and sessions are externalized.
*   **Global Session Cache**: Distributed Redis clusters replicated across regions using Redis Active-Active configuration to ensure users stay logged in even if a region goes dark.

#### 3. Cross-Region Database Replication & Consistency
*   **Relational Tier (Profiles)**: Multi-region distributed SQL engines like **Google Cloud Spanner** or sharded **AWS Aurora Global Database** handle transaction consistency automatically.
*   **Message & Stream Replication**: Apache Kafka instances run in each region. **Kafka MirrorMaker 2** is deployed to replicate messaging streams asynchronously between US-East, EU-West, and AP-East to support global real-time notifications.
*   **ScyllaDB Global Key spaces**: Configured with `NetworkTopologyStrategy` so chat databases sync background writes across regional partitions without waiting for locking calls.

---

## 6. Disaster Recovery & Reliability Engineering

Maintaining five-nines ($99.999\%$) availability requires automated resilience frameworks.

| Failure Mode | System Impact | Automated Recovery & Mitigation Strategy |
| :--- | :--- | :--- |
| **Complete Regional Outage** | Region 1 crashes. | GSLB detects DNS health check failure inside 10 seconds and reroutes all global client calls to Region 2. Kubernetes cluster in Region 2 autoscales out to accommodate incoming load. |
| **PostgreSQL Shard Failure** | Part of profile writes fail. | Primary database instance triggers automatic failover to the replica in an adjacent availability zone within 30 seconds using Orchestrator. |
| **Cache Cluster Eviction** | Feed cache RAM fills up. | Redis eviction policy is set to `volatile-lru` (Least Recently Used with expiry). In worst case, dynamic pull-model generator serves request directly from Database layer with circuit breaker in place to avoid DB crushing. |
| **Kafka Broker Downtime** | Real-time fan-out lags. | Kafka clusters run with replication factor of 3 and `min.insync.replicas` set to 2. If a broker drops, other cluster brokers immediately elect a partition leader. |
| **Graph DB Query Timeout** | Feed generation blocks. | Query deadlines are capped at $80\text{ms}$. If Graph DB traversal takes longer, the Feed Service falls back to standard chronological timeline of direct connections, completely omitting deep 3rd-degree queries. |

---

## Summary of Capacity Requirements (5-Year Target)

*   **Total Peak Read QPS**: $43,403 \text{ QPS}$ (Timeline reads)
*   **Total Peak Write QPS**: $218 \text{ QPS}$ (Post creations)
*   **Total Profile Metadata Storage**: $100 \text{ TB}$ (Sharded transactional Postgres)
*   **Total 5-Year Media Storage**: $8.23 \text{ PB}$ (AWS S3 with Cloudfront CDN caching)
*   **Active Feed RAM Requirements**: $3.84 \text{ TB}$ (Redis Sentinel Memory cluster)
*   **Peak Network Egress Bandwidth**: $104 \text{ Gbps}$ (95% absorbed by CDN edge nodes)
