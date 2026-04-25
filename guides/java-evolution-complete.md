# Java Evolution - Complete Guide (Java 8 to Java 26)

## Overview

Since Java 8 (2014) to Java 26 (2025), Java has evolved to address persistent challenges:
- **Functional Programming**: Lambdas, Streams for concise code
- **Type Safety**: Records, Sealed Classes for better design
- **Performance**: Virtual Threads, Project Loom for scalability
- **Pattern Matching**: Destructuring for cleaner code

---

## Java 8 (2014) - Functional Revolution

### 1. Lambda Expressions

**Problem**: 10 lines of boilerplate for simple callbacks

**Solution**:
```java
// Before
button.setOnClickListener(new OnClickListener() {
    public void onClick(Event e) { handleClick(e); }
});

// After
button.setOnClickListener(e -> handleClick(e));
```

**Use Cases**:
- Event handlers
- Thread callbacks
- Collection operations
- Functional interfaces

### 2. Streams API

**Problem**: Imperative loops hard to parallelize and understand

**Solution**: Declarative data processing
```java
users.stream()
    .filter(user -> user.age() > 18)
    .map(User::name)
    .collect(Collectors.toList());

// Parallel processing (automatic)
users.parallelStream()
    .filter(user -> user.age() > 18)
    .collect(Collectors.toList());
```

**Key Benefits**:
- Lazy evaluation (processes only needed elements)
- Automatic parallelization
- Cleaner intent
- Composable operations

### 3. Functional Interfaces

```java
@FunctionalInterface
interface Operation {
    int apply(int a, int b);
}

Operation add = (a, b) -> a + b;
Operation multiply = (a, b) -> a * b;
```

**Built-in Functional Interfaces**:
- `Function<T, R>` - Transform
- `Predicate<T>` - Test condition
- `Consumer<T>` - Process value
- `Supplier<T>` - Generate value

---

## Java 9 (2017) - Module System

### Module Declaration

```java
// module-info.java
module myapp {
    requires java.base;
    exports com.example.api;
}
```

**Benefits**:
- Encapsulation at module level
- Dependency management
- Smaller deployments
- Security improvements

---

## Java 10 (2018) - Local Variable Type Inference

### `var` Keyword

```java
// Before
List<String> names = new ArrayList<>();

// After
var names = new ArrayList<String>();

// Types inferred by compiler
var count = 10;  // int
var message = "Hello";  // String
```

**When to Use**:
- ✅ Type obvious from right side
- ❌ Don't use for unclear contexts

---

## Java 11 (2018) - Performance Improvements

### Key Features
- Removal of Java EE modules
- String methods: `strip()`, `isBlank()`, `lines()`
- `Files.readString()`, `Files.writeString()`
- HTTP/2 client (standardized Java 11)

```java
// HTTP Client (Async)
HttpClient client = HttpClient.newHttpClient();
HttpRequest request = HttpRequest.newBuilder()
    .uri(new URI("https://api.example.com/data"))
    .GET()
    .build();

HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
```

---

## Java 12-13 - Evolution

### Text Blocks (Preview → Final in 14)

```java
String json = """
    {
        "name": "John",
        "age": 30
    }
    """;

// Much cleaner than:
String json = "{\n"
    + "  \"name\": \"John\",\n"
    + "  \"age\": 30\n"
    + "}";
```

---

## Java 14 (2020) - Records

### Problem: Too Much Boilerplate for Data Classes

```java
// Before
public class Point {
    private final int x;
    private final int y;
    
    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
    
    public int getX() { return x; }
    public int getY() { return y; }
    
    @Override
    public boolean equals(Object o) { /* ... */ }
    
    @Override
    public int hashCode() { /* ... */ }
    
    @Override
    public String toString() { /* ... */ }
}
```

### Solution: Records

```java
public record Point(int x, int y) {}

// Automatically generates:
// - Constructor
// - Getters: x(), y()
// - equals(), hashCode(), toString()
// - Immutability
```

**Use Cases**:
- Data transfer objects (DTOs)
- Immutable value objects
- API responses
- Configuration objects

---

## Java 15-16 - Pattern Matching

### Instanceof Pattern (Preview → Final in 16)

```java
// Before
if (obj instanceof String) {
    String str = (String) obj;
    System.out.println(str.length());
}

// After
if (obj instanceof String str) {
    System.out.println(str.length());
}
```

### Switch Expressions (Final in 14)

```java
// Before (Statement)
String size;
switch (items.size()) {
    case 0: size = "empty"; break;
    case 1: size = "single"; break;
    default: size = "multiple";
}

// After (Expression)
String size = switch (items.size()) {
    case 0 -> "empty";
    case 1 -> "single";
    default -> "multiple";
};
```

---

## Java 17 (2021) - Sealed Classes

### Control Inheritance

```java
public sealed class Animal permits Dog, Cat, Bird {
    // Only Dog, Cat, Bird can extend
}

public final class Dog extends Animal {
    // Cannot be extended
}

public non-sealed class Bird extends Animal {
    // Can be extended by anyone
}
```

**Benefits**:
- Express design intent
- Exhaustiveness checking in pattern matching
- Security (prevent unauthorized subclassing)

---

## Java 18-20 - Virtual Threads Preview

### Project Loom - Lightweight Concurrency

**Before (OS Threads)**:
```java
// Each request = 1 OS thread
// Problem: Limited threads, high memory

new Thread(() -> {
    handleRequest(client);
}).start();
```

**After (Virtual Threads - Java 21)**:
```java
// Each request = 1 virtual thread
// Benefits: 1M+ virtual threads possible

try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10000; i++) {
        executor.submit(() -> handleRequest(client));
    }
}
```

**Key Difference**:
- **OS Threads**: 1-2K per JVM (memory intensive)
- **Virtual Threads**: 1M+ per JVM (lightweight)

---

## Java 21 (2023) - Virtual Threads Final

### Complete Loom Implementation

```java
public class WebServer {
    public static void main(String[] args) throws Exception {
        ServerSocket server = new ServerSocket(8080);
        
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            while (true) {
                Socket socket = server.accept();
                executor.submit(() -> handleClient(socket));
            }
        }
    }
    
    private static void handleClient(Socket socket) {
        // Runs in virtual thread
        // Blocks don't block OS thread
    }
}
```

**Performance Benefit**:
- 1000s of concurrent connections efficiently
- No callback hell
- Simpler code than reactive frameworks

---

## Java 22-26 - Refinements

### Named/Positional Records

```java
record Point(int x, int y) {
    public Point {} // Compact constructor
    
    public static Point origin() {
        return new Point(0, 0);
    }
}
```

### Pattern Matching Enhancements

```java
// Type patterns + Record patterns
if (obj instanceof Point(int x, int y)) {
    System.out.println("X: " + x + ", Y: " + y);
}

// Guarded patterns
if (obj instanceof String str && str.length() > 0) {
    // Only if string is non-empty
}
```

---

## Evolution Comparison Table

| Feature | Java Version | Status | Use Case |
|---------|---|---|---|
| Lambdas | 8 | Final | Callbacks, Streams |
| Streams | 8 | Final | Data processing |
| Modules | 9 | Final | Large projects |
| `var` | 10 | Final | Local variables |
| Text Blocks | 14 | Final | Multiline strings |
| Records | 14 | Final | Data classes |
| Sealed Classes | 17 | Final | Class hierarchies |
| Pattern Matching | 16+ | Growing | Switch/instanceof |
| Virtual Threads | 21 | Final | High concurrency |
| Unnamed Classes | 21 | Preview | Script-like code |

---

## Modern Java Best Practices

### 1. Use Records for Data Classes
```java
record User(String name, int age, String email) {}
```

### 2. Use Virtual Threads for I/O
```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    // Concurrent I/O operations
}
```

### 3. Use Pattern Matching
```java
if (obj instanceof User(String name, int age)) {
    // Work with deconstructed data
}
```

### 4. Use Sealed Classes for Hierarchies
```java
sealed class Result permits Success, Failure {}
```

### 5. Use Text Blocks for Strings
```java
String json = """
    {"key": "value"}
    """;
```

---

## Interview Talking Points

**Q: Why did Java introduce Records?**
- A: To reduce boilerplate for immutable data carriers, making code more concise and focused on intent rather than mechanics.

**Q: What's the benefit of Virtual Threads?**
- A: Enables handling 1M+ concurrent connections efficiently without OS thread overhead, simplifying concurrency code compared to reactive frameworks.

**Q: How do Sealed Classes help design?**
- A: They explicitly state which classes can extend a class, enabling exhaustiveness checking in pattern matching and preventing unintended subclassing.

**Q: When should you use Streams vs imperative loops?**
- A: Use Streams for transformation pipelines, filtering, and when parallelization might benefit. Use loops for side-effectful operations and simple iterations.

---

## Summary

Java evolution focuses on **reducing boilerplate**, **improving performance**, and **enabling cleaner code**. Modern Java (21+) with Virtual Threads, Records, and Pattern Matching provides powerful tools for building efficient, maintainable applications.

