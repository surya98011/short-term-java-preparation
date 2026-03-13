# 🎯 Interview Strategy — Senior Backend Developer (7.5 Years)

> **Profile**: Java 21 | Spring Boot | Kafka | Payment Domain  
> **Target**: Top product companies / fintech / tier-1 companies

---

# 📌 Section 1: Kafka Deep Dive (Must-Know for Payment Domain)

---

## Q1. Kafka Architecture Overview

```
┌──────────────────── Kafka Cluster ────────────────────────┐
│                                                            │
│  Broker 1 (Controller)    Broker 2         Broker 3       │
│  ┌────────────────┐  ┌────────────────┐ ┌────────────────┐│
│  │ payment-events │  │ payment-events │ │ payment-events ││
│  │   Partition 0  │  │   Partition 1  │ │   Partition 2  ││
│  │   (Leader)     │  │   (Leader)     │ │   (Leader)     ││
│  │   Replica P1   │  │   Replica P2   │ │   Replica P0   ││
│  └────────────────┘  └────────────────┘ └────────────────┘│
│                                                            │
│  ZooKeeper / KRaft (metadata management)                  │
└────────────────────────────────────────────────────────────┘
          ▲                                    │
          │                                    ▼
    ┌──────────┐                     ┌──────────────────┐
    │ Producer │                     │  Consumer Group  │
    │ (Payment │                     │  ┌────┐ ┌────┐  │
    │  Service)│                     │  │ C1 │ │ C2 │  │
    └──────────┘                     │  └────┘ └────┘  │
                                     └──────────────────┘
```

---

## Q2. Key Kafka Concepts for Interviews

### Topic, Partition, Offset
```
Topic: payment-events
├── Partition 0: [msg0, msg1, msg2, msg3, msg4] ← offset grows →
├── Partition 1: [msg0, msg1, msg2, msg3]
└── Partition 2: [msg0, msg1, msg2, msg3, msg4, msg5]
```

- **Partition Key**: Determines which partition a message goes to (`merchantId` → consistent hashing)
- **Offset**: Unique ID within a partition. Consumer tracks its offset.

### Consumer Group Rebalance
```
3 partitions, 2 consumers:
  Consumer 1: P0, P1
  Consumer 2: P2

Add Consumer 3 (rebalance!):
  Consumer 1: P0
  Consumer 2: P1
  Consumer 3: P2
```

---

## Q3. Exactly-Once Semantics in Payments

```java
// Producer: Enable idempotence + transactions
Properties props = new Properties();
props.put("enable.idempotence", true);
props.put("transactional.id", "payment-producer-1");
props.put("acks", "all");

KafkaProducer<String, String> producer = new KafkaProducer<>(props);
producer.initTransactions();

try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("payment-events", key, value));
    producer.send(new ProducerRecord<>("audit-events", key, auditValue));
    producer.commitTransaction(); // atomically commits both
} catch (Exception e) {
    producer.abortTransaction();
}
```

**Why this matters in payments**: A payment event published twice → customer charged twice. Exactly-once prevents this.

---

## Q4. Kafka Consumer Error Handling Patterns

```
Message Failed
    │
    ▼
Retry (in-memory, 3 attempts, exponential backoff)
    │
    ├── Success → Continue
    │
    ▼ (Still failing)
Send to Retry Topic (payment-events-retry)
    │
    ├── Success → Continue
    │
    ▼ (Still failing after N retries)
Send to Dead Letter Topic (payment-events-DLT)
    │
    ▼
Alert Team + Manual Investigation
```

---

## Q5. Kafka vs RabbitMQ vs SQS

| Feature | Kafka | RabbitMQ | AWS SQS |
|---|---|---|---|
| Model | Publish-Subscribe (Log) | Message Queue (Push) | Message Queue (Pull) |
| Ordering | Per partition | Per queue | FIFO queues only |
| Retention | Configurable (days/forever) | Until consumed | 14 days max |
| Throughput | Very high (millions/sec) | Moderate | Moderate |
| Replay | ✅ (re-read from offset) | ❌ | ❌ |
| Use Case | Event streaming, CDC | Task queues, RPC | Cloud-native queuing |

---

# 📌 Section 2: System Design (Critical for Senior Roles)

---

## Q6. Design a Payment Gateway System

```
┌─────────┐     ┌──────────────┐     ┌──────────────────┐
│ Client  │────▶│  API Gateway │────▶│ Payment Service  │
│ (Mobile/│     │  (Rate Limit │     │                  │
│  Web)   │     │   Auth, SSL) │     │ ┌──────────────┐ │
└─────────┘     └──────────────┘     │ │ Idempotency  │ │
                                     │ │ Check (Redis) │ │
                                     │ └──────┬───────┘ │
                                     │        │         │
                                     │ ┌──────▼───────┐ │
                                     │ │ Create txn   │ │
                                     │ │ (PENDING)    │ │
                                     │ │ in DB        │ │
                                     │ └──────┬───────┘ │
                                     │        │         │
                                     │ ┌──────▼───────┐ │
                                     │ │ Call PSP     │ │
                                     │ │ (Razorpay/   │ │
                                     │ │  Stripe)     │ │
                                     │ └──────┬───────┘ │
                                     │        │         │
                                     │ ┌──────▼───────┐ │
                                     │ │ Update txn   │ │
                                     │ │ → SUCCESS    │ │
                                     │ │ Publish Kafka │ │
                                     │ └──────────────┘ │
                                     └──────────────────┘
                                              │
                    ┌─────────────────────────┼──────────────────────┐
                    ▼                         ▼                      ▼
             ┌───────────┐          ┌──────────────┐       ┌──────────────┐
             │Notification│         │ Ledger       │       │ Report       │
             │ Service    │         │ Service      │       │ Service      │
             │(Email/SMS) │         │(Double-entry)│       │(Analytics)   │
             └───────────┘          └──────────────┘       └──────────────┘
```

### Key Design Decisions:

1. **Idempotency**: Use `idempotency_key` in Redis with TTL. If same key received → return cached response
2. **State Machine**: `PENDING → PROCESSING → SUCCESS/FAILED → REFUNDED`
3. **Retry with Exponential Backoff**: For PSP calls
4. **Reconciliation**: Nightly batch to compare our DB with PSP records
5. **PCI-DSS**: Never store raw card numbers. Use tokenization.

---

## Q7. Design a Rate Limiter

```java
// Token Bucket Algorithm
public class RateLimiter {
    private final int maxTokens;
    private final int refillRate; // tokens per second
    private double tokens;
    private Instant lastRefill;

    public RateLimiter(int maxTokens, int refillRate) {
        this.maxTokens = maxTokens;
        this.refillRate = refillRate;
        this.tokens = maxTokens;
        this.lastRefill = Instant.now();
    }

    public synchronized boolean tryAcquire() {
        refill();
        if (tokens >= 1) {
            tokens--;
            return true; // allowed
        }
        return false; // rate limited
    }

    private void refill() {
        Instant now = Instant.now();
        double elapsed = Duration.between(lastRefill, now).toMillis() / 1000.0;
        tokens = Math.min(maxTokens, tokens + elapsed * refillRate);
        lastRefill = now;
    }
}
```

**Distributed Rate Limiter (Redis):**
```
-- Sliding Window Counter (Lua script for atomicity)
local key = KEYS[1]
local window = ARGV[1]   -- window size in seconds
local limit = ARGV[2]    -- max requests
local now = ARGV[3]       -- current timestamp

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)
if count < tonumber(limit) then
    redis.call('ZADD', key, now, now .. math.random())
    redis.call('EXPIRE', key, window)
    return 1  -- allowed
end
return 0  -- denied
```

---

## Q8. Design URL Shortener

**Key Components:**
- Encoding: Base62 (a-z, A-Z, 0-9) → 62^7 = 3.5 trillion unique URLs
- Database: NoSQL (DynamoDB) for key-value lookup
- Cache: Redis for hot URLs
- Analytics: Kafka → clickstream processing

---

## Q9. Top System Design Topics for Senior Backend

| Topic | Key Concepts |
|---|---|
| Payment Gateway | Idempotency, state machine, reconciliation |
| Notification System | Fan-out, priority queues, rate limiting |
| Chat System | WebSocket, message queue, read receipts |
| URL Shortener | Base62, cache, analytics |
| Rate Limiter | Token bucket, sliding window, distributed |
| Search Autocomplete | Trie, ElasticSearch, caching |
| Distributed Cache | Consistent hashing, eviction policies |
| Task Scheduler | Priority queue, cron, distributed locking |
| E-commerce (Cart/Order) | Saga pattern, inventory reservation |
| Feed System | Fan-out on write vs read, ranking |

---

# 📌 Section 3: Microservices Patterns (Asked in Every Senior Interview)

---

## Q10. Saga Pattern (Critical for Payment Domain)

```
┌────────── Choreography Saga (event-driven) ──────────┐
│                                                       │
│  Order Service    Payment Service    Inventory Service │
│  ┌───┐           ┌───┐             ┌───┐             │
│  │ 1 │──event──▶│ 2 │──event──▶   │ 3 │             │
│  │   │           │   │             │   │             │
│  │   │◀──comp──│   │◀──comp──    │   │ (failure!)   │
│  └───┘           └───┘             └───┘             │
│                                                       │
│  If step 3 fails → compensating events roll back      │
│  step 2 (refund) and step 1 (cancel order)           │
└───────────────────────────────────────────────────────┘
```

**Orchestration Saga (centralized coordinator):**
```java
@Service
public class PaymentSagaOrchestrator {

    public PaymentResult executePayment(PaymentRequest request) {
        String sagaId = UUID.randomUUID().toString();

        try {
            // Step 1: Reserve inventory
            inventoryService.reserve(request.items(), sagaId);

            // Step 2: Charge payment
            paymentService.charge(request.amount(), sagaId);

            // Step 3: Confirm order
            orderService.confirm(request.orderId(), sagaId);

            return PaymentResult.success(sagaId);
        } catch (PaymentException e) {
            // Compensate: release inventory
            inventoryService.release(sagaId);
            return PaymentResult.failure("Payment failed: " + e.getMessage());
        } catch (Exception e) {
            // Compensate: refund + release
            paymentService.refund(sagaId);
            inventoryService.release(sagaId);
            return PaymentResult.failure("Order failed: " + e.getMessage());
        }
    }
}
```

---

## Q11. Circuit Breaker Pattern

```
┌─────────────────────────────────────────────┐
│              Circuit Breaker                 │
│                                              │
│  CLOSED ──(failures > threshold)──▶ OPEN    │
│    ▲                                  │      │
│    │                          (timeout)      │
│    │                                  ▼      │
│    └──(success)────── HALF-OPEN              │
│                      (allow 1 request)       │
└─────────────────────────────────────────────┘
```

```java
// Using Resilience4j
@Service
public class PaymentGatewayService {

    @CircuitBreaker(name = "paymentGateway", fallbackMethod = "fallback")
    @Retry(name = "paymentGateway")
    @TimeLimiter(name = "paymentGateway")
    public CompletableFuture<GatewayResponse> charge(PaymentRequest request) {
        return CompletableFuture.supplyAsync(() ->
                restTemplate.postForObject(gatewayUrl, request, GatewayResponse.class));
    }

    private CompletableFuture<GatewayResponse> fallback(PaymentRequest req, Throwable t) {
        log.warn("Payment gateway unavailable, queuing for retry: {}", t.getMessage());
        retryQueue.enqueue(req);
        return CompletableFuture.completedFuture(
                new GatewayResponse("QUEUED", "Payment queued for processing"));
    }
}
```

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      paymentGateway:
        slidingWindowSize: 10
        failureRateThreshold: 50  # open at 50% failure
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
  retry:
    instances:
      paymentGateway:
        maxAttempts: 3
        waitDuration: 1s
        exponentialBackoffMultiplier: 2
```

---

## Q12. Other Key Microservices Patterns

| Pattern | When to Use | Tool/Implementation |
|---|---|---|
| **API Gateway** | Single entry point, auth, rate limit | Spring Cloud Gateway, Kong |
| **Service Discovery** | Dynamic service registration | Eureka, Consul, K8s DNS |
| **Config Server** | Centralized configuration | Spring Cloud Config, Vault |
| **Distributed Tracing** | Track requests across services | Zipkin, Jaeger, OpenTelemetry |
| **CQRS** | Separate read/write models | Event Sourcing + Read DB |
| **Event Sourcing** | Audit trail, financial systems | Kafka + Event Store |
| **Outbox Pattern** | Reliable event publishing | DB outbox table + CDC (Debezium) |
| **Bulkhead** | Isolate failures | Resilience4j, thread pools |
| **Strangler Fig** | Migrate monolith to microservices | Gradual routing |

---

# 📌 Section 4: Concurrency & Multithreading

---

## Q13. Java Concurrency Essentials

```java
// ExecutorService — Thread Pool
ExecutorService pool = Executors.newFixedThreadPool(10);
Future<PaymentResult> future = pool.submit(() -> processPayment(request));
PaymentResult result = future.get(5, TimeUnit.SECONDS); // block with timeout

// CompletableFuture — Modern async
CompletableFuture<PaymentResult> result = CompletableFuture
    .supplyAsync(() -> validatePayment(request))
    .thenApplyAsync(validated -> chargePayment(validated))
    .thenApplyAsync(charged -> sendNotification(charged))
    .exceptionally(ex -> handleError(ex));

// CountDownLatch — Wait for N tasks
CountDownLatch latch = new CountDownLatch(3);
executor.submit(() -> { checkFraud(); latch.countDown(); });
executor.submit(() -> { checkBalance(); latch.countDown(); });
executor.submit(() -> { verifyKYC(); latch.countDown(); });
latch.await(10, TimeUnit.SECONDS); // wait for all 3
```

---

## Q14. ConcurrentHashMap vs synchronized HashMap

```java
// ❌ Synchronized wrapper — locks entire map
Map<String, Integer> map = Collections.synchronizedMap(new HashMap<>());

// ✅ ConcurrentHashMap — segment-level locking (Java 8: node-level)
ConcurrentMap<String, AtomicInteger> counters = new ConcurrentHashMap<>();

// Thread-safe increment
counters.computeIfAbsent("payments", k -> new AtomicInteger(0))
        .incrementAndGet();

// putIfAbsent (atomic)
counters.putIfAbsent("refunds", new AtomicInteger(0));
```

---

# 📌 Section 5: Database & SQL

---

## Q15. SQL Questions for Backend Interviews

```sql
-- 1. Second highest salary
SELECT MAX(salary) FROM employees 
WHERE salary < (SELECT MAX(salary) FROM employees);

-- OR with DENSE_RANK
SELECT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) as rnk
    FROM employees
) ranked WHERE rnk = 2;

-- 2. Employees earning more than their manager
SELECT e.name 
FROM employees e 
JOIN employees m ON e.manager_id = m.id 
WHERE e.salary > m.salary;

-- 3. Department with highest average salary
SELECT d.name, AVG(e.salary) as avg_salary
FROM employees e
JOIN departments d ON e.dept_id = d.id
GROUP BY d.name
ORDER BY avg_salary DESC
LIMIT 1;

-- 4. Running total of payments per day
SELECT 
    payment_date,
    amount,
    SUM(amount) OVER (ORDER BY payment_date) as running_total
FROM payments;

-- 5. Find duplicate transactions
SELECT transaction_id, COUNT(*) 
FROM payments 
GROUP BY transaction_id 
HAVING COUNT(*) > 1;
```

---

## Q16. Database Indexing Strategy

```
When to add an index:
  ✅ Columns in WHERE, JOIN, ORDER BY, GROUP BY
  ✅ Foreign keys
  ✅ High cardinality columns (unique email, UUID)
  
When NOT to index:
  ❌ Small tables (< 1000 rows)
  ❌ Low cardinality (boolean, status with few values)
  ❌ Frequently updated columns (write overhead)
  ❌ Columns rarely used in queries
```

```sql
-- Composite index (order matters!)
CREATE INDEX idx_merchant_status_date 
ON payments(merchant_id, status, created_at);

-- This index helps:
  WHERE merchant_id = 'M1'                          ✅
  WHERE merchant_id = 'M1' AND status = 'SUCCESS'   ✅
  WHERE merchant_id = 'M1' AND status = 'SUCCESS' AND created_at > '2025-01-01' ✅
  WHERE status = 'SUCCESS'                           ❌ (leftmost prefix not used)
```

---

# 📌 Section 6: Behavioral & Domain Questions

---

## Q17. Common Behavioral Questions for 7+ Years

| Question | What They Want |
|---|---|
| Tell me about a production incident you resolved | Debugging, ownership, communication |
| How did you handle a disagreement with a teammate? | Conflict resolution, empathy |
| Describe a system you designed end-to-end | Architecture skills, trade-off analysis |
| How do you mentor junior developers? | Leadership, knowledge sharing |
| What's the most challenging bug you've fixed? | Problem-solving depth |
| How do you handle tech debt? | Prioritization, pragmatism |

### STAR Method for Answers:
- **S**ituation: Set the context
- **T**ask: What was your responsibility
- **A**ction: What YOU specifically did
- **R**esult: Measurable outcome

---

## Q18. Payment Domain Questions They WILL Ask

| Question | Key Points |
|---|---|
| How do you ensure idempotency in payments? | Idempotency key in Redis, unique constraint in DB |
| What is PCI-DSS compliance? | Card data security standard, tokenization |
| How do you handle partial refunds? | State machine, ledger entries |
| What is double-entry bookkeeping? | Every debit has a corresponding credit |
| How do you handle payment reconciliation? | Nightly batch comparing with PSP |
| What happens when PSP is down? | Circuit breaker, retry queue, fallback PSP |
| How do you prevent duplicate payments? | Idempotency + distributed lock |
| What is 3D Secure? | Additional authentication layer (OTP/biometric) |
| How do you handle currency conversion? | Reference exchange rate, settlement currency |
| What is a payment settlement cycle? | T+1, T+2 settlement with acquiring bank |

---

# 📌 Section 7: Complete 8-Week Interview Prep Plan

---

## Week 1-2: DSA Foundation
- **Daily**: 4-5 LeetCode problems (focus on patterns, not quantity)
- **Topics**: Arrays, Strings, HashMap, Binary Search
- **Goal**: Solve Medium problems in 20-25 minutes

## Week 3-4: DSA Advanced + Core Java
- **Daily**: 3-4 problems (DP, Trees, Graphs)
- **Evening**: Java 8-21 features revision, Stream API practice
- **Goal**: Comfortable with DP patterns, know BFS/DFS cold

## Week 5-6: System Design + Spring Boot
- **System Design**: 2 designs per day (whiteboard practice)
- **Spring Boot**: Review all annotations, transaction management, security
- **Kafka**: Deep dive into producer/consumer configs, exactly-once
- **Goal**: Design any system in 35-40 minutes

## Week 7: Mock Interviews + Microservices
- **Mock**: 2-3 mock interviews (with friends or platforms like Pramp)
- **Review**: Saga, Circuit Breaker, API Gateway, CQRS
- **Docker/K8s**: Practice writing Dockerfiles, deployment YAMLs
- **SQL**: Window functions, complex joins, query optimization

## Week 8: Behavioral + Final Revision
- **Behavioral**: Prepare 5-6 STAR stories from your payment domain experience
- **Review**: Weak areas identified in mock interviews
- **Payment Domain**: Prepare domain-specific deep-dive answers

---

## 📚 Recommended Resources

| Resource | For |
|---|---|
| **LeetCode** (Top 150) | DSA |
| **NeetCode** (Roadmap) | Pattern-based DSA |
| **System Design Primer** (GitHub) | System Design basics |
| **Alex Xu - System Design Interview** | System Design |
| **Baeldung** | Spring Boot deep-dive |
| **Confluent Docs** | Kafka |
| **Java Brains** (YouTube) | Spring concepts |
| **Designing Data-Intensive Applications** | Distributed systems |

---

> **💡 Your Unique Strengths as a 7.5-Year Payment Domain Developer:**
> 1. **Domain expertise** — Payment processing, PCI-DSS, reconciliation
> 2. **Production experience** — You've handled real traffic, real incidents
> 3. **Kafka expertise** — Event-driven architecture is in massive demand
> 4. **Java 21** — You're ahead of 90% of candidates still on Java 8/11
> 
> **Leverage these in interviews.** Most candidates can solve LeetCode, but few can design a payment gateway with idempotency, explain Kafka exactly-once semantics, or discuss reconciliation strategies from real experience.
