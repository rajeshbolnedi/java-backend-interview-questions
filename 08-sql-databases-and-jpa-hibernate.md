# SQL, Databases & JPA/Hibernate

58 questions.

### SQL Queries

- Write an SQL query that joins three related tables, filters by specific values, and selects a few columns from each.
- Can you provide SQL syntax for a join? For a self-join?
- Write a query to count the number of employees in each department.
- Write a query to get the total salary for each department.
- What is the SQL syntax to find duplicate records in a table?
- What does an index make easier and what does it make harder?
- Why is indexing important, and why wouldn't you index every column?
- What is the difference between `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and `FULL OUTER JOIN`?
- What is the difference between `WHERE` and `HAVING`?
- When would you use a subquery instead of a join?
- What is database normalization, and why does it matter?
- What types of joins are available in Oracle? What is a left join and what are its use cases?
- If a query is taking too long to execute in an Oracle environment, where would you start looking?
- Your query is taking 10 seconds — how do you optimize it (execution plan via `EXPLAIN PLAN`/`DBMS_XPLAN`, full table scan vs index scan, stale statistics, missing pagination, N+1 queries)?
- How did you optimize SQL queries and improve performance for high-volume transactional systems?
- What is a critical vulnerability related to improper input validation or SQL injection you have faced?

### Large Data & Concurrency Scenarios

- You have 10 million records to update — how do you do it without crashing the system (batching, off-peak, partitioning)?
- If two users update the same record at the same time, what happens? How do you handle it (optimistic vs pessimistic locking)?
- How do you prevent duplicate transactions in the database (unique constraints, idempotency keys)?
- How do you handle database connection pool exhaustion?
- What is connection pooling, and why is it important?
- What are the ACID properties of a transaction?
- What is the difference between strong consistency and eventual consistency?

### Database Design

- What types of databases have you worked with (Oracle, PostgreSQL, DB2, MongoDB)?
- Which database is used where in your project (transactional vs analytics vs logs/events)?
- How would you design tables for forms + file metadata (one-to-many relationship)?
- How do you design a schema for 20 forms with different field structures — single table + JSON column vs separate tables per form?
- How do you model related forms where registration creates a customer ID used by downstream forms?
- How do you match customer records when input is partial or inconsistent (e.g., "Bob" vs "Robert")?
- How would you measure similarity between two party records for duplicate detection?
- What issues occur if duplicate party records are created for the same person?
- How do you handle sensitive banking data like account numbers (tokenization, encryption, masking)?
- How do you secure PII in the database?
- How do multiple pods/instances safely share one database?
- How do you store S3 object keys/URLs in the database?

### JPA / Hibernate

- What is Spring Data JPA? How does Spring Boot integrate with databases?
- How do you configure a DataSource in Spring Boot?
- Explain how to use Spring Data repositories.
- What is the difference between `@Entity`, `@Table`, and `@Id`?
- How do you define JPA entities with PK/FK relationships (Employee ↔ Address one-to-many)?
- Have you worked with cascading options in JPA? What are the benefits of cascade types?
- How do you delete a parent (customer) and all its children (billings) by passing only the parent ID (cascade delete)?
- What is the advantage of cascade delete at the entity level?
- What is the difference between native queries and JPA/JPQL queries — when would you use a native query?
- How do you handle database migrations in Spring Boot (Flyway / Liquibase)?
- What are Spring Boot's data access features (transaction management, CRUD)?
- How do you solve the N+1 query problem in Spring Data JPA?
- What is the difference between lazy and eager loading in JPA?
- What are the first-level and second-level caches in Hibernate?
- What is the difference between `save()`, `persist()`, and `merge()`?
- How does optimistic locking with `@Version` work, and what exception do you get on a conflict?
- What is the difference between `CrudRepository`, `JpaRepository`, and `PagingAndSortingRepository`?

### PL/SQL (Oracle)

- Why do we need PL/SQL procedures — what problems do they solve?
- How comfortable are you with Oracle, including stored procedures?
- How do you handle exceptions in PL/SQL stored procedures (`BEGIN … EXCEPTION … END`)?
- Can you have multiple exception handlers like Java catch blocks? How do you handle unknown exceptions (`WHEN OTHERS`)?
- Describe a complex stored procedure or package you developed — what made it complex?
- What is the difference between a stored procedure and a function in PL/SQL?
