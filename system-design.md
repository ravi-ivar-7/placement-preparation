# System Design - Interview Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Interview Framework](#interview-framework)
3. [Key Concepts](#key-concepts)
4. [Scalability Principles](#scalability-principles)
5. [Database Design](#database-design)
6. [Caching Strategies](#caching-strategies)
7. [Load Balancing](#load-balancing)
8. [Microservices Architecture](#microservices-architecture)
9. [Message Queues](#message-queues)
10. [CDN & Storage](#cdn--storage)
11. [Common Design Patterns](#common-design-patterns)
12. [Real-World System Designs](#real-world-system-designs)
13. [Trade-offs & Considerations](#trade-offs--considerations)
14. [Interview Tips](#interview-tips)

---

## Introduction

### What is System Design?

System design is the process of defining the architecture, components, modules, interfaces, and data for a system to satisfy specified requirements. It involves:
- **High-level architecture**: How different components interact
- **Scalability**: Handling growth in users, data, and traffic
- **Reliability**: Ensuring the system works consistently
- **Performance**: Optimizing response times and throughput

### Why System Design Interviews?

Companies want to assess:
- Your ability to think at scale
- Understanding of distributed systems
- Trade-off analysis skills
- Communication and problem-solving approach
- Real-world engineering experience

---

## Interview Framework

### Step-by-Step Approach (ALWAYS Follow This!)

#### 1. Clarify Requirements (5-10 minutes)

**Functional Requirements**: What should the system do?
```
Example for URL Shortener:
- Shorten long URLs to short URLs
- Redirect short URLs to original URLs
- Custom aliases (optional)
- Analytics (optional)
```

**Non-Functional Requirements**: How should it perform?
```
- Scalability: 100M URLs/day
- Availability: 99.99% uptime
- Latency: <100ms for redirects
- Consistency: Eventual consistency is acceptable
```

**Ask Questions**:
- How many users? (Daily Active Users - DAU)
- Read vs Write ratio?
- What's the expected traffic pattern?
- Data retention period?
- Geographic distribution?

#### 2. Back-of-the-Envelope Estimation (5 minutes)

```
Example Calculations:

Traffic:
- 100M new URLs per day
- Write/sec = 100M / (24*3600) ≈ 1200/sec
- Read/Write ratio = 100:1 (assumption)
- Read/sec = 120,000/sec

Storage:
- Each URL = 500 bytes (average)
- Daily storage = 100M * 500 bytes = 50 GB/day
- 10 years = 50 GB * 365 * 10 ≈ 180 TB

Bandwidth:
- Write: 1200/sec * 500 bytes = 600 KB/sec
- Read: 120K/sec * 500 bytes = 60 MB/sec

Memory (Cache):
- Cache 20% of daily traffic
- 120K/sec * 86400 * 20% * 500 bytes ≈ 1 TB
```

#### 3. High-Level Design (10-15 minutes)

Draw a simple diagram:
```
[Client] → [Load Balancer] → [Web Servers] → [Cache]
                                    ↓
                              [Database]
```

Identify major components:
- Client (Web, Mobile)
- Load Balancer
- Application Servers
- Database (SQL/NoSQL)
- Cache (Redis, Memcached)
- CDN (for static content)
- Message Queue (if needed)

#### 4. Detailed Design (15-20 minutes)

Dive deep into specific components:
- Database schema
- API design
- Algorithm choices
- Data flow

#### 5. Scale & Optimize (5-10 minutes)

Discuss:
- Bottlenecks
- Scaling strategies (horizontal/vertical)
- Caching strategies
- Database sharding/replication
- Rate limiting
- Monitoring & alerting

#### 6. Handle Edge Cases & Trade-offs (5 minutes)

- What if database fails?
- How to handle hotspots?
- Security considerations
- Consistency vs Availability trade-offs

---

## Key Concepts

### CAP Theorem

**CRITICAL CONCEPT**: You can only achieve 2 out of 3 guarantees simultaneously.

```
C - Consistency: All nodes see the same data at the same time
A - Availability: Every request receives a response (success/failure)
P - Partition Tolerance: System continues despite network partitions

Real-world choices:
├─ CP (Consistency + Partition Tolerance): HBase, MongoDB, Redis
├─ AP (Availability + Partition Tolerance): Cassandra, DynamoDB, Couchbase
└─ CA (Consistency + Availability): Traditional RDBMS (not realistic in distributed systems)
```

**Interview Tip**: In distributed systems, partition tolerance is mandatory, so you choose between C and A.

### ACID vs BASE

#### ACID (Traditional Databases)
```
A - Atomicity: All or nothing transactions
C - Consistency: Data integrity maintained
I - Isolation: Concurrent transactions don't interfere
D - Durability: Committed data is permanent

Examples: MySQL, PostgreSQL, Oracle
Use case: Banking, financial systems
```

#### BASE (NoSQL Databases)
```
BA - Basically Available: System available most of the time
S - Soft state: State may change over time
E - Eventually consistent: Data will become consistent eventually

Examples: Cassandra, DynamoDB
Use case: Social media, analytics
```

### Horizontal vs Vertical Scaling

```
Vertical Scaling (Scale Up):
├─ Add more CPU, RAM, Disk to existing machine
├─ Pros: Simple, no code changes
├─ Cons: Hardware limits, single point of failure, expensive
└─ Example: Upgrade from 16GB to 64GB RAM

Horizontal Scaling (Scale Out):
├─ Add more machines to the pool
├─ Pros: No hardware limit, fault tolerant, cost-effective
├─ Cons: Complex, requires load balancer, data consistency
└─ Example: Add 10 more web servers
```

**Interview Answer**: "For web servers, horizontal scaling is preferred. For databases, start vertical, then shard horizontally."

### Consistency Models

```
Strong Consistency:
- Read always returns the most recent write
- Example: Banking transactions
- Implementation: Single master, synchronous replication

Eventual Consistency:
- Reads may return stale data temporarily
- Example: Social media likes, DNS
- Implementation: Multi-master, async replication

Weak Consistency:
- No guarantee when reads see writes
- Example: Live streaming, VoIP
```

---

## Scalability Principles

### 1. Stateless Services

```
Bad (Stateful):
User → Server1 (stores session) → Subsequent requests MUST go to Server1

Good (Stateless):
User → Any Server → Shared Session Store (Redis)
```

**Benefits**:
- Easy horizontal scaling
- Fault tolerance
- Load balancing flexibility

**Implementation**:
```
// Store session in Redis instead of server memory
sessionStore.set(userId, sessionData, TTL=3600)
```

### 2. Denormalization

Trading storage for performance by duplicating data.

```sql
-- Normalized (Slow - requires JOIN)
Users: id, name
Posts: id, user_id, content
Comments: id, post_id, user_id, text

SELECT u.name, p.content, c.text
FROM Comments c
JOIN Posts p ON c.post_id = p.id
JOIN Users u ON c.user_id = u.id

-- Denormalized (Fast - no JOIN)
Comments: id, post_id, user_id, user_name, post_content, text

SELECT user_name, post_content, text
FROM Comments
```

**Trade-off**: Faster reads, but data duplication and update complexity.

### 3. Asynchronous Processing

```
Synchronous (Blocking):
User uploads video → Wait for processing → Return result
Problem: User waits for minutes!

Asynchronous (Non-blocking):
User uploads video → Queue job → Immediate response
                    ↓
              Background worker processes video
                    ↓
              Notify user when done
```

**Use Cases**:
- Video/image processing
- Email sending
- Report generation
- Data analytics

### 4. Database Sharding

**Sharding**: Horizontal partitioning of data across multiple databases.

```
Strategies:

1. Hash-based Sharding:
   shard = hash(user_id) % num_shards
   Pros: Uniform distribution
   Cons: Hard to add shards

2. Range-based Sharding:
   Shard 1: user_id 1-1M
   Shard 2: user_id 1M-2M
   Pros: Easy range queries
   Cons: Uneven distribution

3. Geographic Sharding:
   Shard 1: US users
   Shard 2: EU users
   Pros: Low latency
   Cons: Uneven distribution
```

**Problems**:
- Cross-shard queries
- Joins across shards
- Resharding (adding/removing shards)

### 5. Database Replication

```
Master-Slave Replication:
┌─────────┐
│ Master  │ (Writes)
└────┬────┘
     │ Replication
     ├───────┬───────┐
     ↓       ↓       ↓
  [Slave] [Slave] [Slave] (Reads)

Pros: Read scalability, backup
Cons: Replication lag, single write point

Master-Master Replication:
┌─────────┐  ↔  ┌─────────┐
│ Master1 │      │ Master2 │
└─────────┘      └─────────┘
(Both handle reads and writes)

Pros: High availability, write scalability
Cons: Conflict resolution, complexity
```

---

## Database Design

### SQL vs NoSQL - When to Use What?

#### Use SQL (Relational) When:
```
✓ ACID transactions required (banking)
✓ Complex queries with JOINs
✓ Structured data with relationships
✓ Data integrity is critical
✓ Well-defined schema

Examples: MySQL, PostgreSQL, Oracle
Use cases: Banking, e-commerce orders, inventory
```

#### Use NoSQL When:
```
✓ Massive scale (billions of rows)
✓ High write throughput
✓ Flexible schema
✓ Eventual consistency acceptable
✓ Simple queries (key-value lookups)

Types:
1. Document DB: MongoDB, CouchDB
   - Use: Content management, catalogs

2. Key-Value: Redis, DynamoDB
   - Use: Session store, caching

3. Column-Family: Cassandra, HBase
   - Use: Time-series, analytics

4. Graph DB: Neo4j
   - Use: Social networks, recommendations
```

### Database Indexing

```sql
-- Without Index (Full Table Scan)
SELECT * FROM users WHERE email = 'user@example.com';
-- Scans all 10M rows - SLOW!

-- With Index
CREATE INDEX idx_email ON users(email);
-- Uses B-tree index - FAST!

-- Composite Index
CREATE INDEX idx_name_age ON users(name, age);
-- Efficient for: WHERE name=X AND age=Y
```

**Trade-offs**:
- Faster reads
- Slower writes (index must be updated)
- More storage

**Interview Tip**: Always suggest indexes on columns used in WHERE, JOIN, ORDER BY.

### Database Partitioning

```
Vertical Partitioning:
Split table by columns

Users table:
├─ Hot partition: id, name, email (frequently accessed)
└─ Cold partition: bio, preferences (rarely accessed)

Horizontal Partitioning (Sharding):
Split table by rows (covered in sharding section)
```

---

## Caching Strategies

### Cache Levels

```
1. Client-side Cache: Browser cache, mobile app cache
2. CDN Cache: Static content (images, CSS, JS)
3. Application Cache: Redis, Memcached
4. Database Cache: Query result cache
```

### Caching Patterns

#### 1. Cache-Aside (Lazy Loading)

```python
def get_user(user_id):
    # 1. Check cache first
    user = cache.get(f"user:{user_id}")

    if user:
        return user  # Cache hit

    # 2. Cache miss - fetch from DB
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)

    # 3. Store in cache for future
    cache.set(f"user:{user_id}", user, TTL=3600)

    return user
```

**Pros**: Only cache what's needed
**Cons**: Cache miss penalty (extra DB call)

#### 2. Write-Through Cache

```python
def update_user(user_id, data):
    # 1. Write to cache
    cache.set(f"user:{user_id}", data, TTL=3600)

    # 2. Write to database
    db.update("users", user_id, data)
```

**Pros**: Cache always consistent
**Cons**: Write latency (2 operations)

#### 3. Write-Behind (Write-Back) Cache

```python
def update_user(user_id, data):
    # 1. Write to cache immediately
    cache.set(f"user:{user_id}", data)

    # 2. Queue DB write for later
    queue.enqueue("db_update", user_id, data)

    # 3. Background worker writes to DB
```

**Pros**: Fast writes
**Cons**: Risk of data loss if cache fails

#### 4. Read-Through Cache

```python
# Cache automatically loads from DB on miss
user = cache.get(f"user:{user_id}")
# Cache handles DB fetch if not present
```

**Pros**: Transparent to application
**Cons**: Requires cache proxy

### Cache Eviction Policies

```
1. LRU (Least Recently Used):
   - Evict the least recently accessed item
   - Best for: General purpose

2. LFU (Least Frequently Used):
   - Evict the least frequently accessed item
   - Best for: Popular content

3. FIFO (First In First Out):
   - Evict oldest item
   - Best for: Simple scenarios

4. TTL (Time To Live):
   - Expire after fixed time
   - Best for: Time-sensitive data
```

### Cache Invalidation Strategies

```
1. TTL-based:
   cache.set(key, value, TTL=3600)  # Expire after 1 hour

2. Event-based:
   When data changes, invalidate cache:
   db.update(user_id, data)
   cache.delete(f"user:{user_id}")

3. Version-based:
   Include version in cache key:
   cache.set(f"user:{user_id}:v{version}", data)
```

**Interview Tip**: "There are only two hard things in Computer Science: cache invalidation and naming things."

---

## Load Balancing

### Load Balancer Algorithms

```
1. Round Robin:
   Request 1 → Server A
   Request 2 → Server B
   Request 3 → Server C
   Request 4 → Server A (cycle repeats)

   Pros: Simple, fair
   Cons: Ignores server load

2. Weighted Round Robin:
   Server A (weight=3) gets 3x traffic
   Server B (weight=1) gets 1x traffic

   Use: When servers have different capacities

3. Least Connections:
   Route to server with fewest active connections

   Use: Long-lived connections

4. Least Response Time:
   Route to server with fastest response

   Use: Varied server performance

5. IP Hash:
   hash(client_ip) % num_servers
   Same client always goes to same server

   Use: Session persistence (but prefer stateless!)

6. Random:
   Pick random server

   Use: Simple scenarios
```

### Load Balancer Types

```
L4 (Layer 4 - Transport Layer):
├─ Routes based on: IP, Port
├─ Fast, simple
├─ Cannot inspect content
└─ Examples: AWS NLB, HAProxy

L7 (Layer 7 - Application Layer):
├─ Routes based on: URL, Headers, Cookies
├─ Smart routing (e.g., /api → API servers, /static → CDN)
├─ SSL termination
└─ Examples: AWS ALB, Nginx, HAProxy
```

### Load Balancer Placement

```
┌─────────┐
│  Users  │
└────┬────┘
     ↓
┌─────────────────┐
│ L7 Load Balancer│ (Nginx/ALB)
└────┬────────────┘
     ├───────┬───────┐
     ↓       ↓       ↓
  [Web1] [Web2] [Web3]
     └───────┴───────┘
            ↓
   ┌─────────────────┐
   │ L4 Load Balancer│
   └────┬────────────┘
        ├────────┐
        ↓        ↓
     [App1]   [App2]
```

---

## Microservices Architecture

### Monolith vs Microservices

```
Monolithic:
┌──────────────────────────┐
│  Single Application      │
│  ├─ User Service         │
│  ├─ Product Service      │
│  ├─ Order Service        │
│  └─ Payment Service      │
└──────────────────────────┘

Pros: Simple, easy to develop/test
Cons: Hard to scale, deploy, maintain

Microservices:
┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐
│ User │  │Product│ │Order │  │Payment│
│Service│ │Service│ │Service│ │Service│
└──────┘  └──────┘  └──────┘  └──────┘

Pros: Independent scaling/deployment, fault isolation
Cons: Complex, network latency, data consistency
```

### Service Communication

#### 1. Synchronous (REST/gRPC)

```
User Service → HTTP GET /products/123 → Product Service
            ← JSON response ←
```

**Pros**: Simple, immediate response
**Cons**: Tight coupling, cascading failures

#### 2. Asynchronous (Message Queue)

```
Order Service → Publish "OrderCreated" → Message Queue
                                              ↓
                            [Payment Service subscribes]
                            [Inventory Service subscribes]
```

**Pros**: Loose coupling, fault tolerance
**Cons**: Eventual consistency, complexity

### API Gateway Pattern

```
┌────────┐
│ Client │
└───┬────┘
    ↓
┌────────────────┐
│  API Gateway   │ (Single entry point)
│  ├─ Auth       │
│  ├─ Rate Limit │
│  └─ Routing    │
└───┬────────────┘
    ├──────┬──────┬──────┐
    ↓      ↓      ↓      ↓
 [UserSvc][ProdSvc][OrderSvc][PaymentSvc]
```

**Benefits**:
- Single entry point
- Authentication/authorization
- Rate limiting
- Request routing
- Response aggregation

### Service Discovery

```
How services find each other:

1. Client-side Discovery:
   Service → Query Registry → Get Service IPs → Call Service

2. Server-side Discovery:
   Service → Call Load Balancer → LB queries Registry → Route to Service

Tools: Consul, Eureka, Zookeeper
```

---

## Message Queues

### Why Use Message Queues?

```
Without Queue (Synchronous):
User uploads photo → Wait for processing → Display result
Problem: User waits, system overloaded

With Queue (Asynchronous):
User uploads photo → Queue job → Immediate response
                         ↓
                   Worker processes
                         ↓
                   Update status
```

### Message Queue Patterns

#### 1. Point-to-Point (Queue)

```
Producer → [Queue] → Single Consumer

Use case: Task distribution (multiple workers compete for tasks)
Example: Email sending queue
```

#### 2. Publish-Subscribe (Topic)

```
Publisher → [Topic] → Subscriber 1
                   → Subscriber 2
                   → Subscriber 3

Use case: Event notification (all subscribers receive message)
Example: Order created → Notify inventory, payment, shipping
```

### Popular Message Queues

```
1. RabbitMQ:
   - Flexible routing
   - Multiple protocols
   - Good for complex workflows

2. Apache Kafka:
   - High throughput (millions of messages/sec)
   - Persistent log
   - Good for: Event streaming, log aggregation

3. Amazon SQS:
   - Managed service
   - Simple
   - Good for: AWS-based systems

4. Redis (Pub/Sub):
   - In-memory, fast
   - Simple
   - Good for: Real-time notifications
```

### Message Queue Guarantees

```
1. At-most-once:
   - Message may be lost
   - No duplicates
   - Fast, unreliable

2. At-least-once:
   - Message guaranteed delivery
   - May have duplicates
   - Need idempotent processing

3. Exactly-once:
   - Message delivered once
   - Complex, slower
   - Required for critical systems (payments)
```

---

## CDN & Storage

### Content Delivery Network (CDN)

```
Without CDN:
User in Tokyo → Request to US Server → High latency!

With CDN:
User in Tokyo → Request to Tokyo CDN Edge → Low latency!
                         ↓ (cache miss)
                    Origin Server (US)
```

**How it works**:
1. User requests `example.com/logo.png`
2. DNS routes to nearest CDN edge server
3. Edge checks cache:
   - **Hit**: Return cached content
   - **Miss**: Fetch from origin, cache, return

**Use Cases**:
- Images, videos, CSS, JavaScript
- Static website hosting
- API responses (with cache headers)

**Popular CDNs**: Cloudflare, Akamai, AWS CloudFront, Fastly

### Object Storage vs Block Storage vs File Storage

```
1. Object Storage (S3, GCS):
   - Stores files as objects with metadata
   - Flat structure (no hierarchy)
   - Highly scalable
   - Use: Media files, backups, archives

2. Block Storage (EBS, SAN):
   - Raw storage blocks
   - Low-level access
   - Use: Databases, VMs

3. File Storage (EFS, NFS):
   - Hierarchical file system
   - Shared access
   - Use: Shared app data, home directories
```

---

## Common Design Patterns

### 1. Rate Limiting

**Why**: Prevent abuse, ensure fair usage, protect resources.

#### Token Bucket Algorithm

```python
class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate  # tokens per second
        self.last_refill = time.now()

    def allow_request(self):
        self._refill()

        if self.tokens >= 1:
            self.tokens -= 1
            return True  # Allow

        return False  # Deny

    def _refill(self):
        now = time.now()
        elapsed = now - self.last_refill
        tokens_to_add = elapsed * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + tokens_to_add)
        self.last_refill = now
```

**Other Algorithms**:
- **Fixed Window**: 100 requests per minute (resets at minute boundary)
- **Sliding Window**: 100 requests in any 60-second window
- **Leaky Bucket**: Smooth rate limiting

### 2. Circuit Breaker

**Why**: Prevent cascading failures when a service is down.

```python
class CircuitBreaker:
    def __init__(self, failure_threshold, timeout):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN
        self.timeout = timeout

    def call(self, func):
        if self.state == "OPEN":
            if time_since_open > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise Exception("Circuit is OPEN")

        try:
            result = func()
            self.on_success()
            return result
        except:
            self.on_failure()
            raise

    def on_success(self):
        self.failure_count = 0
        self.state = "CLOSED"

    def on_failure(self):
        self.failure_count += 1
        if self.failure_count >= self.failure_threshold:
            self.state = "OPEN"
```

**States**:
- **CLOSED**: Normal operation
- **OPEN**: All requests fail fast
- **HALF_OPEN**: Try one request to test recovery

### 3. Retry with Exponential Backoff

```python
def call_with_retry(func, max_retries=3):
    for attempt in range(max_retries):
        try:
            return func()
        except Exception as e:
            if attempt == max_retries - 1:
                raise

            wait_time = (2 ** attempt) + random.uniform(0, 1)  # Exponential + jitter
            time.sleep(wait_time)
```

**Why jitter?**: Prevents thundering herd (all clients retrying simultaneously).

### 4. Saga Pattern (Distributed Transactions)

**Problem**: No ACID transactions across microservices.

**Solution**: Break into local transactions with compensating actions.

```
Order Saga:
1. Create Order → SUCCESS
2. Reserve Inventory → SUCCESS
3. Charge Payment → FAILURE
4. Release Inventory (compensating action)
5. Cancel Order (compensating action)
```

**Types**:
- **Choreography**: Each service publishes events
- **Orchestration**: Central coordinator manages saga

### 5. CQRS (Command Query Responsibility Segregation)

```
Traditional:
Single model for reads and writes

CQRS:
Write Model (Command): Optimized for writes
  ↓ (event)
Read Model (Query): Optimized for reads (denormalized)

Example:
Write: Normalized SQL database
Read: Denormalized Elasticsearch index
```

**Use Case**: High read/write ratio, different optimization needs.

---

## Real-World System Designs

### 1. URL Shortener (like bit.ly)

#### Requirements
```
Functional:
- Given long URL, generate short URL
- Redirect short URL to long URL
- Optional: Custom aliases, analytics

Non-Functional:
- 100M new URLs/day
- Read-heavy (100:1 read/write ratio)
- Low latency (<100ms)
- High availability
```

#### API Design
```
POST /api/shorten
Request: { "longUrl": "https://example.com/very/long/url" }
Response: { "shortUrl": "https://short.ly/abc123" }

GET /abc123
Response: 302 Redirect to long URL
```

#### High-Level Design
```
[Client] → [Load Balancer] → [Web Servers] → [Cache (Redis)]
                                    ↓              ↓
                              [Database (SQL)]  [Analytics DB]
```

#### Database Schema
```sql
CREATE TABLE urls (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    long_url TEXT NOT NULL,
    user_id BIGINT,
    created_at TIMESTAMP,
    expires_at TIMESTAMP,
    INDEX idx_short_code (short_code)
);

CREATE TABLE analytics (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    short_code VARCHAR(10),
    accessed_at TIMESTAMP,
    ip_address VARCHAR(45),
    user_agent TEXT
);
```

#### Short URL Generation

**Approach 1: Hash-based**
```python
import hashlib

def generate_short_code(long_url):
    hash = hashlib.md5(long_url.encode()).hexdigest()
    short_code = base62_encode(hash[:8])  # First 8 chars
    return short_code
```
**Pros**: Fast
**Cons**: Collisions possible, need collision handling

**Approach 2: Counter-based (Better!)**
```python
def generate_short_code(id):
    # Convert ID to base62 (0-9, a-z, A-Z)
    return base62_encode(id)

# ID=1 → "1"
# ID=62 → "10"
# ID=1000000 → "4c92"
```
**Pros**: No collisions, short codes
**Cons**: Sequential (predictable)

**Solution**: Use distributed counter (Zookeeper, Redis INCR, or DB AUTO_INCREMENT)

#### Handling Scale
```
1. Cache hot URLs in Redis (20% of URLs get 80% traffic)
2. Shard database by short_code hash
3. Use read replicas for redirects
4. CDN for redirect responses (with short TTL)
5. Rate limiting per user
```

#### Capacity Estimation
```
Storage:
- 100M URLs/day * 365 days * 5 years = 180B URLs
- Each URL = 500 bytes
- Total = 90 TB (manageable with sharding)

Cache:
- 20% of daily traffic = 20M unique URLs
- 20M * 500 bytes = 10 GB (easy!)

QPS:
- Write: 100M / 86400 ≈ 1200 QPS
- Read: 1200 * 100 = 120K QPS
```

---

### 2. Design Twitter/X

#### Requirements
```
Functional:
- Post tweets (280 characters)
- Follow/unfollow users
- Timeline (home feed, user feed)
- Likes, retweets

Non-Functional:
- 300M DAU
- 200M tweets/day
- Average user follows 200 people
- Read-heavy (timeline >> posting)
```

#### API Design
```
POST /api/tweets
POST /api/follow/{user_id}
GET /api/timeline/home?limit=20
GET /api/timeline/user/{user_id}?limit=20
POST /api/tweets/{tweet_id}/like
```

#### Database Schema
```sql
-- Users
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100),
    created_at TIMESTAMP
);

-- Tweets
CREATE TABLE tweets (
    tweet_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    content VARCHAR(280),
    created_at TIMESTAMP,
    INDEX idx_user_created (user_id, created_at DESC)
);

-- Follows
CREATE TABLE follows (
    follower_id BIGINT,
    followee_id BIGINT,
    created_at TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id),
    INDEX idx_follower (follower_id),
    INDEX idx_followee (followee_id)
);

-- Likes
CREATE TABLE likes (
    user_id BIGINT,
    tweet_id BIGINT,
    created_at TIMESTAMP,
    PRIMARY KEY (user_id, tweet_id)
);
```

#### Timeline Generation (CRITICAL!)

**Approach 1: Pull Model (Fan-out on Read)**
```python
def get_home_timeline(user_id, limit=20):
    # 1. Get list of followees
    followees = db.query("SELECT followee_id FROM follows WHERE follower_id = ?", user_id)

    # 2. Get recent tweets from all followees
    tweets = db.query("""
        SELECT * FROM tweets
        WHERE user_id IN (?)
        ORDER BY created_at DESC
        LIMIT ?
    """, followees, limit)

    return tweets
```
**Pros**: Simple, no storage overhead
**Cons**: Slow for users following many people, expensive query

**Approach 2: Push Model (Fan-out on Write)**
```python
def post_tweet(user_id, content):
    # 1. Create tweet
    tweet_id = db.insert("tweets", user_id, content)

    # 2. Get all followers
    followers = db.query("SELECT follower_id FROM follows WHERE followee_id = ?", user_id)

    # 3. Push to all followers' timelines (Redis)
    for follower_id in followers:
        cache.lpush(f"timeline:{follower_id}", tweet_id)
        cache.ltrim(f"timeline:{follower_id}", 0, 999)  # Keep latest 1000

def get_home_timeline(user_id, limit=20):
    # Just read from pre-computed timeline
    tweet_ids = cache.lrange(f"timeline:{user_id}", 0, limit-1)
    tweets = db.query("SELECT * FROM tweets WHERE tweet_id IN (?)", tweet_ids)
    return tweets
```
**Pros**: Fast reads (pre-computed)
**Cons**: Slow writes (fan-out to millions for celebrities), huge storage

**Hybrid Approach (Twitter's actual solution!)**
```python
# Regular users: Push model (fan-out on write)
# Celebrities (>1M followers): Pull model (fan-out on read)

def post_tweet(user_id, content):
    tweet_id = db.insert("tweets", user_id, content)

    if get_follower_count(user_id) < 1_000_000:
        # Push to followers' timelines
        fan_out_to_followers(user_id, tweet_id)
    else:
        # Celebrity - do nothing (pull at read time)
        pass

def get_home_timeline(user_id, limit=20):
    # 1. Get pre-computed timeline (push)
    timeline = cache.lrange(f"timeline:{user_id}", 0, limit*2)

    # 2. Get tweets from celebrities (pull)
    celebrities = get_followed_celebrities(user_id)
    celebrity_tweets = get_recent_tweets(celebrities, limit)

    # 3. Merge and sort
    merged = merge_sort(timeline, celebrity_tweets)
    return merged[:limit]
```

#### Sharding Strategy
```
1. Tweets: Shard by tweet_id (hash)
2. Users: Shard by user_id (hash)
3. Timeline cache: Shard by user_id (hash)
4. Follows: Shard by follower_id (for reads)
```

#### Optimizations
```
1. Cache hot tweets (trending) in Redis
2. CDN for media (images, videos)
3. Timeline cache expiry: 24 hours
4. Lazy load older tweets (pagination)
5. Denormalize tweet data (include user info)
```

---

### 3. Design Netflix/YouTube (Video Streaming)

#### Requirements
```
Functional:
- Upload videos
- Stream videos
- Search videos
- Recommendations

Non-Functional:
- 100M DAU
- 1B videos
- Smooth playback (no buffering)
- Support multiple resolutions (360p, 720p, 1080p, 4K)
```

#### High-Level Architecture
```
Upload Flow:
User → [Upload Service] → [Object Storage (S3)]
                              ↓
                    [Transcoding Service]
                    (Multiple resolutions)
                              ↓
                    [CDN (CloudFront)]

Streaming Flow:
User → [CDN Edge Server] → Chunk delivery (HLS/DASH)
           ↓ (cache miss)
      [Origin Server]
```

#### Video Processing Pipeline
```
1. Upload: User uploads video.mp4
2. Storage: Store in S3
3. Transcoding (Parallel):
   ├─ 360p (Mobile)
   ├─ 720p (HD)
   ├─ 1080p (Full HD)
   └─ 4K (Ultra HD)
4. Chunk into segments:
   video_360p_0.ts (10 sec)
   video_360p_1.ts (10 sec)
   ...
5. Generate manifest:
   playlist.m3u8 (HLS) or manifest.mpd (DASH)
6. Upload to CDN
```

#### Adaptive Bitrate Streaming (ABR)
```
Client measures bandwidth:
- High bandwidth → Request 4K chunks
- Low bandwidth → Switch to 720p chunks
- Very low → Switch to 360p

Manifest file (playlist.m3u8):
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1400000,RESOLUTION=1280x720
720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1920x1080
1080p/playlist.m3u8
```

#### Database Schema
```sql
CREATE TABLE videos (
    video_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    title VARCHAR(200),
    description TEXT,
    upload_date TIMESTAMP,
    view_count BIGINT,
    duration INT,  -- seconds
    status VARCHAR(20),  -- 'processing', 'ready'
    INDEX idx_user_upload (user_id, upload_date DESC)
);

CREATE TABLE video_files (
    file_id BIGINT PRIMARY KEY,
    video_id BIGINT,
    resolution VARCHAR(10),  -- '360p', '720p', etc.
    cdn_url VARCHAR(500),
    file_size BIGINT
);

CREATE TABLE views (
    video_id BIGINT,
    user_id BIGINT,
    watched_at TIMESTAMP,
    watch_duration INT,  -- seconds watched
    INDEX idx_video_views (video_id, watched_at)
);
```

#### Recommendations Algorithm (Simplified)
```
1. Collaborative Filtering:
   Users who watched video A also watched video B

2. Content-based:
   Similar tags, categories, descriptions

3. Trending:
   High view velocity (views in last 24 hours)

4. Personalized:
   Based on watch history, likes

Implementation:
- Offline batch processing (Spark/Hadoop)
- Pre-compute recommendations daily
- Store in Redis/DynamoDB for fast access
```

#### Capacity Estimation
```
Storage:
- 1B videos * average 5GB = 5 Exabytes (!)
- With 4 resolutions = 20 EB
- Solution: Tiered storage (hot → SSD, cold → S3 Glacier)

Bandwidth:
- 100M DAU * 2 hours/day * 5 Mbps (avg) = 1.25 Petabits/sec
- Solution: CDN with edge caching (90% hit rate)

Transcoding:
- 500K new videos/day
- Each video takes 2x duration to transcode
- Need: Massive compute cluster (EC2 spot instances)
```

---

### 4. Design Instagram

#### Requirements
```
Functional:
- Upload photos
- Follow users
- Feed (photos from followed users)
- Like, comment

Non-Functional:
- 500M DAU
- 100M photos/day
- Read-heavy (view >> upload)
- Low latency for feed
```

#### Database Schema
```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    profile_pic_url VARCHAR(500),
    created_at TIMESTAMP
);

CREATE TABLE photos (
    photo_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    image_url VARCHAR(500),
    caption VARCHAR(2000),
    created_at TIMESTAMP,
    INDEX idx_user_created (user_id, created_at DESC)
);

CREATE TABLE follows (
    follower_id BIGINT,
    followee_id BIGINT,
    created_at TIMESTAMP,
    PRIMARY KEY (follower_id, followee_id)
);

CREATE TABLE likes (
    user_id BIGINT,
    photo_id BIGINT,
    created_at TIMESTAMP,
    PRIMARY KEY (user_id, photo_id)
);
```

#### Photo Storage
```
1. User uploads photo
2. Resize to multiple sizes:
   ├─ Thumbnail: 150x150
   ├─ Mobile: 640x640
   └─ Desktop: 1080x1080
3. Store in S3
4. Store metadata in database
5. Serve via CDN (CloudFront)
```

#### Feed Generation (Same as Twitter)
```
Hybrid Push/Pull model:
- Regular users: Fan-out on write
- Celebrities: Fan-out on read
```

#### Sharding
```
1. Photos: Shard by photo_id
   - Shard key: hash(photo_id) % num_shards

2. Feed: Shard by user_id
   - Each user's feed in Redis

3. Follows: Shard by follower_id
```

---

### 5. Design WhatsApp/Messenger

#### Requirements
```
Functional:
- One-on-one chat
- Group chat
- Online/offline status
- Message delivery receipts (sent, delivered, read)

Non-Functional:
- 1B users
- 50B messages/day
- Low latency (<100ms)
- High availability
```

#### Architecture
```
[Client] ↔ [WebSocket Server] ↔ [Message Queue] → [Storage]
                                      ↓
                              [Push Notification]
```

#### Message Flow
```
1. User A sends message to User B
2. Client → WebSocket Server
3. Server checks if User B is online:
   - Online: Push via WebSocket
   - Offline: Queue for delivery + Push notification
4. Store message in database
5. Send delivery receipt to User A
6. When User B reads: Send read receipt to User A
```

#### Database Schema
```sql
CREATE TABLE messages (
    message_id BIGINT PRIMARY KEY,
    sender_id BIGINT,
    receiver_id BIGINT,
    content TEXT,
    created_at TIMESTAMP,
    delivered_at TIMESTAMP,
    read_at TIMESTAMP,
    INDEX idx_conversation (sender_id, receiver_id, created_at),
    INDEX idx_receiver (receiver_id, created_at)
);

-- Optimize: Shard by conversation_id = hash(min(user_a, user_b), max(user_a, user_b))

CREATE TABLE group_messages (
    message_id BIGINT PRIMARY KEY,
    group_id BIGINT,
    sender_id BIGINT,
    content TEXT,
    created_at TIMESTAMP
);

CREATE TABLE group_members (
    group_id BIGINT,
    user_id BIGINT,
    joined_at TIMESTAMP,
    PRIMARY KEY (group_id, user_id)
);
```

#### WebSocket vs Long Polling
```
WebSocket (Preferred):
- Persistent bidirectional connection
- Low latency
- Efficient

Long Polling (Fallback):
- Client polls every N seconds
- Higher latency
- More server load
```

#### Online Status
```
1. User opens app → Send "online" to server
2. Server updates Redis: SET user:{id}:status "online" EX 60
3. Client sends heartbeat every 30 seconds
4. If no heartbeat: Redis key expires → "offline"

Broadcast to friends:
- When status changes, notify all friends via WebSocket
- Optimization: Only notify if friend is online
```

#### Group Chat
```
Challenge: Sending to 1000 members
Solution:
1. User sends message
2. Server stores in DB
3. Server publishes to message queue
4. Workers fan out to online members
5. Store in offline queue for offline members
```

#### Message Encryption (End-to-End)
```
1. Each user has public/private key pair
2. Sender encrypts message with receiver's public key
3. Server relays encrypted message (cannot read!)
4. Receiver decrypts with private key

Keys never leave device!
```

---

## Trade-offs & Considerations

### 1. Consistency vs Availability (CAP)

```
Scenario: Banking system
- Choose: Consistency (CP)
- Reason: Cannot show incorrect balance

Scenario: Social media likes
- Choose: Availability (AP)
- Reason: Okay if like count is stale
```

### 2. SQL vs NoSQL

```
Choose SQL when:
- Complex queries with JOINs
- ACID required
- Structured data

Choose NoSQL when:
- Massive scale
- Simple queries
- Flexible schema
```

### 3. Normalization vs Denormalization

```
Normalize when:
- Write-heavy workload
- Storage is expensive
- Data integrity critical

Denormalize when:
- Read-heavy workload
- Performance critical
- Acceptable to duplicate data
```

### 4. Monolith vs Microservices

```
Start with Monolith when:
- Small team
- Unclear requirements
- MVP/prototype

Migrate to Microservices when:
- Large team (>20 engineers)
- Clear service boundaries
- Need independent scaling
```

### 5. Synchronous vs Asynchronous

```
Synchronous when:
- Need immediate response
- Simple workflow
- Low latency required

Asynchronous when:
- Long-running tasks
- Fan-out scenarios
- Fault tolerance needed
```

---

## Interview Tips

### Do's

✓ **Clarify requirements first** - Don't jump into design
✓ **Start simple** - Begin with single server, then scale
✓ **Think out loud** - Explain your reasoning
✓ **Draw diagrams** - Visual communication is key
✓ **Discuss trade-offs** - No perfect solution exists
✓ **Ask questions** - Show you're thinking critically
✓ **Consider edge cases** - What if X fails?
✓ **Know the numbers** - Latency, QPS, storage calculations
✓ **Be honest** - Say "I don't know" if you don't

### Don'ts

✗ Don't over-engineer - Start simple
✗ Don't ignore constraints - Respect requirements
✗ Don't memorize solutions - Understand principles
✗ Don't stay silent - Communicate constantly
✗ Don't assume - Clarify ambiguities
✗ Don't skip estimation - Back-of-envelope is critical

### Key Numbers to Remember

```
Latency:
- L1 cache: 0.5 ns
- L2 cache: 7 ns
- RAM: 100 ns
- SSD: 16,000 ns (16 µs)
- HDD: 2,000,000 ns (2 ms)
- Network (same datacenter): 500,000 ns (0.5 ms)
- Network (cross-continent): 150,000,000 ns (150 ms)

QPS:
- 1 user/sec = 1 QPS
- 1K users/sec = 1K QPS
- 1M users/sec = 1M QPS (very high!)

Storage:
- 1 KB = 1,000 bytes
- 1 MB = 1,000 KB
- 1 GB = 1,000 MB
- 1 TB = 1,000 GB
- 1 PB = 1,000 TB

Typical server:
- 32 GB RAM
- 8 cores
- 1-10 Gbps network
```

### Common Mistakes

```
1. Not asking clarifying questions
2. Jumping to implementation details too quickly
3. Ignoring non-functional requirements
4. Not discussing trade-offs
5. Over-complicating the design
6. Forgetting about monitoring/logging
7. Not considering failure scenarios
8. Skipping capacity estimation
```

### Sample Questions to Ask

```
Functional:
- What are the core features?
- What's the priority (MVP vs nice-to-have)?
- Any specific workflows to support?

Non-Functional:
- How many users (DAU/MAU)?
- What's the expected traffic pattern?
- Read vs write ratio?
- Latency requirements?
- Availability requirements (SLA)?
- Data consistency requirements?
- Data retention policy?
- Geographic distribution?
- Budget constraints?
```

### How to Practice

```
1. Read system design blogs:
   - High Scalability
   - Engineering blogs (Netflix, Uber, Airbnb)

2. Study real systems:
   - How does Twitter work?
   - How does Netflix stream videos?

3. Practice with friends:
   - Mock interviews
   - Explain designs out loud

4. Build projects:
   - Implement simplified versions
   - Understand trade-offs firsthand

5. Review fundamentals:
   - Databases, caching, load balancing
   - Networking, distributed systems
```

---

## Additional Resources

### Books
- **"Designing Data-Intensive Applications"** by Martin Kleppmann (Bible of distributed systems)
- **"System Design Interview"** by Alex Xu (Interview-focused)
- **"Designing Distributed Systems"** by Brendan Burns

### Websites
- **High Scalability** (highscalability.com)
- **System Design Primer** (GitHub)
- **Engineering blogs**: Netflix, Uber, Airbnb, LinkedIn, Twitter

### YouTube Channels
- **Gaurav Sen** (System Design)
- **Tech Dummies** (Narendra L)
- **Success in Tech** (Clement Mihailescu)

---

## Final Checklist

Before the interview:
- [ ] Review CAP theorem, ACID, BASE
- [ ] Practice back-of-envelope calculations
- [ ] Study 5-10 common designs
- [ ] Understand trade-offs
- [ ] Practice drawing diagrams
- [ ] Review load balancing, caching, sharding
- [ ] Prepare questions to ask

During the interview:
- [ ] Clarify requirements (5-10 min)
- [ ] Back-of-envelope estimation (5 min)
- [ ] High-level design (10-15 min)
- [ ] Deep dive (15-20 min)
- [ ] Discuss trade-offs (5 min)
- [ ] Handle edge cases (5 min)

Good luck with your system design interviews!
