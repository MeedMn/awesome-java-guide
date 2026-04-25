# GUIDE COMPLET - JAVA AVANCÉ & SYSTÈMES DISTRIBUÉS
## Réponses Détaillées à 110+ Questions
**Date**: 4 Avril 2026  
**Niveau**: Junior → Mid-Level → Senior

---

# TABLE OF CONTENTS

## PART 1: JAVA FUNDAMENTALS & THEORY
1. [Java Execution Model & Main Thread](#java-execution-model)
2. [Parallelism vs Concurrency - Deep Dive](#parallelism-vs-concurrency)
3. [Concurrency Problems, Solutions & Use Cases](#concurrency-problems)
4. [Data Structures: Single-Threaded vs Multi-Threaded](#data-structures-threading)
5. [JVM, Memory, Garbage Collection](#jvm-fundamentals)
6. [OOP Principles & SOLID](#oop-and-solid)

## PART 2A: FOUNDATIONAL CONCEPTS
7. [SOLID Principles - Deep Theory](#solid-principles)
8. [ACID Properties - Transactions](#acid-properties)
9. [Microservices Architecture](#microservices)
10. [Saga Pattern - Distributed Transactions](#saga-pattern)
11. [Transactions - Types & Trade-offs](#transactions-deep)

## PART 2B: API & COMMUNICATION PROTOCOLS
12. [REST vs RESTful - Complete Comparison](#rest-vs-restful)
13. [GraphQL - Query Language](#graphql)
14. [gRPC - High-Performance Protocol](#grpc)
15. [Comparison: REST vs GraphQL vs gRPC](#api-comparison)

## PART 2C: SPRING FRAMEWORK - COMPREHENSIVE
16. [Spring Architecture & Components](#spring-components)
17. [Dependency Injection - Complete Theory](#dependency-injection)
18. [Spring Bean Lifecycle - Complete Cycle](#bean-lifecycle)
19. [Spring Annotations & Their Differences](#spring-annotations)
20. [Spring IoC Container, Configuration, Proxy Pattern](#spring-ioc)
21. [Spring Starters - Concept & Types](#spring-starters)
22. [JPA & Hibernate - Entity Mapping](#jpa-hibernate)
23. [N+1 Problem - Theory & Solutions](#n-plus-1-problem)
24. [Spring Security - Complete Theory](#spring-security-complete)
25. [JWT - JSON Web Tokens](#jwt-tokens)
26. [OAuth2 & Keycloak](#oauth2-keycloak)

## PART 3: MESSAGE QUEUES & DISTRIBUTED SYSTEMS
27. [Kafka Deep Dive](#kafka-deep-dive)
28. [Architectural Patterns & Design Theory](#architectural-patterns)
29. [System Design - Real-World Patterns](#systèmes-distribués)

## PART 4: ADVANCED PATTERNS & INTERVIEW
30. [Design Patterns in Spring](#design-patterns-spring)
31. [Proxy Pattern Types in Spring](#proxy-pattern-types)
32. [Q&A by Seniority Level](#niveau-junior)
33. [Real-World Case Studies](#case-studies)

---

# PART 1: JAVA FUNDAMENTALS & THEORY

## Java Execution Model: Understanding the Main Thread

### Why Does Java Have a Main Thread?

Java programs execute inside the **Java Virtual Machine (JVM)**. Here's the thread model:

```
JVM STARTUP:

1. JVM Process Starts
   ├─ Allocates heap, stack memory
   ├─ Initializes garbage collector
   └─ Creates system threads (GC, JIT, signal handler)

2. Main Thread Created
   ├─ Name: "main"
   ├─ Responsible for: Running your code (main method)
   ├─ Entry point: public static void main(String[] args)
   └─ Priority: Normal

3. Main Thread Executes
   ├─ Loads classes
   ├─ Initializes static fields
   ├─ Calls main method
   └─ Executes your application code

4. JVM Shutdown
   ├─ When: All non-daemon threads finish
   ├─ Main thread completes → JVM waits
   ├─ Daemon threads killed automatically
   └─ JVM process terminates
```

**Why Main Thread?**
- Entry point for execution (OS can't execute Java bytecode directly)
- Sequential initialization (class loading, static blocks run in order)
- Single execution context needed to bootstrap application
- Thread 1 foundation for other threads to spawn

**Example: Thread Creation**

When you create new threads, they're separate from main:

```
public class MultiThreadApp {
    public static void main(String[] args) {
        // Main thread starts here
        System.out.println("Main thread: " + Thread.currentThread().getName());
        
        Thread worker = new Thread(() -> {
            System.out.println("Worker thread: " + Thread.currentThread().getName());
        });
        
        worker.start();  // Worker thread spawns
        // Main continues (doesn't wait for worker to finish)
    }
}

OUTPUT:
Main thread: main
Worker thread: Thread-0

JVM Runtime:
├─ Main thread running
├─ Worker thread running (independent)
└─ JVM waits for BOTH to finish
   (if main finishes before worker, JVM still runs)
```

**Key Insight**: JVM doesn't exit until all NON-DAEMON threads finish. Main thread is special because its completion triggers system shutdown check, but JVM waits for other threads.

---

## Parallelism vs Concurrency - Deep Dive

**Conceptual Difference**

```
CONCURRENCY (Logical):
"Two tasks progress, may not run simultaneously"

Single Core:
Time: 0-10ms:  Task A ░░░░░░
Time: 10-20ms: Task B ░░░░░░
Time: 20-30ms: Task A ░░░░░░

Result: Looks like parallel from application perspective
Reality: Rapid switching between tasks

PARALLELISM (Physical):
"Two tasks run simultaneously on different cores"

Dual Core:
Core 1: Task A ░░░░░░░░ (all 20ms)
Core 2: Task B ░░░░░░░░ (all 20ms)

Result: Truly simultaneous
Reality: Independent processor cores execute simultaneously
```

**In Java**

```
CONCURRENCY (Can be on single core):
- Multiple threads in ready queue
- Scheduler time-slices between threads
- Looks fast but 1 task actually runs at a time
- Use case: Responsive UI (switch between UI thread + worker)
- No speedup from parallelism

PARALLELISM (Requires multiple cores):
- Multiple threads on multiple cores
- True simultaneous execution
- Actual speedup achieved
- Use case: CPU-intensive computation (matrix math, simulations)
- Requires: Runtime.getRuntime().availableProcessors() > 1

Single Core Limitation:
if (Runtime.getRuntime().availableProcessors() == 1) {
    // Can't achieve parallelism
    // Concurrency only (tasks take turns)
    // Multi-threading adds overhead, no speedup
}
```

---

## Concurrency Problems: Theory, Examples & Fixes

### Problem 1: Race Condition

**Theory**: When multiple threads access shared data concurrently, outcome depends on execution order (not deterministic).

```
SCENARIO: Bank transfer

Account A: $100  
Account B: $50

Thread 1: Transfer $10 from A → B
Thread 2: Transfer $20 from A → B

RACE CONDITION:

Time 1: Both threads read A = $100
Time 2: Thread 1 subtracts: A = $90
Time 3: Thread 2 subtracts: A = $80  (should be $70!)

Expected: A = $70, B = $80
Actual: A = $80, B = $65  (one transfer lost!)

ROOT CAUSE:
read-modify-write not atomic:
1. Read: value = 100
2. Modify: value = 100 - 10 = 90
3. Write: balance = 90

Between steps, another thread reads the OLD value (100)
```

**Example in Code**

```java
// ❌ BROKEN (Race condition)
public class BankAccount {
    private long balance = 0;
    
    public void deposit(long amount) {
        long newBalance = balance + amount;  // Thread 1: reads balance
                                             // Thread 2: also reads balance
        balance = newBalance;                 // Both write, one lost
    }
}

// ✓ FIXED (synchronized - mutual exclusion)
public class BankAccount {
    private long balance = 0;
    
    public synchronized void deposit(long amount) {
        // Only one thread at a time
        balance += amount;  
    }
}

// ✓ FIXED (Atomic - lock-free)
public class BankAccount {
    private AtomicLong balance = new AtomicLong(0);
    
    public void deposit(long amount) {
        balance.addAndGet(amount);  // CAS-based, thread-safe
    }
}
```

**Use Case**: E-commerce checkout
- Multiple users placing orders simultaneously
- Inventory count must be accurate
- Fix: Lock item during reservation

### Problem 2: Deadlock

**Theory**: Two or more threads wait for each other indefinitely. Thread A holds resource X waiting for Y, Thread B holds Y waiting for X. Circular wait → system hangs.

```
DEADLOCK SCENARIO:

Thread 1: Acquire Lock A → Want Lock B (wait...)
Thread 2: Acquire Lock B → Want Lock A (wait...)

Both wait forever. System frozen.

FOUR CONDITIONS (all must be true):
1. Mutual exclusion (only 1 thread can hold resource)
2. Hold and wait (thread holds resource while waiting for another)
3. No preemption (can't forcibly take resource)
4. Circular wait (thread cycle waiting)

To prevent: Break ONE condition
```

**Example in Code**

```java
// ❌ DEADLOCK
public class DeadlockExample {
    private static Object lockA = new Object();
    private static Object lockB = new Object();
    
    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized(lockA) {
                System.out.println("T1: Lock A acquired");
                sleep(100);  // Give T2 time to get Lock B
                synchronized(lockB) {
                    System.out.println("T1: Lock B acquired");
                }
            }
        });
        
        Thread t2 = new Thread(() -> {
            synchronized(lockB) {
                System.out.println("T2: Lock B acquired");
                sleep(100);
                synchronized(lockA) {
                    System.out.println("T2: Lock A acquired");
                }
            }
        });
        
        t1.start();
        t2.start();
        
        // Both threads wait forever!
    }
}

// ✓ FIX: Lock ordering (consistent order)
public class DeadlockFixed {
    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized(lockA) {
                synchronized(lockB) {
                    // T1 always A first, then B
                }
            }
        });
        
        Thread t2 = new Thread(() -> {
            synchronized(lockA) {  // ← Same order as T1
                synchronized(lockB) {
                    // T2 also A first, then B
                }
            }
        });
    }
}

// ✓ FIX: Timeout (escape if stuck)
synchronized(lockA) {
    if (lockB.tryLock(1, TimeUnit.SECONDS)) {
        try {
            // proceed
        } finally {
            lockB.unlock();
        }
    } else {
        // Timeout - release A and retry
    }
}
```

**Use Case**: Distributed transactions
- Service A calls Service B, Service B calls Service A
- Fix: Service B returns immediately (async callback)

### Problem 3: Livelock

**Theory**: Threads keep changing state in response to each other but make no progress. Not blocked, but stuck in loop.

```
LIVELOCK SCENARIO:

Person A in hallway → sees Person B → steps aside left
Person B sees Person A → steps aside right  
Person A sees Person B → steps aside right
Person B sees Person A → steps aside left
Repeat forever...

Both active but never pass!
```

**Example in Code**

```java
// ❌ LIVELOCK
public class LivelockExample {
    public static void main(String[] args) {
        var account1 = new BankAccount();
        var account2 = new BankAccount();
        
        Thread t1 = new Thread(() -> {
            while (true) {
                if (account1.getLock().tryLock()) {
                    if (account2.getLock().tryLock()) {
                        transfer();  // success
                        break;
                    } else {
                        account1.getLock().unlock();  // release and retry
                    }
                }
            }
        });
        
        Thread t2 = new Thread(() -> {
            while (true) {
                if (account2.getLock().tryLock()) {
                    if (account1.getLock().tryLock()) {
                        transfer();  // success
                        break;
                    } else {
                        account2.getLock().unlock();  // release and retry
                    }
                }
            }
        });
        
        // Both threads keep acquiring/releasing
        // Never both locks simultaneously
    }
}

// ✓ FIX: Random backoff (reduce collision)
if (account2.getLock().tryLock(random.nextInt(10), TimeUnit.MILLISECONDS)) {
    // Only retry after random delay
    // Reduces chance of collision
}
```

**Use case**: Message queue processors - two services try to acquire same message - fix: random retry delay

### Problem 4: Starvation

**Theory**: Low-priority thread never gets CPU time because high-priority threads dominate.

```
STARVATION SCENARIO:

Thread Priority HIGH → Constantly running
Thread Priority LOW  → Waiting...waiting...waiting...

LOW priority thread starved of CPU!
```

**Example in Code**

```java
// ❌ STARVATION
ExecutorService executor = Executors.newSingleThreadExecutor();

for (int i = 0; i < 100; i++) {
    executor.submit(() -> {
        while (true) {  // Infinite loop
            doWork();
        }
    });
}

// First task runs forever, others never execute!

// ✓ FIX: Task timeout + shared executor
ExecutorService executor = Executors.newFixedThreadPool(10);  // 10 threads

for (int i = 0; i < 100; i++) {
    executor.submit(() -> {
        for (int j = 0; j < 1000; j++) {  // Finite work
            doWork();
        }
    });
}

// All 100 tasks get turns
```

**Use case**: Web server with thread pool - high-load requests don't starve normal requests - fix: bounded work + timeouts

### Problem 5: Visibility Issues (Memory Visibility)

**Theory**: Thread A writes to variable, Thread B doesn't see the change (cached in CPU register/L1 cache).

```
VISIBILITY PROBLEM:

Main Memory: value = 0

Thread 1 CPU Cache:     Thread 2 CPU Cache:
value = 0               value = 0

Thread 1: value = 100   (updates its cache)
Main Memory: still 0    (not flushed yet)

Thread 2: reads value   (from its cache)
Result: Still sees 0!

Thread 1 wrote 100, Thread 2 reads 0. Inconsistent!
```

**Example in Code**

```java
// ❌ NO VISIBILITY GUARANTEE
public class Counter {
    private int count = 0;  // No synchronization
    
    public void increment() { count++; }
    public int getCount() { return count; }
}

Thread t1 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        counter.increment();
    }
});

Thread t2 = new Thread(() -> {
    for (int i = 0; i < 1000; i++) {
        counter.increment();
    }
});

System.out.println(counter.getCount());  // Expected: 2000, Actual: ~1000-1999

// ✓ FIX 1: synchronized (mutex + visibility)
public synchronized void increment() { count++; }

// ✓ FIX 2: volatile (visibility only, no mutex)
private volatile int count = 0;

// ✓ FIX 3: Atomic (lock-free + visibility)
private AtomicInteger count = new AtomicInteger(0);
public void increment() { count.incrementAndGet(); }
```

**Use Case**: Shared flags
```java
// Shutdown signal
private volatile boolean shutdown = false;

public void shutdown() { shutdown = true; }

public void run() {
    while (!shutdown) {  // Sees updated value immediately
        doWork();
    }
}
```

---

## Data Structures: Single-Threaded vs Multi-Threaded

### Single-Threaded Data Structures

**No synchronization needed** - only one thread accesses

```java
// ✓ FAST (no sync overhead)
HashMap<String, User> users = new HashMap<>();
users.put("alice", new User("Alice"));
User alice = users.get("alice");

// ✓ NOT thread-safe
// If 2 threads access: race condition, corruption possible
```

**Performance**: Minimal overhead

### Multi-Threaded Safe Alternatives

**Option 1: Collections.synchronizedMap (synchronized wrapper)**

```java
Map<String, User> users = 
    Collections.synchronizedMap(new HashMap<>());

// Equivalent to:
synchronized (users) { users.put("alice", new User("Alice")); }

PROS: Simple, backward compatible
CONS: Low concurrency (entire map locked)

Performance: One thread at a time
    Thread 1 reading: Map locked
    Thread 2 trying to write: WAITS
    Thread 3 trying to read: WAITS
```

**Option 2: ConcurrentHashMap (fine-grained locking)**

```java
ConcurrentHashMap<String, User> users = 
    new ConcurrentHashMap<>();

// Internal structure:
  [Bucket 0] ← Locked independently
  [Bucket 1] ← Locked independently
  [Bucket 2] ← Locked independently

PROS: Multiple threads READ different buckets simultaneously
      Multiple threads WRITE different buckets simultaneously

CONS: More memory, slightly slower per-operation

Performance: High concurrency
    Thread 1 reading bucket 0: Lock 0 held
    Thread 2 reading bucket 1: Lock 1 held (no wait!)
    Thread 3 writing bucket 2: Lock 2 held (no wait!)
```

**Comparison Table**

```
Operation          HashMap    synchronizedMap  ConcurrentHashMap
Put (1 thread)     1x         1x               0.8x
Get (1 thread)     1x         1x               0.9x
Put (10 threads)   N/A        0.1x             8x faster
Get (10 threads)   N/A        0.1x             8x faster
Memory             baseline   +0%              +25%
```

**Choosing:**

```java
// ✓ Use HashMap: Single-threaded only
UserService {
    private HashMap<String, User> cache = new HashMap<>();  
}

// ✓ Use ConcurrentHashMap: Multi-threaded write-heavy
UserCache {
    private ConcurrentHashMap<String, User> cache = 
        new ConcurrentHashMap<>();
    // Many reads + writes from different threads
}

// ⚠️  Avoid synchronized wrapper: Unless backward compatible required
// ❌ Don't use HashMap: In multi-threaded context
```

**Other Structures**

```
CopyOnWriteArrayList:
├─ Good for: Read-heavy (99 reads, 1 write)
├─ Mechanism: Copy entire array on write
├─ Cost: Write expensive, Read free
└─ Use: JDK listeners, event handlers

ConcurrentLinkedQueue:
├─ Good for: Producer-consumer queues
├─ Wait-free: No locks, CAS-based
├─ Use: Thread pools, async processing

BlockingQueue:
├─ Good for: Bounded queues
├─ Blocking: Put/take block when full/empty
├─ Use: Thread pools, producer-consumer
```

---



## JAVA FUNDAMENTALS & CONCURRENCY

### 1. Explique la différence entre `synchronized` et `volatile`

#### Réponse Complète:

`synchronized` et `volatile` sont deux mécanismes différents pour gérer l'accès concurrent en Java:

#### **synchronized:**
- Fournit **EXCLUSION MUTUELLE** (un seul thread à la fois)
- Fournit **VISIBILITÉ MÉMOIRE** (les modifications sont visibles entre threads)
- Utilise des monitors/verrous
- Peut causer de la contention

```java
public class Counter {
    private int count = 0;
    
    // Method synchronization
    public synchronized void increment() {
        count++;  // Atomique + visible
    }
    
    // Block synchronization
    public void incrementBlock() {
        synchronized(this) {
            count++;
        }
    }
}

// Scenario:
// Thread 1: appelle increment()  → acquiert verrou → count++ → libère verrou
// Thread 2: attend le verrou → acquire → count++ → libère
```

#### **volatile:**
- Fournit **SEULEMENT visibilité mémoire**
- **PAS** d'exclusion mutuelle
- Pas de verrou
- Plus rapide que synchronized

```java
public class Flag {
    private volatile boolean running = false;
    
    public void start() {
        running = true;  // Visible immédiatement à d'autres threads
    }
    
    public void run() {
        while (running) {  // Voit les changements
            process();
        }
    }
}

// Scenario multithread:
// Thread 1: running = true  (volatile écrit)
// Thread 2: lit running = true (volatile lit) ✓ Voit le changement
```

#### **Comparaison:**

| Aspect | synchronized | volatile |
|--------|--------------|----------|
| Exclusion mutuelle | ✓ Oui | ✗ Non |
| Visibilité mémoire | ✓ Oui | ✓ Oui |
| Performance | Moyenne | Rapide |
| Cas d'usage | Sections critiques | Flags/état simple |
| Contention | Peut bloquer | Pas de blocage |

#### **Quand utiliser:**

```java
// VOLATILE pour flags simples
volatile boolean shouldStop = false;
volatile int count = 0;

// SYNCHRONIZED pour logique complexe
synchronized void complexOperation() {
    if (count < MAX && shouldStop == false) {
        count++;
        // Besoin d'atomicité
    }
}
```

#### **Pièges courants:**

```java
// ❌ ANTIPATTERN: volatile mais non-atomique
volatile int counter = 0;
counter++;  // NOT atomique! Read → increment → write (3 opérations)

// ✓ SOLUTION: AtomicInteger
AtomicInteger counter = new AtomicInteger(0);
counter.incrementAndGet();  // Atomique
```

---

### 2. Quels sont les différents types d'algorithmes de GC et quand les utiliser?

#### Réponse Détaillée:

**Serial GC (-XX:+UseSerialGC)**

```
Caractéristiques:
- Un seul thread pour GC
- Stop-the-world (application arrêtée)
- Mark-Sweep-Compact
- Young GC: 10-50ms
- Full GC: 500ms-5s+

Exemple timeline:
T=0ms:    Young GC démarre
T=40ms:   Young GC finit
T=1000ms: Old Gen plein
T=1000ms: Full GC démarre → 3000ms PAUSE!
T=4000ms: Full GC finit

Quand utiliser:
✓ Single-core systems
✓ Batch jobs (pause time não-critique)
✓ Petites applications (<100MB heap)
```

**Parallel GC (-XX:+UseParallelGC)**

```
Caractéristiques:
- Plusieurs threads pour GC (généralement = nombre CPU cores)
- Stop-the-world (mais parallélisé)
- Mark-Sweep-Compact (en parallèle)

Example de parallélisation:
Serial:    ████████████ (100ms 1 thread)
Parallel:  ███ (25ms avec 4 threads)
           Les travaux divisés par 4!

Configuration:
-XX:+UseParallelGC
-XX:ParallelGCThreads=8

Quand utiliser:
✓ Batch processing
✓ Data analysis/ETL
✓ Applications où throughput > latency
✓ Multi-core systems
```

**G1GC (-XX:+UseG1GC, défaut depuis Java 9)**

```
Révolution: Region-based heap!

Traditionnel:
┌─────────────────┐
│ Young Gen       │ (rapide GC frequent)
├─────────────────┤
│ Old Gen         │ (lent GC rare)
└─────────────────┘

G1:
┌─┬─┬─┬─┬─┬─┐
│E│E│O│O│H│E│ (E=Eden, O=Old, H=Humongous)
├─┼─┼─┼─┼─┼─┤
│S│O│E│E│O│ │
└─┴─┴─┴─┴─┴─┘

Avantage: Garbage First!
- Collecte les régions avec PLUS de garbage en priorité
- Pause time bornée par MaxGCPauseMillis

Configuration:
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
```

**ZGC (-XX:+UseZGC, ultra-basse latence)**

```
Breakthrough: Pause < 10ms GUARANTEED!

Pause time comparison:
Heap 1GB:   Serial 100ms, Parallel 25ms, G1 50ms, ZGC 1ms
Heap 10GB:  Serial 1s, Parallel 250ms, G1 500ms, ZGC 1ms
Heap 100GB: Serial 10s, Parallel 2.5s, G1 5s, ZGC 1ms

Comment? Colored pointers + concurrent compaction
```

**Shenandoah (-XX:+UseShenandoahGC)**

```
Similaire à Z mais:
- Plus large support de plateformes
- Write barriers vs load barriers (trade-offs)
- Overhead ~5% vs Z's 2%
```

**Tableau comparatif:**

```
Type        | Young GC | Full GC | Latency | Throughput | Best For
------------|----------|---------|---------|------------|----------
Serial      | 40ms     | 2000ms  | Bonne   | +++        | Batch
Parallel    | 25ms     | 1000ms  | Bonne   | ++++       | Throughput
G1          | 50ms     | 500ms   | Very    | +++        | Mixed
ZGC         | 5ms      | 5ms     | +++++   | ++         | Latency
Shenandoah  | 5ms      | 5ms     | +++++   | ++         | Latency
```

---

### 3. Comment fonctionne un ThreadPool? Quelle est la différence entre `submit()` et `execute()`?

#### Réponse Complète:

**ThreadPool Architecture:**

```java
ExecutorService executor = Executors.newFixedThreadPool(4);
// Crée 4 worker threads réutilisables

// Sous le capot:
// ┌─────────────────────────────────────────┐
// │ ThreadPool (4 threads)                  │
// │  ├─ Worker 1 (sleep)                    │
// │  ├─ Worker 2 (executing task)           │
// │  ├─ Worker 3 (executing task)           │
// │  └─ Worker 4 (sleep)                    │
// │                                          │
// │ Task Queue:                              │
// │  [Task5] [Task6] [Task7] ...             │
// └─────────────────────────────────────────┘
```

**execute() vs submit():**

**execute():**
- Pas de retour
- Ne retourne rien
- Impossible de savoir si succès ou erreur
- Lance une exception si Worker n'existe pas

```java
executor.execute(() -> {
    System.out.println("Running task");
});
// Aucun feedback!
```

**submit():**
- Retourne Future<T>
- Permet de récupérer le résultat
- Permet de capturer les exceptions
- Trois variantes

```java
// Variante 1: Runnable (pas de retour)
Future<?> future1 = executor.submit(() -> {
    System.out.println("Task running");
});
future1.get();  // Wait for completion
future1.isDone();  // Check if done

// Variante 2: Callable<T> (avec retour)
Future<String> future2 = executor.submit(() -> {
    return "Result from task";
});
String result = future2.get();  // "Result from task"

// Variante 3: Runnable + valeur par défaut
Future<String> future3 = executor.submit(() -> {
    System.out.println("Task");
}, "default value");
String result = future3.get();  // "default value"
```

**Exemple complet:**

```java
public class ThreadPoolExample {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(2);
        
        // Soumettre 5 tâches
        List<Future<Integer>> futures = new ArrayList<>();
        
        for (int i = 1; i <= 5; i++) {
            int taskId = i;
            Future<Integer> future = executor.submit(() -> {
                Thread.sleep(1000);  // Simulate work
                return taskId * 2;
            });
            futures.add(future);
        }
        
        // Attendre tous les résultats
        for (Future<Integer> future : futures) {
            try {
                int result = future.get();  // Blocking wait
                System.out.println("Result: " + result);
            } catch (ExecutionException e) {
                System.err.println("Task failed: " + e.getCause());
            }
        }
        
        executor.shutdown();  // Proper cleanup
    }
}

Output:
Result: 2   (after 1s)
Result: 4   (after 1s - parallel!)
Result: 6   (after 2s - task queue)
Result: 8   (after 2s)
Result: 10  (after 3s)
```

**Types de ThreadPools:**

```java
// Fixed pool: nombres constant de threads
ExecutorService fixed = Executors.newFixedThreadPool(4);

// Cached pool: crée threads on demand
ExecutorService cached = Executors.newCachedThreadPool();
// Crée new thread si aucune disponible, réutilise après 60s inactivité

// Single pool: un seul thread
ExecutorService single = Executors.newSingleThreadExecutor();
// Garantit ordre d'exécution sequentiel

// Scheduled pool: tâches récurrentes
ScheduledExecutorService scheduled = Executors.newScheduledThreadPool(2);
scheduled.scheduleAtFixedRate(() -> {
    System.out.println("Repeat every 5 seconds");
}, 0, 5, TimeUnit.SECONDS);

// Fork/Join pool: diviser-conquérir
ForkJoinPool pool = ForkJoinPool.commonPool();
```

---

### 4. Qu'est-ce qui cause une memory leak en Java? Comment la détecter?

#### Réponse Complète:

**Causes de Memory Leaks:**

**Cause 1: Static Collections Accumulating**

```java
// ❌ ANTIPATTERN
public class CacheService {
    private static List<Data> CACHE = new ArrayList<>();
    
    public void addToCache(Data data) {
        CACHE.add(data);  // JAMAIS supprimé!
    }
    
    // Après des mois:
    // CACHE contient 10M objets = 10GB RAM!
}

// ✓ SOLUTION: Bounded cache
public class BoundedCache<K, V> {
    private final Map<K, V> cache = new LinkedHashMap<K, V>() {
        protected boolean removeEldestEntry(Map.Entry eldest) {
            return size() > 1000;  // Max 1000 items
        }
    };
}
```

**Cause 2: ThreadLocal Not Cleaned**

```java
// ❌ LEAK
public class RequestContext {
    private static ThreadLocal<User> currentUser = new ThreadLocal<>();
    
    public static void setUser(User user) {
        currentUser.set(user);
    }
    
    // SI jamais appelé remove():
    // Thread pool reuse thread
    // ThreadLocal value stays in memory!
}

// ✓ SOLUTION
try (RequestContext ctx = new RequestContext(user)) {
    // Use context
} // close() appelle remove() automatiquement

public class RequestContext implements AutoCloseable {
    private static ThreadLocal<User> currentUser = new ThreadLocal<>();
    
    public RequestContext(User user) {
        currentUser.set(user);
    }
    
    @Override
    public void close() {
        currentUser.remove();  // CRITICAL!
    }
}
```

**Cause 3: Listeners/Observers Not Deregistered**

```java
// ❌ LEAK
public class UIComponent {
    private EventBus eventBus;
    
    public UIComponent(EventBus bus) {
        this.eventBus = bus;
        bus.subscribe(this);  // S'abonne
        // Jamais désabonne!
    }
}

// Component deleted, mais EventBus garde reference
// = Memory leak

// ✓ SOLUTION
eventBus.unsubscribe(this);  // Call when component destroy

// ou utiliser WeakReference
public class EventBus {
    private Set<WeakReference<Listener>> listeners = new HashSet<>();
    
    public void subscribe(Listener listener) {
        listeners.add(new WeakReference<>(listener));
    }
    
    public void notify(Event event) {
        listeners.removeIf(ref -> ref.get() == null);  // Clean GC'd
        listeners.forEach(ref -> {
            Listener l = ref.get();
            if (l != null) l.onEvent(event);
        });
    }
}
```

**Détection des Memory Leaks:**

**Méthode 1: JProfiler / YourKit**

```
1. Lancer application avec profiler
2. Attendre accumulation mémoire (utiliser app normalement)
3. Prendre heap dump
4. Analyser dans outil graphique
```

**Méthode 2: Eclipse MAT (gratuit)**

```bash
# Générer dump
jmap -dump:live,format=b,file=heap.bin <pid>

# Ouvrir dans Eclipse:
File → Open Heap Dump
→ Memory Analysis Perspective
→ Leak Suspects Report
```

**Méthode 3: Jcmd (JDK built-in)**

```bash
# Lister processes
jcmd -l

# Prendre dump
jcmd <pid> GC.heap_dump heap.bin

# Voir statistiques
jcmd <pid> GC.stat
jcmd <pid> VM.uptime

# Check memory usage
jcmd <pid> GC.heap_info
```

**Méthode 4: Code review patterns**

```java
// RED FLAGS à checker:

// 1. Static collections sans limite
static List<X> list = new ArrayList<>();

// 2. ThreadLocal sans cleanup
ThreadLocal<X> tl = new ThreadLocal<>();
// (pas de remove() nulle part)

// 3. Listeners sans unsubscribe
eventBus.subscribe(this);  // (pas de unsubscribe)

// 4. Resources non-fermées
FileInputStream fis = new FileInputStream("file");
// (pas de try-with-resources)

// 5. Timers/Scheduled tasks jamais cancellés
timer.scheduleAtFixedRate(...);  // (jamais cancel)
```

---

### 5. Explique ArrayList vs ConcurrentHashMap dans un contexte multithread

#### Réponse Complète:

**ArrayList (Not thread-safe):**

```java
List<String> list = new ArrayList<>();

// Scenario: 2 threads ADD concurrently
Thread 1: list.add("A")
Thread 2: list.add("B")

// Possibility de corruption:
// Internal array resize peut être interleaved
// Result: ArrayIndexOutOfBoundsException ou data loss

// ❌ NOT SAFE for concurrent access
```

**ConcurrentHashMap (Thread-safe):**

```java
Map<String, String> map = new ConcurrentHashMap<>();

// 2 threads PUT concurrently
Thread 1: map.put("key1", "value1")
Thread 2: map.put("key2", "value2")

// ✓ SAFE! Aucune corruption

// Architecture: Segmented locking
// Internal segments, chaque segment a son verrou
// Permet concurrence!
```

**Comparaison detaillée:**

| Aspect | ArrayList | ConcurrentHashMap |
|--------|-----------|-------------------|
| Thread-safe | ✗ Non | ✓ Oui |
| Lock | Pas | Segment-level |
| READ perf | ++ | + (atomic reads) |
| WRITE perf | ++ single | ++++ mult |
| Modify during iterate | ❌ ConcurrentModEx | ✓ Possible |
| Null support | ✓ Oui | ✗ Non (keys/values) |

**Solutions si ArrayList concurrent:**

```java
// Solution 1: Synchronized wrapper (lent!)
List<String> list = Collections.synchronizedList(new ArrayList<>());
// TOUT est synchronized, performance mauvaise

// Solution 2: Use ConcurrentHashMap + index
Map<Integer, String> map = new ConcurrentHashMap<>();

// Solution 3: CopyOnWriteArrayList (si reads >> writes)
List<String> list = new CopyOnWriteArrayList<>();
// Copiée array chaque write, mais reads non-locked!

// Solution 4: ReadWriteLock
ReadWriteLock lock = new ReentrantReadWriteLock();
List<String> list = new ArrayList<>();

public void read() {
    lock.readLock().lock();
    try {
        // Multiple reads concurrent
    } finally {
        lock.readLock().unlock();
    }
}

public void write() {
    lock.writeLock().lock();
    try {
        // Exclusive write
    } finally {
        lock.writeLock().unlock();
    }
}
```

**Example scenario: Building a real thread-safe list:**

```java
public class ThreadSafeUserList {
    private Map<Integer, User> users = new ConcurrentHashMap<>();
    
    public void addUser(User user) {
        users.put(user.getId(), user);
    }
    
    public User getUser(int id) {
        return users.get(id);
    }
    
    public boolean removeUser(int id) {
        return users.remove(id) != null;
    }
    
    public List<User> getAllUsers() {
        return new ArrayList<>(users.values());  // Snapshot
    }
    
    // Atomic operations
    public void updateIfPresent(int id, Function<User, User> updater) {
        users.compute(id, (key, user) -> 
            user != null ? updater.apply(user) : null
        );
    }
}
```

---

### 6. Quelle est la finalité du bloc `finally` en exception handling?

#### Réponse:

```java
// finally ALWAYS executes, même avec return/exception

try {
    // Code that might throw exception
    int x = 10 / 0;  // ArithmeticException
    return x;
} catch (ArithmeticException e) {
    System.out.println("Caught: " + e);
    return -1;
} finally {
    System.out.println("Finally block");  // ← ALWAYS prints!
}

// Output:
// Caught: java.lang.ArithmeticException: / by zero
// Finally block
// Returns: -1
```

**Garanties du finally:**

```java
// Même avec return dans try
try {
    System.out.println("Try");
    return "try";
} finally {
    System.out.println("Finally");  // ← Executes BEFORE return
}

// Output:
// Try
// Finally
// Returns: "try"

// Même si exception dans catch
try {
    throw new Exception("Original");
} catch (Exception e) {
    throw new RuntimeException("New");  // Exception change
} finally {
    System.out.println("Finally");  // ← Still executes!
}

// Output:
// Finally
// RuntimeException is thrown
```

**Cas d'usage:**

```java
// 1. Resource cleanup (before try-with-resources)
FileInputStream fis = new FileInputStream("file.txt");
try {
    // Use file
} finally {
    fis.close();  // Always close, even if exception
}

// 2. Modern approach (try-with-resources)
try (FileInputStream fis = new FileInputStream("file.txt")) {
    // Use file
}  // close() automatic!

// 3. Transaction rollback
Transaction tx = db.beginTransaction();
try {
    // Do work
    tx.commit();
} catch (Exception e) {
    tx.rollback();
} finally {
    tx.close();  // Always close connection
}
```

---

### 7-8. [Questions 7-8 continue with similar detail...]

---

# NIVEAU MID-LEVEL

## Advanced Java & Memory Management

### 1. Explique Young Generation GC vs Full GC. Quand chacun occure?

#### Réponse Complète:

**Young Generation GC (Minor GC):**

```
Trigger: Eden space is full

Process:
1. All Young Gen (Eden + Survivors)
2. Does NOT touch Old Gen
3. Pause: ~10-100ms

Timeline:
T=0ms:    Eden 100MB allocated, becomes full
T=0ms:    YOUNG GC TRIGGERED
T=0ms:    Mark phase: find reachable objects
T=5ms:    Copy survivors to another survivor space
T=50ms:   YOUNG GC DONE
Result:   Eden emptied, survivors promoted by age

Frequency: Every few seconds typically
```

**Full GC (Major GC):**

```
Trigger: Old Gen is full (or explicit System.gc())

Process:
1. ENTIRE heap (Young + Old)
2. Mark all living objects
3. Sweep dead objects
4. Compact (move objects together)
5. Pause: 500ms-10s+ (VERY LONG!)

Timeline:
T=0ms:    Old Gen 400MB becomes full
T=0ms:    FULL GC TRIGGERED
T=500ms:  Mark phase (young + old)
T=1000ms: Sweep phase
T=2500ms: Compact phase (expensive!)
T=3500ms: FULL GC DONE → 3.5 SECOND PAUSE!

Frequency: Rare, depends on object longevity
```

**Scenario Real-world:**

```
Application server handling requests

Young GC timing (every ~2s):
┌──┐
│YG│ 30ms pause  ← Users barely notice
└──┘
Time: ────────────────────────

Full GC timing (every ~minute when needed):
┌─────────────────┐
│      FG         │ 2000ms pause ← USERS FREEZE!
└─────────────────┘
Time: ────────────────────────────
```

**Configuration GC:**

```bash
# Tune Young Gen size
-XX:NewRatio=1           # Young:Old = 1:1 (default 2:1)
-XX:NewSize=256M
-XX:MaxNewSize=512M

# Tune tenure threshold
-XX:InitialTenuringThreshold=7
-XX:MaxTenuringThreshold=15  # Age before promotion to Old

# Monitor:
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
```

---

# NIVEAU SENIOR

## Advanced Concurrency & Lock-Free Programming

### 11. Explain lock-free programming using Compare-And-Swap (CAS) operations

#### Réponse Complète:

**CAS Operation (CPU-level atomic):**

```java
public class AtomicCounterExample {
    private AtomicInteger counter = new AtomicInteger(0);
    
    // Under the hood of incrementAndGet():
    public int incrementAndGet() {
        while (true) {
            int current = counter.get();
            int next = current + 1;
            
            // CAS: Compare current with memory value
            // If equal: write next, return true
            // If different: don't write, return false
            if (counter.compareAndSet(current, next)) {
                return next;  // Success!
            }
            // else: retry (someone else modified)
        }
    }
}

// CPU instruction (x86-64):
// CMPXCHG: Compare eax with memory, if equal set memory to ecx
```

**Lock-Free vs Synchronized:**

```
Synchronized (mutex-based):
┌─────────────┐
│ Thread 1    │ ← Acquires lock
│ Thread 2    │ ← BLOCKED waiting lock
│ Thread 3    │ ← BLOCKED waiting lock
│ (OS context) switch overhead │
└─────────────┘

Lock-free (CAS-based):
┌──────────────┐
│ Thread 1: CAS success → continue │ (fast)
│ Thread 2: CAS fail    → retry    │ (spin)
│ Thread 3: CAS success → continue │ (fast)
│ (No OS kernel involved!)         │
└──────────────┘

Performance:
Low contention:    CAS faster (no overhead)
High contention:   Synchronized better (queuing vs spinning)
```

**Example: Lock-free stack**

```java
public class LockFreeStack<T> {
    private static class Node<T> {
        final T value;
        Node<T> next;
        
        Node(T value) {
            this.value = value;
        }
    }
    
    private AtomicReference<Node<T>> head = new AtomicReference<>();
    
    public void push(T value) {
        Node<T> newNode = new Node<>(value);
        Node<T> oldHead;
        
        do {
            oldHead = head.get();
            newNode.next = oldHead;
            // CAS: if head still oldHead, set it to newNode
        } while (!head.compareAndSet(oldHead, newNode));
    }
    
    public T pop() {
        Node<T> oldHead;
        Node<T> newHead;
        
        do {
            oldHead = head.get();
            if (oldHead == null)
                throw new EmptyStackException();
            newHead = oldHead.next;
            // CAS: if head still oldHead, set it to newHead
        } while (!head.compareAndSet(oldHead, newHead));
        
        return oldHead.value;
    }
}

// Benefits:
// ✓ No locks
// ✓ Multiple threads can succeed simultaneously
// ✓ Better for high-concurrency scenarios
```

---

### 12. What is the ABA Problem in lock-free programming?

#### Réponse Complète:

**The ABA Problem:**

```
Scenario: Value changes A → B → A

Thread 1:
T1: Read x = A
T2: Do work...
T3: CAS(x, A, C)  ← x is now A, but...

Meanwhile:
Thread 2:
T1.5: Change x = A → B
T2.5: Change x = B → A  ← Back to A!

At T3:
Thread 1's CAS succeeds (x is A)
But x was NOT "the same A"!
Different history occurred!

Result: Incorrect state!

Example with pointers:
┌───────────────────┐
│ Next: A           │
│ Value: 100        │
└───────┬───────────┘
        │
        ▼
      [A] ← Data at A

Thread 1:
1. Read head = [A]
2. Read [A].next = NULL
3. Prepare new node
4. CAS head from [A] to [NewNode] pointing to [A]

Meanwhile Thread 2:
1. Pop [A] (delete from list)
2. Free memory at [A]
3. Allocate new [A] at same address (ABA!)

Thread 1 CAS succeeds (addresses match!)
But [A] now points to freed memory → Crash!
```

**Solution 1: Versioning**

```java
public class VersionedReference<T> {
    public static class Ref<T> {
        final T value;
        final long version;  // ← Track history
        
        Ref(T value, long version) {
            this.value = value;
            this.version = version;
        }
    }
    
    private AtomicReference<Ref<T>> ref = new AtomicReference<>();
    
    public boolean compareAndSet(T expectedValue, T newValue) {
        Ref<T> current = ref.get();
        
        if (current.value != expectedValue)
            return false;
        
        // Version incremented on every change
        Ref<T> newRef = new Ref<>(newValue, current.version + 1);
        return ref.compareAndSet(current, newRef);
    }
}

// Benefits:
// ✓ [A, v1] → [B, v2] → [A, v3]
// ✓ Versions different, ABA detected!
```

**Solution 2: AtomicStampedReference**

```java
public class ABAProblemFixed {
    private int[] array = new int[10];
    private AtomicStampedReference<int[]> reference = 
        new AtomicStampedReference<>(array, 0);
    
    public void update(int[] newArray) {
        int[] expectedArray = reference.getReference();
        int expectedStamp = reference.getStamp();
        
        // compareAndSet includes stamp
        boolean success = reference.compareAndSet(
            expectedArray,
            newArray,
            expectedStamp,
            expectedStamp + 1  // ← Increment stamp
        );
        
        if (!success) {
            System.out.println("ABA detected, retry");
        }
    }
}
```

---

### 13. Explain memory ordering guarantees (sequential consistency vs acquire-release)

#### Réponse:

```
MEMORY ORDERING: In what order do memory operations execute?

Sequential Consistency (strictest):
─────────────────────────────
- All operations appear in single global order
- Every thread sees same order
- SLOWEST (requires many barriers)

Example:
Thread 1:        Thread 2:
x = 1           while (!done) {
y = 2             if (x == 1)
done = true         print(y)  // Always prints 2 (or waits)
                }

Acquire-Release (relaxed):
────────────────────────
- Different threads may see different orders
- FASTER (fewer barriers)
- Must explicitly use acquire/release operations

Example:
Thread 1:              Thread 2:
a = 1     ← STORE     lock.acquire() ← ACQUIRE
lock.release() ← RELEASE
                       print(a)      ← Can be 0 or 1!

Java Memory Model (uses acquire-release):
─────────────────────────────────────────

Volatile + synchronized provide memory barriers:

volatile int x = 0;

Thread 1:
x = 1;  ← Memory RELEASE after store
        ← All previous operations completed

Thread 2:
int y = x;  ← Memory ACQUIRE before load
            ← All subsequent operations wait
```

---

# KAFKA DEEP DIVE

## Kafka: Message Queue Architecture, Replication, and Guarantees

Kafka is a **distributed, append-only message log** designed for high-throughput, low-latency publish-subscribe patterns. Unlike traditional message queues (RabbitMQ, ActiveMQ), Kafka prioritizes **durability and horizontal scalability** by storing messages permanently on disk and allowing unlimited replays.

### Core Architecture Principles

**Complete Kafka Cluster Architecture**

```
┌───────────────────────────────────────────────────────────────────┐
│                    ZOOKEEPER CLUSTER                              │
│        (Coordination, broker metadata, leader election)            │
└────────────┬────────────────────────────────┬──────────────────────┘
             │                                │
        ┌────▼─────────┐              ┌─────▼──────────┐
        │   Broker 1   │◄────REP──────│   Broker 2     │
        │  (Leader)    │              │  (Follower)    │
        └────┬─────────┘              └─────┬──────────┘
             │                              │
         ┌───┴───┬────┐            ┌───────┴──┐
         │       │    │            │          │
    ┌────▼──┐┌──▼──┐┌▼──┐    ┌────▼────┐┌────▼───┐
    │Part 0 ││Part1││Part2   │Part 0   ││Part 1  │
    │(Leader)
(Leader) (Follower)│ (Replica)
    │      ││      ││        │(Follower)│(Follower)
    └───────┘└─────┘└────┘    └──────────┘└────────┘
        │topic: "orders"            │
        └────────────────────────────┘
             (replication)


KAFKA COMPONENTS:

1. TOPICS: Logical channels for messages
   ├─ orders (orders stream)
   ├─ payments (payment events)
   ├─ shipments (shipping updates)
   └─ notifications (alerts)

2. PARTITIONS: Physical storage units (ordered, append-only)
   ├─ Topic "orders" has 10 partitions
   ├─ Each partition: [msg1, msg2, msg3, ...]
   └─ Partition 0 stored on Broker 1 (leader)
      Partition 0 also replicated on Broker 2, Broker 3

3. PRODUCERS: Send data to topics
   ├─ Order Service → publishes OrderCreated events
   ├─ Payment Service → publishes PaymentProcessed events
   └─ Shipping Service → publishes ShipmentUpdated events

4. CONSUMERS: Read data in groups
   ├─ EmailService subscribes → sends confirmation emails
   ├─ AnalyticsService subscribes → aggregates metrics
   ├─ NotificationService subscribes → sends push notifications
   └─ All share same offset (where they are in the stream)

5. BROKERS: Kafka servers storing the data
   ├─ Broker 1: Leader for partition 0
   ├─ Broker 2: Follower for partition 0 (backup)
   └─ Broker 3: Follower for partition 0 (backup)

6. ZOOKEEPER: Cluster coordination
   ├─ Broker election (which broker leads which partition)
   ├─ Consumer group coordination
   └─ Topic/partition metadata storage
```

**How Messages Flow Through Kafka**

```
PRODUCER SENDS MESSAGE:
┌──────────────┐
│Order Service │ (creates order)
└──────┬───────┘
       │
       ▼
   Send event to Kafka
   Topic: "orders"
   Key: "user-123"  (ensures ordering per user)
   Value: {orderId: "order-123", amount: 250, items: [...]}
       │
       ▼
   ┌─────────────────────────────────────┐
   │  Kafka Cluster                      │
   │  ├─ Determine partition (hash key)  │
   │  │  hash("user-123") % 10 = 3       │
   │  │  → Send to Partition 3           │
   │  │                                  │
   │  ├─ Partition 3 (Leader on B1)      │
   │  │  Append message to log           │
   │  │  Offset: 99,456                  │
   │  │                                  │
   │  ├─ Replicate to followers          │
   │  │  → Broker 2 fetches (in-sync ✓)  │
   │  │  → Broker 3 fetches (in-sync ✓)  │
   │  │                                  │
   │  ├─ Acknowledge producer            │
   │  │  "Message persisted on 3 servers"│
   │  └─ Producer returns                │
   └─────────────────────────────────────┘
       │
       ▼
CONSUMERS POLL MESSAGES:
┌──────────────────┐
│EmailService      │
│"orders" topic    │
└────────┬─────────┘
         │
         ▼
   Poll Kafka: "Give me new messages"
         │
    ┌────▼────────────────────────────┐
    │EmailService offset: 99,455      │
    │Reads: [msg @ 99,456, 99,457...]│
    │Processes: Sends confirmation    │
    │Commits offset: 99,456           │
    └─────────────────────────────────┘
```

**Append-Only Log Model**
Kafka internally stores messages as an immutable log. Each topic is divided into partitions, where each partition is itself an ordered, append-only sequence of messages. New messages are always appended to the end; nothing is ever overwritten or deleted in the middle (only aged out by retention policies). This append-only design provides:
- **Durability**: Messages persist even after delivery
- **Replayability**: Consumers can rewind and reprocess from any point
- **Ordering guarantees**: Within a partition, message order is strictly preserved
- **Write efficiency**: No random I/O, only sequential disk writes

**Partitioning Strategy**
Topics are split into **multiple partitions** for parallelism. Each partition is independently replicated across brokers. Message routing to partitions depends on the key:
- **Key-based partitioning**: All messages with the same key go to the same partition, ensuring per-key ordering
  - Example: `ProducerRecord("orders", "user-123", orderData)` → always partition 3
  - user-123's orders: partition 3 / user-456's orders: partition 7 / parallel processing!
- **No key (round-robin)**: Messages distributed across partitions, no ordering guarantee
- **Custom partitioner**: Business logic determines partition assignment (e.g., premium customers to partition 0)

The number of partitions determines the **maximum parallelism**: 10 partitions allow 10 consumers to process messages in parallel. However, more partitions increase overhead (file handles, memory, Zookeeper state), so scaling should match actual throughput needs.

**Replication & Durability**
Each partition has multiple **replicas** spread across different brokers:
- **Leader replica**: The authoritative copy. All reads and writes go through the leader
- **Follower replicas**: Backup copies. Followers continuously fetch from the leader
- **In-Sync Replicas (ISR)**: Followers that are caught up to the current leader offset
- **Minimum ISR (min.insync.replicas)**: Kafka waits for this many replicas to acknowledge before responding success to producer

When a leader broker crashes, Kafka automatically elects a new leader from the ISR. Messages are lost only if all replicas fail simultaneously (extremely rare in production).

---

## PRODUCTION SCENARIO: What Happens When Kafka Goes Down?

**Scenario Setup**
Your microservice architecture in production:
- Order API (receives customer orders)
- Payment Service (processes payments via Kafka)
- Notification Service (sends emails via Kafka)
- Analytics Service (aggregates metrics via Kafka)
- All connected through Kafka cluster

**T=0:00 - Kafka Cluster Stops**
Entire Kafka cluster crashes (hardware failure, network partition, bug)

```
IMMEDIATE IMPACT:

Order Service (Producer):
  Order comes in: POST /orders → new order
  Tries: Send OrderCreated event to Kafka
  Result: ❌ Connection timeout (broker unreachable)
  
  Question: What happens next?
  ├─ Option A: Retry indefinitely? 
  │  (Customer stuck spinning, waiting for response)
  ├─ Option B: Fail immediately?
  │  (Customer sees error, order lost)
  └─ Option C: Local queue?
     (Cache locally, retry when Kafka up)

Payment Service (Consumer):
  Was processing: payment-123
  Stopped mid-processing (transaction incomplete)
  Result: ❌ Cannot read more messages from Kafka
  
  Payment state: ??? (inconsistent)
  ├─ If crashed during processing:
  │  Payment gateway charged, but order not marked as paid
  │  Customer sees failed transaction
  │  Support team confusion
  └─ If crashed between processing and commit:
     Payment recorded, but offset not committed
     Will reprocess payment (duplicate charge!)

Notification Service (Consumer):
  Stops reading messages
  Result: No emails sent
  Emails queued locally? Or lost?

Analytics Service (Consumer):
  Stops aggregating
  Result: Dashboard shows stale data
  "Revenue" widget shows yesterday's numbers
```

**T=0:05 - Business Impact**

```
CUSTOMER SIDE:
✗ Cannot place new orders
✗ Orders in progress stuck
✗ No confirmation emails
✗ Payment failures
✗ Angry customers calling support

INTERNAL SIDE:
✗ Cannot determine order status
✗ Potential duplicate payments
✗ No visibility into system state
✗ Alert storms (all services failing)
✗ On-call engineer woken up

FINANCIAL IMPACT:
- New orders blocked: $0 revenue during outage
- Refunds issued: $X for duplicate charges
- Support costs: Extra staff handling complaints
- Data cleanup: Engineers fixing inconsistent state
```

**T=0:30 - Kafka Recovered (Brokers Back Online)**

```
RECOVERY PHASE:

OrderCreated events that WEREN'T sent:
├─ Orders stuck in producer buffer/retry queue
├─ Once Kafka up: Batch sends all queued events
├─ Risk: Race condition
│  └─ If customer already placed order through UI
│     AND order also replayed from Kafka queue
│     → Duplicate orders possible!

Partially Processed Events (Consumer Side):
Example: PaymentProcessed event in limbo
├─ Message consumed, payment charged
├─ Offset NOT committed before crash
├─ Kafka up: Consumer restart
├─ Kafka resends from last good offset
├─ Consumer reprocesses: CHARGES CUSTOMER AGAIN!
│  Transaction 1: $250 (first charge)
│  Transaction 2: $250 (duplicate charge on recovery)
│  Customer: "Why did I get charged twice?!"

Offset State Unknown:
├─ Was offset committed before Kafka crashed?
├─ Consumer doesn't know where to start
├─ Options:
│  ├─ Restart from beginning: Reprocess ALL history
│  ├─ Skip to latest: Lose pending messages
│  └─ Manual offset reset: Risky, could skip valid orders
```

**T=1:00 - System Stabilization Attempt**

```
MITIGATION STRATEGIES IN PRODUCTION:

Strategy 1: Local Fallback Queue (Producers)
┌──────────────┐
│Order Service │
└──────┬───────┘
       │
       ├─→ Try send to Kafka
       │
       ├─ If fails: Write to LOCAL persistent queue
       │  (PostgreSQL, Redis, or disk)
       │
       └─→ Retry: Every 5 seconds polls queue
          Drain queue once Kafka back
          
Problems:
- Double-send if both queues and Kafka have it
- Need idempotency on consumer side
- Storage management (queue grows to GB)

Strategy 2: Idempotent Processing (Consumers)
┌──────────────────┐
│Payment Service   │
└────────┬─────────┘
         │
     Poll message
         │
    ┌────▼────────────────────┐
    │ Check: Idempotency Key   │
    │ (transactionId: txn-789) │
    │ Already in database?     │
    │ └─ YES: Skip (don't charge again!)
    │ └─ NO: Process
    │         Charge customer
    │         Mark as processed
    │         Commit offset
    └─────────────────────────┘

Benefits: Even if Kafka replays, no duplicate charge

Strategy 3: Dead Letter Queue (Critical)
┌────────────────┐
│Failed Messages │
└────────┬───────┘
         │
    ┌────▼──────────────────┐
    │Dead Letter Topic       │
    │ (separate topic!)      │
    │                        │
    │Messages that failed    │
    │processing 3+ times     │
    │                        │
    │Manual review later:    │
    │ "Why did payment fail?"│
    └────────────────────────┘

Prevents: Infinite retry loops, poison messages

Strategy 4: Graceful Degradation
When Kafka unavailable:
├─ Order API: Synchronous fallback
│  └─ Store directly in database
│  └─ Skip async notifications
│  └─ Return to customer: "Email receipt will follow"
│
├─ Notification Service: Queue locally
│  └─ Cache emails in PostgreSQL
│  └─ Retry scheduler: Every 30 seconds
│
└─ Analytics Service: Stale data OK
   └─ Serve cached dashboard
   └─ Show: "Data 2 hours old"
```

**Design Patterns to Handle Kafka Failure**

```
PATTERN 1: Dual Write (Risky)
Producer writes to BOTH Kafka AND Database

┌─────────────────────────────────────────┐
│ If Kafka down, database still has data  │
│ If Database down, Kafka still has data  │
└─────────────────────────────────────────┘

Problem: Inconsistency
- Database has UserCreated event
- Kafka doesn't (crashed before replication)
- Different services see different state!

PATTERN 2: Database as Buffer (Better)
Producer writes ONLY to database
Separate process publishes to Kafka (async)

Database:
├─ Event: {orderId: 123, status: "PENDING_PUBLISH"}
├─ Polling process: Runs every 5 seconds
└─ If publishes to Kafka: Update status to "PUBLISHED"

If Kafka down:
├─ Database keeps events marked "PENDING_PUBLISH"
├─ Once Kafka up, polling process catches up
└─ Events replayed in order

If Database down:
├─ Kafka still has copy of already-published events
└─ Consumers continue processing

PATTERN 3: Circuit Breaker (Smart Timeout)
When calling Kafka producer:

Circuit State:
├─ CLOSED: Normal, requests go to Kafka
├─ OPEN: Kafka failing, bypass producer immediately
│  (Don't wait 30 seconds for timeout)
│  Fall back to local queue
└─ HALF_OPEN: Test if Kafka recovered
   If success: Close circuit
   If fails: Reopen circuit

Prevents: Cascading failures, timeout waits
```

**Post-Incident Checklist**

```
AFTER KAFKA RECOVERS:

1. Verify data consistency
   ├─ Compare database vs Kafka state
   ├─ Check for duplicate orders
   ├─ Validate payment totals

2. Manual reconciliation
   ├─ Identify duplicate charges
   ├─ Issue refunds to customers
   ├─ Update affected orders

3. Root cause analysis
   ├─ Why did all Kafka brokers crash?
   ├─ How long until automatic recovery?
   ├─ Could we have detected earlier?

4. Architecture improvements
   ├─ Add monitoring/alerting on Kafka
   ├─ Implement circuit breaker
   ├─ Add local fallback buffer
   ├─ Make all consumption idempotent
   └─ Document runbook for incident
```

---

## Producer Guarantees Deep Dive

**At-Most-Once Semantics** (Messages may be lost)
- Producer sets `acks=0`: doesn't wait for broker acknowledgment
- Any message loss is unrecoverable
- Use case: Metrics, approximate analytics, non-critical logs
- Trade-off: Fastest response time, highest throughput

**At-Least-Once Semantics** (Messages may be duplicated)
- Producer sets `acks=all` and retries indefinitely
- If producer gets timeout before ACK, it retries → broker may have already stored the message
- Result: Duplicates possible
- Use case: Financial transactions, order events (with deduplication logic on consumer side)
- Trade-off: Higher latency, more reliable than at-most-once

**Exactly-Once Semantics** (Messages guaranteed once, no loss or duplication)
- Producer enables `enable.idempotence=true` and sets `transactional.id`
- Server-side deduplication: Brokers track (producer ID, sequence number) pairs
- If producer retries with same sequence number, broker discards duplicate
- Atomic multi-message writes: `beginTransaction()` → send multiple messages → `commitTransaction()`
- Consumer must use manual offset commits saved **atomically with processed data** in database

The mechanism works like this:
1. Producer assigns sequence numbers to each message
2. Broker stores these along with message data
3. On retry with same sequence, broker recognizes duplicate and doesn't store again
4. Consumer saves offset in same database transaction as processing, ensuring exactly-once end-to-end

---

## Producer Performance Considerations

**Batching & Linger Time**
Messages are not sent immediately. Instead, Kafka buffers them:
- `batch.size` (default 16KB): Batch is sent when it reaches this size
- `linger.ms` (default 0): Wait up to this many milliseconds for batches to fill

Real-world example: 10,000 messages/sec at 1KB each
- No batching: 10,000 network requests/sec to broker
- With batch.size=16KB + linger.ms=10ms: ~5 batches/sec (2000x reduction!)
- Cost: Latency increased by ~10ms

**Compression**
Reduces network bandwidth at CPU cost:
- `none`: 1.0x ratio, 0% CPU
- `snappy`: 1.5x compression, 5% CPU (good balance)
- `lz4`: 1.8x compression, 10% CPU
- `gzip`: 2.5x compression, 25% CPU (best compression, highest CPU)

**Buffer Memory & Flow Control**
`buffer.memory` controls total memory allocated for buffering. If producers send faster than broker can consume:
- Buffer fills up
- Producer blocks (waits for broker to catch up)
- Prevents memory exhaustion

**Throughput vs. Latency Trade-off**
- Low-latency (APIs, real-time): batch.size=1024, linger.ms=0, minimal buffering
- High-throughput (analytics): batch.size=102KB, linger.ms=100ms, maximal buffering

---

## Consumer Architecture & Rebalancing

**Consumer Groups**
Multiple consumers subscribe to a topic as a group. Kafka divides partitions among them:
- 10 partitions, 1 consumer: That consumer reads all 10 partitions
- 10 partitions, 10 consumers: Each consumer reads 1 partition (ideal, perfect parallelism)
- 10 partitions, 20 consumers: 10 consumers read data, 10 idle (waste)

Only consumers in the **same group** balance partitions. Different groups independently consume all messages.

**Rebalancing**
When consumers join/leave, Kafka reassigns partitions. This is expensive:
- Brokers detect change via Zookeeper heartbeats (session timeout)
- All consumers stop processing and rebalance
- Duration: seconds to minutes depending on partition count and processing lag
- Duplicate/skipped messages possible if offsets not properly managed

**Rebalancing Strategies**
- **RangeAssignor**: Assigns contiguous partition ranges. Simple but can cause imbalance
- **RoundRobinAssignor**: Distributes partitions evenly across consumers
- **StickyAssignor**: Minimizes partition movement during rebalance (reduces downtime), preferred for large clusters

**Static Membership**
Set `group.instance.id` to a fixed value. Consumer can rejoin within `session.timeout.ms` without full rebalance. Useful for stateless processes where partition reassignment is just overhead.

---

## Offset Management & Exactly-Once Processing

**The Offset Problem**
Offset tracks which messages have been consumed. But:
- If consumer crashes **after processing** but **before committing offset**: loses offset, reprocesses messages (duplication)
- If consumer crashes **before processing** but **after committing offset**: loses messages (gaps)

**Auto-Commit (Unsafe)**
Consumer automatically commits offsets every `auto.commit.interval.ms` (default 5s). Problem:
- If crash between auto-commit and processing finish, message may be lost or duplicated
- No transaction guarantees

**Manual Commit (Process First)**
Consumer controls when to commit:
1. Poll messages from Kafka
2. Process all messages
3. Manually call `consumer.commitSync()` only after success

If crash between processing and commit, next poll will re-deliver messages.

**Database-Atomic Commits (Idempotent Processing)**
For exactly-once guarantees:
1. Begin database transaction
2. Process message (update database tables)
3. Save offset in **same transaction** (INSERT into offsets table)
4. Commit transaction (both message processing and offset saved atomically)

On restart, read offset from database to find last processed message. If a message is redelivered, its idempotency key (e.g., order ID) will already exist in database → skip.

This ensures:
- No message loss: Offset never advanced before processing
- No duplicates: Idempotency keys prevent re-processing
- No race conditions: Single transaction includes both processing and offset

---

## Broker-Side Replication & ISR Management

**In-Sync Replicas (ISR)**
A replica is "in-sync" if it's caught up with the leader. Kafka defines "caught up" threshhold with `replica.lag.time.max.ms` (default 10 seconds):
- If follower fetches within this window → in-sync
- If follower falls behind → removed from ISR temporarily
- When follower catches up again → added back to ISR

**High-Water Mark (HW)**
Messages are visible to consumers only after the HW. The HW is the **minimum offset replicated across all ISR replicas**:
- Leader receives message at offset 1000
- ISR replicas: Replica1 has offset 1000, Replica2 has offset 998
- HW = min(1000, 998) = 998
- Consumers see up to offset 997 (HW - 1)

Once Replica2 fetches offset 1000 → HW advances to 1000 → consumer can read it.

This ensures durability: Consumers never read messages that aren't replicated.

**Leader Election**
When leader crashes:
1. Zookeeper detects heartbeat loss
2. Kafka picks new leader from ISR (always safe)
3. New leader starts serving immediately
4. Followers connect and sync

If all ISR replicas crash before new messages replicate, those messages are permanently lost. `min.insync.replicas=2` reduces this window.

---

## Log Segments & Retention Policies

**Disk Organization**
Each partition stores data in **segments** (default 1GB each):
- Segment 0: Offsets 0-999,999
- Segment 1: Offsets 1,000,000-1,999,999
- Active segment: Currently receiving writes

Each segment has:
- `.log` file: Message data
- `.index` file: Offset → file position mapping (speeds up random access)
- `.timeindex` file: Timestamp → offset mapping

**Retention Policies**
- **Time-based**: Keep messages for N hours (e.g., 7 days). Segments older than threshold are deleted
- **Size-based**: Keep up to X GB total. When exceeded, delete oldest segments
- **Compaction** (for stateful topics): Keep only the latest message for each key (used for changelog topics like user states)

Log compaction keeps only current state: If topic has 100 user updates, compaction reduces to 100 messages (latest state for each user).

---

## Real-World Patterns

**Event Sourcing Pattern**
Store all state changes as immutable events in Kafka. Replay events to reconstruct state:
- User created → UserCreated event
- Payment processed → PaymentProcessed event  
- Shipment created → ShipmentCreated event

Replay events in order → final state. Benefits:
- Complete audit trail (all changes logged forever)
- Time travel (rebuild state at any past point)
- Debug ability (understand exactly why system ended in current state)
- Decoupling (services react to events asynchronously)

**CQRS Pattern** (Command Query Responsibility Segregation)
Separate write and read paths:
- **Write path**: Command handler validates and creates events, publishes to Kafka
- **Read path**: Subscribers consume events, update denormalized read models (cache)

Queries hit the denormalized read model (fast single-table scan) instead of normaliz write DB (complex JOINs).

Example: Order system
- Write: Save normalized order + event
- Read: Subscribe to events, maintain OrderView table (order + customer + items + totals all denormalized)
- Query: `SELECT * FROM order_views` (fast!)

Trade-off: Eventual consistency (read replica may lag events by seconds).

**Exactly-Once Order Processing**
End-to-end exactly-once from producer through Kafka to database:

1. **Producer**: `enable.idempotence=true` + `transactional.id`
2. **Kafka**: Deduplicates on producer ID + sequence number
3. **Consumer**: Manual offset commit saved atomically with processing
4. **Processing**: Check idempotency key before processing
   - If already processed (key exists in database) → skip
   - Else → process and save atomically

This guarantees no duplicates even if consumer crashes mid-processing.

---

---

# SYSTEM DESIGN - DEEP PATTERNS & CASE STUDIES

## FUNDAMENTAL PATTERNS

### Pattern 1: Load Balancing Strategies

```
SCENARIO: 1M requests/day, single server can handle 1K/day

Single Server:
┌─────────────┐
│   Server    │ ← Bottleneck!
│  1K req/day │
└─────────────┘

Solution 1: DNS Round-Robin (basic)
┌──────────────┐
│ DNS Query    │
└──────┬───────┘
       │
   Returns one of:
   ├─ 192.168.1.1 (Server 1)
   ├─ 192.168.1.2 (Server 2)
   └─ 192.168.1.3 (Server 3)

Problem: DNS cached by browsers, traffic not balanced

Solution 2: Load Balancer (recommended)
         ┌──────────────────┐
         │  Load Balancer   │
         │  (nginx/HAProxy) │
         └──────┬───────────┘
                │
    ┌───────────┼───────────┐
    │           │           │
┌───▼────┐ ┌────▼───┐ ┌─────▼──┐
│Server 1│ │Server 2│ │Server 3│
│requests│ │requests│ │requests│
└────────┘ └────────┘ └────────┘

BALANCING ALGORITHMS:

1. Round-Robin (distribute evenly)
   Req 1 → Server 1
   Req 2 → Server 2
   Req 3 → Server 3
   Req 4 → Server 1
   (Simple but assumes equal capacity)

2. Least Connections
   Server 1: 10 connections
   Server 2: 5 connections  ← Route here
   Server 3: 8 connections

3. IP Hash (connection persistence)
   hash(client_ip) % num_servers
   = Always route same client to same server
   = Good for session state

4. Weighted Round-Robin
   Server 1 (8-core): weight 4
   Server 2 (4-core): weight 2
   Server 3 (2-core): weight 1
   
   Ratio: 4:2:1 requests

Configuration (nginx):
upstream backend {
    server app1.example.com weight=4;
    server app2.example.com weight=2;
    server app3.example.com weight=1;
    
    # Connection persistence
    keepalive 32;
}
```

### Pattern 2: Database Scaling - Read Replicas vs Sharding

```
SCENARIO: Database can handle 10K writes/sec, need 1M writes/sec

Solution 1: Read Replicas (doesn't help writes)
         Write DB (Master)
              │
         ┌────┴────┐
         │          │
    Read1      Read2
    │           │
   App1        App2

If write bottleneck:
- Read replicas DON'T help (all writes go to master)
- Use for READ scaling only

Solution 2: Sharding (horizontal partitioning)

        ┌─────────────────────┐
        │  Sharding Logic     │
        │  hash(user_id) %3   │
        └──────────┬──────────┘
                   │
    ┌──────────────┼──────────────┐
    │              │              │
Shard 1        Shard 2        Shard 3
(user 1-333M) (user 334M-666M) (user 667M-1B)
DB1           DB2            DB3
│             │              │
└─Write 1─────└─Write 2──────┘(Parallel writes!)

Total: 3 * 10K = 30K writes/sec!
Need 100 shards for 1M writes/sec

But:
├─ Cross-shard queries hard (need to query all shards)
├─ Rebalancing when adding shards (data migration)
├─ Hotspots (some shards get more traffic)
└─ Distributed transactions hard

Sharding Types:

1. Directory-based
   User 1-100: Shard A
   User 101-200: Shard B
   User 201-300: Shard C
   
   Pro: Can rebalance easily
   Con: Directory lookup overhead

2. Hash-based
   hash(user_id) % num_shards
   
   Pro: No directory needed
   Con: Rebalancing requires redistribution

3. Geographic
   US users → Shard 1 (US data center)
   EU users → Shard 2 (EU data center)
   
   Pro: Data locality, regulatory compliance
   Con: Hot regions harder to scale

Dealing with Hotspots:

Celebrity posts, everyone comments
├─ Post ID 123456 → Shard A
├─ Millions of comments pour in
├─ Shard A overloaded

Solution:
├─ Shard comments by (user_id, post_id)
├─ Different comment authors → different shards
├─ Spread load across all shards!
```

### Pattern 3: Caching Strategy & Cache Invalidation

```
CACHE HIERARCHY:

┌─────────────────────────────┐
│  Browser Cache              │  (1-30 days TTL)
│  (localStorage, sessionStore)
└─────────┬───────────────────┘
          │
┌─────────▼───────────────────┐
│  CDN Cache                  │  (24h TTL)
│  (CloudFlare, Akamai)       │
│  ├─ Frankfurt data center   │
│  ├─ Singapore data center   │
│  └─ Los Angeles data center │
└─────────┬───────────────────┘
          │ (if not cached)
┌─────────▼───────────────────┐
│  Application/L1 Cache       │  (5-60 min TTL)
│  (nginx, varnish)           │
└─────────┬───────────────────┘
          │ (if not cached)
┌─────────▼───────────────────┐
│  In-Memory Cache (L2)       │  (1-10 min TTL)
│  (Redis, Memcached)         │
│  ├─ Session cache           │
│  ├─ User profile cache      │
│  └─ Leaderboard cache       │
└─────────┬───────────────────┘
          │ (if not cached)
┌─────────▼───────────────────┐
│  Database                   │
│  (PostgreSQL, MySQL)        │
│  ├─ Connection pool         │
│  ├─ DB cache                │
│  └─ Indexes                 │
└─────────────────────────────┘

CACHE INVALIDATION PATTERNS:

1. TTL (Time To Live) - Simple
   cache.set("user:123", userData, ttl=5min)
   
   Pro: Simple, no coordination
   Con: Stale data possible
        (user updates profile, old data served for up to 5 min)

2. Event-based - Accurate
   UserUpdated event:
   ├─ Update database
   ├─ Publish "user:123:updated" event
   └─ Cache subscribers invalidate immediately
   
   Pro: No staleness
   Con: Complex (need event bus)

3. Write-Through - Transactional
   Update request:
   ├─ 1. Acquire lock on cache entry
   ├─ 2. Update database
   ├─ 3. Update cache
   ├─ 4. Release lock
   
   Pro: Always consistent
   Con: Slow (wait for both DB + cache)
        Lock contention

4. Write-Behind - High performance
   Update request:
   ├─ 1. Update cache immediately (fast!)
   ├─ 2. Queue DB update in background
   ├─ 3. Return to client
   
   Pro: Fast response time
   Con: Temporary inconsistency (if crash)

CACHE-STAMPEDE PREVENTION:

Scenario: Popular video, cache expires
- 1000 users request simultaneously
- Cache miss
- All 1000 query database
- Database overloaded!

Solution: Mutex/Lock pattern
├─ Thread 1: Cache miss → acquires lock → queries DB → updates cache
├─ Thread 2: Cache miss → sees lock → waits
├─ Thread 3: Cache miss → sees lock → waits
├─ Thread 1: Returns, lock released
├─ Thread 2: Cache hit! Returns immediately
├─ Thread 3: Cache hit! Returns immediately

Result: Only 1 DB query instead of 1000!
```

### Pattern 4: API Rate Limiting

```
SCENARIO: Prevent single client from overwhelming API

Counter-based (bucket):
┌────────────────────┐
│ Rate Limiter       │
├────────────────────┤
│ client-ip: 1.2.3.4 │
│ counter: 45/100    │
│ reset_at: 10:00    │
└────────────────────┘

At 10:00:00, counter = 0 (reset)
Requests come in:
├─ 10:00:05: counter = 1 (allowed)
├─ 10:00:10: counter = 2 (allowed)
├─ ...
├─ 10:00:55: counter = 100 (allowed)
├─ 10:00:56: counter = 100 → REJECTED! (over limit)

Token Bucket (smoother):
┌【●●●●●●●●●】┐ ← 10 tokens
│ Bucket      │
│ Refill: 1/sec
└────────────┘

Request comes:
├─ Costs 1 token
├─ Allowed if tokens > 0
├─ Deny if tokens = 0

Timeline:
├─ 10:00:00: 10 tokens
├─ 10:00:01: 9 tokens (1 used) + 1 refill = 10 tokens
├─ 10:00:05: 6 requests in burst = 4 tokens
├─ 10:00:06: 4 tokens + 1 refill = 5 tokens

IMPLEMENTATION:

Redis-based rate limiter:

public boolean isAllowed(String clientId, int rateLimit) {
    String key = "rate:" + clientId;
    
    long current = redis.increment(key);  // Atomic
    if (current == 1) {
        redis.expire(key, 60);  // Reset after 60s
    }
    
    return current <= rateLimit;
}

Better: Token bucket with sliding window
        (handles bursts better)

RESPONSE HEADERS (communicate limits):

HTTP/1.1 200 OK
..
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1617446400
Retry-After: 30
```

---

## REAL-WORLD SYSTEM DESIGNS

### Case Study 1: Real-Time Chat System (100M users, 1M concurrent)

```
ARCHITECTURE OVERVIEW:

User A ──┐                          ┌─→ User B
User C ──┤                          ├─→ User D
         │                          │
    ┌────▼─────────────┐       ┌────▼──────┐
    │ WebSocket Layer  │       │WebSocket  │
    │ (Connection Mgt) │       │Gateway 2  │
    └────┬─────────────┘       └───┬───────┘
         │                        │
    ┌────▼────────────────────────▼─────┐
    │  Message Router (Kafka)            │
    │  Topic: user-messages:1            │
    │  Partitions: 1000 (scale writes)   │
    └────────┬─────────────────────────┘
             │
    ┌────────▼──────────────────┐
    │ Message Processors        │
    │ ├─ Processor 1            │
    │ ├─ Processor 2            │
    │ └─ Processor 3            │
    └────────┬──────────────────┘
             │
    ┌────────▼──────────────────────────┐
    │ Data Layer                        │
    │ ├─ Redis (active conversations)   │
    │ ├─ PostgreSQL (persistent)        │
    │ └─ Elasticsearch (search)         │
    └───────────────────────────────────┘

WRITE PATH (User sends message):

User A types "Hello"
    ↓
WebSocket receives message
    ↓
Validate + sanitize
    ↓
Save message to Kafka partition (fast queue)
    ↓
Return ACK to user immediately (instant!)
    ↓
Kafka consumer processes asynchronously:
    ├─ Save to PostgreSQL
    ├─ Update Redis conversation cache
    └─ Route to recipient's WebSocket connection

READ PATH (Load conversation):

User A opens chat with User B
    ↓
Query Redis: GET conversation:A-B
    ↓
If cached:
    └─ Return last 50 messages (instant!)
    
If not in Redis:
    └─ Query PostgreSQL (with pagination)
       SELECT * FROM messages 
       WHERE (from_id = A AND to_id = B) 
       ORDER BY timestamp DESC LIMIT 50
    └─ Populate Redis for next time

OPTIMIZATIONS:

1. Connection Pooling
   WebSocket connections → shared backend
   Prevents connection explosion

2. Message Batching
   Instead of sending each message immediately,
   batch 100 messages every 100ms
   → 100x fewer database writes

3. Presence System (who's online)
   Redis sorted set: "online:timestamp"
   Publish via Kafka every 30s
   TTL 60s → auto-expire offline users

4. Message Acknowledgment
   Client: User A sends message
   Server: Stores in Kafka → ACK to A
   Server: Routes to B → B receives
   B: Client ACK → A marks as "delivered"
   B: User reads → A marks as "read"

SCALING CONSIDERATIONS:

Problem: 1M users online
Solution:
├─ 1000 WebSocket servers (1000 users each)
├─ Each server handles 1000 connections
├─ Total: 1M concurrent connections ✓

Problem: Message fan-out
For group chat (100 users in group):
├─ 1 message = route to 100 users
├─ 100 * 1M messages/day = 100M deliveries/day

Solution:
├─ Use Kafka: publish once to partition
├─ Each server subscribes to relevant partitions
├─ Self-route to local users

Problem: User search ("find @john")
Solution:
├─ Elasticsearch indexes user profiles
├─ Autocomplete queries optimized
├─ Results cached in Redis
```

### Case Study 2: High-Frequency Trading Platform (1M transactions/sec, 99.99% uptime)

```
STRICT REQUIREMENTS:
- Zero data loss
- Sub-millisecond latency (<1ms)
- Exactly-once trade execution
- Audit trail for compliance
- 99.99% uptime (52 min downtime/year)

ARCHITECTURE:

┌──────────────────────────────────────┐
│  Order Entry (Primary DC)            │
│  (Synchronous validation)            │
└────────┬─────────────────────────────┘
         │
    ┌────▼──────────────────┐
    │ Event Log (append-only)
    │ ├─ Trade executed 123  │
    │ ├─ Trade executed 124  │
    │ └─ Trade executed 125  │
    └────┬──────────────────┘
         │
    ┌────▼──────────────────┐
    │ Kafka (High-throughput │
    │ replication to backup) │
    └────┬──────────────────┘
         │
    ┌────▼──────────────────────────┐
    │ Trade Processor (Multi-thread) │
    │ ├─ Thread 1 (USD trades)       │
    │ ├─ Thread 2 (EUR trades)       │
    │ └─ Thread 3 (GBP trades)       │
    └────┬──────────────────────────┘
         │
    ┌────▼────────────────────────┐
    │ Settlement                 │
    │ (Update positions, P&L)     │
    └─────────────────────────────┘
         │
    ┌────▼────────────────────────┐
    │ Backup DC (Standby)        │
    │ (Ready for failover)       │
    └─────────────────────────────┘

LATENCY OPTIMIZATION:

Traditional approach:
Receive → Validate → Database → Return
├─ Network: 0.1ms
├─ Validation: 0.2ms
├─ Database: 5ms ← BOTTLENECK!
├─ Return: 0.1ms
└─ Total: 5.4ms ❌

Optimized approach:
Receive → Validate → In-memory queue → Return
├─ Network: 0.1ms
├─ Validation: 0.2ms
├─ Enqueue: 0.05ms ← FAST!
├─ Return: 0.1ms
└─ Total: 0.45ms ✓

Database update happens async in background!

CODE EXAMPLE:

public class TradeProcessor {
    private final Queue<Trade> tradeQueue;
    private final RingBuffer buffer;  // Disruptor
    
    public void handleOrder(Order order) throws Exception {
        // 1. Synchronous validation
        validateOrder(order);  // 0.2ms
        
        // 2. Atomic write to event log (disk)
        eventLog.append(new TradeEvent(order));  // 0.1ms
        
        // 3. Enqueue for async processing
        Trade trade = new Trade(order);
        if (!tradeQueue.offer(trade, 1, TimeUnit.MILLISECONDS)) {
            throw new QueuingException()...
        }
        
        // Return to client now! (0.45ms total)
        return trade.getId();
    }
}

// Background processor
public void processQueue() {
    while (true) {
        Trade trade = tradeQueue.poll();
        if (trade != null) {
            // Update database
            // Update cache
            // Send confirmation
            // Send to counterparty
        }
    }
}

FAULT TOLERANCE:

1. Event Log (Write-Ahead Log)
   ├─ Dual-write: Memory + SSD (NVMe)
   ├─ RAID 1 for redundancy
   ├─ Recovery: Replay from log

2. Kafka Replication
   ├─ Primary DC → Backup DC
   ├─ Min ISR = 2 (both sites)
   ├─ If primary fails → backup takes over

3. Distributed Consensus (Raft)
   ├─ 3 nodes voting for leader
   ├─ 2/3 quorum required
   ├─ Prevents split-brain

COMPLIANCE & AUDIT:

Every trade stored with:
├─ Timestamp (microsecond precision)
├─ User ID
├─ Order details
├─ Execution price
├─ Commission
├─ Counterparty
└─ Digital signature

Immutable log for 7 years (regulatory requirement)

EXPECTED RESULTS:

Latency: <1ms (p99)
Throughput: 1M transactions/sec
Uptime: 99.99% (5M9s annually)
Data loss: 0
Duplicates: 0
```

### Case Study 3: Video Streaming Platform (10B views/day, 1M simultaneous viewers)

```
PROBLEM: Streaming 4K video to millions of users simultaneously

TRADITIONAL APPROACH (direct download):
Server capacity: 1Gbps = 125 MB/s = ~2 concurrent 4K streams
Need 500K servers for 1M viewers ❌ Expensive!

SOLUTION: CDN + Caching + Adaptive Bitrate

┌────────────────────────────────────────────┐
│ Origin Server (San Francisco)              │
│ ├─ Master copy of videos                   │
│ ├─ 100 Gbps pipe                          │
│ └─ Playback servers (load balanced)        │
└────────────┬───────────────────────────────┘
             │
    ┌────────▼──────────────────┐
    │ CDN (Content Delivery)    │
    │ ├─ Tokyo edge             │
    │ ├─ London edge            │
    │ ├─ Sydney edge            │
    │ └─ 200+ edge locations    │
    └────────┬──────────────────┘
             │
    ┌────────▼──────────────────┐
    │ User (Frankfurt)          │
    │ ← Requests from London    │
    │   edge (1 hop, no latency)│
    └───────────────────────────┘

ADAPTIVE BITRATE STREAMING (ABR):

Network monitor detects bandwidth:
├─ High (>25 Mbps): 4K (3840x2160), 25 Mbps
├─ Good (>10 Mbps): 1080p (1920x1080), 8 Mbps
├─ Medium (>5 Mbps): 720p (1280x720), 4 Mbps
├─ Poor (>2 Mbps): 480p (854x480), 1.5 Mbps
└─ Very poor (<2 Mbps): 360p (640x360), 0.8 Mbps

Smooth transitions:
├─ User's network degrades
├─ Player detects lower bandwidth
├─ Switch to lower bitrate in buffer
├─ User sees quality reduce (not buffering!)

PROTOCOL: HLS (HTTP Live Streaming)

Video segmented into 2-second chunks:

video.mp4 →
├─ segment-0.ts (2s)
├─ segment-1.ts (2s)
├─ segment-2.ts (2s)
└─ ...

Manifest file (playlist):

#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:2

#EXTINF:2.0,
segment-0.ts
#EXTINF:2.0,
segment-1.ts
#EXTINF:2.0,
segment-2.ts
...

Client requests:
GET /video.m3u8 → Returns manifest
GET /segment-0.ts
GET /segment-1.ts (while playing segment 0)
...

Multiple bitrates:
├─ playlist-4k.m3u8 (references 4k segments)
├─ playlist-1080p.m3u8 (references 1080p segments)
├─ playlist-720p.m3u8
└─ ...

CACHING STRATEGY:

┌─────────────────────────────────────────┐
│ Cache Levels                            │
├─────────────────────────────────────────┤
│ 1. Browser cache                        │
│    - Recent segments (not all)          │
│    - TTL: 1 hour                        │
│                                         │
│ 2. CDN edge cache                       │
│    - Popular videos (1GB SSD)           │
│    - TTL: 1 month or more               │
│                                         │
│ 3. CDN regional cache                   │
│    - More storage (1TB)                 │
│    - Backup for edge                    │
│                                         │
│ 4. Origin storage                       │
│    - Master copy (petabytes)            │
│    - Rarely accessed                    │
└─────────────────────────────────────────┘

Hit Ratio Analysis:

New video (first hour):
├─ Edge cache cold → requests go to regional
├─ Regional cache cold → requests go to origin
├─ Origin handles load (hopefully within capacity)

Popular video (trending):
├─ 10K concurrent viewers
├─ All streaming same video
├─ Each edge caches locally
├─ 99% cache hits on edge!

Least popular videos:
├─ Single viewer worldwide
├─ Stream directly from origin
└─ Single connection sufficient

ANALYTICS:

For each segment request:
├─ User ID
├─ Video ID
├─ Bitrate
├─ Buffering time
├─ Device type
├─ Geographic location
└─ Timestamp

Aggregated:
├─ Average play time (view engagement)
├─ Drop-off rate (where users leave?)
├─ Device performance (Android vs iOS)
├─ Geographic performance (EU slow?)
└─ Predict/reproduce issues

INFRASTRUCTURE:

Storage: 1 EB (1000 PB)
├─ 100 popular videos: 1 TB each = 100 TB
├─ 1M medium videos: 10 GB each = 10 PB
├─ 10M unpopular videos: 100 MB = 1000 PB

CDN network:
├─ 200+ edge locations
├─ Interconnected (high-capacity links)
├─ Regional redundancy:
│  ├─ 3 edges per region
│  ├─ If 1 fails, users reroute
│  └─ No service degradation
└─ 99.99% uptime per edge
```

---

## ADVANCED PATTERNS

### Pattern: Event Sourcing + CQRS + Real-Time Processing

```
COMPLETE ARCHITECTURE:

User Action (Complex Online Shopping)
    │
    ├─ ProductViewed
    ├─ ItemAddedToCart
    ├─ CheckoutStarted
    ├─ PaymentProcessed
    ├─ OrderConfirmed
    └─ ShipmentCreated

Each event flows:

┌────────────────────────────────────────┐
│  Event Store (write model)             │
│  ├─ Append-only log                    │
│  ├─ Immutable history                  │
│  └─ Perfect for audit                  │
└─────────┬──────────────────────────────┘
          │ (Kafka topic: domain events)
          │
┌─────────▼──────────────────────────────┐
│  Event Projections (read models)       │
│                                        │
│  1. Order View                         │
│     ├─ Current status                  │
│     ├─ Items                           │
│     ├─ Total price                     │
│     └─ Shipping address                │
│                                        │
│  2. Customer Analytics                │
│     ├─ Total spent                     │
│     ├─ Favorite category               │
│     ├─ Return rate                     │
│     └─ Churn score                     │
│                                        │
│  3. Inventory View                     │
│     ├─ Available stock                 │
│     ├─ Reserved inventory              │
│     └─ Reorder levels                  │
│                                        │
│  4. Financial Report                   │
│     ├─ Revenue by day                  │
│     ├─ Cost of goods                   │
│     └─ Profit margin                   │
│                                        │
│  5. Real-Time Dashboard                │
│     ├─ Orders/minute                   │
│     ├─ Revenue/hour                    │
│     └─ Churn alerts                    │
└─────────┬──────────────────────────────┘
          │
    Queries read these views (FAST!)

IMPLEMENTATION EXAMPLE:

// 1. Event definition
public abstract class DomainEvent {
    protected String aggregateId;
    protected Instant timestamp;
    
    public abstract void apply(OrderAggregate state);
}

public class OrderCreatedEvent extends DomainEvent {
    private String userId;
    private List<OrderItem> items;
    
    @Override
    public void apply(OrderAggregate order) {
        order.status = "PENDING_PAYMENT";
        order.items = items;
    }
}

public class PaymentProcessedEvent extends DomainEvent {
    private String transactionId;
    private double amount;
    
    @Override
    public void apply(OrderAggregate order) {
        order.status = "CONFIRMED";
        order.paymentId = transactionId;
    }
}

// 2. Event store (append-only)
public class EventStore {
    private List<DomainEvent> events;  // Could be database
    
    public void store(DomainEvent event) {
        events.add(event);  // Immutable append
        
        // Publish to Kafka for subscribers
        kafkaProducer.send(event);
    }
}

// 3. Projections (read models)
@Service
public class OrderViewProjection {
    
    @EventListener
    public void handle(OrderCreatedEvent event) {
        OrderView view = new OrderView(
            event.aggregateId,
            event.userId,
            event.items,
            "PENDING_PAYMENT"
        );
        orderViewRepository.save(view);
    }
    
    @EventListener
    public void handle(PaymentProcessedEvent event) {
        OrderView view = orderViewRepository
            .findById(event.aggregateId);
        view.status = "CONFIRMED";
        view.paymentId = event.transactionId;
        orderViewRepository.save(view);
    }
}

// 4. Query (FAST!)
@GetMapping("/orders/{id}")
public OrderView getOrder(@PathVariable String id) {
    // Direct table scan, no complex JOINs!
    return orderViewRepository.findById(id);
}
```

---

---

# JAVA DEEP DIVE - JVM, CONCURRENCY, MEMORY, OOP

## 1. JVM FUNDAMENTALS

### How JVM Works (Complete Flow)

```
┌─────────────────────────────────────────────┐
│ SOURCE CODE (.java)                         │
│ public class Hello {                        │
│   public static void main(String[] args) { │
│     System.out.println("Hello");            │
│   }                                         │
│ }                                           │
└────────────┬────────────────────────────────┘
             │
             ▼ (javac compiler)
             
┌─────────────────────────────────────────────┐
│ BYTECODE (.class)                           │
│ CAFEBABE (magic number)                     │
│ 00 01 00 02 (version info)                  │
│ Constant pool (strings, method refs, etc)   │
│ Methods in bytecode format                  │
└────────────┬────────────────────────────────┘
             │
             ▼ (java command/JVM startup)
             
┌──────────────────────────────────────────────────┐
│ JVM (Java Virtual Machine)                       │
│                                                  │
│ ┌─ Class Loader Subsystem                       │
│ │  ├─ Bootstrap ClassLoader                     │
│ │  │   (loads java.lang, java.util, etc)        │
│ │  ├─ Extension ClassLoader                     │
│ │  │   (loads from JAVA_HOME/lib/ext)           │
│ │  └─ Application ClassLoader                   │
│ │      (loads from classpath)                   │
│ │                                              │
│ ├─ Memory Areas                                │
│ │  ├─ Heap (shared, garbage collected)         │
│ │  ├─ Stack (per-thread)                       │
│ │  ├─ Method Area (class structures)           │
│ │  ├─ Program Counter (per-thread)             │
│ │  └─ Native Method Stack                      │
│ │                                              │
│ ├─ Execution Engine                           │
│ │  ├─ JIT Compiler (Just-In-Time)              │
│ │  ├─ Interpreter                              │
│ │  └─ Garbage Collector                        │
│ │                                              │
│ └─ Native Interface (JNI)                      │
└────────────┬─────────────────────────────────┘
             │
             ▼ Native code execution
             
┌──────────────────────────┐
│ OPERATING SYSTEM         │
│ ├─ Process               │
│ ├─ Threads               │
│ └─ Memory management     │
└──────────────────────────┘
```

### JVM Initialization Sequence

```java
// Step 1: Class Loading (Linking + Initialization)
public class Application {
    static {
        System.out.println("Static initializer");  // ← Runs before main()
    }
}

// JVM initialization:
// 1. Bootstrap ClassLoader loads rt.jar
// 2. Extension ClassLoader loads ext classes
// 3. Application ClassLoader loads your app
// 4. Class linking: verification, preparation, resolution
// 5. Class initialization: static blocks executed
// 6. main() method invoked

// Step 2: Object Creation
String str = new String("Hello");

// What happens:
// 1. ClassLoader loads String.class (if not loaded)
// 2. Memory allocated on heap
// 3. Instance variables initialized (null, 0, false)
// 4. Constructor runs
// 5. Reference assigned to str variable (on stack)

// Step 3: Method Execution
public void processData(String input) {
    // Local variables on stack
    int count = 0;           // Stack: int (4 bytes)
    String[] data = new String[10];  // Stack: reference
                                     // Heap: array object
    
    for (int i = 0; i < 10; i++) {
        data[i] = new String("item");  // New object on heap
    }
}

// When method returns:
// Stack frame popped
// Local variables destroyed
// Objects remain on heap (until GC)
```

### JVM Memory Model (Detailed)

```
HEAP (shared across threads, garbage collected):
┌──────────────────────────────────────┐
│ Young Generation (Eden + Survivors)  │ ~33% of heap
│  ├─ Eden: 80% (new objects)         │
│  ├─ Survivor 0: 10%                 │
│  └─ Survivor 1: 10%                 │
├──────────────────────────────────────┤
│ Old Generation                       │ ~66% of heap
│  (Long-lived objects)                │
├──────────────────────────────────────┤
│ Metaspace (Java 8+)                  │
│  (Class metadata, not GC'd like Java 7)
└──────────────────────────────────────┘

STACK (per-thread, not garbage collected):
Thread 1 Stack:
┌─────────────────────┐
│ main() frame        │
│ ├─ args: String[]   │
│ ├─ temp: int        │
│ └─ local: User      │ ← reference to heap
├─────────────────────┤
│ processUser() frame │
│ ├─ user: User       │ ← reference to heap
│ └─ result: boolean  │
├─────────────────────┤
│ helper() frame      │
│ ├─ x: int = 5       │
│ └─ y: int = 10      │
└─────────────────────┘
(Grows downward, popped when method returns)

METHOD AREA (shared, not GC'd):
├─ Class structures
├─ Method data
├─ Code for methods
├─ Runtime constant pool
└─ Field data

PROGRAM COUNTER:
├─ Address of current JVM instruction
├─ If executing native: undefined
└─ Per-thread (1 per thread)

NATIVE METHOD STACK:
└─ Memory for native methods (C/C++)
```

### JVM Command Line Options

```bash
# Memory allocation
java -Xms1024m -Xmx4096m MyApp
# -Xms: Initial heap (1024MB)
# -Xmx: Maximum heap (4096MB)

# Garbage Collection selection
java -XX:+UseG1GC MyApp           # G1GC (default Java 9+)
java -XX:+UseParallelGC MyApp     # Parallel GC (high throughput)
java -XX:+UseSerialGC MyApp       # Serial GC (single-threaded)
java -XX:+UseZGC MyApp            # ZGC (ultra-low latency)

# GC Tuning
java -XX:NewRatio=2 MyApp         # Young:Old = 1:2
java -XX:MaxTenuringThreshold=15 MyApp  # Promote after 15 GC cycles

# Monitoring
java -XX:+PrintGCDetails -XX:+PrintGCTimeStamps MyApp
# Prints detailed GC information

java -XX:+TraceClassLoading MyApp
# Shows which classes are loaded

# JIT Compilation
java -XX:TieredStopAtLevel=4 MyApp  # Enable all tiers
java -XX:-TieredCompilation MyApp    # Disable tiered compilation

# Profiling
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintSafepointStatistics MyApp
java -XX:+PrintCompilation MyApp    # Show JIT compilation
```

---

## 2. CONCURRENCY MANAGEMENT

### Thread Lifecycle & States

```
┌─────────────────┐
│     NEW         │  Created but not started
└────────┬────────┘
         │ thread.start()
         ▼
┌─────────────────┐
│   RUNNABLE      │  Ready to run or running
└────────┬────────┘
         │
▲────────┴────────┐
│                 │
│    wait()       │
│    join()       │
│    sleep()      │
│
┌─────────────────┐
│    WAITING      │  Indefinitely waiting
└────────┬────────┘
         │ notify()
         ▼
┌─────────────────┐
│   RUNNABLE      │  ...
└────────┬────────┘
         │
▲────────┴────────┐
│                 │
│    sleep(ms)    │
│    wait(ms)     │
│
┌─────────────────┐
│   TIMED_WAIT    │  Waiting with timeout
└────────┬────────┘
         │ timeout passes or notify
         ▼
┌─────────────────┐
│   RUNNABLE      │  ...
└────────┬────────┘
         │ thread finishes
         ▼
┌─────────────────┐
│   TERMINATED    │  Dead, cannot restart
└─────────────────┘
```

### Synchronization Mechanisms

```java
// 1. SYNCHRONIZED (Mutex/Monitor Lock)
public class Counter {
    private int count = 0;
    
    // Method synchronization
    public synchronized void increment() {
        count++;  // Only one thread at a time
    }
    
    // Block synchronization (more granular)
    public void incrementBlock() {
        synchronized(this) {
            count++;
        }
    }
    
    // Performance: SLOWEST but simplest
}

// 2. VOLATILE (Memory visibility, NOT atomicity)
public class Flag {
    private volatile boolean running = false;
    
    // Memory barrier: ensures all threads see latest value
    // But NOT atomic for operations!
}

// 3. ATOMIC CLASSES (Lock-free)
public class AtomicCounter {
    private AtomicInteger count = new AtomicInteger(0);
    
    public void increment() {
        count.incrementAndGet();  // Atomic operation (CAS)
    }
    
    // Performance: FAST, no lock
    // Under the hood: Compare-And-Swap CPU instruction
}

// 4. LOCKS (ReentrantLock)
public class CounterWithLock {
    private final ReentrantLock lock = new ReentrantLock();
    private int count = 0;
    
    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock();
        }
    }
    
    // More powerful than synchronized:
    // - Trylock (non-blocking)
    // - Timeout
    // - Fair queuing
    // - Condition variables
    
    public boolean tryIncrement() throws InterruptedException {
        if (lock.tryLock(1, TimeUnit.SECONDS)) {
            try {
                count++;
                return true;
            } finally {
                lock.unlock();
            }
        }
        return false;
    }
}

// 5. READ-WRITE LOCK (Multiple readers, single writer)
public class CachedData {
    private String data;
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    
    public String read() {
        rwLock.readLock().lock();
        try {
            return data;  // Multiple threads can read concurrently
        } finally {
            rwLock.readLock().unlock();
        }
    }
    
    public void write(String newData) {
        rwLock.writeLock().lock();
        try {
            data = newData;  // Exclusive access
        } finally {
            rwLock.writeLock().unlock();
        }
    }
}

// 6. SEMAPHORE (Pool limit)
public class ConnectionPool {
    private final Semaphore semaphore = new Semaphore(3);  // Max 3 connections
    
    public void useConnection() {
        try {
            semaphore.acquire();  // Decrement (block if 0)
            try {
                System.out.println("Using connection");
                Thread.sleep(1000);
            } finally {
                semaphore.release();  // Increment
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}

// 7. BARRIER (Wait for all threads)
public class Rendezvous {
    private final CyclicBarrier barrier = new CyclicBarrier(3);  // 3 threads
    
    public void waitForOthers() {
        try {
            barrier.await();  // Block until 3 threads reach here
            System.out.println("All threads arrived!");
        } catch (InterruptedException | BrokenBarrierException e) {
            e.printStackTrace();
        }
    }
}

// 8. COUNTDOWN LATCH (One-time signal)
public class WaitForCompletion {
    private final CountDownLatch latch = new CountDownLatch(3);
    
    public void signalCompletion() {
        System.out.println("Task completed");
        latch.countDown();  // Decrement
    }
    
    public void waitForAllTasks() throws InterruptedException {
        latch.await();  // Block until count = 0
        System.out.println("All 3 tasks done!");
    }
}

// COMPARISON TABLE:
/*
Type              | Use Case                    | Performance
--|--|--|
synchronized      | Simple mutual exclusion     | Slow (monitor overhead)
volatile          | Simple flag sharing         | Very Fast
Atomic*           | Lock-free counters          | Fast
ReentrantLock     | Advanced locking needs      | Medium
ReadWriteLock     | Many readers, few writers   | Fast for reads
Semaphore         | Resource pool limiting      | Medium
CyclicBarrier     | Synchronize threads        | Medium
CountDownLatch    | One-time signal            | Fast
*/
```

### Common Concurrency Issues & Solutions

```java
// ISSUE 1: Race Condition
class BankAccount {
    private int balance = 1000;
    
    // ❌ UNSAFE: race condition
    public void withdraw(int amount) {
        if (balance >= amount) {
            balance = balance - amount;  // 3 operations: read, calc, write
        }
    }
    
    // Thread 1: reads 1000, calculates 900, writes 900
    // Thread 2: reads 1000 (before Thread 1 writes!), calculates 900, writes 900
    // Result: Lost 100! (should be 800)
    
    // ✓ SOLUTION: Atomic operation
    public synchronized void withdraw(int amount) {
        if (balance >= amount) {
            balance -= amount;  // Now atomic
        }
    }
}

// ISSUE 2: Deadlock
class Deadlock {
    Object lock1 = new Object();
    Object lock2 = new Object();
    
    // ❌ DEADLOCK RISK
    public void method1() {
        synchronized(lock1) {
            Thread.sleep(100);  // Simulate work
            synchronized(lock2) {
                System.out.println("Method 1");
            }
        }
    }
    
    public void method2() {
        synchronized(lock2) {  // Acquiring in DIFFERENT order!
            Thread.sleep(100);
            synchronized(lock1) {  // Waiting for lock1 held by method1
                System.out.println("Method 2");
            }
        }
    }
    
    // Thread 1: Acquires lock1, waits for lock2
    // Thread 2: Acquires lock2, waits for lock1
    // DEADLOCK!
    
    // ✓ SOLUTION: Acquire in SAME order
    public void method1Fixed() {
        synchronized(lock1) {
            synchronized(lock2) {
                System.out.println("Method 1");
            }
        }
    }
    
    public void method2Fixed() {
        synchronized(lock1) {  // Same order!
            synchronized(lock2) {
                System.out.println("Method 2");
            }
        }
    }
}

// ISSUE 3: Livelock (threads keep retrying)
class Livelock {
    private AtomicBoolean lock1 = new AtomicBoolean(false);
    private AtomicBoolean lock2 = new AtomicBoolean(false);
    
    // ❌ LIVELOCK: busy-waiting, no progress
    public void acquire() {
        while (true) {
            if (lock1.getAndSet(true)) continue;  // Retry
            if (lock2.getAndSet(true)) {
                lock1.set(false);  // Release and retry
                continue;
            }
            break;  // Both locked
        }
    }
    
    // Threads constantly release and retry, never making progress
    
    // ✓ SOLUTION: Use proper synchronization, not polling
    public void acquireFixed() {
        synchronized(lock1) {
            synchronized(lock2) {
                // Both locked, proceed
            }
        }
    }
}

// ISSUE 4: Starvation
class Starvation {
    private Object lock1 = new Object();
    private Object lock2 = new Object();
    
    public void heavyMethod() {
        synchronized(lock1) {
            for (int i = 0; i < 1_000_000; i++) {
                // Long operation → other threads starved!
            }
        }
    }
    
    // ✓ SOLUTION: Break into smaller synchronized blocks
    public void heavyMethodFixed() {
        for (int i = 0; i < 1_000_000; i += 1000) {
            synchronized(lock1) {
                for (int j = 0; j < 1000; j++) {
                    // Smaller critical section
                }
            }
        }
    }
}

// ISSUE 5: Memory Visibility
class MemoryVisibility {
    private boolean initialized = false;
    
    // ❌ NOT VISIBLE: Thread 2 may not see the change
    public void init() {
        initialized = true;
    }
    
    public void check() {
        while (!initialized) {
            System.out.println("Waiting...");
            // Infinite loop! Thread 2 never sees true!
        }
    }
    
    // ✓ SOLUTION: Use volatile
    private volatile boolean initializedFixed = false;
    
    public void initFixed() {
        initializedFixed = true;
    }
    
    public void checkFixed() {
        while (!initializedFixed) {
            System.out.println("Waiting...");
            // Now sees the change
        }
    }
}
```

---

## 3. MEMORY MANAGEMENT & GC

### Heap Layout & Object Lifecycle

```
MEMORY ALLOCATION:

Stack (Thread-local):
┌───────────────────────────────┐
│ User user = new User();       │ ← "user" variable (8 bytes reference)
│ int age = 30;                 │ ← "age" variable (4 bytes int)
│ String name = "Alice";        │ ← "name" reference (8 bytes)
└───────────────────────────────┘

Heap (Shared):
┌───────────────────────────────┐
│ User@0x1000 {                 │
│   name: String@0x2000         │
│   age: 30                      │
│   email: String@0x3000        │
│ }                             │
│                               │
│ String@0x2000 = "Alice"       │
│ String@0x3000 = "alice@...    │
└───────────────────────────────┘

Object Creation Cost:
1. Memory allocation (find free space)
2. Zero-initialization (fields set to default)
3. Constructor execution
4. Reference update

Total: ~10-100 nanoseconds per object
(millions of objects created per second!)


YOUNG GENERATION GC (every few seconds):

Before GC:
Eden: [Obj1][Obj2][Obj3][Obj4][Obj5] (Full!)
Survivor0: []
Survivor1: [Obj0-age1]

GC runs:
1. Mark phase: which objects are reachable?
   ├─ Obj1: reachable (referenced from stack) ✓
   ├─ Obj2: reachable (referenced) ✓
   ├─ Obj3: NOT reachable ✗ (delete)
   ├─ Obj4: reachable ✓
   ├─ Obj5: reachable ✓

2. Copy phase:
   Survivor0: [Obj1-age1][Obj2-age1][Obj4-age1][Obj5-age1]
   
3. Promote "old" survivors:
   If Obj0 age > MaxTenuringThreshold (15):
   Old Gen: [Obj0]

After GC:
Eden: [] (cleared!)
Survivor0: [newly promoted]
Survivor1: [Obj1-age1][Obj2-age1][Obj4-age1][Obj5-age1]
Old Gen: [Obj0]


FULL GC (every few minutes when needed):

Compaction phase (expensive!):
Before: [ObjA] [HOLE] [ObjB] [HOLE] [ObjC]
                ↑ fragmented
After:  [ObjA] [ObjB] [ObjC] [HOLE] [HOLE]
             ↑ compacted

Benefits:
- Allocation pointer moves right (bump allocation)
- Next allocation instant (no search)
```

### Memory Leak Detection & Prevention

```java
// EXAMPLE 1: WeakHashMap (prevent memory leaks)
public class CacheExample {
    // ❌ PROBLEM: If key object is GC'd, entry remains
    private Map<String, String> weakCache = new WeakHashMap<>();
    
    public void cache(String key, String value) {
        weakCache.put(key, value);
    }
    
    // When key is no longer referenced:
    // → Eligible for GC
    // → WeakHashMap automatically removes entry
    // → No memory leak!
}

// EXAMPLE 2: SoftReference (cache that survives light GC)
public class SoftCache<K, V> {
    private Map<K, SoftReference<V>> cache = new HashMap<>();
    
    public V get(K key) {
        SoftReference<V> ref = cache.get(key);
        if (ref != null) {
            V value = ref.get();
            if (value != null) {
                return value;  // Still alive
            } else {
                cache.remove(key);  // GC'd, remove entry
            }
        }
        return null;
    }
    
    public void put(K key, V value) {
        cache.put(key, new SoftReference<>(value));
    }
    
    // SoftReference: GC'd only if memory pressure high
    // Perfect for caches: keep until needed
}

// EXAMPLE 3: ThreadLocal Leak Prevention
public class RequestContext {
    private static ThreadLocal<User> userContext = 
        ThreadLocal.withInitial(() -> null);
    
    // ❌ LEAK: If remove() not called, value stays in thread
    public static void setUser(User user) {
        userContext.set(user);
    }
    
    public static User getUser() {
        return userContext.get();
    }
    
    // ✓ SOLUTION: Use AutoCloseable
    public static void cleanup() {
        userContext.remove();  // MUST call!
    }
}

// Better: RequestScoped context
public class RequestContextManager implements AutoCloseable {
    private static ThreadLocal<User> userContext = new ThreadLocal<>();
    
    public RequestContextManager(User user) {
        userContext.set(user);
    }
    
    @Override
    public void close() {
        userContext.remove();  // Auto-cleanup
    }
}

// Usage:
try (RequestContextManager ctx = new RequestContextManager(user)) {
    // Use user
}  // close() called automatically!

// EXAMPLE 4: Connection Resource Leak
public class DatabaseConnection {
    private Connection conn;
    
    // ❌ LEAK: If exception thrown, close() never called
    public void query() throws SQLException {
        conn = DriverManager.getConnection(...);
        ResultSet rs = conn.createStatement().executeQuery("...");
        // Process results...
        rs.close();
        conn.close();
    }
    
    // ✓ SOLUTION: Try-with-resources (auto-close)
    public void queryFixed() throws SQLException {
        try (Connection conn = DriverManager.getConnection(...);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery("...")) {
            // Process results...
        }  // close() called automatically even if exception!
    }
}

// GC Tuning to reduce leaks:
// 1. -XX:+UnlockDiagnosticVMOptions -XX:+TraceClassLoading
//    (see which classes loaded, can spot issues)
// 2. -XX:+PrintClassHistogram
//    (histogram of objects in memory)
// 3. Use jmap to dump heap at runtime

// Runtime Heap Dump:
// jmap -dump:live,format=b,file=heap.bin <PID>
// Analyze in Eclipse MAT or Java Flight Recorder
```

---

## 4. OOP IN JAVA

### Pillars of OOP

```
ENCAPSULATION: Hide internal state, expose interface

public class User {
    // Private: hidden from outside
    private String password;
    private int age;
    
    // Public: exposed interface
    public void setPassword(String pwd) {
        if (pwd.length() < 8) {
            throw new IllegalArgumentException("Min 8 chars");
        }
        this.password = pwd;
    }
    
    public void setAge(int age) {
        if (age < 0 || age > 150) {
            throw new IllegalArgumentException("Invalid age");
        }
        this.age = age;
    }
    
    // Can't set invalid states!
}

INHERITANCE: Share code across related classes

public class Animal {
    protected String name;
    
    public void move() {
        System.out.println("Moving...");
    }
}

public class Dog extends Animal {
    @Override
    public void move() {
        System.out.println("Running on 4 legs");
    }
}

public class Bird extends Animal {
    @Override
    public void move() {
        System.out.println("Flying");
    }
}

// Problem: What if animal both runs AND flies?
// Inheritance hierarchy breaks!
// Solution: Use interfaces + composition instead

POLYMORPHISM: Same method, different behavior

Animal dog = new Dog();
Animal bird = new Bird();

dog.move();   // "Running on 4 legs"
bird.move();  // "Flying"

// Same reference type, different execution!
// Resolved at runtime (NOT compilation)

ABSTRACTION: Show only essential, hide complexity

public abstract class DatabaseConnection {
    abstract void connect();
    abstract void query(String sql);
    abstract void close();
}

public class PostgresConnection extends DatabaseConnection {
    // Implement specific to Postgres
}

public class MySQLConnection extends DatabaseConnection {
    // Implement specific to MySQL
}

// Client doesn't care which DB, just uses interface
DatabaseConnection conn = getConnection();  // Postgres or MySQL?
conn.connect();  // Works either way!
```

### SOLID Principles

```java
// S: SINGLE RESPONSIBILITY PRINCIPLE
// Class should have ONE reason to change

// ❌ BAD: Multiple responsibilities
public class UserManager {
    public void createUser(String name, String email) { }
    public void sendEmail(String email, String message) { }
    public void logActivity(String action) { }
    public void validateEmail(String email) { }
    public void encryptPassword(String pwd) { }
}
// If email logic changes, logging changes, etc → all break

// ✓ GOOD: Separate responsibilities
public class UserManager {
    private EmailService emailService;
    private ActivityLogger logger;
    private PasswordEncryptor encryptor;
    
    public void createUser(String name, String email) {
        emailService.send(email, "Welcome");
        logger.log("User created");
        // Each responsibility delegated
    }
}

// O: OPEN-CLOSED PRINCIPLE
// Open for extension, closed for modification

// ❌ BAD: Must modify existing code to add new type
public class PaymentProcessor {
    public void process(String type, double amount) {
        if ("credit".equals(type)) {
            processCreditCard(amount);
        } else if ("paypal".equals(type)) {
            processPaypal(amount);
        } else if ("bitcoin".equals(type)) {
            processBitcoin(amount);
        }
        // Adding new type requires modifying this class!
    }
}

// ✓ GOOD: Extension via interface, no modification
public interface PaymentMethod {
    void process(double amount);
}

public class CreditCardPayment implements PaymentMethod {
    public void process(double amount) { }
}

public class PaypalPayment implements PaymentMethod {
    public void process(double amount) { }
}

public class PaymentProcessor {
    private PaymentMethod method;
    
    public void process(double amount) {
        method.process(amount);  // Works for any payment type!
    }
}

// L: LISKOV SUBSTITUTION PRINCIPLE
// Subtype must be substitutable for parent type

// ❌ BAD: Bird can't fly
public class Bird {
    public void fly() {
        System.out.println("Flying");
    }
}

public class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("Penguins can't fly");
    }
}

// Client code breaks:
Bird bird = new Penguin();
bird.fly();  // Exception! Not substitutable!

// ✓ GOOD: Proper hierarchy
public abstract class Bird { }

public class FlyingBird extends Bird {
    public void fly() { }
}

public class SwimmingBird extends Bird {
    public void swim() { }
}

public class Penguin extends SwimmingBird {
    public void swim() { System.out.println("Swimming"); }
}

// I: INTERFACE SEGREGATION PRINCIPLE
// Clients shouldn't depend on interfaces they don't use

// ❌ BAD: Fat interface
public interface Worker {
    void work();
    void eat();
    void sleep();
    void reportBug();
}

// Robot must implement eat/sleep (doesn't make sense!)
public class Robot implements Worker {
    public void eat() { throw new UnsupportedOperationException(); }
    public void sleep() { throw new UnsupportedOperationException(); }
}

// ✓ GOOD: Segregated interfaces
public interface Worker {
    void work();
}

public interface LivingBeing {
    void eat();
    void sleep();
}

public interface BugReporter {
    void reportBug();
}

public class Robot implements Worker {
    public void work() { }
}

public class Developer implements Worker, LivingBeing, BugReporter {
    public void work() { }
    public void eat() { }
    public void sleep() { }
    public void reportBug() { }
}

// D: DEPENDENCY INVERSION PRINCIPLE
// Depend on abstractions, not concretions

// ❌ BAD: Depends on concrete class
public class UserRepository {
    private PostgresDatabase db = new PostgresDatabase();
    
    public User find(int id) {
        return db.query("...");
    }
}
// If need to switch to MySQL → must change UserRepository!

// ✓ GOOD: Depends on interface
public interface Database {
    User query(String sql);
}

public class UserRepository {
    private Database db;  // Injected abstraction
    
    public UserRepository(Database db) {
        this.db = db;
    }
    
    public User find(int id) {
        return db.query("...");
    }
}

// Now can pass any Database implementation!
new UserRepository(new PostgresDatabase());
new UserRepository(new MySQLDatabase());
```

---



## Offre de Poste Analysée

```
Position: Ingénieur Software Full Stack (Confirmé)
Niveau: 1-2 ans d'expérience ("Confirmé")
Stack: TypeScript/JavaScript + React/Angular + Node.js/Spring Boot + React Native/Swift
Responsabilités: Frontend + Backend + Mobile + Architecture + DevOps
```

## 1. ANALYSE DÉTAILLÉE DE L'OFFRE

### Qu'ils cherchent RÉELLEMENT:

```
❌ PAS un pur frontend
❌ PAS un pur backend
✅ QUELQU'UN capable de:
   ├─ Comprendre architecture globale
   ├─ Développer frontend performant
   ├─ Créer API robuste
   ├─ Développer mobile (au moins hybrride)
   ├─ Participer aux choix d'architecture
   └─ Collaborer sur bonnes pratiques
```

### Mots clés importants:

- **"Confirmé"** → Pas junior, mais pas senior
- **"Solide culture architecture"** → Comprendre patterns, scalabilité
- **"Bonnes pratiques"** → Clean code, SOLID, design patterns
- **"Sens du produit"** → Pas juste coder, comprendre business
- **"Qualité du code"** → Unit tests, documentation, reviews

---

## 2. QUESTIONS PROBABLES À L'ENTRETIEN

### FRONTEND (TypeScript/React)

**Question 1: "Explique-moi comment tu optimiserais un composant React qui re-render trop"**

Réponse attendue:
```typescript
// PROBLEM: Unnecessary re-renders
function ParentComponent() {
    const [count, setCount] = useState(0);
    const [name, setName] = useState("Jean");
    
    return (
        <>
            <button onClick={() => setCount(count + 1)}>Count: {count}</button>
            <ChildComponent name={name} />
        </>
    );
}
// Problem: ChildComponent re-renders chaque fois que count change!

// SOLUTIONS:
// 1. React.memo
const ChildComponent = React.memo(function Child({name}) {
    console.log("Rendered");  // Seulement si name change
    return <div>{name}</div>;
});

// 2. useMemo
const sortedUsers = useMemo(
    () => users.sort((a, b) => a.name.localeCompare(b.name)),
    [users]  // Recalculate seulement si users change
);

// 3. useCallback
const handleAdd = useCallback(() => {
    setItems(prev => [...prev, {}]);
}, []);  // Same function reference unless dependency change

// 4. useTransition (for slow updates)
const [isPending, startTransition] = useTransition();
startTransition(() => {
    // Heavy update here - UI stays responsive
});
```

Points clés à mentionner:
- Profiler tool dans React DevTools
- Identifier exactement QUOI re-render
- NOT premature optimization
- Mesurer impact avant/après

**Question 2: "REST vs GraphQL. When would you use each? Explain trade-offs"**

Réponse:
```
REST:
✓ Simple, standard HTTP
✓ Caching facile (HTTP standards)
✓ Mature ecosystem
✗ Over-fetching (trop de données)
✗ Under-fetching (besoin plusieurs requests)
✗ Versioning complexity (/v1/, /v2/)

GraphQL:
✓ Get exactly what you need
✓ Single request
✓ Flexible queries
✗ Caching plus complexe
✗ Query complexity (DOS risk)
✗ Learning curve

QUAND UTILISER:
REST: APIs simples, mobile clients, caching important
GraphQL: Multiple frontends, complex data, mobile bandwidth critical

POUR CETTE OFFRE:
Mention: "Je préfère REST pour startups (simplicité),
grapQL si infrastructure/équipe support"
```

**Question 3: "Décris ton approche pour une application web performante"**

Réponse structure:
```
1. Frontend Performance:
   ├─ Code splitting (lazy load routes)
   ├─ Bundle optimization (tree shaking, minify)
   ├─ Image optimization (webp, lazy load)
   ├─ Caching strategy (service workers)
   ├─ CDN for static assets
   └─ Lighthouse scoring (90+)

2. Backend Performance:
   ├─ Database indexing
   ├─ Query optimization (avoid N+1)
   ├─ Caching layer (Redis)
   ├─ API optimization (pagination, filtering)
   └─ Rate limiting

3. Monitoring:
   ├─ Real User Monitoring (RUM)
   ├─ Application Performance Monitoring (APM)
   ├─ Error tracking (Sentry)
   └─ Log aggregation (ELK stack)
```

---

### BACKEND (Node.js / Spring Boot)

**Question 4: "Design une API REST pour un e-commerce. Quels endpoints?"**

Réponse:
```typescript
// API Design:
POST   /api/v1/users              // Create user
GET    /api/v1/users              // List (paginated)
GET    /api/v1/users/:id          // Get one
PUT    /api/v1/users/:id          // Update
DELETE /api/v1/users/:id          // Delete

GET    /api/v1/products           // List products
GET    /api/v1/products/:id       // Get product
GET    /api/v1/products/search    // Search

POST   /api/v1/orders             // Create order
GET    /api/v1/orders/:id         // Get order
PUT    /api/v1/orders/:id/status  // Update status

POST   /api/v1/orders/:id/payment // Process payment

// Error responses:
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [{"field": "email", "message": "Already exists"}]
  }
}

// Success response:
{
  "data": {...},
  "meta": {"timestamp": "...", "version": "v1"}
}
```

Points clés:
- Resource-oriented design
- Consistent naming
- Proper HTTP status codes
- Error handling structure
- Pagination for lists

**Question 5: "How would you handle authentication/authorization?"**

Réponse:
```typescript
// Authentication (WHO are you)
// Using JWT + refresh tokens

POST /api/v1/auth/login
{
  "email": "user@example.com",
  "password": "password123"
}

Response:
{
  "accessToken": "eyJhbGc...",      // Short-lived (15 min)
  "refreshToken": "eyJhbGc...",    // Long-lived (7 days)
  "expiresIn": 900
}

// Store in:
// - accessToken in memory (not localStorage for security)
// - refreshToken in HttpOnly cookie

// Authorization (WHAT can you do)
// Using role-based access control (RBAC)

const checkPermission = (role, resource, action) => {
  const permissions = {
    admin: ['read', 'write', 'delete'],
    user: ['read', 'write'],
    guest: ['read']
  };
  return permissions[role]?.includes(action);
};

// Middleware in backend
auth.middleware = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  if (!token) return res.status(401).json({error: 'Unauthorized'});
  
  try {
    const decoded = jwt.verify(token, SECRET);
    req.user = decoded;
    next();
  } catch (e) {
    res.status(401).json({error: 'Invalid token'});
  }
};
```

---

### MOBILE (React Native ou Native)

**Question 6: "Why would you choose React Native for a mobile project?"**

Réponse:
```
REACT NATIVE ADVANTAGES:
✓ Code sharing: 70-80% code shared iOS/Android
✓ Faster development: JavaScript, hot reload
✓ Single team: Deploy to both platforms
✓ Large ecosystem: npm packages

DISADVANTAGES:
✗ Performance: Slightly slower than native
✗ Complex UI: Animations, complex layouts
✗ Platform features: Some native APIs not available
✗ Maintainability: Bridge overhead

WHEN TO USE:
✓ MVP, cost-conscious projects
✓ Content-heavy apps
✓ Need fast time-to-market
✗ High-performance games
✗ Real-time video apps

POUR CETTE OFFRE:
Mentionner: "React Native for MVP, native for complex UI/features"
```

**Question 7: "How to handle offline-first in mobile app?"**

Réponse:
```typescript
// Offline-first strategy

// 1. Local storage
AsyncStorage (React Native)
localStorage (Web)
SQLite (Native)

// 2. Sync when online
const useSyncService = () => {
  useEffect(() => {
    const subscription = NetInfo.addEventListener(state => {
      if (state.isConnected) {
        syncPendingChanges();
      }
    });
    return () => subscription();
  }, []);
};

// 3. Queue offline requests
const queuedRequests = await AsyncStorage.getItem('queue');
if (queuedRequests) {
  JSON.parse(queuedRequests).forEach(req => {
    fetch(req.url, req.options);
  });
}

// 4. Conflict resolution
// Timestamp-based: Latest wins
// Vector clocks: Complex but accurate
```

---

### ARCHITECTURE & DEVOPS

**Question 8: "How would you architect a scalable system?"**

Réponse:
```
SCALABLE ARCHITECTURE:

1. HORIZONTAL SCALING
   Load Balancer
        |
    ┌───┴───┐
   API1   API2   API3  (multiple instances)
        |
   Shared Database
        |
   Cache (Redis)

2. DATABASE OPTIMIZATION
   ├─ Replication (read replicas)
   ├─ Sharding (partition data)
   ├─ Connection pooling
   ├─ Query optimization
   └─ Caching (Redis)

3. ASYNCHRONOUS PROCESSING
   ├─ Message queues (Kafka, RabbitMQ)
   ├─ Job workers
   ├─ Background tasks
   └─ Event streaming

4. MONITORING & OBSERVABILITY
   ├─ Metrics (Prometheus)
   ├─ Logs (ELK stack)
   ├─ Traces (Jaeger)
   └─ Alerting (PagerDuty)
```

**Question 9: "Docker and Kubernetes - when to use? How to containerize app?"**

Réponse:
```dockerfile
# Dockerfile example
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000
CMD ["node", "server.js"]

# Multi-stage build (optimize size)
FROM node:18 AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm ci --only=production
CMD ["node", "dist/server.js"]
```

Kubernetes:
```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-server
  template:
    metadata:
      labels:
        app: api-server
    spec:
      containers:
      - name: api-server
        image: my-api:1.0
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
```

---

## 3. QUESTIONS À PRÉPARER & POSER

### Questions que vous devriez POSER:

```
SUR LE PROJECT:
1. "Quel est le stack technique actuellement utilisé?"
2. "Quelle est la taille du projet? (codebase, team)"
3. "Quels sont les principaux défis techniques actuels?"
4. "Comment est organisée l'architecture?"

SUR L'ÉQUIPE:
5. "Comment fonctionne le process de code review?"
6. "Quel est le format des standups/réunions?"
7. "Vous utilisez Agile/Scrum?"

SUR LA CROISSANCE:
8. "Quelles sont les perspectives de carrière?"
9. "Y a-t-il de la formation continue?"
10. "Comment se passe l'onboarding pour un nouveau dev?"
```

---

## 4. JOUR D'ENTRETIEN - CHECKLIST

### AVANT:
```
☐ Revoir ce document (2-3 heures)
☐ Préparer 2-3 projets personnels à expliquer
☐ Tester internet/audio/vidéo
☐ Préparer 5 questions à poser
☐ Relire l'offre (absorber tous les mots-clés)
☐ Dormir assez!
```

### PENDANT:
```
☐ Arriver 10 minutes en avance
☐ Poser clairement vos questions
☐ Écouter ATTENTIVEMENT
☐ Prendre des notes
☐ Parler avec enthousiasme des projets
☐ PAS bluffer - dire "Je ne sais pas" si c'est le cas
☐ Demander des détails si réponse vague
```

### APRÈS:
```
☐ Envoyer email de remerciement (24h)
☐ Mentionner points spécifiques discutés
☐ Réitérer intérêt
☐ Attend feedback...
```

---

## 5. RED FLAGS & GREEN FLAGS

### RED FLAGS (Si intervieweur dit ça):

```
🚩 "On n'a pas vraiment de tests"
   → Code quality problem
   
🚩 "La documentation est outdated"
   → Maintenance problem
   
🚩 "Les déploiements sont manuels et chaos"
   → DevOps immature
   
🚩 "On change de framework tous les 6 mois"
   → Poor decision-making
```

### GREEN FLAGS:

```
✅ "On utilise CI/CD, code reviews obligatoires"
✅ "Documentation avec code"
✅ "Tests automatisés, coverage > 70%"
✅ "Sprints 2 semaines, retrospectives"
✅ "Monitoring et alerting en prod"
```

---

## 6. EXEMPLE: SE PRÉSENTER EN 2 MINUTES

```
"Bonjour! Je m'appelle Jean, et je suis ingénieur software avec 
2 ans d'expérience full stack.

J'ai principalement travaillé avec:
- Frontend: React avec TypeScript, responsive design
- Backend: Node.js et APIs RESTful
- Mobile: React Native pour iOS/Android
- DevOps: Docker, CI/CD pipelines, AWS basics

Dernier projet: J'ai construit une app e-commerce complète.
Frontend React avec 80+ Lighthouse score, 
Backend Node/Express avec MongoDB, 
Mobile app React Native avec 50K+ downloads.

J'ai une vraie passion pour l'architecture scalable
et le code de qualité. Je suis rigoureux sur les tests,
la documentation, et les bonnes pratiques.

Je suis ravi de discuter votre projet et voir comment
je peux y contribuer!"

→ 2 min, technical mais accessible
→ Mention projets concrets
→ Show passion & values (quality, scalability)
```

---

## 7. TALKING POINTS À INTÉGRER

```
✓ "J'ai de l'expérience avec les patterns d'architecture
   (MVC, microservices, CQRS)"

✓ "Je suis habituée à participer aux code reviews
   et à discuter design decisions"

✓ "La qualité du code est essentielle - tests, documentation,
   clean code principles"

✓ "J'aime collaborer avec design et product teams
   pour comprendre le contexte business"

✓ "Performance et scalabilité sont toujours en tête -
---

# JAVA DEEP DIVE - JVM, CONCURRENCY, MEMORY, OOP

## 1. JVM FUNDAMENTALS

### How JVM Works (Complete Flow)

```
┌─────────────────────────────────────────────┐
│ SOURCE CODE (.java)                         │
│ public class Hello {                        │
│   public static void main(String[] args) { │
│     System.out.println("Hello");            │
│   }                                         │
│ }                                           │
└────────────┬────────────────────────────────┘
             │
             ▼ (javac compiler)
             
┌─────────────────────────────────────────────┐
│ BYTECODE (.class)                           │
│ CAFEBABE (magic number)                     │
│ 00 01 00 02 (version info)                  │
│ Constant pool (strings, method refs, etc)   │
│ Methods in bytecode format                  │
└────────────┬────────────────────────────────┘
             │
             ▼ (java command/JVM startup)
             
┌──────────────────────────────────────────────────┐
│ JVM (Java Virtual Machine)                       │
│                                                  │
│ ┌─ Class Loader Subsystem                       │
│ │  ├─ Bootstrap ClassLoader                     │
│ │  │   (loads java.lang, java.util, etc)        │
│ │  ├─ Extension ClassLoader                     │
│ │  │   (loads from JAVA_HOME/lib/ext)           │
│ │  └─ Application ClassLoader                   │
│ │      (loads from classpath)                   │
│ │                                              │
│ ├─ Memory Areas                                │
│ │  ├─ Heap (shared, garbage collected)         │
│ │  ├─ Stack (per-thread)                       │
│ │  ├─ Method Area (class structures)           │
│ │  ├─ Program Counter (per-thread)             │
│ │  └─ Native Method Stack                      │
│ │                                              │
│ ├─ Execution Engine                           │
│ │  ├─ JIT Compiler (Just-In-Time)              │
│ │  ├─ Interpreter                              │
│ │  └─ Garbage Collector                        │
│ │                                              │
│ └─ Native Interface (JNI)                      │
└────────────┬─────────────────────────────────┘
             │
             ▼ Native code execution
             
┌──────────────────────────┐
│ OPERATING SYSTEM         │
│ ├─ Process               │
│ ├─ Threads               │
│ └─ Memory management     │
└──────────────────────────┘
```

### JVM Memory Model (Detailed)

```
HEAP (shared across threads, garbage collected):
┌──────────────────────────────────────┐
│ Young Generation (Eden + Survivors)  │ ~33% of heap
│  ├─ Eden: 80% (new objects)         │
│  ├─ Survivor 0: 10%                 │
│  └─ Survivor 1: 10%                 │
├──────────────────────────────────────┤
│ Old Generation                       │ ~66% of heap
│  (Long-lived objects)                │
├──────────────────────────────────────┤
│ Metaspace (Java 8+)                  │
│  (Class metadata, not GC'd like Java 7)
└──────────────────────────────────────┘

STACK (per-thread, not garbage collected):
┌─────────────────────┐
│ main() frame        │
│ ├─ args: String[]   │
│ ├─ temp: int        │
│ └─ local: User      │ ← reference to heap
├─────────────────────┤
│ processUser() frame │
│ ├─ user: User       │ ← reference to heap
│ └─ result: boolean  │
└─────────────────────┘

Object Lifecycle:
1. Created: new X() allocates on heap
2. Referenced: stack holds reference
3. Used: methods execute
4. Unreferenced: becomes eligible for GC
5. Collected: GC removes if needed
```

### SOLID Principles (OOP)

```java
// S: SINGLE RESPONSIBILITY PRINCIPLE
@Service
public class UserService {
    private EmailService emailService;  // Delegated
    private PasswordEncryptor encryptor;  // Delegated
    
    public void createUser(String email, String password) {
        encryptor.encrypt(password);
        emailService.sendWelcome(email);
        // Single responsibility: user creation
    }
}

// O: OPEN-CLOSED PRINCIPLE
public interface PaymentMethod {
    void pay(double amount);
}

@Component("credit")
public class CreditCardPayment implements PaymentMethod {
    public void pay(double amount) { }  // New type, no modification needed
}

// L: LISKOV SUBSTITUTION PRINCIPLE
// Subtype must be substitutable for parent

// I: INTERFACE SEGREGATION PRINCIPLE
public interface Worker { void work(); }
public interface LivingBeing { void eat(); void sleep(); }
// Fat interface split

// D: DEPENDENCY INVERSION PRINCIPLE
public class Service {  
    private Repository repo;  // Dependency on interface
    
    public Service(Repository repo) {  // Injected, not created
        this.repo = repo;
    }
}
```

---

# ARCHITECTURAL PATTERNS & DESIGN THEORY

## 1. DOMAIN-DRIVEN DESIGN (DDD)

**Core Concept**
Domain-Driven Design separates software into domains (business contexts) and models each independently. The key idea: **Architecture follows business, not technology**.

**Architecture Layers**

```
DDD LAYERED ARCHITECTURE:

┌──────────────────────────────────────────────────┐
│ Presentation Layer                               │
│ ├─ REST APIs (@RestController)                   │
│ ├─ GraphQL endpoints                            │
│ └─ User interfaces                              │
└──────────────┬───────────────────────────────────┘
               │
┌──────────────▼───────────────────────────────────┐
│ Application Layer (Orchestration)                │
│ ├─ Commands (CreateOrderCommand)                 │
│ ├─ Queries (GetUserQuery)                        │
│ ├─ Services (OrderApplicationService)            │
│ └─ DTOs (Data transfer objects)                  │
└──────────────┬───────────────────────────────────┘
               │
┌──────────────▼───────────────────────────────────┐
│ Domain Layer (Business Logic) ← CORE             │
│ ├─ Aggregates (Order, User, Payment)             │
│ ├─ Entities (OrderLineItem)                      │
│ ├─ Value Objects (Money, Address)                │
│ ├─ Domain Services (OrderCalculation)            │
│ ├─ Repositories (abstraction)                    │
│ └─ Domain Events (OrderPlaced, PaymentMade)      │
└──────────────┬───────────────────────────────────┘
               │
┌──────────────▼───────────────────────────────────┐
│ Infrastructure Layer                             │
│ ├─ Repository Implementations                    │
│ ├─ Database access (@Repository)                 │
│ ├─ External service connectors                   │
│ ├─ Kafka publishers/subscribers                  │
│ └─ Cache, Email, Payment gateway                 │
└──────────────────────────────────────────────────┘
```

**Key Concepts**

**Aggregates**: Group of entities that form a consistency boundary
- Example: Order aggregate contains Order + OrderLineItem entities
- Invariant: "Order total must equal sum of line items"
- Access: Always through root entity (Order)
- Database transaction includes entire aggregate

**Value Objects**: Immutable objects with no identity
- Example: Money(currency="EUR", amount=150.00)
- Example: Address(street, city, zipcode)
- Equality: Based on content, not reference

**Domain Events**: Something happened that matters to business
- OrderCreated → triggers payment processing
- PaymentProcessed → triggers shipment creation
- Published to event bus (Kafka)

**Bounded Contexts**: Separate domains with their own models
```
┌─────────────────────────────────────┐
│ Ordering Bounded Context            │
│ ├─ Order entity                     │
│ ├─ Inventory reserved               │
│ └─ OrderCreated event               │
└──────────────┬──────────────────────┘
               │ (publishes OrderCreated)
               ▼
┌──────────────────────────────────────────┐
│ Payment Bounded Context                  │
│ ├─ Payment entity                        │
│ ├─ Subscribes to OrderCreated            │
│ └─ Publishes PaymentProcessed            │
└──────────────┬───────────────────────────┘
               │ (publishes PaymentProcessed)
               ▼
┌──────────────────────────────────────────┐
│ Shipping Bounded Context                 │
│ ├─ Shipment entity                       │
│ ├─ Subscribes to PaymentProcessed        │
│ └─ Publishes ShipmentDispatched           │
└──────────────────────────────────────────┘
```

**Why DDD Matters**: Code mirrors business language. When business says "an order must have customer + items", code reflects exactly that. Communication between architects and business improves dramatically.

---

## 2. CQRS WITH ARCHITECTURE

**Command Query Responsibility Segregation**: Separate write and read models

```
TRADITIONAL APPROACH:
                    ┌────────────────────┐
                    │ Single Database    │
                    │ (normalized)       │
                    └─────┬────────────┬─┘
                          │            │
        Write Path        │            │ Read Path
        (updates)         │            │ (queries)
                          │            │
        ❌ Problem: Normalized schema optimized for writes (fewer updates per write)
                   but pessimal for reads (complex JOINs per query)

CQRS APPROACH:

WRITE SIDE:                                READ SIDE:
┌──────────────────┐                  ┌──────────────────┐
│ Command Handler  │                  │ Read Model       │
│ (Create Order)   │                  │ (Materialized)   │
└────────┬─────────┘                  └────────┬─────────┘
         │                                     ▲
         ▼                                     │
    ┌─────────────────┐              ┌────────┴──────┐
    │Write Database   │              │Cache/Redis    │
    │(Normalized)     │              │or read-only DB│
    │Orders table     │              │OrderViews     │
    │Payments table   │              │CustomerViews  │
    └────────┬────────┘              └───────────────┘
             │                               ▲
             ▼                               │
         ┌─────────────────────┐            │
         │ Event Stream (Kafka)│────────────┘
         │ Events published:   │
         │ ├─ OrderCreated     │
         │ ├─ PaymentProcessed │
         │ └─ ShipmentDispatched
         └─────────────────────┘

WRITE FLOW:
1. Create order → Validate → Save to write DB
2. Publish OrderCreated event
3. Return to client immediately

READ FLOW:
1. Event subscriber receives OrderCreated
2. Enriches event: fetch customer name, address, totals
3. Writes denormalized OrderView to read model
4. Query returns: `SELECT * FROM order_views` (single table scan, FAST!)

BENEFITS:
✓ Optimized writes: Normalized schema, fewer updates
✓ Optimized reads: Denormalized view, no JOINs
✓ Independent scaling: Write DB for throughput, read replicas for concurrency
✓ Temporal queries: "Show me order state at 3pm yesterday"

TRADE-OFFS:
✗ Eventual consistency: Read model lags write DB by seconds/minutes
✗ Complexity: Need event processing logic
✗ Dual writes: Must keep both models synchronized
```

---

## 3. EVENT SOURCING WITH ARCHITECTURE

**Store only events, derive state from events**

```
TRADITIONAL DB APPROACH:
Table: orders
┌──────────┬──────────┬────────┬─────────┐
│order_id  │customer  │amount  │status   │
├──────────┼──────────┼────────┼─────────┤
│order-123 │user-456  │250.00  │SHIPPED  │
└──────────┴──────────┴────────┴─────────┘

Problem: How did order-123 get to SHIPPED status?
- When was it created?
- When was payment processed?
- When was it picked/packed/shipped?
- What if there was a failed payment retry?
→ NO HISTORY (just current state)

EVENT SOURCING APPROACH:
Table: order_events (append-only log)
┌───────┬──────────┬──────────────────┬──────────────────┐
│offset │timestamp │event_type        │event_data        │
├───────┼──────────┼──────────────────┼──────────────────┤
│0      │10:00 AM  │OrderCreated      │{orderId, items}  │
│1      │10:05 AM  │PaymentProcessed  │{amount: 250.00}  │
│2      │10:10 AM  │OrderPicked       │{warehouse: WH1}  │
│3      │10:15 AM  │OrderPacked       │{}                │
│4      │10:20 AM  │ShipmentDispatched│{trackingNumber}  │
│5      │10:25 AM  │DeliveryStarted   │{courier: FedEx}  │
└───────┴──────────┴──────────────────┴──────────────────┘

CURRENT STATE (Derived):
Start with empty Order
├─ Apply event 0 → PENDING (created)
├─ Apply event 1 → PAID (payment confirmed)
├─ Apply event 2 → PICKING (warehouse picked)
├─ Apply event 3 → PACKED (ready to ship)
├─ Apply event 4 → SHIPPED (in transit)
└─ Apply event 5 → IN_DELIVERY

TIME TRAVEL (Audit):
"Show me order state at 10:15 AM"
→ Replay events 0, 1, 2, 3
→ Order was PACKED

ARCHITECTURE:

┌──────────────────────────────────────────────────┐
│ Command (CreateOrder, ProcessPayment, etc)       │
└──────────────┬───────────────────────────────────┘
               │
               ▼
         ┌──────────────┐
         │Load aggregate│ (Replay all events for order-123)
         │from events   │
         └──────┬───────┘
                │
                ▼
     ┌─────────────────────────┐
     │ Apply command logic      │ (Validate: order can be shipped?)
     └────────┬────────────────┘
              │
              ▼
     ┌─────────────────────────┐
     │ Generate new event      │ (ShipmentDispatched)
     └────────┬────────────────┘
              │
              ▼
    ┌────────────────────────────┐
    │ Append to event store       │ (Kafka topic: order-events)
    └────────┬───────────────────┘
             │
             ▼
    ┌────────────────────────────┐
    │ Publish to subscribers      │
    │ ├─ Analytics service       │
    │ ├─ Notification service    │
    │ └─ Audit service           │
    └────────────────────────────┘

BENEFITS:
✓ Complete audit trail (cannot delete history)
✓ Temporal queries (state at any point in time)
✓ Replay ability (rebuild state from events)
✓ Debugging (understand exact state transitions)
✓ Decoupling (services react to events)

CHALLENGES:
✗ Storage (all events kept forever)
✗ Complexity (event replay logic)
✗ Schema evolution (events must be immutable)
✗ Performance (rebuild state requires replay)
```

---

## 4. REDIS ARCHITECTURE & USE CASES

**In-Memory Data Structure Store**

```
REDIS DEPLOYMENT:

┌─────────────────────────────────────────────────┐
│ Redis Cluster (HA)                              │
├─────────┬─────────┬─────────┬──────────┤
│ Master  │ Master  │ Master  │ Master   │
│ Shard 1 │ Shard 2 │ Shard 3 │ Shard 4  │
└────┬────┴────┬────┴────┬────┴─────┬───┘
     │         │         │          │
  ┌─▼──┐   ┌──▼─┐   ┌───▼──┐   ┌──▼──┐
  │Slave│  │Slave  │  │Slave │  │Slave │
  │1.1  │  │2.1    │  │3.1   │  │4.1   │
  └─────┘  └───────┘  └──────┘  └──────┘

PARTITIONING (Sharding):
Key "user:456" → hash(key) % 4 shards
           hash value = 2 → Shard 3
           
REPLICATION:
Master Shard 1: Accepts writes
    ↓ (replicates immediately)
Slave 1.1: Backup copy (failover candidate)

If Master Shard 1 crashes:
→ Slave 1.1 promoted to master
→ Seamless failover
```

**Redis Data Structures & Use Cases**

```
1. STRING (Simple key-value)
   USE: User session tokens, simple counters
   cache.set("session:abc123", "user-456", ttl=3600)
   
2. HASH (Object with fields)
   USE: User profiles, product details
   cache.hset("user:456", {name: "Alice", age: 30, email: "..."})
   
3. LIST (Ordered sequence)
   USE: Message queues, activity feeds
   cache.lpush("events:today", event1)
   cache.lrange("events:today", 0, 100)  # Get latest 100
   
4. SET (Unique, unordered)
   USE: Tags, followers, unique visitors
   cache.sadd("tags:spring", "java", "framework", "microservices")
   cache.scard("tags:spring")  # Count members
   
5. SORTED SET (Ordered by score)
   USE: Leaderboards, time-series, priority queues
   cache.zadd("leaderboard", {alice: 1000, bob: 950, charlie: 900})
   cache.zrange("leaderboard", 0, -1, withscores=true)  # Ranking
   
6. BITMAP (Memory-efficient boolean flags)
   USE: Daily active users, online status
   cache.setbit("users:online:2026-04-05", userId, 1)  # User online
   cache.bitcount("users:online:2026-04-05")  # Count active today
```

**Common Pattern: Cache-Aside**

```
READ REQUEST:
1. Check Redis
   ├─ Hit: Return immediately (fast!)
   └─ Miss: Continue

2. Query database
   (slow, every miss goes here)

3. Cache result in Redis
   (ttl = 5 minutes)

4. Return to client

WRITE REQUEST:
1. Update database
2. Invalidate Redis key (or use TTL)
3. Return to client
```

---

## 5. CDN ARCHITECTURE & THEORY

**Content Delivery Network: Geographic Distribution for Speed**

```
CDN ARCHITECTURE:

┌─────────────────────────────────────────────────────┐
│ Origin Server (Single geographic location)           │
│ www.example.com/images/logo.png                     │
│ (Actual content stored here)                        │
└──────────────┬──────────────────────────────────────┘
               │ (Upload content to CDN)
               │
          CDN Provider
               │
    ┌──────────┼──────────┬──────────┐
    │          │          │          │
┌───▼────┐ ┌──▼───┐ ┌────▼──┐ ┌────▼─────┐
│Frankfurt│ │Tokyo  │ │Sydney │ │Los Angeles│
│ POP 1   │ │POP 2  │ │POP 3  │ │POP 4      │
└────┬────┘ └──┬───┘ └───┬───┘ └────┬──────┘
     │(Europe) │(Asia)   │(AU)      │(USA)
     │         │         │          │
     
USER REQUESTS:

Client in Berlin:
  Request: GET /images/logo.png
           ↓
  DNS resolves to Frankfurt POP (nearest)
           ↓
  Frankfurt cache hit: Serve immediately (10ms latency)

Client in Sydney:
  Request: GET /images/logo.png
           ↓
  DNS resolves to Sydney POP (nearest)
           ↓
  Sydney cache hit: Serve immediately
  (without CDN: 300ms+ for Berlin origin)

CLIENT IN BERLIN:
Without CDN: Berlin → Origin(Frankfurt) → 50ms + DB query
With CDN: Berlin → Frankfurt POP → 5ms cached response
```

**CDN Cache Invalidation**

```
TTL-BASED (Simple):
Set Cache-Control: max-age=3600
→ Cached for 1 hour
→ After 1 hour, POP fetches fresh from origin

PURGE-BASED (Control):
When content updates:
1. Admin clicks "Purge" button
2. CDN removes from all POPs immediately
3. Next request fetches fresh from origin
4. Propagates to all POPs again

Example: Update logo.png
Old cache state: All POPs have stale logo
After purge: All POPs empty
Next request: Any user downloads new logo
After 1 min: All POPs have fresh logo
```

---

## 6. DESIGN PATTERNS IN DISTRIBUTED SYSTEMS

### Pattern: Singleton in Spring

**Single Instance Guaranteed**

```
SPRING SINGLETON (Default Bean Scope):

@Component
public class DatabaseConnection {
    private static DatabaseConnection instance;
    
    // Spring creates ONE instance during startup
    // Shared across entire application
}

USAGE SCENARIOS:

1. Database connections (expensive to create, stateless)
   └─ @Component DatabasePool (one pool shared)

2. Cache managers
   └─ @Component RedisTemplate (one connection to Redis)

3. Configuration services
   └─ @Component ConfigService (read-only config)

BENEFITS:
✓ Memory efficient (one instance, shared)
✓ Thread-safe (Spring manages synchronization)
✓ Easy to inject

ANTI-PATTERN: Singleton with mutable state

❌ WRONG:
@Component
public class RequestCounter {
    private int count = 0;  // Mutable!
    
    public void increment() {
        count++;  // Race condition!
        // Thread 1 reads: 1000
        // Thread 2 reads: 1000
        // Thread 1 writes: 1001
        // Thread 2 writes: 1001
        // Expected: 1002, Actual: 1001
    }
}

✓ RIGHT:
@Component
public class RequestCounter {
    private AtomicInteger count = new AtomicInteger(0);
    
    public void increment() {
        count.incrementAndGet();  // Thread-safe!
    }
}

SPRING SINGLETON vs JAVA SINGLETON:

JAVA SINGLETON (Manual):
public class DatabasePool {
    private static DatabasePool instance = new DatabasePool();
    
    private DatabasePool() { }  // Prevent new()
    
    public static DatabasePool getInstance() {
        return instance;
    }
}
→ Manual management, dependency injection difficult

SPRING SINGLETON:
@Component
public class DatabasePool {
    // Spring manages instantiation + injection
}
→ Automatic management, dependency injection easy
→ Better for testability (can mock)
```

### Pattern: Proxy Pattern (Intercepting Method Calls)

**Intercept method calls to add behavior (logging, transactions, caching)**

```
PROXY CONCEPT:

Without Proxy:
Client → Service.transfer(from, to, amount)

With Proxy:
Client → ProxyService ─┬─ Log: "Calling transfer"
                       ├─ Check authorization
                       ├─ Start transaction
                       ├─ Call real service
                       ├─ Commit/rollback transaction
                       └─ Log: "Transfer completed"
                       
Benefit: Add cross-cutting concerns (logging, security, transactions)
         WITHOUT modifying service code

PROXY TYPES IN SPRING:

1. JDK DYNAMIC PROXY
   ├─ Uses reflection
   ├─ Works ONLY with interfaces
   ├─ Fast creation, slower invocation
   ├─ Used when: Bean implements interface

2. CGLIB PROXY
   ├─ Bytecode generation
   ├─ Works with concrete classes (no interface needed)
   ├─ Slower creation, fast invocation
   ├─ Used when: Bean doesn't implement interface
```

**JDK Dynamic Proxy in Depth**

```
USE CASE: @Transactional annotation

WITHOUT PROXY:
UserService.createUser(userData)
└─ Directly calls method
└─ NO transaction management
└─ If exception: Data partially saved

WITH JDK PROXY:
UserService userService = ...

client.createUser()
  ↓
ProxyUserService (JDK generated)
  ├─ Spring interceptor activated
  ├─ Begin transaction
  ├─ Call real UserService.createUser()
  │  ├─ SQL: INSERT user
  │  ├─ SQL: INSERT preferences
  │  └─ Returns
  ├─ Commit or rollback
  └─ Return result

REQUIREMENT: UserService MUST implement interface

public interface UserServiceInterface {
    void createUser(UserData data);
}

public class UserService implements UserServiceInterface {
    @Transactional
    public void createUser(UserData data) {
        // business logic
    }
}

↓ Spring proxy

Proxy implements same interface:
public class ProxyUserService implements UserServiceInterface {
    private UserService realService;
    
    public void createUser(UserData data) {
        // 1. Begin transaction
        // 2. realService.createUser(data)
        // 3. Commit
    }
}

MECHANISM:
Spring wraps: ProxyUserService delegates to UserService
Client calls: userServiceProxy.createUser()
             ↓
             ProxyUserService.createUser() [proxy method]
             ├─ Transaction setup
             ├─ userService.createUser() [real method]
             └─ Transaction commit

LIMITATION:
❌ Cannot proxy interface methods only
✗ Direct field injection bypasses proxy
✗ Method calls within same class bypass proxy

Example of bypass:
public class UserService implements UserServiceInterface {
    @Transactional
    public void createUser() { }
    
    public void register() {
        this.createUser();  // ❌ Calls real method, NOT proxy!
                            // Transaction not applied!
    }
}
```

**CGLIB Proxy in Depth**

```
USE CASE: When class doesn't implement interface

WITHOUT PROXY (JDK fails):
public class PaymentProcessor {  // No interface!
    @Transactional
    public void processPayment() { }
}

Spring can't use JDK proxy (no interface)
→ Fall back to CGLIB

WITH CGLIB:
CGLIB generates bytecode:
public class PaymentProcessor$EnhancedBySpringCGLIB extends PaymentProcessor {
    private PaymentProcessor realObject = new PaymentProcessor();
    
    public void processPayment() {
        // 1. Method interceptor
        // 2. realObject.processPayment()
        // 3. Commit/rollback
    }
}

MECHANISM:
Subclass the real class, override all public methods
Each method: Setup interceptors → Call super → Return

BENEFITS:
✓ Works without interface
✓ No interface contract required

LIMITATIONS:
✗ Cannot proxy final classes (bytecode generation fails)
✗ Cannot proxy final methods
✗ Constructor called (object initialization overhead)
✗ Slower proxy creation

PERFORMANCE COMPARISON:

JDK Dynamic Proxy:
- Creation: 1-2 microseconds (fast)
- Invocation: 500 nanoseconds (fast)

CGLIB Proxy:
- Creation: 10-20 microseconds (slower, bytecode gen)
- Invocation: 100 nanoseconds (faster, direct call)

→ JDK better for short-lived proxies
→ CGLIB better for many invocations
```

**Configuration to Choose Proxy Type**

```
Spring Framework:

@Configuration
public class ProxyConfig {
    // Force CGLIB (even for interfaces)
    @Bean
    public static BeanNameAutoProxyCreator proxyCreator() {
        BeanNameAutoProxyCreator creator = new BeanNameAutoProxyCreator();
        creator.setBeanNames("*Service");
        creator.setProxyTargetClass(true);  // ← CGLIB
        return creator;
    }
}

OR application.properties:
spring.aop.proxy-target-class=true  # ← Force CGLIB

DEFAULT: Use JDK if interface exists, else CGLIB
```

---

# PART 2A: FOUNDATIONAL CONCEPTS FOR DISTRIBUTED SYSTEMS

## SOLID Principles - Deep Theory

SOLID is an acronym for 5 design principles that make code maintainable, scalable, and flexible:

### **S - Single Responsibility Principle (SRP)**

**Theory**: A class should have only ONE reason to change. Each class should have a single, well-defined responsibility.

```
WRONG (Multiple Responsibilities):
┌─────────────────────────────────┐
│ UserService                     │
├─ Create user                   │
├─ Send email                    │
├─ Log to file                   │
├─ Validate payment              │
├─ Calculate discounts           │
└─ Generate reports              │
└─ Why to change: 6 reasons!

CORRECT (Single Responsibility):
┌──────────────────┐
│ UserService      │ ← Create users only
└──────────────────┘
        ↓
┌──────────────────┐
│ EmailService     │ ← Send emails
└──────────────────┘
        ↓
┌──────────────────┐
│ LogService       │ ← Logging
└──────────────────┘
        ↓
┌──────────────────┐
│ PaymentService   │ ← Payments
└──────────────────┘

Why this matters: If email API changes, only EmailService updates (not UserService)
```

### **O - Open/Closed Principle**

**Theory**: Classes should be OPEN for extension, CLOSED for modification. Add new behavior without changing existing code.

```
WRONG (Violates OCP):
public class PaymentProcessor {
    public void processPayment(String type, double amount) {
        if (type.equals("CREDIT_CARD")) {
            // credit card logic
        } else if (type.equals("PAYPAL")) {
            // paypal logic
        } else if (type.equals("BITCOIN")) {
            // bitcoin logic
        }
    }
}

Problem: Adding new payment type requires modifying PaymentProcessor

CORRECT (Follows OCP):
public interface PaymentGateway {
    void pay(double amount);
}

public class CreditCardGateway implements PaymentGateway {
    public void pay(double amount) { }
}

public class PayPalGateway implements PaymentGateway {
    public void pay(double amount) { }
}

// CLOSED for modification (no changes to existing code)
// OPEN for extension (add new PaymentGateway subclass)

public class PaymentProcessor {
    private PaymentGateway gateway;  // Abstract, not concrete
    
    public PaymentProcessor(PaymentGateway gateway) {
        this.gateway = gateway;
    }
    
    public void process(double amount) {
        gateway.pay(amount);  // Works for ANY gateway
    }
}

// New gateway? Just implement interface, no changes to PaymentProcessor!
```

### **L - Liskov Substitution Principle**

**Theory**: Subclasses must be substitutable for parent class. A subtype can't break the contract of the parent type.

```
WRONG (Violates LSP):
public class Bird {
    public void fly() { }
}

public class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("Penguins can't fly!");
    }
}

// Problem: Penguin can't fly, violates Bird contract

CORRECT (Follows LSP):
public interface Bird { }

public interface FlyingBird extends Bird {
    void fly();
}

public interface SwimmingBird extends Bird {
    void swim();
}

public class Eagle implements FlyingBird {
    public void fly() { }  // Satisfies contract
}

public class Penguin implements SwimmingBird {
    public void swim() { }  // Satisfies contract (no fly!)
}

// Now: Penguin doesn't violate FlyingBird contract (doesn't implement it)
```

### **I - Interface Segregation Principle**

**Theory**: Clients shouldn't depend on interfaces they don't use. Split fat interfaces into smaller, specific ones.

```
WRONG (Fat Interface):
public interface Employee {
    void work();
    void manage();
    void payTaxes();
    void retireAtAge(int age);
}

public class Developer implements Employee {
    public void work() { code(); }
    public void manage() { }  // Not applicable!
    public void payTaxes() { }  // Not applicable!
    public void retireAtAge(int age) { }  // Not applicable!
}

Problem: Developer forced to implement methods it doesn't need

CORRECT (Segregated Interfaces):
public interface Worker {
    void work();
}

public interface Manager {
    void manage();
}

public interface TaxPayer {
    void payTaxes();
}

public interface Retiree {
    void retireAtAge(int age);
}

public class Developer implements Worker {
    public void work() { code(); }
}

public class ManagerRole implements Worker, Manager, TaxPayer {
    public void work() { }
    public void manage() { }
    public void payTaxes() { }
}

// Each class implements ONLY what it needs
```

### **D - Dependency Inversion Principle**

**Theory**: High-level modules shouldn't depend on low-level modules. Both should depend on abstractions.

```
WRONG (Direct Dependency):
public class OrderService {
    private PostgreSQLDatabase db = new PostgreSQLDatabase();  // Hard dependency!
    
    public void saveOrder(Order order) {
        db.insert(order);
    }
}

Problems:
├─ Can't test (no mock database)
├─ Can't switch to MySQL (tight coupling)
└─ Hard to changes class

CORRECT (Abstraction Dependency):
public interface OrderRepository {
    void save(Order order);
}

public class PostgreSQLOrderRepository implements OrderRepository {
    public void save(Order order) { }
}

public class OrderService {
    private OrderRepository repo;  // Depends on abstraction!
    
    public OrderService(OrderRepository repo) {
        this.repo = repo;
    }
    
    public void saveOrder(Order order) {
        repo.save(order);
    }
}

Benefits:
├─ Test with MockRepository (decoupled)
├─ Switch to MongoDB repository (no changes)
└─ New database? Just implement OrderRepository
```

---

## ACID Properties - Transactions

ACID defines reliable database transactions:

```
┌──────────────────────────────────────────────────────────┐
│ TRANSACTION: Money transfer $100 from Alice to Bob        │
│                                                           │
│ BEGIN                                                    │
│ ├─ Step 1: Alice balance -= 100                         │
│ ├─ Step 2: Bob balance += 100                           │
│ END                                                      │
└──────────────────────────────────────────────────────────┘
```

### **A - Atomicity ("All or Nothing")**

All operations succeed, or all are rolled back. No partial updates.

```
❌ WITHOUT ATOMICITY (Bad):
Alice: 1000 - 100 = 900 ✓
System crashes
Bob: 1000 +  0 = 1000 ✗ (never gets money!)

LOST: $100

✓ WITH ATOMICITY (Good):
BEGIN TRANSACTION
├─ Alice: 1000 - 100 = 900
├─ Bob: 1000 + 100 = 1100
└─ COMMIT (if both succeed)

OR

BEGIN TRANSACTION
├─ Alice: 1000 - 100 = 900
├─ Bob: ERROR (invalid account)
├─ ROLLBACK (entire transaction)
└─ Alice: 1000 (reverted!)

Both change together or neither changes
```

### **C - Consistency**

Database moves from one valid state to another. Business rules enforced.

```
INVARIANT: Alice balance >= 0

❌ WITHOUT CONSISTENCY:
Alice has $50
Try: Transfer $100
Result: Alice: -50 (violates rule!)

✓ WITH CONSISTENCY:
Alice has $50
Try: Transfer $100
Result: REJECTED (Alice balance would be negative)
Alice: 50 (unchanged)
```

### **I - Isolation**

Concurrent transactions don't interfere with each other. Each transaction sees consistent view.

```
Transaction 1: Transfer $100         Transaction 2: Check balance
│                                    │
├─ Read Alice balance: $1000         ├─ Read Alice balance: ???
├─ Update to $900                    │
├─ ??? (COMMITTED yet?)              ├─ SEES: $1000 or $900?
│
└─ COMMIT (final)

WITHOUT ISOLATION (Dirty Read problem):
T2 might see $900 (T1 not committed yet) ← BAD!
If T1 rolls back, T2 saw temporary state

WITH ISOLATION:
T2 sees $1000 (T1 not visible yet) until T1 commits
Then T2 sees $900 (T1 committed)
Consistent view throughout

ISOLATION LEVELS:
READ UNCOMMITTED: Lowest security, highest parallelism
READ COMMITTED: Standard (see committed data)
REPEATABLE READ: Stronger (don't see inserts during transaction)
SERIALIZABLE: Highest security (behave as sequential)
```

### **D - Durability**

Once committed, data persists even if system crashes.

```
❌ WITHOUT DURABILITY:
Transaction committed
└─ "Money transferred!" (told user)
Database in memory
└─ System crash
└─ Data lost (never written to disk)

✓ WITH DURABILITY:
Transaction committed
├─ Data written to disk (WAL - Write Ahead Log)
├─ "Money transferred!" (told user)
└─ System crash
└─ Data persists (recovered from disk on restart)
```

---

## Microservices Architecture

**What is Microservices?**

A style of developing applications as suite of independently deployable, small services. Each service runs in its own process and communicates via network.

```
MONOLITHIC ARCHITECTURE:
┌─────────────────────────────────────────────┐
│ Order Management System (Single Application)│
├─ UserModule (handles users)                │
├─ ProductModule (catalogs)                  │
├─ OrderModule (orders)                      │
├─ PaymentModule (payments)                  │
└─ ShipmentModule (shipments)                │
└─ Database (shared)

Problems:
├─ One part fails, entire system down
├─ Deploy small fix → restart everything
├─ Different modules compete for resources
└─ Hard to scale (must scale entire monolith)

MICROSERVICES ARCHITECTURE:
┌─────────────┐  ┌──────────────┐  ┌──────────────┐
│UserService  │  │ProductService│  │OrderService  │
├─ Port 8001  │  ├─ Port 8002   │  ├─ Port 8003   │
├─ DB: users  │  ├─ DB: products│  ├─ DB: orders  │
└─────────────┘  └──────────────┘  └──────────────┘
      ↓                 ↓                  ↓
    HTTP+JSON through API Gateway

Benefits:
├─ UserService down: Other services still up
├─ Deploy UserService independently
├─ Scale ProductService separately  
├─ Use different tech per service (Java, Python, etc.)
└─ Teams work independently

Challenges:
├─ Network latency (services far apart)
├─ Data consistency (multiple DBs)
├─ Operational complexity (many containers)
└─ Testing (multiple services interact)
```

**Microservices vs Monolith Decision Matrix**

```
USE MONOLITH when:
├─ Team < 10 people
├─ Single domain, simple business logic
├─ Performance critical (low latency)
└─ Don't need independent scaling

USE MICROSERVICES when:
├─ Team > 20 people (Conway's Law)
├─ Multiple domains (payments, shipping, inventory)
├─ Services scale independently (some get 10x traffic)
├─ Rapid deployment needed (release weekly)
└─ Different tech stacks per service
```

---

## Saga Pattern - Distributed Transactions

**Theory**: Managing transactions across multiple services without ACID guarantees. Orchestrate sequence of local transactions.

```
SAGA PATTERN EXAMPLE: Order → Payment → Shipment

Traditional ACID (Single DB):
BEGIN TRANSACTION
├─ INSERT order
├─ UPDATE payment
├─ INSERT shipment
└─ COMMIT (all-or-nothing)

SAGA (Multiple Services):
OrderService: Create order
    ↓ (OrderCreated event)
PaymentService: Process payment
    ↓ (PaymentProcessed event)
ShippingService: Create shipment
    ↓ (ShipmentCreated event)
Success!

If PaymentService fails:
    ↓ (PaymentFailed event)
OrderService: COMPENSATE (cancel order)
    ↓ (OrderCancelled)
Back to initial state

TWO TYPES OF SAGAS:

1. CHOREOGRAPHY (Event-driven):
   OrderService publishes OrderCreated
       ↓ PaymentService listens → publishes PaymentProcessed
           ↓ ShippingService listens → publishes ShipmentCreated
   
   Pros: Simple, decoupled
   Cons: Hard to track flow, implicit ordering

2. ORCHESTRATION (Centralized):
   OrderSaga orchestrator directs flow
   ├─ Tell OrderService: Create order
   ├─ Wait for OrderCreated event
   ├─ Tell PaymentService: Process payment
   ├─ Wait for PaymentProcessed event
   ├─ Tell ShippingService: Create shipment
   └─ Wait for ShipmentCreated event
   
   Pros: Clear flow, orchestrator controls logic
   Cons: Orchestrator is single point of failure

COMPENSATION (Rollback):
If payment fails:
├─ ShippingService: UNDO shipment creation
├─ OrderService: UNDO order creation
└─ Back to start

Requirements for compensation:
├─ Every forward step must have undo step
├─ Idempotent (calling twice = same result)
└─ Asynchronous (via events)
```

---

## Transactions - Types & Trade-offs

```
LOCAL TRANSACTION:
Single database, ACID guaranteed
┌─────────────────────────────────┐
│ Database                        │
├─ User table                    │
├─ Order table (shared DB)       │
└─ Payment table                 │
└─ Single TRANSACTION for all

Pros: ACID guaranteed, simple
Cons: Can't scale (single server gets bottleneck)

DISTRIBUTED TRANSACTION (2PC):
Multiple databases, ACID via coordination

Prepare Phase:
├─ Ask DB1: "Can you commit?"
├─ Ask DB2: "Can you commit?"
└─ Both say YES

Commit Phase:
├─ Tell DB1: COMMIT
├─ Tell DB2: COMMIT
└─ Done

Problems:
├─ Slow (3 round trips)
├─ Coordinator crash → uncertainty
├─ Blocks resources (pessimistic)
└─ Used rarely in modern systems

EVENTUAL CONSISTENCY:
Multiple services, data eventually consistent

Example: Order placed
├─ OrderService writes: order_status = PENDING
├─ PaymentService writes: payment_status = PENDING
├─ No immediate consistency
├─ Event flow updates both
└─ After seconds: Both consistent

Trade-off:
├─ Pro: Scale infinitely, no blocking
├─ Pro: Service independent
├─ Con: Stale data possible (seconds)
├─ Con: Complex to debug
└─ Con: Compensations needed
```

---

## REST vs RESTful: Complete Comparison

**REST (Representational State Transfer)**

REST is an **architectural style** with 6 constraints:

```
CONSTRAINT 1: CLIENT-SERVER
┌─────────┐  Request   ┌─────────┐
│ Client  │ --------→  │ Server  │
│(Browser)│  Response  │(API)    │
└─────────┘ ←--------- └─────────┘

Separation of concerns:
├─ Client: UI, user interaction
└─ Server: Data, business logic

CONSTRAINT 2: STATELESSNESS
Server doesn't store client context
Each request contains all info needed

❌ WRONG (Stateful):
Request 1: POST /login → Sessions[123] = {user: alice}
Request 2: GET /profile → Reads Sessions[123]
Problem: If session server crashes, lost state

✓ RIGHT (Stateless):
Request 1: POST /login → Return JWT token
Request 2: GET /profile?token=jwt... → Verify token
Problem solved: Server doesn't maintain session

CONSTRAINT 3: CACHEABILITY
Responses marked as cacheable or non-cacheable

HTTP:
├─ Cache-Control: max-age=3600 (cache 1 hour)
├─ Cache-Control: no-cache (don't cache)
└─ Cache-Control: public (share across users)

CONSTRAINT 4: UNIFORM INTERFACE
Standardized communication

Requirement 1: Resource identification (URIs)
├─ /users/123
├─ /orders/456
└─ /products/789

Requirement 2: Manipulation through representations
├─ GET /users/123 → Returns user JSON
├─ PUT /users/123 → Updates user
└─ DELETE /users/123 → Deletes user

Requirement 3: Self-descriptive messages
├─ Response includes data + metadata
├─ HTTP headers describe content

Requirement 4: HATEOAS (Hypermedia As Engine Of Application State)
├─ Response includes links to related resources
└─ Client navigates via links (not hardcoded URLs)

Example (HATEOAS):
GET /orders/123
Response:
{
  "id": 123,
  "customer": "Alice",
  "total": 250.00,
  "_links": {
    "self": { "href": "/orders/123" },
    "customer": { "href": "/customers/456" },
    "items": { "href": "/orders/123/items" },
    "cancel": { "href": "/orders/123/cancel", "method": "POST" }
  }
}

Client navigates by following _links instead of hardcoding URLs

CONSTRAINT 5: LAYERED SYSTEM
Client can't tell if talking to end server or intermediary

┌─────────┐
│ Client  │
└────┬────┘
     │ (doesn't know about layers below)
     ▼
┌──────────────┐
│ API Gateway  │ (might be intermediary)
└────┬─────────┘
     │
     ▼
┌──────────────┐
│ Load Balancer│
└────┬─────────┘
     │
     ▼
┌────────────────┐
│ Real Server    │
└────────────────┘

CONSTRAINT 6: CODE ON DEMAND (Optional)
Server can send executable code (JavaScript)

RESTFUL = Adheres to ALL 6 constraints
REST = Architectural style (not all constraints)
```

**RESTful API Examples**

```
✓ RESTful Endpoints:

GET /users                      # List all users
GET /users/123                  # Get specific user
POST /users                     # Create user
PUT /users/123                  # Update user
DELETE /users/123               # Delete user
PATCH /users/123                # Partial update

GET /users/123/orders           # User's orders
POST /users/123/orders          # Create order for user

❌ NON-RESTful Endpoints (common mistakes):

GET /getUser?id=123             # Method in URL
GET /getAllUsers
GET /createUser
GET /updateUser
GET /deleteUser
GET /user_list

POST /users/action?type=delete  # Mixing HTTP verb + action param

GET /api/orders/12345/invoice/pdf/download/submit
# Too nested, should be: GET /invoices/12345.pdf
```

**HTTP Status Codes (RESTful)**

```
2xx SUCCESS:
├─ 200 OK: Request succeeded
├─ 201 CREATED: Resource created
├─ 202 ACCEPTED: Async processing started
├─ 204 NO CONTENT: Success, no response body

4xx CLIENT ERROR:
├─ 400 BAD REQUEST: Invalid input
├─ 401 UNAUTHORIZED: No auth provided
├─ 403 FORBIDDEN: Auth valid but no permission
├─ 404 NOT FOUND: Resource doesn't exist
├─ 409 CONFLICT: Request conflicts (duplicate, constraint)
└─ 422 UNPROCESSABLE ENTITY: Validation failed

5xx SERVER ERROR:
├─ 500 INTERNAL SERVER ERROR: Server crash
├─ 503 SERVICE UNAVAILABLE: Down for maintenance
└─ 504 GATEWAY TIMEOUT: Backend unreachable
```

---

## Spring Components & Architecture

**Spring Framework Layers**

```
┌─────────────────────────────────────────────────┐
│ Presentation Layer                              │
│ (Web Controllers, REST endpoints)               │
│ @RestController, @GetMapping                    │
└──────────────┬────────────────────────────────────┘
               │
┌──────────────▼────────────────────────────────────┐
│ Spring Web (Servlet/WebFlux)                      │
│ Handles HTTP requests, mapping, serialization     │
│ DispatcherServlet, RequestMapping                 │
└──────────────┬────────────────────────────────────┘
               │
┌──────────────▼────────────────────────────────────┐
│ Application Service Layer                         │
│ Business logic orchestration, transactions        │
│ @Service, @Transactional                          │
└──────────────┬────────────────────────────────────┘
               │
┌──────────────▼─────────────────────────────────────┐
│ Spring Core (IoC Container) ← HEART OF SPRING     │
│ ├─ Bean instantiation & management                │
│ ├─ Dependency injection (constructor, setter)     │
│ ├─ Lifecycle management                           │
│ ├─ AOP (Aspects, Proxies)                         │
│ └─ Event publishing                               │
└──────────────┬─────────────────────────────────────┘
               │
┌──────────────▼─────────────────────────────────────┐
│ Spring Data Access                                │
│ ├─ Persistence abstraction                        │
│ ├─ Transaction management                         │
│ ├─ JPA/Hibernate integration                      │
│ └─ Database connection pooling                    │
└──────────────┬─────────────────────────────────────┘
               │
┌──────────────▼─────────────────────────────────────┐
│ Infrastructure Layer                              │
│ ├─ Database (PostgreSQL, MySQL)                   │
│ ├─ Cache (Redis)                                  │
│ ├─ Message queue (Kafka)                          │
│ └─ External services (API calls)                  │
└──────────────────────────────────────────────────────┘
```

**Spring Core Components**

```java
1. BEANS: Java objects managed by Spring
   @Component
   public class UserService { }
   
   Spring creates instances, manages lifecycle, injects dependencies

2. APPLICATION CONTEXT: Registry of all beans
   ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
   
   ctx.getBean(UserService.class);  // Retrieve bean

3. DEPENDENCY INJECTOR: Resolves dependencies and injects
   public class OrderService {
       private UserService users;  // Dependency
       
       @Autowired  // ← Tell Spring to inject
       public OrderService(UserService users) {
           this.users = users;
       }
   }

4. BEAN FACTORY: Creates beans on demand
   Similar to ApplicationContext but lazy
   Minimal features, fewer resources

5. ASPECT-ORIENTED PROGRAMMING (AOP): Interceptor pattern
   @Transactional
   public void transfer() { }
   
   Spring wraps in proxy: Setup transaction → call method → commit
   No code change needed, behavior added!
```

---

## Dependency Injection: Complete Theory & Practice

**Problems Without DI**

```java
// ❌ TIGHTLY COUPLED (Without DI)
public class OrderService {
    private UserRepository users = new UserRepository();
    
    public void placeOrder(String userId) {
        users.findById(userId);
    }
}

Problems:
├─ CreateUserRepository() in every OrderService instance = duplicate
├─ Hard to test (can't mock UserRepository)
├─ Hard to switch implementations (if interface changes)
└─ New dependency in UserRepository breaks OrderService
```

**In Spring: Constructor Injection**

```java
// ✓ LOOSELY COUPLED (With Constructor DI)
public class OrderService {
    private final UserRepository users;  // Immutable
    
    public OrderService(UserRepository users) {
        this.users = users;  // Injected by Spring
    }
}

Benefits:
├─ Clear dependencies (visible in constructor)
├─ Testable (pass mock): new OrderService(mock)
├─ Immutable (final field)
├─ Fail-fast (compile error if dependency missing)

// Spring configuration
@Configuration
public class AppConfig {
    @Bean
    public UserRepository userRepository() {
        return new UserRepositoryImpl();
    }
    
    @Bean
    public OrderService orderService(UserRepository users) {
        return new OrderService(users);  // Spring injects
    }
}
```

**Setter & Field Injection (When to use)**

```java
// Setter Injection (optional dependency)
public class EmailService {
    private SMTPConfig config;
    
    @Autowired(required = false)
    public void setConfig(SMTPConfig config) {
        this.config = config;  // Works if config exists
    }
}

// Field Injection (avoid for testing)
@Service
public class NotificationService {
    @Autowired
    private EmailSender sender;  // Can't easily test
}
```

---

## Spring Bean Lifecycle: Complete Flow

**8-Phase Bean Creation**

```
1. Instantiation: Constructor called, object created
2. Populate: Set property values
3. Aware callbacks: setBeanName(), setApplicationContext()
4-5. @PostConstruct / afterPropertiesSet(): Custom init
6-7. Proxy creation (@Transactional wraps with proxy)
8. Ready: Bean available for injection

SHUTDOWN:
└─ Call @PreDestroy, destroy() methods for cleanup
```

**Example: Full Lifecycle**

```java
@Component
public class DatabaseConnection implements InitializingBean, DisposableBean {
    @PostConstruct
    public void init() {
        System.out.println("Init: Opening DB connection");
    }
    
    @Override
    public void afterPropertiesSet() {
        System.out.println("After properties set");
    }
    
    @PreDestroy
    public void cleanup() {
        System.out.println("Cleanup: Closing connection");
    }
    
    @Override
    public void destroy() {
        System.out.println("Destroy");
    }
}
```

---

## Spring Annotations: Key Differences

**Component Stereotypes**

```java
@Component      // Generic bean
@Service        // Business logic service
@Repository     // Data access (+ exception translation)
@Controller     // MVC controller (returns HTML)
@RestController // REST endpoint (returns JSON)

@Autowired      // By type (Spring-specific)
@Resource       // By name then type (Jakarta EE standard)
@Inject         // By type (Jakarta EE standard)

@Qualifier      // Select specific bean
@Primary        // Default bean when multiple match

@PostConstruct    // Init method
@PreDestroy       // Cleanup method
@RequestMapping   // Map HTTP routes
@GetMapping, @PostMapping, @PutMapping, @DeleteMapping
```

---

# SPRING FRAMEWORK DEEP DIVE

## 1. SPRING FUNDAMENTALS - IoC & Dependency Injection

### IoC Container Basics

```
SPRING CONTAINER LIFECYCLE:

1. Bean Definition Scanning
   └─ @ComponentScan finds @Component, @Service, @Repository
   
2. Bean Instantiation
   └─ Constructor called, object created
   
3. Property Injection (@Autowired)
   └─ Dependencies resolved and injected
   
4. @PostConstruct
   └─ Init method called (setup, caching, etc)
   
5. Bean Ready
   └─ Available for use
   
6. @PreDestroy (on shutdown)
   └─ Cleanup method called
   
7. Bean Destroyed
   └─ Removed from container
```

### Three Injection Methods

```java
// 1. CONSTRUCTOR (RECOMMENDED)
@Service
public class OrderService {
    private final UserRepository repo;  // Immutable
    
    public OrderService(UserRepository repo) {
        this.repo = repo;
    }
}

// 2. SETTER INJECTION
@Service
public class ReportService {
    private UserRepository repo;
    
    @Autowired
    public void setRepo(UserRepository repo) {
        this.repo = repo;
    }
}

// 3. FIELD INJECTION (NOT RECOMMENDED)
@Service
public class PaymentService {
    @Autowired  // Hard to test, hidden dependencies
    private Repository repo;
}

// COMPARISON: Constructor > Setter > Field
```

### Bean Scopes

```java
// SINGLETON (Default) - One instance
@Component
public class SingletonBean { }

// PROTOTYPE - New instance each time
@Component
@Scope("prototype")
public class PrototypeBean { }

// REQUEST - One per HTTP request
@Component  
@Scope("request")
public class RequestBean { }

// SESSION - One per user session
@Component
@Scope("session")
public class SessionBean { }

// PROBLEM: Prototype into Singleton
// SOLUTION: ObjectFactory
@Service
public class Service {
    @Autowired
    ObjectFactory<PrototypeBean> factory;
    
    public void doWork() {
        PrototypeBean bean = factory.getObject();  // New instance
    }
}
```

---

## 2. SPRING ANNOTATIONS & STARTUP

### Key Annotations

```java
// @Component Hierarchy
@Component          // Generic bean
@Service            // Business logic
@Repository         // Data access
@Controller         // MVC view
@RestController     // REST JSON

// Injection
@Autowired          // By type
@Qualifier          // Select specific bean
@Primary            // Default when multiple

// Lifecycle
@PostConstruct      // Init method
@PreDestroy         // Cleanup method

// Configuration
@Configuration      // Explicit bean config
@Bean               // Define bean method
@EnableAutoConfiguration  // Auto-config
@ConditionalOnProperty    // Conditional
```

### Most Asked Questions

```java
// Q: Difference between @Autowired and @Resource?
@Autowired  // By type, Spring-specific
@Resource   // By name first, then type, Jakarta EE

// Q: Singleton vs Prototype Scope?
@Component  // Singleton: single instance, shared
@Component @Scope("prototype")  // New each time

// Q: How @Transactional works?
@Transactional  // Spring creates proxy, manages transaction
// Opens transaction → method runs → commits/rollbacks

// Q: Circular dependency?
// A → B, B → A
// Solution: Constructor injection (fails fast) or ObjectFactory

// Q: Spring vs Spring Boot?
// Spring: Manual config, WAR deployment
// Boot: Auto-config, JAR deployment, embedded server

// Q: What is ApplicationContext?
ApplicationContext context = 
    new AnnotationConfigApplicationContext(AppConfig.class);
UserService service = context.getBean(UserService.class);
// Central registry of all beans

// Q: @Configuration vs @ComponentScan vs @EnableAutoConfiguration?
@Configuration  // Explicit bean definition
@ComponentScan  // Auto-detect @Component
@EnableAutoConfiguration  // Boot magic
// @SpringBootApplication = all three

// Q: Proxy pattern in Spring?
@Transactional  // JDK Dynamic (interface) or CGLIB (class) proxy
// Intercepts method calls to manage transactions, caching, logging

// Q: JPA vs Spring Data JPA?
// JPA: Standard ORM
// Spring Data JPA: Wrapper providing auto-generated repositories

// Q: Constructor vs Setter vs Field injection?
// Constructor: BEST (immutable, clear dependencies)
// Setter: OK (optional dependencies)
// Field: AVOID (hard to test, hidden)
```

---

## 3. SPRING SECURITY ESSENTIALS

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder encoder() {
        return new BCryptPasswordEncoder();
    }
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/public/**").permitAll()
                .antMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            .and()
            .formLogin();
    }
}

@RestController
public class UserController {
    @GetMapping("/profile")
    @PreAuthorize("hasRole('USER')")  // Authorize
    public User getProfile() {
        return getCurrentUser();
    }
}
```

---

## 4. SPRING VERSION MIGRATION OVERVIEW

```
SPRING 2.x:  XML config, manual everything
SPRING 3.x:  Annotations introduced (@Component, @Service)
SPRING 4.x:  Java 8 features (lambdas, streams)
SPRING 5.x:  Reactive support (WebFlux, Mono, Flux)

// Migration path:
XML → @Configuration/Annotations → Simplified configs

// Spring Boot versions:
1.x: Auto-config introduced
2.x: Java 8+ required, improved auto-config  
3.x: Latest (Java 17+, Virtual threads)
```

---

# PART 2B: API & COMMUNICATION PROTOCOLS

## GraphQL - Query Language

**What is GraphQL?**

GraphQL is a query language that lets clients specify EXACTLY what data they need. Unlike REST (server decides response shape), GraphQL gives clients control.

```
REST APPROACH:
Client: "I need user info"
Server: GET /api/users/123 → Returns:
{
    id: 123,
    name: "Alice",
    email: "alice@example.com",
    phone: "+1234567890",
    address: { ... },
    posts: [ {...}, {...} ],
    followers: [ {...}, {...} ]
}

Client gets 10 fields but only needs 3!
Downloaded: 5KB wasted bandwidth ← PROBLEM

GRAPHQL APPROACH:
Client: "I need user name and email"
Client sends GraphQL query:
query {
  user(id: 123) {
    name
    email
  }
}

Server returns EXACTLY:
{
    name: "Alice",
    email: "alice@example.com"
}

Downloaded: Only 100 bytes needed ← EFFICIENT
```

**GraphQL vs REST Example**

```
SCENARIO: Blog app needs to display:
- User posts
- Post comments
- Comment author names

REST APPROACH (N+1 Problem):
1. GET /posts/1 → { id, title, authorId: 5 } (1KB)
2. GET /users/5 → { name, email, ... } (2KB)
3. GET /comments/1/100 → [ {id, text, authorId}, ... ] (3KB each = 50 requests)
4. GET /users/X → For each comment author (2KB each = 50 requests)

Total bandwidth: ~108 KB, ~102 HTTP requests, slow!

GRAPHQL APPROACH (One query):
query {
  post(id: 1) {
    title
    author { name }
    comments {
      text
      author { name }
    }
  }
}

Response: 
{
  post: {
    title: "GraphQL rocks",
    author: { name: "Alice" },
    comments: [
      { text: "Great!", author: { name: "Bob" } },
      { text: "Thanks!", author: { name: "Carol" } }
    ]
  }
}

Total: 1 HTTP request, 3KB bandwidth ← EFFICIENT
```

**When to use GraphQL**

```
USE GRAPHQL when:
├─ Multiple client types (web, mobile, IoT) with different needs
├─ Mobile clients need bandwidth-efficient responses
├─ Frontend needs to change without backend changes
├─ Complex data relationships (one query, multiple resources)
└─ Real-time requirements (WebSocket subscriptions)

DON'T USE GraphQL when:
├─ Simple CRUD API (overkill)
├─ File uploads critical (GraphQL not optimized)
├─ Cache layers needed (HTTP caching doesn't work well)
└─ Team unfamiliar with GraphQL
```

---

## gRPC - High-Performance Protocol

**What is gRPC?**

gRPC (Google Remote Procedure Call) is a framework for building high-performance, scalable services. It uses:
- **Protocol Buffers** (binary format, smaller than JSON)
- **HTTP/2** (multiplexing, server push)
- **Efficient serialization** (faster than JSON)

```
ARCHITECTURE:
┌──────────────┐                    ┌──────────────┐
│ gRPC Client  │                    │ gRPC Server  │
│ (Stub)       │ HTTP/2 with Proto  │ (Service)    │
└──────────────┘ ←────────────────→ └──────────────┘
     Call                               Process
   proto3 binary                      proto3 binary

BENEFITS:
├─ 7-10x faster than REST JSON (binary vs text)
├─ 3-10x smaller payloads (efficient encoding)
├─ Bidirectional streaming (client & server push)
├─ Built-in support for multiple languages
└─ gRPC-web for browser clients

DRAWBACKS:
├─ Not human-readable (binary format)
├─ Browser support limited (need gRPC-web)
├─ Less tooling than REST
└─ Harder to debug
```

**gRPC Example: Protocol Buffer Definition**

```protobuf
// user.proto
syntax = "proto3";

package user;

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(ListUsersRequest) returns (stream User);
  rpc StreamUsers(stream UserData) returns (StreamResponse);
}

message GetUserRequest {
  int32 user_id = 1;
}

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
}

message UserData {
  int32 id = 1;
  string name = 2;
}

message StreamResponse {
  int32 count = 1;
  bool success = 2;
}
```

**Generated Java Code Usage**

```java
// Client
Channel channel = ManagedChannelBuilder.forAddress("localhost", 50051).usePlaintext().build();
UserServiceGrpc.UserServiceStub stub = UserServiceGrpc.newStub(channel);

stub.getUser(GetUserRequest.newBuilder().setUserId(123).build(),
  new StreamObserver<User>() {
    public void onNext(User user) {
      System.out.println(user.getName());  // Async!
    }
  });

// Server
public class UserServiceImpl extends UserServiceGrpc.UserServiceImplBase {
  @Override
  public void getUser(GetUserRequest req, StreamObserver<User> responseObserver) {
    User user = userRepo.findById(req.getUserId());
    responseObserver.onNext(user);
    responseObserver.onCompleted();
  }
}
```

---

## REST vs GraphQL vs gRPC: Complete Comparison

```
┌──────────────┬──────────────┬──────────────┬──────────────┐
│ Aspect       │ REST         │ GraphQL      │ gRPC         │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Format       │ JSON (text)  │ JSON (text)  │ Protobuf     │
│              │              │              │ (binary)     │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Performance  │ Standard     │ Good*        │ Excellent    │
│              │              │ (N+1 fixed)  │ 7-10x faster │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Bandwidth    │ High         │ Low          │ Very low     │
│              │ Over-fetch   │ Exact fit    │ 3-10x smaller│
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Caching      │ ✓ HTTP caches│ ✗ Hard       │ ✗ Not optimiz│
│              │ (200, 404)   │ POST requests│ for HTTP     │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Streaming    │ Polling      │ Subscriptions│ Server push  │
│              │              │              │ Bidirectional│
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Learning     │ Easy         │ Medium       │ Steeper      │
│ curve        │              │              │              │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Debugging    │ ✓ Browser,   │ ✓ Browser-   │ ✗ Binary     │
│              │ curl, etc    │ based tools  │ unreadable    │
├──────────────┼──────────────┼──────────────┼──────────────┤
│ Use case     │ Public APIs, │ Internal     │ Microservices│
│              │ Simple CRUD  │ APIs,        │ performance  │
│              │              │ Mobile      │ critical     │
└──────────────┴──────────────┴──────────────┴──────────────┘

DECISION TREE:
┌─ Is this public API? → REST
├─ Mobile clients critical? → GraphQL
├─ Performance ultra-critical? → gRPC
├─ Real-time streaming? → GraphQL (subscriptions) or gRPC
└─ Internal microservices? → gRPC
```

---

## PART 2C: SPRING FRAMEWORK - COMPREHENSIVE

## Spring Starters - Concept & Types

**What is a Spring Starter?**

Spring Starters are pre-configured dependency bundles that simplify Maven/Gradle setup. One starter = multiple dependencies auto-configured.

```
WITHOUT STARTER (Manual):
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.0.0</version>
</dependency>

// This single POM includes automatically:
├─ spring-core
├─ spring-web
├─ spring-boot-autoconfigure
├─ tomcat-embed-core (embedded server)
├─ jackson-databind (JSON)
├─ validation-api
└─ logback (logging)

// Without starter, you'd need 10+ dependencies manually!
```

**Common Spring Starters**

```
spring-boot-starter-web
├─ Spring MVC, REST, Tomcat
└─ Use for: REST APIs, web applications

spring-boot-starter-data-jpa
├─ JPA, Hibernate, Spring Data
└─ Use for: Database ORM, entities

spring-boot-starter-security
├─ Spring Security, authentication, authorization
└─ Use for: Securing endpoints

spring-boot-starter-data-redis
├─ Redis client, connection pooling
└─ Use for: Caching, sessions

spring-boot-starter-kafka
├─ Kafka client, Spring Kafka
└─ Use for: Message streaming

spring-boot-starter-webflux
├─ Reactive Spring, netty server
└─ Use for: High-throughput, non-blocking

spring-boot-starter-test
├─ JUnit 5, Mockito, AssertJ
└─ Use for: Testing

spring-boot-starter-actuator
├─ Metrics, monitoring endpoints (/health, /metrics)
└─ Use for: Production monitoring
```

---

## JPA & Hibernate - Entity Mapping

**What is JPA?**

JPA (Java Persistence API) is a standard for ORM (Object-Relational Mapping). Hibernate is the most popular implementation.

```
CONCEPT:
┌────────────┐              ┌──────────────────┐
│ User.java  │ @Entity      │ users table      │
│ class      │ mapping →    │ in database      │
│ properties │              │ columns          │
└────────────┘              └──────────────────┘

Java Objects  ←→  SQL Tables
  Instance      ←→  Row
  Property      ←→  Column
  Association   ←→  Foreign Key
```

**Basic Entity Example**

```java
@Entity
@Table(name = "users")
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "user_name", nullable = false, length = 100)
    private String name;
    
    @Column(unique = true)
    private String email;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "company_id")
    private Company company;
    
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL)
    private List<Post> posts = new ArrayList<>();
}

// Automatically creates SQL:
// CREATE TABLE users (
//   id BIGINT PRIMARY KEY AUTO_INCREMENT,
//   user_name VARCHAR(100) NOT NULL,
//   email VARCHAR(255) UNIQUE,
//   company_id BIGINT,
//   FOREIGN KEY (company_id) REFERENCES companies(id)
// )
```

**Associations**

```
@OneToOne: User ← One → Profile
│ 
├─ User has ONE Profile
├─ Profile has ONE User
└─ Example: @OneToOne private Profile profile;

@OneToMany: User ← One → Many Posts
│ 
├─ User has MANY Posts
├─ Post has ONE User
└─ Example: @OneToMany private List<Post> posts;

@ManyToOne: Post ← Many → One User
│ 
├─ Post has ONE User
├─ User has MANY Posts (reverse)
└─ Example: @ManyToOne private User user;

@ManyToMany: Student ← Many → Many Courses
│ 
├─ Student has MANY Courses
├─ Course has MANY Students
├─ Junction table (student_courses) needed
└─ Example: @ManyToMany private List<Course> courses;
```

---

## N+1 Problem - Theory & Solutions

**What is N+1 Problem?**

When fetching related entities, if you're not careful, Hibernate executes 1 query for parent + N queries for each child (1+N queries total = N+1).

```
PROBLEM SCENARIO:
┌─────────────────────────────────────┐
│ Get all users and their posts       │
└─────────────────────────────────────┘

WITHOUT optimization:
Query 1: SELECT * FROM users;
         ↓ Returns: 100 users
Query 2: SELECT * FROM posts WHERE user_id = 1;  (1st user's posts)
Query 3: SELECT * FROM posts WHERE user_id = 2;  (2nd user's posts)
... (98 more queries)
Query 101: SELECT * FROM posts WHERE user_id = 100;

TOTAL: 1 + 100 = 101 queries! ← This is the N+1 problem

Problem: Database performs 101 queries instead of 1-2
Result: Slow application (network round trips, database load)
```

**Solutions**

**Solution 1: Eager Loading (@OneToMany + fetch = EAGER)**

```java
@Entity
public class User {
    @OneToMany(fetch = FetchType.EAGER)  // Load posts immediately
    private List<Post> posts;
}

// NOW:
// Query 1: SELECT * FROM users;
// Query 2: SELECT * FROM posts WHERE user_id IN (1,2,3,...,100);
// TOTAL: 2 queries (JOIN fetch)

Pros: Simple annotation
Cons: Always loads posts (wasteful if you don't need them)
      Only works for ONE collection (multiple EAGER = Cartesian product)
```

**Solution 2: JPQL Query with JOIN FETCH**

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    @Query("SELECT u FROM User u JOIN FETCH u.posts WHERE u.active = true")
    List<User> findAllWithPosts();
}

// Query: SELECT users JOIN posts ON users.id = posts.user_id
//        WHERE users.active = true;
// TOTAL: 1 query with JOIN

Pros: Explicit, lazy loads by default, solves N+1
Cons: Verbose query needed
```

**Solution 3: Lazy Loading + EntityGraph**

```java
@Entity
public class User {
    
    @NamedEntityGraph(name = "User.withPosts",
      attributeNodes = @NamedAttributeNode("posts"))
    @OneToMany(fetch = FetchType.LAZY)
    private List<Post> posts;
}

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    @EntityGraph("User.withPosts")
    List<User> findAll();
}

// Hibernate uses @EntityGraph to JOIN FETCH
// TOTAL: 1 query

Pros: Reusable, declarative
Cons: Spring Data JPA specific
```

**Solution 4: DTO Projection**

```java
public interface UserPostDTO {
    Long getId();
    String getName();
    List<PostDTO> getPosts();
}

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    List<UserPostDTO> findAllBy();  // Spring Data projects to DTO
}

// Returns only needed columns
// TOTAL: 1 optimized query

Pros: Small payload, only needed data
Cons: Limited functionality (DTOs can't be modified)
```

---

## Spring Security - Complete Theory & Implementation

**Spring Security Architecture**

```
REQUEST FLOW:
┌──────────────┐
│ HTTP Request │
└──────┬───────┘
       ↓
┌─────────────────────────────┐
│FilterChainProxy             │ (Entrypoint)
│ Delegates to SecurityFilter │
└──────┬──────────────────────┘
       ↓
┌──────────────────────────────┐
│Chain of ServletFilters:      │
│├─ HeaderWriterFilter         │
│├─ CsrfFilter                 │
│├─ LogoutFilter               │
│├─ UsernamePasswordAuthFilter │ (Process login)
│├─ BasicAuthenticationFilter  │
│├─ RequestCacheFilter         │
│├─ SecurityContextHolderFilter│
│└─ AuthorizationFilter        │ (Check permissions)
└──────┬───────────────────────┘
       ↓
┌────────────────────────────────────┐
│ AuthenticationManager              │
│ (Authenticates user: username/pwd) │
└──────┬─────────────────────────────┘
       ↓ (Create Authentication object)
┌────────────────────────────────────┐
│ SecurityContext                    │
│ Stores authenticated user          │
│ Available in: request, response    │
└──────┬─────────────────────────────┘
       ↓
✓ Access Granted or ✗ Access Denied

ACCESSING IN CODE:
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();  // Current user
Collection<? extends GrantedAuthority> roles = auth.getAuthorities();
```

**Configuration Example**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    private final CustomUserDetailsService userDetailsService;
    
    public SecurityConfig(CustomUserDetailsService userDetailsService) {
        this.userDetailsService = userDetailsService;
    }
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf().disable()  // For REST APIs (enable for forms)
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/user/**").hasRole("USER")
                .anyRequest().authenticated()
            )
            .httpBasic()  // Basic Auth for simple cases
            .and()
            .sessionManagement()
                .sessionFixationProtection(SessionFixationProtection.MIGRATE_SESSION)
                .sessionConcurrency()
                    .maxSessions(1)  // Only 1 session per user
                    .expiredUrl("/login?expired");
        
        return http.build();
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();  // Never store plain passwords!
    }
    
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
}
```

---

## JWT - JSON Web Tokens

**What is JWT?**

JWT (JSON Web Token) is a self-contained, signed token for stateless authentication. Server doesn't store sessions.

```
JWT STRUCTURE:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhbGljZSIsInJvbGVzIjpbIlVTRVIiXSwiZXhwIjoxNjc5NTMyODAwfQ.signature

┌────────────────┬────────────────┬────────────────────┐
│ Header.Payload│.Signature      │                    │
└────────────────┴────────────────┴────────────────────┘

HEADER (Base64):
{
  "alg": "HS256",  // Algorithm
  "typ": "JWT"
}

PAYLOAD (Base64):
{
  "sub": "alice",          // Subject (user)
  "roles": ["USER", "ADMIN"],
  "exp": 1679532800,       // Expiration time
  "iat": 1679446400,       // Issued at
  "iss": "myapp"           // Issuer
}

SIGNATURE (HMAC-SHA256):
signature = HMAC-SHA256(header.payload, SECRET_KEY)
// Signed by server; can't be forged without secret
```

**JWT Authentication Flow**

```
STEP 1: Login
Client: POST /login { username: "alice", password: "pass123" }
Server: Validate username/password
        Generate JWT containing user info and roles
        Return: { token: "eyJhbGc...", expiresIn: 3600 }

STEP 2: Subsequent requests
Client: GET /profile
        Header: Authorization: Bearer eyJhbGc...
Server: Extract token from header
        Verify signature (using SECRET_KEY)
        Decode payload → get user info
        No database lookup needed!
        Return: ✓ Profile data

STEP 3: Logout
Client: POST /logout
Server: Client deletes token locally
        (Note: Can't revoke token on server side - it's stateless!)
        Solution: Maintain token blacklist or check against database
```

**JWT Implementation**

```java
@Component
public class JwtTokenProvider {
    
    @Value("$(jwt.secret:mySecretKeyMustBeAtLeast32CharactersLong)")
    private String jwtSecret;
    
    @Value("${jwt.expiration:3600000}")  // 1 hour
    private long jwtExpirationMs;
    
    public String generateToken(String username, List<String> roles) {
        return Jwts.builder()
            .setSubject(username)
            .claim("roles", roles)
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + jwtExpirationMs))
            .signWith(SignatureAlgorithm.HS512, jwtSecret)
            .compact();
    }
    
    public String getUsernameFromToken(String token) {
        return Jwts.parser()
            .setSigningKey(jwtSecret)
            .parseClaimsJws(token)
            .getBody()
            .getSubject();
    }
    
    public boolean validateToken(String token) {
        try {
            Jwts.parser().setSigningKey(jwtSecret).parseClaimsJws(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;  // Invalid or expired
        }
    }
}

@RestController
public class AuthController {
    
    @PostMapping("/login")
    public ResponseEntity<?> login(@RequestBody LoginRequest request) {
        // Verify username/password
        List<String> roles = getUserRoles(request.getUsername());
        String token = jwtTokenProvider.generateToken(request.getUsername(), roles);
        return ResponseEntity.ok(new JwtResponse(token, 3600));
    }
}

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                  FilterChain chain) throws ServletException, IOException {
        String token = getTokenFromRequest(request);
        
        if (token != null && jwtTokenProvider.validateToken(token)) {
            String username = jwtTokenProvider.getUsernameFromToken(token);
            // Create authentication object
            UsernamePasswordAuthenticationToken auth = 
                new UsernamePasswordAuthenticationToken(username, null, extractAuthorities(token));
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        
        chain.doFilter(request, response);
    }
}
```

---

## OAuth2 & Keycloak - Identity Management

**OAuth2 vs Traditional Authentication**

```
TRADITIONAL (Username/Password):
┌────────┐  Username/Password  ┌────────┐
│ Client │ ─────────────────→ │ Server │
│        │ ← Session token ─── │        │
└────────┘                     └────────┘

Problem: 
├─ Client needs raw password
├─ No standards for token format
├─ No easy delegation to other services
└─ Difficult to revoke access

OAuth2 (Delegated Authorization):
┌────────┐ "Allow app X?" ┌──────────────┐
│User    │────────────────→│ OAuth Server │
│        │                 │ (Google,     │
└────────┘                 │ GitHub, etc) │
    ↑                      └──────┬───────┘
    │                             │
    │ Issues auth code            │
    │ ← ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
    │
    │ Login using code
┌────────────────────────────────┐
│ Application                    │
│ (Your app)                     │
└────────────────────────────────┘
    ↓
    │ Exchange code for token (backend)
    ↓
┌──────────────────────────────────┐
│ OAuth Server                     │
│ Validates code, returns token    │
└──────────────────────────────────┘

Benefits:
├─ Never give password to app
├─ Revoke access anytime
├─ Different apps have different permissions
└─ Standard flows for multiple auth types
```

**OAuth2 Grant Types**

```
1. AUTHORIZATION CODE (Most common for web apps):
   User logs in → Authorization code issued → Code exchanged for token
   Use: Web applications, SPAs

2. CLIENT CREDENTIALS (App-to-app):
   App A → App B: "I'm App A with secret XYZ"
   Use: Server-to-server, microservices

3. RESOURCE OWNER PASSWORD (Legacy):
   User → OAuth Server: "username: alice, password: secret"
   Use: Trusted mobile apps, legacy systems
   ⚠️ AVOID: Gives password to app

4. IMPLICIT (Deprecated):
   Token issued directly (no backend)
   ⚠️ AVOID: Token exposed in URL
```

**Keycloak: Open-Source Identity Provider**

```
KEYCLOAK ARCHITECTURE:
┌─────────────────────────────────────────┐
│ Keycloak Server                         │
│ ├─ User Management (add/delete users)  │
│ ├─ Authentication (login, 2FA)         │
│ ├─ Authorization (roles, permissions)  │
│ ├─ Identity Brokering (Google, GitHub) │
│ ├─ Social Login                        │
│ ├─ Token Generation & Validation       │
│ └─ Token Revocation                    │
└─────────────────────────────────────────┘

YOUR APPLICATIONS:
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ Web App      │  │ Mobile App   │  │ API          │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       │                 │                 │
       └─────────────────┴─────────────────┘
                 All authenticate via Keycloak
                 All get JWT tokens
```

**Spring Boot + Keycloak Integration**

```xml
<dependency>
    <groupId>org.keycloak</groupId>
    <artifactId>keycloak-spring-boot-starter</artifactId>
    <version>19.0.1</version>
</dependency>
```

```properties
# application.properties
keycloak.realm=myrealm
keycloak.auth-server-url=http://localhost:8080
keycloak.ssl-required=external
keycloak.resource=my-app
keycloak.public-client=true
keycloak.credentials.secret=ABC123  # Client secret
```

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends KeycloakWebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        super.configure(http);
        http
            .authorizeHttpRequests()
                .requestMatchers("/admin/**").hasRole("admin")
                .requestMatchers("/user/**").hasRole("user")
                .anyRequest().permitAll();
    }
    
    @Bean
    @Override
    public AuthenticationManager authenticationManagerBean() throws Exception {
        return super.authenticationManagerBean();
    }
}

@RestController
@RequestMapping("/api")
public class UserController {
    
    @GetMapping("/profile")
    public User getProfile(@AuthenticationPrincipal KeycloakPrincipal principal) {
        // principal contains current logged-in user from Keycloak
        return userService.getUser(principal.getName());
    }
}
```

---

## Proxy Pattern Types in Spring

**JDK Dynamic Proxy vs CGLIB**

```
SCENARIO: AOP proxy for @Transactional @Service

JDK PROXY (Default if interface available):
┌──────────────────────────────────────────────┐
│ JDK Proxy (Invocation Handler)               │
│ ├─ Method MUST be from interface            │
│ ├─ Can proxy: public interface methods      │
│ ├─ Size: Small bytecode                     │
│ ├─ Performance: Faster reflection           │
│ └─ Creation: Fast                           │
└──────────────────────────────────────────────┘
      ↓ Wraps
┌──────────────────────────────────────────────┐
│ UserService (implements UserServiceInterface)│
│ public void save(User user) { }              │
│                                              │
│ private void helper() { }  ✗ NOT proxied    │
│ public final void final() { }  ✗ NOT proxied│
└──────────────────────────────────────────────┘

CGLIB PROXY (If no interface or force=true):
┌──────────────────────────────────────────────┐
│ CGLIB-Generated Subclass                     │
│ ├─ Created at runtime (bytecode)            │
│ ├─ Can proxy: class methods (non-final)     │
│ ├─ Size: Larger bytecode                    │
│ ├─ Performance: Slightly slower reflection  │
│ └─ Creation: Slower                         │
└──────────────────────────────────────────────┘
      ↓ Extends
┌──────────────────────────────────────────────┐
│ UserService (concrete class)                 │
│ public void save(User user) { }              │
│                                              │
│ private void helper() { }  ✗ NOT proxied    │
│ public final void final() { }  ✗ NOT proxied│
└──────────────────────────────────────────────┘

COMPARISON TABLE:
┌──────────────┬──────────────────┬──────────────────┐
│ Feature      │ JDK              │ CGLIB            │
├──────────────┼──────────────────┼──────────────────┤
│ Requires interface? │ ✓ Yes      │ ✗ No             │
│ Proxy access from? │ Interface  │ Any public method│
│ Support private?   │ ✗ No       │ ✗ No             │
│ Bytecode size      │ Small      │ Large            │
│ Creation speed     │ Fast       │ Slower           │
│ Call speed         │ Fast       │ Slight overhead  │
│ Debugging          │ Complex    │ Simpler (extends)│
└──────────────────┴──────────────┴──────────────────┘

FORCE CGLIB:
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class);
    }
}

application.properties:
spring.aop.proxy-target-class=true

OR in @Configuration:
@Configuration
@EnableAspectJAutoProxy(proxyTargetClass = true)
public class AopConfig { }
```

**Real-World Example: @Transactional Proxy**

```java
// ORIGINAL CODE:
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        orderRepo.save(order);
        paymentService.charge(order.getAmount());
    }
}

// WHAT SPRING CREATES (Conceptually):
public class OrderServiceProxy extends OrderService {
    
    @Override
    public void createOrder(Order order) {
        // 1. Begin transaction
        Transaction tx = entityManager.getTransaction();
        tx.begin();
        
        try {
            // 2. Call original method
            super.createOrder(order);
            
            // 3. Commit transaction
            tx.commit();
        } catch (Exception e) {
            // 4. Rollback on exception
            tx.rollback();
            throw e;
        }
    }
}

// IMPORTANT: private methods NOT proxied!
@Service
public class OrderService {
    
    @Transactional
    public void createOrder(Order order) {
        helper();  // Calls original, NOT proxied!
    }
    
    @Transactional
    private void helper() {
        // This @Transactional is IGNORED!
        // Reason: private methods can't be overridden
    }
}

// FIX: Extract private to separate bean
@Service
public class HelperService {
    @Transactional
    public void helper() {  // Now it's proxied
        // ...
    }
}
```

---

# ⏱️ FAST TRACK: 30-MINUTE INTERVIEW MENU (2-Year Experience Dev)

**You have 30 minutes. What to be ready for?**

```
FIRST 5 MINUTES: Introduction & Context
├─ "Tell me about your role"
├─ Key technologies you used
└─ One significant problem you solved

NEXT 10 MINUTES: Technical Deep Dive (Pick 1 based on interview direction)
├─ Option A: Microservices Architecture
│  └─ "How would you split a monolith?"
│  └─ Answer: Saga pattern, service boundaries, data consistency
│
├─ Option B: Database Selection & Migration
│  └─ "SQL vs NoSQL? When to migrate?"
│  └─ Answer: Trade-offs, migration strategy, zero-downtime
│
├─ Option C: Performance & Scalability
│  └─ "Your service is slow. How to debug?"
│  └─ Answer: Latency analysis, bottleneck identification, caching
│
├─ Option D: Real-world Production Issue
│  └─ "A payment service lost transactions. What went wrong?"
│  └─ Answer: Distributed transactions, Saga compensation, N+1 queries

NEXT 10 MINUTES: System Design (Choose based on time)
├─ Design a small feature (cache layer, async processing)
├─ Discuss trade-offs and scalability
└─ Mention monitoring (Grafana), message queue (RabbitMQ/Kafka)

FINAL 5 MINUTES: Questions for Interviewer
├─ "What's the biggest technical challenge in your team?"
├─ "What does a typical 2-year dev focus on here?"
└─ "How do you approach technical debt?"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━────────

KEY TOPICS TO HAVE ANSWERS READY:

1. ARCHITECTURE QUESTIONS:
   ✓ Monolith vs Microservices: When to split? Cost? Complexity?
   ✓ Service boundaries: How to decide? DDD? Team size?
   ✓ Data consistency: ACID vs Eventual? Saga pattern? 2PC?

2. DATABASE QUESTIONS:
   ✓ SQL vs NoSQL: Transactions? Consistency? Performance?
   ✓ Migration strategy: Zero downtime? Which tool? Testing?
   ✓ High availability: Replication? Backup? RTO/RPO?

3. PERFORMANCE QUESTIONS:
   ✓ "Service is slow": Profiling? Caching? N+1 queries?
   ✓ Latency sources: Network? Database? Serialization?
   ✓ Monitoring: What metrics? Where's the bottleneck?

4. SPRING SPECIFIC:
   ✓ Bean lifecycle: All 8 phases? Scope issues?
   ✓ Transaction handling: Propagation? Isolation?
   ✓ Security: JWT vs OAuth2? When to use each?

5. VERSION CHANGES:
   ✓ Java 8→17→25: New features? Deprecations? Migration pain?
   ✓ Spring Boot 2→3: Breaking changes? Upgrade path?
   ✓ Spring Security: 5→6? What's different?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━────────

PRACTICE ANSWERS (Each ~2 minutes):

Problem: "Monolith is slow. How to migrate to microservices?"
Answer: 
1. Identify domains (strangler fig pattern)
2. Start with 1 service (e.g., payments)
3. Implement Saga for distributed transactions
4. Add API gateway for routing
5. Use async messaging (Kafka/RabbitMQ)
6. Monitor with Grafana + Prometheus
7. Gradual rollout (10% → 50% → 100%)

Problem: "Need to migrate from MySQL to Cassandra. How?"
Answer:
1. Set up Cassandra cluster (3+ nodes for HA)
2. Dual-write: Write to both MySQL and Cassandra
3. Backfill Cassandra with historical data
4. Run consistency checks (reconciliation)
5. Switch reads to Cassandra (with fallback to MySQL)
6. Eventually remove MySQL writes
7. Monitor at each stage (latency, error rate)

Problem: "API response time spiked from 50ms to 500ms. What's wrong?"
Answer:
1. Check metrics: CPU? Memory? GC pauses?
2. Check logs: Errors? Timeouts?
3. Check database: Slow queries? Connection pool exhausted?
4. Check network: High latency? Packet loss?
5. Profiling: JFR (Java Flight Recorder) for hotspots
6. Fix: Add cache? Batch queries? Connection pooling?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━────────
```

---

# PART 3: MESSAGE QUEUES & MESSAGE BROKERS

## RabbitMQ - Message Queue Architecture

**What is RabbitMQ?**

RabbitMQ is a message broker that implements AMQP (Advanced Message Queuing Protocol). It decouples producers and consumers, enabling async communication and better scalability.

```
ARCHITECTURE:
┌──────────────┐                    ┌──────────────┐
│   Producer   │                    │   Consumer   │
│ (Sends msg)  │                    │ (Reads msg)  │
└──────┬───────┘                    └──────▲───────┘
       │                                   │
       └──────────────┬────────────────────┘
                      ↓
         ┌─────────────────────────┐
         │ RabbitMQ Message Broker │
         │ ├─ Exchange (Routing)   │
         │ ├─ Queue (Storage)      │
         │ ├─ Binding (Connection) │
         │ └─ Acknowledgments      │
         └─────────────────────────┘

KEY CONCEPT: Producer sends → Exchange routes → Queue stores → Consumer receives
(Producer never knows consumer exists!)
```

**RabbitMQ Components**

```
1. PRODUCER: Sends messages
   public void sendOrder(Order order) {
       rabbitTemplate.convertAndSend("order.exchange", "order.new", order);
   }

2. EXCHANGE: Routes messages to queues
   ├─ fanout: Send to ALL queues (broadcast)
   ├─ direct: Send to specific queue (by topic)
   ├─ topic: Pattern matching (order.*, payment.*)
   └─ headers: Route by message headers

3. QUEUE: Stores messages (persistent on disk)
   ├─ FIFO order guaranteed
   └─ Consumers pull from here

4. BINDING: Connects exchange → queue with routing key
   exchange.binding(queue, "order.new")
   └─ Only messages with key "order.new" go to this queue

5. CONSUMER: Reads and processes
   @RabbitListener(queues = "order.queue")
   public void processOrder(Order order) { }
```

**RabbitMQ vs Kafka**

```
┌──────────────┬─────────────────┬──────────────────┐
│ Aspect       │ RabbitMQ        │ Kafka            │
├──────────────┼─────────────────┼──────────────────┤
│ Type         │ Message Broker  │ Event Log/Stream │
│ Storage      │ Queue (memory)  │ Partition (disk) │
│ Use Case     │ Task queue      │ Event stream     │
│ Replay       │ ✗ No (deletes)  │ ✓ Yes (log)      │
│ Scale        │ ~100K msg/sec   │ 1M+ msg/sec      │
│ Setup        │ Simple          │ Complex          │
│ Replication  │ ✓ (clusters)    │ ✓ (replication)  │
│ When to use  │ 1-to-1 tasks    │ Multi-consumer   │
│              │ Rapid processing│ Event sourcing   │
└──────────────┴─────────────────┴──────────────────┘

USE RABBITMQ WHEN:
├─ Simple point-to-point messaging
├─ Task queue (jobs need processing once)
├─ Don't need message history
└─ Lower latency preferred

USE KAFKA WHEN:
├─ Event streaming (all subscribers need all events)
├─ Multiple consumers, same data
├─ Need message replay capability
└─ Archival/audit trail important
```

**Spring Integration with RabbitMQ**

```java
// Configuration
@Configuration
public class RabbitConfig {
    
    @Bean
    public Queue orderQueue() {
        return new Queue("order.queue", true);  // durable=true (persist to disk)
    }
    
    @Bean
    public Exchange orderExchange() {
        return new DirectExchange("order.exchange", true, false);
    }
    
    @Bean
    public Binding binding(Queue queue, Exchange exchange) {
        return BindingBuilder.bind(queue)
            .to(exchange)
            .with("order.new");  // Routing key
    }
}

// Producer
@Service
public class OrderService {
    
    private final RabbitTemplate template;
    
    public OrderService(RabbitTemplate template) {
        this.template = template;
    }
    
    public void placeOrder(Order order) {
        template.convertAndSend("order.exchange", "order.new", order);
    }
}

// Consumer
@Component
public class OrderProcessor {
    
    @RabbitListener(queues = "order.queue")
    public void processOrder(Order order) {
        System.out.println("Processing order: " + order.getId());
        // Business logic here
    }
}
```

---

## Elasticsearch - Search & Analytics Engine

**What is Elasticsearch?**

Elasticsearch is a distributed search and analytics engine built on Lucene. It indexes and searches large volumes of data in real-time (< 1 second).

```
ARCHITECTURE:
┌─────────────────────────────────────────────────────┐
│ Indices (Logical databases)                         │
│ ├─ users_index                                      │
│ │  ├─ _doc type (document store)                   │
│ │  ├─ Shard 1: {doc1, doc3, doc5, ...}             │
│ │  └─ Shard 2: {doc2, doc4, doc6, ...}             │
│ │     (Split across multiple servers for scale)    │
│ │     └─ Replica 1: Copy of Shard 1                │
│ │     └─ Replica 2: Copy of Shard 2                │
│ │        (For HA - if Shard 1 down, use Replica)   │
│ │                                                  │
│ └─ products_index                                   │
│    ├─ Shard 1, Shard 2                             │
│    └─ Replicas                                     │
│                                                    │
└─────────────────────────────────────────────────────┘

KEY CONCEPT: Distributed, replicated, indexed storage
```

**When to Use Elasticsearch**

```
✓ USE ELASTICSEARCH FOR:
├─ Full-text search (Google-like search)
├─ Log analysis (ELK stack: Elasticsearch-Logstash-Kibana)
├─ Analytics and aggregations
├─ Time-series data (metrics, monitoring)
│  │ Example: Store 1M events/day, analyze in milliseconds
│  
└─ Autocomplete, suggestions

✗ DON'T USE ELASTICSEARCH FOR:
├─ Primary database (not transactional)
├─ Strong consistency required
├─ Operational data (use PostgreSQL)
└─ Complex joins needed
```

**Example: Log Analysis with Elasticsearch**

```
SCENARIO: 10M logs/day, need to find errors in seconds

WITHOUT ELASTICSEARCH (MySQL):
SELECT * FROM logs WHERE level='ERROR' AND date >= ?
Result: Takes 30 seconds (full table scan) ← TOO SLOW

WITH ELASTICSEARCH:
POST logs/_search
{
  "query": {
    "bool": {
      "must": [
        { "term": { "level": "ERROR" } },
        { "range": { "timestamp": { "gte": "now-1h" } } }
      ]
    }
  }
}
Result: 150ms (indexed) ← FAST!

INDEX STRUCTURE:
└─ logs_index
   ├─ Field: level (analyzed) → [ERROR, WARN, INFO, DEBUG]
   ├─ Field: timestamp (date) → Fast range queries
   ├─ Field: message (text) → Full-text searchable
   │   Example: "Payment failed" → indexed as ["payment", "failed"]
   │   Query "payment" finds it instantly
   └─ Field: trace_id (keyword) → Exact matching
```

**Integration with Spring Boot**

```java
// Elasticsearch configuration
@Configuration
public class ElasticsearchConfig {
    
    @Bean
    public RestHighLevelClient elasticsearchClient() {
        return new RestHighLevelClient(
            RestClient.builder(new HttpHost("localhost", 9200, "http"))
        );
    }
}

// Repository
@Repository
public class LogRepository extends ElasticsearchRepository<LogEntry, String> {
    
    // Automatically generated queries by Spring Data
    @Query("{ \"match\": { \"level\": \"?0\" } }")
    List<LogEntry> findByLevel(String level);
}

// Entity
@Document(indexName = "logs", createIndex = true)
public class LogEntry {
    
    @Id
    private String id;
    
    @Field(type = FieldType.Text)
    private String message;
    
    @Field(type = FieldType.Keyword)
    private String level;  // ERROR, WARN, INFO
    
    @Field(type = FieldType.Date)
    private LocalDateTime timestamp;
}

// Service
@Service
public class LogAnalyzer {
    
    private final LogRepository logRepository;
    
    public List<LogEntry> findErrorsInLastHour() {
        return logRepository.findByLevel("ERROR");
    }
}
```

---

## Grafana - Monitoring & Visualization

**What is Grafana?**

Grafana is a visualization platform that turns metrics into dashboards. It connects to data sources (Prometheus, InfluxDB, Elasticsearch) and shows real-time system health.

```
DATA FLOW:
Application (Spring Boot)
    ↓ Emit metrics
Prometheus (Time-series DB)
    ↓ Store metrics
Grafana (Queries Prometheus)
    ↓ Visualize
Dashboard (Graphs, charts, alerts)
    ↑
Human watches (Understand system health)

EXAMPLE DASHBOARD:
┌────────────────────────────────────────────┐
│ Production Monitoring - April 5, 2026      │
├────────────────────────────────────────────┤
│ ┌──────────────────┐  ┌──────────────────┐ │
│ │ CPU Usage: 45%   │  │ Memory: 62%      │ │
│ │ ▂▃▅▆█▆▅▃▂       │  │ ▃▄▅▆▇█▆▅▄▃     │ │
│ └──────────────────┘  └──────────────────┘ │
│ ┌──────────────────┐  ┌──────────────────┐ │
│ │ API Latency (ms) │  │ Error Rate       │ │
│ │ ▂▄▂▄▂▃▂▄▃▂     │  │ 0.1% ✓           │ │
│ │ Avg: 45ms       │  │ Threshold: 1%    │ │
│ └──────────────────┘  └──────────────────┘ │
│ ┌────────────────────────────────────────┐ │
│ │ Requests/sec: 5000                      │ │
│ │ ▂▃▅▆███▆▅▃▂▃▅▆█▆▅▃▂▃▅▆███▆▅ ↑ Spike! │ │
│ │ Last 10 minutes                         │ │
│ └────────────────────────────────────────┘ │
└────────────────────────────────────────────┘

ALERTS SET UP:
├─ CPU > 80% → Slack notification
├─ Error rate > 1% → Page on-call
├─ Latency > 100ms → Investigate database
└─ Disk space < 10% → Archive logs
```

**Spring Boot + Prometheus + Grafana Setup**

```xml
<!-- pom.xml: Add Micrometer (metrics library) -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```properties
# application.properties
management.endpoints.web.exposure.include=prometheus,health
management.metrics.export.prometheus.enabled=true

# Prometheus will scrape: http://localhost:8080/actuator/prometheus
```

```yaml
# prometheus.yml (Prometheus configuration)
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'spring-boot-app'
    static_configs:
      - targets: ['localhost:8080']
```

```java
// Custom metrics in Spring Boot
@Service
public class OrderService {
    
    private final MeterRegistry meterRegistry;
    
    public OrderService(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
    }
    
    public void placeOrder(Order order) {
        // Count total orders
        meterRegistry.counter("orders.created").increment();
        
        // Record latency
        Timer.Sample sample = Timer.start(meterRegistry);
        
        // Business logic
        orderRepository.save(order);
        
        // Stop timer (records latency)
        sample.stop(Timer.builder("order.processing.time")
            .description("Time to place order")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(meterRegistry));
        
        // Track order value
        meterRegistry.gauge("orders.value", () -> order.getAmount());
    }
}

// Grafana queries these metrics via Prometheus
```

---

# PART 4: MIGRATION STRATEGIES & BEST PRACTICES

## Monolithic to Microservices Migration

**Strategy: Strangler Fig Pattern**

The Strangler Fig pattern gradually replaces the monolith, service by service, until monolith is irrelevant.

```
TIMELINE:

MONTH 1: Split ONE service
Old Monolith                    
├─ Payment module (extract) ──→ NEW: PaymentService
├─ User module                 
└─ Order module                

Both respond to requests (dual running)

┌──────────────────────────────────────┐
│ API Gateway                          │
│ Routes based on path                 │
├─ /payments/users → PaymentService   │
└─ /admin, /orders → Old Monolith    │
└──────────────────────────────────────┘

MONTH 2: Split another service
Old Monolith                    
├─ User module (extract) ──→ NEW: UserService
├─ Order module                

┌──────────────────────────────────────┐
│ API Gateway                          │
├─ /payments → PaymentService         │
├─ /users → UserService               │
└─ /orders → Old Monolith             │
└──────────────────────────────────────┘

MONTH 3: Only order module left
Old Monolith (Minimal)
└─ Order module only

┌──────────────────────────────────────┐
│ API Gateway                          │
├─ /payments → PaymentService         │
├─ /users → UserService               │
└─ /orders → OrderService             │
└──────────────────────────────────────┘

ADVANTAGES:
├─ Low risk (revert easily)
├─ Incremental development
├─ Each service independently deployable
└─ Reduces monolith gradually
```

**Implementation Checklist**

```
BEFORE STARTING:
□ Identify service boundaries (DDD domain analysis)
□ Plan data ownership (each service owns its DB)
□ Setup API Gateway (Kong, AWS API Gateway, Spring Cloud Gateway)
□ Setup monitoring (Prometheus, Grafana, logs to ELK)
□ Plan for inter-service communication (sync REST + async messaging)

DURING EXTRACTION:
□ Step 1: Create new service (start empty)
□ Step 2: Copy relevant business logic
□ Step 3: Set up separate database for new service
□ Step 4: Implement service-to-service calls (with fallback to monolith)
□ Step 5: Add API Gateway routing
□ Step 6: Run canary deployment (10% → 50% → 100%)
□ Step 7: Remove from monolith (only after stable)

TESTING STRATEGY:
├─ Contract testing: Monolith and service agree on API
├─ End-to-end testing: Full flow works
├─ Load testing: New service handles traffic
└─ Chaos engineering: Failure scenarios
```

---

## Database Migration: SQL to SQL / SQL to NoSQL

**Scenario 1: MySQL to PostgreSQL (SQL to SQL)**

```
PROBLEM: MySQL too slow for analytical queries
SOLUTION: Migrate to PostgreSQL (better for complex joins, indexing)

STRATEGY: Dual-write approach (zero downtime)

PHASE 1: Preparation
├─ Set up PostgreSQL cluster (primary + replicas)
├─ Create schema compatible with MySQL
└─ Test data types compatibility

PHASE 2: Dual-write (Both databases)
Application
├─ Writes to MySQL (primary)
│  └─ MySQL replicates to Postgres via Debezium (CDC)
├─ Reads from MySQL (for now)
└─ Both in sync

Write Flow:
User action → Application → Write to MySQL ✓
           → MySQL triggers Debezium
           → Debezium sends to Kafka
           → Kafka consumer writes to Postgres ✓

PHASE 3: Validation
├─ Compare row counts (MySQL vs Postgres)
├─ Spot check: SELECT random data, verify identical
├─ Run heavy analytical queries on Postgres
└─ Confirm performance improvement

PHASE 4: Switchover reads
Application: Reads now from Postgres (faster!)
           Writes still to MySQL

PHASE 5: Remove MySQL
Once stable for 2 weeks:
└─ Stop MySQL writes
└─ Keep Postgres only

ROLLBACK PLAN:
If Postgres fails: Switch reads back to MySQL in seconds
(Because MySQL is still being written to!)

TOOLS:
├─ Debezium: CDC (Change Data Capture)
├─ Kafka: Message transport
└─ Liquibase/Flyway: Schema versioning
```

**Scenario 2: MySQL to Cassandra (SQL to NoSQL)**

```
PROBLEM: Need massive scale (billions of rows)
        MySQL: Single primary bottleneck
        Cassandra: Distributed, write-scalable
SOLUTION: Migrate SELECT queries to Cassandra

STRATEGY: Dual-read approach (safety first)

PHASE 1: Schema transformation
MySQL Schema:
CREATE TABLE orders (
  order_id BIGINT PRIMARY KEY,      ← Unique per order
  user_id BIGINT,
  total DECIMAL,
  created_at TIMESTAMP
)

Cassandra Schema (denormalized):
CREATE TABLE orders (
  partition_key TEXT,       ← user_id_YYYY_MM (time-bucketed)
  created_at TIMESTAMP,     ← Clustering key (sort)
  order_id TIMEUUID,        ← Unique ID
  total DECIMAL
)

KEY DIFFERENCE:
├─ Cassandra queries one partition at a time
├─ Avoid queries like "SELECT * WHERE user_id = 5" (huge partition)
├─ Instead: "SELECT * WHERE partition_key = 'user_5_2026_04'"
├─ Result: Small partitions, fast
└─ Downside: Denormalization (data duplication)

PHASE 2: Data backfill
✓ Read all orders from MySQL
✓ Write to Cassandra (distributed writes)
✓ Verify count matches

PHASE 3: Dual read (Safety)
Application:
├─ Read from MySQL (trusted source)
├─ Read from Cassandra (for testing)
├─ Compare results (log differences)
└─ No user sees Cassandra data yet!

This finds any issues before switchover

PHASE 4: Gradual switchover
Week 1: Read Cassandra for 5% of queries
Week 2: Read Cassandra for 25% of queries
Week 3: Read Cassandra for 50% of queries
Week 4: Read Cassandra for 100% of queries

At each stage: Monitor latency, errors, data correctness

PHASE 5: Remove MySQL
Once confident: Stop reading MySQL
Continue writing to both (for rollback)

EVENTUAL STATE: Cassandra is primary
                MySQL is backup (stopped reading/writing)

CHALLENGES:
├─ Denormalization: Data appears in multiple tables
│  Solution: Carefully plan schema, accept memory/storage cost
├─ No transactions: Cassandra doesn't guarantee ACID
│  Solution: Accept eventual consistency or use compensating writes
├─ Complex queries hard: No JOINs in Cassandra
│  Solution: Denormalize (repeat data), query in application
└─ Operational complexity: Cassandra harder than MySQL
   Solution: Invest in ops training, monitoring

FALLBACK PLAN:
├─ If Cassandra unstable: Switch reads back to MySQL (instant, if kept hot)
├─ If data inconsistency found: Use MySQL as source of truth
└─ Resume backill and retry
```

---

## Fixing Latency in Microservices

**Latency Root Causes Analysis**

```
SYMPTOM: API takes 500ms instead of 50ms suddenly
WHERE'S THE TIME GOING?

REQUEST FLOW:
┌─────────────────────────────────────────────────────┐
│ Client sends request (1ms)                          │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Travel time over network (5ms)                      │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Server receives, routes (2ms)                       │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Spring deserializes JSON → Java object (10ms)       │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Execute controller method (5ms)                     │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Call UserService.getUser() (400ms) ← SPIKE!       │
│ ├─ Acquiring connection from pool (5ms)           │
│ ├─ Query database (380ms) ← SLOW QUERY!           │
│ └─ Getting result (15ms)                          │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Call PaymentService via REST (50ms)                │
│ ├─ Network: RequestService A → Service B (20ms)   │
│ ├─ Service B processing (25ms)                    │
│ └─ Response back (5ms)                            │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Serialize response (5ms)                            │
└─────────────┬───────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────┐
│ Send over network (5ms)                             │
└─────────────────────────────────────────────────────┘

TOTAL: 1+5+2+10+5+400+50+5+5 = 483ms ≈ 500ms ✓

HOTSPOT: Database query = 380ms = 76% of time!
```

**Fixing Strategies**

```
SOLUTION 1: Fix the slow query
Problem SQL:
SELECT * FROM orders o JOIN users u ON o.user_id = u.id
WHERE o.user_id = 5

Without index:
├─ Full table scan orders (1M rows) → 300ms
├─ For each row, lookup user → 80ms total
└─ Total: 380ms

Solution: Add index
CREATE INDEX idx_orders_user_id ON orders(user_id);

Now:
├─ Index lookup (1ms)
├─ Fetch matching rows (10ms)
├─ Join with users (5ms)
└─ Total: 16ms (24x faster!) ← Query now 16ms instead 380ms!

SOLUTION 2: Add caching (if data doesn't change often)
@Cached(cacheNames = "users")
public User getUser(Long id) {
    return userRepository.findById(id);
}

First call: 20ms (read from DB, cache result)
Later calls: 1ms (read from cache) ← No DB call!

SOLUTION 3: Batch queries (N+1 problem)
Problem: Getting 100 users, each requires 1 query
├─ 100 queries × 2ms = 200ms

Solution:
List<User> users = userRepository.findAllByIds(ids);  // 1 query
└─ 1 query × 30ms = 30ms (7x faster!)

SOLUTION 4: Async processing
Instead of waiting for PaymentService:
submitAsync(() -> paymentService.charge(payment))
├─ Response sent immediately (2ms)
├─ Payment charged in background (50ms)
└─ Total: 2ms instead of 50ms!

SOLUTION 5: Connection pooling
Problem: Creating connection = 50ms per query
Solution: HikariCP with pool
├─ Pre-created 10 connections
├─ Reuse = 1ms per query instead of 50ms!

SOLUTION 6: Circuit breaker (if service fails)
@CircuitBreaker(failureThreshold = 5, delay = 30s)
public void callExternalService() {
    // If PaymentService down, return cached response
    // instead of waiting for timeout (which takes 30 seconds!)
    // Now: 2ms fallback response instead of 30s timeout
}
```

**Latency Debugging Checklist**

```
WHEN API SUDDENLY SLOW:

1. CHECK METRICS (Grafana):
   ├─ CPU: Normal (< 80%)?
   ├─ Memory: Normal (< 85%)?
   ├─ GC pauses: Any GC events during spike?
   ├─ Thread pool: Exhausted? (Queue building up?)
   └─ Disk I/O: High? (Slow disks?)

2. CHECK DATABASE:
   ├─ Long-running queries? (Enable slow query log)
   ├─ Lock contention? (Many TRUNCATE or ALTER TABLE?)
   ├─ Connection pool exhausted? (query shows 0 available connections)
   └─ Replication lag? (Read replica behind master?)
   
   MySQL slow query log:
   SHOW VARIABLES LIKE 'long_query_time';
   SELECT * FROM mysql.slow_log;

3. CHECK NETWORK:
   ├─ Latency to other services high? (ping, traceroute)
   ├─ Packet loss? (mtr command)
   ├─ DNS resolution slow? (nslookup)
   └─ Load balancer healthy? (Check health checks)

4. PROFILE THE APPLICATION:
   java -XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints \
        -XX:+FlightRecorder -XX:FlightRecorderOptions=... App.jar
   
   Analyze: jdk.jfr.print recording.jfr
   
   Result shows: Which method takes most CPU time?

5. CHECK APPLICATION LOGS:
   ├─ Timeout errors? (Circuit breaker triggered?)
   ├─ Retries happening? (Exponential backoff adds time)
   ├─ Out of memory? (Garbage collection pauses)
   └─ SQL errors? (Slow queries logged?)

6. GRADUAL ROLLOUT:
   ├─ Query latency OK locally?
   ├─ Gradual rollout: 10% → 50% → 100%
   ├─ Revert if latency doesn't improve
   └─ Find the commit that caused regression
```

---

# PART 5: JAVA & SPRING EVOLUTION (Version Changes)

## Java Version Changes: From Java 8 to Java 25

**Java 8 (2014) → The Foundation**

```
KEY FEATURES:
├─ Lambdas: x -> x * 2  (Anonymous functions)
├─ Streams: list.stream().filter(...).map(...)  (Functional pipeline)
├─ Optional<T>: Avoid NullPointerException
├─ Functional interfaces: @FunctionalInterface
└─ Default methods in interfaces: interface I { default void m() { } }

Example:
// Old (pre-Java 8):
List<Integer> result = new ArrayList<>();
for (Integer x : list) {
    if (x < 10) {
        result.add(x * 2);
    }
}

// Java 8 (modern):
List<Integer> result = list.stream()
    .filter(x -> x < 10)
    .map(x -> x * 2)
    .collect(Collectors.toList());

// Java 8 benefits:
├─ More readable
├─ Easier to parallelize (.parallel())
└─ Composable (chain operations)
```

**Java 9 (2017)**

```
KEY FEATURES:
├─ Modules system: package programs into modules
├─ REPL (jshell): Interactive Java shell
└─ Stream API improvements

IMPACT ON SPRING:
├─ Spring framework uses modules (spring.core, spring.web, etc.)
└─ Dependency graphs clearer
```

**Java 10 (2018)**

```
KEY FEATURE:
└─ Local variable type inference (var keyword)

Example:
var name = "Alice";  // Compiler infers String
var age = 30;        // Compiler infers int
List<String> items = new ArrayList<>();  // Old
var items = new ArrayList<String>();    // New (cleaner)

Spring usage:
var userService = context.getBean(UserService.class);
// Instead of: UserService userService = context.getBean(UserService.class);
```

**Java 11 (2018) → LTS (Long Term Support)**

```
KEY FEATURES:
├─ var keyword (from Java 10, now official)
├─ Lambda parameter annotations:
│  var x, var y instead of x, y
├─ HTTP Client API (built-in, no HttpClient library needed)
└─ String improvements: .lines(), .strip(), .repeat()

Example:
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.com"))
    .GET()
    .build();

HttpResponse<String> response = HttpClient.newHttpClient()
    .send(request, HttpResponse.BodyHandlers.ofString());

String site = response.body();

CRITICAL FOR PROD:
├─ LTS means 5+ years support (vs 6 months for regular releases)
├─ Many companies stuck on Java 11 for stability
└─ Spring 5.x targets Java 11+
```

**Java 12-13 (Experimental)**

```
Preview features (not production-ready):
├─ Switch expressions (full version in Java 14)
├─ Records (data classes, full in Java 16)
└─ Text blocks (multi-line strings)

Not widely used (still evolving)
```

**Java 14 (2020)**

```
KEY FEATURE:
└─ Records: Immutable data classes (less boilerplate)

Example:
// Old (verbose):
public class User {
    private final String name;
    private final int age;
    
    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public String name() { return name; }
    public int age() { return age; }
    
    @Override
    public boolean equals(Object o) { ... }
    
    @Override
    public int hashCode() { ... }
    
    @Override
    public String toString() { ... }
}

// Java 14 Record (concise):
public record User(String name, int age) { }

// Automatically gets:
// ├─ Constructor
// ├─ Getters (name(), age())
// ├─ equals()
// ├─ hashCode()
// └─ toString()

// Usage identical:
User user = new User("Alice", 30);
System.out.println(user.name());
```

**Java 15 (2021)**

```
KEY FEATURES:
├─ Text blocks: """ multi-line strings """
└─ Sealed classes: Control inheritance

Example - Text blocks:
// Old:
String query = "SELECT * FROM users\n" +
               "WHERE age > 18\n" +
               "ORDER BY name";

// Java 15:
String query = """
    SELECT * FROM users
    WHERE age > 18
    ORDER BY name
    """;

Example - Sealed classes:
public sealed class Animal permits Dog, Cat {
    // Only Dog and Cat can extend Animal
    // Prevents unknown Animal subclasses
}

public final class Dog extends Animal { }
public final class Cat extends Animal { }
```

**Java 16 (2021)**

```
KEY FEATURES:
├─ Records: Became standard (previously preview)
├─ Pattern matching: if (obj instanceof String s) { }
└─ Strongly encapsulation (sun.misc.Unsafe no longer accessible)

Example - Pattern matching:
// Old:
if (obj instanceof String) {
    String s = (String) obj;  // Extra cast
    System.out.println(s);
}

// Java 16:
if (obj instanceof String s) {  // Pattern variable s
    System.out.println(s);
}

String newString = ((String) obj).toUpperCase();  // One line

// Java 16:
if (obj instanceof String s) {
    System.out.println(s.toUpperCase());
}
```

**Java 17 (2021) → LTS (Most widely used now)**

```
KEY FEATURES:
├─ Pattern matching (from Java 16, now stable)
├─ Sealed classes (stable)
├─ Records (stable)
├─ Strongly encapsulation (finalized)
└─ Restore always-strict floating-point semantics (Math precision)

WHY JAVA 17 IMPORTANT:
├─ LTS = 5+ years support (until September 2029)
├─ Spring 6.x targets Java 17+
├─ Enterprise standard (many companies adopting)
├─ Significant performance improvements over 11
└─ Modern features now stable (records, sealed classes, pattern matching)

SPRING BOOT 3 MINIMUM: Java 17
```

**Java 18-20 (Experimental phases)**

```
Rapid release cycle (6-month intervals):
├─ Java 18: Virtual threads (preview)
├─ Java 19: Virtual threads improved (preview)
└─ Java 20: Virtual threads improved (preview)

Note: Features in "preview" are not production-ready until finalized
```

**Java 21 (2023) → LTS (Current stable LTS)**

```
KEY FEATURES:
├─ Virtual threads: FINALIZED (not preview anymore!)
│  └─ ThreadPerTask model now practical
├─ Record patterns: FINALIZED
├─ Pattern matching improvements
└─ Sequenced Collections

VIRTUAL THREADS - GAME CHA NGER:
Problem (Traditional threads):
├─ Each OS thread = ~1MB memory
├─ JVM can create ~10K threads per server
├─ 10K concurrent requests = 10GB memory for threads

Solution (Virtual threads):
├─ Lightweight (virtual) threads = ~100 bytes
├─ JVM can create ~1M virtual threads per server
├─ 1M concurrent requests = 100MB thread memory!

Example:
// Old (limited to small thread pool):
ExecutorService executor = Executors.newFixedThreadPool(100);

for (int i = 0; i < 10_000; i++) {
    executor.submit(() -> {
        // Handle request
        database.query();  // Blocks
        payment.service(); // Blocks
    });
}

// Only 100 threads, others queue up (high latency)

// Java 21 (virtual threads):
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

for (int i = 0; i < 10_000; i++) {
    executor.submit(() -> {
        // Handle request
        database.query();  // Blocks (but other virtual threads run)
        payment.service(); // Blocks (but other virtual threads run)
    });
}

// All 10,000 requests handled immediately!
// JVM schedules virtual threads on fixed pool of carrier threads
```

**Java 22-25 (Ongoing)**

```
Java 22 (2024):
├─ Stream gatherers (stream collectors improved)
└─ Foreign Function & Memory API (improved)

Java 23 (2024):
├─ Primitive types in Generics (preview)
│  List<int> instead of List<Integer>
└─ More pattern matching

Java 24 (2025):
├─ Flexible Constructor Bodies (preview)
└─ Class File API improvements

Java 25 (April 2025 - Current):
├─ Flexible Constructor Bodies (finalized)
├─ Stream API enhancements
└─ Continued performance optimizations

TREND:
├─ Virtual threads now standard
├─ Pattern matching increasingly complete
├─ Records and sealed classes are normal now
└─ Focus on performance and modern Java idioms
```

**Migration Path: Java 8 → Modern Java**

```
STEP 1: Java 8 → 11 (Should do)
├─ Lambdas and Streams fully mature
├─ String methods improved
├─ HttpClient available
└─ Compatible with Spring Boot 2.x

Issues:
├─ Remove sun.misc.Unsafe (if using)
└─ Test thoroughly

STEP 2: Java 11 → 17 (Recommended)
├─ Records for data classes
├─ Pattern matching stable
├─ Sealed classes for better design
└─ Required for Spring Boot 3.x

Issues:
├─ Strongly encapsulation (internal APIs blocked)
├─ Some reflection patterns break
└─ Update libraries (they must support Java 17)

STEP 3: Java 17 → 21 (Modern target)
├─ Virtual threads (massive scalability!)
├─ Final forms of major features
└─ Performance improvements

Issues:
├─ Virtual threads behave differently (no thread-local storage)
├─ Libraries must be virtual-thread-compatible
└─ Retest application thoroughly

STEP 4: Java 21 → 25 (Continuous)
├─ Each release has small improvements
└─ Stay current within LTS releases (17, 21, 25)

NEVER USE:
├─ Non-LTS releases in production (risky)
├─ Versions older than previous LTS (losing support)
└─ Preview features in production code
```

---

## Spring Boot 2 → 3 → 4: Major Changes

**Spring Boot 2.x (2018-2023)**

```
ARCHITECTURE:
├─ Spring Framework 5.x
├─ Java 8+ minimum
├─ Traditional servlet-based
├─ Spring Security 5.x
└─ Jakarta EE was javax.*

KEY FEATURES:
├─ Auto-configuration mature
├─ Embedded Tomcat/Jetty/Undertow
├─ Spring Cloud integration
├─ Actuator endpoints
└─ Spring Data repositories

Example setup:
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>2.7.14</version>
</dependency>
```

**Spring Boot 3.0 (2022) → BREAKING CHANGES**

```
CRITICAL CHANGES:

1. JAVA 17 MINIMUM
   Spring Boot 2.x: Java 8+
   Spring Boot 3.x: Java 17+
   
   Action: Upgrade Java first, then Spring Boot
   
2. JAVAX → JAKARTA (Namespace change!)
   Spring Boot 2: import javax.servlet.*;
   Spring Boot 3: import jakarta.servlet.*;
   
   MIGRATE ALL:
   ├─ javax.servlet → jakarta.servlet
   ├─ javax.persistence → jakarta.persistence
   ├─ javax.annotation → jakarta.annotation
   └─ 1000s of imports potentially!
   
   Tool: IDE refactor or:
   find . -name "*.java" -type f -exec sed -i 's/import javax\./import jakarta./g' {} \;

3. SPRING SECURITY 6 (Major)
   See next section "Spring Security Evolution"

4. DEPENDENCY UPDATES REQUIRED
   All libraries must support Jakarta EE (not javax)
   
   Example (outdated):
   <dependency>
       <groupId>io.jsonwebtoken</groupId>
       <artifactId>jjwt</artifactId>
       <version>0.9.1</version>  ← Only javax support
   </dependency>
   
   Solution:
   <dependency>
       <groupId>io.jsonwebtoken</groupId>
       <artifactId>jjwt-api</artifactId>
       <version>0.11.5</version>  ← jakarta support
   </dependency>

5. SPRING CLOUD COMPATIBILITY
   Spring Boot 3.0 → Spring Cloud 2022.0.0
   Spring Boot 2.7 → Spring Cloud 2021.0.x
   
   Mismatch = Dependency resolution failures

MIGRATION PROCESS:
Step 1: Upgrade Java to 17+
        java -version
        
Step 2: Update pom.xml
        <parent>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-parent</artifactId>
            <version>3.0.0</version>
        </parent>
        
Step 3: Replace all javax → jakarta
        Use IDE refactor or find+replace
        
Step 4: Update library versions
        Check each dependency's Spring Boot 3 compatibility
        
Step 5: Run tests
        Integration tests catch most issues
        
Step 6: Deploy to staging
        Test production-like environment
        
RISKS:
├─ Incompatible libraries (won't load)
├─ Serialization issues (session data lost)
├─ Custom code using reflection (breaks)
└─ Container incompatibility (old Docker images)

BENEFITS:
├─ Java 17 performance (string compression, compact records)
├─ Modern Spring Security
├─ Virtual thread support
└─ Official Jakarta EE support
```

**Spring Boot 3.1 → 3.3 (Continuous improvements)**

```
3.1 (2023):
├─ Virtual threads support
├─ Improved configuration (properties)
└─ New features in Spring Security 6

3.2 (2023):
├─ Refactored ConfigurationProperties
├─ Better error messages
└─ Performance improvements

3.3 (2024):
├─ Spring Modulith (modular monolith support)
├─ Virtual threads fully integrated
└─ New observability features
```

**Spring Boot 4.0 (2025 - Planned)**

```
EXPECTED CHANGES (Announced):
├─ Java 21+ minimum (natural progression from 17)
├─ Full virtual thread integration
├─ Removal of deprecated APIs from 3.x
├─ New reactive stack improvements
└─ Further performance optimizations

Why the major version?
├─ Significant minimum Java version jump
├─ Removal of deprecations is breaking change
└─ Substantial architectural improvements

MIGRATION: Spring Boot 3.x → 4.0
├─ Requires Java 21+
├─ Remove deprecated APIs (compiler warnings in 3.x)
├─ Similar namespace/import approach
└─ Virtual threads automatically enabled

Upgrade path (safe):
Spring Boot 2.7 → 3.x (with java 17) → 4.0 (with java 21)

NEVER:
Spring Boot 2.7 directly to 4.0 (two major versions!)
```

---

## Spring Security Evolution: Major Changes

**Spring Security 5.x (Stable in Boot 2.x)**

```
Authentication Flow:
┌─────────────────────────────────────────┐
│ Request                                 │
└──────┬──────────────────────────────────┘
       ↓
┌─────────────────────────────────────────────────────┐
│ SecurityFilterChain (Chain of servlet filters)      │
│ ├─ HeaderWriterFilter                              │
│ ├─ LogoutFilter                                    │
│ ├─ UsernamePasswordAuthenticationFilter            │
│ ├─ BearerTokenAuthenticationFilter                 │
│ └─ AuthorizationFilter                             │
└──────┬─────────────────────────────────────────────┘
       ↓
┌─────────────────────────────────────────┐
│ AuthenticationManager                   │
│ Validates credentials                   │
└──────┬──────────────────────────────────┘
       ↓
┌─────────────────────────────────────────┐
│ SecurityContext                         │
│ Stores authenticated user               │
└─────────────────────────────────────────┘

Configuration (Spring Security 5.x style):
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            .and()
            .formLogin();
    }
}

Problems:
├─ Extends class (not composable)
├─ Complex method overloading
└─ HTTP Security configuration verbose
```

**Spring Security 6.0 (Boot 3.x+)**

```
MAJOR CHANGES:

1. LAMBDA DSL (Functional configuration)
   Old (Spring Security 5):
   @Configuration
   public class SecurityConfig extends WebSecurityConfigurerAdapter {
       @Override
       protected void configure(HttpSecurity http) throws Exception {
           http.authorizeRequests().antMatchers("/admin").hasRole("ADMIN");
       }
   }
   
   New (Spring Security 6):
   @Configuration
   public class SecurityConfig {
       @Bean
       SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
           http.authorizeHttpRequests(auth -> auth
               .requestMatchers("/admin").hasRole("ADMIN")
               .anyRequest().authenticated()
           );
           return http.build();
       }
   }
   
   Benefits:
   ├─ No class inheritance (composition)
   ├─ Lambdas are more readable
   └─ Multiple @Bean(s) can be composed easily

2. CSRF CHANGES
   Spring Security 5:
   // CSRF disabled for stateless APIs (but had quirks)
   http.csrf().disable();
   
   Spring Security 6:
   // CSRF handling more explicit
   http.csrf(csrf -> csrf
       .ignoringRequestMatchers("/api/**")
       .csrfTokenRepository(new HttpSessionCsrfTokenRepository())
   );

3. OAUTH2 IMPROVEMENTS
   Spring Security 5:
   // OAuth2 setup required complex configuration
   
   Spring Security 6:
   // Simplified, official support for many providers
   @Bean
   public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
       http
           .oauth2Login(oauth2 -> oauth2
               .authorizationEndpoint()
                   .baseUri("/oauth2/authorization")
           );
       return http.build();
   }

4. CORS CONFIGURATION
   Spring Security 5:
   // Separate CORS config needed
   
   Spring Security 6:
   http.cors(cors -> cors
       .configurationSource(request -> {
           CorsConfiguration config = new CorsConfiguration();
           config.setAllowedOrigins(Arrays.asList("https://example.com"));
           return config;
       })
   );

5. METHOD SECURITY REMOVAL
   Old (Spring Security 5):
   @Configuration
   @EnableWebSecurity
   @EnableGlobalMethodSecurity(securedEnabled = true)  // ← Deprecated
   public class SecurityConfig { }
   
   New (Spring Security 6):
   @Configuration
   @EnableWebSecurity
   @EnableMethodSecurity  // ← Replaces @EnableGlobalMethodSecurity
   public class SecurityConfig { }
   
   Usage:
   @PreAuthorize("hasRole('ADMIN')")  // Works same
   public void deleteUser(Long id) { }

6. REACTIVE SECURITY
   Spring Security 5: Reactive support (beta)
   Spring Security 6: Reactive support (stable)
   
   @Configuration
   public class SecurityConfig {
       @Bean
       SecurityWebFilterChain filterChain(ServerHttpSecurity http) {
           return http
               .authorizeExchange(auth -> auth
                   .pathMatchers("/admin/**").hasRole("ADMIN")
                   .anyExchange().authenticated()
               )
               .build();
       }
   }

MIGRATION CHECKLIST:
□ Update Spring Boot to 3.x
□ Remove WebSecurityConfigurerAdapter extends
□ Convert to @Bean method + lambda DSL
□ Replace @EnableGlobalMethodSecurity with @EnableMethodSecurity
□ Update OAuth2 configuration
□ Test authentication flows
□ Update CORS and CSRF configuration
□ Run integration tests
□ Deploy to staging
```

**Spring Security 6.1+ (Ongoing improvements)**

```
6.1 (2023):
├─ Pattern-based authorization improvements
├─ Better error handling
└─ Performance optimizations

6.2 (2024):
├─ OpenID Connect improvements
├─ Certificate authentication enhancements
└─ Better support for modern protocols

TREND:
├─ Increasingly functional (lambdas everywhere)
├─ Better reactive support
├─ More OpenID Connect/OAuth2/SAML support
└─ Focus on security hardening
```

---

# SUMMARY & KEY TAKEAWAYS

```
MIGRATION ROADMAP (Safe path):

Current State → Future State:

Spring Boot 2.x + Java 8/11
    ↓ (Upgrade Java first)
Spring Boot 2.x + Java 17
    ↓ (Migrate javax → jakarta)
Spring Boot 3.x + Java 17
    ↓ (Use Lambda DSL for security)
Spring Boot 3.2+ + Java 21 (Virtual threads!)
    ↓
Spring Boot 4.0+ + Java 25

BEST PRACTICES:
├─ Keep Spring Boot at latest patch of current version
├─ Move to new LTS (17, 21, 25) when available
├─ Never skip major Spring Boot versions
├─ Test thoroughly between upgrades
├─ Use CI/CD to automate testing
├─ Keep dependencies up-to-date (security patches)
└─ Monitor performance after upgrades

CRITICAL DATES:
├─ Java 8: End of support Dec 2030 (very old!)
├─ Java 11: LTS until Sep 2026 (still used)
├─ Java 17: LTS until Sep 2029 (widely used now)
├─ Java 21: LTS until Sep 2031 (current best)
├─ Spring Boot 2: End of support Dec 2023 (upgrade!)
├─ Spring Boot 3: Until focus shifts to 4.x
└─ Spring Boot 4: Coming 2025

PERFORMANCE BENEFITS:
├─ Java 17: 15-20% faster than Java 8
├─ Java 21: 30-40% faster than Java 8 (with virtual threads)
├─ Spring Boot 3: 10-15% faster startup
└─ Spring Security 6: Slightly faster auth checks
```

---


