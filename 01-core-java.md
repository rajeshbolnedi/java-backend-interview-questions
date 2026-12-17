# Core Java

176 questions.

### Java Versions & New Features

- Which Java versions have you worked with? Can you confirm your experience with Java 17?
- What are some key features introduced in recent Java versions such as Java 17?
- Have you worked on any Java version migration projects (e.g., Java 8 → 11 → 17/21)?
- Why is pattern matching for `instanceof` considered a new feature, and how does it improve type checking?
- What is the `sealed` modifier used for in Java?
- What are records in Java, and where would you use them?
- What are functional interfaces, and how do you implement or denote one in Java? How many abstract methods can one contain?
- Give scenarios or examples where you have used functional interfaces. Have you ever implemented your own custom functional interface?
- What challenges did you face while upgrading from Java 8 to Java 17 (or 21)? Give a real technical challenge from the migration and how you overcame it.
- Do you know Java EE modules? What is a Java EE module and why do you use it?
- Can you use Java EE in Java 17/21 — are Java EE features directly available, or do they require external dependencies?
- When do you choose Java over Python for developing microservices?
- For data-intensive streaming and limited CPU environments, would you choose Java or Python? Why?
- What is the `var` keyword (Java 10), and what are its limitations?

### Language Fundamentals

- What is the difference between JDK, JRE, and JVM?
- What is platform independence in Java, and how is it achieved?
- What is the difference between `==` and `.equals()`?
- What are the primitive data types in Java?
- What is autoboxing and unboxing?
- What is the difference between a class and an object?
- What is a constructor? Can a constructor be private? What is constructor overloading?
- Can you override a static method?
- What is the `static` keyword, what can be static, and what is a static initializer block?
- What is the difference between shallow copy and deep copy?
- Is Java pass-by-value or pass-by-reference?
- What is the difference between implicit and explicit casting?
- What are wrapper classes, and why do we need them?
- What is the difference between `this` and `super`?
- What is method chaining?
- What is reflection in Java, and when would you use it?
- What are annotations, and how do custom annotations work?

### Immutability

- What are immutable classes in Java? How do you create one?
- How do you share immutable objects across various classes without managing their state?
- Why is `String` immutable — could you build your own class the same way?
- What is the difference between `String`, `StringBuilder`, and `StringBuffer` — which are immutable, and when do you use each?

### Strings & Memory

- What is the difference between `String s = "test";` and `String s = new String("test");`, and where do they reside in memory (string pool vs heap)?
- In a multithreaded application, which string creation approach would you prefer and why?
- What is the difference between `String.isEmpty()` and `StringUtils.isEmpty()`?
- Which class does the `isEmpty()` method belong to?
- What do you get when you concatenate a number and a string in Java (e.g., `5 + "test"`)?
- What is the issue with assigning the result of concatenating an integer and a string to a `boolean` variable?
- Where is a local array variable vs the array object stored in memory (stack vs heap)?
- What does `String.intern()` do, and how does it differ from `new String(...)`?
- How do you efficiently concatenate strings in a loop?

### Collections

- What is the difference between `HashMap` and `Hashtable`?
- What happens if two keys have the same hash code in a `HashMap`?
- What happens if multiple threads access a `HashMap` without synchronization?
- Why can't Java collections like `List` work with primitive types like `int`?
- Why is a `HashMap` more memory-efficient than a fixed-size array for character counting?
- What is the internal data structure of a `Set` (how does `HashSet` work internally)?
- Why do we need a load factor, and how do collections allocate extra memory when they grow?
- What is rehashing? Did you encounter any rehashing scenarios in your project?
- When do you use `ArrayList` vs `HashMap` vs `HashSet` vs `ConcurrentHashMap`?
- An `Employee` class has first name and last name — how do you get only unique combinations from a list of employees (equals/hashCode + Set)?
- What are two ways to remove duplicate transactions from a list of 10,000 transactions?
- What is the contract between `equals()` and `hashCode()`, and what breaks if you override only one?
- How does `HashMap` work internally (buckets, collision lists, and treeification)?
- What is the difference between `HashMap`, `ConcurrentHashMap`, and `Collections.synchronizedMap`?
- What is a fail-fast iterator, and when does it throw `ConcurrentModificationException`?
- When do you choose `ArrayList` over `LinkedList`?
- What is the difference between `Comparable` and `Comparator`?
- What is the difference between `HashMap`, `TreeMap`, and `LinkedHashMap`?
- What is the difference between `ArrayList` and `Vector`?
- What is the difference between an array and an `ArrayList`?
- What is the difference between an `Iterator` and a `ListIterator`?
- What is the difference between a fail-fast and a fail-safe iterator?
- What is `CopyOnWriteArrayList`, and when would you use it?
- What is the difference between `Collections.synchronizedList()` and `CopyOnWriteArrayList`?
- What is the difference between `Queue` and `Deque`?
- What is a `PriorityQueue`, and how does it order elements?
- What is the difference between `poll()`, `peek()`, and `remove()` on a `Queue`?
- How do you make a collection immutable?
- How would you sort a `HashMap` by its values?

### Streams & Java 8+

- How do you sort a list of integers in ascending order using the Streams API?
- How do you filter only odd numbers from a list using the Streams API?
- How do you filter AND sort odd numbers from a list using the Streams API?
- Describe how you used Java parallel streams in your project.
- Give one scenario where parallel streams are beneficial, and mention potential issues when using them with database transactions.
- What is the difference between `map` and `flatMap`?
- What are intermediate and terminal stream operations, and what does "lazy" mean?
- How should you use `Optional`, and where should you not use it?
- What is a lambda expression, and what problem does it solve?
- What is a method reference, and when would you use it instead of a lambda?
- What is the `Collectors` class, and what are common collectors (`toList`, `groupingBy`, `joining`)?
- What is `Comparator.comparing()`, and how do you chain sort conditions?
- What is the difference between `findFirst()` and `findAny()`?
- What is `Stream.reduce()`, and how does it work?

### Multithreading & Concurrency

- What are the different ways of creating threads in Java (extend `Thread` vs implement `Runnable`/`Callable`)? Which approach would you follow and why?
- How do you create thread classes and pass them to another class?
- What problems occur when multiple threads access a shared resource?
- How do you handle concurrent access to a shared database from multiple threads?
- What is pessimistic locking vs optimistic locking, and when would you use each?
- What concurrency challenges have you faced (deadlocks, race conditions, thread starvation)?
- What is a deadlock? How do you avoid it? What locking mechanisms have you used (e.g., `ReentrantLock`)? Can you avoid deadlocks without locks?
- How do you implement object-level locking vs class-level locking? What code/keywords do you use?
- Give practical examples of when to use object-level locking vs class-level locking.
- If two threads are withdrawing from the same account at the same time, should you use object-level or class-level locking?
- Can you use the `synchronized` keyword inside a method (synchronized block)?
- What do the `volatile` and `transient` keywords do?
- What is serialization, and why do we need it?
- How do you generate a unique ID programmatically across multiple running instances without using a database?
- What is a UUID? How, when, and where do you use it?
- What is the difference between `synchronized` and `ReentrantLock`?
- What does `volatile` guarantee, and why doesn't it make `count++` atomic?
- How do you size a `ThreadPoolExecutor`, and why avoid `Executors.newFixedThreadPool` in production?
- How do you call three services in parallel and combine the results with `CompletableFuture`?
- What are virtual threads (Java 21), and when do they help?
- What is the thread lifecycle in Java?
- What is the difference between `wait()`, `notify()`, and `notifyAll()`?
- What is the difference between `sleep()` and `wait()`?
- What is a race condition?
- What is `Callable`, and how does it differ from `Runnable`?
- What is the Executor framework, and why use it instead of creating threads manually?
- When do you use `newFixedThreadPool`, `newCachedThreadPool`, `newSingleThreadExecutor`, and `newScheduledThreadPool`?
- What is a rejection policy on `ThreadPoolExecutor` (for example `CallerRunsPolicy`)?
- What is the difference between `Future` and `CompletableFuture`?
- What is `CountDownLatch`, and how does it differ from `CyclicBarrier`?
- You have three jobs, and job 4 must run only after all three finish. How do you coordinate that?
- What is the Java Memory Model, and why does it matter for concurrency?
- What is `ForkJoinPool`, and what is work stealing?
- What is `ThreadLocal`, and why must you call `remove()` in a thread pool?
- When do you use `ReadWriteLock`, `Semaphore`, or a `BlockingQueue`?
- When do you use `AtomicInteger` or `LongAdder` instead of a lock?
- One thread writes a live score and many threads read it. How do you guarantee readers see the latest value?
- What is the difference between UUID v1, v4, and v7, and when do you use each?

### Generics

- Why do we need generics? What problem existed before generics, and what did they solve?
- What does the question mark (`?`) wildcard represent in Java generics?
- What is the difference between `List<? extends Number>` and `List<? super Number>`?
- For `List<? extends Number>` and `List<? super Number>`, which one allows you to add `0`, `0.0`, or `null` using `list.add()`?
- What is type erasure in Java generics?

### Date & Time

- Explain the Java Date & Time API (`java.time`).
- How do you trim a 9-digit nanosecond value in a datetime to 3-digit milliseconds before saving to the database? What DateTime API code would you use?
- How do you reduce the precision of milliseconds in a Java datetime value?

### OOP, Methods & Language Basics

- What are the four access modifiers in Java?
- What is the difference between method overloading and method overriding?
- What is the difference between static and non-static methods?
- What is the issue with defining two `main` methods in the same class?
- What is the fundamental difference between a `for` loop and a `while` loop? Can you convert one to the other — is there any difference at compiler/bytecode level?
- What happens if a `for` loop starts at 0 with condition `i < 5` but decrements `i` each iteration?
- What are the two key things needed for a correct recursive method?
- What is the difference between an abstract class and an interface since Java 8?
- Explain `final`, `finally`, and `finalize()`.
### OOP Principles

- What are the four pillars of OOP, and how does Java implement each?
- Why doesn't Java support multiple inheritance of classes, and how does it resolve the diamond problem on interfaces?
- What is the difference between compile-time and runtime polymorphism (dynamic dispatch)?
- What are coupling and cohesion, and why do they matter?
- When do you prefer composition over inheritance (`has-a` vs `is-a`)?
- What is an anonymous inner class, and what kinds of nested classes does Java have?

### Exception Handling

- What exception occurs when accessing an array index out of bounds?
- What happens if you pass `null` to a `String` and try to call a method on it?
- How do you handle exceptions in Java generally (strategy, logging, centralized handling)?
- How would you throw a custom exception for invalid/null input?
- How would you catch both a custom exception and `NullPointerException` — and in what order?
- What is the Java 8 syntax for handling multiple exceptions in a single catch block (multi-catch)?
- Why check for null, and how can you make a null check cleaner (early return, `Optional`)?
- What is the difference between checked and unchecked exceptions, and which do you use in a Spring service?
- What is the exception hierarchy, and what is the difference between `Error` and `Exception`?
- What is the difference between `throw` and `throws`?
- What is try-with-resources, and can you have a `try` without a `catch`?
- What happens if an exception is thrown inside a `finally` block?
- What is exception chaining?

### Testing (JUnit / Mockito)

- Have you written unit tests with JUnit in your current project?
- When would you use JUnit versus other testing frameworks? What is the difference between JUnit and Mockito?
- How do you write JUnit tests for methods that use static methods?
- How do you write a JUnit test case to validate that a method throws an exception?
- Give a real example of how you have used Mockito — a class you mocked.
- What is the difference between `@Mock`, `@Spy`, and `@InjectMocks`?
- What is the difference between JUnit and TestNG?
- What is a reasonable code-coverage target, and what is test-driven development?

### Performance

- What performance red flags do you look for in Java code?
- Where have you seen typical performance bottlenecks (database queries, network latency, serialization, threading)?
- What recent algorithms have you used (e.g., SHA-256, RSA)?

### JVM, GC & Class Loading

- What lives on the heap versus the stack, and where does class metadata live?
- How does garbage collection work, and which collector would you pick (G1, ZGC, Shenandoah, Parallel)?
- A service's memory grows until `OutOfMemoryError`. How do you investigate?
- What is the ClassLoader delegation model?
