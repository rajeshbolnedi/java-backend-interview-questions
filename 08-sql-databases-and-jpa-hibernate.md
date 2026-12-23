# SQL & Databases

77 questions. Each answer is one or two technical points.

### SQL Queries

- **What is SQL, and how is it different from a NoSQL database?**

  - SQL is the language for a relational database: tables, rows, and queries. The schema is declared, and a transaction can update several tables together.
  - A NoSQL store, such as MongoDB, keeps documents or keys and relaxes the fixed schema. I use SQL when the data has relationships and money or status must stay consistent.

- **What are DDL, DML, and DCL?**

  - DDL changes structure: `CREATE`, `ALTER`, `DROP`. DML changes rows: `SELECT`, `INSERT`, `UPDATE`, `DELETE`.
  - DCL grants access: `GRANT` and `REVOKE`. A migration file is mostly DDL plus the DML that backfills data.

- **What are a primary key and a foreign key?**

  - A primary key uniquely identifies a row and cannot be null. A foreign key points at a primary key in another table and keeps the relationship valid.
  - I add an index on the foreign key when queries filter or join on it. The database does not always create that index for me.

- **What do `GROUP BY`, `ORDER BY`, and aggregate functions do?**

  - `GROUP BY` collapses rows that share a value. `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` compute one result per group. `HAVING` filters those groups.
  - `ORDER BY` sorts the result. A column in the select list must be grouped or aggregated.

- **How do you insert and update rows?**

  - `INSERT INTO account (id, status) VALUES (1, 'OPEN')` adds a row. `UPDATE account SET status = 'CLOSED' WHERE id = 1` changes matching rows.
  - An `UPDATE` without `WHERE` changes every row. I check the predicate before I run it.

- **What is a view, and how is it different from a materialized view?**

  - A view is a stored query. Reading it runs that query. It does not store a second copy of the rows.
  - A materialized view stores the result and must be refreshed. I use it for a heavy report that can be slightly stale.

- **How do you handle `NULL` in SQL?**

  - `NULL` means unknown. `= NULL` is never true. I use `IS NULL` or `IS NOT NULL`.
  - `COALESCE(a, b)` returns the first non-null value. An aggregate such as `COUNT(column)` skips nulls. `COUNT(*)` counts rows.

- **What is the difference between `UNION` and `UNION ALL`?**

  - `UNION` appends two result sets and removes duplicate rows. `UNION ALL` keeps duplicates and is cheaper.
  - Both sides must return the same number of columns with compatible types. I use `UNION ALL` unless I need the duplicate removed.

- **What is a CTE, and when do you use a window function?**

  - A CTE is a named subquery in a `WITH` clause. It makes a multi-step query readable. A recursive CTE walks a parent-child tree.
  - A window function such as `ROW_NUMBER() OVER (PARTITION BY account_id ORDER BY created_at DESC)` computes a value per row without collapsing the group.

- **What is a transaction, and what do commit and rollback do?**

  - A transaction is a unit of work. `COMMIT` makes every change in it permanent. `ROLLBACK` undoes them.
  - If the connection drops before commit, the database rolls the transaction back. I keep the transaction short.

- **What are transaction isolation levels?**

  - Read uncommitted can see another transaction's uncommitted write. Read committed sees only committed data. Repeatable read keeps a row stable for the transaction. Serializable behaves as if transactions ran one at a time.
  - Higher isolation reduces anomalies and increases locking or retries. I use the database default unless a specific race needs more.

- **How do you find the second highest salary?**

  - `SELECT MAX(salary) FROM employee WHERE salary < (SELECT MAX(salary) FROM employee)`.
  - `DENSE_RANK` also works when I need the Nth distinct salary: rank the salaries and keep rank 2.

- **How do you model a many-to-many relationship?**

  - A join table holds the two foreign keys, and the pair is the primary key. `student_course(student_id, course_id)` is the usual shape.
  - I do not store a comma-separated list of ids in one column. That list cannot be joined or constrained cleanly.

- **What is a database deadlock, and how do you resolve it?**

  - A deadlock is two transactions each waiting on a lock the other holds. The database detects it and rolls one of them back.
  - I lock rows in the same order in every code path, keep transactions short, and retry the rolled-back transaction.

- **What is the difference between `CHAR`, `VARCHAR`, and `TEXT`?**

  - `CHAR(n)` is fixed length and pads the rest. `VARCHAR(n)` stores up to n characters and uses only the length written.
  - `TEXT` is for a long value with no small fixed limit. I use `VARCHAR` for names and codes, and I do not store a status in `TEXT`.

- **How do `BETWEEN`, `IN`, and `LIKE` work?**

  - `BETWEEN a AND b` matches a range, inclusive. `IN (...)` matches a list. `LIKE` matches a pattern: `%` is any length and `_` is one character.
  - A leading `%` in `LIKE` usually cannot use a normal index. I avoid it on a large table.

- **How do you use `CASE` in SQL?**

  - `CASE WHEN status = 'OPEN' THEN 1 ELSE 0 END` returns a value per row. I use it to label a result or to count a condition inside `SUM`.
  - The branches should return the same type.

- **How do you paginate a SQL query?**

  - `ORDER BY id LIMIT 20 OFFSET 40` returns page 3. A large offset still walks the skipped rows.
  - For a deep page I use keyset pagination: `WHERE id > :last_id ORDER BY id LIMIT 20`.

- **What is a trigger, and when should you use one?**

  - A trigger runs automatically on insert, update, or delete. It can write an audit row the application might forget.
  - I keep triggers small. Business rules hidden in triggers are hard to test and surprise the next developer.

- **What is database sharding?**

  - Sharding splits rows across databases by a key, such as customer id. Each shard holds part of the data.
  - A query that does not include the shard key must ask every shard. I shard only after one database cannot hold the load.

- **What is the difference between OLTP and OLAP?**

  - OLTP is the operational system: short transactions, current rows, many users. OLAP is analytics: large scans, history, and aggregates.
  - I do not run a heavy report on the OLTP primary if it slows the payments path. The report reads a replica or a warehouse.

- **What is denormalization, and when do you use it?**

  - Denormalization stores a repeated value so a read does not join. A claim row might keep the customer name that was printed on it.
  - I denormalize for a measured read problem, and I decide how the copy is updated. Normalization stays the default for data that must stay consistent.

- **How do you calculate a running total?**

  - `SUM(amount) OVER (PARTITION BY account_id ORDER BY posted_at)` adds each row to the total so far for that account.
  - The window keeps every row. `GROUP BY` would collapse them.

- **How do you store hierarchical data in SQL?**

  - An adjacency list stores `parent_id` on each row. A recursive CTE walks the tree.
  - For a deep tree that is read often, a closure table stores every ancestor-descendant pair. I do not scan the whole table in application code to build the tree.

- **What are database roles?**

  - A role is a named set of privileges. I grant the role to users instead of granting each table to each person.
  - The application user can read and write its schema. It is not a superuser.

- **What is a partitioned table?**

  - Partitioning splits one logical table by a key, often a date. A query for one month reads one partition, and old data can be dropped by dropping the partition.
  - The partition key must match how the table is queried. Partitioning is not a substitute for an index.

- **What is ETL?**

  - Extract reads from the source, transform cleans and reshapes the rows, and load writes them to the warehouse or the target table.
  - I make the load idempotent so a rerun does not double the data. A failed step is logged and retried from that step.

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

### Spring Boot Data Access

- **What is JDBC, and how do you connect to a database in Java?**

  - JDBC is the Java API for SQL. The driver implements it for one database.
  - `DriverManager` or a `DataSource` opens a `Connection`. A `PreparedStatement` runs the SQL, and the `ResultSet` is read and closed.

- **What is the role of `DriverManager` in JDBC?**

  - `DriverManager` picks a registered driver that accepts the JDBC URL and returns a `Connection`.
  - A Spring Boot app usually does not call it directly. The pool's `DataSource` opens connections, and the driver is on the classpath.

- **How do you handle transactions in JDBC?**

  - `connection.setAutoCommit(false)`, run the statements, then `commit`. On failure, `rollback`.
  - The connection returns to the pool only after the transaction ends. Spring's `@Transactional` does this around the service method.

- **What is a `PreparedStatement`, and how does it prevent SQL injection?**

  - A `PreparedStatement` sends SQL with `?` placeholders, then binds values separately.
  - The database treats a bound value as data, not as SQL. Concatenating user input into the statement is what allows injection.

- **How do you configure a DataSource in Spring Boot?**

  - `spring.datasource.url`, `username`, and `password`, plus the driver. Hikari is the pool, and `maximum-pool-size` is the setting I actually choose.
  - The password comes from the environment or a secret, not from a committed file. A second database is a second DataSource bean.

- **How do you handle database migrations in Spring Boot (Flyway / Liquibase)?**

  - Flyway runs versioned SQL in `db/migration` at startup, in order, and records them in `flyway_schema_history`.
  - A shipped migration is not edited. A change is a new version. Liquibase does the same job with a changelog. I use one of them, not Hibernate `ddl-auto`, in any shared environment.

- **What are Spring Boot's data access features (transaction management, CRUD)?**

  - Declarative transactions with `@Transactional`, repositories that give you CRUD, and Hikari for the pool.
  - Boot wires those from the starter. A write method is `@Transactional`. A read method is `@Transactional(readOnly = true)`.

JPA and Hibernate questions are in [Spring Data JPA & Hibernate](14-spring-data-jpa-and-hibernate.md).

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

## System flow

```mermaid
flowchart LR
  subgraph request [Request]
    app[Spring Boot] --> ds[DataSource]
    ds --> pool[Connection pool]
    pool --> jdbc[JDBC]
    jdbc --> stmt[PreparedStatement]
    stmt --> parser[Parser]
    parser --> planner[Planner]
    planner --> index[Index]
    index --> tables[Tables and joins]
    tables --> db[(Database)]
  end
  subgraph response [Response]
    db --> tables
    tables --> rows[Rows]
    rows --> stmt
    stmt --> jdbc
    jdbc --> app
  end
  subgraph tx [Transaction]
    app --> begin[Begin]
    begin --> isolate[Isolation]
    isolate --> lock[Lock]
    lock --> wal[Write-ahead log]
    wal --> commit[Commit or rollback]
    commit --> db
    db --> commit
  end
  subgraph schema [Schema]
    migrate[Flyway or Liquibase] --> db
    ddl[DDL] --> tables
    tables --> view[View]
    tables --> part[Partition]
    proc[PL/SQL] --> db
    role[Role] --> db
    pii[Encryption and masking] --> tables
  end
```
