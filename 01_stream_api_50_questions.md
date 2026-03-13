# 🔥 50 Java Stream API Interview Coding Questions & Solutions

> **Target Audience**: Senior Java Developer (7+ years)  
> **Difficulty**: Easy → Medium → Hard (progressive)  
> **Java Version**: Java 8+ (with Java 17/21 enhancements noted)

---

## 📌 Category 1: Filtering & Matching (Q1–Q10)

---

### Q1. Filter even numbers from a list

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

List<Integer> evens = nums.stream()
        .filter(n -> n % 2 == 0)
        .toList(); // Java 16+ — or use .collect(Collectors.toList())

System.out.println(evens); // [2, 4, 6, 8, 10]
```

**Explanation**: `filter()` is an intermediate operation. It takes a `Predicate<T>` and only keeps elements where the predicate returns `true`.

---

### Q2. Find the first element greater than 50

```java
List<Integer> nums = List.of(10, 20, 55, 70, 30);

Optional<Integer> first = nums.stream()
        .filter(n -> n > 50)
        .findFirst();

first.ifPresent(System.out::println); // 55
```

**Explanation**: `findFirst()` is a short-circuiting terminal operation — it stops processing the stream as soon as the first matching element is found. Returns `Optional<T>` to safely handle the case where no element matches.

---

### Q3. Check if any string starts with "A"

```java
List<String> names = List.of("Alice", "Bob", "Charlie", "Andrew");

boolean result = names.stream()
        .anyMatch(s -> s.startsWith("A"));

System.out.println(result); // true
```

**Explanation**: `anyMatch()` returns `true` if **at least one** element matches. It short-circuits — stops as soon as a match is found.

---

### Q4. Check if ALL elements are positive

```java
List<Integer> nums = List.of(1, 5, 10, -3, 7);

boolean allPositive = nums.stream()
        .allMatch(n -> n > 0);

System.out.println(allPositive); // false (because of -3)
```

**Explanation**: `allMatch()` returns `true` only if **every** element satisfies the predicate.

---

### Q5. Check if NONE of the elements contain "error"

```java
List<String> logs = List.of("INFO: started", "DEBUG: loaded", "WARN: slow");

boolean noErrors = logs.stream()
        .noneMatch(s -> s.contains("error"));

System.out.println(noErrors); // true
```

**Explanation**: `noneMatch()` is the opposite of `anyMatch()`. Returns `true` only if **zero** elements match the predicate.

---

### Q6. Remove duplicate elements from a list

```java
List<Integer> nums = List.of(1, 2, 2, 3, 4, 4, 5);

List<Integer> unique = nums.stream()
        .distinct()
        .toList();

System.out.println(unique); // [1, 2, 3, 4, 5]
```

**Explanation**: `distinct()` uses `equals()` and `hashCode()` internally to remove duplicates. For custom objects, you **must** override these methods.

---

### Q7. Filter employees with salary > 50000

```java
record Employee(String name, double salary) {}

List<Employee> employees = List.of(
    new Employee("Alice", 60000),
    new Employee("Bob", 45000),
    new Employee("Charlie", 75000)
);

List<Employee> highEarners = employees.stream()
        .filter(e -> e.salary() > 50000)
        .toList();

highEarners.forEach(System.out::println);
// Employee[name=Alice, salary=60000.0]
// Employee[name=Charlie, salary=75000.0]
```

---

### Q8. Filter strings that are NOT null and NOT empty

```java
List<String> data = List.of("hello", "", "world", "  ", "java");

// Note: using Arrays.asList to allow nulls if needed
List<String> filtered = data.stream()
        .filter(s -> s != null && !s.isBlank())
        .toList();

System.out.println(filtered); // [hello, world, java]
```

**Explanation**: `isBlank()` (Java 11+) checks for empty strings AND strings containing only whitespace. This is more thorough than `isEmpty()`.

---

### Q9. Find any element matching a condition (non-deterministic)

```java
List<Integer> nums = List.of(10, 20, 30, 40, 50);

Optional<Integer> any = nums.parallelStream()
        .filter(n -> n > 25)
        .findAny();

any.ifPresent(System.out::println); // Could be 30, 40, or 50
```

**Explanation**: `findAny()` is similar to `findFirst()` but does **not** guarantee order, especially in parallel streams. It's faster in parallel processing.

---

### Q10. Filter a map's entries by value

```java
Map<String, Integer> scores = Map.of("Alice", 90, "Bob", 55, "Charlie", 80, "Dave", 40);

Map<String, Integer> passed = scores.entrySet().stream()
        .filter(e -> e.getValue() >= 60)
        .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue));

System.out.println(passed); // {Alice=90, Charlie=80}
```

---

## 📌 Category 2: Mapping & Transformation (Q11–Q20)

---

### Q11. Convert list of strings to uppercase

```java
List<String> names = List.of("alice", "bob", "charlie");

List<String> upper = names.stream()
        .map(String::toUpperCase)
        .toList();

System.out.println(upper); // [ALICE, BOB, CHARLIE]
```

**Explanation**: `map()` transforms each element using a `Function<T, R>`. The method reference `String::toUpperCase` is equivalent to `s -> s.toUpperCase()`.

---

### Q12. Extract names from a list of objects

```java
record Person(String name, int age) {}

List<Person> people = List.of(
    new Person("Alice", 30),
    new Person("Bob", 25)
);

List<String> names = people.stream()
        .map(Person::name)
        .toList();

System.out.println(names); // [Alice, Bob]
```

---

### Q13. Flatten a list of lists using flatMap

```java
List<List<Integer>> nested = List.of(
    List.of(1, 2, 3),
    List.of(4, 5),
    List.of(6, 7, 8, 9)
);

List<Integer> flat = nested.stream()
        .flatMap(Collection::stream)
        .toList();

System.out.println(flat); // [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

**Explanation**: `flatMap()` is used when each element itself is a stream/collection. It "flattens" all inner streams into a single stream.

```
Before flatMap:  Stream< List<Integer> >
After flatMap:   Stream< Integer >
```

---

### Q14. Convert list of strings to their lengths

```java
List<String> words = List.of("Java", "Stream", "API", "Interview");

List<Integer> lengths = words.stream()
        .map(String::length)
        .toList();

System.out.println(lengths); // [4, 6, 3, 9]
```

---

### Q15. Map an integer list to its squares

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5);

List<Integer> squares = nums.stream()
        .map(n -> n * n)
        .toList();

System.out.println(squares); // [1, 4, 9, 16, 25]
```

---

### Q16. FlatMap — split sentences into individual words

```java
List<String> sentences = List.of("Hello World", "Java Stream API", "FlatMap Example");

List<String> words = sentences.stream()
        .flatMap(s -> Arrays.stream(s.split(" ")))
        .toList();

System.out.println(words); // [Hello, World, Java, Stream, API, FlatMap, Example]
```

---

### Q17. Convert a list of Optional values to a list of present values

```java
List<Optional<String>> optionals = List.of(
    Optional.of("A"),
    Optional.empty(),
    Optional.of("B"),
    Optional.empty(),
    Optional.of("C")
);

List<String> values = optionals.stream()
        .flatMap(Optional::stream) // Java 9+
        .toList();

System.out.println(values); // [A, B, C]
```

**Explanation**: `Optional.stream()` (Java 9+) returns a stream of 0 or 1 element. Combined with `flatMap`, it elegantly filters out empty optionals.

---

### Q18. Map with index — add index to each element

```java
List<String> items = List.of("Apple", "Banana", "Cherry");

List<String> indexed = IntStream.range(0, items.size())
        .mapToObj(i -> i + ": " + items.get(i))
        .toList();

System.out.println(indexed);
// [0: Apple, 1: Banana, 2: Cherry]
```

**Explanation**: Java Streams don't have a built-in `mapWithIndex`. This is the standard workaround using `IntStream.range()`.

---

### Q19. Transform map values

```java
Map<String, Integer> prices = Map.of("Apple", 100, "Banana", 40, "Mango", 150);

// Apply 10% discount to all prices
Map<String, Double> discounted = prices.entrySet().stream()
        .collect(Collectors.toMap(
                Map.Entry::getKey,
                e -> e.getValue() * 0.9
        ));

System.out.println(discounted); // {Mango=135.0, Apple=90.0, Banana=36.0}
```

---

### Q20. Convert a list of objects to a map

```java
record Product(int id, String name) {}

List<Product> products = List.of(
    new Product(1, "Laptop"),
    new Product(2, "Phone"),
    new Product(3, "Tablet")
);

Map<Integer, String> productMap = products.stream()
        .collect(Collectors.toMap(Product::id, Product::name));

System.out.println(productMap); // {1=Laptop, 2=Phone, 3=Tablet}
```

**⚠️ Interview Gotcha**: If there are duplicate keys, `toMap()` throws `IllegalStateException`. Use the merge function overload:
```java
Collectors.toMap(Product::id, Product::name, (v1, v2) -> v1) // keep first
```

---

## 📌 Category 3: Sorting & Comparison (Q21–Q28)

---

### Q21. Sort a list of strings alphabetically

```java
List<String> names = List.of("Charlie", "Alice", "Bob");

List<String> sorted = names.stream()
        .sorted()
        .toList();

System.out.println(sorted); // [Alice, Bob, Charlie]
```

---

### Q22. Sort in reverse order

```java
List<Integer> nums = List.of(5, 3, 8, 1, 9);

List<Integer> desc = nums.stream()
        .sorted(Comparator.reverseOrder())
        .toList();

System.out.println(desc); // [9, 8, 5, 3, 1]
```

---

### Q23. Sort objects by a field

```java
record Employee(String name, double salary) {}

List<Employee> emps = List.of(
    new Employee("Bob", 50000),
    new Employee("Alice", 70000),
    new Employee("Charlie", 55000)
);

List<Employee> sorted = emps.stream()
        .sorted(Comparator.comparingDouble(Employee::salary))
        .toList();

sorted.forEach(System.out::println);
// Bob 50000, Charlie 55000, Alice 70000
```

---

### Q24. Sort by multiple fields (name then salary)

```java
List<Employee> sorted = emps.stream()
        .sorted(Comparator.comparing(Employee::name)
                .thenComparingDouble(Employee::salary))
        .toList();
```

**Explanation**: `thenComparing()` chains a secondary sort when the primary sort values are equal.

---

### Q25. Find the maximum element

```java
List<Integer> nums = List.of(10, 45, 23, 67, 12);

Optional<Integer> max = nums.stream()
        .max(Comparator.naturalOrder());

System.out.println(max.orElse(-1)); // 67
```

---

### Q26. Find employee with highest salary

```java
Optional<Employee> topEarner = emps.stream()
        .max(Comparator.comparingDouble(Employee::salary));

topEarner.ifPresent(e -> System.out.println(e.name())); // Alice
```

---

### Q27. Find the second highest salary

```java
List<Integer> salaries = List.of(50000, 70000, 55000, 80000, 60000);

Optional<Integer> secondHighest = salaries.stream()
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst();

System.out.println(secondHighest.orElse(-1)); // 70000
```

**Explanation**: Sort descending → skip the first (highest) → take the next one. `skip(n)` skips the first `n` elements.

---

### Q28. Find top 3 highest salaries

```java
List<Integer> top3 = salaries.stream()
        .distinct()
        .sorted(Comparator.reverseOrder())
        .limit(3)
        .toList();

System.out.println(top3); // [80000, 70000, 60000]
```

---

## 📌 Category 4: Reduction & Aggregation (Q29–Q38)

---

### Q29. Sum of all elements

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5);

int sum = nums.stream()
        .mapToInt(Integer::intValue)
        .sum();

System.out.println(sum); // 15
```

**Alternative using `reduce()`:**
```java
int sum = nums.stream()
        .reduce(0, Integer::sum);
```

---

### Q30. Average of a list

```java
OptionalDouble avg = nums.stream()
        .mapToInt(Integer::intValue)
        .average();

System.out.println(avg.orElse(0.0)); // 3.0
```

---

### Q31. Count elements matching a condition

```java
long count = nums.stream()
        .filter(n -> n > 3)
        .count();

System.out.println(count); // 2
```

---

### Q32. Concatenate strings with a delimiter

```java
List<String> words = List.of("Java", "Stream", "API");

String result = words.stream()
        .collect(Collectors.joining(", "));

System.out.println(result); // Java, Stream, API

// With prefix and suffix
String wrapped = words.stream()
        .collect(Collectors.joining(" | ", "[", "]"));

System.out.println(wrapped); // [Java | Stream | API]
```

---

### Q33. Get summary statistics

```java
List<Integer> nums = List.of(10, 20, 30, 40, 50);

IntSummaryStatistics stats = nums.stream()
        .mapToInt(Integer::intValue)
        .summaryStatistics();

System.out.println("Count: " + stats.getCount());     // 5
System.out.println("Sum: " + stats.getSum());           // 150
System.out.println("Min: " + stats.getMin());           // 10
System.out.println("Max: " + stats.getMax());           // 50
System.out.println("Average: " + stats.getAverage());   // 30.0
```

---

### Q34. Product of all elements using reduce

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5);

int product = nums.stream()
        .reduce(1, (a, b) -> a * b);

System.out.println(product); // 120
```

**Explanation**: `reduce(identity, accumulator)` works like a rolling operation:
```
Step 1: 1 * 1 = 1
Step 2: 1 * 2 = 2
Step 3: 2 * 3 = 6
Step 4: 6 * 4 = 24
Step 5: 24 * 5 = 120
```

---

### Q35. Find the longest string

```java
List<String> words = List.of("Java", "Streams", "Interview", "API");

Optional<String> longest = words.stream()
        .max(Comparator.comparingInt(String::length));

System.out.println(longest.orElse("")); // Interview
```

---

### Q36. Group elements by a property

```java
record Employee(String name, String department) {}

List<Employee> emps = List.of(
    new Employee("Alice", "Engineering"),
    new Employee("Bob", "HR"),
    new Employee("Charlie", "Engineering"),
    new Employee("Dave", "HR"),
    new Employee("Eve", "Finance")
);

Map<String, List<Employee>> byDept = emps.stream()
        .collect(Collectors.groupingBy(Employee::department));

byDept.forEach((dept, list) ->
    System.out.println(dept + ": " + list));
```

---

### Q37. Partition elements into two groups (true/false)

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

Map<Boolean, List<Integer>> partitioned = nums.stream()
        .collect(Collectors.partitioningBy(n -> n % 2 == 0));

System.out.println("Even: " + partitioned.get(true));  // [2, 4, 6, 8, 10]
System.out.println("Odd: " + partitioned.get(false));   // [1, 3, 5, 7, 9]
```

**Explanation**: `partitioningBy()` is a special case of `groupingBy()` that always produces exactly two groups: `true` and `false`.

---

### Q38. Count elements per group

```java
Map<String, Long> countByDept = emps.stream()
        .collect(Collectors.groupingBy(Employee::department, Collectors.counting()));

System.out.println(countByDept); // {HR=2, Engineering=2, Finance=1}
```

---

## 📌 Category 5: Advanced & Tricky Questions (Q39–Q50)

---

### Q39. Find duplicate elements in a list

```java
List<Integer> nums = List.of(1, 2, 3, 2, 4, 5, 3, 6);

Set<Integer> seen = new HashSet<>();
List<Integer> duplicates = nums.stream()
        .filter(n -> !seen.add(n)) // Set.add() returns false for duplicates
        .distinct()
        .toList();

System.out.println(duplicates); // [2, 3]
```

**⚠️ Interview Note**: Using external mutable state (`seen`) inside a stream is a code smell. A cleaner approach:
```java
List<Integer> duplicates = nums.stream()
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()))
        .entrySet().stream()
        .filter(e -> e.getValue() > 1)
        .map(Map.Entry::getKey)
        .toList();
```

---

### Q40. Find frequency of each character in a string

```java
String input = "programming";

Map<Character, Long> freq = input.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

System.out.println(freq);
// {p=1, r=2, o=1, g=2, a=1, m=2, i=1, n=1}
```

---

### Q41. Find the first non-repeated character in a string

```java
String input = "aabbcdeeff";

Optional<Character> firstUnique = input.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(Function.identity(),
                LinkedHashMap::new, Collectors.counting())) // preserve insertion order
        .entrySet().stream()
        .filter(e -> e.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst();

System.out.println(firstUnique.orElse('\0')); // c
```

**Explanation**: Using `LinkedHashMap::new` as the map factory preserves insertion order, so `findFirst()` gives us the truly first non-repeated character.

---

### Q42. Convert a list to an unmodifiable map with grouping

```java
record Transaction(String type, double amount) {}

List<Transaction> txns = List.of(
    new Transaction("CREDIT", 500),
    new Transaction("DEBIT", 200),
    new Transaction("CREDIT", 300),
    new Transaction("DEBIT", 100)
);

Map<String, Double> totalByType = txns.stream()
        .collect(Collectors.groupingBy(
                Transaction::type,
                Collectors.summingDouble(Transaction::amount)))
        .entrySet().stream()
        .collect(Collectors.toUnmodifiableMap(
                Map.Entry::getKey,
                Map.Entry::getValue));

System.out.println(totalByType); // {CREDIT=800.0, DEBIT=300.0}
```

---

### Q43. Custom collector — comma-separated uppercase string

```java
List<String> names = List.of("alice", "bob", "charlie");

String result = names.stream()
        .map(String::toUpperCase)
        .collect(Collectors.joining(", "));

System.out.println(result); // ALICE, BOB, CHARLIE
```

---

### Q44. Parallel stream — sum of squares of large list

```java
long sum = IntStream.rangeClosed(1, 1_000_000)
        .parallel()
        .mapToLong(n -> (long) n * n)
        .sum();

System.out.println(sum); // 333333833333500000
```

**⚠️ Interview Tip**: Parallel streams are NOT always faster. They add overhead of splitting, thread management and merging. Use them only for:
- Large datasets (10,000+ elements ideally)
- CPU-intensive operations
- Stateless, non-interfering operations

---

### Q45. teeing collector — find min and max simultaneously

```java
// Java 12+
List<Integer> nums = List.of(5, 12, 3, 8, 25, 1);

var result = nums.stream()
        .collect(Collectors.teeing(
                Collectors.minBy(Comparator.naturalOrder()),
                Collectors.maxBy(Comparator.naturalOrder()),
                (min, max) -> "Min=" + min.orElse(0) + ", Max=" + max.orElse(0)
        ));

System.out.println(result); // Min=1, Max=25
```

**Explanation**: `Collectors.teeing()` (Java 12+) applies two collectors simultaneously and merges the results. Very powerful for computing multiple aggregations in a single pass.

---

### Q46. Infinite stream — generate first 10 Fibonacci numbers

```java
Stream.iterate(new long[]{0, 1}, f -> new long[]{f[1], f[0] + f[1]})
        .limit(10)
        .map(f -> f[0])
        .forEach(System.out::println);
// 0, 1, 1, 2, 3, 5, 8, 13, 21, 34
```

**Explanation**: `Stream.iterate()` creates an infinite stream. The seed is `{0, 1}` and each step takes `{a, b}` → `{b, a+b}`. `limit(10)` makes it finite.

---

### Q47. Collect to a downstream map of lists with transformation

```java
record Student(String grade, String name) {}

List<Student> students = List.of(
    new Student("A", "Alice"),
    new Student("B", "Bob"),
    new Student("A", "Charlie"),
    new Student("C", "Dave"),
    new Student("B", "Eve")
);

Map<String, List<String>> namesByGrade = students.stream()
        .collect(Collectors.groupingBy(
                Student::grade,
                Collectors.mapping(Student::name, Collectors.toList())
        ));

System.out.println(namesByGrade);
// {A=[Alice, Charlie], B=[Bob, Eve], C=[Dave]}
```

**Explanation**: `Collectors.mapping()` is a downstream collector that transforms the grouped elements before collecting them. Here we map `Student` → `String name` for each group.

---

### Q48. Sliding window / chunking a list

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
int chunkSize = 3;

List<List<Integer>> chunks = IntStream.range(0, (nums.size() + chunkSize - 1) / chunkSize)
        .mapToObj(i -> nums.subList(i * chunkSize, Math.min((i + 1) * chunkSize, nums.size())))
        .toList();

System.out.println(chunks); // [[1, 2, 3], [4, 5, 6], [7, 8, 9], [10]]
```

---

### Q49. Complex: Payment transaction analysis (real-world)

```java
record Payment(String merchant, String status, double amount, LocalDate date) {}

List<Payment> payments = List.of(
    new Payment("Amazon", "SUCCESS", 250.0, LocalDate.of(2025, 1, 15)),
    new Payment("Flipkart", "FAILED", 100.0, LocalDate.of(2025, 1, 20)),
    new Payment("Amazon", "SUCCESS", 300.0, LocalDate.of(2025, 2, 10)),
    new Payment("Swiggy", "SUCCESS", 50.0, LocalDate.of(2025, 2, 15)),
    new Payment("Amazon", "REFUND", 250.0, LocalDate.of(2025, 2, 20)),
    new Payment("Flipkart", "SUCCESS", 450.0, LocalDate.of(2025, 3, 1))
);

// Task: For each merchant, find total successful payments
Map<String, Double> successByMerchant = payments.stream()
        .filter(p -> "SUCCESS".equals(p.status()))
        .collect(Collectors.groupingBy(
                Payment::merchant,
                Collectors.summingDouble(Payment::amount)
        ));

System.out.println(successByMerchant);
// {Amazon=550.0, Flipkart=450.0, Swiggy=50.0}

// Task: Find month with highest transaction volume
Map<Month, Long> txnByMonth = payments.stream()
        .collect(Collectors.groupingBy(
                p -> p.date().getMonth(),
                Collectors.counting()
        ));

Optional<Map.Entry<Month, Long>> busiestMonth = txnByMonth.entrySet().stream()
        .max(Map.Entry.comparingByValue());

busiestMonth.ifPresent(e ->
    System.out.println("Busiest: " + e.getKey() + " (" + e.getValue() + " txns)"));
// Busiest: FEBRUARY (3 txns)
```

---

### Q50. Compose multiple stream operations — full pipeline (E-commerce analytics)

```java
record Order(int id, String customer, String product, 
             double price, int quantity, String status) {}

List<Order> orders = List.of(
    new Order(1, "Alice",   "Laptop",    75000, 1, "DELIVERED"),
    new Order(2, "Bob",     "Phone",     25000, 2, "DELIVERED"),
    new Order(3, "Alice",   "Headphone",  2000, 3, "CANCELLED"),
    new Order(4, "Charlie", "Laptop",    75000, 1, "DELIVERED"),
    new Order(5, "Bob",     "Tablet",    30000, 1, "RETURNED"),
    new Order(6, "Alice",   "Phone",     25000, 1, "DELIVERED"),
    new Order(7, "Dave",    "Laptop",    75000, 2, "DELIVERED"),
    new Order(8, "Charlie", "Headphone",  2000, 5, "DELIVERED")
);

// 1. Total revenue from delivered orders
double totalRevenue = orders.stream()
        .filter(o -> "DELIVERED".equals(o.status()))
        .mapToDouble(o -> o.price() * o.quantity())
        .sum();
System.out.println("Total Revenue: ₹" + totalRevenue);
// Total Revenue: ₹385000.0

// 2. Revenue per customer (only delivered)
Map<String, Double> revenueByCustomer = orders.stream()
        .filter(o -> "DELIVERED".equals(o.status()))
        .collect(Collectors.groupingBy(
                Order::customer,
                Collectors.summingDouble(o -> o.price() * o.quantity())
        ));
System.out.println("Revenue by Customer: " + revenueByCustomer);
// {Alice=100000.0, Bob=50000.0, Charlie=85000.0, Dave=150000.0}

// 3. Top spending customer
revenueByCustomer.entrySet().stream()
        .max(Map.Entry.comparingByValue())
        .ifPresent(e -> System.out.println("Top Customer: " + e.getKey() + " = ₹" + e.getValue()));
// Top Customer: Dave = ₹150000.0

// 4. Most popular product by quantity sold (delivered only)
Map<String, Integer> qtyByProduct = orders.stream()
        .filter(o -> "DELIVERED".equals(o.status()))
        .collect(Collectors.groupingBy(
                Order::product,
                Collectors.summingInt(Order::quantity)
        ));
qtyByProduct.entrySet().stream()
        .max(Map.Entry.comparingByValue())
        .ifPresent(e -> System.out.println("Most Popular: " + e.getKey() + " (" + e.getValue() + " units)"));
// Most Popular: Headphone (5 units)

// 5. Cancellation rate
long totalOrders = orders.size();
long cancelledOrders = orders.stream()
        .filter(o -> "CANCELLED".equals(o.status()) || "RETURNED".equals(o.status()))
        .count();
System.out.printf("Cancellation Rate: %.1f%%%n", (cancelledOrders * 100.0 / totalOrders));
// Cancellation Rate: 25.0%
```

**Explanation**: This kind of real-world, end-to-end analysis using streams is very commonly asked in senior interviews. It tests your ability to chain `filter`, `map`, `groupingBy`, `summingDouble`, and aggregation operations.

---

## 🧠 Quick Reference Cheat Sheet

| Operation | Type | Description |
|---|---|---|
| `filter()` | Intermediate | Keep elements matching predicate |
| `map()` | Intermediate | Transform elements |
| `flatMap()` | Intermediate | Flatten nested streams |
| `distinct()` | Intermediate | Remove duplicates |
| `sorted()` | Intermediate | Sort elements |
| `limit(n)` | Intermediate | Take first n elements |
| `skip(n)` | Intermediate | Skip first n elements |
| `peek()` | Intermediate | Debug/inspect without modifying |
| `forEach()` | Terminal | Perform action on each element |
| `collect()` | Terminal | Accumulate into collection |
| `reduce()` | Terminal | Combine elements to single value |
| `count()` | Terminal | Count elements |
| `findFirst()` | Terminal | First matching element |
| `findAny()` | Terminal | Any matching element |
| `anyMatch()` | Terminal | At least one matches? |
| `allMatch()` | Terminal | All match? |
| `noneMatch()` | Terminal | None match? |
| `min()` / `max()` | Terminal | Find min/max |
| `toArray()` | Terminal | Convert to array |
| `toList()` | Terminal | Convert to list (Java 16+) |

---

> **💡 Pro Tips for Interview:**
> 1. Always mention **lazy evaluation** — intermediate operations don't execute until a terminal operation is called.
> 2. Know the difference between `map()` and `flatMap()` — this is asked in every interview.
> 3. Understand when to use `reduce()` vs `collect()`.
> 4. Never use parallel streams with shared mutable state.
> 5. `Collectors.toMap()` throws on duplicate keys — always mention the merge function.
