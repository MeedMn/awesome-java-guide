# Interview Preparation Guide - Comprehensive

> Deep-dive answers for Mid-Level to Senior/Architect positions

---

## Java Core & JVM

### Q1: Explain the JVM execution model

**Answer**:
The JVM is an abstraction layer providing "write once, run anywhere" capability. It goes through:
1. Class Loading: Bootstrap ClassLoader → Extension → Application
2. Memory Allocation: Heap, Stack, Metaspace
3. GC Initialization: Garbage collector threads start
4. Main Thread: Execution begins in main()
5. Static Initialization: All static blocks execute in order

Key distinction: Stack stores primitives & references (thread-safe, ~1MB/thread), while Heap stores objects (shared, managed by GC).

### Q2: What is garbage collection and why is it important?

**Answer**:
GC automatically reclaims memory from unreachable objects. It's important because:
- Manual memory management is error-prone
- Prevents memory leaks (if used correctly)
- Provides predictable memory usage

GC works through:
- **Mark Phase**: Identify reachable objects
- **Sweep/Compact**: Remove dead objects or reorganize memory

Generational GC optimizes by separating young (frequent GC) from old (rare GC) objects.

---

## Collections & Data Structures

### Q3: Difference between HashMap and ConcurrentHashMap

**Answer**:

| Feature | HashMap | ConcurrentHashMap |
|---------|---------|---|
| Thread-Safe | No | Yes |
| Lock Type | N/A | Segment-based (bucket-level) |
| Performance | Fast | Slightly slower than HashMap |
| Under Load | Better when single-threaded | Better under high concurrency |
| Iteration | Fast | Allows concurrent reads |

```java
// Use HashMap in single-threaded contexts
// Use ConcurrentHashMap in multi-threaded contexts
```

### Q4: ArrayList vs LinkedList - When to use each?

**Answer**:

| Operation | ArrayList | LinkedList |
|-----------|-----------|---|
| Random Access | O(1) | O(n) |
| Insert/Delete | O(n) | O(1) |
| Memory | Contiguous | Scattered |

**Use ArrayList** for: frequent reads, occasional writes
**Use LinkedList** for: frequent inserts/deletes at both ends

---

## Object-Oriented Programming

### Q5: Explain inheritance and when to use it

**Answer**:
Inheritance allows code reuse through "is-a" relationships.

✅ Use when:
- There's a true hierarchical relationship
- Shared behavior among subclasses
- You need polymorphism

❌ Avoid when:
- You just want code reuse (use composition instead)
- "Has-a" relationship exists (composition better)
- Deep hierarchies (hard to maintain)

```java
// ✅ Good: True hierarchy
class Animal { }
class Dog extends Animal { }

// ❌ Bad: Just for code reuse
class User extends DatabaseConnection { } // Has-a, not is-a
```

### Q6: Composition vs Inheritance

**Answer**:

**Inheritance** ("is-a"):
```java
class Car extends Vehicle { }
```

**Composition** ("has-a"):
```java
class Car {
    private Engine engine;
}
```

Prefer composition because:
- More flexible
- Avoids fragile base class problem
- Better encapsulation

---

## Design Patterns

### Q7: When would you use the Factory Pattern?

**Answer**:
Use Factory when:
- Object creation is complex
- Multiple types of related objects
- Creation logic might change

Example:
```java
interface DatabaseConnection { }
class MySQLConnection implements DatabaseConnection { }
class PostgresConnection implements DatabaseConnection { }

class ConnectionFactory {
    public static DatabaseConnection create(String type) {
        return switch(type) {
            case "mysql" -> new MySQLConnection();
            case "postgres" -> new PostgresConnection();
            default -> throw new IllegalArgumentException();
        };
    }
}
```

### Q8: Explain the Singleton Pattern and its pitfalls

**Answer**:
Singleton ensures only one instance of a class exists globally.

Pitfalls:
- **Testing**: Hard to mock
- **Thread-safety**: Requires synchronization
- **Hidden dependencies**: Doesn't show dependencies clearly
- **Global state**: Can hide issues

Better alternative:
```java
// Instead of Singleton, use Dependency Injection
@Service
class DatabaseConfig { }

@Service
class UserService {
    private final DatabaseConfig config;
    public UserService(DatabaseConfig config) { // Clear dependency
        this.config = config;
    }
}
```

---

## Concurrency

### Q9: Explain synchronization and when to use each approach

**Answer**:

**Synchronized blocks**:
```java
synchronized(this) {
    // Coarse-grained locking
    // Simple but can cause contention
}
```

**Lock interface**:
```java
Lock lock = new ReentrantLock();
lock.lock();
try { } finally { lock.unlock(); }
```

**ConcurrentHashMap**:
```java
// Segment-level locking
// Better performance under high concurrency
```

**Choice**:
- Simple case → synchronized block
- Complex case → Lock interface
- Collection access → ConcurrentHashMap

### Q10: Virtual Threads (Java 21) - What are they and why?

**Answer**:
Virtual threads are lightweight threads managed by the JVM, not OS threads.

**Why they matter**:
- OS threads: ~1-2K per JVM (1-2MB each) → limited concurrency
- Virtual threads: 1M+ per JVM (~1KB each) → massive concurrency

**Use case**:
```java
// Handle 1M concurrent HTTP requests efficiently
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1000000; i++) {
        executor.submit(() -> handleRequest());
    }
}
```

**Key benefit**: Simplifies concurrent code compared to reactive frameworks (no callbacks).

---

## Spring Framework

### Q11: Explain Dependency Injection and why it's important

**Answer**:
Dependency Injection means dependencies are provided rather than created internally.

**Benefits**:
- **Testability**: Easy to inject mocks
- **Flexibility**: Change implementations without code change
- **Loose coupling**: Classes don't depend on concrete implementations
- **Maintainability**: Dependencies visible in constructor

```java
// ❌ Bad: Tightly coupled
class OrderService {
    private PaymentService payment = new StripePayment();
}

// ✅ Good: Loosely coupled with DI
class OrderService {
    private final PaymentService payment;
    public OrderService(PaymentService payment) { // Injected
        this.payment = payment;
    }
}
```

### Q12: Bean Lifecycle in Spring

**Answer**:
Simplified lifecycle:

1. **Instantiation**: Class instantiated
2. **Dependency Injection**: @Autowired fields/constructors populated
3. **Aware Interfaces**: BeanNameAware, ApplicationContextAware called
4. **BeanPostProcessor.postProcessBeforeInitialization**: Pre-init processing
5. **Initialization**: @PostConstruct or InitializingBean.afterPropertiesSet()
6. **BeanPostProcessor.postProcessAfterInitialization**: Post-init processing
7. **Ready**: Bean can be used
8. **Destruction**: @PreDestroy or DisposableBean.destroy()

---

## SQL & Databases

### Q13: Explain the N+1 Query Problem

**Answer**:
N+1 happens when:
1. Query loads N users: 1 query
2. For each user, fetch their posts: N queries
Total: N+1 queries

**Solution 1: JOIN**
```sql
SELECT u.*, p.* FROM users u
JOIN posts p ON u.id = p.user_id;
```

**Solution 2: Eager Loading (JPA)**
```java
@Entity
class User {
    @OneToMany(fetch = FetchType.EAGER)
    private List<Post> posts;
}
```

**Solution 3: Batch Fetching**
```java
@Entity
class User {
    @OneToMany(fetch = FetchType.LAZY)
    @Fetch(FetchMode.SUBSELECT)
    private List<Post> posts;
}
```

---

## System Design

### Q14: Design a URL Shortening Service

**Answer**:

**Requirements**:
- Convert long URL to short code
- Redirect short code to original URL
- High traffic

**Components**:

```
                Client
                  |
         Load Balancer
         /         |         \
    Server1    Server2    Server3
         \         |         /
         Cache (Redis)
                  |
           Database (SQL)
```

**Algorithm for short code**:
```java
// Base62 encoding (a-z, A-Z, 0-9)
String encode(long id) {
    StringBuilder result = new StringBuilder();
    while (id > 0) {
        result.append(BASE62.charAt((int)(id % 62)));
        id /= 62;
    }
    return result.reverse().toString();
}
```

### Q15: Design Twitter Feed System

**Answer**:

**Key Challenges**:
- 1B+ users, 100K+ tweets/second
- Feed generation real-time
- Scale horizontally

**Architecture**:

```
Tweet Submission
      |
  Kafka Queue
      |
Feed Service (Consume tweets)
      |
Feed Cache (Redis)
      |
User API (Read feed)
```

**Strategies**:
- **Push Model**: Write to followers' feeds immediately (good for small follower counts)
- **Pull Model**: Generate feed on read (good for large follower counts)
- **Hybrid**: Push for celebrities, pull for regular users

---

## Transactions

### Q16: ACID Properties

**Answer**:

```
Atomicity:   All or nothing
             - Transfer $100: Debit A + Credit B, not just debit
             
Consistency: Valid state → Valid state
             - Account balance never negative
             
Isolation:   Concurrent transactions don't interfere
             - Dirty reads, non-repeatable reads, phantom reads prevented
             
Durability:  Data survives failures
             - Once committed, data persists even if power fails
```

### Q17: ACID vs BASE

**Answer**:

| Property | ACID | BASE |
|----------|------|------|
| Consistency | Strong | Eventual |
| Availability | Low | High |
| Partition Tolerance | No | Yes |
| Use Case | Financial txns | Social feeds |
| Example | SQL DB | NoSQL, Kafka |

---

## Microservices

### Q18: Monolithic vs Microservices

**Answer**:

| Aspect | Monolithic | Microservices |
|--------|-----------|---|
| Deployment | Single unit | Independent services |
| Scalability | Vertical only | Horizontal |
| Failure Impact | Entire system | Single service |
| Complexity | Lower | Higher |
| Data Management | Single DB | Multiple DBs |
| Testing | Easier | Harder |

Choose Microservices when:
- Team scale demands it
- Services need independent scaling
- Different technology stacks needed

### Q19: Saga Pattern for Distributed Transactions

**Answer**:
Two approaches:

**Choreography** (Event-driven):
```
Service A → Event → Service B → Event → Service C
                         |
                    Failure?
                         |
                  Compensating Transaction
```

**Orchestration** (Central coordinator):
```
           Coordinator
          /    |    \
      Svc A  Svc B  Svc C
```

Choreography: Simple but hard to debug
Orchestration: Complex but clear flow

---

## Final Tips

**For Senior Positions**:
- Think about scalability from start
- Understand trade-offs (CAP theorem, ACID vs BASE)
- Know when to use each pattern
- Focus on system design

**For Architect Positions**:
- Business alignment (cost, time-to-market)
- Risk management
- Team structure impact
- Evolution strategy

**General Advice**:
- Know the "why" not just the "what"
- Understand trade-offs
- Give concrete examples
- Ask clarifying questions
- Think about production concerns (monitoring, logging, disaster recovery)

---

Last Updated: April 2026

