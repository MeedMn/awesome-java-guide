# 🎓 Complete Interview Preparation Guide
## Mid-Level to Senior/Architect Level

**Last Updated:** April 9, 2026  
**Format:** Deep theory-first approach with minimal code examples  
**Audience:** Mid-Level, Senior Developer, and Architect Candidates

---

## TABLE OF CONTENTS

1. [JAVA CORE & JVM](#java-core--jvm)
2. [DATA STRUCTURES & BIG O](#data-structures--big-o)
3. [OBJECT-ORIENTED PROGRAMMING](#object-oriented-programming)
4. [SPRING FRAMEWORK FUNDAMENTALS](#spring-framework-fundamentals)
5. [SPRING BOOT & ECOSYSTEM](#spring-boot--ecosystem)
6. [DESIGN PATTERNS IN SPRING](#design-patterns-in-spring)
7. [PROXY PATTERN DEEP DIVE](#proxy-pattern-deep-dive)
8. [SOLID PRINCIPLES](#solid-principles)
9. [TRANSACTIONS: ACID & SAGA](#transactions-acid--saga)
10. [MESSAGE QUEUES: KAFKA & RABBITMQ](#message-queues-kafka--rabbitmq)
11. [TESTING STRATEGIES](#testing-strategies)
12. [SYSTEM DESIGN PATTERNS](#system-design-patterns)

---

## JAVA CORE & JVM

### Understanding the JVM Execution Model

The Java Virtual Machine is an **abstraction layer** between your application and the operating system. It provides a consistent execution environment across different platforms, achieving "write once, run anywhere" capability. However, this abstraction comes with trade-offs that you must understand for production systems.

#### JVM Startup Sequence

When you execute a Java program, the JVM goes through a well-defined sequence:

1. **JVM Process Creation**: The OS allocates memory for the process, initializes file descriptors, and sets up basic infrastructure
2. **Class Loading Phase**: The Bootstrap ClassLoader loads core Java classes from `$JAVA_HOME/lib/modules` (Java 9+) or `rt.jar` (Java 8). Extension ClassLoader loads from `$JAVA_HOME/lib/ext`. Application ClassLoader loads from your classpath
3. **Memory Allocation**: Heap memory is allocated according to `-Xms` (initial) and `-Xmx` (maximum) settings. Metaspace is allocated for class metadata
4. **GC Initialization**: Garbage collector threads are started based on your GC algorithm selection
5. **Main Thread Creation**: The JVM creates the main thread and begins executing your `public static void main(String[] args)` method
6. **Static Initialization**: All static initializers run before main() executes
7. **Application Execution**: Your application code runs

**Key Insight:** The main thread is just another thread - it's not special from execution perspective, but it has semantic significance: when all non-daemon threads complete, the JVM terminates.

#### Memory Model: Stack vs Heap

The JVM memory model is fundamentally different from native languages. Understanding this distinction is critical for performance and debugging:

**Stack (Per-Thread, Fixed Size):**
- Stores primitive values and object references (not objects themselves)
- LIFO structure - automatically deallocated when method returns
- Fixed size, typically 1MB per thread on most platforms
- Thread-safe by design because each thread has its own stack
- Stack overflow occurs when recursion exceeds the stack size
- No garbage collection needed - automatic cleanup

**Heap (Shared, Dynamic):**
- Stores actual object instances
- Shared across all threads - requires synchronization for thread safety
- Dynamic size, managed by GC - can grow up to `-Xmx`
- Garbage collection required - dead objects must be identified and collected
- OutOfMemoryError occurs when heap exhaustion happens
- Performance-critical: allocation and GC directly impact application latency

**Critical Concept:** When you have a reference variable on the stack pointing to an object on the heap, the reference itself (typically 8-16 bytes) is on the stack, but the actual object data is on the heap. This is why passing large objects by reference is efficient (only copying the reference), but modifying objects affects all code that holds references to those objects.

#### Class Loading & Initialization

Class loading is lazy by default - a class is only loaded when first accessed. This has important implications:

- Static initializers execute during class initialization, not at JVM startup
- Final static primitives are eagerly initialized
- Static collections that hold application state can cause memory leaks if not bounded
- The same class loaded by different ClassLoaders are considered different classes (important for modularity and security)

### Memory Management: Metaspace

In Java 8+, Metaspace replaced PermGen:

- **Metaspace location**: Native memory (not heap)
- **Size**: Not bounded by default, can consume all system RAM
- **Risk**: Class loader leaks cause Metaspace exhaustion
- **Best practice**: Always set `-XX:MetaspaceSize` and `-XX:MaxMetaspaceSize` in production

A common issue: dynamically generated classes (via bytecode generation or reflection) can leak if ClassLoaders are held in memory, filling Metaspace until system crash.

### The Java Type System

Java's type system provides compile-time safety through static typing. However, type erasure (removal of generic information at runtime) creates specific challenges:

```
List<String> stringList = new ArrayList<>();
List<Integer> intList = new ArrayList<>();
// At runtime, both are simply "List" - generic information is erased
// This is why you can't do: new List<String>[10] (arrays must know element type at runtime)
```

This has profound implications for API design - you cannot differentiate between `List<String>` and `List<Integer>` at runtime without external markers.

---

## DATA STRUCTURES & BIG O

### Time Complexity Analysis: The Big O Framework

Big O notation represents the upper bound on how an algorithm's execution time or space grows with input size. Understanding Big O is essential for system design because it predicts scalability:

- **O(1)**: Constant time - independent of input size (dictionary lookup, array access by index)
- **O(log n)**: Logarithmic - halves the problem space each step (binary search, balanced tree operations)
- **O(n)**: Linear - proportional to input size (array scan, list traversal)
- **O(n log n)**: Linearithmic - n operations each taking log n work (efficient sorting like merge/quick sort)
- **O(n²)**: Quadratic - nested loops, significant for small n but catastrophic for large n
- **O(2^n)**: Exponential - typically intractable for large n (recursive solution without memoization)

**Critical understanding:** It's not just about the absolute time, it's about how it scales. A O(n²) algorithm on 1M items is 10^12 operations - seconds to minutes. Same algorithm on 1B items becomes impractical.

### Core Data Structures Comparison

#### ArrayList (Dynamic Array)

**Underlying concept:** Maintains an internal array with dynamic resizing. When capacity is exceeded, a new array (typically 1.5x larger) is created and elements are copied.

- **Search (by index)**: O(1) - direct array access
- **Search (by value)**: O(n) - must scan entire array
- **Insert at end**: O(1) amortized - O(n) occasionally when resizing
- **Insert at beginning**: O(n) - must shift all elements
- **Delete**: O(n) - must shift elements to fill gap
- **Space**: O(n)

**Use Case:** When you need frequent random access (index-based), few structural modifications. Optimal for cache locality because elements are contiguous in memory.

**Warning:** Calling `.contains()` in a loop is O(n²) - a common performance bug.

#### LinkedList (Doubly-Linked Node Structure)

**Underlying concept:** Each node holds a value and pointers to previous/next nodes. No contiguous memory requirement.

- **Search (by index)**: O(n) - must traverse from head/tail
- **Search (by value)**: O(n) - linear scan
- **Insert at known position**: O(1) + O(n) to find position = O(n) typically
- **Insert at beginning/end**: O(1) - if you have direct reference to head/tail
- **Delete**: O(1) + O(n) to find position = O(n) typically
- **Space**: O(n) + overhead (extra pointers per node)

**Use Case:** Frequent insertions/deletions at known positions, or when you need to iterate in both directions. **Actually rarely optimal** - ArrayList is usually better due to cache locality.

#### HashMap (Hash Table with Chaining/Open Addressing)

**Underlying concept:** Maps keys to array indices using a hash function. Collisions are resolved via chaining or open addressing. The choice of hash function critically affects performance.

- **Search**: O(1) average, O(n) worst-case (all hash collisions)
- **Insert**: O(1) average, O(n) worst-case
- **Delete**: O(1) average, O(n) worst-case
- **Space**: O(n)
- **Load factor trigger**: When map becomes ~75% full, rehashing occurs (O(n) operation)

**Critical implications:** 
- Worst-case O(n) is theoretical but possible (adversarial inputs with hash collisions)
- In practice, with good hash functions and proper load factor management, operates at O(1)
- Rehashing is expensive - avoid creating large HashMaps inside loops

#### TreeMap (Balanced Binary Search Tree - Red-Black Tree)

**Underlying concept:** Maintains a self-balancing binary search tree. Every operation involves tree traversal maintaining O(log n) invariant.

- **Search**: O(log n) - guaranteed
- **Insert**: O(log n) - finds position and rebalances
- **Delete**: O(log n) - finds and removes, rebalances
- **Iteration in sorted order**: O(n)
- **Space**: O(n)

**Use Case:** When you need sorted order or range queries, or when you need guaranteed O(log n) performance (avoiding HashMap's worst-case O(n)).

#### HashSet (Hash Table without Values)

**Underlying concept:** Backed by a HashMap, stores only keys (and "dummy" values).

- Same performance characteristics as HashMap
- Use when you need membership testing and ordering doesn't matter
- CopyOnWriteArraySet is rarely useful despite existing

#### ConcurrentHashMap (Thread-Safe Hash Map)

**Underlying concept:** Instead of synchronizing the entire map, divides into segments (buckets). Each segment has its own lock, enabling concurrent reads and writes to different segments.

- **Search**: O(1) average, no locking required for reads
- **Insert/Delete**: O(1) average with segment-level locking
- **Thread safety**: Multiple threads can modify different segments simultaneously
- **Performance**: Significantly better than `Collections.synchronizedMap()` for concurrent workloads

**Critical difference from synchronized HashMap:** 
- Doesn't support atomic iteration - iterators may reflect partial updates
- No way to atomically get-and-set across the entire map safely
- But individual operations are atomic and lock-contention is minimal

**Never use:** `Collections.synchronizedMap()` - it locks the entire map for every operation.

### Selection Decision Matrix

| Need | Use | Why |
|------|-----|-----|
| Random access, few changes | ArrayList | O(1) access, good cache locality |
| Frequent insertions/deletions at known position | LinkedList | O(1) operations, but rarely optimal in practice |
| Key-value lookup, unordered | HashMap | O(1) average, simplest API |
| Key-value with sorted keys | TreeMap | O(log n) guaranteed, range queries |
| Unique values, unordered | HashSet | Backed by HashMap |
| Thread-safe key-value | ConcurrentHashMap | Segment locking, concurrent reads/writes |
| Thread-safe list | CopyOnWriteArrayList | O(n) writes, O(1) reads, good for mostly-reads |

---

## OBJECT-ORIENTED PROGRAMMING

### The Four Pillars of OOP

OOP provides a paradigm for organizing code through objects that encapsulate both data and behavior. The four core concepts directly impact design quality:

#### 1. Encapsulation

**Principle:** Hide internal implementation details, expose only necessary interface.

**Implications:**
- Data should be private; access through public getters/setters
- Internal methods should be private; only public methods form the contract
- Hiding implementation allows refactoring without breaking consumers
- Enables invariant enforcement - setter can validate before assignment

**Example thought process:** A `BankAccount` class shouldn't allow setting balance directly to negative. Encapsulation allows us to enforce: `if (newBalance < 0) throw new IllegalArgumentException()` in a validated setter.

#### 2. Inheritance

**Principle:** Derive new classes from existing classes, establishing "is-a" relationships.

**Mechanism:**
- Subclass inherits all non-private members of superclass
- Method overriding allows subclasses to provide specialized implementations
- Constructor chaining via `super()` ensures proper initialization

**Caution:** Inheritance creates tight coupling and deep hierarchies are fragile. Modern practice favors composition over inheritance.

**Critical concept:** Virtual method dispatch means that the actual method called is determined at runtime based on object type, not reference type. Understanding this is essential for polymorphism.

#### 3. Polymorphism

**Principle:** Objects of different types can be used through a common interface.

**Two forms:**
- **Compile-time (Method Overloading)**: Same method name, different parameters. Resolved at compile time.
- **Runtime (Method Overriding)**: Subclass provides different implementation. Resolved at runtime via virtual method table.

**Architectural significance:** Allows designing to interfaces, not implementations. Code depends on abstraction, enabling flexibility and testability.

**Example:** A `PaymentProcessor` depends on `PaymentGateway` interface, not `StripeGateway` concrete class. This enables switching payment providers without code changes.

#### 4. Abstraction

**Principle:** Define abstract classes and interfaces to establish contracts without specifying implementation.

**Abstract Class vs Interface:**
- **Abstract Class**: Can have state, constructors, protected methods. Represents hierarchical "is-a" relationships.
- **Interface**: Pure contract, no state. Represents capability "can do". Multiple inheritance is supported.

**Modern Java:** With default methods (Java 8+), interfaces can have implementations. The distinction becomes more subtle, but conceptual difference remains: interface is a contract, abstract class is a shared foundation.

### The Liskov Substitution Principle in OOP

**Rule:** A subclass should be usable wherever its superclass is expected without breaking the program.

**Violation example:** 
```
class Bird { void fly() { } }
class Penguin extends Bird { 
    void fly() { throw new UnsupportedOperationException(); } // ← LSP violation
}
```

A function expecting `Bird` and calling `fly()` will crash when passed a `Penguin`. The contract is violated.

**Correct design:** Use composition or proper abstraction:
```
interface Flyable { void fly(); }
class Bird implements Flyable { void fly() { } }
class Penguin { } // No false contract
```

---

## SPRING FRAMEWORK FUNDAMENTALS

### Inversion of Control (IoC) Container

The Spring IoC container is the **heart of Spring**. It manages the complete lifecycle of application objects (beans) and their dependencies.

#### The Problem Spring Solves

Traditional code creates and manages dependencies manually:
```
UserService service = new UserService(new PostgresUserRepository());
```

**Issues:**
- Hard-coded dependencies create tight coupling
- Testing requires instantiating entire dependency graph
- Switching implementations (e.g., to MongoDB) requires code changes
- Dependencies are scattered across the codebase

#### Spring's Solution: IoC Container

Spring assumes responsibility for:
1. **Creating objects (beans)** according to configuration
2. **Wiring dependencies** (dependency injection)
3. **Managing lifecycle** (initialization, destruction)
4. **Resolving circular dependencies** (via lazy initialization or setter injection)

**Container as Authority:** Rather than your code creating objects, the container creates them and injects into your classes. This inversion of control simplifies code and improves testability.

#### The Bean Lifecycle (6 Phases)

Understanding the exact sequence is critical for debugging initialization issues:

1. **Instantiation**: Constructor is called. Bean instance created but not yet configured.

2. **Populate Properties**: Spring sets properties marked with `@Value` or `@Autowired`. This includes field injection.

3. **Aware Callbacks**: If bean implements `BeanNameAware`, `ApplicationContextAware`, etc., Spring calls those setter methods so bean can reference container or its name.

4. **@PostConstruct Method**: Any method annotated with `@PostConstruct` is invoked. Common for initialization logic (opening connections, loading caches).

5. **afterPropertiesSet()**: If bean implements `InitializingBean` interface, `afterPropertiesSet()` is called. Legacy approach, `@PostConstruct` preferred.

6. **Proxy Creation**: If bean has aspects (like `@Transactional`), Spring wraps it with a proxy. THIS IS CRITICAL - the actual bean returned to you might be different from the object created in phase 1.

**Critical implications:**
- Methods can't be `private` with `@PostConstruct` or they won't be called
- If you store a reference to `this` in `@PostConstruct`, you might have the original object, not the proxy
- Circular dependencies can occur if you're not careful with constructor injection

#### Bean Scopes

**Scope determines how many instances are created and their lifecycle:**

- **Singleton** (default): One instance per container, shared application-wide. Thread-safe by design... or should be.
- **Prototype**: New instance created for every injection. Container doesn't manage lifecycle after creation.
- **Request** (web): New instance per HTTP request. Stored in request scope, destroyed after request completes.
- **Session** (web): New instance per HTTP session. Destroyed when session expires.

**Critical decision:** Most beans should be singleton (stateless), but injecting singleton into prototype creates issues - singleton always sees the same prototype instance.

### Dependency Injection Methods

#### Constructor Injection (Recommended)

**Mechanism:** Dependencies are passed via constructor parameters.

**Advantages:**
- Dependencies visible in constructor signature - clear contract
- Immutability - can use `final` fields
- Fail-fast - if dependency not found, injection fails at startup
- Easy to test - pass mock objects to constructor

**Disadvantages:**
- Not suitable for optional dependencies
- Can lead to constructor with many parameters (code smell indicating too many responsibilities)

#### Setter Injection

**Mechanism:** Dependencies are set via public setter methods.

**Advantages:**
- Good for optional dependencies - can be omitted
- Supports circular dependencies (both beans can be created, then dependencies set)
- Non-invasive - existing classes don't need constructor changes

**Disadvantages:**
- Objects mutable after construction - harder to reason about
- Dependency not obvious from class signature
- Can forget to set dependency, creating partially initialized object

#### Field Injection (@Autowired on field)

**Mechanism:** Spring reflects and injects directly into fields.

**Advantages:**
- Concise - minimal code
- Works in legacy code without constructors

**Disadvantages:**
- Hard to test - can't pass mock via constructor
- Hidden dependencies - not visible in method signatures
- Encourages injection of too many dependencies
- NullPointerException if dependency not found and field accessed

**Best practice:** Avoid field injection. Use constructor injection for required dependencies, setter injection for optional.

### The Application Context

The `ApplicationContext` is Spring's implementation of the IoC container. It's hierarchical:

- **Root Context**: Shared across entire application, contains services, repositories
- **Servlet Context** (per DispatcherServlet): Contains web-specific beans like controllers, view resolvers

**Implications:**
- Beans in servlet context can see root context beans, but not vice versa
- Multiple DispatcherServlets each get their own context
- Circular references between root and servlet contexts will cause startup failure

---

## SPRING BOOT & ECOSYSTEM

### What is Spring Boot?

Spring Boot is an opinionated framework built on top of Spring Framework. It doesn't replace Spring; it simplifies Spring configuration and accelerates development.

**Core philosophy:** Convention over configuration - assume reasonable defaults that work for 80% of use cases.

#### Spring Starters: Dependency Management

A **Starter is a Maven POM** that aggregates related dependencies and provides auto-configuration.

**Example:** Adding `spring-boot-starter-web` to your pom.xml automatically includes:
- Spring Web (MVC)
- Spring Core
- Embedded Tomcat
- Jackson (JSON serialization)
- Logging framework
- And transitively, all their dependencies

**Without Starter:** You'd manually specify 20+ dependencies. With Starter: one dependency.

**Key Starters:**

| Starter | Provides | Purpose |
|---------|----------|---------|
| spring-boot-starter-web | Spring MVC, Tomcat | Build REST APIs and web applications |
| spring-boot-starter-data-jpa | Spring Data, Hibernate | Database access with ORM |
| spring-boot-starter-security | Spring Security | Authentication and authorization |
| spring-boot-starter-kafka | Spring Kafka client | Kafka producer/consumer |
| spring-boot-starter-test | JUnit, Mockito, TestContainers | Testing framework |
| spring-boot-starter-actuator | Metrics, health checks | Production monitoring |
| spring-boot-starter-cache | Caching providers | Application-level caching |

#### Auto-Configuration: Magic Under the Hood

When Spring Boot starts, it scans classpath for `@Configuration` classes marked with `@ConditionalOnClass`, `@ConditionalOnProperty`, etc.

**Example logic:**
- If `spring-boot-starter-web` is on classpath AND `DispatcherServlet` is missing, auto-configure it
- If `@EnableTransactionManagement` isn't set but Spring Data is present, enable it
- If Redis client is on classpath, auto-configure Redis connection

**Critical understanding:** Auto-configuration uses conditional logic. You can disable via `application.properties`:
```
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

This is essential when auto-configuration conflicts with your custom configuration.

### Application Properties and Profiles

Configuration is externalized via `application.properties` or `application.yml`:

```properties
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
server.port=8080
server.servlet.context-path=/api
```

**Profiles** enable environment-specific configuration:
- `application-dev.properties`: Development overrides
- `application-prod.properties`: Production overrides
- `application-test.properties`: Test overrides

Active profile is set via `spring.profiles.active` environment variable. This decouples configuration from code.

**Best practice:** Never hardcode sensitive data (passwords, API keys) in properties. Use environment variables or external vaults.

---

## DESIGN PATTERNS IN SPRING

### Singleton Pattern

**Pattern definition:** Ensures only one instance of a class exists application-wide.

**Spring's implementation:** By default, all Spring beans are singletons. The container creates one instance and caches it.

**Thread-safety consideration:** Singleton instances are shared across threads. Your singleton beans must be thread-safe:
- Use immutable objects
- If mutable state, use `synchronized` or atomic operations
- Better: keep beans stateless

**Anti-pattern:** Storing request-specific data in a singleton bean. That data would be shared across all requests, causing data leaks.

**Use case:** Services, repositories, configuration objects - anything stateless that shouldn't be instantiated repeatedly.

### Factory Pattern

**Pattern definition:** Create objects without specifying exact classes, using a factory method.

**Spring's implementation:** Via `@Configuration` and `@Bean`:

```
@Configuration
public class DatabaseConfig {
    @Bean
    public DataSource dataSource() {
        return new HikariDataSource(...);
    }
}
```

The `dataSource()` method is a factory - it creates DataSource instances. The container calls it and manages the returned object.

**Benefit:** Encapsulates complex creation logic. If you need to switch between HikariDataSource and other implementations, change only the factory.

**Use case:** Creating complex objects with specific configuration, adapting creation based on properties, creating different implementations dynamically.

### Strategy Pattern

**Pattern definition:** Define a family of algorithms, encapsulate each, and make them interchangeable.

**Spring's implementation:** Multiple implementations of an interface, injected into context:

```
interface PaymentProcessor {}
class CreditCardProcessor implements PaymentProcessor {}
class PayPalProcessor implements PaymentProcessor {}
class BitcoinProcessor implements PaymentProcessor {}
```

At runtime, based on configuration or logic, inject the desired implementation. The client code (OrderService) only depends on the interface.

**Benefit:** Enables different payment methods without modifying OrderService. Add new processors by adding new implementations.

**Use case:** Multiple implementations of a business concept with different behaviors.

### Decorator Pattern

**Pattern definition:** Attach additional responsibilities to an object dynamically without modifying its structure.

**Spring's implementation:** Via interceptors and filters. For example, adding logging to all web requests:

```
@Component
class LoggingFilter implements Filter {
    public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain) {
        log("Request: " + req);
        chain.doFilter(req, res);  // Pass to next filter
        log("Response: " + res);
    }
}
```

The filter decorates the request/response with logging without modifying the servlet.

**Use case:** Cross-cutting concerns like logging, security, caching, metric collection.

### Observer Pattern (Pub/Sub)

**Pattern definition:** Define a one-to-many dependency where when one object changes state, dependent objects are notified automatically.

**Spring's implementation:** Via `ApplicationEvent` and `@EventListener`:

When something important happens, publish an event:
```
applicationContext.publishEvent(new UserCreatedEvent(user));
```

Other components listen:
```
@EventListener
public void onUserCreated(UserCreatedEvent event) {
    sendWelcomeEmail(event.getUser());
}
```

**Benefit:** Decouples components. UserService doesn't need to know about email sending. Just publish event, others handle side effects.

**Use case:** Domain events, triggering async operations, loose coupling between features.

---

## PROXY PATTERN DEEP DIVE

The Proxy pattern is fundamental to Spring because so many features (`@Transactional`, `@Cacheable`, `@Async`) rely on it.

### What is a Proxy?

A proxy is an **object that acts as a stand-in for another object**. It intercepts method calls to the original object and can add behavior before/after the real method executes.

### Why Spring Uses Proxies

Consider `@Transactional`:

```
@Transactional
public void transferMoney(Account from, Account to, double amount) {
    from.debit(amount);
    to.credit(amount);
}
```

Without proxies, Spring would need to modify the bytecode of this method. With proxies:

1. Spring wraps your `AccountService` with a `ProxyAccountService`
2. When someone calls `transferMoney()`, they actually call the proxy
3. Proxy intercepts, starts transaction, calls real method, commits/rollbacks
4. Client never knows - appears to call the original method

### Proxy Implementation Types

#### JDK Dynamic Proxy

**Mechanism:** Uses Java reflection (java.lang.reflect.Proxy) to create a proxy at runtime.

**Requirements:**
- Target class must implement an interface
- Creates a proxy that implements the same interface

**Characteristics:**
- Fast creation (reflection + bytecode generation done at runtime)
- Slower method invocation (reflection overhead when calling method)
- Works only with interfaces

**When used:** If your service implements an interface, Spring uses JDK proxy by default.

#### CGLIB Proxy

**Mechanism:** Uses bytecode generation to create a subclass of target class at runtime.

**Requirements:**
- No interface needed - works with concrete classes
- Enhances the actual class via subclassing

**Characteristics:**
- Slower creation (bytecode generation is complex)
- Faster method invocation (direct method call, no reflection)
- Works with concrete classes

**When used:** If your service doesn't implement an interface, or you explicitly request CGLIB.

### Proxy Selection Logic

Spring uses this logic to decide:

1. If target class implements interface → JDK Proxy (default)
2. If `proxyTargetClass=true` in `@Transactional` → CGLIB
3. If no interface → CGLIB (forced)

### Critical Implications of Proxies

#### Private Methods Don't Get Proxied

```
@Transactional
private void privateMethod() { }  // Transaction won't work!
```

Why? The proxy can't override private methods (access modifier). Only public/protected/package-private methods.

**Common bug:** Developer adds `@Transactional` to a private method, tests pass (calling from public), production fails (proxy doesn't wrap private).

#### Calling Another Method in Same Class

```
@Service
public class UserService {
    @Transactional
    public void createUser(User user) {
        user.setId(generateId());
        saveUser(user);  // This calls proxy!
    }
    
    @Transactional
    private void saveUser(User user) { }
}
```

When `createUser()` calls `saveUser()`, it's calling `this.saveUser()` (directly, not through proxy). So `saveUser()`'s `@Transactional` never executes.

**Solution:** Call through proxy, or refactor into separate class.

#### Storing `this` Reference

```
@PostConstruct
public void init() {
    MyClass self = this;  // Reference to... proxy or real object?
}
```

`this` always refers to the real object, not the proxy. If you store this and later call a method through it, proxies won't apply. This is rarely an issue but important to know.

### Proxy Performance Implications

**Creation cost:** CGLIB slower to create than JDK Proxy.

**Invocation cost:** JDK Proxy has reflection overhead (slower than CGLIB).

**Net effect:** JDK Proxy generally preferred because creation happens once at startup, but invocation happens millions of times.

---

## SOLID PRINCIPLES

SOLID principles guide object-oriented design for maintainability, scalability, and testability. They're not laws but guidelines that prevent common design pitfalls.

### S - Single Responsibility Principle (SRP)

**Definition:** A class should have one reason to change.

**Interpretation:** Each class should encapsulate a single concern. If multiple reasons exist to change a class, responsibilities should be separated.

**Bad example:**
```
class UserService {
    public void createUser(UserData data) { }
    public void sendWelcomeEmail(User user) { }
    public void logUserActivity(String action) { }
    public boolean validateEmail(String email) { }
    public void updateUserPreferences(User user) { }
}
```

This class changes if:
- User creation logic changes
- Email format changes
- Logging framework changes
- Email validation rules change
- Preference storage changes

**Good example:**
```
class UserService {
    public void createUser(UserData data) { }  // User creation only
}

class EmailService {
    public void sendWelcomeEmail(User user) { }
}

class UserRepository {
    public void save(User user) { }
}
```

**Why it matters:**
- Changes to email logic don't affect UserService
- Email service can be tested independently
- Multiple teams can work on different services without conflicts
- Reusability: EmailService can be used by other services

### O - Open/Closed Principle (OCP)

**Definition:** Classes should be open for extension but closed for modification.

**Interpretation:** When you need new functionality, you should be able to add it without modifying existing code. This prevents breaking existing functionality.

**Bad example (Violates OCP):**
```
class PaymentProcessor {
    public void process(String type, double amount) {
        if ("CREDIT".equals(type)) {
            processCreditCard(amount);
        } else if ("PAYPAL".equals(type)) {
            processPayPal(amount);
        } else if ("BITCOIN".equals(type)) {
            processBitcoin(amount);
        }
    }
}
```

To add a new payment method (GooglePay), you must modify `process()`. Risk of introducing bugs in existing payment types.

**Good example (Follows OCP):**
```
interface PaymentGateway {
    void process(double amount);
}

class CreditCardGateway implements PaymentGateway { }
class PayPalGateway implements PaymentGateway { }
class BitcoinGateway implements PaymentGateway { }
// Add GooglePayGateway without modifying PaymentProcessor

class PaymentProcessor {
    private PaymentGateway gateway;
    
    public void process(double amount) {
        gateway.process(amount);  // Works for ANY gateway
    }
}
```

To add GooglePay, create `GooglePayGateway`, inject it. No changes to `PaymentProcessor`.

**Why it matters:**
- Existing code is stable - less risk of regression
- New features don't affect legacy functionality
- Scales to growing number of implementations
- Better testability - mock any PaymentGateway

### L - Liskov Substitution Principle (LSP)

**Definition:** Objects of a superclass should be replaceable with objects of its subclasses without breaking functionality.

**Interpretation:** Subtypes must preserve the contract of their supertypes. A subclass shouldn't throw exceptions where the superclass succeeds.

**Bad example (Violates LSP):**
```
class Bird {
    public void fly() { }
}

class Penguin extends Bird {
    public void fly() {
        throw new UnsupportedOperationException("Penguins can't fly");
    }
}
```

Code expecting `Bird` and calling `fly()` will crash when given `Penguin`. The contract is violated.

**Good example (Follows LSP):**
```
interface Flyable {
    void fly();
}

class Bird implements Flyable {
    public void fly() { /* flap wings */ }
}

class Penguin {
    // Doesn't implement Flyable - no false promise
    public void swim() { }
}
```

Now, functions expecting `Flyable` won't receive `Penguin`. Type system prevents the error.

**Why it matters:**
- Polymorphism works as designed
- Subclasses are predictable - won't surprise with exceptions
- Type hierarchy reflects reality
- Prevents hidden assumptions

### I - Interface Segregation Principle (ISP)

**Definition:** Clients shouldn't depend on interfaces they don't use.

**Interpretation:** Prefer many specific interfaces over one fat interface. Don't force implementers to implement methods they don't need.

**Bad example (Fat interface):**
```
interface Worker {
    void work();
    void eat();
    void sleep();
    void manage();
    void report();
}
```

A `Robot` implementing `Worker` must implement `eat()` and `sleep()` even though robots don't do those.

**Good example (Segregated interfaces):**
```
interface Worker {
    void work();
}

interface Human {
    void eat();
    void sleep();
}

interface Manager {
    void manage();
    void report();
}

class Employee implements Worker, Human, Manager { }
class Robot implements Worker { }
```

Now `Robot` only implements what's relevant.

**Why it matters:**
- Classes don't carry baggage of unused methods
- Interfaces are cohesive and focused
- Easier to test - mock only needed interfaces
- Clearer contracts

### D - Dependency Inversion Principle (DIP)

**Definition:** High-level modules shouldn't depend on low-level modules. Both should depend on abstractions.

**Interpretation:** Don't let your business logic directly instantiate concrete dependencies. Instead, depend on interfaces and let the container inject implementations.

**Bad example (Violates DIP):**
```
class OrderService {
    private UserRepository repo = new PostgresUserRepository();  // Direct instantiation
    
    public void createOrder(Order order) {
        User user = repo.findById(order.getUserId());
        // ...
    }
}
```

`OrderService` (high-level) depends on `PostgresUserRepository` (low-level). Can't swap to MongoDB without code change.

**Good example (Follows DIP):**
```
class OrderService {
    private UserRepository repo;  // Abstraction
    
    @Autowired
    public OrderService(UserRepository repo) {  // Injected
        this.repo = repo;
    }
    
    public void createOrder(Order order) {
        User user = repo.findById(order.getUserId());
    }
}
```

`OrderService` depends on `UserRepository` interface. Implementation is injected at runtime.

**Why it matters:**
- Easy to swap implementations
- High-level logic is stable
- Better testability - inject mock repositories
- Decouples modules
- Core principle behind Spring's IoC container

---

## TRANSACTIONS: ACID & SAGA

### ACID Properties

ACID defines the guarantee of reliable database transactions.

#### Atomicity (All or Nothing)

**Definition:** A transaction is an indivisible unit. Either all operations succeed, or none do.

**Example:** Transferring money from Account A to Account B:
- Debit from A
- Credit to B

If system crashes after debit but before credit, atomicity ensures both are rolled back. Money doesn't disappear or duplicate.

**Implementation:** Transaction log (Write-Ahead Logging). Before committing to disk, log the transaction. If crash, replay from log or rollback.

**Cost:** Extra I/O for logging, performance trade-off for safety.

#### Consistency (Valid State to Valid State)

**Definition:** Database moves from one valid state to another. Not partially updated states visible.

**Example:** If business rule is "account balance >= 0", transaction must leave database in state where all accounts satisfy this.

**Implementation:** Constraints, triggers, application logic, referential integrity checks.

**Note:** "Consistency" means different things in different contexts (ACID vs. CAP theorem). Here it means data validity constraints.

#### Isolation (No Interference)

**Definition:** Concurrent transactions don't interfere with each other. Each sees a consistent view.

**Isolation levels (weakest to strongest):**

1. **Read Uncommitted**: Transaction reads uncommitted changes from other transactions (Dirty Read). Almost never used due to data corruption risk.

2. **Read Committed**: Transaction only reads committed data. Avoids dirty reads but may re-read different values in same transaction (Non-Repeatable Read).

3. **Repeatable Read**: Transaction's view is consistent - repeated reads return same values. But phantom reads possible (new rows added by other transactions).

4. **Serializable**: Highest isolation. Transactions execute as if sequentially. No dirty reads, non-repeatable reads, or phantom reads. Significant performance cost due to locking.

**Practical choice:** Most systems use Read Committed (good isolation, reasonable performance). Serializable only when necessary.

**Performance trade-off:** Stronger isolation means more locking, lower concurrency.

#### Durability (Persistence)

**Definition:** Once committed, data persists even after system failure.

**Implementation:**
- Write to disk before acknowledging commit
- Replication to multiple nodes
- Database writes to persistent storage, not cache

**Performance cost:** Extra I/O latency before commit returns.

**Trade-off:** You can optimize by acknowledging commit before all replication completes (accepting some data loss risk), or wait for full durability (slower).

### Transactions in Spring: @Transactional

Spring's `@Transactional` annotation enables declarative transaction management:

```
@Transactional
public void transferMoney(Account from, Account to, double amount) {
    from.debit(amount);
    to.credit(amount);
    accountRepository.save(from);
    accountRepository.save(to);
}
```

**What happens:**
1. Spring wraps method with proxy
2. Proxy starts transaction before method
3. Method executes (if exception, rollback)
4. Proxy commits transaction after method

**Key behavior:**
- **Rollback on unchecked exceptions** (RuntimeException and subclasses)
- **No rollback on checked exceptions** by default (can be configured)
- **Propagation**: How nested transactions are handled
- **Isolation**: Which isolation level to use

**Propagation levels:**

| Level | Behavior |
|-------|----------|
| REQUIRED (default) | Use existing transaction if present, create new if not |
| REQUIRES_NEW | Always create new transaction (suspend existing) |
| NESTED | Create nested transaction (savepoint) - can rollback partially |
| SUPPORTS | Use transaction if present, non-transactional if not |

**Critical mistake:** Using REQUIRES_NEW for audit logging thinking it survives main transaction rollback is wrong if main transaction is rolled back, the entire connection is rolled back.

### SAGA Pattern: Distributed Transactions

ACID transactions work well for single database, but microservices span multiple databases. SAGA is a pattern for maintaining consistency across services.

#### The Problem

In microservices, you can't use traditional transactions:
- User Service has `users` table
- Order Service has `orders` table
- Payment Service has `payments` table

Creating an order requires:
1. Reserve inventory (Inventory Service)
2. Create order (Order Service)
3. Process payment (Payment Service)
4. Send confirmation (Email Service)

If payment fails, you need to rollback previous steps. But they're in different databases!

#### Solution: SAGA Pattern

SAGA is a **sequence of local transactions** coordinated to maintain consistency. Two approaches:

#### Choreography (Event-Driven)

Each service publishes events when its transaction completes. Other services listen and act:

1. **Order Service**: Creates order (transaction 1), publishes `OrderCreated` event
2. **Payment Service**: Listens, processes payment (transaction 2), publishes `PaymentProcessed`
3. **Inventory Service**: Listens, reserves inventory (transaction 3), publishes `InventoryReserved`
4. **Email Service**: Listens, sends confirmation

**Advantages:**
- Loose coupling - services don't know about each other
- Simple to understand - event flow is clear
- Scales well horizontally

**Disadvantages:**
- Hard to debug - flow scattered across services
- Circular dependencies possible
- Requires careful event ordering

**Correctness consideration:** If payment fails, Payment Service publishes `PaymentFailed`. Other services listen and compensate (e.g., Inventory Service releases reserved stock).

#### Orchestration (Centralized Coordinator)

A central orchestrator (Saga Coordinator) tells each service what to do:

1. Orchestrator tells Order Service: Create order
2. Order Service responds: Created, saga ID 123
3. Orchestrator tells Payment Service: Process payment for saga 123
4. Payment Service responds: Success or Failure
5. Orchestrator decides: Continue or compensate

**Advantages:**
- Centralized flow - easier to understand and debug
- Coordinator controls success criteria
- Circular dependencies avoided

**Disadvantages:**
- Coordinator can become bottleneck
- Tighter coupling - each service knows orchestrator

**Compensating transactions:** If step 3 fails, orchestrator tells Order Service: Compensate (cancel order). Each service must implement compensation logic.

#### SAGA vs ACID

| Aspect | ACID | SAGA |
|--------|------|------|
| Scope | Single database | Multiple services/databases |
| Consistency | Immediate | Eventual |
| Rollback | Atomic | Compensating transactions |
| Complexity | Simple | Complex |
| Latency | Low | High (multiple services involved) |

**When to use SAGA:** Microservices, where services are distributed and eventual consistency is acceptable.

**When to use ACID:** Single database, or when immediate consistency is mandatory (rare).

---

## MESSAGE QUEUES: KAFKA & RABBITMQ

### Messaging Patterns: Why Queues Matter

Direct synchronous communication between services creates tight coupling:
```
OrderService → (REST call) → InventoryService
```

If InventoryService is down, OrderService blocks. Fragile.

Message queues decouple services:
```
OrderService → (publish event) → Kafka Topic → InventoryService (subscribes)
```

OrderService doesn't care if InventoryService is down. Eventually, InventoryService will process the message.

### Kafka: Distributed Event Streaming Platform

Kafka is fundamentally different from traditional message queues (like RabbitMQ). It's built for **event streaming at scale**.

#### Kafka Architecture

**Broker:** A Kafka server. Multiple brokers form a cluster for high availability and throughput.

**Topic:** Logical channel for messages. Like a publish/subscribe subject.

**Partition:** Topics are divided into partitions. Each partition is an ordered, immutable log of messages.

**Replication:** Each partition is replicated across multiple brokers for fault tolerance.

**ISR (In-Sync Replicas):** Brokers that are up-to-date with leader replica. Only ISR members are considered for failover.

**Example topology:**
```
Topic: orders (3 partitions, replication factor 3)
├─ Partition 0: [msg1, msg2, msg3] (Leader: Broker1, Replicas: Broker2, Broker3)
├─ Partition 1: [msg4, msg5, msg6] (Leader: Broker2, Replicas: Broker3, Broker1)
└─ Partition 2: [msg7, msg8, msg9] (Leader: Broker3, Replicas: Broker1, Broker2)

Broker 1 leads partion 0, follows partitions 1 and 2
Broker 2 leads partition 1, follows partitions 0 and 2
Broker 3 leads partition 2, follows partitions 0 and 1
```

#### Producer Guarantees

**At-Most-Once (acks=0):**
- Producer sends message and doesn't wait for acknowledgment
- If broker crashes before persisting, message is lost
- Fastest, but unreliable
- Use case: Metrics that losing a few is acceptable

**At-Least-Once (acks=1 or acks=leader_ack):**
- Producer waits for leader to acknowledge it has the message
- If leader crashes before replicating to followers, followers see old state, message lost when leader recovers
- But producer doesn't know about crash immediately, so retries
- Problem: Duplicate messages possible (producer retries, but message was actually persisted)
- Use case: Most applications need at-least-once

**Exactly-Once (acks=all, enable.idempotence=true, transactional):**
- Producer waits for all ISR members to acknowledge
- Broker deduplicates based on producer ID and sequence number
- Atomic writes across partitions (transactions)
- No duplicates even if producer retries
- Slowest, but most reliable
- Use case: Financial transactions, where duplicates are catastrophic

#### Consumer Groups and Offsets

**Consumer Group:** Multiple consumers can form a group, collectively consuming a topic.

**Partition assignment:** Kafka assigns partitions to consumers such that each partition is consumed by only one consumer in the group.

**Offset:** Position in a partition. Consumers track offsets to know what they've read.

**Example:**
```
Topic: orders, 3 partitions
Consumer Group: order-processors, 3 consumers

┌─ Partition 0 → Consumer A (offset 100, reading msg 101)
├─ Partition 1 → Consumer B (offset 50, reading msg 51)
└─ Partition 2 → Consumer C (offset 200, reading msg 201)
```

If Consumer A dies, Partition 0 is reassigned to one of the remaining consumers.

#### Offset Management Patterns

**Auto-commit:** Kafka automatically commits offset periodically.
- Pro: Simple
- Con: Losing a message between commit and processing (offset committed, then crash before processing finishes)

**Manual commit after processing:** Application explicitly commits offset after processing.
- Pro: Guarantees message was processed before offset commits
- Con: More code, risk of forgetting to commit

**Idempotent processing:** Application ensures processing a message multiple times has same effect as processing once.
- Pro: Can safely retry without deduplication logic
- Con: Requires application logic (e.g., check if already processed)

### RabbitMQ: Traditional Message Broker

RabbitMQ is a more traditional message broker, different architecture from Kafka.

#### RabbitMQ Architecture

**Exchange:** Receives messages from producers, routes to queues based on routing rules (like a post office).

**Queue:** Holds messages until consumed. Can have multiple consumers.

**Binding:** Rule connecting exchange to queue.

**Message flowing:**
```
Producer → Exchange → Binding rules → Queue → Consumer
```

#### Exchange Types

**Direct:** Routes to queue matching the routing key exactly.
```
Exchange receives message with routing_key="payment.processed"
Routes to queues bound with binding_key="payment.processed"
```

**Topic:** Routes based on pattern matching.
```
binding_key="payment.*" matches routing_key="payment.success" and "payment.failed"
binding_key="order.#" matches "order.created", "order.updated", "order.shipped" (# = any number of words)
```

**Fanout:** Routes to all bound queues (broadcast).
```
All queues bound to fanout exchange receive the same message
```

**Headers:** Routes based on message headers (rarely used).

#### Kafka vs RabbitMQ

| Aspect | Kafka | RabbitMQ |
|--------|-------|----------|
| Architecture | Distributed event log | Message broker |
| Ordering | Per partition guarantee | Per queue guarantee |
| Retention | Long-term by default | Short-term, then discarded |
| Use case | Event streaming, analytics | Point-to-point, request/reply |
| Throughput | Very high (1M+ msg/sec) | High (100k+ msg/sec) |
| Complexity | Higher | Lower |
| Consumer groups | Yes (partitions assigned) | No (all consumers get all messages) |

**When to use Kafka:** Event streaming, audit trails, analytics, microservices eventing.

**When to use RabbitMQ:** Simple messaging, task queues, point-to-point communication.

---

## TESTING STRATEGIES

### Testing Pyramid

Testing broadly falls into categories based on scope and speed:

```
        /\
       /  \ E2E (Slow, broad scope)
      /────\
     /      \  Integration (Medium scope)
    /────────\
   /          \ Unit (Fast, narrow scope)
  /____________\
```

**Unit Tests:** Test single class in isolation. Mock dependencies.
- Scope: Single method or class
- Speed: Milliseconds
- Goal: Verify logic correctness
- Mocking: Heavy use of mocks

**Integration Tests:** Test how classes work together. Real or containerized dependencies.
- Scope: Multiple classes, real database
- Speed: Seconds
- Goal: Verify component interactions
- Mocking: Minimal, use testcontainers for real services

**E2E (End-to-End) Tests:** Test entire application flow from UI to database.
- Scope: Complete user journey
- Speed: Tens of seconds
- Goal: Verify system works as whole
- Mocking: None, real environment

**Best practice:** 70% unit, 20% integration, 10% E2E. Heavy unit tests are fast feedback. Light E2E tests catch real issues.

### Unit Testing Best Practices

**AAA Pattern (Arrange-Act-Assert):**
```
@Test
public void shouldCalculateDiscountFor10Items() {
    // Arrange
    PricingService service = new PricingService();
    Order order = new Order(10 items);
    
    // Act
    double total = service.calculateDiscountedPrice(order);
    
    // Assert
    assertEquals(expectedPrice, total);
}
```

**Isolating dependencies with mocks:**

When class depends on external service, mock it:
```
@Test
public void shouldNotCreateOrderIfPaymentFails() {
    // Arrange
    PaymentService mockPayment = mock(PaymentService.class);
    when(mockPayment.charge(100)).thenThrow(PaymentException.class);
    
    OrderService service = new OrderService(mockPayment);
    
    // Act & Assert
    assertThrows(PaymentException.class, () -> service.createOrder(...));
}
```

### Integration Testing Best Practices

**Use TestContainers for real dependencies:**
```
Instead of: Mock the database
Use: Real PostgreSQL running in Docker container for each test
```

**Advantages:**
- Tests real database behavior (transactions, constraints, etc.)
- Catches integration bugs that mocks miss
- But slower (spinning up containers takes time)

**Database isolation:** Each test should have clean database state.
```
@BeforeEach
public void setup() {
    clearAllTables();
}
```

### Test Categories

**Non-Regression Tests:** Automated tests preventing bugs from reappearing after fixes.
- Same test that caught the bug
- Runs after each fix to ensure bug is gone and doesn't return

**Smoke Tests:** Quick tests verifying basic functionality hasn't broken.
- Rapid feedback on major breakage
- Subset of more comprehensive tests

---

## SYSTEM DESIGN PATTERNS

### Caching Strategy

Caching is fundamental for performance at scale. But complexity increases with misuse.

#### Cache-Aside Pattern (Lazy Loading)

**Flow:**
1. Application checks cache for data
2. If hit: return from cache (fast)
3. If miss: load from database, store in cache
4. Return to application

**Advantages:**
- Only requested data is cached
- Simple to implement
- Cache failure doesn't break application (falls back to database)

**Disadvantages:**
- Cache stampede: Popular item's TTL expires, thousands of requests hit database simultaneously
- Stale data possible (TTL must be chosen carefully)

**Stale data handling:** Accept slight staleness, or use write-through pattern.

#### Write-Through Pattern

**Flow:**
1. Application writes to cache
2. Cache updates database synchronously
3. Return to application

**Advantages:**
- Data consistency: cache always consistent with database
- No stale data

**Disadvantages:**
- Slower writes (wait for database)
- Cache failure blocks writes (application can't write to database through cache)

**Use case:** When consistency is critical (financial systems).

#### Write-Behind Pattern (Write-Back)

**Flow:**
1. Application writes to cache
2. Return immediately to application
3. Cache asynchronously updates database

**Advantages:**
- Fast writes (don't wait for database)
- High throughput

**Disadvantages:**
- Potential data loss (if cache crashes before flushing to database)
- Complexity: must handle flush failures, retries

**Use case:** When throughput matters more than immediate durability.

### Redis: In-Memory Cache

**Redis** is an in-memory data structure store. It provides key-value caching with advanced features:

**Data types:**
- String: Simple key→value
- Hash: Object-like key→{field1→value1, field2→value2}
- List: Ordered collection
- Set: Unordered unique collection
- Sorted Set: Scored collection

**Persistence:**
- Snapshots (RDB): Periodic snapshots to disk
- Append-Only File (AOF): Log every command, can replay on restart

**Replication:** Master-slave replication for high availability.

**Eviction policy:** When memory is full, what to do?
- LRU (Least Recently Used): Remove least recently accessed keys
- LFU (Least Frequently Used): Remove least frequently accessed keys
- TTL: Remove keys past their TTL
- Never: Return error if full (application must handle)

**TTL Management:** Balancing freshness vs memory consumption.
- Short TTL (1 minute): Fresh data, high churn
- Long TTL (1 hour): Stale data risk, better memory efficiency
- No TTL: Never expires, fills cache

### Load Balancing

Load balancer distributes requests across multiple servers to prevent single server bottleneck.

#### Load Balancing Algorithms

**Round-Robin:** Distribute requests evenly across servers.
```
Request 1 → Server A
Request 2 → Server B
Request 3 → Server C
Request 4 → Server A (cycling)
```
**Pro:** Simple, fair distribution.
**Con:** Doesn't account for server load or capacity.

**Least Connections:** Route to server with fewest active connections.
```
Server A: 5 connections
Server B: 2 connections
Server C: 8 connections
New request → Server B
```
**Pro:** Adapts to actual load.
**Con:** Requires tracking connections.

**Weighted Round-Robin:** Servers have different capacity.
```
Server A (8-core): weight 4
Server B (4-core): weight 2
Ratio 4:2:1 = A gets 4x more requests than C
```
**Pro:** Matches server capabilities.
**Con:** Static weights don't adapt to runtime conditions.

**IP Hash:** Same client always routes to same server.
```
hash(client_ip) % num_servers = consistent server
```
**Pro:** Session sticky (user sees consistent state).
**Con:** If server dies, client's requests go to different server (session lost).

#### Health Checks

Load balancer periodically checks if server is healthy:
```
GET /health → 200 OK: healthy
GET /health → 500 error: unhealthy, remove from pool
```

Unhealthy servers are removed from rotation until they recover.

### Rate Limiting

Rate limiting prevents abuse and ensures fair resource usage.

#### Token Bucket Algorithm

**Concept:** Bucket has fixed capacity of tokens. Requests consume tokens. Tokens refill at fixed rate.

**Example:**
```
Capacity: 100 tokens
Refill rate: 10 tokens/sec

T=0s: 100 tokens, request arrives, 1 token consumed, 99 remain
T=0.1s: 100 - 1 + 1 = 100 tokens (refill), request consumed, 99 remain
T=10s: 100 tokens, 100 requests arrive, all succeed, 0 remain
T=10.1s: 10 tokens added, 10 requests queued or rejected
```

**Advantages:**
- Allows bursts up to bucket capacity
- Smooth rate limiting, not overly restrictive
- Simple to implement

**Disadvantages:**
- Needs distributed coordination for multiple servers
- Burst behavior complicates capacity planning

#### Sliding Window Algorithm

**Concept:** Track request count in a sliding time window.

**Example:**
```
Limit: 100 requests per minute

T=0s to T=60s: 100 requests allowed
T=10s: 100 requests made, no more allowed until T=70s
T=70s: First request (at T=10s) slides out of window, 1 more request allowed
```

**Advantages:**
- More precise control
- No burst anomalies

**Disadvantages:**
- Higher memory (track timestamps)
- More complex calculation

### CDN (Content Delivery Network)

CDN caches content on geographically distributed servers, bringing content close to users.

**Geography-based strategy:**
```
User in Paris → Routed to CDN edge in Europe
User in Tokyo → Routed to CDN edge in Asia
User in Sydney → Routed to CDN edge in Oceania
```

**Content types suitable for CDN:**
- Static assets (CSS, JS, images)
- Large files (videos, downloads)
- API responses (if cacheable)

**Content types unsuitable:**
- Personal data (bank accounts, medical records)
- Real-time data (stock prices, scores)
- Frequently changing content

**TTL optimization:**
- Static assets: Long TTL (1 year+)
- API responses: Short TTL (1-5 minutes)
- HTML pages: Short TTL (for updates to propagate quickly)

### Database Sharding

Sharding horizontally partitions data across multiple database instances.

**Sharding key:** Determines which shard holds data.

**Example:**
```
user_id → hash(user_id) % num_shards

user_id=1001: hash(1001) % 4 = shard 1
user_id=2002: hash(2002) % 4 = shard 2
```

**Advantages:**
- Horizontal scalability: Add more shards for more capacity
- Parallel writes: Different shards can be written concurrently

**Disadvantages:**
- Cross-shard queries: Must query all shards, merge results (slow)
- Resharding: Adding new shard requires data migration (complex)
- Hotspots: Some shards get more traffic than others (e.g., celebrity user in shard 1)

#### Hotspot Mitigation

**Problem:** User 9999 (celebrity) has millions of followers. All followers' actions (like, comment) write to shard where user 9999 is stored.

**Solution:** Shard by (user_id, follower_id) instead of just user_id. Distribute celebrity's followers across shards.

```
Old: user_id → shard
New: (user_id, follower_id) → shard

Celebrity 9999 with 1M followers distributed across multiple shards
```

---

## INTERVIEW PREPARATION CHECKLIST

### Before Interview

- [ ] Understand Big O and when to use each data structure
- [ ] Practice explaining Spring IoC lifecycle (6 phases)
- [ ] Be able to draw Kafka broker architecture
- [ ] Understand @Transactional proxy mechanism and limitations
- [ ] Prepare 2-3 SOLID examples with code
- [ ] Know ACID vs SAGA trade-offs
- [ ] Understand N+1 query problem and fixes
- [ ] Be comfortable with cache strategies
- [ ] Understand load balancing algorithms

### Key Talking Points

1. **Trade-offs:** Always mention trade-offs. "X is faster but uses more memory, Y is slower but safer."
2. **Scale:** "If we have 1M requests/sec, would our approach change?"
3. **Real-world:** Connect theory to production scenarios
4. **Diagrams:** Draw systems, not just talk about them
5. **Questions:** Ask interviewer clarifying questions - shows depth

### Common Mistakes

- [ ] Claiming ArrayList and LinkedList have same performance
- [ ] Thinking ArrayList.contains() is O(1)
- [ ] Not understanding @Transactional doesn't work on private methods
- [ ] Confusing Kafka and RabbitMQ (different architectures)
- [ ] Not knowing CGLIB proxy exists
- [ ] Thinking ACID is always needed (eventually consistent systems exist)
- [ ] Oversimplifying caching (ignoring cache invalidation)
- [ ] Not understanding sharding hotspots

---

## CLOSING THOUGHTS

This guide covers the breadth of knowledge expected at mid-level to senior/architect interviews. The key is:

1. **Depth over breadth:** Understand each topic deeply, not just terminology
2. **Trade-offs:** Every design has costs and benefits
3. **Scale thinking:** Design for millions of users, not just single user
4. **Production mindset:** Think about failures, recovery, debugging
5. **Theory first:** Understand why, not just how

**Good luck with your interview!**

