# 02 — Distributed Systems & Data

> **Scope:** Distributed tradeoffs, database transactions, consensus, indexing, caching, queues, reliability patterns, and sharding. Load this file when building multi-service backends, search systems, or high-traffic data stores.

---

### 1. CAP & PACELC Tradeoffs
- **Core Mechanism:** During a network split (**Partition**), a distributed store must pick either **Consistency** (reject/wait rather than return stale data) or **Availability** (always answer with whatever node is reachable). **PACELC** adds what happens when the network is healthy (**Else**): you still trade **Latency** against **Consistency**—waiting for cross-region replicas adds milliseconds on every write.
- **How Engineers Actually Use It:** Engineers separate data by tier: financial ledgers and inventory locks pick CP (wait or fail safely rather than double-spend), while user profiles, feeds, and analytics pick AP/low-latency reads with short staleness windows.
- **Common Failure Modes:** Asking for "instant global zero-latency writes AND strict strong consistency across three continents"—which physics (speed of light between datacenters) makes impossible.
- **Plain-English Prompt Hook:** *"Tell me which parts of this feature truly need strict up-to-the-millisecond accuracy (like payments) versus which parts can tolerate a few seconds of delay (like view counts), so we don't slow down everything equally."*

### 2. ACID Transactions & Isolation Levels
- **Core Mechanism:** Database transactions guarantee **Atomicity** (all writes commit or all roll back), **Consistency** (constraints hold), **Isolation** (concurrent transactions don't step on each other), and **Durability** (committed writes survive power loss via write-ahead logs). Isolation levels range from **Read Committed** (prevents reading uncommitted drafts) to **Snapshot / Repeatable Read** to **Serializable** (behaves as if transactions ran one by one).
- **How Engineers Actually Use It:** Engineers wrap multi-row balance transfers or state transitions in explicit transactions, using row locks (`SELECT ... FOR UPDATE`) or optimistic version numbers (`WHERE version = ?`) instead of relying on default `Read Committed` for read-modify-write checks.
- **Common Failure Modes:** Reading a user's balance (`$100`), checking `balance >= 80` in application code, and running `UPDATE` outside an atomic check—allowing two parallel requests to both see `$100` and withdraw `$160` (**lost update / race condition**).
- **Plain-English Prompt Hook:** *"Perform balance or quota checks and updates atomically inside one database transaction (using a conditional `WHERE` or row lock), so two simultaneous clicks can never both pass the check."*

### 3. Distributed Consensus (Raft & Leader Election)
- **Core Mechanism:** Algorithms like **Raft** keep an odd-numbered cluster (3 or 5 nodes) agreed on a single ordered log of decisions even if a minority of nodes crash. One **Leader** accepts writes, replicates log entries to followers, and commits once a **quorum** (majority, e.g., 2 of 3) writes to disk; if the leader vanishes, a higher-term election picks a new leader carrying all committed entries.
- **How Engineers Actually Use It:** Application engineers rarely implement Raft from scratch—they rely on consensus-backed coordinators (`etcd`, ZooKeeper, Consul, Postgres Patroni) for leader election, cluster config, and distributed locks using **fencing tokens** (monotonically increasing numbers).
- **Common Failure Modes:** Running a 2-node cluster (a 2-node quorum requires 2, meaning 1 crash kills availability—you need 3+), or trusting a lease lock without passing its fencing token to storage (allowing a paused old leader to wake up and overwrite newer data).
- **Plain-English Prompt Hook:** *"Don't build custom distributed locking or leader election—use an odd-sized quorum service (3 or 5 nodes) or database advisory locks with a monotonically increasing version token so stale workers can't overwrite fresh writes."*

### 4. Storage & Search Indexes: B-Tree, LSM-Tree, FTS5 & HNSW
- **Core Mechanism:** **B-Trees** (Postgres, MySQL) store sorted fixed-size pages on disk for fast point/range reads and in-place updates. **LSM-Trees** (RocksDB, Cassandra) append writes sequentially into memory + sorted disk files (**SSTables**) for massive write speed, merging them later via compaction. **FTS5 / Inverted Indexes** map words to document IDs for exact keyword search; **HNSW** builds multi-layer proximity graphs for fast approximate nearest-neighbor vector search.
- **How Engineers Actually Use It:** Engineers match index type to query shape: composite B-Trees for filtered SQL feeds, LSM-Trees for write-heavy logs/time-series, FTS5/BM25 for exact names/error codes, and HNSW for semantic vector similarity.
- **Common Failure Modes:** Using HNSW vector search alone when users search exact invoice numbers or error codes (vectors blur exact tokens), or indexing every column on a write-heavy table until write amplification chokes disk I/O.
- **Plain-English Prompt Hook:** *"Pick the right index for each query: B-tree for exact/range filters, inverted keyword index (like FTS5/BM25) for exact names and error codes, and vector index (HNSW) only for meaning-based similarity."*

### 5. Caching Strategies & Cache Stampedes
- **Core Mechanism:** **Cache-aside** checks Redis/memory first, falls back to the database on miss, and stores the result with a TTL (Time-To-Live). A **cache stampede** (thundering herd) happens when a hot key expires and 500 concurrent requests miss at once, all hammering the database simultaneously to recompute the same value.
- **How Engineers Actually Use It:** Engineers add **singleflight / request coalescing** (one caller recomputes while others wait on that single result), **jittered TTLs** (e.g., 5 minutes ± 30 seconds so keys don't expire together), and **stale-while-revalidate** (serve slightly expired data immediately while one background refresh runs).
- **Common Failure Modes:** Caching `null` misses poorly (letting attackers probe random IDs to bypass cache and hit DB directly—**cache penetration**), or serving stale permission data after a user's access was revoked.
- **Plain-English Prompt Hook:** *"Add jitter to cache expiration times, coalesce concurrent cache misses so only one worker queries the database, and never cache security permissions for long without explicit invalidation."*

### 6. Message Queues, Backpressure & Dead-Letter Queues (DLQ)
- **Core Mechanism:** Queues decouple fast request handlers from slow background work (emails, PDF parsing, LLM batch jobs). **Backpressure** signals producers to slow down or reject new work when consumers fall behind, instead of letting queues grow until RAM or disk fills up. A **Dead-Letter Queue (DLQ)** isolates poison messages that fail repeatedly after N retries so they don't block healthy jobs behind them.
- **How Engineers Actually Use It:** Engineers set strict max queue depths, bound worker concurrency, enforce visibility timeouts longer than worst-case job duration, and route permanently failing jobs to a DLQ with error context for manual inspection or replay.
- **Common Failure Modes:** Letting a malformed "poison pill" job crash a worker and immediately jump back to the front of the queue in an infinite crash loop, burning 100% of worker capacity.
- **Plain-English Prompt Hook:** *"Put slow or external work onto a bounded queue with a max retry count and a dead-letter queue for poisoned jobs, plus clear limits so incoming bursts push back cleanly instead of crashing workers."*

### 7. Idempotency Keys & Exponential Backoff with Jitter
- **Core Mechanism:** An **idempotency key** is a client-generated unique ID attached to a request so if a network timeout causes a retry, the server recognizes the key and returns the saved original outcome instead of running the side effect twice. **Exponential backoff with jitter** spaces retries (`1s, 2s, 4s...` plus random milliseconds) so thousands of clients recovering from an outage don't strike the server at the exact same second.
- **How Engineers Actually Use It:** Engineers require idempotency keys on all payment, webhook, and mutating agent endpoints, storing `(key, request_hash, response)` in a durable transaction alongside the state update.
- **Common Failure Modes:** Retrying non-idempotent POST requests blindly (creating duplicate orders or double charges), or using fixed 1-second retries without jitter (turning a brief hiccup into a self-inflicted DDoS).
- **Plain-English Prompt Hook:** *"Attach a unique idempotency key to any action that creates records, sends messages, or charges money, and space out retries with exponential backoff plus random jitter."*

### 8. Sharding, Partition Keys & Hot Spots
- **Core Mechanism:** **Sharding** splits a single logical dataset horizontally across multiple independent database nodes using a **partition key** (like `tenant_id` or `hash(user_id)`), multiplying write throughput and storage capacity beyond one machine's limits.
- **How Engineers Actually Use It:** Engineers delay sharding as long as possible (exhausting indexing, read replicas, and partitioning inside one node first). When sharding is unavoidable, they pick high-cardinality keys that match 95% of queries so queries hit one shard instead of fanning out to every shard.
- **Common Failure Modes:** Sharding by `country` or `plan_tier` (sending 80% of traffic to the `US` or `free` shard—a **hot shard**), or needing cross-shard joins and transactions that turn simple queries into slow distributed nightmares.
- **Plain-English Prompt Hook:** *"Keep everything on one well-indexed database as long as possible; if we truly need partitioning, pick a high-variety key that matches how we query most often so one giant customer doesn't overload a single shard."*
