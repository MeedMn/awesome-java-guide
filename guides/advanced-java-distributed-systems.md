# Advanced Java & Distributed Systems - Complete Guide

> Deep-dive into production-grade Java architectures, concurrency models, and distributed system patterns

## Table of Contents

1. [JVM & Memory Management](#jvm--memory)
2. [Concurrency & Threading](#concurrency)
3. [SOLID Principles](#solid)
4. [Design Patterns](#patterns)
5. [Spring Framework Deep Dive](#spring)
6. [Microservices Architecture](#microservices)
7. [Transactions & ACID](#transactions)
8. [Message Queues](#queues)
9. [API Design](#api)
10. [System Design Patterns](#system-design)

---

## JVM & Memory Management

### 1. JVM Execution Model - Deep Dive

**What is the JVM?**

The Java Virtual Machine is a **stack-based bytecode interpreter** that abstracts the underlying operating system. It's not a physical machine but a specification that defines how Java bytecode (.class files) should be executed.

**Complete JVM Startup Sequence:**

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. OS Process Creation                                          │
│    - OS allocates process memory space (typically 4GB addressable)
│    - File descriptors created (stdin, stdout, stderr)          │
│    - Environment variables initialized                         │
│    - Process ID (PID) assigned                                 │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 2. JVM Process Initialization                                  │
│    - JVM libraries loaded (libjvm.so on Linux, jvm.dll on Win) │
│    - Command-line arguments parsed                             │
│    - System properties set (java.version, java.home, etc.)     │
│    - Flags validated (-Xms, -Xmx, -XX:+UseG1GC, etc.)         │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 3. Memory Structure Setup                                      │
│    - Heap allocated: Initial (-Xms) to Maximum (-Xmx)         │
│    - Stack allocated: ~1MB per thread configured               │
│    - Metaspace allocated: Native memory pool (unlimited by default)
│    - Code Cache allocated: For JIT-compiled native code        │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 4. Garbage Collector Initialization                            │
│    - GC algorithm selected: G1GC, ZGC, Shenandoah, etc.       │
│    - GC threads spawned (usually equal to CPU cores)           │
│    - Generational regions prepared (Young, Old, Humongous)    │
│    - Pause time targets configured                            │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 5. ClassLoader Initialization                                  │
│    Bootstrap ClassLoader (JDK classes)                         │
│         ↓                                                       │
│    Extension ClassLoader (java.ext.dirs)                       │
│         ↓                                                       │
│    Application ClassLoader (classpath)                         │
│    - Loads java.lang.Object, java.lang.String first            │
│    - Prepares class metadata structures                        │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 6. Main Thread Creation & Startup                              │
│    - OS thread created with JVM stack (~1MB)                   │
│    - Thread name: "main"                                       │
│    - Priority: Normal (5/10)                                   │
│    - Daemon: false (JVM waits for main thread)                 │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 7. Static Initialization Phase                                 │
│    - Static fields initialized (in declaration order)          │
│    - Static blocks executed (in class declaration order)       │
│    - Thread-safety: Synchronized internally by JVM             │
│    - Exception: ClassInitializationError thrown if fails       │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 8. Application Execution                                       │
│    - main() method located: public static void main(String[])  │
│    - main() method invoked on main thread                      │
│    - Application code execution begins                         │
└─────────────────────────────────────────────────────────────────┘
```

**Critical Interview Points:**

- **Why does static initialization matter?** Static code runs once, in order, before any instance creation. Errors here prevent application startup entirely.
- **Why is the main thread special?** The JVM terminates when all non-daemon threads complete, making main() the entry point and shutdown signal.
- **What happens if main() throws exception?** Uncaught exception on main thread → Thread dies → JVM checks remaining non-daemon threads → If none exist → JVM exits with code 1.

### 2. Memory Architecture - Comprehensive

**Stack Memory (Per-Thread, Thread-Safe)**:

```
Each Java thread gets its own stack:
┌─────────────────────────┐
│   Frame 3: methodC()    │  ← Stack pointer (top)
│   - Local variables     │
│   - Return address      │
│   - Parameters passed   │
├─────────────────────────┤
│   Frame 2: methodB()    │
│   - Local variables     │
│   - Return address      │
│   - Parameters passed   │
├─────────────────────────┤
│   Frame 1: methodA()    │
│   - Local variables     │
│   - Return address      │
│   - Parameters passed   │
├─────────────────────────┤
│   Frame 0: main()       │
│   - Local variables     │
│   - Return address      │
└─────────────────────────┘

Size: ~1MB per thread (configurable via -Xss)
Growth: LIFO (Last In, First Out)
Safety: Each thread isolated → Thread-safe by design
Cleanup: Automatic when method returns → No GC needed
Overflow: StackOverflowError when recursion exceeds limit
```

**Heap Memory (Shared, Requires GC)**:

```
┌─────────────────────────────────────────────────────────────────┐
│                        HEAP MEMORY                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Young Generation (90% of allocations, ~30% of heap)           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Eden Space        │ Survivor0 | Survivor1              │  │
│  │  ~80%              │    ~10%   |    ~10%                │  │
│  │  New objects       │ Temp hold │ Aged objects           │  │
│  │  created here      │ from GC   │ (1-15 GC cycles)       │  │
│  └──────────────────────────────────────────────────────────┘  │
│                         ↓ (Minor GC every 10-100ms)            │
│                                                                 │
│  Old Generation (70% of heap size)                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Long-lived Objects (GC'd every few seconds to minutes) │  │
│  │  - Server threads that run for app lifetime             │  │
│  │  - Static collections                                   │  │
│  │  - Application configuration                            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  Humongous Region (Objects > 50% of region size)              │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Large byte arrays, large collections                   │  │
│  │  (Allocated directly in Old Gen, GC'd differently)      │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

Total Size: -Xms (initial, default 1/4 physical RAM) to -Xmx (max)
Growth: Dynamic, managed by GC
Safety: Shared between threads → Requires synchronization
Cleanup: Garbage Collector identifies & removes unreachable objects
OutOfMemory: When unused objects exceed max heap size
```

### 3. Garbage Collection - Deep Theory

**GC Problem: Why We Need It**

In languages like C/C++, developers manually free memory:
```c
// C: Manual memory management - Error-prone!
int* arr = malloc(sizeof(int) * 1000);
// ... use arr ...
free(arr);  // Must remember to free! Common bug: Double-free, use-after-free
```

Java solves this with automatic GC:
```java
// Java: Automatic memory management
int[] arr = new int[1000];
// ... use arr ...
// No free needed! If unreachable, GC cleans up
```

**GC Mark Phase (Identify Live Objects)**:

```
1. Start with Root Objects:
   - Local variables in all threads
   - Static variables
   - JNI references
   
2. Graph Traversal (DFS/BFS):
   Starting from roots, follow all object references
   
   Example:
   User user = new User();           ← Root
   user.address = new Address();     ← Reachable from user
   user.address.city = "NYC";        ← Reachable from address
   
   GC marks: User, Address as LIVE
   
3. Objects without root path = Dead:
   Address addr = new Address();
   addr = null;  // Now unreachable!
   
   GC marks: Address as DEAD
```

**GC Collection Algorithms**:

```
1. Mark-Sweep:
   ┌──────────────────┐
   │ Mark Phase       │ ← Identify live objects
   ├──────────────────┤
   │ Sweep Phase      │ ← Free dead object memory
   └──────────────────┘
   
   Problem: Memory fragmentation
   Heap Before:  [Live|Dead|Live|Dead|Dead|Live|Dead]
   Heap After:   [Live|Live|Live|???|???|???|???]  ← Fragmented!
   
2. Mark-Compact:
   ┌──────────────────┐
   │ Mark Phase       │ ← Identify live objects
   ├──────────────────┤
   │ Compact Phase    │ ← Move live objects together
   └──────────────────┘
   
   Benefit: Eliminates fragmentation
   Heap Before:  [Live|Dead|Live|Dead|Dead|Live|Dead]
   Heap After:   [Live|Live|Live|Free|Free|Free|Free]  ← Contiguous!
   
3. Mark-Copy:
   ┌──────────────────┐
   │ Mark Phase       │ ← Identify live objects
   ├──────────────────┤
   │ Copy Phase       │ ← Copy live objects to new region
   ├──────────────────┤
   │ Update Phase     │ ← Update all references
   ├──────────────────┤
   │ Swap Regions     │ ← Swap old/new regions
   └──────────────────┘
   
   Used by Young Generation (most objects die young - "Weak Generational Hypothesis")
```

**Garbage Collectors by Type**:

```
1. G1GC (Garbage First) - Default in Java 9+
   - Divides heap into regions (~2000 regions)
   - Collects regions with most garbage first
   - Predictable pause times (~200ms)
   - Good for heaps > 4GB
   
2. ZGC (Z Garbage Collector) - Java 11+
   - Ultra-low latency: <10ms pause times
   - Concurrent: Works while app runs
   - Good for: Real-time systems, trading platforms, low-latency apps
   
3. Shenandoah - Java 12+
   - Concurrent: 95% GC work concurrent, only 5% stop-the-world
   - Pause times: <10ms
   - Good for: Interactive apps, servers with latency requirements
   
4. Parallel GC - Older, still used
   - Uses multiple GC threads
   - Pause times: Several seconds
   - Good for: Batch processing, throughput-focused apps
```

### 4. Metaspace (Java 8+)

**What is Metaspace?**

```
Before Java 8: PermGen (Permanent Generation) in Heap
- Fixed size (default 64MB-82MB)
- Part of heap
- FullGC when exceeded
- Problem: Hard to predict size needed

Java 8+: Metaspace in Native Memory
- Unlimited by default (can use all system RAM!)
- Not in heap
- Per-ClassLoader
- No PermGen exceptions, now OutOfMemoryError: Metaspace
```

**What's Stored in Metaspace?**

```
1. Class Metadata:
   - Class name, modifiers (public, final, etc.)
   - Method tables, bytecode
   - Constant pools
   - Field metadata
   
2. Method Metadata:
   - Method names, signatures
   - Bytecode instructions
   - Exception handlers
   
3. Symbol Tables:
   - Interned strings (shared String objects)
   - Method/field names
   
4. Annotations

Total per class: ~5-10KB typically
```

**ClassLoader Leak - Common Problem**:

```
// Problem: ClassLoader leak
ClassLoader loader = new URLClassLoader(...);
Class<?> clazz = loader.loadClass("MyClass");
// loader and clazz are unreachable from app perspective,
// but JVM keeps them in Metaspace!

Results:
- Metaspace grows unbounded
- Eventually: OutOfMemoryError: Metaspace
- Application crash with no apparent memory leak

Prevention:
1. Set -XX:MaxMetaspaceSize (e.g., 256MB)
2. Close ClassLoaders explicitly
3. Avoid dynamic class generation in loops
4. Monitor Metaspace usage: JMX, jps, jstat
```

### 5. Type Erasure - Why Generics Behave Strangely

**The Problem Java Solved**:

```
Before Generics (Java 1.4):
List items = new ArrayList();
items.add("String");
items.add(123);  // ✅ Allowed! Can add anything
String item = (String) items.get(0);  // Manual cast needed
// Cast to String items.get(1) → ClassCastException at runtime!

With Generics (Java 5+):
List<String> items = new ArrayList<>();
items.add("String");
items.add(123);  // ❌ Compile error! Type-safe
String item = items.get(0);  // No cast needed, compiler verified
```

**Type Erasure Mechanism**:

```
Java Source Code:
public <T> void process(List<T> items) {
    for (T item : items) {
        System.out.println(item);
    }
}

After Compilation (Type Erasure):
public void process(List items) {  // <T> removed!
    for (Object item : items) {    // T becomes Object
        System.out.println(item);
    }
}
```

**Implications**:

```
1. Cannot instantiate generic types:
   new List<String>()  // ❌ Compile error: "Cannot instantiate the type List<E>"
   new ArrayList<>()   // ✅ Works (raw type inference)
   
2. Cannot create generic arrays:
   List<String>[] array = new List<String>[10]  // ❌ Error
   List<String>[] array = new List[10]          // ✅ Works but unchecked
   
3. instanceof doesn't work with generics:
   if (obj instanceof List<String>)  // ❌ Error: Can't check specific type at runtime
   if (obj instanceof List)          // ✅ Works, but type info lost
   
4. Reflection cannot distinguish:
   List<String> list1 = new ArrayList<>();
   List<Integer> list2 = new ArrayList<>();
   list1.getClass() == list2.getClass()  // true! Both are ArrayList
```

---

## Concurrency & Threading

---

## Concurrency & Threading

### Threading Model

```java
// Thread Creation
Thread thread = new Thread(() -> {
    System.out.println("Running in thread: " + Thread.currentThread().getName());
});
thread.start();

// Virtual Threads (Java 21+)
Thread vThread = Thread.ofVirtual()
    .name("vthread", 0)
    .start(() -> {
        System.out.println("Virtual thread");
    });
```

### Synchronization

```java
// Synchronized Block
synchronized(this) {
    // Only one thread at a time
}

// Synchronized Method
public synchronized void criticalMethod() {
    // Entire method locked
}

// Lock Interface (java.util.concurrent.locks)
Lock lock = new ReentrantLock();
lock.lock();
try {
    // Critical section
} finally {
    lock.unlock();
}
```

### Concurrent Collections

```java
// Thread-Safe Collections
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();

// Key Difference from Synchronized:
// - Fine-grained locking (segment-based)
// - Better performance under high concurrency
// - Slightly stale reads possible
```

### Thread Pools

```java
// ExecutorService
ExecutorService executor = Executors.newFixedThreadPool(10);

// Virtual Thread Executor (Java 21+)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10000; i++) {
        executor.submit(task);
    }
}

// Future & Callbacks
Future<Result> future = executor.submit(task);
Result result = future.get(); // Blocking

// CompletableFuture (Non-blocking)
CompletableFuture.supplyAsync(task)
    .thenApply(r1 -> processResult1(r1))
    .thenApply(r2 -> processResult2(r2))
    .thenAccept(System.out::println);
```

---

## SOLID Principles

### 1. Single Responsibility Principle

```java
// ❌ Bad: Multiple responsibilities
class UserService {
    public void saveUser(User user) { /* */ }
    public void sendEmail(User user) { /* */ }
    public void generateReport(List<User> users) { /* */ }
}

// ✅ Good: Single responsibility
class UserService {
    public void saveUser(User user) { /* */ }
}

class EmailService {
    public void sendEmail(User user) { /* */ }
}

class ReportService {
    public void generateReport(List<User> users) { /* */ }
}
```

### 2. Open/Closed Principle

```java
// ✅ Open for extension, closed for modification
interface PaymentProcessor {
    void process(Payment payment);
}

class CreditCardProcessor implements PaymentProcessor {
    public void process(Payment payment) { /* */ }
}

class PayPalProcessor implements PaymentProcessor {
    public void process(Payment payment) { /* */ }
}

// No need to modify existing code for new processors
```

### 3. Liskov Substitution Principle

```java
// ✅ Subtypes must be substitutable
class Bird {
    void fly() { /* */ }
}

// ✅ Correct: Can fly
class Eagle extends Bird {
    @Override
    void fly() { /* */ }
}

// ✅ Correct: Create a non-flying bird hierarchy
class NonFlyingBird {
    // No fly method
}

class Penguin extends NonFlyingBird { /* */ }
```

### 4. Interface Segregation Principle

```java
// ❌ Bad: Fat interface
interface Animal {
    void eat();
    void fly();
    void swim();
}

// ✅ Good: Segregated interfaces
interface Eater {
    void eat();
}

interface Flyer {
    void fly();
}

interface Swimmer {
    void swim();
}

class Eagle implements Eater, Flyer { }
class Fish implements Eater, Swimmer { }
```

### 5. Dependency Inversion Principle

```java
// ✅ Depend on abstractions
interface Logger {
    void log(String message);
}

class ConsoleLogger implements Logger {
    public void log(String message) { /* */ }
}

class UserService {
    private Logger logger; // Depend on abstraction
    
    public UserService(Logger logger) {
        this.logger = logger; // Inject dependency
    }
}
```

---

## Design Patterns

### Creational Patterns

**Singleton**:
```java
public class Singleton {
    private static volatile Singleton instance;
    
    private Singleton() {}
    
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized(Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

**Factory**:
```java
interface PaymentProcessor { }

class PaymentProcessorFactory {
    public static PaymentProcessor create(String type) {
        return switch(type) {
            case "credit" -> new CreditCardProcessor();
            case "paypal" -> new PayPalProcessor();
            default -> throw new IllegalArgumentException();
        };
    }
}
```

### Structural Patterns

**Adapter**:
```java
interface NewSystem {
    void processData(String data);
}

class LegacySystem {
    void process(String data) { }
}

class LegacyAdapter implements NewSystem {
    private LegacySystem legacy;
    
    @Override
    public void processData(String data) {
        legacy.process(data);
    }
}
```

**Proxy**:
```java
interface UserService {
    User getUser(int id);
}

class UserServiceProxy implements UserService {
    private UserService real;
    private Map<Integer, User> cache = new HashMap<>();
    
    @Override
    public User getUser(int id) {
        return cache.computeIfAbsent(id, k -> real.getUser(k));
    }
}
```

---

## Spring Framework Deep Dive

### Dependency Injection

```java
// Constructor Injection ✅ Best
@Component
class UserService {
    private final UserRepository repository;
    private final Logger logger;
    
    public UserService(UserRepository repository, Logger logger) {
        this.repository = repository;
        this.logger = logger;
    }
}

// Setter Injection
@Component
class OrderService {
    private PaymentService paymentService;
    
    @Autowired
    public void setPaymentService(PaymentService service) {
        this.paymentService = service;
    }
}
```

### Bean Lifecycle

```
1. Instantiation: new instance created
2. Populate Properties: @Autowired injection
3. setBeanName: if BeanNameAware
4. setBeanFactory: if BeanFactoryAware
5. setApplicationContext: if ApplicationContextAware
6. postProcessBeforeInitialization: BeanPostProcessor
7. afterPropertiesSet: if InitializingBean
8. Call init-method: @PostConstruct or init-method
9. postProcessAfterInitialization: BeanPostProcessor
10. Bean Ready: Can be used
...
11. preDestroy: @PreDestroy called
12. destroy: if DisposableBean
```

### Spring Boot Starters

```xml
<!-- Spring Boot Starters handle dependency management -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <!-- Automatically includes: Spring Web, Tomcat, Jackson, etc. -->
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
    <!-- Includes: JPA, Hibernate, Database driver, etc. -->
</dependency>
```

### REST API Design

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping("/{id}")
    public User getUser(@PathVariable int id) {
        // GET /api/users/1
    }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        // POST /api/users
    }
    
    @PutMapping("/{id}")
    public User updateUser(@PathVariable int id, @RequestBody User user) {
        // PUT /api/users/1
    }
    
    @DeleteMapping("/{id}")
    public void deleteUser(@PathVariable int id) {
        // DELETE /api/users/1
    }
}
```

---

## Microservices Architecture

### Service Communication

```java
// REST Call (Synchronous)
RestTemplate restTemplate = new RestTemplate();
User user = restTemplate.getForObject(
    "http://user-service/api/users/1", 
    User.class
);

// Async with Reactive (Faster)
WebClient webClient = WebClient.create();
webClient.get()
    .uri("http://user-service/api/users/1")
    .retrieve()
    .bodyToMono(User.class)
    .subscribe(user -> System.out.println(user));
```

### Circuit Breaker Pattern

```java
// Spring Cloud Circuit Breaker
@Service
class OrderService {
    private final PaymentService paymentService;
    
    @CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
    public boolean processPayment(Order order) {
        return paymentService.charge(order.getAmount());
    }
    
    public boolean fallback(Order order, Exception e) {
        // Use default payment processor or queue for later
        return false;
    }
}
```

---

## Transactions & ACID

### ACID Properties

```
Atomicity:   All or Nothing (commit/rollback)
Consistency: Valid state to valid state
Isolation:   Concurrent txn don't interfere
Durability:  Committed data survives failures
```

### Transaction Management

```java
@Service
public class UserService {
    @Transactional
    public void transferFunds(User from, User to, BigDecimal amount) {
        // If any operation fails, all changes rollback
        from.debit(amount);
        to.credit(amount);
        userRepository.save(from);
        userRepository.save(to);
    }
}
```

### Saga Pattern (Distributed Transactions)

```java
// Choreography-based Saga
@Service
class OrderService {
    @Transactional
    public void placeOrder(Order order) {
        // 1. Create order
        orderRepository.save(order);
        // Emits event: OrderCreatedEvent
    }
    
    @EventListener
    public void onOrderCreated(OrderCreatedEvent event) {
        // 2. Reserve inventory
        inventoryService.reserve(event.order);
        // Emits event: InventoryReservedEvent
    }
    
    @EventListener
    public void onInventoryReserved(InventoryReservedEvent event) {
        // 3. Process payment
        paymentService.charge(event.order);
    }
    
    @EventListener(condition = "#event.success == false")
    public void onPaymentFailed(PaymentFailedEvent event) {
        // Compensating transaction: Release inventory
        inventoryService.release(event.order);
    }
}
```

---

## Message Queues

### Kafka

```java
// Producer
@Service
class UserEventProducer {
    private final KafkaTemplate<String, UserEvent> kafkaTemplate;
    
    public void sendUserEvent(UserEvent event) {
        kafkaTemplate.send("user-events", event.getId(), event);
    }
}

// Consumer
@Service
class UserEventConsumer {
    @KafkaListener(topics = "user-events", groupId = "user-service")
    public void consumeUserEvent(UserEvent event) {
        System.out.println("Received: " + event);
    }
}
```

---

## API Design

### REST vs GraphQL

**REST**:
- Multiple endpoints
- Fixed response format
- Over-fetching/under-fetching
- Simple caching

**GraphQL**:
- Single endpoint
- Client specifies needed fields
- Query exactly what you need
- Complex but flexible

```graphql
# GraphQL Query
{
  user(id: 1) {
    name
    email
    posts {
      title
    }
  }
}
```

---

## System Design Patterns

### Caching Strategy

```java
@Cacheable("users")
public User getUser(int id) {
    // Result cached, subsequent calls use cache
    return userRepository.findById(id);
}

@CacheEvict("users")
public void updateUser(User user) {
    // Invalidate cache on update
    userRepository.save(user);
}
```

### Load Balancing

```
Client
  |
  +-- Load Balancer --+
                     |
                +----+----+
                |         |
            Server1   Server2
```

### Replication

```
Master (Write)
  |
  +-- Replica1 (Read)
  |
  +-- Replica2 (Read)
```

---

## Interview Questions

**Q: What's the difference between concurrency and parallelism?**
- Concurrency: Multiple tasks interleaving (can happen on single core)
- Parallelism: Multiple tasks executing simultaneously (requires multiple cores)

**Q: When would you use Virtual Threads?**
- For I/O-bound workloads with high concurrency
- To simplify code compared to reactive frameworks
- When you have 1000s of concurrent connections

**Q: What's the N+1 query problem?**
- 1 query loads users, then N queries load each user's posts (N+1 total)
- Solution: Use JOIN or lazy loading with batch fetching

**Q: Difference between Monolithic and Microservices?**
- Monolithic: Single deployable unit, simpler but less scalable
- Microservices: Independent services, complex but highly scalable

---

## Summary

Modern Java development combines:
- **Strong concurrency** (Virtual Threads)
- **Clean architecture** (SOLID, Patterns)
- **Scalable systems** (Microservices, Caching)
- **Reliable operations** (Transactions, Sagas)

Master these concepts for building robust, production-grade systems.

