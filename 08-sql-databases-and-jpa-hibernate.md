# SQL, Databases & JPA/Hibernate

61 questions. Each answer is one or two technical points.

### SQL Queries

- **Write an SQL query that joins three related tables, filters by specific values, and selects a few columns from each.**

  - `SELECT e.name, d.name, p.title FROM employee e JOIN department d ON d.id = e.dept_id JOIN project p ON p.id = e.project_id WHERE d.location = 'Austin' AND p.active = 1`.
  - The join condition belongs in `ON`. A filter on one table belongs in `WHERE`. Select only the columns the caller needs.

- **Can you provide SQL syntax for a join? For a self-join?**

  - `SELECT e.name, d.name FROM employee e INNER JOIN department d ON d.id = e.dept_id`.
  - A self-join uses the same table twice: `SELECT e.name, m.name FROM employee e LEFT JOIN employee m ON m.id = e.manager_id`.

- **Write a query to count the number of employees in each department.**

  - `SELECT dept_id, COUNT(*) FROM employee GROUP BY dept_id`.
  - A department with zero employees does not appear. A `LEFT JOIN` from department is what includes the zeros.

- **Write a query to get the total salary for each department.**

  - `SELECT dept_id, SUM(salary) FROM employee GROUP BY dept_id`.
  - `SUM` ignores null salaries. `GROUP BY` is required for the department column.

- **What is the SQL syntax to find duplicate records in a table?**

  - `SELECT email, COUNT(*) FROM customer GROUP BY email HAVING COUNT(*) > 1`.
  - To see the rows, join that result back to the table on the duplicated key.

- **How do you get the most recent transaction for each account?**

  - `SELECT * FROM (SELECT t.*, ROW_NUMBER() OVER (PARTITION BY account_id ORDER BY txn_time DESC) AS rn FROM transaction t) x WHERE rn = 1`.
  - `PARTITION BY` restarts the numbering on each account, and `ORDER BY txn_time DESC` makes the newest row number 1. An index on `(account_id, txn_time)` supports that ordering.

- **What is the difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`?**

  - `ROW_NUMBER` assigns a unique number to every row, even when the ordered values are equal.
  - `RANK` gives ties the same number and then skips: 1, 1, 3. `DENSE_RANK` does not skip: 1, 1, 2.

- **What does an index make easier and what does it make harder?**

  - An index makes a selective lookup, a range, and an ordered read faster.
  - It makes every insert, update, and delete slower, and it uses disk. A column with few distinct values is a poor index.

- **Why is indexing important, and why wouldn't you index every column?**

  - Without an index the database reads the whole table. The right index turns that into a small lookup.
  - Every index is maintained on writes. Too many indexes slow the transaction and waste space. I index the columns in real `WHERE`, `JOIN`, and `ORDER BY` clauses.

- **What is the difference between `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, and `FULL OUTER JOIN`?**

  - `INNER JOIN` keeps only rows that match on both sides. `LEFT JOIN` keeps every left row and fills the right with null when there is no match.
  - `RIGHT JOIN` is the mirror of left. `FULL OUTER JOIN` keeps unmatched rows from both sides. I write left joins so the preserved table is obvious.

- **What is the difference between `WHERE` and `HAVING`?**

  - `WHERE` filters rows before the grouping.
  - `HAVING` filters groups after `GROUP BY`. `HAVING COUNT(*) > 1` is legal. `WHERE COUNT(*) > 1` is not.

- **When would you use a subquery instead of a join?**

  - A subquery when I need a single value, such as a salary above the average, or an `EXISTS` check.
  - A join when I need columns from both tables. The optimizer often turns one into the other. I pick the form that states the question.

- **What is database normalization, and why does it matter?**

  - Normalization removes repeated facts. First normal form keeps values atomic. Second removes a dependency on part of a key. Third removes a dependency on a non-key column.
  - It matters because one fact stored twice will be updated in only one place. I denormalize a read model on purpose, not by accident.

- **What types of joins are available in Oracle? What is a left join and what are its use cases?**

  - Oracle supports inner, left, right, full, cross, and self joins. I use ANSI `JOIN` syntax, not the old `(+)` operator.
  - A left join keeps every employee even when the department row is missing. I use it for an optional relationship and for a report that must list the zeros.

- **If a query is taking too long to execute in an Oracle environment, where would you start looking?**

  - `EXPLAIN PLAN` and `DBMS_XPLAN.DISPLAY_CURSOR` for a full table scan that should be an index, and for a bad join order.
  - Then stale stats, a missing predicate, and a query that returns far more rows than the screen shows.

- **Your query is taking 10 seconds — how do you optimize it (execution plan via `EXPLAIN PLAN`/`DBMS_XPLAN`, full table scan vs index scan, stale statistics, missing pagination, N+1 queries)?**

  - Read the actual plan. A full scan of a large table, a cardinality that is wildly wrong, or stats that were never gathered is the usual cause.
  - Add the selective index, gather stats, page the result, and stop an N+1 that runs the query once per row from the application.

- **How did you optimize SQL queries and improve performance for high-volume transactional systems?**

  - Index the access path, keep transactions short, and page every list. A batch job does not run the online query.
  - I check the plan under production-like volume. An index that helps a lookup can slow the insert path, so I measure both.

- **What is a critical vulnerability related to improper input validation or SQL injection you have faced?**

  - SQL built by concatenating a request parameter. The fix is a bind variable, in JDBC a `?` and in JPA a named parameter.
  - Validation rejects a bad shape. It does not replace the bind. A native query with a concatenated `ORDER BY` is the same hole.

### Large Data & Concurrency Scenarios

- **You have 10 million records to update — how do you do it without crashing the system (batching, off-peak, partitioning)?**

  - Update in batches of a few thousand, commit each batch, and run it off peak. One transaction of 10 million rows fills undo and locks the table.
  - If the table is partitioned, update a partition at a time. The online traffic keeps a path that does not scan the rows I am rewriting.

- **If two users update the same record at the same time, what happens? How do you handle it (optimistic vs pessimistic locking)?**

  - Without a strategy the last commit wins and the first user's change disappears.
  - Optimistic locking uses a version column and fails the second update. Pessimistic locking is `SELECT FOR UPDATE`, so the second transaction waits. I use optimistic for a web edit.

- **How do you prevent duplicate transactions in the database (unique constraints, idempotency keys)?**

  - A unique constraint on the business key, or on the idempotency key the client sent.
  - The second insert fails. The application treats that failure as "already done" and returns the first result.

- **How do you handle database connection pool exhaustion?**

  - A leak, a pool smaller than the concurrent work, or a transaction held open during a remote call. I find which one from the pool metrics and a thread dump.
  - The fix is to close the leak and shorten the transaction. Raising the pool until it passes the database's max connections just moves the failure.

- **What is connection pooling, and why is it important?**

  - The pool keeps a set of open connections and lends them out. HikariCP is the pool Boot uses.
  - Opening a connection per request is slow and can exhaust the database. The pool size times the number of instances must stay under the database limit.

- **What are the ACID properties of a transaction?**

  - Atomic: all of the changes commit, or none do. Consistent: the database moves from one valid state to another.
  - Isolated: concurrent transactions do not see each other's half-finished work, to the level the isolation level promises. Durable: a committed change survives a crash.

- **What is the difference between strong consistency and eventual consistency?**

  - Strong consistency means a read after a commit sees that commit.
  - Eventual consistency means a replica, or another service's copy, catches up later. Kafka consumers and read replicas are eventual. A payment balance is read from the primary.

### Database Design

- **What types of databases have you worked with (Oracle, PostgreSQL, DB2, MongoDB)?**

  - PostgreSQL and Oracle for transactional systems. DB2 on systems that were already on it.
  - MongoDB for a document that is always read by its id and whose fields vary. The system of record for money stayed relational.

- **Which database is used where in your project (transactional vs analytics vs logs/events)?**

  - PostgreSQL for the transactions the service owns. The warehouse, fed by events, is for reporting.
  - Logs go to the log platform, not to the transactional database. Kafka holds the event stream for the days in its retention.

- **How would you design tables for forms + file metadata (one-to-many relationship)?**

  - A `form` table and a `form_file` table with `form_id` as a foreign key. The file row stores the name, the content type, and the S3 key.
  - The bytes do not go in the table. Deleting the form decides, explicitly, whether the file rows and the objects go too.

- **How do you design a schema for 20 forms with different field structures — single table + JSON column vs separate tables per form?**

  - A shared `form` table for the common columns, plus a JSON column, when the extra fields are stored and shown but rarely queried.
  - A table per form when those fields are constrained, indexed, and joined. Twenty rigid tables for twenty screens that change every quarter is the option I avoid.

- **How do you model related forms where registration creates a customer ID used by downstream forms?**

  - Registration inserts the customer and returns the id. Every later form stores `customer_id` as a foreign key.
  - Downstream forms do not copy the customer's name and address as their own source of truth. They reference the customer.

- **How do you match customer records when input is partial or inconsistent (e.g., "Bob" vs "Robert")?**

  - Exact match on a strong key first: date of birth plus a national id, or an email that has been verified.
  - A nickname and a fuzzy name are a candidate, shown to a person. I do not auto-merge Bob and Robert on the name alone.

- **How would you measure similarity between two party records for duplicate detection?**

  - A score: exact match on date of birth and the last four of an id, plus Jaro-Winkler or a phonetic match on the name.
  - Above a high threshold, a reviewer merges them. The function is a candidate generator, not an automatic collapse.

- **What issues occur if duplicate party records are created for the same person?**

  - History splits across two ids. A payment, a claim, or a legal hold can land on the wrong one.
  - Reports double-count the person. Merging later has to move every child row and keep an audit of the old id.

- **How do you handle sensitive banking data like account numbers (tokenization, encryption, masking)?**

  - The full account number is encrypted or replaced with a token from a vault. The database stores the token and the last four.
  - The UI and the logs show the mask. The clear value is fetched only by the flow that must send it, and it is not written to a log.

- **How do you secure PII in the database?**

  - Encryption at rest, column encryption for the sensitive fields, and a role that can read them separate from the role that serves the app.
  - Non-production gets masked data. Access is audited. A query from a person uses a path that is logged.

- **How do multiple pods/instances safely share one database?**

  - Each pod has a pool. The sum of those pools stays under the database max, with room for the admin and the migrations.
  - They rely on transactions and row locks, not on a JVM lock. RDS Proxy or PgBouncer sits in front when the pod count would open too many connections.

- **How do you store S3 object keys/URLs in the database?**

  - Store the bucket and the object key. Build the URL when you need it, usually as a short-lived pre-signed URL.
  - A stored public URL breaks when the bucket, the region, or the CDN host changes, and it can leak a private object.

### JPA / Hibernate

- **What is Spring Data JPA? How does Spring Boot integrate with databases?**

  - Spring Data JPA builds a repository implementation from an interface. Hibernate is the JPA provider underneath.
  - Boot auto-configures the DataSource, the entity manager, and transaction management from `spring.datasource.*`.

- **How do you configure a DataSource in Spring Boot?**

  - `spring.datasource.url`, `username`, and `password`, plus the driver. Hikari is the pool, and `maximum-pool-size` is the setting I actually choose.
  - The password comes from the environment or a secret, not from a committed file. A second database is a second DataSource bean.

- **Explain how to use Spring Data repositories.**

  - An interface extends `JpaRepository<Claim, Long>`. A method name such as `findByStatus` becomes a query.
  - A query that the name cannot express is `@Query`. A very specific SQL statement is a native query. The service calls the repository inside a transaction.

- **What is the difference between `@Entity`, `@Table`, and `@Id`?**

  - `@Entity` marks the class as a persistent type. `@Table` sets the table name when it is not the default.
  - `@Id` marks the primary key. `@GeneratedValue` says how that key is produced.

- **How do you define JPA entities with PK/FK relationships (Employee ↔ Address one-to-many)?**

  - `Employee` has `@OneToMany(mappedBy = "employee")`. `Address` has `@ManyToOne` and `@JoinColumn(name = "employee_id")`.
  - The foreign key lives on the address table. The many side owns the relationship. I keep the collection lazy.

- **Have you worked with cascading options in JPA? What are the benefits of cascade types?**

  - `CascadeType.PERSIST`, `MERGE`, `REMOVE`, and `ALL` copy that operation from the parent to the children.
  - The benefit is one `save` of the parent persists new children. The risk is a remove that deletes more than you meant. I cascade persist on a true aggregate and I am careful with remove.

- **How do you delete a parent (customer) and all its children (billings) by passing only the parent ID (cascade delete)?**

  - `cascade = REMOVE` and `orphanRemoval = true` on the collection, then delete the customer. Hibernate deletes the children it manages.
  - For a large collection I use a bulk delete or `ON DELETE CASCADE` on the foreign key. Loading every billing into memory just to delete the customer is the failure mode.

- **What is the advantage of cascade delete at the entity level?**

  - The persistence context stays consistent: the parent and the children leave together, and orphan removal deletes a child you dropped from the collection.
  - The database foreign key is still the backstop. Cascade in JPA does not replace it, and it can issue one delete per child.

- **What is the difference between native queries and JPA/JPQL queries — when would you use a native query?**

  - JPQL speaks entities and is portable. A native query is SQL for that database.
  - I use native SQL for a window function, a hint, or a statement the provider generates badly. The result is mapped with a `@SqlResultSetMapping` or a projection. I still bind parameters.

- **How do you handle database migrations in Spring Boot (Flyway / Liquibase)?**

  - Flyway runs versioned SQL in `db/migration` at startup, in order, and records them in `flyway_schema_history`.
  - A shipped migration is not edited. A change is a new version. Liquibase does the same job with a changelog. I use one of them, not Hibernate `ddl-auto`, in any shared environment.

- **What are Spring Boot's data access features (transaction management, CRUD)?**

  - Declarative transactions with `@Transactional`, repositories that give you CRUD, and Hikari for the pool.
  - Boot wires those from the starter. A write method is `@Transactional`. A read method is `@Transactional(readOnly = true)`.

- **How do you solve the N+1 query problem in Spring Data JPA?**

  - A loop that touches a lazy association runs one query per row. That is the N+1.
  - Fix it with a join fetch, an `@EntityGraph`, or `@BatchSize`. I look at the SQL log to confirm it became one query. Paging and a join fetch together need care because the page is applied in memory.

- **Does Spring Boot prevent N+1 queries on its own?**

  - No. Boot wires JPA. A lazy association touched in a loop still runs one query per parent.
  - The fix is in the query: `JOIN FETCH` or `@EntityGraph`. I confirm it in the SQL log.

- **What is the difference between lazy and eager loading in JPA?**

  - Lazy loads the association on first use, and it needs an open session. Outside the session that access throws `LazyInitializationException`.
  - Eager loads it with the parent, every time. `@OneToMany` defaults to lazy. `@ManyToOne` defaults to eager, and I switch that to lazy.

- **What are the first-level and second-level caches in Hibernate?**

  - The first-level cache is the persistence context. An entity loaded twice in one session is the same instance. It dies with the session.
  - The second-level cache is shared across sessions and is off until you add a provider. I turn it on only for data that is read constantly and changes rarely.

- **What is the difference between `save()`, `persist()`, and `merge()`?**

  - `persist` inserts a new entity and makes it managed. It is a JPA call.
  - `merge` copies a detached entity into a managed one and returns that managed copy. Spring Data `save` calls `persist` for a new entity and `merge` for a detached one.

- **How does optimistic locking with `@Version` work, and what exception do you get on a conflict?**

  - `@Version` adds a column. An update is `WHERE id = ? AND version = ?`, and it sets the version one higher.
  - Zero rows updated means someone else committed. Hibernate throws `OptimisticLockException`, which Spring wraps as `ObjectOptimisticLockingFailureException`. The caller reloads and retries or tells the user.

- **What is the difference between `CrudRepository`, `JpaRepository`, and `PagingAndSortingRepository`?**

  - `CrudRepository` is create, read, update, and delete. `PagingAndSortingRepository` adds page and sort.
  - `JpaRepository` extends both and adds JPA operations such as `flush` and `getReferenceById`. A Spring Data repository I declare extends `JpaRepository`.

### PL/SQL (Oracle)

- **Why do we need PL/SQL procedures — what problems do they solve?**

  - A procedure runs next to the data, so a set-based update does not pull millions of rows into the application.
  - It also enforces a rule every client must pass through. I still keep ordinary business flow in the service. The procedure is for the work that is wasteful over the network.

- **How comfortable are you with Oracle, including stored procedures?**

  - Comfortable reading and writing a procedure, a package, and a cursor, and comfortable deciding the work belongs in SQL instead.
  - I would rather have a set-based statement than a cursor loop. I know how the procedure is called from JDBC and how its exceptions surface.

- **How do you handle exceptions in PL/SQL stored procedures (`BEGIN … EXCEPTION … END`)?**

  - `BEGIN ... EXCEPTION WHEN NO_DATA_FOUND THEN ... WHEN DUP_VAL_ON_INDEX THEN ... END`.
  - I log the error with `SQLERRM` and the business key, then re-raise unless that handler can honestly recover.

- **Can you have multiple exception handlers like Java catch blocks? How do you handle unknown exceptions (`WHEN OTHERS`)?**

  - Yes. Each `WHEN` is one handler, and the first match wins. An `OTHERS` handler is the catch-all.
  - `WHEN OTHERS` that swallows the error hides the failure. I log it and `RAISE`, so the caller still sees it.

- **Describe a complex stored procedure or package you developed — what made it complex?**

  - A package that posted a batch of transactions: validate, lock the parent row, insert the children, and write an audit row, with a partial-failure path per item.
  - The complexity was the set of locks and the rule for which items commit when one item is bad. A cursor over the whole table would have been the wrong design.

- **What is the difference between a stored procedure and a function in PL/SQL?**

  - A function returns a value and can be used in a SQL expression. It should not change data if you call it from SQL.
  - A procedure does not return a value through the return keyword. It takes `IN` and `OUT` parameters and is the place for a change.
