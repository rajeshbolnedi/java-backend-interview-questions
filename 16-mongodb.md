# MongoDB

27 questions. Each answer is one or two technical points.

- **What is MongoDB, and how is it different from a relational database?**

  - MongoDB stores BSON documents in collections. A document can hold nested fields and arrays, and two documents in one collection can differ.
  - A relational database stores rows in a fixed schema and joins tables. I use MongoDB when the record is read as one document and the shape varies. Money and strict relationships stay relational.

- **What are a document, a collection, and `_id`?**

  - A document is one BSON record. A collection is a group of documents, similar to a table without a fixed column list.
  - `_id` is the primary key. MongoDB creates an ObjectId if I do not supply one. I use a business id when the caller already has a stable key.

- **How do you insert, read, update, and delete a document?**

  - `insertOne` adds a document. `find` returns a cursor and `findOne` returns one document. `updateOne` changes matching fields. `deleteOne` removes a match.
  - An update uses operators such as `$set`. Replacing the whole document by accident drops fields the update did not mention.

- **What is the difference between embedding and referencing?**

  - Embedding stores the child inside the parent document. One read returns both, which fits data that is always loaded together and stays small.
  - A reference stores the child's id. I use it when the child is large, shared, or updated on its own. Unbounded arrays inside one document are the usual design mistake.

- **What is an index in MongoDB, and what is a compound index?**

  - An index lets a query find documents without scanning the collection. I index the fields in the filter and the sort.
  - A compound index covers several fields in order. The query must use a prefix of that order. An index that the query cannot use still slows writes.

- **What is the aggregation pipeline?**

  - Aggregation passes documents through stages. `$match` filters, `$group` aggregates, and `$sort` orders the result.
  - I `$match` early so later stages see fewer documents. `$lookup` joins another collection when the data was not embedded.

- **What does `explain` show?**

  - `explain` shows whether the query used an index or scanned the collection, and how many documents it examined.
  - A slow query that examines far more documents than it returns needs an index or a tighter filter.

- **What is a replica set?**

  - A replica set is a primary plus replicas. Writes go to the primary, and the replicas copy the oplog.
  - If the primary fails, the remaining members elect a new one. Reads can go to a replica when the caller accepts slightly stale data.

- **What is sharding in MongoDB?**

  - Sharding splits a collection across shards by a shard key. Each shard is usually a replica set. `mongos` routes the query.
  - I shard when one replica set cannot hold the data or the write load. A bad shard key sends most traffic to one shard.

- **What is write concern?**

  - Write concern says how many members must acknowledge a write. `w: 1` waits for the primary. `w: majority` waits for a majority of the replica set.
  - Majority is the safer choice for data I cannot lose. It is slower than acknowledging only the primary.

- **Does MongoDB support transactions?**

  - Yes. A multi-document transaction commits or rolls back across documents, and on a replica set or a sharded cluster.
  - I still prefer one document when the data belongs together, because a single-document write is already atomic and cheaper.

- **What is the oplog?**

  - The oplog is the capped log of writes on a replica set. Replicas tail it and apply the same changes.
  - A replica that falls too far behind can no longer catch up from the oplog and needs a full resync.

- **How do you secure MongoDB?**

  - Authentication is on, each app has its own user and role, and the port is not public. Connections use TLS.
  - A user that can read one database should not be a cluster admin. Backups are encrypted the same way as the data files.

- **What is the duplicate key error E11000?**

  - E11000 means an insert or update violated a unique index, including a duplicate `_id`.
  - I treat it as a conflict: return the existing row or ask the caller to retry with the same idempotency key. I do not ignore it.

- **When do you choose MongoDB over PostgreSQL?**

  - MongoDB when the unit of work is one document, the fields change often, and the read is by id or a simple filter.
  - PostgreSQL when I need joins, multi-row transactions, and a schema the database enforces. A JSON column in PostgreSQL covers a flexible field without leaving the relational store.

- **How does a Java service talk to MongoDB?**

  - The MongoDB Java driver or Spring Data MongoDB. A repository maps a document class, and the service calls `save` or a query method.
  - The connection string comes from config, and the pool size is set explicitly. I do not open a new client per request.

- **What is a covered query?**

  - A covered query is answered from the index alone. Every field in the filter and the projection is in the index, so MongoDB does not read the document.
  - I use it for a hot lookup that returns a few fields. The index is larger, so I do not cover every query.

- **How do you troubleshoot a slow MongoDB query?**

  - I run `explain` and check for a collection scan, then add or fix the index. I also check whether the working set and the indexes fit in RAM.
  - A query that returns a huge unbounded list needs a limit and pagination. The profiler shows which queries are slow in production.

- **What is the default MongoDB port, and what is BSON?**

  - MongoDB listens on port 27017 by default. I do not leave that port open to the internet.
  - BSON is the binary form of a document. It adds types JSON does not have, such as ObjectId, Date, and Decimal128.

- **What is the difference between `find` and `findOne`, and how do you paginate?**

  - `find` returns a cursor of matching documents. `findOne` returns the first match or null.
  - `limit` and `skip` page through results. A large `skip` is slow, so I page with a range on `_id` or the sort field: `_id > lastSeen`.

- **How do you join collections with `$lookup`?**

  - `$lookup` adds matching documents from another collection, similar to a left join. I use it when the data was stored by reference.
  - A `$lookup` on every read is a sign the documents should have been embedded. I also index the foreign field.

- **What is GridFS?**

  - GridFS stores a file larger than the 16 MB document limit by splitting it into chunks.
  - I use object storage such as S3 for large files when I can. GridFS is for a file that must live in the same MongoDB deployment.

- **What is a change stream?**

  - A change stream lets an application watch inserts, updates, and deletes on a collection or a database. It reads the oplog.
  - I use it to invalidate a cache or to publish an event. It requires a replica set.

- **What is WiredTiger?**

  - WiredTiger is the default storage engine. It uses document-level concurrency and compression, and it replaced MMAPv1.
  - I do not switch engines on a current deployment. The operational questions are indexes, RAM, and the replica set.

- **What is journaling in MongoDB?**

  - The journal records writes before they are applied to the data files. After a crash, MongoDB replays the journal.
  - Journaling is what makes an acknowledged write survive a restart. I leave it on.

- **What is MongoDB Atlas?**

  - Atlas is MongoDB's hosted service. It runs the replica set, backups, and upgrades.
  - I use Atlas or another managed offering unless we already operate MongoDB. The application still owns the schema, the indexes, and the queries.

- **How do you model a one-to-many relationship in MongoDB?**

  - If the children are few and always read with the parent, I embed them. If the children grow without a bound, I store the parent id on each child document.
  - An array that grows forever will hit the document size limit and rewrite a large document on every append.

## System flow

```mermaid
flowchart LR
  subgraph request [Request]
    java[Java service] --> driver[Driver]
    driver --> pool[Connection pool]
    pool --> db[(Database)]
    db --> coll[Collection]
    coll --> query[Find and projection]
    query --> planner[Query planner]
    planner --> index[Index]
    index --> doc[Document]
  end
  subgraph response [Response]
    doc --> cursor[Cursor]
    coll --> agg[Aggregation and lookup]
    agg --> cursor
    cursor --> driver
    driver --> java
    doc --> embed[Embedded children]
    doc --> ref[Referenced children]
  end
  subgraph write [Write]
    java --> driver
    driver --> coll
    coll --> journal[Journal]
    journal --> wired[WiredTiger]
    wired --> disk[(Disk)]
    coll --> concern[Write concern]
    concern --> primary[Primary]
    primary --> oplog[Oplog]
    oplog --> secondary[Secondary]
    primary --> shard[Shards]
    coll --> change[Change stream]
    change --> java
  end
```
