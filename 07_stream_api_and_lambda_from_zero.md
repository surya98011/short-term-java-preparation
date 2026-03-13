# 🌊 Stream API & Lambda Expressions — From Zero to Hero

> **For**: Someone who has NEVER used Streams or Lambdas before  
> **Style**: Explained like you're in 5th grade 🎒  
> **Approach**: Story → Analogy → Code → Practice → Real-World

---

# 🧱 PART 1: LAMBDA EXPRESSIONS (The Foundation)

Before you can learn Streams, you MUST understand Lambdas. Streams use Lambdas everywhere.

---

## Chapter 1: What is a Lambda? (The Pizza Analogy 🍕)

### The Problem: Too Much Writing!

Imagine you want to tell your friend to do ONE simple thing — "say hello". But instead of just saying "say hello", you have to write a whole letter:

```
Dear Friend,                              ← unnecessary
Your name is: GreetingPerson              ← unnecessary
Your job is:                              ← unnecessary
    Step 1: Say "Hello!"                  ← THIS is the only useful part
Sincerely,                                ← unnecessary
The End.                                  ← unnecessary
```

That's what Java code looked like BEFORE lambdas:

```java
// Before Lambdas (Java 7 and earlier)
// Just to print "Hello!", you had to write ALL of this:

Runnable greeter = new Runnable() {       // ← unnecessary wrapping
    @Override                              // ← unnecessary annotation
    public void run() {                    // ← unnecessary method declaration
        System.out.println("Hello!");      // ← THIS is the only useful line
    }                                      // ← unnecessary closing brace
};                                         // ← unnecessary semicolon

greeter.run(); // prints: Hello!
```

**That's 7 lines for ONE line of work!** 😩

### The Solution: Lambda! ✨

A Lambda is like a **shortcut note**. Instead of a whole letter, you just write:

```java
// After Lambdas (Java 8+)
Runnable greeter = () -> System.out.println("Hello!");

greeter.run(); // prints: Hello!
```

**ONE LINE!** Same result. No extra noise.

### The Lambda Arrow `->` Explained

Think of `->` as the word **"do"** or **"then"**:

```
()           ->        System.out.println("Hello!")
^^^          ^^^^      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
"With no     "do"      "this thing"
 inputs"
```

It reads as: **"With no inputs, DO this thing."**

---

## Chapter 2: Lambda Syntax — The 4 Forms

Think of Lambda like ordering food. Sometimes you tell exactly what you want, sometimes you just point at the menu:

### Form 1: No input, one action
```java
// "With nothing, just say Hello"
Runnable r = () -> System.out.println("Hello");
//            ^^    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//         no input        what to do
```

**Real-world**: A button click — "When clicked, do this."

### Form 2: One input, one action
```java
// "Given a name, print it"
Consumer<String> printer = name -> System.out.println(name);
//                         ^^^^    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                       one input       what to do with it

printer.accept("Surya"); // prints: Surya
```

**Note**: When there's only ONE input, you DON'T need parentheses `()`.

### Form 3: Two inputs, return something
```java
// "Given two numbers, add them"
BiFunction<Integer, Integer, Integer> adder = (a, b) -> a + b;
//                                            ^^^^^^    ^^^^^
//                                          two inputs  result

int result = adder.apply(5, 3); // result = 8
```

**Note**: When there are TWO or more inputs, you NEED parentheses `()`.

### Form 4: Multi-line body (use curly braces `{}`)
```java
// "Given a number, check if it's even, do some work, and return result"
Function<Integer, String> checker = number -> {
    if (number % 2 == 0) {
        return number + " is EVEN";
    } else {
        return number + " is ODD";
    }
};

System.out.println(checker.apply(4)); // "4 is EVEN"
System.out.println(checker.apply(7)); // "7 is ODD"
```

**Note**: When the body has MORE than one line, you MUST use `{}` and `return`.

### Quick Reference Card:
```
┌───────────────────────────────────────────────────────────┐
│                  LAMBDA SYNTAX RULES                       │
│                                                            │
│  () -> expression           // no input                    │
│  x -> expression            // one input (no parentheses)  │
│  (x, y) -> expression       // two+ inputs (need parens)   │
│  x -> { statements; }       // multi-line (need braces)    │
│                                                            │
│  Arrow -> means "DO" or "THEN"                             │
└───────────────────────────────────────────────────────────┘
```

---

## Chapter 3: Functional Interfaces — Lambda's Home

A Lambda needs a "home" to live in. That home is called a **Functional Interface**.

### What is a Functional Interface?

An interface with **exactly ONE abstract method**. That's it.

```java
@FunctionalInterface        // optional but recommended annotation
interface Greeting {
    void sayHello(String name);  // exactly ONE abstract method
}
```

Think of it like a **plug socket** 🔌:
- The socket (Functional Interface) has ONE hole
- The plug (Lambda) fits into that ONE hole
- You can plug in different lambdas — all that matters is they fit the shape

```java
// The "socket" (interface)
@FunctionalInterface
interface MathOperation {
    int operate(int a, int b);  // takes 2 ints, returns 1 int
}

// Different "plugs" (lambdas) that fit the same socket:
MathOperation addition       = (a, b) -> a + b;
MathOperation subtraction    = (a, b) -> a - b;
MathOperation multiplication = (a, b) -> a * b;

System.out.println(addition.operate(10, 5));       // 15
System.out.println(subtraction.operate(10, 5));     // 5
System.out.println(multiplication.operate(10, 5));  // 50
```

### Java's Built-in Functional Interfaces (The Ready-Made Sockets)

Java gives you pre-made interfaces so you DON'T have to create your own. Here are the **Big 4**:

```
┌──────────────────────────────────────────────────────────────────┐
│                   THE BIG 4 FUNCTIONAL INTERFACES                │
│                                                                   │
│  1. Predicate<T>      → Takes T, returns true/false (testing)    │
│     boolean test(T t)                                             │
│     Example: number -> number > 10                                │
│                                                                   │
│  2. Function<T, R>    → Takes T, returns R (transforming)        │
│     R apply(T t)                                                  │
│     Example: name -> name.toUpperCase()                           │
│                                                                   │
│  3. Consumer<T>       → Takes T, returns nothing (using)         │
│     void accept(T t)                                              │
│     Example: message -> System.out.println(message)               │
│                                                                   │
│  4. Supplier<T>       → Takes nothing, returns T (creating)      │
│     T get()                                                       │
│     Example: () -> new ArrayList<>()                              │
└──────────────────────────────────────────────────────────────────┘
```

### Memory Trick: P-F-C-S (Pizza-Fries-Coke-Shake 🍕🍟🥤🥤)

| Interface | Think of it as... | Input → Output | Example |
|---|---|---|---|
| **P**redicate | A **P**olice officer checking your ID | T → boolean | Is this person over 18? |
| **F**unction | A **F**actory machine | T → R | Convert raw material to product |
| **C**onsumer | A **C**ustomer eating food | T → void | Eat the pizza (no output) |
| **S**upplier | A **S**hop selling items | void → T | Give me a new pizza |

### Practice Examples:

```java
// 1. Predicate — Is this number positive?
Predicate<Integer> isPositive = num -> num > 0;
System.out.println(isPositive.test(5));   // true
System.out.println(isPositive.test(-3));  // false

// 2. Function — Convert name to its length
Function<String, Integer> nameLength = name -> name.length();
System.out.println(nameLength.apply("Surya"));  // 5

// 3. Consumer — Just print something
Consumer<String> shout = msg -> System.out.println("📢 " + msg);
shout.accept("Hello World!");  // 📢 Hello World!

// 4. Supplier — Create a random number
Supplier<Double> randomNumber = () -> Math.random();
System.out.println(randomNumber.get());  // 0.7342... (random)
```

---

## Chapter 4: Method References — The Ultimate Shortcut

If a lambda just calls an existing method, you can make it even shorter with `::`.

Think of `::` as saying **"use THAT method"** 👈

```java
// Lambda way:
Consumer<String> printer = s -> System.out.println(s);

// Method reference way (even shorter!):
Consumer<String> printer = System.out::println;
//                         ^^^^^^^^^^^^^^^^^^^^^^^^
//                   "Use System.out's println method"
```

### 4 Types of Method References:

```java
// 1. Static method → ClassName::staticMethod
Function<String, Integer> parser = Integer::parseInt;
//  Same as: s -> Integer.parseInt(s)
System.out.println(parser.apply("42")); // 42

// 2. Instance method (on a specific object) → object::method
String greeting = "Hello, World!";
Supplier<String> upperCase = greeting::toUpperCase;
//  Same as: () -> greeting.toUpperCase()
System.out.println(upperCase.get()); // HELLO, WORLD!

// 3. Instance method (on parameter) → ClassName::instanceMethod
Function<String, String> toUpper = String::toUpperCase;
//  Same as: s -> s.toUpperCase()
System.out.println(toUpper.apply("hello")); // HELLO

// 4. Constructor → ClassName::new
Supplier<ArrayList<String>> listMaker = ArrayList::new;
//  Same as: () -> new ArrayList<>()
List<String> newList = listMaker.get(); // creates a new empty ArrayList
```

### When to use `::` vs `->`:

```
Use :: when your lambda JUST CALLS one method with the same parameters:
  ✅ s -> System.out.println(s)   →   System.out::println
  ✅ s -> s.toUpperCase()         →   String::toUpperCase
  ✅ s -> Integer.parseInt(s)     →   Integer::parseInt

Use -> when you do ANYTHING extra:
  ❌ s -> System.out.println("Name: " + s)   →  Cannot use ::
  ❌ s -> s.length() > 5                       →  Cannot use ::
```

---

## Chapter 5: Lambda Practice Problems (Do These!)

### Problem 1: Sort a list of names by length
```java
List<String> names = new ArrayList<>(List.of("Charlie", "Bob", "Alice", "Dave"));

// Without lambda (ugly!)
names.sort(new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
});

// With lambda (nice!)
names.sort((a, b) -> Integer.compare(a.length(), b.length()));

// With method reference + Comparator helper (nicest!)
names.sort(Comparator.comparingInt(String::length));

System.out.println(names); // [Bob, Dave, Alice, Charlie]
```

### Problem 2: Create a reusable validator
```java
@FunctionalInterface
interface Validator<T> {
    boolean validate(T input);
}

// Different validators using the SAME interface:
Validator<String> notEmpty = s -> s != null && !s.isEmpty();
Validator<Integer> isAdult = age -> age >= 18;
Validator<String> isEmail = s -> s != null && s.contains("@");

System.out.println(notEmpty.validate("Hello"));  // true
System.out.println(notEmpty.validate(""));        // false
System.out.println(isAdult.validate(25));          // true
System.out.println(isEmail.validate("a@b.com"));  // true
```

### Problem 3: Chain Predicates (combining conditions)
```java
Predicate<Integer> isEven = n -> n % 2 == 0;
Predicate<Integer> isPositive = n -> n > 0;
Predicate<Integer> isSmall = n -> n < 100;

// Combine them!
Predicate<Integer> isEvenPositiveAndSmall = isEven.and(isPositive).and(isSmall);

System.out.println(isEvenPositiveAndSmall.test(42));   // true  (even + positive + < 100)
System.out.println(isEvenPositiveAndSmall.test(-4));    // false (not positive)
System.out.println(isEvenPositiveAndSmall.test(200));   // false (not < 100)

// Negate
Predicate<Integer> isOdd = isEven.negate();
System.out.println(isOdd.test(5)); // true

// OR
Predicate<Integer> isEvenOrNegative = isEven.or(n -> n < 0);
System.out.println(isEvenOrNegative.test(-5)); // true (negative)
System.out.println(isEvenOrNegative.test(4));  // true (even)
```

---

# 🌊 PART 2: STREAM API (The Main Course)

Now that you understand Lambdas, let's learn Streams!

---

## Chapter 6: What is a Stream? (The Factory Assembly Line 🏭)

### The Analogy

Imagine a **toy factory** assembly line:

```
                    THE FACTORY ASSEMBLY LINE

  Raw Materials     Station 1      Station 2      Station 3      Final Product
  (All toys)        (Quality       (Paint          (Pack the      (Boxed toys
                     check –        only the        good ones)      ready!)
                     remove         good ones                     
                     broken ones)   blue)                         

  🧸🧸💀🧸💀🧸   →  🧸🧸🧸🧸    →  🔵🔵🔵🔵   →  📦📦📦📦   →   Done!
  
  SOURCE          → FILTER       → MAP           → COLLECT      →  RESULT
```

**That's exactly what a Stream does!**

```java
List<String> toys = List.of("Bear", "Broken-Car", "Doll", "Broken-Train", "Robot");

List<String> result = toys.stream()                    // RAW MATERIALS (source)
    .filter(toy -> !toy.startsWith("Broken"))          // STATION 1: remove broken
    .map(toy -> toy.toUpperCase())                     // STATION 2: transform
    .collect(Collectors.toList());                     // STATION 3: pack into box

System.out.println(result); // [BEAR, DOLL, ROBOT]
```

### Stream = Source + Operations + Terminal

```
┌──────────────────────────────────────────────────────────────┐
│                     HOW A STREAM WORKS                        │
│                                                               │
│  1. SOURCE       →  Where data comes from                    │
│                     list.stream(), Arrays.stream(), etc.      │
│                                                               │
│  2. OPERATIONS   →  What to do with data (can chain many!)   │
│     (Intermediate)  .filter(), .map(), .sorted(), .distinct() │
│                     ⚡ LAZY — nothing happens until step 3!   │
│                                                               │
│  3. TERMINAL     →  Triggers everything, produces result     │
│                     .collect(), .forEach(), .count(), .sum()  │
│                     🏁 Stream is DEAD after this!             │
└──────────────────────────────────────────────────────────────┘
```

### The LAZINESS Superpower

Streams are **lazy** — they do NOTHING until you call a terminal operation!

```java
// This does NOTHING yet! No filtering happens!
Stream<String> stream = toys.stream()
    .filter(toy -> {
        System.out.println("Checking: " + toy);  // This WON'T print yet!
        return !toy.startsWith("Broken");
    });

System.out.println("Stream created, but nothing happened yet!");

// NOW it works — .collect() triggers everything!
List<String> result = stream.collect(Collectors.toList());
// Now "Checking: ..." prints for each element
```

**Why laziness is good**: If you only need the first 2 results out of a million items, Java won't process all million — it stops after finding 2!

---

## Chapter 7: Creating Streams — 6 Ways

```java
// 1. From a List (most common)
List<String> names = List.of("Alice", "Bob", "Charlie");
Stream<String> s1 = names.stream();

// 2. From an Array
String[] arr = {"Apple", "Banana", "Cherry"};
Stream<String> s2 = Arrays.stream(arr);

// 3. Using Stream.of()
Stream<String> s3 = Stream.of("One", "Two", "Three");

// 4. Using Stream.generate() — infinite stream!
Stream<Double> randoms = Stream.generate(Math::random);  // ♾️ never ends!
// MUST use .limit() or it runs forever:
randoms.limit(5).forEach(System.out::println);  // 5 random numbers

// 5. Using Stream.iterate() — like a for-loop
Stream<Integer> counting = Stream.iterate(1, n -> n + 1);  // 1, 2, 3, 4, ...
counting.limit(5).forEach(System.out::println);  // 1 2 3 4 5

// 6. From a String's characters
"Hello".chars()                    // IntStream of Unicode values
    .mapToObj(c -> (char) c)       // convert to characters
    .forEach(System.out::println); // H e l l o
```

---

## Chapter 8: Intermediate Operations — The Processing Stations

These are the operations that transform your data. You can chain as many as you want!

### 8.1 `filter()` — Keep only matching items

**What it does**: Like a **security guard** — only lets in elements that pass the test.

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Keep only even numbers
List<Integer> evens = numbers.stream()
    .filter(n -> n % 2 == 0)   // predicate: is it even?
    .toList();
System.out.println(evens); // [2, 4, 6, 8, 10]

// Keep only names starting with "A"
List<String> names = List.of("Alice", "Bob", "Andrew", "Charlie", "Amy");
List<String> aNames = names.stream()
    .filter(name -> name.startsWith("A"))
    .toList();
System.out.println(aNames); // [Alice, Andrew, Amy]
```

### 8.2 `map()` — Transform each item

**What it does**: Like a **painting station** — takes each item and converts it to something else.

```java
// Convert names to UPPERCASE
List<String> upper = names.stream()
    .map(name -> name.toUpperCase())     // or String::toUpperCase
    .toList();
System.out.println(upper); // [ALICE, BOB, ANDREW, CHARLIE, AMY]

// Get the length of each name
List<Integer> lengths = names.stream()
    .map(String::length)
    .toList();
System.out.println(lengths); // [5, 3, 6, 7, 3]

// Convert numbers to their squares
List<Integer> squares = numbers.stream()
    .map(n -> n * n)
    .toList();
System.out.println(squares); // [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

### 8.3 `flatMap()` — Flatten nested collections

**What it does**: Like **opening all the boxes** and putting everything into ONE big box.

```java
// Problem: You have a list of lists
List<List<String>> departments = List.of(
    List.of("Alice", "Bob"),        // Engineering
    List.of("Charlie", "Dave"),     // HR
    List.of("Eve")                  // Finance
);

// Without flatMap — you get a stream of LISTS (not useful)
// With flatMap — you get a stream of individual NAMES ✅
List<String> allNames = departments.stream()
    .flatMap(dept -> dept.stream())   // or Collection::stream
    .toList();

System.out.println(allNames); // [Alice, Bob, Charlie, Dave, Eve]
```

```
Before flatMap:  [ [A, B], [C, D], [E] ]   ← list of lists
                        ↓ flatMap
After flatMap:   [ A, B, C, D, E ]          ← single flat list
```

### 8.4 `sorted()` — Sort the items

```java
// Natural order (alphabetical for strings, ascending for numbers)
List<String> sorted = names.stream()
    .sorted()
    .toList();
System.out.println(sorted); // [Alice, Amy, Andrew, Bob, Charlie]

// Reverse order
List<Integer> desc = numbers.stream()
    .sorted(Comparator.reverseOrder())
    .toList();
System.out.println(desc); // [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

// Sort by name length
List<String> byLength = names.stream()
    .sorted(Comparator.comparingInt(String::length))
    .toList();
System.out.println(byLength); // [Bob, Amy, Alice, Andrew, Charlie]
```

### 8.5 `distinct()` — Remove duplicates

```java
List<Integer> nums = List.of(1, 2, 2, 3, 3, 3, 4, 4, 5);
List<Integer> unique = nums.stream()
    .distinct()
    .toList();
System.out.println(unique); // [1, 2, 3, 4, 5]
```

### 8.6 `limit()` and `skip()` — Pagination

```java
List<Integer> all = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// Take first 3
List<Integer> first3 = all.stream().limit(3).toList();
System.out.println(first3); // [1, 2, 3]

// Skip first 3
List<Integer> after3 = all.stream().skip(3).toList();
System.out.println(after3); // [4, 5, 6, 7, 8, 9, 10]

// Pagination: Page 2, Size 3 (items 4, 5, 6)
int page = 2, size = 3;
List<Integer> page2 = all.stream()
    .skip((page - 1) * size)   // skip first page
    .limit(size)                // take page-size items
    .toList();
System.out.println(page2); // [4, 5, 6]
```

### 8.7 `peek()` — Debug/inspect without changing

```java
List<String> result = names.stream()
    .filter(n -> n.length() > 3)
    .peek(n -> System.out.println("After filter: " + n))  // just for debugging
    .map(String::toUpperCase)
    .peek(n -> System.out.println("After map: " + n))
    .toList();
```

### Complete Intermediate Operations Cheat Sheet:

```
┌───────────────────────────────────────────────────────────────┐
│            INTERMEDIATE OPERATIONS (return a Stream)           │
│                                                                │
│  filter(predicate)     → Keep items that pass the test        │
│  map(function)         → Transform each item                   │
│  flatMap(function)     → Flatten nested items                  │
│  sorted()              → Sort naturally                        │
│  sorted(comparator)    → Sort with custom order                │
│  distinct()            → Remove duplicates                     │
│  limit(n)              → Take first n items                    │
│  skip(n)               → Skip first n items                    │
│  peek(consumer)        → Look at items (for debugging)         │
│  mapToInt/Long/Double  → Convert to primitive stream           │
│                                                                │
│  ⚡ ALL are LAZY — nothing happens until terminal op!          │
└───────────────────────────────────────────────────────────────┘
```

---

## Chapter 9: Terminal Operations — Get the Result!

Terminal operations TRIGGER the stream to process and produce a result. After a terminal operation, the stream is **done** — you can't reuse it.

### 9.1 `collect()` — Gather into a collection

```java
// Collect into a List
List<String> list = names.stream()
    .filter(n -> n.length() > 3)
    .collect(Collectors.toList());

// Shortcut (Java 16+)
List<String> list2 = names.stream()
    .filter(n -> n.length() > 3)
    .toList();  // returns unmodifiable list

// Collect into a Set (no duplicates)
Set<String> set = names.stream()
    .collect(Collectors.toSet());

// Collect into a Map
Map<String, Integer> nameToLength = names.stream()
    .collect(Collectors.toMap(
        name -> name,            // key: the name itself
        name -> name.length()    // value: the length
    ));
System.out.println(nameToLength); // {Alice=5, Bob=3, ...}

// Join strings
String joined = names.stream()
    .collect(Collectors.joining(", "));
System.out.println(joined); // Alice, Bob, Andrew, Charlie, Amy

// Join with prefix and suffix
String fancy = names.stream()
    .collect(Collectors.joining(" | ", "[", "]"));
System.out.println(fancy); // [Alice | Bob | Andrew | Charlie | Amy]
```

### 9.2 `forEach()` — Do something with each item

```java
names.stream()
    .filter(n -> n.startsWith("A"))
    .forEach(n -> System.out.println("Hello, " + n + "!"));
// Hello, Alice!
// Hello, Andrew!
// Hello, Amy!
```

**⚠️ Warning**: `forEach` returns void — you can't chain anything after it.

### 9.3 `count()` — How many items?

```java
long count = names.stream()
    .filter(n -> n.length() > 3)
    .count();
System.out.println(count); // 3 (Alice, Andrew, Charlie)
```

### 9.4 `findFirst()` and `findAny()` — Get one item

```java
Optional<String> first = names.stream()
    .filter(n -> n.startsWith("A"))
    .findFirst();  // gets the FIRST match

first.ifPresent(System.out::println); // Alice

// If no match found:
Optional<String> noMatch = names.stream()
    .filter(n -> n.startsWith("Z"))
    .findFirst();
System.out.println(noMatch.isPresent()); // false
System.out.println(noMatch.orElse("Nobody found")); // Nobody found
```

### 9.5 `anyMatch()`, `allMatch()`, `noneMatch()` — Boolean checks

```java
List<Integer> nums = List.of(2, 4, 6, 8, 10);

boolean anyOdd = nums.stream().anyMatch(n -> n % 2 != 0);
System.out.println("Any odd? " + anyOdd);   // false

boolean allEven = nums.stream().allMatch(n -> n % 2 == 0);
System.out.println("All even? " + allEven); // true

boolean noneNegative = nums.stream().noneMatch(n -> n < 0);
System.out.println("None negative? " + noneNegative); // true
```

### 9.6 `reduce()` — Combine all items into one

**What it does**: Like a **snowball** rolling downhill, getting bigger with each element.

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5);

// Sum all numbers: 1 + 2 + 3 + 4 + 5 = 15
int sum = nums.stream()
    .reduce(0, (a, b) -> a + b);
//         ^   ^^^^^^^^^^^^^^^^^
//     start   how to combine
//     value   two elements

System.out.println(sum); // 15

// How reduce works step by step:
// Step 1: 0 + 1 = 1
// Step 2: 1 + 2 = 3
// Step 3: 3 + 3 = 6
// Step 4: 6 + 4 = 10
// Step 5: 10 + 5 = 15

// Find the longest name
Optional<String> longest = names.stream()
    .reduce((a, b) -> a.length() >= b.length() ? a : b);
System.out.println(longest.orElse("")); // Charlie

// String concatenation
String allNames = names.stream()
    .reduce("", (a, b) -> a + " " + b);
System.out.println(allNames.trim()); // Alice Bob Andrew Charlie Amy
```

### 9.7 `min()` and `max()`

```java
Optional<Integer> min = nums.stream().min(Comparator.naturalOrder());
Optional<Integer> max = nums.stream().max(Comparator.naturalOrder());

System.out.println("Min: " + min.orElse(0)); // 1
System.out.println("Max: " + max.orElse(0)); // 5
```

### Terminal Operations Cheat Sheet:

```
┌───────────────────────────────────────────────────────────────┐
│             TERMINAL OPERATIONS (trigger the stream)           │
│                                                                │
│  collect(collector)    → Gather into List/Set/Map              │
│  toList()              → Shortcut for collect to List (16+)    │
│  forEach(consumer)     → Do something with each item           │
│  count()               → Return number of items                │
│  findFirst()           → Get first item (Optional)             │
│  findAny()             → Get any item (Optional)               │
│  anyMatch(predicate)   → Any item matches? (boolean)           │
│  allMatch(predicate)   → All items match? (boolean)            │
│  noneMatch(predicate)  → No items match? (boolean)             │
│  reduce(identity, op)  → Combine all items into one            │
│  min(comparator)       → Smallest item (Optional)              │
│  max(comparator)       → Largest item (Optional)               │
│  sum()                 → Sum (only for IntStream etc.)          │
│  average()             → Average (only for IntStream etc.)     │
│                                                                │
│  🏁 Stream is DEAD after terminal op — cannot reuse!           │
└───────────────────────────────────────────────────────────────┘
```

---

## Chapter 10: Collectors — The Power Tools of collect()

`Collectors` is a utility class full of ready-made collectors. Here are the most important ones:

### 10.1 Grouping — `groupingBy()`

```java
record Employee(String name, String department, double salary) {}

List<Employee> employees = List.of(
    new Employee("Alice", "Engineering", 80000),
    new Employee("Bob", "HR", 60000),
    new Employee("Charlie", "Engineering", 75000),
    new Employee("Dave", "HR", 65000),
    new Employee("Eve", "Finance", 70000)
);

// Group employees by department
Map<String, List<Employee>> byDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department));

// Result:
// Engineering → [Alice, Charlie]
// HR          → [Bob, Dave]
// Finance     → [Eve]

// Count employees per department
Map<String, Long> countByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, Collectors.counting()));
// Engineering → 2, HR → 2, Finance → 1

// Average salary per department
Map<String, Double> avgSalaryByDept = employees.stream()
    .collect(Collectors.groupingBy(
        Employee::department,
        Collectors.averagingDouble(Employee::salary)
    ));
// Engineering → 77500.0, HR → 62500.0, Finance → 70000.0
```

### 10.2 Partitioning — `partitioningBy()`

Split into exactly TWO groups: `true` and `false`.

```java
Map<Boolean, List<Employee>> partitioned = employees.stream()
    .collect(Collectors.partitioningBy(e -> e.salary() > 70000));

System.out.println("High earners: " + partitioned.get(true));
// [Alice(80000), Charlie(75000)]

System.out.println("Others: " + partitioned.get(false));
// [Bob(60000), Dave(65000), Eve(70000)]
```

### 10.3 Statistics — `summarizingInt/Double/Long()`

```java
DoubleSummaryStatistics stats = employees.stream()
    .collect(Collectors.summarizingDouble(Employee::salary));

System.out.println("Count:   " + stats.getCount());    // 5
System.out.println("Sum:     " + stats.getSum());      // 350000.0
System.out.println("Min:     " + stats.getMin());      // 60000.0
System.out.println("Max:     " + stats.getMax());      // 80000.0
System.out.println("Average: " + stats.getAverage());  // 70000.0
```

---

## Chapter 11: Primitive Streams — IntStream, LongStream, DoubleStream

For working with numbers efficiently (avoids boxing/unboxing):

```java
// IntStream — generates a range of numbers
IntStream.range(1, 6)          // 1, 2, 3, 4, 5 (exclusive end)
    .forEach(System.out::println);

IntStream.rangeClosed(1, 5)    // 1, 2, 3, 4, 5 (inclusive end)
    .forEach(System.out::println);

// Sum of 1 to 100
int total = IntStream.rangeClosed(1, 100).sum();
System.out.println(total); // 5050

// Average
OptionalDouble avg = IntStream.of(10, 20, 30, 40, 50).average();
System.out.println(avg.orElse(0)); // 30.0

// Convert object stream to IntStream
int totalLength = names.stream()
    .mapToInt(String::length)     // Stream<String> → IntStream
    .sum();
System.out.println(totalLength);  // 5 + 3 + 6 + 7 + 3 = 24

// Convert IntStream back to Stream<Integer>
List<Integer> boxed = IntStream.rangeClosed(1, 5)
    .boxed()                       // IntStream → Stream<Integer>
    .toList();
```

---

## Chapter 12: Optional — Safely Handle "Maybe No Value"

Streams often return `Optional` because the result might be empty.

```java
// Optional is a BOX that may or may not contain a value

// Creating Optionals:
Optional<String> present = Optional.of("Hello");        // HAS a value
Optional<String> empty = Optional.empty();               // EMPTY
Optional<String> nullable = Optional.ofNullable(null);   // EMPTY (null-safe)

// Using Optionals:
present.isPresent();              // true
present.get();                    // "Hello" (⚠️ throws if empty!)

// SAFE ways to get the value:
String result1 = present.orElse("default");              // "Hello"
String result2 = empty.orElse("default");                // "default"
String result3 = empty.orElseGet(() -> "computed");      // "computed" (lazy)
String result4 = empty.orElseThrow();                    // throws NoSuchElementException

// Do something only if present:
present.ifPresent(val -> System.out.println("Got: " + val)); // Got: Hello
empty.ifPresent(val -> System.out.println("Got: " + val));   // nothing happens

// Transform with map:
Optional<Integer> length = present.map(String::length);  // Optional[5]

// Filter:
Optional<String> long_ = present.filter(s -> s.length() > 3); // Optional[Hello]
Optional<String> short_ = present.filter(s -> s.length() > 10); // Optional.empty
```

---

## Chapter 13: Real-World Patterns You'll Use at Work

### Pattern 1: Filter + Map + Collect (Most Common!)

```java
// Get names of employees earning > 70000
List<String> highEarnerNames = employees.stream()
    .filter(e -> e.salary() > 70000)       // who earns above 70k?
    .map(Employee::name)                    // get just their names
    .collect(Collectors.toList());          // put in a list

System.out.println(highEarnerNames); // [Alice, Charlie]
```

### Pattern 2: Convert List to Map

```java
// Create a lookup map: name → employee
Map<String, Employee> lookup = employees.stream()
    .collect(Collectors.toMap(Employee::name, e -> e));

Employee alice = lookup.get("Alice"); // fast lookup!
```

### Pattern 3: Group + Count (Report Generation)

```java
// Count employees per department
Map<String, Long> report = employees.stream()
    .collect(Collectors.groupingBy(Employee::department, Collectors.counting()));

report.forEach((dept, count) ->
    System.out.println(dept + ": " + count + " employees"));
```

### Pattern 4: Find duplicates

```java
List<String> items = List.of("Apple", "Banana", "Apple", "Cherry", "Banana");

Set<String> duplicates = items.stream()
    .collect(Collectors.groupingBy(s -> s, Collectors.counting()))
    .entrySet().stream()
    .filter(e -> e.getValue() > 1)
    .map(Map.Entry::getKey)
    .collect(Collectors.toSet());

System.out.println(duplicates); // [Apple, Banana]
```

### Pattern 5: Process and build a response (API style)

```java
// In a Spring Boot controller/service:
public List<PaymentResponse> getSuccessfulPayments(String merchantId) {
    return paymentRepository.findByMerchantId(merchantId).stream()
        .filter(p -> p.getStatus() == PaymentStatus.SUCCESS)
        .sorted(Comparator.comparing(Payment::getCreatedAt).reversed())
        .limit(10)
        .map(p -> new PaymentResponse(
            p.getTransactionId(),
            p.getAmount(),
            p.getStatus().name(),
            p.getCreatedAt()
        ))
        .toList();
}
```

---

## Chapter 14: Common Mistakes Beginners Make ❌

### Mistake 1: Reusing a stream
```java
Stream<String> stream = names.stream().filter(n -> n.length() > 3);
stream.count();    // works ✅
stream.toList();   // ❌ IllegalStateException! Stream already used!

// Fix: Create a new stream each time
names.stream().filter(n -> n.length() > 3).count();
names.stream().filter(n -> n.length() > 3).toList();
```

### Mistake 2: Modifying the source during streaming
```java
List<String> list = new ArrayList<>(List.of("A", "B", "C"));
// ❌ DON'T DO THIS — ConcurrentModificationException!
list.stream().forEach(item -> list.remove(item));

// ✅ Collect to a new list, then modify
List<String> toRemove = list.stream()
    .filter(item -> item.equals("B"))
    .toList();
list.removeAll(toRemove);
```

### Mistake 3: Using stream for simple operations
```java
// ❌ Overkill! Don't use stream for simple loops:
names.stream().forEach(System.out::println);

// ✅ Just use a regular for-each:
for (String name : names) {
    System.out.println(name);
}
// OR use List.forEach():
names.forEach(System.out::println);
```

### Mistake 4: Not using method references when possible
```java
// ❌ Verbose:
.map(s -> s.toUpperCase())
.filter(s -> s.isEmpty())
.forEach(s -> System.out.println(s))

// ✅ Clean:
.map(String::toUpperCase)
.filter(String::isEmpty)
.forEach(System.out::println)
```

---

## Chapter 15: Parallel Streams — When to Use (And When NOT To)

```java
// Sequential (normal)
long sum = numbers.stream()
    .filter(n -> n % 2 == 0)
    .mapToLong(n -> n)
    .sum();

// Parallel (uses multiple CPU cores)
long sum = numbers.parallelStream()
    .filter(n -> n % 2 == 0)
    .mapToLong(n -> n)
    .sum();
```

### When to use parallel:
```
✅ USE Parallel when:
  - Large dataset (10,000+ elements)
  - CPU-intensive operations (math, parsing)
  - Operations are independent (no shared state)

❌ AVOID Parallel when:
  - Small dataset (< 1000 elements) — overhead > benefit
  - I/O operations (database, HTTP calls)
  - Operations modify shared state
  - Order matters and you can't afford to lose it
```

---

# 📝 PART 3: PRACTICE EXERCISES (From Easy to Hard)

## 🟢 Level 1: Basics

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
List<String> words = List.of("hello", "world", "java", "stream", "lambda");
```

1. **Filter**: Get all even numbers → `[2, 4, 6, 8, 10]`
2. **Map**: Square each number → `[1, 4, 9, 16, 25, ...]`
3. **Filter + Map**: Get lengths of words with more than 4 characters
4. **Count**: How many numbers are greater than 5?
5. **Sum**: Sum of all numbers using `reduce()`
6. **Max/Min**: Find the longest word

## 🟡 Level 2: Intermediate

```java
record Student(String name, String grade, int score) {}
List<Student> students = List.of(
    new Student("Alice", "A", 95),
    new Student("Bob", "B", 82),
    new Student("Charlie", "A", 88),
    new Student("Dave", "C", 71),
    new Student("Eve", "B", 90),
    new Student("Frank", "A", 92)
);
```

7. **Group** students by grade → `Map<String, List<Student>>`
8. **Average** score per grade → `Map<String, Double>`
9. **Top 3** students by score
10. **Partition** into pass (≥80) and fail (<80)
11. **Convert** to Map: name → score
12. **Find** student with highest score

## 🔴 Level 3: Advanced

13. **Flatten** a list of sentences into individual words
14. **Find** the first non-repeating character in "aabbcdeeff"
15. **Group by** first letter and count
16. **Chain** multiple operations: filter employees by dept, sort by salary desc, get top 3 names
17. **Create** a custom collector that builds a comma-separated string
18. **Implement** pagination (page number + page size) using skip/limit

---

### Solutions for Level 1:

```java
// 1. Filter even
numbers.stream().filter(n -> n % 2 == 0).toList();

// 2. Square each
numbers.stream().map(n -> n * n).toList();

// 3. Filter + Map
words.stream().filter(w -> w.length() > 4).map(String::length).toList();

// 4. Count > 5
numbers.stream().filter(n -> n > 5).count();

// 5. Sum with reduce
numbers.stream().reduce(0, Integer::sum);

// 6. Longest word
words.stream().max(Comparator.comparingInt(String::length)).orElse("");
```

### Solutions for Level 2:

```java
// 7. Group by grade
students.stream().collect(Collectors.groupingBy(Student::grade));

// 8. Average score per grade
students.stream().collect(Collectors.groupingBy(Student::grade,
    Collectors.averagingInt(Student::score)));

// 9. Top 3 by score
students.stream()
    .sorted(Comparator.comparingInt(Student::score).reversed())
    .limit(3).toList();

// 10. Partition pass/fail
students.stream().collect(Collectors.partitioningBy(s -> s.score() >= 80));

// 11. Name → Score map
students.stream().collect(Collectors.toMap(Student::name, Student::score));

// 12. Highest score
students.stream().max(Comparator.comparingInt(Student::score));
```

---

> **🎉 Congratulations!** If you've read and practiced everything above, you now understand:
> - ✅ What Lambdas are and how to write them
> - ✅ Functional Interfaces (Predicate, Function, Consumer, Supplier)
> - ✅ Method References (`::`)
> - ✅ How Streams work (source → operations → terminal)
> - ✅ All major intermediate operations (filter, map, flatMap, sorted, distinct, limit, skip)
> - ✅ All major terminal operations (collect, forEach, count, reduce, min, max, find)
> - ✅ Collectors (groupingBy, partitioningBy, joining, toMap)
> - ✅ Optional (safe null handling)
> - ✅ Real-world patterns used in production code
>
> **Next step**: Practice the 50 coding questions in `01_stream_api_50_questions.md`!
