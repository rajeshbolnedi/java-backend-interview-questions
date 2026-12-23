# Spring Data JPA & Hibernate

54 questions. Each answer is one or two technical points.

### JPA, Hibernate, and Spring Data

- **What is the difference between JPA, Hibernate, and Spring Data JPA?**

  - JPA is the specification: entities, `EntityManager`, and JPQL. Hibernate is a provider that implements JPA.
  - Spring Data JPA sits on top. You declare a repository interface, and Spring builds the implementation that calls the provider.

- **What is Spring Data JPA? How does Spring Boot integrate with databases?**

  - Spring Data JPA builds a repository implementation from an interface. Hibernate is the JPA provider underneath.
  - Boot auto-configures the DataSource, the entity manager, and transaction management from `spring.datasource.*`.

- **Explain how to use Spring Data repositories.**

  - An interface extends `JpaRepository<Claim, Long>`. A method name such as `findByStatus` becomes a query.
  - A query that the name cannot express is `@Query`. A very specific SQL statement is a native query. The service calls the repository inside a transaction.

- **What is the difference between `CrudRepository`, `PagingAndSortingRepository`, and `JpaRepository`?**

  - `CrudRepository` is create, read, update, and delete. `PagingAndSortingRepository` adds page and sort.
  - `JpaRepository` extends both and adds JPA operations such as `flush` and `getReferenceById`. A Spring Data repository I declare extends `JpaRepository`.

- **How do derived query methods work?**

  - Spring Data parses the method name. `findByStatusAndAmountGreaterThan` becomes a `WHERE` on those properties.
  - The property names must match the entity. A name the parser cannot read fails at startup, not on the first request.

- **When do you use `@Query` instead of a derived method name?**

  - When the name would be long, or the query needs a join, a constructor expression, or a specific order the name cannot say cleanly.
  - JPQL is the default. `nativeQuery = true` is for SQL the provider cannot express.

- **What is the difference between native queries and JPQL — when would you use a native query?**

  - JPQL speaks entities and is portable. A native query is SQL for that database.
  - I use native SQL for a window function, a hint, or a statement the provider generates badly. The result is mapped with a `@SqlResultSetMapping` or a projection. I still bind parameters.

- **What does `@Modifying` do, and why do you often add `clearAutomatically`?**

  - A bulk `UPDATE` or `DELETE` query needs `@Modifying`. Without it, Spring Data treats the method as a select.
  - The persistence context still holds the old entities. `clearAutomatically = true` drops them so the next read does not return stale state.

- **What is the difference between `Page` and `Slice`?**

  - `Page` runs a count query and knows the total number of rows.
  - `Slice` only knows whether another page exists. I use `Slice` when the count is expensive and the UI only needs next and previous.

- **What is a projection in Spring Data JPA?**

  - A projection returns only the columns the caller needs, as an interface, a DTO, or a dynamic type.
  - It avoids loading a full entity graph when the screen shows three fields.

- **What is a Specification, and when would you use one?**

  - A `Specification` builds a Criteria predicate you can combine with `and` and `or`.
  - I use it for a search screen with optional filters. A fixed query stays a derived method or `@Query`.

### Entities and Mapping

- **What is the difference between `@Entity`, `@Table`, and `@Id`?**

  - `@Entity` marks the class as a persistent type. `@Table` sets the table name when it is not the default.
  - `@Id` marks the primary key. `@GeneratedValue` says how that key is produced.

- **What are the JPA entity states?**

  - Transient: `new`, not known to the persistence context. Managed: loaded or persisted, and dirty checking applies.
  - Detached: the context is closed or the entity was detached. Removed: scheduled for delete on flush.

- **Why does a JPA entity need a no-arg constructor?**

  - The provider creates the instance by reflection when it loads a row, then sets the fields.
  - The constructor can be `protected`. It does not have to be public.

- **How should `equals` and `hashCode` work on a JPA entity?**

  - Do not base them on a generated id that is null before persist, and do not use every mutable field.
  - A stable business key is the usual choice. If there is none, identity equality is safer than a hash that changes while the entity sits in a `HashSet`.

- **Why is Lombok `@Data` a bad fit for a JPA entity?**

  - `@Data` writes `equals`, `hashCode`, and `toString` from every field. A lazy association in `toString` can load the graph or throw.
  - Mutable fields in `equals` also break a `HashSet` after the entity changes. I use getters, setters, and an explicit equality rule.

- **What is the difference between `GenerationType.IDENTITY` and `SEQUENCE`?**

  - `IDENTITY` asks the database for the key on insert. Hibernate often cannot batch those inserts, because it needs the id back immediately.
  - `SEQUENCE` takes ids from a sequence, so inserts can be batched. I prefer a sequence on PostgreSQL and Oracle.

- **When would you use `GenerationType.UUID` for a primary key?**

  - When the id must be unique across services and the database should not hand out a sequence. Hibernate generates the UUID before insert.
  - A random UUID is a poor clustered index key because inserts land all over the index. For a large table I prefer a time-ordered UUID, or a sequence if one database owns the ids.

- **What is the difference between `@IdClass` and `@EmbeddedId`?**

  - Both map a composite primary key. `@IdClass` repeats the key fields on the entity.
  - `@EmbeddedId` puts those fields in an embeddable object. I use `@EmbeddedId` when the key is passed around as one value.

- **What is an `@Embeddable`, and when do you use one?**

  - An embeddable is a value object stored in the owner table, such as an address with street and city columns.
  - It has no table and no id of its own. A separate entity is the right choice when the value has its own lifecycle.

- **What is the difference between `@MappedSuperclass` and entity inheritance?**

  - `@MappedSuperclass` shares fields with subclasses. It is not an entity and has no table.
  - `@Inheritance` maps a real hierarchy. `SINGLE_TABLE` is one table with a discriminator. `JOINED` is a table per class. `TABLE_PER_CLASS` repeats the parent columns.

### Relationships and Fetching

- **How do you define JPA entities with PK/FK relationships (Employee ↔ Address one-to-many)?**

  - `Employee` has `@OneToMany(mappedBy = "employee")`. `Address` has `@ManyToOne` and `@JoinColumn(name = "employee_id")`.
  - The foreign key lives on the address table. The many side owns the relationship. I keep the collection lazy.

- **What is the owning side of a relationship?**

  - The owning side is the side with the foreign key, or the side that does not use `mappedBy`.
  - Hibernate writes the foreign key from the owner. Updating only the inverse collection does not save the link.

- **How do you keep both sides of a bidirectional relationship in sync?**

  - A helper on the parent sets the child and adds the child to the collection, and sets the child's parent reference.
  - Without that, the in-memory graph and the foreign key disagree until the next reload.

- **How do you map a many-to-many relationship?**

  - `@ManyToMany` with a join table. One side owns the mapping. The other uses `mappedBy`.
  - If the join itself has columns, such as a quantity or a created date, I map the join table as its own entity.

- **Have you worked with cascading options in JPA? What are the benefits of cascade types?**

  - `CascadeType.PERSIST`, `MERGE`, `REMOVE`, and `ALL` copy that operation from the parent to the children.
  - The benefit is one `save` of the parent persists new children. The risk is a remove that deletes more than you meant. I cascade persist on a true aggregate and I am careful with remove.

- **What is the difference between `cascade = REMOVE` and `orphanRemoval`?**

  - `REMOVE` deletes the children when the parent is deleted.
  - `orphanRemoval` also deletes a child that was removed from the collection. A child dropped from the list stays in the database without it.

- **How do you delete a parent and all its children by passing only the parent ID?**

  - `cascade = REMOVE` and `orphanRemoval = true` on the collection, then delete the parent. Hibernate deletes the children it manages.
  - For a large collection I use a bulk delete or `ON DELETE CASCADE` on the foreign key. Loading every child into memory just to delete the parent is the failure mode.

- **What is the difference between lazy and eager loading in JPA?**

  - Lazy loads the association on first use, and it needs an open session. Outside the session that access throws `LazyInitializationException`.
  - Eager loads it with the parent, every time. `@OneToMany` defaults to lazy. `@ManyToOne` defaults to eager, and I switch that to lazy.

- **What causes `LazyInitializationException`, and how do you fix it?**

  - Code touches a lazy association after the persistence context is closed. The common case is a controller or a JSON serializer reading a collection the service did not load.
  - Load what the use case needs inside the transaction, with a join fetch, an entity graph, or a DTO query. I do not turn the association eager to hide it.

- **What is Open Session in View, and why do you turn it off?**

  - Open Session in View keeps the persistence context open until the web request finishes, so a lazy load in the view still works.
  - That hides N+1 queries and holds a database connection for the whole request. I set `spring.jpa.open-in-view=false` and fetch in the service.

- **How do you solve the N+1 query problem in Spring Data JPA?**

  - A loop that touches a lazy association runs one query per row. That is the N+1.
  - Fix it with a join fetch, an `@EntityGraph`, or `@BatchSize`. I look at the SQL log to confirm it became one query. Paging and a join fetch together need care because the page is applied in memory.

- **Does Spring Boot prevent N+1 queries on its own?**

  - No. Boot wires JPA. A lazy association touched in a loop still runs one query per parent.
  - The fix is in the query: `JOIN FETCH` or `@EntityGraph`. I confirm it in the SQL log.

- **What is the difference between `JOIN FETCH` and `@EntityGraph`?**

  - `JOIN FETCH` is written into the JPQL and loads that association in the same query.
  - `@EntityGraph` declares the fetch plan on the repository method and leaves the query simpler. Both exist to stop a lazy load from becoming N+1.

- **What is `MultipleBagFetchException`, and how do you avoid it?**

  - Hibernate cannot fetch two `List` collections in one query. The join multiplies the rows and the bags cannot be told apart.
  - Fetch one collection in the query, and load the other with a second query or `@BatchSize`. A `Set` avoids the bag problem, but two large joins can still explode the row count.

### Persistence Context and Hibernate

- **How does Hibernate ORM work?**

  - Hibernate maps an entity class to a table. A load returns a managed object, and a change to that object is tracked in the persistence context.
  - On flush, Hibernate compares the current state with the snapshot and writes the SQL. The application works with objects. Hibernate writes the rows.

- **What is the persistence context?**

  - It is the first-level cache and the set of managed entities for one `EntityManager`.
  - The same row loaded twice in that context is the same Java instance. It ends when the context closes.

- **What are the first-level and second-level caches in Hibernate?**

  - The first-level cache is the persistence context. An entity loaded twice in one session is the same instance. It dies with the session.
  - The second-level cache is shared across sessions and is off until you add a provider. I turn it on only for data that is read constantly and changes rarely.

- **What is dirty checking?**

  - Hibernate snapshots a managed entity when it loads it. On flush it compares the current state and writes an `UPDATE` for what changed.
  - You do not call `save` to persist a change to a managed entity. The change is written because the entity is managed.

- **What is the difference between `flush` and commit?**

  - `flush` sends the SQL to the database. The transaction can still roll back.
  - Commit ends the transaction and makes the change durable. A flush before a query makes that query see writes that were still only in memory.

- **What is the difference between `save()`, `persist()`, and `merge()`?**

  - `persist` inserts a new entity and makes it managed. It is a JPA call.
  - `merge` copies a detached entity into a managed one and returns that managed copy. Spring Data `save` calls `persist` for a new entity and `merge` for a detached one.

- **What is the difference between `find` and `getReferenceById`?**

  - `find` hits the database, or the persistence context, and returns the entity or null.
  - `getReferenceById` returns a proxy and does not load the row until a field is touched. I use it when I only need to set a foreign key.

- **What is the difference between `EntityManager` and Hibernate `Session`?**

  - `EntityManager` is the JPA API. `Session` is Hibernate's API and extends the same idea.
  - In a Spring Boot app I use `EntityManager` or a repository. I drop to `Session` only for a Hibernate feature the JPA API does not expose.

- **What is the difference between JPQL, HQL, and the Criteria API?**

  - JPQL is the JPA query language over entities. HQL is Hibernate's version and is a superset of JPQL.
  - Criteria builds the query in Java. I use it when the predicates are assembled at runtime and a Specification is not enough.

- **What does `hibernate.jdbc.batch_size` do?**

  - It groups inserts or updates into JDBC batches instead of one round trip per row.
  - Batching works with a sequence id. `IDENTITY` often disables it, because Hibernate needs each generated key immediately. I also set `order_inserts` so the batches group by table.

- **Why is `spring.jpa.hibernate.ddl-auto=update` unsafe in a shared environment?**

  - Hibernate changes the schema from the entities, with no review and no reliable rollback. It can miss a rename and leave an old column behind.
  - Shared environments use Flyway or Liquibase. `ddl-auto` stays `validate` or `none` outside a local throwaway database.

- **What is the Hibernate query cache, and when is it worth turning on?**

  - The query cache stores the result ids of a query, and the second-level cache stores the entities those ids point to.
  - It helps a repeated read of rarely changed data. A write to the table invalidates it, so a busy write table gains nothing.

### Transactions, Locking, and Performance

- **Where should `@Transactional` live: the repository or the service?**

  - The service method is the unit of work. It can call several repositories and still commit or roll back once.
  - Spring Data already makes a repository write transactional. A read-only service method keeps the persistence context open for the lazy loads that use case needs.

- **What does `@Transactional(readOnly = true)` change?**

  - It marks the transaction read-only. Hibernate can skip dirty-check snapshots, and some databases can route the read to a replica.
  - It is not a security control. A write inside that method is a bug, and the flag does not replace authorization.

- **How does optimistic locking with `@Version` work, and what exception do you get on a conflict?**

  - `@Version` adds a column. An update is `WHERE id = ? AND version = ?`, and it sets the version one higher.
  - Zero rows updated means someone else committed. Hibernate throws `OptimisticLockException`, which Spring wraps as `ObjectOptimisticLockingFailureException`. The caller reloads and retries or tells the user.

- **When do you use pessimistic locking in JPA?**

  - `LockModeType.PESSIMISTIC_WRITE` runs `SELECT FOR UPDATE` and holds the row until the transaction ends.
  - I use it when two requests must not both pass the same check, such as taking the last seat. The transaction stays short, or everyone else waits.

- **How do you avoid loading a large entity graph for a list screen?**

  - Query a DTO or a projection with only the columns the list shows. Do not load the entity and then touch lazy collections in the serializer.
  - Page the query. An unbounded `findAll` is how a list endpoint becomes a memory problem.

- **How do you log the SQL Hibernate actually runs?**

  - `logging.level.org.hibernate.SQL=DEBUG` shows the statements. Bind values need the binder logger, and I turn that on only while debugging.
  - `spring.jpa.show-sql=true` prints to stdout with no category. The logger is the one I can leave configured and switch by level.

- **How do you test a Spring Data repository?**

  - `@DataJpaTest` loads JPA and the repositories, and rolls each test back. I use Testcontainers when the query depends on PostgreSQL behavior H2 will not catch.
  - The test asserts the rows the query returns. A mock of the repository does not test the query.

## System flow

```mermaid
flowchart LR
  subgraph request [Request]
    service[Transactional service] --> repo[Repository]
    repo --> query[JPQL or derived query]
    query --> em[EntityManager]
    em --> pc[Persistence context]
    pc --> cache1[First-level cache]
    cache1 --> entity[Managed entity]
    entity --> fetch[Fetch and entity graph]
  end
  subgraph write [Write]
    entity --> dirty[Dirty check]
    dirty --> flush[Flush]
    flush --> sql[SQL and JDBC batch]
    sql --> jdbc[JDBC]
    jdbc --> db[(Database)]
    service --> lock[Version or pessimistic lock]
    lock --> commit[Commit]
    commit --> flush
  end
  subgraph response [Response]
    db --> jdbc
    jdbc --> hydrate[Hydrate entity]
    hydrate --> pc
    pc --> cache2[Second-level cache]
    cache2 --> pc
    pc --> repo
    repo --> service
    db --> commit
  end
```
