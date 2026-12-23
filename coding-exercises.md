# Coding Exercises

24 questions.

### Strings

- **String validation:** Write a method returning true/false if a string's length is within a range (2–8 or 2–9 inclusive); follow-ups on null handling, exceptions, custom exceptions.
- **Character frequency:** Count occurrences of each character in a string; handle spaces; compare HashMap vs array approaches; validate console input (null/empty/trim).
- **Anagrams:** Given a list of strings, find and collect all groups of anagrams; count strings that belong to any anagram group; write the `main` method to call it.
- **String merge/sort:** Merge two strings, split into words, and print the words sorted by length (shortest → longest).
- **Reverse a string:** Reverse a string without a built-in reverse method.
- **First unique character:** Find the first non-repeated character in a string.

### Arrays and searching

- **Two largest elements:** Find the two largest elements in a large array — compare sorting vs a single-pass approach in terms of performance.
- **Move zeros to end:** Move all zeros in an array to the end while preserving the order of non-zero elements — discuss the extra-array approach (O(n) space) vs the in-place two-pointer approach (O(1) space), and the trade-offs of each.
- **Binary search:** Given a descending sorted int array, find the first and last index of a target in O(log n) using modified binary search.
- **Number guessing:** Implement a method to guess a number using feedback: -1 (too high), 1 (too low), 0 (correct).

### Collections

- **List intersection:** Given List A and List B of rule numbers, write Java code to produce List C containing the common elements.
- **Remove duplicates:** Show two ways to remove duplicate transactions from a list of 10,000 transactions.
- **Unique combinations:** Given an Employee class with first and last name, return only unique combinations from a list (equals/hashCode + Set).
- **Sort a map:** Sort a `HashMap` by its values.

### Streams

- **Streams:** Sort a list of numbers ascending; filter odd numbers; combine filter + sort — all using the Streams API.
- **Sum of squares:** Write a program to return the sum of the squares of a list of integers.
- **Count by category:** Count how many Java, Oracle, C, or C++ books are in a list of books using Streams and `Collectors.groupingBy`/`counting`.
- **Highest paid by department:** Group a list of employees by department and find the highest-paid employee in each, using Streams and `Collectors.groupingBy`.
- **Duplicate values with Streams:** Given a list of integers, return the values that appear more than once.
- **Second-highest salary:** Given a list of salaries, return the second-highest distinct salary using Streams.

### Dates, files, and SQL

- **Datetime precision:** Trim a 9-digit nanosecond timestamp to 3-digit milliseconds using the Java DateTime API before saving to the database.
- **CSV rollup:** Parse a CSV of serial number, name, salary, and country, then count employees and sum salaries per country.
- **SQL live:** Write a query joining three tables (e.g., patient, case, report), filtering by active/final status, selecting one column from each.

### Code review

- **Code review:** Review a provided Java snippet line by line and identify problems (e.g., `boolean result = num + message` with an `int` and a `String`).
