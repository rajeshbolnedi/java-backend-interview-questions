# Redis

27 questions. Each answer is one or two technical points.

- **What is Redis, and what do you use it for?**

  - Redis is an in-memory data store. I use it as a cache, a session store, a rate-limit counter, and a short-lived lock.
  - It is not the system of record for money. A restart or an eviction can drop data unless persistence is configured and accepted.

- **What data types does Redis provide?**

  - Strings, hashes, lists, sets, and sorted sets are the ones I use. A hash stores an object's fields. A sorted set ranks items by score.
  - I pick the type from the access pattern. A JSON blob in a string is fine for a cached response. A leaderboard is a sorted set.

- **How do you set an expiration on a key?**

  - `SET key value EX 60` or `EXPIRE key 60` sets a TTL in seconds. After that Redis deletes the key.
  - Every cache entry gets a TTL. A key with no expiry stays until memory pressure evicts it, or forever if eviction is off.

- **What is the difference between RDB and AOF persistence?**

  - RDB writes a point-in-time snapshot. Restart is fast, and writes since the last snapshot can be lost.
  - AOF logs each write. It loses less data and the file is larger. I use AOF when Redis holds data I cannot rebuild, and RDB when the cache can be refilled from the database.

- **How do you implement a counter or a rate limit in Redis?**

  - `INCR` is atomic, so two instances can count the same key without a race. `EXPIRE` on the first increment bounds the window.
  - Over the limit, the API returns 429. The key includes the client id and the window, such as `rate:user:42:2026122310`.

- **What is a Redis hash, and when do you use it instead of a string?**

  - A hash stores field-value pairs under one key. `HSET user:42 name Raj` updates one field without rewriting the whole object.
  - I use a hash when callers read or write individual fields. I use a string when the value is an opaque cached response.

- **What is pipelining in Redis?**

  - Pipelining sends several commands before reading the replies, which cuts round trips.
  - It is not a transaction. Another client can run commands in between. I pipeline a batch of independent reads or writes.

- **What is a Redis transaction?**

  - `MULTI` queues commands and `EXEC` runs them together. `WATCH` aborts the transaction if a watched key changed.
  - Redis does not roll back a command that fails inside `EXEC`. I keep the transaction small and do not treat it like a SQL transaction.

- **What is Redis pub/sub?**

  - A publisher sends a message to a channel, and current subscribers receive it. Redis does not store the message for a subscriber that was offline.
  - I use it for a live notification. A message that must not be lost goes to Kafka or a Redis stream, not to pub/sub.

- **How does cache-aside work with Redis and a database?**

  - The service reads Redis first. On a miss it reads the database, writes Redis with a TTL, and returns the value.
  - A write updates the database and deletes the cache key. The next read refills it. Updating both without a delete leaves a race where the cache keeps the old value.

- **What are Redis eviction policies?**

  - When memory hits `maxmemory`, Redis evicts keys. `allkeys-lru` drops the least recently used key. `volatile-lru` drops only keys that have a TTL.
  - A cache uses an eviction policy. A store that must not lose keys sets `maxmemory` high enough, or it is the wrong use of Redis.

- **What is Redis replication, Sentinel, and Cluster?**

  - Replication copies writes from a primary to replicas. Sentinel watches the primary and promotes a replica if the primary fails.
  - Cluster shards keys across primaries and adds failover. I use Sentinel for high availability of one dataset, and Cluster when one node cannot hold the data.

- **How do you secure a Redis deployment?**

  - Redis is not exposed to the public internet. It requires a password or ACL user, and traffic stays on a private network or TLS.
  - Dangerous commands such as `FLUSHALL` and `KEYS` are renamed or disabled for the application user.

- **Why is `KEYS` unsafe in production?**

  - `KEYS` scans the whole keyspace and blocks Redis while it runs. A large database stalls every other client.
  - I use `SCAN`, which walks the keyspace in small steps. The application should already know its key names.

- **What is a hot key, and how do you handle it?**

  - A hot key is one key that receives a large share of the traffic, so one shard or one node saturates.
  - I split the value across keys, cache it in the application for a second, or replicate the read. Adding nodes does not help if every request hits the same key.

- **How does a Spring Boot service use Redis?**

  - Spring Cache with `RedisCacheManager` covers method results. `RedisTemplate` or Spring Data Redis covers counters, locks, and custom keys.
  - The connection uses a pool, a timeout, and a password from the environment. A Redis outage fails the cache read and falls back to the database for a read path that can tolerate it.

- **What is the difference between ElastiCache and self-hosted Redis?**

  - ElastiCache runs Redis or Valkey as a managed service: patching, failover, and backups are the provider's job.
  - Self-hosted Redis gives full control and leaves failover, upgrades, and monitoring to us. I use the managed service unless a feature it lacks is required.

- **How do you test code that depends on Redis?**

  - A unit test fakes the cache interface. An integration test runs Redis in Testcontainers and checks the TTL, the miss path, and the eviction of a deleted key.
  - I do not point a test at the shared environment's Redis.

- **What do `SET` and `GET` do, and how should a key be named?**

  - `SET` writes a string value. `GET` reads it. A missing key returns nil.
  - I name keys by purpose and id, such as `session:user:42`. A clear name makes the TTL and the owner obvious. I do not use one giant key for unrelated data.

- **What are Redis lists, sets, and sorted sets?**

  - A list is an ordered sequence. `LPUSH` and `RPOP` make a simple queue. `BLPOP` waits until an item arrives.
  - A set holds unique members. A sorted set holds unique members with a score, which is how I store a leaderboard or a delay queue.

- **What is a Redis stream?**

  - A stream is an append-only log. Consumers read with a consumer group and acknowledge each entry.
  - Unlike pub/sub, a stream keeps the message for a consumer that was offline. I still use Kafka when many services need a long retained log.

- **What is Lua scripting in Redis?**

  - A Lua script runs on the server as one atomic step. I use it when a check and an update must not interleave, such as "decrement only if the balance is enough."
  - The script must be short. A long script blocks Redis the same way a slow command does.

- **Can Redis be the primary database?**

  - Redis can persist data, but it keeps the working set in memory and its query model is keys, not joins. I use it as the system of record only for data that fits that model and can be rebuilt or accepted as lost within the persistence window.
  - Account balances and claim history stay in the relational database. Redis holds the cache, the lock, and the counter.

- **What does `maxmemory` do?**

  - `maxmemory` is the memory ceiling. When Redis reaches it, the eviction policy decides which keys to drop. With no eviction policy, writes fail.
  - I set `maxmemory` below the machine's RAM so the process is not killed by the operating system.

- **What does the Redis slow log show?**

  - The slow log records commands that took longer than `slowlog-log-slower-than`. I read it with `SLOWLOG GET`.
  - A slow `KEYS`, a large `HGETALL`, or a long Lua script shows up there. That is the first place I look when Redis latency jumps.

- **What is the difference between Redis Sentinel and Redis Cluster?**

  - Sentinel gives high availability for one primary and its replicas. It does not split the data.
  - Cluster shards the keys across primaries and fails over a shard. I use Sentinel when the dataset fits one node, and Cluster when it does not.

- **How do you run Redis on Kubernetes?**

  - Redis needs stable storage if persistence matters, a memory limit that matches `maxmemory`, and a disruption budget so a node drain does not drop the only primary.
  - Clients must reconnect and follow the new primary. I prefer a managed Redis unless the cluster already operates it well.

## System flow

```mermaid
flowchart LR
  subgraph request [Request]
    app[Spring Boot] --> client[Redis client]
    client --> command[Command]
    command --> key[Key and TTL]
    key --> types[String, hash, list, set, stream]
    types --> redis[(Redis)]
  end
  subgraph cache [Cache aside]
    app --> redis
    redis -->|hit| app
    redis -->|miss| db[(Source of truth)]
    db --> app
    app --> redis
    redis --> evict[maxmemory and eviction]
  end
  subgraph response [Response]
    redis --> types
    types --> client
    client --> app
    app --> pipe[Pipeline or Lua]
    pipe --> redis
    redis --> persist[RDB and AOF]
  end
  subgraph ha [Availability]
    redis --> replica[Replica]
    replica --> sentinel[Sentinel]
    redis --> cluster[Cluster]
    sentinel --> client
    cluster --> client
    redis --> pubsub[Pub/sub]
    secure[Auth and TLS] --> redis
  end
```
