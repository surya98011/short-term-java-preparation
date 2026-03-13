# ☕ Java Version Features Deep Dive — Java 8, 17, 21 & 25

> **For**: Senior Backend Developer (7+ yrs)  
> **Focus**: What changed, WHY it matters, and HOW to use it in production

---

# 🟢 JAVA 8 (LTS — March 2014) — The Revolution

Java 8 was the biggest single release in Java's history. It brought functional programming to Java.

---

## 1. Lambda Expressions

**What**: Anonymous functions — a concise way to represent a single-method interface (functional interface).

**Before Java 8:**
```java
Runnable r = new Runnable() {
    @Override
    public void run() {
        System.out.println("Hello");
    }
};
```

**After Java 8:**
```java
Runnable r = () -> System.out.println("Hello");
```

**Syntax**: `(parameters) -> expression` or `(parameters) -> { statements; }`

```java
// No parameter
Runnable r = () -> System.out.println("Run!");

// One parameter (parentheses optional)
Consumer<String> c = s -> System.out.println(s);

// Multiple parameters
BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;

// Multi-line body
Comparator<String> comp = (a, b) -> {
    int result = a.length() - b.length();
    return result;
};
```

**Why it matters**: Removes boilerplate. Makes code readable, especially with Streams and event handling. Every modern Java codebase uses lambdas everywhere.

---

## 2. Functional Interfaces

**What**: An interface with exactly ONE abstract method. Annotated with `@FunctionalInterface`.

**Built-in Key Interfaces:**

| Interface | Method | Use |
|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | Filtering |
| `Function<T,R>` | `R apply(T t)` | Transformation |
| `Consumer<T>` | `void accept(T t)` | Side effects (print, log) |
| `Supplier<T>` | `T get()` | Factory / lazy generation |
| `BiFunction<T,U,R>` | `R apply(T t, U u)` | Two-arg transformation |
| `UnaryOperator<T>` | `T apply(T t)` | Same-type transform |
| `BinaryOperator<T>` | `T apply(T t1, T t2)` | Same-type combine (reduce) |

```java
@FunctionalInterface
interface PaymentValidator {
    boolean isValid(Payment payment);
}

// Usage
PaymentValidator validator = payment -> payment.amount() > 0 && payment.status() != null;
```

---

## 3. Stream API

**What**: A declarative pipeline for processing collections of data.

**Key Characteristics:**
- **Lazy**: Intermediate operations aren't executed until a terminal operation is invoked
- **Non-mutating**: Streams don't change the source collection
- **Possibly parallel**: Can easily switch to `.parallelStream()`

```
Source → filter → map → sorted → collect
          ↑                          ↑
    intermediate ops            terminal op
```

```java
List<String> result = orders.stream()
    .filter(o -> o.status() == Status.PAID)         // Predicate
    .map(Order::customerName)                        // Function
    .distinct()                                      // Remove duplicates
    .sorted()                                        // Natural order
    .collect(Collectors.toList());                   // Terminal
```

*(See `01_stream_api_50_questions.md` for 50 detailed questions)*

---

## 4. Optional

**What**: A container that may or may not hold a value. Replaces null checks.

**Before:**
```java
String name = user.getAddress().getCity(); // NullPointerException risk!
```

**After:**
```java
Optional<String> city = Optional.ofNullable(user)
    .map(User::getAddress)
    .map(Address::getCity);

String result = city.orElse("Unknown");
```

**Key Methods:**
```java
Optional.of(value)           // value must not be null
Optional.ofNullable(value)   // null-safe
Optional.empty()             // empty Optional

opt.isPresent()              // boolean check
opt.ifPresent(v -> ...)      // execute if present
opt.orElse(default)          // return default if empty
opt.orElseGet(() -> ...)     // lazy default
opt.orElseThrow()            // throw if empty (Java 10+)
opt.map(fn)                  // transform if present
opt.flatMap(fn)              // transform and unwrap nested Optional
opt.filter(predicate)        // filter the value
```

**⚠️ Interview Anti-patterns:**
```java
// ❌ NEVER DO THIS
if (optional.isPresent()) {
    return optional.get();
}

// ✅ DO THIS
return optional.orElse(defaultValue);
```

---

## 5. Default & Static Methods in Interfaces

**What**: Interfaces can now have method implementations.

```java
public interface PaymentProcessor {
    void process(Payment payment); // abstract

    default void validate(Payment payment) { // has body
        if (payment.amount() <= 0)
            throw new IllegalArgumentException("Invalid amount");
    }

    static PaymentProcessor createDefault() { // static factory
        return payment -> System.out.println("Processing: " + payment);
    }
}
```

**Why it matters**: Allows interface evolution without breaking existing implementations. This is how `List.of()`, `Map.of()` etc. were added.

---

## 6. Method References

**What**: Shorthand for lambdas that call an existing method.

| Type | Syntax | Lambda Equivalent |
|---|---|---|
| Static | `ClassName::staticMethod` | `x -> ClassName.staticMethod(x)` |
| Instance (bound) | `instance::method` | `x -> instance.method(x)` |
| Instance (unbound) | `ClassName::method` | `(obj, x) -> obj.method(x)` |
| Constructor | `ClassName::new` | `x -> new ClassName(x)` |

```java
List<String> names = List.of("Alice", "Bob");

// Lambda
names.forEach(n -> System.out.println(n));

// Method reference
names.forEach(System.out::println);
```

---

## 7. Date/Time API (`java.time`)

**What**: Immutable, thread-safe replacement for the broken `java.util.Date` and Calendar.

```java
LocalDate today = LocalDate.now();                    // 2025-03-13
LocalTime now = LocalTime.now();                      // 14:30:15
LocalDateTime dateTime = LocalDateTime.now();         // 2025-03-13T14:30:15
ZonedDateTime zdt = ZonedDateTime.now(ZoneId.of("Asia/Kolkata"));
Instant instant = Instant.now();                      // epoch millis

// Duration and Period
Duration d = Duration.between(start, end);            // time-based
Period p = Period.between(startDate, endDate);         // date-based

// Formatting
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm");
String formatted = dateTime.format(fmt);
```

---

## 8. CompletableFuture

**What**: Powerful async programming abstraction.

```java
CompletableFuture<String> future = CompletableFuture
    .supplyAsync(() -> fetchFromDB())           // runs in ForkJoinPool
    .thenApply(data -> transform(data))         // chain transformation
    .thenCompose(result -> saveAsync(result))    // chain another async
    .exceptionally(ex -> handleError(ex));       // error handling

String result = future.join(); // block and get result
```

---

# 🔵 JAVA 17 (LTS — September 2021) — The Modernizer

Java 17 is a Long-Term Support release and is the default target for most production apps today.

---

## 1. Sealed Classes (JEP 409)

**What**: Restricts which classes can extend/implement a class/interface. You **explicitly list** the permitted subclasses.

```java
public sealed interface Shape permits Circle, Rectangle, Triangle {
    double area();
}

public record Circle(double radius) implements Shape {
    public double area() { return Math.PI * radius * radius; }
}

public record Rectangle(double w, double h) implements Shape {
    public double area() { return w * h; }
}

public final class Triangle implements Shape {
    // ...
    public double area() { /* ... */ return 0; }
}
```

**Why it matters**:
- Enables exhaustive pattern matching (compiler knows ALL subtypes)
- Better domain modeling — prevents unauthorized extensions
- Combined with records → powerful algebraic data types

```
         Shape (sealed)
        /      |       \
   Circle   Rectangle  Triangle
  (record)  (record)   (final)
```

---

## 2. Records (JEP 395) — Finalized

**What**: Immutable data carriers with auto-generated `equals()`, `hashCode()`, `toString()`, and accessors.

```java
// This ONE line replaces 50+ lines of boilerplate
public record Employee(String name, String department, double salary) {}

// Usage
Employee emp = new Employee("Alice", "Engineering", 85000);
System.out.println(emp.name());       // Alice
System.out.println(emp);             // Employee[name=Alice, department=Engineering, salary=85000.0]
```

**Compact Constructor for Validation:**
```java
public record Payment(String id, double amount) {
    public Payment {  // compact constructor — no parentheses
        if (amount <= 0) throw new IllegalArgumentException("Amount must be positive");
        id = id.trim(); // can modify before assignment
    }
}
```

**When to use**: DTOs, API responses, event payloads, value objects, Kafka message keys.

---

## 3. Pattern Matching for `instanceof` (JEP 394)

**What**: Eliminates explicit casting after `instanceof`.

**Before:**
```java
if (obj instanceof String) {
    String s = (String) obj;  // redundant cast
    System.out.println(s.length());
}
```

**After:**
```java
if (obj instanceof String s) {  // cast + declare in one step
    System.out.println(s.length());
}
```

---

## 4. Switch Expressions (JEP 361)

**What**: Switch as an expression (returns a value), with arrow syntax and no fall-through.

```java
// Old style
String result;
switch (day) {
    case MONDAY: case TUESDAY: result = "Work"; break;
    case SATURDAY: case SUNDAY: result = "Rest"; break;
    default: result = "Other";
}

// Java 17 style
String result = switch (day) {
    case MONDAY, TUESDAY -> "Work";
    case SATURDAY, SUNDAY -> "Rest";
    default -> "Other";
};
```

**With `yield` for multi-line blocks:**
```java
int discount = switch (customerType) {
    case "PREMIUM" -> {
        log("Premium discount applied");
        yield 20;
    }
    case "REGULAR" -> 10;
    default -> 0;
};
```

---

## 5. Text Blocks (JEP 378)

**What**: Multi-line string literals using `"""`.

```java
String json = """
        {
            "name": "Alice",
            "role": "Engineer",
            "salary": 85000
        }
        """;

String sql = """
        SELECT e.name, d.department_name
        FROM employees e
        JOIN departments d ON e.dept_id = d.id
        WHERE e.salary > :minSalary
        ORDER BY e.name
        """;
```

**Why it matters**: Huge for SQL queries, JSON templates, HTML, and log messages — no more ugly string concatenation.

---

## 6. `NullPointerException` Improvements (JEP 358)

**What**: Helpful NPE messages that tell you exactly which variable was null.

```java
String city = employee.getAddress().getCity().toUpperCase();
// Old NPE: NullPointerException (WHERE?!)
// Java 17:  Cannot invoke "Address.getCity()" because the return value of
//           "Employee.getAddress()" is null
```

---

## 7. New Utility Methods

```java
// Stream.toList() — Java 16
List<String> list = stream.toList(); // unmodifiable

// String enhancements
"  hello  ".strip();          // "hello" (Unicode-aware)
"  hello  ".stripLeading();   // "hello  "
"hello\nworld".lines();       // Stream<String>
"ha".repeat(3);               // "hahaha"
"  ".isBlank();               // true

// Collection factories (Java 9, but commonly tested)
List<String> list = List.of("a", "b", "c");       // immutable
Map<String, Integer> map = Map.of("a", 1, "b", 2); // immutable
Set<Integer> set = Set.of(1, 2, 3);                 // immutable
```

---

# 🟣 JAVA 21 (LTS — September 2023) — The Game Changer

Java 21 is the latest LTS and brings **virtual threads**, **pattern matching**, and **structured concurrency**.

---

## 1. Virtual Threads (JEP 444) — ⭐ Most Important Feature

**What**: Lightweight threads managed by the JVM, not the OS. You can create **millions** of them.

```
┌─────────────────────────────────────┐
│         OS / Platform Threads        │  (expensive, ~1MB stack each)
│    ┌──────┐  ┌──────┐  ┌──────┐     │  (limited to thousands)
│    │ PT 1 │  │ PT 2 │  │ PT 3 │     │
│    └──┬───┘  └──┬───┘  └──┬───┘     │
│       │         │         │          │
│  ┌──┬─┴┬──┐ ┌──┴──┐  ┌──┬┴─┬──┐    │
│  │VT│VT│VT│ │VT|VT│  │VT│VT│VT│    │  Virtual Threads
│  └──┴──┴──┘ └─────┘  └──┴──┴──┘    │  (millions possible!)
└─────────────────────────────────────┘
```

**Creating Virtual Threads:**
```java
// Method 1: Direct
Thread vt = Thread.ofVirtual().start(() -> {
    System.out.println("I'm a virtual thread!");
});

// Method 2: Factory
ThreadFactory factory = Thread.ofVirtual().name("worker-", 0).factory();

// Method 3: ExecutorService (RECOMMENDED for production)
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 100_000).forEach(i ->
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1));
            return i;
        })
    );
}
```

**Why it matters for Payment Domain:**
```java
// Before (Platform Threads) — limited by thread pool size
ExecutorService pool = Executors.newFixedThreadPool(200);
// Can only handle 200 concurrent I/O operations!

// After (Virtual Threads) — create a thread per request
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    // Each payment gets its own virtual thread
    // Can handle 100,000+ concurrent payment verifications!
    List<Future<PaymentResult>> futures = payments.stream()
        .map(payment -> executor.submit(() -> verifyPayment(payment)))
        .toList();
}
```

**⚠️ Key Rules:**
1. Virtual threads are for **I/O-bound** work (DB calls, HTTP calls, file reads)
2. NOT for CPU-bound work (computation, hashing) — use parallel streams or platform threads
3. Don't pool virtual threads — create new ones for each task
4. Avoid `synchronized` — use `ReentrantLock` instead (to prevent pinning)

---

## 2. Pattern Matching for switch (JEP 441)

**What**: Match types, records, and conditions directly in switch expressions.

```java
// Type pattern matching
String describe(Object obj) {
    return switch (obj) {
        case Integer i when i > 0  -> "Positive int: " + i;
        case Integer i             -> "Non-positive int: " + i;
        case String s when s.isBlank() -> "Blank string";
        case String s              -> "String: " + s;
        case null                  -> "null value";
        default                    -> "Unknown: " + obj.getClass();
    };
}
```

**Record pattern matching (destructuring):**
```java
sealed interface PaymentResult permits Success, Failure {}
record Success(String txnId, double amount) implements PaymentResult {}
record Failure(String reason, int errorCode) implements PaymentResult {}

String handle(PaymentResult result) {
    return switch (result) {
        case Success(var txnId, var amount) -> 
            "Payment " + txnId + " of ₹" + amount + " succeeded!";
        case Failure(var reason, var code) when code >= 500 -> 
            "Server error: " + reason;
        case Failure(var reason, var code) -> 
            "Client error (" + code + "): " + reason;
    };
}
```

**Why it matters**: With sealed classes + records + pattern matching, Java now has full algebraic data types — similar to Kotlin `when` or Scala `match`.

---

## 3. Record Patterns (JEP 440)

**What**: Deconstruct records directly in `instanceof` and `switch`.

```java
record Point(int x, int y) {}
record Line(Point start, Point end) {}

// Nested deconstruction!
if (obj instanceof Line(Point(var x1, var y1), Point(var x2, var y2))) {
    double length = Math.sqrt(Math.pow(x2 - x1, 2) + Math.pow(y2 - y1, 2));
}
```

---

## 4. Sequenced Collections (JEP 431)

**What**: New interfaces that guarantee encounter order with first/last access.

```
┌────────────────────────────┐
│    SequencedCollection     │ ← addFirst, addLast, getFirst, getLast, reversed()
├────────────────────────────┤
│  SequencedSet              │ ← extends SequencedCollection
│  SequencedMap              │ ← firstEntry, lastEntry, pollFirstEntry
└────────────────────────────┘
```

```java
SequencedCollection<String> list = new ArrayList<>(List.of("A", "B", "C"));
list.addFirst("Z");       // [Z, A, B, C]
list.addLast("D");        // [Z, A, B, C, D]
list.getFirst();           // Z
list.getLast();            // D
list.reversed();           // [D, C, B, A, Z] — reversed view

SequencedMap<String, Integer> map = new LinkedHashMap<>();
map.put("first", 1);
map.put("second", 2);
map.firstEntry();  // first=1
map.lastEntry();   // second=2
```

---

## 5. String Templates (Preview in 21)

**What**: Embed expressions directly in strings (like string interpolation in Kotlin/Python).

```java
// Preview — requires --enable-preview
String name = "Alice";
double salary = 85000;

String msg = STR."Employee \{name} earns ₹\{salary}";
// Employee Alice earns ₹85000.0

// Multi-line
String json = STR."""
    {
        "name": "\{name}",
        "salary": \{salary}
    }
    """;
```

---

## 6. Structured Concurrency (Preview — JEP 453)

**What**: Treat related concurrent tasks as a single unit of work. If one fails, cancel the others.

```java
// Payment scenario: verify user AND check balance concurrently
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<User> userTask = scope.fork(() -> verifyUser(userId));
    Subtask<Balance> balanceTask = scope.fork(() -> checkBalance(accountId));

    scope.join();              // wait for both
    scope.throwIfFailed();     // propagate any failure

    User user = userTask.get();
    Balance balance = balanceTask.get();
    processPayment(user, balance);
}
// If verifyUser fails → checkBalance is automatically cancelled
```

**Why it matters**: In payment systems, you often need to do multiple parallel checks (fraud check, balance check, KYC verification). Structured concurrency makes this safe and clean.

---

## 7. Scoped Values (Preview — JEP 446)

**What**: Replacement for `ThreadLocal` that works correctly with virtual threads.

```java
final static ScopedValue<String> TRANSACTION_ID = ScopedValue.newInstance();

void processPayment(Payment payment) {
    ScopedValue.runWhere(TRANSACTION_ID, payment.txnId(), () -> {
        validatePayment();  // can read TRANSACTION_ID.get()
        executePayment();   // can read TRANSACTION_ID.get()
        notifyUser();       // can read TRANSACTION_ID.get()
    });
}
```

---

# 🟡 JAVA 25 (LTS — Expected September 2025) — The Consolidator

Java 25 is the next planned LTS. These features are finalized or expected to be finalized:

---

## 1. String Templates (Finalized)

String Templates first previewed in Java 21. In Java 25, they are expected to be finalized.

```java
int x = 10, y = 20;
String msg = STR."\{x} + \{y} = \{x + y}";
// "10 + 20 = 30"

// With format processor
String price = FMT."The price is ₹%,.2f\{amount}";
// "The price is ₹1,234.56"
```

---

## 2. Structured Concurrency (Finalized — JEP 480)

Moves from preview to final. The API for treating concurrent tasks as a single unit is production-ready.

```java
record PaymentVerification(User user, FraudScore fraud, Balance balance) {}

PaymentVerification verify(String userId) throws Exception {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        var user    = scope.fork(() -> fetchUser(userId));
        var fraud   = scope.fork(() -> checkFraud(userId));
        var balance = scope.fork(() -> getBalance(userId));

        scope.join().throwIfFailed();

        return new PaymentVerification(
            user.get(), fraud.get(), balance.get()
        );
    }
}
```

---

## 3. Scoped Values (Finalized — JEP 481)

Finalized replacement for `ThreadLocal` designed for virtual threads.

---

## 4. Unnamed Variables & Patterns (JEP 456)

**What**: Use `_` for variables you don't need.

```java
// Before
try {
    int num = Integer.parseInt(input);
} catch (NumberFormatException e) {  // 'e' is unused
    System.out.println("Invalid input");
}

// After
try {
    int num = Integer.parseInt(input);
} catch (NumberFormatException _) {  // underscore = unnamed
    System.out.println("Invalid input");
}

// In enhanced for loops
for (var _ : list) {  // don't need the element, just counting
    total++;
}

// In pattern matching
if (obj instanceof Point(var x, _)) {
    // only care about x coordinate
}
```

---

## 5. Statements Before `super()` (JEP 447)

**What**: You can now add validation code BEFORE calling `super()` or `this()` in constructors.

```java
// Before Java 25: COMPILATION ERROR
public class PremiumAccount extends Account {
    public PremiumAccount(double balance) {
        if (balance < 10000) throw new IllegalArgumentException("Min ₹10,000");
        super(balance); // HAD to be first line!
    }
}

// Java 25: THIS WORKS
public class PremiumAccount extends Account {
    public PremiumAccount(double balance) {
        if (balance < 10000) throw new IllegalArgumentException("Min ₹10,000");
        super(balance); // no longer required to be first
    }
}
```

---

## 6. Primitive Types in Patterns (Preview)

**What**: Use primitive types in pattern matching switch.

```java
int statusCode = getStatus();

String message = switch (statusCode) {
    case 200 -> "OK";
    case 201 -> "Created";
    case 400 -> "Bad Request";
    case 401 -> "Unauthorized";
    case 404 -> "Not Found";
    case 500 -> "Internal Server Error";
    default  -> "Unknown: " + statusCode;
};
```

---

## 7. Compact Source Files (Implicitly Declared Classes — JEP 477)

**What**: Write a Java file without a class declaration for simple programs.

```java
// MyApp.java — no class declaration needed!
void main() {
    System.out.println("Hello, World!");
}
```

**Why it matters**: Simplifies learning Java and writing scripts. No more `public static void main(String[] args)`.

---

## 8. Gatherers (JEP 473)

**What**: Custom intermediate stream operations — what was missing from the Stream API since Java 8.

```java
// Built-in gatherers
List<List<Integer>> windows = IntStream.range(0, 10)
    .boxed()
    .gather(Gatherers.windowSliding(3))
    .toList();
// [[0,1,2], [1,2,3], [2,3,4], [3,4,5], [4,5,6], [5,6,7], [6,7,8], [7,8,9]]

// Fixed-size chunks
List<List<Integer>> chunks = stream
    .gather(Gatherers.windowFixed(5))
    .toList();
```

**Custom Gatherer example:**
```java
// Distinct by property (something not possible with standard distinct())
Gatherer<Employee, ?, Employee> distinctByDept = Gatherer.ofSequential(
    HashSet::new,
    (state, element, downstream) -> {
        if (state.add(element.department())) {
            downstream.push(element);
        }
        return true;
    }
);

employees.stream()
    .gather(distinctByDept)
    .toList();
```

---

# 📊 Java Version Comparison Matrix

| Feature | Java 8 | Java 17 | Java 21 | Java 25 |
|---|---|---|---|---|
| Lambdas | ✅ | ✅ | ✅ | ✅ |
| Streams | ✅ | ✅ | ✅ | ✅ |
| Optional | ✅ | ✅ | ✅ | ✅ |
| Records | ❌ | ✅ | ✅ | ✅ |
| Sealed Classes | ❌ | ✅ | ✅ | ✅ |
| Pattern Matching | ❌ | Basic | Full | Full |
| Text Blocks | ❌ | ✅ | ✅ | ✅ |
| Switch Expressions | ❌ | ✅ | ✅ | ✅ |
| Virtual Threads | ❌ | ❌ | ✅ | ✅ |
| String Templates | ❌ | ❌ | Preview | ✅ |
| Structured Concurrency | ❌ | ❌ | Preview | ✅ |
| Gatherers | ❌ | ❌ | ❌ | ✅ |
| Unnamed Variables | ❌ | ❌ | ❌ | ✅ |

---

> **💡 Interview Tip**: For a 7+ year experienced developer, interviewers expect you to know Java 8 deeply and be able to compare it with Java 17/21 features. Virtual threads and pattern matching are the hottest topics right now.
