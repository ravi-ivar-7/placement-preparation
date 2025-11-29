# Rate Limiter System Design Guide

## Table of Contents
1. [Problem Statement](#problem-statement)
2. [Requirements](#requirements)
3. [Rate Limiting Algorithms](#rate-limiting-algorithms)
4. [System Architecture](#system-architecture)
5. [Database Design](#database-design)
6. [Implementation Details](#implementation-details)
7. [Trade-offs and Considerations](#trade-offs-and-considerations)
8. [Interview Tips](#interview-tips)

---

## Problem Statement

Design a rate limiter that restricts the number of requests a client can make to an API within a specified time window. The system should prevent abuse, ensure fair usage, and protect backend services from being overwhelmed.

### Common Use Cases
- API throttling (e.g., Twitter API: 300 requests per 15 minutes)
- DDoS attack prevention
- Cost control (limiting expensive operations)
- Resource sharing fairness

---

## Requirements

### Functional Requirements
1. **Limit requests** based on configurable rules (e.g., 100 requests per minute)
2. **Support multiple rate limit tiers** (free, premium, enterprise)
3. **Support different granularities**: user-level, IP-level, API-level
4. **Return clear feedback** when limit is exceeded (HTTP 429)
5. **Configurable** rules without code changes

### Non-Functional Requirements
1. **Low latency** - minimal overhead (< 10ms)
2. **High availability** - 99.99% uptime
3. **Scalability** - handle millions of requests per second
4. **Distributed** - work across multiple servers
5. **Fault tolerance** - graceful degradation
6. **Accurate** - avoid over-limiting or under-limiting

### Extended Requirements
- Rate limit by different attributes (user ID, IP, API key, region)
- Analytics and monitoring
- Dynamic rule updates
- Allowlisting/denylisting

---

## Rate Limiting Algorithms

### 1. Token Bucket Algorithm ⭐ (Most Popular)

**How it works:**
- Bucket has a maximum capacity of tokens
- Tokens are added at a fixed rate
- Each request consumes 1 token
- If no tokens available, request is rejected

```
Bucket Capacity: 10 tokens
Refill Rate: 5 tokens/second

Time  | Tokens | Request | Result
------|--------|---------|--------
0s    | 10     | 3 req   | ✓ (7 left)
1s    | 10     | 0 req   | (refilled to 10)
2s    | 10     | 12 req  | ✗ (only 10 available)
```

**Pros:**
- Memory efficient (only need to store count and timestamp)
- Smooth out bursts
- Simple to implement

**Cons:**
- Can allow bursts up to bucket capacity
- Tuning bucket size and refill rate requires care

**Implementation:**
```cpp
#include <chrono>
#include <algorithm>

class TokenBucket {
private:
    int capacity;
    double tokens;
    double refill_rate;  // tokens per second
    std::chrono::steady_clock::time_point last_refill;

    void refill() {
        auto now = std::chrono::steady_clock::now();
        auto elapsed = std::chrono::duration<double>(now - last_refill).count();
        double tokens_to_add = elapsed * refill_rate;
        tokens = std::min(static_cast<double>(capacity), tokens + tokens_to_add);
        last_refill = now;
    }

public:
    TokenBucket(int cap, double rate)
        : capacity(cap), tokens(cap), refill_rate(rate),
          last_refill(std::chrono::steady_clock::now()) {}

    bool allowRequest(int tokens_requested = 1) {
        refill();
        if (tokens >= tokens_requested) {
            tokens -= tokens_requested;
            return true;
        }
        return false;
    }
};
```

---

### 2. Leaky Bucket Algorithm

**How it works:**
- Requests enter a queue (bucket)
- Requests processed at a fixed rate
- If queue is full, new requests are rejected

```
Queue Size: 10
Process Rate: 2 requests/second

Similar to token bucket but processes at fixed rate
Good for smoothing traffic spikes
```

**Pros:**
- Constant output rate (smooth traffic)
- Simple conceptually

**Cons:**
- Recent requests can be penalized by old requests in queue
- Not memory efficient for high traffic
- Can add latency (queuing delay)

---

### 3. Fixed Window Counter

**How it works:**
- Divide time into fixed windows (e.g., 1-minute chunks)
- Count requests in current window
- Reset counter at window boundary

```
Limit: 100 requests/minute

Window    | Time Range  | Count
----------|-------------|------
Window 1  | 10:00-10:01 | 95
Window 2  | 10:01-10:02 | 102 (2 rejected)
```

**Pros:**
- Very simple to implement
- Memory efficient
- Easy to understand

**Cons:**
- **Boundary issue**: Can allow 2x limit at window edges
  - 100 requests at 10:00:59
  - 100 requests at 10:01:00
  - = 200 requests in 2 seconds!

**Implementation:**
```cpp
#include <unordered_map>
#include <string>
#include <chrono>

class FixedWindow {
private:
    int limit;
    int window_size;  // in seconds
    std::unordered_map<std::string, int> counter;

public:
    FixedWindow(int lim, int win_size)
        : limit(lim), window_size(win_size) {}

    bool allowRequest(const std::string& user_id) {
        auto now = std::chrono::system_clock::now();
        auto timestamp = std::chrono::duration_cast<std::chrono::seconds>(
            now.time_since_epoch()).count();

        long long window = timestamp / window_size;
        std::string key = user_id + ":" + std::to_string(window);

        int count = counter[key];
        if (count < limit) {
            counter[key] = count + 1;
            return true;
        }
        return false;
    }
};
```

---

### 4. Sliding Window Log ⭐

**How it works:**
- Store timestamp of each request
- Count requests in last N seconds
- Remove old requests outside window

```
Limit: 5 requests/minute
Current time: 60s

Request times: [10s, 25s, 40s, 50s, 55s]
All within last 60s → 5 requests
New request at 61s → Check [25s, 40s, 50s, 55s, 61s] → allowed
```

**Pros:**
- Very accurate
- No boundary issues

**Cons:**
- Memory intensive (store all request timestamps)
- Expensive for high traffic (need to scan and cleanup)

**Implementation:**
```cpp
#include <unordered_map>
#include <deque>
#include <string>
#include <chrono>

class SlidingWindowLog {
private:
    int limit;
    int window_size;  // in seconds
    std::unordered_map<std::string, std::deque<double>> logs;

public:
    SlidingWindowLog(int lim, int win_size)
        : limit(lim), window_size(win_size) {}

    bool allowRequest(const std::string& user_id) {
        auto now = std::chrono::system_clock::now();
        double timestamp = std::chrono::duration<double>(
            now.time_since_epoch()).count();

        // Remove old timestamps
        auto& user_logs = logs[user_id];
        while (!user_logs.empty() &&
               user_logs.front() <= timestamp - window_size) {
            user_logs.pop_front();
        }

        if (user_logs.size() < limit) {
            user_logs.push_back(timestamp);
            return true;
        }
        return false;
    }
};
```

---

### 5. Sliding Window Counter ⭐ (Best Hybrid)

**How it works:**
- Combine fixed window counter with sliding window
- Use weighted average of current and previous window

```
Limit: 100 requests/minute
Previous window (10:00-10:01): 80 requests
Current window (10:01-10:02): 30 requests
Current time: 10:01:30 (30s into current window)

Estimated requests in last 60s:
= Previous * (1 - elapsed%) + Current
= 80 * 50% + 30
= 40 + 30 = 70 requests ✓ allowed
```

**Formula:**
```
Rate = Current_Count + Previous_Count * (1 - Elapsed% of current window)
```

**Pros:**
- Memory efficient (only 2 counters)
- Smooth rate limiting
- Mitigates boundary issues
- Good approximation

**Cons:**
- Not 100% accurate (approximation)
- Slightly more complex logic

**Implementation:**
```cpp
#include <unordered_map>
#include <map>
#include <string>
#include <chrono>

class SlidingWindowCounter {
private:
    int limit;
    int window_size;  // in seconds
    std::unordered_map<std::string, std::map<long long, int>> windows;

public:
    SlidingWindowCounter(int lim, int win_size)
        : limit(lim), window_size(win_size) {}

    bool allowRequest(const std::string& user_id) {
        auto now = std::chrono::system_clock::now();
        double now_ts = std::chrono::duration<double>(
            now.time_since_epoch()).count();

        long long current_window = (static_cast<long long>(now_ts) / window_size)
                                   * window_size;
        long long previous_window = current_window - window_size;

        auto& user_windows = windows[user_id];
        int current_count = user_windows[current_window];
        int previous_count = user_windows[previous_window];

        // Calculate weighted rate
        double elapsed_in_current = now_ts - current_window;
        double weight = (window_size - elapsed_in_current) / window_size;
        double estimated_count = current_count + previous_count * weight;

        if (estimated_count < limit) {
            user_windows[current_window] = current_count + 1;

            // Cleanup old windows
            auto it = user_windows.begin();
            while (it != user_windows.end()) {
                if (it->first < previous_window) {
                    it = user_windows.erase(it);
                } else {
                    ++it;
                }
            }
            return true;
        }
        return false;
    }
};
```

---

## System Architecture

### High-Level Design

```
┌─────────┐
│ Client  │
└────┬────┘
     │
     ▼
┌─────────────────┐
│  Load Balancer  │
└────┬────────────┘
     │
     ▼
┌──────────────────────┐
│  API Gateway         │
│  ┌────────────────┐  │
│  │ Rate Limiter   │──┼──► Redis Cluster
│  │   Middleware   │  │    (Centralized Counter)
│  └────────────────┘  │
└────┬─────────────────┘
     │
     ▼
┌──────────────────────┐
│  Backend Services    │
└──────────────────────┘
```

### Component Design

#### 1. Rate Limiter Service (Middleware)
- Intercepts all incoming requests
- Checks rate limit before forwarding
- Returns 429 Too Many Requests if exceeded

#### 2. Redis Cluster (State Storage)
- Stores counters/tokens for each user/IP
- Fast in-memory operations
- Supports distributed deployment
- Built-in expiration (TTL)

#### 3. Rules Engine
- Stores rate limit configurations
- Different limits for different tiers
- Can be stored in database or config service

---

## Database Design

### Option 1: Redis (Recommended)

**For Token Bucket:**
```
Key: rate_limit:{user_id}:{api_endpoint}
Value: {
    "tokens": 95,
    "last_refill": 1634567890
}
TTL: window_size
```

**For Fixed Window:**
```
Key: rate_limit:{user_id}:{window_start_time}
Value: count (integer)
TTL: window_size

Commands:
INCR rate_limit:user123:1634567800
EXPIRE rate_limit:user123:1634567800 60
```

**For Sliding Window:**
```
Key: rate_limit:{user_id}
Type: Sorted Set
Members: request_id
Scores: timestamp

Commands:
ZADD rate_limit:user123 1634567890 req-123
ZREMRANGEBYSCORE rate_limit:user123 0 (now - window)
ZCARD rate_limit:user123
```

### Option 2: Database Table (Backup/Analytics)

```sql
CREATE TABLE rate_limits (
    user_id VARCHAR(255),
    api_endpoint VARCHAR(255),
    window_start TIMESTAMP,
    request_count INT,
    PRIMARY KEY (user_id, api_endpoint, window_start),
    INDEX idx_window (window_start)
);
```

---

## Implementation Details

### Redis Implementation with Token Bucket

```cpp
#include <hiredis/hiredis.h>
#include <string>
#include <chrono>

class DistributedRateLimiter {
private:
    redisContext* redis;
    int capacity;
    double refill_rate;

    const char* lua_script = R"(
        local key = KEYS[1]
        local capacity = tonumber(ARGV[1])
        local refill_rate = tonumber(ARGV[2])
        local tokens_requested = tonumber(ARGV[3])
        local now = tonumber(ARGV[4])

        local bucket = redis.call('HGETALL', key)
        local tokens, last_refill

        if #bucket == 0 then
            tokens = capacity
            last_refill = now
        else
            tokens = tonumber(bucket[2])
            last_refill = tonumber(bucket[4])
        end

        -- Refill tokens
        local elapsed = now - last_refill
        local tokens_to_add = elapsed * refill_rate
        tokens = math.min(capacity, tokens + tokens_to_add)

        if tokens >= tokens_requested then
            tokens = tokens - tokens_requested
            redis.call('HSET', key, 'tokens', tokens, 'last_refill', now)
            redis.call('EXPIRE', key, 3600)
            return 1
        else
            return 0
        end
    )";

public:
    DistributedRateLimiter(redisContext* ctx, int cap, double rate)
        : redis(ctx), capacity(cap), refill_rate(rate) {}

    bool allowRequest(const std::string& user_id, int tokens = 1) {
        std::string key = "rate_limit:" + user_id;

        auto now = std::chrono::system_clock::now();
        double timestamp = std::chrono::duration<double>(
            now.time_since_epoch()).count();

        redisReply* reply = (redisReply*)redisCommand(redis,
            "EVAL %s 1 %s %d %f %d %f",
            lua_script,
            key.c_str(),
            capacity,
            refill_rate,
            tokens,
            timestamp
        );

        bool allowed = false;
        if (reply && reply->type == REDIS_REPLY_INTEGER) {
            allowed = (reply->integer == 1);
        }

        freeReplyObject(reply);
        return allowed;
    }
};
```

### API Gateway Middleware (C++ Example with Crow Framework)

```cpp
#include <crow.h>
#include <hiredis/hiredis.h>
#include <string>
#include <unordered_map>

class RateLimitMiddleware {
private:
    redisContext* redis;

    int getUserLimit(const std::string& tier) {
        static std::unordered_map<std::string, int> limits = {
            {"free", 100},
            {"premium", 1000},
            {"enterprise", 10000}
        };

        auto it = limits.find(tier);
        return (it != limits.end()) ? it->second : limits["free"];
    }

public:
    RateLimitMiddleware(redisContext* ctx) : redis(ctx) {}

    struct context {};

    void before_handle(crow::request& req, crow::response& res, context& ctx) {
        std::string userId = req.get_header_value("User-ID");
        if (userId.empty()) {
            userId = req.remote_ip_address;
        }

        std::string key = "rate_limit:" + userId;
        std::string tier = req.get_header_value("User-Tier");
        int limit = getUserLimit(tier.empty() ? "free" : tier);
        int window = 60;  // 60 seconds

        try {
            // Increment counter
            redisReply* incr_reply = (redisReply*)redisCommand(redis,
                "INCR %s", key.c_str());

            if (!incr_reply) {
                // Fail open: allow request if Redis fails
                return;
            }

            int current = incr_reply->integer;
            freeReplyObject(incr_reply);

            // Set expiration on first request
            if (current == 1) {
                redisCommand(redis, "EXPIRE %s %d", key.c_str(), window);
            }

            // Get TTL
            redisReply* ttl_reply = (redisReply*)redisCommand(redis,
                "TTL %s", key.c_str());
            int ttl = ttl_reply ? ttl_reply->integer : window;
            freeReplyObject(ttl_reply);

            // Set response headers
            res.add_header("X-RateLimit-Limit", std::to_string(limit));
            res.add_header("X-RateLimit-Remaining",
                std::to_string(std::max(0, limit - current)));
            res.add_header("X-RateLimit-Reset",
                std::to_string(time(nullptr) + ttl));

            if (current > limit) {
                res.code = 429;
                res.write(R"({
                    "error": "Too Many Requests",
                    "message": "Rate limit exceeded. Try again in )" +
                    std::to_string(ttl) + " seconds.\"}");
                res.end();
            }
        } catch (...) {
            // Fail open: allow request if rate limiter fails
            CROW_LOG_ERROR << "Rate limiter error";
        }
    }

    void after_handle(crow::request& req, crow::response& res, context& ctx) {}
};
```

---

## Trade-offs and Considerations

### Where to Implement Rate Limiting?

**Client-side:**
- ❌ Can be bypassed easily
- ✓ Good UX (show feedback before request)

**Load Balancer:**
- ✓ Protects entire system
- ❌ Limited logic capabilities

**API Gateway (Recommended):**
- ✓ Centralized control
- ✓ Easy to update rules
- ✓ Can use user context

**Application Layer:**
- ✓ Most flexible
- ❌ Requires code in every service

### Distributed System Challenges

**Race Conditions:**
- Multiple servers checking same counter simultaneously
- Solution: Use atomic Redis operations or Lua scripts

**Synchronization:**
- Counters across multiple Redis instances
- Solution: Use Redis Cluster with consistent hashing

**Clock Skew:**
- Different server times
- Solution: Use centralized time service or logical clocks

### Handling Failures

**Redis Down:**
- Option 1: **Fail open** (allow all requests) - protects user experience
- Option 2: **Fail closed** (block all requests) - protects backend
- Option 3: Use **local cache** as fallback

**Implementation:**
```cpp
class FallbackRateLimiter {
private:
    DistributedRateLimiter* redis_limiter;
    TokenBucket* local_limiter;

public:
    FallbackRateLimiter(DistributedRateLimiter* redis, TokenBucket* local)
        : redis_limiter(redis), local_limiter(local) {}

    bool allowRequestWithFallback(const std::string& user_id) {
        try {
            return redis_limiter->allowRequest(user_id);
        } catch (const std::exception& e) {
            // Fallback to local in-memory limiter
            std::cerr << "Redis error: " << e.what() << std::endl;
            return local_limiter->allowRequest();
        }
    }
};
```

### Performance Optimization

**Caching:**
- Cache rate limit rules in memory
- Reduce Redis round trips

**Batch Processing:**
- Pre-allocate tokens for known traffic patterns
- Process multiple requests in single Redis call

**Connection Pooling:**
- Reuse Redis connections
- Use Redis pipelining for multiple commands

---

## Advanced Features

### 1. Rate Limiting by Multiple Attributes

```cpp
class MultiAttributeRateLimiter {
public:
    bool allowRequest(const std::string& user_id,
                     const std::string& ip_address,
                     const std::string& api_endpoint) {
        // Composite key approach
        std::string key = "rate_limit:" + user_id + ":" +
                         ip_address + ":" + api_endpoint;

        // OR hierarchy approach
        if (!checkGlobalLimit()) {
            return false;
        }
        if (!checkUserLimit(user_id)) {
            return false;
        }
        if (!checkEndpointLimit(api_endpoint)) {
            return false;
        }
        return true;
    }

private:
    bool checkGlobalLimit() { /* implementation */ return true; }
    bool checkUserLimit(const std::string& user_id) { /* implementation */ return true; }
    bool checkEndpointLimit(const std::string& endpoint) { /* implementation */ return true; }
};
```

### 2. Dynamic Rate Limits

```cpp
class DynamicRateLimiter {
private:
    int base_limit;

    double getSystemLoad() {
        // Get CPU/memory load from system
        // This is a simplified example
        return 75.0;  // percentage
    }

public:
    int getAdjustedLimit() {
        double current_load = getSystemLoad();
        if (current_load > 80.0) {
            return base_limit * 0.5;  // Reduce by 50%
        }
        return base_limit;
    }
};
```

### 3. Quota Management

```cpp
class QuotaManager {
private:
    redisContext* redis;
    int monthly_quota = 1'000'000;

public:
    QuotaManager(redisContext* ctx) : redis(ctx) {}

    bool checkMonthlyQuota(const std::string& user_id) {
        auto now = std::chrono::system_clock::now();
        std::time_t tt = std::chrono::system_clock::to_time_t(now);
        std::tm* tm = std::localtime(&tt);

        std::string key = "quota:" + user_id + ":" +
                         std::to_string(tm->tm_year + 1900) + "-" +
                         std::to_string(tm->tm_mon + 1);

        redisReply* reply = (redisReply*)redisCommand(redis, "GET %s", key.c_str());
        int used = (reply && reply->str) ? std::stoi(reply->str) : 0;
        freeReplyObject(reply);

        if (used < monthly_quota) {
            redisCommand(redis, "INCR %s", key.c_str());

            // Set expiration (days in month * 86400 seconds)
            int days_in_month = 30;  // Simplified
            redisCommand(redis, "EXPIRE %s %d", key.c_str(), days_in_month * 86400);
            return true;
        }
        return false;  // Monthly quota exceeded
    }
};
```

### 4. Allowlisting/Denylisting

```cpp
class AccessControlRateLimiter {
private:
    redisContext* redis;

    bool isInSet(const std::string& set_name, const std::string& user_id) {
        redisReply* reply = (redisReply*)redisCommand(redis,
            "SISMEMBER %s %s", set_name.c_str(), user_id.c_str());
        bool result = (reply && reply->integer == 1);
        freeReplyObject(reply);
        return result;
    }

public:
    AccessControlRateLimiter(redisContext* ctx) : redis(ctx) {}

    bool allowRequest(const std::string& user_id) {
        // Check denylist first
        if (isInSet("denylist", user_id)) {
            return false;
        }

        // Check allowlist (bypass rate limiting)
        if (isInSet("allowlist", user_id)) {
            return true;
        }

        // Normal rate limiting
        return checkRateLimit(user_id);
    }

private:
    bool checkRateLimit(const std::string& user_id) {
        // Rate limiting logic here
        return true;
    }
};
```

---

## Monitoring and Observability

### Key Metrics

1. **Request rate**: Requests per second
2. **Rejection rate**: % of requests rejected
3. **Latency**: P50, P95, P99 of rate limiter overhead
4. **Redis health**: Connection errors, latency
5. **User behavior**: Top rate-limited users

### Logging

```cpp
#include <spdlog/spdlog.h>
#include <spdlog/sinks/basic_file_sink.h>

class RateLimiterLogger {
public:
    static void logExceeded(const std::string& user_id,
                           const std::string& endpoint,
                           int current_count,
                           int limit,
                           const std::string& ip_address) {
        auto logger = spdlog::get("rate_limiter");
        if (!logger) {
            logger = spdlog::basic_logger_mt("rate_limiter", "logs/rate_limiter.log");
        }

        logger->warn("Rate limit exceeded - user_id: {}, endpoint: {}, "
                    "current_count: {}, limit: {}, ip_address: {}",
                    user_id, endpoint, current_count, limit, ip_address);
    }
};
```

### Alerting

- Alert when rate limiter latency > 10ms
- Alert when Redis connection failures > 1%
- Alert when rejection rate > 10% (possible attack)

---

## Interview Tips

### Common Questions

**Q: Why not just use a simple counter?**
A: Simple counters have boundary issues. Sliding window algorithms provide better accuracy and fairness.

**Q: How do you handle distributed systems?**
A: Use centralized Redis cluster with atomic operations. Handle race conditions with Lua scripts.

**Q: What if Redis goes down?**
A: Implement fallback to local rate limiter or fail open to maintain availability. Monitor Redis health.

**Q: How do you prevent DDoS attacks?**
A: Multi-layer rate limiting (IP-level, user-level, endpoint-level) + integration with CDN (Cloudflare) + anomaly detection.

**Q: Token bucket vs Leaky bucket?**
A: Token bucket allows controlled bursts (better UX), leaky bucket enforces strict constant rate (better for smoothing).

### What to Discuss

1. **Requirements clarification:**
   - Single vs distributed system?
   - Traffic scale (QPS)?
   - Rate limit granularity?
   - SLA requirements?

2. **Algorithm choice:**
   - Start with token bucket or sliding window counter
   - Explain trade-offs clearly

3. **Scale considerations:**
   - Redis cluster sharding
   - Connection pooling
   - Caching strategies

4. **Failure handling:**
   - Fail open vs fail closed
   - Fallback mechanisms
   - Circuit breakers

5. **Extensions:**
   - Multiple tiers
   - Dynamic limits
   - Analytics

### Sample Answer Flow

1. **Clarify requirements** (2 min)
2. **Choose algorithm** - Sliding window counter (2 min)
3. **High-level architecture** - API Gateway + Redis (5 min)
4. **Deep dive implementation** - Redis operations, Lua scripts (10 min)
5. **Handle edge cases** - failures, race conditions (5 min)
6. **Monitoring and scaling** (3 min)
7. **Trade-offs discussion** (3 min)

---

## Real-World Examples

### GitHub API
- 5000 requests/hour for authenticated users
- 60 requests/hour for unauthenticated users
- Uses token bucket algorithm

### Stripe API
- Rate limits per API key
- Different limits for different endpoints
- Returns `Retry-After` header

### Twitter API
- 300 requests per 15-minute window
- User-level and app-level limits
- Sliding window implementation

---

## Additional Resources

- Redis documentation on rate limiting
- NGINX rate limiting module
- Kong API Gateway rate limiting plugin
- AWS API Gateway throttling
- "System Design Interview" by Alex Xu

---

## Quick Reference Card

| Algorithm | Memory | Accuracy | Burst Handling | Complexity |
|-----------|--------|----------|----------------|------------|
| Token Bucket | Low | Good | ✓ Allows | Medium |
| Leaky Bucket | Medium | Good | ✗ Queues | Medium |
| Fixed Window | Very Low | Poor | ✓ Window edge | Easy |
| Sliding Log | High | Excellent | ✓ Accurate | Hard |
| Sliding Counter | Low | Good | ✓ Smoothed | Medium |

**Recommendation for Interview:**
Start with **Sliding Window Counter** or **Token Bucket** - best balance of accuracy, performance, and simplicity.
