# Core Java

242 questions. Each answer is one or two technical points.

### Java Versions & New Features

- **Which Java versions have you worked with? Can you confirm your experience with Java 17?**

  - Java 8, 11, and 17. Java 17 is the LTS I write against.
  - On 17 I use records, sealed classes, text blocks, and pattern matching for `instanceof`.

- **What are some key features introduced in recent Java versions such as Java 17?**

  - Records, sealed classes, pattern matching for `instanceof`, text blocks, and switch expressions.
  - Java 17 also encapsulates JDK internals, so reflective access that worked on 8 fails unless you open the module.

- **Have you worked on any Java version migration projects (e.g., Java 8 → 11 → 17/21)?**

  - The path is 8 to 11 to 17. The breaks are removed JDK modules and libraries that reflect into JDK internals.
  - Each step needs a dependency upgrade and a test run before the runtime flag `--illegal-access` is no longer available to hide the problem.

- **Why is pattern matching for `instanceof` considered a new feature, and how does it improve type checking?**

  - `if (obj instanceof String s)` tests the type and binds `s` in one step, so the explicit cast goes away.
  - The compiler knows `s` is a String inside that branch, which removes a class of bad casts.

- **What is the `sealed` modifier used for in Java?**

  - `sealed` lists the only types allowed to extend a class or implement an interface, with `permits`.
  - A switch on a sealed type can then be checked for missing subtypes at compile time.

- **What are records in Java, and where would you use them?**

  - A record is a final immutable carrier. The compiler writes the constructor, accessors, `equals`, `hashCode`, and `toString`.
  - I use records for DTOs and map keys. I do not use them for JPA entities, which need a mutable identity.

- **What are functional interfaces, and how do you implement or denote one in Java? How many abstract methods can one contain?**

  - A functional interface has exactly one abstract method. `@FunctionalInterface` makes the compiler enforce that.
  - A lambda or a method reference is the implementation. `Runnable`, `Comparator`, and `Function` are the usual ones.

- **Give scenarios or examples where you have used functional interfaces. Have you ever implemented your own custom functional interface?**

  - Comparators, `stream` map and filter, and a callback such as a retry policy.
  - A custom one is a single-method interface such as `Validator<T>` with `validate(T)`, supplied as a lambda at the call site.

- **What challenges did you face while upgrading from Java 8 to Java 17 (or 21)? Give a real technical challenge from the migration and how you overcame it.**

  - JAXB and the other Java EE APIs were removed from the JDK, so the build fails until those jars are added explicitly.
  - Reflection into JDK internals then fails under strong encapsulation. I upgrade the library, or I open that package only as a temporary fix.

- **Do you know Java EE modules? What is a Java EE module and why do you use it?**

  - They are the enterprise APIs that used to ship in the JDK, such as JAXB, JAX-WS, and the common annotations.
  - You add them when the service still does XML binding or SOAP and the JDK no longer contains those packages.

- **Can you use Java EE in Java 17/21 — are Java EE features directly available, or do they require external dependencies?**

  - They are not in the JDK on 17 or 21. You declare the Jakarta artifacts as dependencies.
  - Since Jakarta EE 9 the packages are `jakarta.*`, not `javax.*`.

- **When do you choose Java over Python for developing microservices?**

  - Java when the service is long-running, typed, and already on the JVM and Spring Boot.
  - Python when the work is a short-lived data or scripting task. A stable API stays on Java.

- **For data-intensive streaming and limited CPU environments, would you choose Java or Python? Why?**

  - Java. The JIT and real multithreading do more work per core, and Python's GIL limits CPU-bound threads.
  - A Java stream or virtual-thread pipeline also keeps a large transformation easier to type-check.

- **What is the `var` keyword (Java 10), and what are its limitations?**

  - `var` infers a local variable's type from its initializer. The variable is still statically typed.
  - It is not allowed for fields, method signatures, or `var x = null`, because there is no type to infer.

- **What new features were introduced in Java 9, Java 10, and Java 11?**

  - Java 9 added the module system, the `jshell` REPL, and factory methods such as `List.of`.
  - Java 10 added `var`. Java 11 added `HttpClient`, `String` methods such as `isBlank`, and made 11 an LTS release.

- **How does the Java module system work?**

  - A module declares what it exports and what it requires in `module-info.java`. Code outside the module cannot use a package that is not exported.
  - The JDK itself is modular. Strong encapsulation means reflection into `java.*` internals fails unless that package is opened.

### Language Fundamentals

- **What is the difference between JDK, JRE, and JVM?**

  - The JDK is the compiler and the development tools. The JRE is the runtime libraries plus a JVM.
  - The JVM loads bytecode and executes it, which is the piece that differs per operating system.

- **What is platform independence in Java, and how is it achieved?**

  - `javac` emits bytecode, not a native binary. The same class file runs on any OS that has a JVM.
  - The JVM interprets that bytecode or compiles it with the JIT for the local CPU.

- **What are the main features of Java?**

  - Java is object-oriented, statically typed, and compiled to bytecode that a JVM runs. Garbage collection manages heap memory.
  - The standard library covers collections, concurrency, I/O, and networking, so the same language runs from a laptop to a server.

- **What are some non-object-oriented features of Java?**

  - Primitives such as `int` and `boolean` are not objects. `static` members belong to the class, not to an instance.
  - Operators, arrays, and autoboxing sit beside the object model. Java is object-oriented, and these pieces are the exceptions.

- **Is Java a pure object-oriented language? Why or why not?**

  - No. A pure object-oriented language treats every value as an object.
  - Java keeps primitives, and it allows `static` methods that are not called on an instance.

- **What does it mean that Java is a statically typed language?**

  - Every variable has a type known at compile time. `int count = "5"` fails to compile.
  - The compiler checks calls and assignments before the program runs. `var` still has a fixed type after inference.

- **What is the difference between a path and a classpath in Java?**

  - The path is the operating-system search path for executables such as `java` and `javac`.
  - The classpath is where the JVM looks for application classes and jars. A missing class on the classpath is `ClassNotFoundException` or `NoClassDefFoundError`.

- **What is the difference between `==` and `.equals()`?**

  - `==` compares primitive values, and for objects it compares references.
  - `equals` is value equality, and it only does that when the class overrides it. The default is the same as `==`.

- **What are the primitive data types in Java?**

  - `byte`, `short`, `int`, `long`, `float`, `double`, `char`, and `boolean`.
  - They are not objects. A local primitive lives in the stack frame, and generics cannot use them directly.

- **What is autoboxing and unboxing?**

  - Autoboxing wraps a primitive in its object, such as `int` to `Integer`. Unboxing unwraps it.
  - Unboxing a null `Integer` throws `NullPointerException`.

- **What is the difference between a class and an object?**

  - A class is the type: fields and methods. An object is one instance of that class on the heap, with its own field values.

- **What is a constructor? Can a constructor be private? What is constructor overloading?**

  - A constructor has the class name, no return type, and runs on `new`.
  - It can be private, which is how a factory or a singleton hides construction. Overloading is several constructors with different parameters.

- **Can you override a static method?**

  - No. A subclass static method hides the parent method. The compiler binds the call to the reference type.
  - Polymorphism applies to instance methods only.

- **Can you overload a static method?**

  - Yes. Two static methods can share a name when their parameter lists differ, the same rule as instance methods.
  - The compiler picks the overload from the argument types. There is still no runtime override.

- **What is the `static` keyword, what can be static, and what is a static initializer block?**

  - `static` means one per class, not one per instance: fields, methods, and nested classes.
  - A static block runs once, when the class is loaded, and can initialize those static fields.

- **What is the difference between shallow copy and deep copy?**

  - A shallow copy copies the object and reuses the same nested references.
  - A deep copy clones the nested objects too, so a later change to one graph does not show up in the other.

- **Is Java pass-by-value or pass-by-reference?**

  - Pass-by-value. A primitive is copied. An object reference is copied.
  - The method can mutate the object through that copy. It cannot swap the caller's variable for a different object.

- **What is the difference between implicit and explicit casting?**

  - Implicit is a widening conversion the compiler accepts, such as `int` to `long` or `double`.
  - Explicit is a narrowing cast you write, such as `(int) d`, and it can truncate.

- **What are wrapper classes, and why do we need them?**

  - `Integer`, `Long`, `Double`, `Boolean`, and the rest box a primitive as an object.
  - Collections and generics store objects, and a wrapper can be null. A primitive cannot.

- **What is the difference between `this` and `super`?**

  - `this` is the current instance. `super` reaches the parent constructor or a method this class overrides.
  - `this()` or `super()` must be the first statement in a constructor, and you get one of them.

- **What is method chaining?**

  - Each call returns the object the next call uses, as in `builder.name(n).active(true).build()`.
  - The method returns `this` for a mutable builder, or a new copy for an immutable type.

- **What is reflection in Java, and when would you use it?**

  - Reflection reads classes, methods, and fields at runtime and can call them, including non-public members.
  - Frameworks use it for injection and mapping. Business code should call methods directly, because reflection is slower and breaks under refactoring and encapsulation.

- **What are annotations, and how do custom annotations work?**

  - An annotation is metadata a compiler, a processor, or reflection can read.
  - You declare one with `@interface`. `@Retention(RUNTIME)` is what makes it visible to reflection. `SOURCE` and `CLASS` are not.

### Immutability

- **What are immutable classes in Java? How do you create one?**

  - An immutable object's state never changes after the constructor. `String` and records are the models.
  - Make the class final, make the fields private and final, skip setters, and copy any mutable field on the way in and out.

- **How do you share immutable objects across various classes without managing their state?**

  - Publish one instance in a `final` field or a constant. Any class can hold that reference.
  - No lock is required for the object itself, because no thread can change it.

- **Why is `String` immutable — could you build your own class the same way?**

  - Immutability makes the string pool, cached hash codes, and cross-thread sharing safe.
  - Yes. Final class, private final char or byte storage, no mutators, and a copy of any array you accept from outside.

- **What is the difference between `String`, `StringBuilder`, and `StringBuffer` — which are immutable, and when do you use each?**

  - `String` is immutable. `StringBuilder` and `StringBuffer` are mutable buffers. Only `StringBuffer` synchronizes each call.
  - I use `String` for values, `StringBuilder` to assemble text on one thread, and `StringBuffer` only when several threads append to the same buffer.

### Strings & Memory

- **What is the difference between `String s = "test";` and `String s = new String("test");`, and where do they reside in memory (string pool vs heap)?**

  - The literal is interned in the string pool, so matching literals share one instance.
  - `new String("test")` allocates a separate `String` on the heap and still points at the pooled value for its content.

- **In a multithreaded application, which string creation approach would you prefer and why?**

  - The literal, or any `String`, because it is immutable and can be shared with no lock.
  - I keep a `StringBuilder` local to one thread. I do not share a builder, and I do not use `new String` just to create a value.

- **What is the difference between `String.isEmpty()` and `StringUtils.isEmpty()`?**

  - `String.isEmpty()` is true only when `length()` is 0, and it throws on null.
  - Apache `StringUtils.isEmpty()` treats null and `""` as empty. It does not treat whitespace as empty. That is `isBlank()`.

- **Which class does the `isEmpty()` method belong to?**

  - `java.lang.String` has `isEmpty()`. `java.util.Collection` has the other common one, true when `size()` is 0.

- **What do you get when you concatenate a number and a string in Java (e.g., `5 + "test"`)?**

  - A `String`, `"5test"`. The `+` converts the non-string side with `String.valueOf`.
  - Evaluation is left to right, so `5 + 5 + "test"` is `"10test"`, while `"test" + 5 + 5` is `"test55"`.

- **What is the issue with assigning the result of concatenating an integer and a string to a `boolean` variable?**

  - `5 + "test"` has type `String`. A `String` cannot be assigned to `boolean`, so it does not compile.
  - There is no conversion between `String` and `boolean`.

- **Where is a local array variable vs the array object stored in memory (stack vs heap)?**

  - The local variable, which holds the reference, lives in the stack frame.
  - The array object and its elements live on the heap. An array of objects stores references, and those objects are also on the heap.

- **What does `String.intern()` do, and how does it differ from `new String(...)`?**

  - `intern()` returns the pooled instance for that content and adds it to the pool if it is missing.
  - `new String("a")` is a distinct heap object. Two separately constructed strings are not `==` until both are interned.

- **How do you efficiently concatenate strings in a loop?**

  - One `StringBuilder` outside the loop, `append` inside, `toString` once at the end.
  - `s = s + piece` copies the whole string on every iteration, so a long loop is quadratic.

### Collections

- **What is the difference between `HashMap` and `Hashtable`?**

  - `HashMap` allows one null key and null values, and it is not synchronized.
  - `Hashtable` rejects nulls, locks every method, and is legacy. A shared map should be a `ConcurrentHashMap`.

- **What happens if two keys have the same hash code in a `HashMap`?**

  - They go in the same bucket. The bucket is a linked list, and `equals` picks the matching key.
  - At 8 collisions, and a table of at least 64, that list becomes a red-black tree so lookup stays `O(log n)`.

- **What happens if multiple threads access a `HashMap` without synchronization?**

  - Puts can lose updates. Iteration while another thread writes throws `ConcurrentModificationException`.
  - On older JDKs a resize could also loop forever. Use `ConcurrentHashMap` when threads share the map.

- **Why can't Java collections like `List` work with primitive types like `int`?**

  - Generics erase to `Object`, and a primitive is not an `Object`.
  - `List<Integer>` stores boxed `Integer`s. Autoboxing hides the conversion and can throw on a null unbox.

- **Why is a `HashMap` more memory-efficient than a fixed-size array for character counting?**

  - A full `char` index is an array of 65,536 counters, whether or not those characters appear.
  - A `HashMap` stores only the characters that showed up, so normal text uses less memory. A small `int[128]` still wins for plain ASCII.

- **What is the internal data structure of a `Set` (how does `HashSet` work internally)?**

  - `HashSet` is a `HashMap` whose keys are the elements and whose values are one shared dummy object.
  - Uniqueness is the map's key rule: same `hashCode` and `equals` means one entry.

- **Why do we need a load factor, and how do collections allocate extra memory when they grow?**

  - The load factor, 0.75 on `HashMap`, is the fill level that triggers a resize so buckets stay short.
  - The map allocates a new table about twice as large and moves every entry into it.

- **What is rehashing? Did you encounter any rehashing scenarios in your project?**

  - Rehashing is that resize: a new bucket array, and every key is placed again from its hash.
  - It shows up as a pause on the `put` that crosses the threshold. I pass the expected size to the constructor when I know it.

- **When do you use `ArrayList` vs `HashMap` vs `HashSet` vs `ConcurrentHashMap`?**

  - `ArrayList` for an ordered sequence read by index. `HashMap` for lookup by key. `HashSet` to keep unique elements.
  - `ConcurrentHashMap` when more than one thread adds or updates entries.

- **An `Employee` class has first name and last name — how do you get only unique combinations from a list of employees (equals/hashCode + Set)?**

  - Implement `equals` and `hashCode` from both names, then `new HashSet<>(employees)`.
  - Two employees with the same pair become one entry. Without those two methods, the set treats them as different objects.

- **What are two ways to remove duplicate transactions from a list of 10,000 transactions?**

  - `new LinkedHashSet<>(transactions)` if `equals` and `hashCode` define a duplicate and you want the first-seen order.
  - `transactions.stream().distinct().toList()` does the same check. Ten thousand rows is small for either.

- **What is the contract between `equals()` and `hashCode()`, and what breaks if you override only one?**

  - Equal objects must return the same `hashCode`. Unequal objects may collide.
  - Override only `equals`, and a `HashMap` can miss a key that landed in another bucket. Override only `hashCode`, and `equals` still keeps both objects.

- **How does `HashMap` work internally (buckets, collision lists, and treeification)?**

  - A power-of-two array of bins. The key's hash selects the index.
  - Collisions form a linked list. At length 8 the bin becomes a red-black tree, and it shrinks back to a list at length 6.

- **What is the difference between `HashMap`, `ConcurrentHashMap`, and `Collections.synchronizedMap`?**

  - `HashMap` is for one thread. `synchronizedMap` locks the entire map on every call, and iteration still needs a manual lock.
  - `ConcurrentHashMap` locks per bin, does not allow null, and readers do not block writers.

- **What is a hash collision, and where is the hash value generated?**

  - A collision is two unequal keys whose hash codes select the same bucket.
  - The key's own `hashCode()` produces the number. `HashMap` mixes it and masks it down to a bucket index, then `equals` finds the matching entry in that bucket.

- **Why does `ConcurrentHashMap` reject null keys and null values?**

  - `get` returns null when the key is absent. A stored null value would look the same, so a missing key and a null value cannot be told apart.
  - `HashMap` can live with that because one thread owns the map. `ConcurrentHashMap` rejects null so the result of `get` is unambiguous.

- **What is a fail-fast iterator, and when does it throw `ConcurrentModificationException`?**

  - The iterator stores the collection's mod count and checks it on each step.
  - A structural change during iteration, other than that iterator's own `remove`, throws `ConcurrentModificationException`.

- **When do you choose `ArrayList` over `LinkedList`?**

  - `ArrayList` for almost every list: `O(1)` get and contiguous memory.
  - `LinkedList` only if you add and remove at the ends and never index. For a deque I use `ArrayDeque` instead.

- **What is the difference between `Comparable` and `Comparator`?**

  - `Comparable` is the type's own order, implemented as `compareTo`.
  - `Comparator` is an external order you can pass in, and one type can have several.

- **What is the difference between `HashMap`, `TreeMap`, and `LinkedHashMap`?**

  - `HashMap` is `O(1)` lookup and no key order. `TreeMap` keeps keys sorted in a red-black tree, `O(log n)`.
  - `LinkedHashMap` keeps insertion order, or access order if you construct it that way.

- **What is the difference between `ArrayList` and `Vector`?**

  - Both are growable arrays. `Vector` synchronizes every method and grows by doubling or by a set capacity increment.
  - `ArrayList` does not lock. I use `ArrayList`.

- **What is the difference between an array and an `ArrayList`?**

  - An array has a fixed length and can store primitives. An `ArrayList` grows and stores objects only.
  - `ArrayList` adds `add`, `remove`, and `contains`. An array does not.

- **What is the difference between an `Iterator` and a `ListIterator`?**

  - `Iterator` walks forward and can `remove`.
  - `ListIterator` walks a `List` both ways and can `add`, `set`, and report the index.

- **What is the difference between a fail-fast and a fail-safe iterator?**

  - A fail-fast iterator throws `ConcurrentModificationException` if the collection changes during the walk.
  - A fail-safe iterator, as on `CopyOnWriteArrayList`, walks a snapshot and does not throw.

- **What is `CopyOnWriteArrayList`, and when would you use it?**

  - Every write copies the underlying array. Readers iterate the snapshot with no lock.
  - I use it for a small list that is read far more than it is written, such as a list of listeners.

- **What is the difference between `Collections.synchronizedList()` and `CopyOnWriteArrayList`?**

  - `synchronizedList` locks the whole list on each call, and the caller must hold that lock while iterating.
  - `CopyOnWriteArrayList` pays on the write and lets readers run lock-free. A write-heavy list should not use it.

- **What is the difference between `Queue` and `Deque`?**

  - A `Queue` adds at one end and removes at the other.
  - A `Deque` adds and removes at both ends. `ArrayDeque` is the usual implementation, and it rejects null.

- **What is a `PriorityQueue`, and how does it order elements?**

  - A binary heap ordered by natural order or a `Comparator`. The head is the least element, not the oldest.
  - It is not sorted if you iterate it, it is not thread-safe, and it rejects null.

- **What is the difference between `poll()`, `peek()`, and `remove()` on a `Queue`?**

  - `peek` returns the head, or null if the queue is empty.
  - `poll` removes the head, or returns null. `remove` removes the head, or throws `NoSuchElementException`.

- **How do you make a collection immutable?**

  - `List.of`, `Set.of`, and `Map.of` return collections that reject null and throw on `add` or `put`.
  - `Collections.unmodifiableList` is only a view. Changing the original list still shows through it.

- **How would you sort a `HashMap` by its values?**

  - Stream the entries, `sorted(Map.Entry.comparingByValue())`, and collect into a `LinkedHashMap`.
  - A `HashMap` cannot keep that order. The `LinkedHashMap` can.

### Streams & Java 8+

- **How do you sort a list of integers in ascending order using the Streams API?**

  - `numbers.stream().sorted().toList()`.
  - `sorted()` with no comparator uses natural order. Descending is `sorted(Comparator.reverseOrder())`.

- **How do you filter only odd numbers from a list using the Streams API?**

  - `numbers.stream().filter(n -> n % 2 != 0).toList()`.

- **How do you filter AND sort odd numbers from a list using the Streams API?**

  - `numbers.stream().filter(n -> n % 2 != 0).sorted().toList()`.
  - `filter` then `sorted` does less work than sorting the whole list first.

- **Describe how you used Java parallel streams in your project.**

  - Only for a large in-memory, CPU-bound transformation with no shared mutable state.
  - I do not put JDBC, HTTP, or a few dozen elements on a parallel stream.

- **Give one scenario where parallel streams are beneficial, and mention potential issues when using them with database transactions.**

  - A CPU-heavy map over a large list, such as parsing or pricing millions of rows already in memory, can benefit.
  - The work runs on the common `ForkJoinPool`, so it does not see the caller's transaction or connection, and a blocking call there stalls every other parallel stream.

- **What is the difference between `map` and `flatMap`?**

  - `map` turns each element into one value, so a stream of lists stays a stream of lists.
  - `flatMap` turns each element into a stream and concatenates them, which flattens a list of lists.

- **What are intermediate and terminal stream operations, and what does "lazy" mean?**

  - `filter`, `map`, and `sorted` are intermediate. They build the pipeline and return a stream.
  - `collect`, `reduce`, `count`, and `forEach` are terminal and start the work. Nothing runs until a terminal operation. That is lazy.

- **How should you use `Optional`, and where should you not use it?**

  - Return an `Optional` when a value may be absent, and unpack it with `orElse`, `orElseThrow`, or `ifPresent`.
  - Do not use it for fields, parameters, or collections, and do not call `get()` without a presence check.

- **What is a lambda expression, and what problem does it solve?**

  - A lambda is an anonymous function that implements a functional interface: `(a, b) -> a.compareTo(b)`.
  - It removes the one-off class or anonymous class you used to write for a comparator, a listener, or a stream operation.

- **Can you throw any exception inside a lambda expression?**

  - A lambda can throw an unchecked exception. A checked exception must be handled inside the lambda, or the functional interface must declare it.
  - `Function` and the stream interfaces do not declare checked exceptions, so a checked failure is wrapped or caught inside the lambda.

- **What is a method reference, and when would you use it instead of a lambda?**

  - `String::toUpperCase` or `Employee::getName` points at a method that already exists.
  - I use it when the lambda body would only call that one method.

- **What is the `Collectors` class, and what are common collectors (`toList`, `groupingBy`, `joining`)?**

  - `Collectors` builds the result of a terminal `collect`.
  - `toList()` builds a list, `groupingBy` builds a map of lists, and `joining` concatenates strings with a delimiter.

- **What is `Comparator.comparing()`, and how do you chain sort conditions?**

  - `Comparator.comparing(Employee::getLastName)` sorts by one extracted key.
  - `thenComparing(Employee::getFirstName)` breaks ties with the next key.

- **What is the difference between `findFirst()` and `findAny()`?**

  - Both return an `Optional`. `findFirst` is the first element in encounter order.
  - `findAny` may return any match. On a parallel stream that avoids forcing a single order.

- **What is `Stream.reduce()`, and how does it work?**

  - `reduce` folds the elements into one value with a binary operator, such as `(a, b) -> a + b`.
  - The form with an identity starts from that value. A parallel reduce needs an associative operator so the split folds stay correct.

- **Why can a Stream be consumed only once?**

  - A stream is a one-time pipeline, not a collection. After a terminal operation the pipeline is spent.
  - A second terminal call throws `IllegalStateException`. To run the work again, create a new stream from the source.

- **What happens internally when you chain `filter().map().collect()`?**

  - The stream does not filter the whole list and then map the whole list. Each element walks the pipeline before the next element starts.
  - That is why a short-circuit can stop early, and why a failed `filter` never reaches `map` for that element.

- **Why should Stream operations avoid modifying shared state?**

  - Lambdas are meant to be free of side effects. A shared `ArrayList` written from `forEach` can lose updates, especially on a parallel stream.
  - Collect the result with `map` and `collect`. Do not push into an external collection.

- **Why can `peek()` appear to do nothing?**

  - `peek` is an intermediate operation. It runs only when a terminal operation pulls elements through.
  - A short-circuit such as `findFirst` may run `peek` for only the first element. No terminal operation means `peek` never runs.

- **What happens when `Collectors.toMap()` sees a duplicate key?**

  - The two-argument form throws `IllegalStateException` because it does not know which value to keep.
  - Pass a merge function, such as `(first, second) -> first`, when duplicates are expected.

- **Why can `groupingBy()` use a lot of memory on a large dataset?**

  - `groupingBy` builds the whole map before `collect` returns. Every element is held in some group.
  - For millions of rows, group in the database with `GROUP BY` instead of loading the table into the JVM.

- **When is a `for` loop a better choice than a Stream?**

  - When you need an index, a `break` on a complex condition, or a mutation of the collection you are walking.
  - A tight numeric loop can also beat a stream if profiling shows the pipeline overhead. Readability still wins over a clever chain.

- **How do short-circuit operations such as `anyMatch`, `findFirst`, and `limit` work?**

  - They stop as soon as they have an answer. `anyMatch` stops at the first true test. `limit(3)` pulls only three elements.
  - That is what makes an infinite stream usable. Without a short-circuit, the pipeline never finishes.

- **What happens if you call `collect()` on an infinite Stream?**

  - `collect` waits for every element. An infinite source never ends, so the call hangs or runs out of memory.
  - Bound the stream first, with `limit` or a finite source, then collect.

- **What is the difference between `Stream.of(list)` and `list.stream()`?**

  - `Stream.of(list)` treats the list as one element, so the stream type is `Stream<List<T>>`.
  - `list.stream()` treats each item in the list as an element, so the type is `Stream<T>`.

- **How do you process millions of records with Streams without loading everything into memory?**

  - Keep the pipeline lazy. Read with `Files.lines`, use `IntStream` for numbers, and avoid `sorted` unless you must buffer the whole input.
  - Do not `collect` in the middle just to inspect data. Page the database instead of loading every row.

- **Can a Stream throw `ConcurrentModificationException`?**

  - Yes. A stream over an `ArrayList` uses the collection's fail-fast check. Adding or removing from that list during the stream changes the mod count.
  - Collect into a new list, or use `removeIf` on the list itself. Do not mutate the source while the stream is running.

### Multithreading & Concurrency

- **What are the different ways of creating threads in Java (extend `Thread` vs implement `Runnable`/`Callable`)? Which approach would you follow and why?**

  - Extend `Thread`, implement `Runnable`, or submit a `Callable`.
  - I submit a `Runnable` or `Callable` to an executor. Extending `Thread` uses up the one superclass and ties the task to a raw thread.

- **How do you create thread classes and pass them to another class?**

  - The work is a `Runnable` or `Callable` instance. The other class accepts that task, or an `Executor`, and calls `execute` or `submit`.
  - Calling `run()` directly runs the task on the current thread. It does not start one.

- **What problems occur when multiple threads access a shared resource?**

  - A race can lose updates, and without a happens-before edge one thread can keep seeing a stale value.
  - Two threads that lock the same objects in a different order deadlock.

- **How do you handle concurrent access to a shared database from multiple threads?**

  - The database lock is the source of truth. A JDBC connection is not shared across threads.
  - Optimistic locking with a version column for short requests. `SELECT FOR UPDATE` when the transaction must hold the row across several steps.

- **What is pessimistic locking vs optimistic locking, and when would you use each?**

  - Pessimistic locking locks the row first, so other transactions wait or time out.
  - Optimistic locking checks a version on update and fails the write if someone else committed. I use it when conflicts are rare.

- **What concurrency challenges have you faced (deadlocks, race conditions, thread starvation)?**

  - Lost updates on a shared counter, deadlocks from inconsistent lock order, and pool starvation when long tasks fill a fixed pool.
  - The fixes are an atomic or a narrower lock, one global lock order with a timeout, and a bounded queue so the pool rejects work instead of growing.

- **What is a deadlock? How do you avoid it? What locking mechanisms have you used (e.g., `ReentrantLock`)? Can you avoid deadlocks without locks?**

  - A deadlock is threads each holding a lock the other needs, so none can proceed.
  - Avoid it with a global lock order or `tryLock` plus a timeout. Atomics, concurrent collections, and immutable messages avoid the lock entirely.

- **How do you implement object-level locking vs class-level locking? What code/keywords do you use?**

  - A synchronized instance method, or `synchronized (this)`, locks that one object.
  - A synchronized static method, or `synchronized (Account.class)`, locks the `Class` object, so every instance shares it.

- **Give practical examples of when to use object-level locking vs class-level locking.**

  - Object-level when two threads must not update the same account, and different accounts may proceed together.
  - Class-level for a static cache or an id generator that every instance shares.

- **If two threads are withdrawing from the same account at the same time, should you use object-level or class-level locking?**

  - Object-level, on that account. The lock guards that balance only.
  - A class lock would serialize withdrawals for every account.

- **Can you use the `synchronized` keyword inside a method (synchronized block)?**

  - Yes. `synchronized (lock)` around the few lines that touch shared state.
  - I prefer the block to a synchronized method when the rest of the method does not need the lock.

- **What do the `volatile` and `transient` keywords do?**

  - `volatile` makes a read or write visible to other threads and forbids reordering around it.
  - `transient` marks a field to skip during Java serialization. The two keywords are unrelated.

- **What is serialization, and why do we need it?**

  - Serialization turns an object graph into bytes, and deserialization rebuilds it, so you can store or send it.
  - For anything that crosses a process I use JSON or a versioned schema. Java serialization is brittle and unsafe to accept from outside.

- **How do you generate a unique ID programmatically across multiple running instances without using a database?**

  - `UUID.randomUUID()` needs no coordination between instances.
  - A Snowflake id, timestamp plus a node id plus a counter, is smaller and time-ordered if each instance has a node id.

- **What is a UUID? How, when, and where do you use it?**

  - A UUID is a 128-bit id. `UUID.randomUUID()` is version 4, random.
  - I use it for an id or an idempotency key when instances cannot share a sequence. For a clustered database index I prefer a time-ordered UUID v7.

- **What is the difference between `synchronized` and `ReentrantLock`?**

  - `synchronized` releases the monitor automatically when the block ends, including on an exception.
  - `ReentrantLock` adds `tryLock`, a timeout, fairness, and more than one `Condition`. I use it when I need one of those.

- **What does `volatile` guarantee, and why doesn't it make `count++` atomic?**

  - `volatile` guarantees that a later read sees the latest write, and it orders the surrounding memory accesses.
  - `count++` is a read, an add, and a write. Another thread can run between those steps. `AtomicInteger` or a lock covers the whole increment.

- **What is the difference between `volatile`, `synchronized`, and `AtomicInteger`?**

  - `volatile` publishes one read or write to other threads. It does not make a read-modify-write atomic.
  - `synchronized` lets one thread into a block and also publishes the writes. `AtomicInteger` updates a single counter with compare-and-swap, without locking the surrounding code.

- **What is the difference between `ExecutorService.submit()` and `execute()`?**

  - `execute` accepts a `Runnable` and returns nothing. An exception from the task goes to the thread's uncaught handler.
  - `submit` accepts a `Runnable` or a `Callable` and returns a `Future`. The result, or the exception, is stored for the caller to read with `get`.

- **How do you size a `ThreadPoolExecutor`, and why avoid `Executors.newFixedThreadPool` in production?**

  - CPU-bound work uses about the number of cores. Blocking IO uses more, from cores times `(1 + wait / compute)`.
  - `newFixedThreadPool` queues on an unbounded `LinkedBlockingQueue`, so a slow pool can exhaust memory. I set a bounded queue and a rejection policy.

- **How do you call three services in parallel and combine the results with `CompletableFuture`?**

  - `supplyAsync` three times on a named executor, then `CompletableFuture.allOf(a, b, c)`.
  - `allOf` finishes when all three finish and does not carry their values. I `join` each future after that and combine the three results.

- **What are virtual threads (Java 21), and when do they help?**

  - A virtual thread is a JVM-scheduled thread, cheap enough to start per request.
  - They help blocked IO. They do not speed up CPU-bound work, and a long `synchronized` block can pin the carrier thread.

- **What is the thread lifecycle in Java?**

  - `NEW`, then `start()` makes it `RUNNABLE`. It can be `BLOCKED` on a monitor, `WAITING`, or `TIMED_WAITING`.
  - It is `TERMINATED` when `run()` returns. A terminated thread cannot be started again.

- **What is the difference between `wait()`, `notify()`, and `notifyAll()`?**

  - All three are `Object` methods and must run inside `synchronized` on that same object. `wait` releases the lock.
  - `notify` wakes one waiter. `notifyAll` wakes every waiter, and each rechecks the condition before continuing.

- **What is the difference between `sleep()` and `wait()`?**

  - `Thread.sleep` pauses and keeps every lock the thread holds. It does not need a monitor.
  - `Object.wait` releases the lock and continues only after `notify` or `notifyAll`, then it must reacquire the lock.

- **What is a race condition?**

  - The result depends on thread timing because shared state is read and written without coordination.
  - Two threads can both read `5` and both write `6`, so one increment is lost.

- **What is `Callable`, and how does it differ from `Runnable`?**

  - `Callable.call` returns a value and may throw a checked exception. `Runnable.run` returns void and cannot.
  - Submitted to an executor, a `Callable` gives you a `Future` for that value.

- **What is the Executor framework, and why use it instead of creating threads manually?**

  - An `ExecutorService` takes tasks and runs them on a pool, with a queue, rejection, and `shutdown`.
  - A new `Thread` per task costs allocation and can exhaust the OS. The pool reuses threads.

- **When do you use `newFixedThreadPool`, `newCachedThreadPool`, `newSingleThreadExecutor`, and `newScheduledThreadPool`?**

  - Fixed caps the concurrency. Single-thread keeps tasks from running in parallel. Scheduled runs delayed or periodic work.
  - Cached creates threads without a bound, so I do not use it in production. I build a `ThreadPoolExecutor` with a bounded queue instead.

- **What is a rejection policy on `ThreadPoolExecutor` (for example `CallerRunsPolicy`)?**

  - It decides what happens when the pool and the queue are both full.
  - `AbortPolicy` throws. `CallerRunsPolicy` runs the task on the submitting thread, which slows the producer. `DiscardPolicy` drops the task.

- **What is the difference between `Future` and `CompletableFuture`?**

  - A `Future` is a result you block on with `get`. You cannot chain the next step.
  - `CompletableFuture` adds `thenApply`, `thenCompose`, `allOf`, and manual completion, so the pipeline stays asynchronous.

- **What is `CountDownLatch`, and how does it differ from `CyclicBarrier`?**

  - A `CountDownLatch` starts at N. `countDown` moves it toward zero, and `await` releases at zero. It does not reset.
  - A `CyclicBarrier` waits until N parties arrive, runs an optional action, then resets for the next round.

- **You have three jobs, and job 4 must run only after all three finish. How do you coordinate that?**

  - `CompletableFuture.allOf(job1, job2, job3).thenRun(job4)`.
  - A `CountDownLatch` of 3 does the same thing if the thread that runs job 4 is the one that `await`s.

- **What is the Java Memory Model, and why does it matter for concurrency?**

  - The JMM defines when a write in one thread is visible to a read in another. That edge is called happens-before.
  - A lock, a `volatile` access, or thread start and join creates it. Without it, a thread can keep seeing a stale value even after the other thread wrote.

- **What is `ForkJoinPool`, and what is work stealing?**

  - `ForkJoinPool` runs tasks that split into subtasks, and parallel streams use the common pool.
  - An idle worker steals a task from the tail of another worker's deque, which keeps the cores busy.

- **What is `ThreadLocal`, and why must you call `remove()` in a thread pool?**

  - `ThreadLocal` stores a value on the current thread, such as a request id.
  - A pool reuses that thread, so the next task sees the old value and the entry can pin memory. `remove()` in a `finally` clears it.

- **When do you use `ReadWriteLock`, `Semaphore`, or a `BlockingQueue`?**

  - `ReadWriteLock` when many readers can share the resource and a writer needs it exclusively.
  - A `Semaphore` caps how many threads enter. A `BlockingQueue` passes work from producers to consumers without hand-written `wait` and `notify`.

- **When do you use `AtomicInteger` or `LongAdder` instead of a lock?**

  - `AtomicInteger` for one counter updated with CAS, when the whole change is a single variable.
  - `LongAdder` when many threads increment the same counter, because it spreads the adds across cells. A lock is still required when several fields must change together.

- **One thread writes a live score and many threads read it. How do you guarantee readers see the latest value?**

  - Declare the field `volatile`, or store it in an `AtomicInteger`.
  - The write happens-before the later read, so readers do not keep a stale cached value. A lock is unnecessary for a single value.

- **What is the difference between UUID v1, v4, and v7, and when do you use each?**

  - v1 is timestamp plus MAC address, so it sorts by time and leaks the host. v4 is random, which is `UUID.randomUUID()`.
  - v7 is Unix time plus random bits, so it is unique and index-friendly. I use v7 for new entity ids and v4 when order does not matter.

- **What is multithreading, and how is a thread different from a process?**

  - Multithreading runs more than one thread in one process so tasks can make progress together.
  - A process has its own memory. Threads in that process share the heap, which is cheaper and is why they need synchronization.

- **What is an intrinsic lock?**

  - Every Java object has a monitor. `synchronized` acquires that monitor and releases it when the block ends.
  - You do not create a separate lock object. The lock is the object, or the `Class` object for a static synchronized method.

- **What is a `StampedLock`, and when is it worth the extra complexity?**

  - `StampedLock` adds an optimistic read: the reader does not block a writer, then checks whether a write happened during the read.
  - It can beat `ReadWriteLock` on a read-heavy path. It is not reentrant, and a failed stamp check must retry or fall back to a real read lock.

- **What is the difference between livelock and starvation?**

  - Livelock means the threads keep running and reacting to each other, but none of them finishes the work.
  - Starvation means one thread is runnable and still never gets the lock or the CPU, because other threads keep winning.

- **What is a `Phaser`, and how does it differ from a `CyclicBarrier`?**

  - A `Phaser` is a reusable barrier. Threads can register and deregister while the program runs.
  - A `CyclicBarrier` waits for a fixed number of parties. A `Phaser` fits when the party count changes between phases.

- **What is the difference between a daemon thread and a user thread?**

  - The JVM exits when every user thread has finished, even if daemon threads are still running.
  - A daemon thread is for background work that must not keep the process alive. Set `setDaemon(true)` before `start()`.

- **How does the JVM schedule threads?**

  - The JVM does not run its own scheduler. It asks the operating system to schedule the threads.
  - Thread priority is a hint. It is not a guarantee that a high-priority thread runs first.

- **How do you debug a multithreading bug that you cannot reproduce reliably?**

  - Take a thread dump with `jstack` and look for `BLOCKED`, `WAITING`, and a deadlock report.
  - Log the thread name around lock acquire and release. Intermittent races rarely show up in a single debugger session.

- **What happens if an exception is thrown inside a thread?**

  - An uncaught exception ends that thread. Other threads keep running, and nothing is delivered to the caller unless you set a handler.
  - On a pool, `submit` stores the failure in the `Future`. Ignoring `get` hides it. `execute` sends it to the uncaught exception handler.

- **How do you handle concurrency in this project?**

  - Parallel downstream calls run on a bounded `ExecutorService`, and `CompletableFuture` combines the results. A shared in-memory cache is a `ConcurrentHashMap`.
  - Cross-instance work goes through Kafka and the database. JPA `@Version` handles a conflicting update. A bulkhead keeps one slow dependency from taking every thread.

- **What do `corePoolSize`, `maximumPoolSize`, and `keepAliveTime` do on a `ThreadPoolExecutor`?**

  - `corePoolSize` is the number of threads the pool keeps ready. Extra threads up to `maximumPoolSize` are created only after the queue is full.
  - `keepAliveTime` is how long an idle thread above the core size waits before it exits. A bounded queue is what makes the maximum size matter.

- **How do you shut down an `ExecutorService` cleanly?**

  - `shutdown()` stops new tasks and lets queued tasks finish. Then `awaitTermination` waits for a limit.
  - If the limit passes, `shutdownNow()` interrupts the workers. Restore the interrupt flag if `awaitTermination` itself is interrupted.

- **What is the difference between `thenApply` and `thenCompose`?**

  - `thenApply` transforms the result and wraps that value in the next future.
  - `thenCompose` is for a function that already returns a `CompletableFuture`. It flattens the nested future instead of producing `CompletableFuture<CompletableFuture<T>>`.

- **What is the difference between `exceptionally`, `handle`, and `whenComplete`?**

  - `exceptionally` runs only on failure and supplies a fallback value. `handle` runs on success or failure and can return a new value.
  - `whenComplete` also sees both outcomes, but it does not replace the result. Use it for logging or cleanup.

- **What is the difference between `allOf` and `anyOf`?**

  - `allOf` finishes when every future finishes. It does not carry their values, so you read each future afterward.
  - `anyOf` finishes when the first future finishes. The others keep running unless you cancel them.

- **How do you complete a `CompletableFuture` manually?**

  - `complete(value)` finishes it with a result. `completeExceptionally(error)` finishes it as a failure.
  - Both return false if the future was already done. A pipeline waiting on that future then continues.

- **What is the difference between `RecursiveAction` and `RecursiveTask`?**

  - `RecursiveAction` splits work and returns nothing. Use it for an in-place sort or a parallel update.
  - `RecursiveTask<T>` splits work and returns a value. Use it when the subtasks produce a result you merge.

- **Why is `ConcurrentHashMap` iteration weakly consistent?**

  - An iterator does not lock the whole map. It walks the table as it finds it, and it does not throw `ConcurrentModificationException`.
  - It may or may not show a write that happens during the walk. It will not show a torn entry, and it does not freeze the map for readers.

- **When do you use `computeIfAbsent`, `putIfAbsent`, or `merge` on a `ConcurrentHashMap`?**

  - `putIfAbsent` stores a value only when the key is missing. `computeIfAbsent` runs the mapping function only for a missing key, which is the cache-aside pattern.
  - `merge` atomically combines the old value and a new value. A plain `get` followed by `put` can lose an update between the two calls.

- **How does `ReentrantLock` work internally?**

  - It uses `AbstractQueuedSynchronizer`. The state is 0 when free, and it counts reentrant holds by the owner thread.
  - `lock` tries a compare-and-swap on that state. If it fails, the thread parks in a wait queue until the owner unlocks.

- **What does `lockInterruptibly` do?**

  - It waits for the lock, but the wait ends if another thread interrupts this one. `lock()` ignores interruption until it acquires the lock.
  - Use it when a blocked task must be cancellable. If it throws `InterruptedException`, the lock was not acquired, so do not unlock.

- **Where do you use a correlation id, and why keep it in a `ThreadLocal`?**

  - A correlation id ties the log lines of one request together, including calls that hop to another service.
  - `ThreadLocal` lets any method on that request thread read the id without passing it through every signature. Call `remove()` before the pooled thread handles the next request.

### Generics

- **Why do we need generics? What problem existed before generics, and what did they solve?**

  - A raw `List` stored `Object`, and every read needed a cast that could fail at runtime.
  - Generics check the element type at compile time and remove that cast. `List<String>` rejects an `Integer` at build time.

- **What does the question mark (`?`) wildcard represent in Java generics?**

  - `?` is an unknown type argument. `List<?>` is a list of some specific type, and the method does not know which.
  - You can read `Object` from it. You can add only `null`, because any other value might be the wrong type.

- **What is the difference between `List<? extends Number>` and `List<? super Number>`?**

  - `? extends Number` is a producer. You can read a `Number`, and you cannot add a `Number`, because the list might be `List<Integer>`.
  - `? super Number` is a consumer. You can add a `Number`. A read is only safe as `Object`. That is PECS: producer-extends, consumer-super.

- **For `List<? extends Number>` and `List<? super Number>`, which one allows you to add `0`, `0.0`, or `null` using `list.add()`?**

  - `List<? extends Number>` accepts only `null`. `0` and `0.0` do not compile.
  - `List<? super Number>` accepts `0` (`Integer`), `0.0` (`Double`), and `null`, because both numbers are `Number`s.

- **What is type erasure in Java generics?**

  - The compiler checks the type arguments and then removes them. At runtime `List<String>` is a raw `List`.
  - That is why you cannot write `new T()`, and why `instanceof List<String>` is illegal.

### Date & Time

- **Explain the Java Date & Time API (`java.time`).**

  - `LocalDate`, `LocalTime`, and `LocalDateTime` have no zone. `Instant` is a UTC moment. `ZonedDateTime` adds a time zone.
  - `Duration` is hours and seconds. `Period` is days, months, and years. These types are immutable and replace `java.util.Date`.

- **How do you trim a 9-digit nanosecond value in a datetime to 3-digit milliseconds before saving to the database? What DateTime API code would you use?**

  - `dateTime.truncatedTo(ChronoUnit.MILLIS)`, or the same call on an `Instant`.
  - That zeroes everything below milliseconds, which matches a `timestamp(3)` column. Dividing the nano field by `1_000_000` is the manual form.

- **How do you reduce the precision of milliseconds in a Java datetime value?**

  - `truncatedTo(ChronoUnit.MILLIS)` keeps three fractional digits and drops micros and nanos.
  - `truncatedTo(ChronoUnit.SECONDS)` drops the fractional seconds entirely when the column has none.

### OOP, Methods & Language Basics

- **What are the four access modifiers in Java?**

  - `public` is visible everywhere. `protected` is the package plus subclasses.
  - No modifier is package-private. `private` is the declaring class only.

- **What is the difference between method overloading and method overriding?**

  - Overloading is the same name with different parameters, and the compiler picks the method.
  - Overriding replaces an instance method with the same signature. The JVM picks the method from the actual object's class.

- **What is the difference between static and non-static methods?**

  - A static method belongs to the class. It cannot use `this` or instance fields.
  - An instance method runs on an object and can use both static and instance members.

- **What is the issue with defining two `main` methods in the same class?**

  - Two methods with the same signature do not compile.
  - Different parameters are an overload. The JVM starts only `public static void main(String[])`. The other method is ordinary.

- **What is the fundamental difference between a `for` loop and a `while` loop? Can you convert one to the other — is there any difference at compiler/bytecode level?**

  - `for` packs init, test, and update in one header. `while` is only the test, and init sits outside.
  - Either can be rewritten as the other. The bytecode is the same compare and jump. There is no runtime difference once the control variables match.

- **What happens if a `for` loop starts at 0 with condition `i < 5` but decrements `i` each iteration?**

  - `for (int i = 0; i < 5; i--)` never ends. `i` goes 0, -1, -2, and `i < 5` stays true.
  - It runs until the `int` overflows, which is not a useful bound.

- **What are the two key things needed for a correct recursive method?**

  - A base case that returns without calling itself.
  - A recursive call that moves toward that base case. Missing the first overflows the stack. Missing the second never repeats.

- **What is the difference between an abstract class and an interface since Java 8?**

  - An abstract class can have fields, a constructor, and concrete methods. A class extends one of them.
  - An interface can have default and static methods, and a class can implement many. It still cannot hold instance state.

- **Explain `final`, `finally`, and `finalize()`.**

  - `final` blocks reassignment of a variable, override of a method, or subclassing of a class.
  - `finally` runs after `try` and `catch` whether or not an exception was thrown. `finalize` was the GC hook and is deprecated. Do not use it.

### OOP Principles

- **What are the four pillars of OOP, and how does Java implement each?**

  - Encapsulation is private fields with methods. Inheritance is `extends`. Polymorphism is a parent reference calling the subclass override.
  - Abstraction is an interface or an abstract class that exposes behavior and hides the implementation.

- **Why doesn't Java support multiple inheritance of classes, and how does it resolve the diamond problem on interfaces?**

  - A class extends one class, so two concrete parents cannot both supply the same method body.
  - A class can implement many interfaces. If two default methods clash, the class must override that method and choose.

- **What is the difference between compile-time and runtime polymorphism (dynamic dispatch)?**

  - Compile-time polymorphism is overloading. The compiler selects the method from the declared argument types.
  - Runtime polymorphism is overriding. The JVM calls the override on the actual instance, which is dynamic dispatch.

- **What are coupling and cohesion, and why do they matter?**

  - Coupling is how much one class depends on the internals of another. Cohesion is how focused a class is on one responsibility.
  - Low coupling and high cohesion keep a change inside one class.

- **When do you prefer composition over inheritance (`has-a` vs `is-a`)?**

  - Composition when the class uses a collaborator, `has-a`, and should not inherit that collaborator's whole contract.
  - Inheritance only when the subtype truly `is-a` parent and must be substitutable for it.

- **What is the Liskov Substitution Principle?**

  - A subtype must be usable anywhere the parent type is expected, without breaking the caller's assumptions.
  - A subclass that throws on a method the parent allows, or that tightens a precondition, violates it. Callers of the parent then fail.

- **What is an anonymous inner class, and what kinds of nested classes does Java have?**

  - An anonymous class is a one-off subclass or interface implementation written at the use site. It has no name.
  - Java also has static nested classes, inner classes that hold the outer instance, and local classes declared inside a method.

### Exception Handling

- **What exception occurs when accessing an array index out of bounds?**

  - `ArrayIndexOutOfBoundsException`. It is unchecked, a `RuntimeException`.

- **What happens if you pass `null` to a `String` and try to call a method on it?**

  - `NullPointerException`. The call never enters the method, because the reference is null.

- **How do you handle exceptions in Java generally (strategy, logging, centralized handling)?**

  - Catch an exception only when that layer can recover or add context. Log the stack trace once.
  - Everything else reaches one handler, such as a Spring `@ControllerAdvice`, which maps it to the API error. An empty `catch` hides the failure.

- **How would you throw a custom exception for invalid/null input?**

  - Check at the start of the method and throw an unchecked exception, `IllegalArgumentException` or a `RuntimeException` subtype with the field name.
  - Unchecked keeps it off every signature, and Spring rolls the transaction back on it by default.

- **How would you catch both a custom exception and `NullPointerException` — and in what order?**

  - Two `catch` blocks, or one multi-catch if the types are unrelated.
  - If one type extends the other, the subclass comes first. Otherwise the order does not matter. I treat a `NullPointerException` as a bug to fix, not as business flow.

- **What is the Java 8 syntax for handling multiple exceptions in a single catch block (multi-catch)?**

  - `catch (InvalidClaimException | IllegalArgumentException ex)`. The syntax has been in the language since Java 7.
  - The alternatives cannot be in a subtype relationship, and `ex` is final.

- **Why check for null, and how can you make a null check cleaner (early return, `Optional`)?**

  - A null that slips through becomes an NPE far from the code that allowed it.
  - I fail at the boundary with `Objects.requireNonNull` or an early throw. If absence is normal, I return `Optional` and unpack it once.

- **What is the difference between checked and unchecked exceptions, and which do you use in a Spring service?**

  - Checked exceptions extend `Exception` and must be caught or declared. Unchecked exceptions extend `RuntimeException`.
  - In a Spring service I use unchecked for business failures. A transaction rolls back on `RuntimeException` by default, not on a checked exception.

- **What is the exception hierarchy, and what is the difference between `Error` and `Exception`?**

  - `Throwable` splits into `Error` and `Exception`. `Exception` splits into checked exceptions and `RuntimeException`.
  - `Error` is a serious JVM failure such as `OutOfMemoryError`. Application code should not catch it.

- **What is the difference between `throw` and `throws`?**

  - `throw` raises one exception object at a point inside the method.
  - `throws` lists, on the method, the checked exceptions the caller must handle.

- **What is try-with-resources, and can you have a `try` without a `catch`?**

  - `try (Connection c = ...)` closes every `AutoCloseable` when the block ends, including when the body throws.
  - A `try` can pair with `finally`, or with resources, and have no `catch`. It cannot stand with none of those.

- **What happens if an exception is thrown inside a `finally` block?**

  - The exception from `finally` replaces the one from `try`, so the original failure is lost unless it was added as a suppressed exception.
  - `finally` should not throw. try-with-resources records the close failure as suppressed and keeps the original.

- **What is exception chaining?**

  - The new exception takes the original as its cause: `new ServiceException("save failed", cause)`.
  - The caller sees a type it understands, and the stack trace still contains the root failure.

### Testing (JUnit / Mockito)

- **Have you written unit tests with JUnit in your current project?**

  - Yes. JUnit 5 tests the service. Mockito stands in for the repository and the HTTP client.
  - I assert the returned value and the one interaction that matters, not every getter.

- **When would you use JUnit versus other testing frameworks? What is the difference between JUnit and Mockito?**

  - JUnit runs the test and provides the assertions. It is the runner Spring Boot sets up.
  - Mockito is not a runner. It builds the fake collaborator. A unit test uses both. A database test uses JUnit plus Testcontainers, not a mock of the database.

- **How do you write JUnit tests for methods that use static methods?**

  - Mockito's `mockStatic`, inside a try-with-resources: `mockStatic(Clock.class)`.
  - The better fix is to wrap the static call in a small instance collaborator so the test does not mock a static method.

- **How do you write a JUnit test case to validate that a method throws an exception?**

  - `assertThrows(IllegalArgumentException.class, () -> service.save(null))`.
  - I assert the message only when that message is part of the contract.

- **Give a real example of how you have used Mockito — a class you mocked.**

  - The repository behind a service. I stub `findById` to return an `Optional` of the entity, call the service, and `verify` that `save` ran once.
  - I mock the collaborator. I do not mock the class under test.

- **What is the difference between `@Mock`, `@Spy`, and `@InjectMocks`?**

  - `@Mock` is a full fake. Methods you did not stub return a default.
  - `@Spy` calls the real methods unless you stub one. `@InjectMocks` builds the class under test and injects those mocks into it.

- **What is the difference between JUnit and TestNG?**

  - Both run tests and assertions. JUnit 5 is what current Spring Boot projects use, with extensions and `assertThrows`.
  - TestNG adds suite XML and groups, and I see it on older codebases. New tests go on JUnit 5.

- **What is a reasonable code-coverage target, and what is test-driven development?**

  - About 80% line coverage on the domain and the service. I do not chase coverage on configuration or generated code.
  - TDD means the failing test is written first, then the code that makes it pass.

### Performance

- **What performance red flags do you look for in Java code?**

  - String concatenation in a loop, exceptions used as flow control, and an N+1 query inside a loop.
  - Also an unbounded thread pool, a synchronized collection on a hot path, and loading a whole table into a list.

- **Where have you seen typical performance bottlenecks (database queries, network latency, serialization, threading)?**

  - Database round trips and missing indexes first, then chatty HTTP calls, then serializing a large object graph.
  - Lock contention shows up after those. I confirm with the query log or a profiler before changing code.

- **What tools do you use for Java profiling?**

  - Java Flight Recorder and JDK Mission Control for CPU, allocation, and lock samples with low overhead.
  - async-profiler or VisualVM when I need a flame graph. I profile the slow path, then change the code the profile names.

- **What are some coding best practices in Java?**

  - Keep methods small, name the business action, and fail at the boundary instead of returning a silent null.
  - Prefer immutability, close resources with try-with-resources, and do not catch `Exception` and ignore it.

- **What IDEs are commonly used for Java development?**

  - IntelliJ IDEA is the one I use for Spring Boot. Eclipse and VS Code with the Java extensions are the other common choices.
  - The IDE matters for refactoring, debugging, and running tests. The build still comes from Maven or Gradle, not from the IDE.

- **What recent algorithms have you used (e.g., SHA-256, RSA)?**

  - SHA-256 for a checksum or a token fingerprint. RSA or ECDSA to sign and verify a payload.
  - Passwords use bcrypt or argon2. A single SHA-256 is too fast for a password.

### JVM, GC & Class Loading

- **What lives on the heap versus the stack, and where does class metadata live?**

  - The stack holds frames: local primitives and references. The heap holds objects and arrays.
  - Class metadata lives in Metaspace, which is native memory. PermGen is gone.

- **How does garbage collection work, and which collector would you pick (G1, ZGC, Shenandoah, Parallel)?**

  - The collector reclaims objects that are not reachable from GC roots. A collector trades throughput against pause time.
  - G1 is the default on Java 17 for a general service. ZGC or Shenandoah when pauses must stay very short. Parallel for a batch job that can pause.

- **A service's memory grows until `OutOfMemoryError`. How do you investigate?**

  - Enable `-XX:+HeapDumpOnOutOfMemoryError` and open the dump in Eclipse MAT. The dominator tree shows what retained the memory.
  - I look for an unbounded cache, a list that only grows, or a stuck class loader. I also check whether the error is heap, Metaspace, or a direct buffer.

- **How can a Java application leak memory even though it has a garbage collector?**

  - The collector only frees objects that nothing still references. A static map, a listener that is never removed, or a cache with no eviction keeps the object reachable.
  - Bound the cache, remove the listener, and do not hold request data in a static field.

- **What happens during a Full GC, and why can it show up as API latency?**

  - A Full GC walks and often compacts the whole heap. Many collectors pause application threads for part of that work.
  - The API does not answer during the pause. A long pause looks like a sudden latency spike with no slow query in the code.

- **Your Java API suddenly becomes slow in production. Which JVM metrics do you check first?**

  - GC pause time and frequency, heap used versus max, live thread count, and CPU.
  - Low CPU with high latency usually means threads are waiting: a full pool, a lock, or a blocked downstream call. Confirm with a thread dump before changing code.

- **What is the ClassLoader delegation model?**

  - A loader asks its parent to find the class before it searches itself. This is parent-first delegation.
  - The bootstrap loader loads the core JDK, the platform loader loads the JDK modules, and the application loader loads the classpath. A jar cannot replace `java.lang.String` because the parent finds it first.

- **How does the Just-In-Time compiler work?**

  - The JVM starts by interpreting bytecode. Methods that run often are compiled to native code and cached.
  - Later calls use that native code. The compiler can inline and optimize based on what the program actually does.

- **What are reference types in Java?**

  - A strong reference keeps an object alive. A soft reference is cleared when memory is low, which suits a cache.
  - A weak reference is cleared at the next collection if nothing else holds the object. A phantom reference is used to run cleanup after the object is gone.

- **What is escape analysis in Java?**

  - The JIT checks whether an object is used only inside one method or thread.
  - If the object does not escape, the JVM can allocate it on the stack or split it into fields, which avoids heap allocation and some locks.

### I/O and Networking

- **Explain the Java I/O streams model.**

  - A stream is a sequence of bytes or characters. `InputStream` and `Reader` read. `OutputStream` and `Writer` write.
  - Streams are chained: a file stream, then a buffer, then a reader. Closing the outer stream closes the chain.

- **What is the difference between `File` and `Path` in Java?**

  - `File` is the older class for a file or directory name. `Path` is the NIO.2 replacement and works with `Files`.
  - `Path` handles separators, normalization, and symbolic links more clearly. New code uses `Path` and `Files`.

- **How do you read and write text files in Java?**

  - `Files.readString(path)` and `Files.writeString(path, text)` for a small file. `Files.lines` or a `BufferedReader` for a large one.
  - Specify `StandardCharsets.UTF_8`. Close the reader, which try-with-resources does.

- **What is the difference between `InputStream` and `Reader`?**

  - `InputStream` reads raw bytes. `Reader` reads characters and applies a charset.
  - Binary data such as an image uses a stream. Text uses a reader, usually wrapped in a buffer.

- **What is a socket in Java, and how do you create a simple client-server application?**

  - A socket is one end of a TCP connection. The server listens, the client connects, and both sides read and write streams.
  - The server loops on `accept`. Each accepted socket is one client. Production services usually sit behind HTTP rather than a raw socket.

- **What are the roles of `ServerSocket` and `Socket`?**

  - `ServerSocket` binds a port and waits. `accept` returns a `Socket` for the client that connected.
  - `Socket` is the connected endpoint on both sides. Its input and output streams carry the bytes.

- **What does `HttpURLConnection` do?**

  - It opens an HTTP connection, sets the method and headers, and reads the status and body.
  - New code uses `java.net.http.HttpClient`. `HttpURLConnection` is the older API and is easy to leave open.

### Security

- **What is the Java security model?**

  - The JVM verifies bytecode, and the class loader keeps core classes from being replaced. Access modifiers and the module system limit what code can reach.
  - Application security still sits above that: authentication, authorization, and not trusting input. The old sandbox model is not what a Spring service relies on.

- **What is the role of `SecurityManager` in Java?**

  - `SecurityManager` used to decide whether code could read a file, open a socket, or exit the JVM.
  - It was deprecated in Java 17 and removed later. A service uses the container, the OS, and application authorization instead.
