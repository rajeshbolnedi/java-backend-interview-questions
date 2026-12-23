# Kafka & Messaging

134 questions. Each answer is one or two technical points.

### Fundamentals

- **What is Apache Kafka? Why is Kafka significant to use?**

  - Kafka is a distributed commit log. Producers append records. Consumers read them at their own pace.
  - It matters because a consumer can replay, many teams can read the same event, and a slow consumer does not take down the producer.

- **What is Kafka's main usage in your project, and how are messages persisted in Kafka?**

  - Services publish facts, such as a claim submitted, and other services react. It is not the request path the user is waiting on.
  - A record is appended to a partition log on disk and replicated. It stays until the retention time or size deletes it.

- **What are the main components of Kafka (Topic, Producer, Consumer, Broker)?**

  - A topic is the named stream. A broker stores partitions of topics. A producer appends. A consumer reads.
  - A consumer group is the set of consumers that share the partitions of a topic.

- **Describe Kafka topology and how the key components relate to each other.**

  - A cluster of brokers holds the partitions. Each partition has a leader and followers.
  - Producers write to the leader. Consumers in a group each own some of those partitions. Offsets mark how far each group has read.

- **What is a Kafka topic? What is a partition?**

  - A topic is a category of events. A partition is one ordered, immutable log inside that topic.
  - Order is guaranteed inside a partition, not across partitions. More partitions allow more parallel consumers.

- **What is a Kafka broker?**

  - A broker is one Kafka server. It stores partition logs and serves produce and fetch requests.
  - A cluster is several brokers. Leadership of a partition moves to another broker if the leader fails.

- **What is a Consumer Group? What is your experience with consumer groups?**

  - A group shares the work: one partition is assigned to one consumer in the group. A second group reads the same topic independently.
  - I use one group per service. Two pods in that group split the partitions. A second service gets its own group and sees every event.

- **Explain the role of the offset in Kafka.**

  - The offset is the position of a record in a partition. The group commits the offset it has finished.
  - On restart the consumer continues from the committed offset. Kafka does not delete a record just because someone committed it.

- **What is the role of ZooKeeper in Kafka? Is it possible to use Kafka without ZooKeeper?**

  - ZooKeeper used to store cluster metadata, the controller election, and topic configuration. It did not store the messages.
  - Yes. KRaft stores that metadata inside Kafka. New clusters run KRaft. ZooKeeper mode is the legacy path.

- **What are the main APIs of Kafka (Producer, Consumer, Streams, Connector)?**

  - The producer API appends. The consumer API reads. Kafka Streams is a library for stateful processing on those topics.
  - Kafka Connect moves data between Kafka and another system, such as a database, without writing a consumer yourself.

- **Explain the concept of Leader and Follower in Kafka.**

  - Each partition has one leader. Producers and consumers talk to the leader.
  - Followers replicate the log. If the leader dies, an in-sync follower becomes the leader.

- **What ensures load balancing of the server in Kafka?**

  - Partitions are spread across brokers, so produce and fetch load follows the leaders.
  - A hot key still lands on one partition. Balancing the keys, and the partition leaders, is what spreads the brokers.

- **What is the process for starting a Kafka server?**

  - Format storage for KRaft, start the controller and the broker, then create topics. In ZooKeeper mode the ZooKeeper ensemble starts first.
  - In our environments the cluster is already running. An application does not start a broker. It gets a bootstrap server address.

- **Is Apache Kafka a distributed streaming platform — what can you do with it?**

  - Yes. You can publish a stream, store it, and process it as it arrives or later.
  - Typical uses are event-driven services, a feed into analytics, and a buffer between a fast producer and a slow consumer.

- **What are the types of traditional message transfer methods (queuing vs publish-subscribe)?**

  - A queue gives each message to one consumer. Competing consumers share the work.
  - Publish-subscribe gives each message to every subscriber. A Kafka consumer group is the queue behavior. A second group is the publish-subscribe behavior.

- **What is the maximum size of a message that Kafka can receive? Can you restrict the producer message size?**

  - The default max is about 1 MB, set by `message.max.bytes` on the broker and `max.request.size` on the producer.
  - Yes. I keep the event small and put a large file in S3 with the key in the message. Raising the limit raises heap use on both sides.

- **Enlist Apache Kafka operations and use cases. What are the most notable applications of Kafka?**

  - Activity tracking, service events, log aggregation, and change data capture into a warehouse.
  - The operation I rely on is a durable event between services that must be replayable. A short RPC does not belong on a topic.

- **What are the disadvantages of Apache Kafka?**

  - Operational cost: partitions, retention, lag, and rebalances are yours to run. It is a poor fit for a tiny request-reply chat.
  - Order is only per partition. Exactly-once takes careful producer and consumer setup. A message over the size limit is rejected.

- **What guarantees does Kafka provide?**

  - Order inside one partition. Durability once the record is replicated to the in-sync replicas you required.
  - Delivery is at-least-once unless you add an idempotent producer and an idempotent consumer. It does not by itself give a distributed transaction with your database.

- **What is the difference between ZooKeeper mode and KRaft mode?**

  - ZooKeeper mode keeps metadata in a separate ZooKeeper cluster. KRaft keeps it in an internal Kafka topic, managed by a controller quorum.
  - KRaft removes that extra system. I run KRaft for a new cluster.

- **What is the difference between at-most-once, at-least-once, and exactly-once delivery?**

  - At-most-once commits the offset before processing. A crash loses the message.
  - At-least-once processes, then commits. A crash can deliver again. Exactly-once needs an idempotent producer and a consumer that will not apply the same record twice, usually a transaction or a unique key.

- **A topic has 3 partitions and 2 consumers in one group. What happens to the third partition?**

  - One consumer is assigned two partitions. The other is assigned one.
  - A partition has a single owner in the group. The third partition is not left unread.

- **A topic has more partitions than consumers, and one consumer dies. What happens to its partitions?**

  - The group rebalances. The dead consumer's partitions are assigned to the consumers that remain.
  - Processing pauses for those partitions during the rebalance. The messages stay on the log.

- **What is a hot partition, and how do you fix it?**

  - One partition gets far more traffic because the key hashes there, often a null key or one popular customer.
  - Fix the key so it spreads. Adding partitions does not move an existing hot key off its partition by itself.

- **You add a fourth broker to a three-broker cluster. Do existing partitions move on their own?**

  - No. New topics can use the broker. Existing partition replicas stay where they are.
  - I move them with a partition reassignment, or Cruise Control, and I watch replication while it runs.

- **Does Kafka store messages on disk, and why is that still fast?**

  - Yes. The log is an append-only file. Reads and writes are sequential, and the OS page cache keeps the hot data in memory.
  - Kafka does not look each message up in a tree. The consumer reads a segment from an offset.

- **What is backpressure in Kafka?**

  - The consumer is slower than the producer, so lag grows. That is the pressure.
  - I scale consumers up to the partition count, or I slow the producer. A consumer that cannot keep up also risks a rebalance if `max.poll.interval.ms` is exceeded.

- **How does Kafka coordinate work across instances without a shared JVM lock?**

  - Each instance is a consumer in the same group. Kafka assigns each partition to one consumer, so two instances do not process the same partition at once.
  - The producer returns after the broker accepts the record. Instances do not share a `synchronized` block. Ordering and the handoff live in the partition and the consumer group.

- **What is ksqlDB, and what is the Kafka REST Proxy?**

  - ksqlDB runs continuous SQL over topics, such as a filter or an aggregate, and writes another topic.
  - The REST proxy lets a client produce and consume over HTTP. I use a native client inside a Spring service. The proxy is for a caller that cannot use the Kafka protocol.

### Replication & Fault Tolerance

- **What roles do Replicas and ISR (In-Sync Replicas) play? Why are replications critical?**

  - Replicas are copies of a partition. The ISR is the subset that has caught up with the leader.
  - `acks=all` waits for the ISR. If the leader dies, a follower in the ISR can take over without losing acknowledged writes.

- **If a replica stays out of the ISR for a long time, what does it signify?**

  - It is slow or unreachable. It is not copying the log within `replica.lag.time.max.ms`.
  - With `min.insync.replicas` set, producers using `acks=all` start failing once too few replicas remain. The replica needs a look, not a silent ignore.

- **Will all replicas be on different brokers?**

  - Yes, Kafka places replicas of one partition on different brokers. Two copies on one broker would die together.
  - You need at least as many brokers as the replication factor. Rack awareness can also put them in different racks.

- **Explain the term "Topic Replication Factor."**

  - It is how many copies of each partition the topic keeps. A factor of 3 means one leader and two followers.
  - I use 3 in production. A factor of 1 loses the partition if that broker's disk fails.

- **How do you maintain resilience in Kafka at the broker, producer, partition, and consumer levels?**

  - Brokers: a cluster of at least three, replication factor 3, `min.insync.replicas` 2.
  - Producer: `acks=all` and retries. Consumer: more than one instance, manual commit after success, and a dead-letter path. Partitions are spread so one broker is not every leader.

- **Is it resilient to have two brokers, two topics, and a replication factor of three?**

  - No. A replication factor of 3 cannot be placed on 2 brokers.
  - Topic creation fails, or the topic stays under-replicated. Three brokers is the minimum for that factor.

- **How do you handle Kafka broker failures while publishing to avoid data loss — what parameters should you configure (`acks`, `retries`, `min.insync.replicas`)?**

  - `acks=all`, retries enabled, and `min.insync.replicas=2` with a replication factor of 3.
  - A write is acknowledged only when two replicas have it. If that cannot be met, the send fails and the producer retries instead of pretending it was stored.

- **What changes would you make in your application to handle broker failures and ensure message durability?**

  - The producer callback checks the exception and does not mark the business work as published until the send succeeds.
  - The outbox row stays until the broker accepts it. I do not catch the send error and continue as if the event is on the topic.

- **What is geo-replication in Kafka?**

  - Copying topics from one cluster to a cluster in another region. MirrorMaker 2 is the tool.
  - I use it for disaster recovery or a regional consumer. It is asynchronous. The remote cluster lags the source.

- **Explain multi-tenancy in Kafka.**

  - Several teams share a cluster. Isolation is ACLs on topics, quotas on produce and fetch, and a naming scheme per team.
  - It is not a hard security boundary like separate clusters. A noisy tenant is limited with a quota.

- **What are replication tools and their types?**

  - MirrorMaker 2 replicates between clusters and tracks offsets so a consumer can fail over.
  - Cluster linking, on Confluent, is the other form. Intra-cluster replication of a partition is the follower replicas, not a separate tool.

### Producers

- **Explain the role of a Kafka Producer and the Producer API.**

  - The producer turns a key and a value into a batch and appends it to the leader of one partition.
  - `KafkaProducer.send` is asynchronous and returns a future. In Spring, `KafkaTemplate` wraps that client.

- **How does a producer send a message to a topic — explain `KafkaTemplate` usage in Spring Boot.**

  - A `ProducerFactory` and a `KafkaTemplate` bean. `kafkaTemplate.send("claims", key, event)` picks the partition from the key.
  - I register a callback or use the returned future. A serializer, usually JSON or Avro, turns the object into bytes.

- **How does the producer choose the partition (manual, key-based, round-robin)?**

  - If I pass a partition, it uses that. If I pass a key, it hashes the key to a partition, so the same key stays ordered.
  - With no key, the sticky partitioner fills one partition for a batch and then moves. It is not a pure per-record round robin.

- **Why do you use partitions? If you have a date and a timestamp, how would you partition by date — and would you follow the same process for timestamp?**

  - Partitions are the unit of parallelism and of order. I partition by the entity id when order per entity matters.
  - A date key such as `2026-12-17` groups a day onto one partition. A full timestamp is a different key almost every record, so it spreads randomly and does not keep a day together. I would not partition by the raw timestamp.

- **In the Producer, when does `QueueFullException` occur?**

  - The producer's buffer is full and `max.block.ms` runs out. The modern client throws `BufferExhaustedException`. Older clients called this a queue-full failure.
  - The broker is slow or down, or `buffer.memory` is too small. I do not raise the buffer to hide a consumer that cannot keep up.

- **How do you handle errors when producing messages to a Kafka topic?**

  - The send callback distinguishes a retriable error from a record that will never be accepted, such as a serialization failure.
  - Retries cover the retriable ones. A permanent failure leaves the outbox row unsent and raises an alert. I do not drop it.

- **What does a Kafka producer send callback do?**

  - `onCompletion` runs when the broker acknowledges the record, or when the send fails for good.
  - On success I get the topic, partition, and offset. On failure I get the exception. This is where the outbox row is marked sent.

- **How do you handle Kafka outages or downstream failures when producing messages?**

  - The business transaction commits the outbox. The publisher retries with backoff while the cluster is down.
  - I do not block the user's request on the broker. If the outbox itself cannot be written, the request fails and the user retries.

- **What is the difference between `acks=0`, `acks=1`, and `acks=all`?**

  - `acks=0` does not wait. The record can be lost and the producer will not know.
  - `acks=1` waits for the leader only. A leader crash before replication loses it. `acks=all` waits for the in-sync replicas. That is the setting I use.

- **How do you configure a producer for financial messages so you avoid both loss and duplicates (`acks`, `enable.idempotence`, `retries`, `max.in.flight.requests`)?**

  - `acks=all`, `enable.idempotence=true`, and retries on. Idempotence forces `max.in.flight.requests.per.connection` to 5 or fewer.
  - The broker drops a retried duplicate from that producer. The consumer still deduplicates by the business id, because a republish from a new producer is a new record.

- **How do you expose a Kafka producer as a REST API in Spring Boot?**

  - A controller validates the request, writes the business row and the outbox, and returns 202 with an id.
  - The publisher, not the controller thread, calls `KafkaTemplate`. Returning 200 only after `kafkaTemplate.send(...).get()` couples the API to the broker.

### Consumers, Offsets & Rebalancing

- **What are Kafka consumers, and what is the role of the Consumer API?**

  - A consumer fetches records from the partitions it was assigned and commits offsets for its group.
  - The API is `poll`. Spring's `@KafkaListener` calls it for you. Processing belongs in the listener, and the commit happens after it succeeds.

- **How do you create a consumer in Kafka, and how do you assign consumer groups?**

  - Set `group.id`, the deserializers, and the topic on `@KafkaListener`. Every instance with that group id joins the group.
  - A new `group.id` starts a new cursor. It does not share offsets with an existing service.

- **How does a consumer listen to a topic — explain `@KafkaListener` usage in Spring Boot.**

  - `@KafkaListener(topics = "claims", groupId = "billing")` on a method. The parameter is the payload, or a `ConsumerRecord` when I need the key, offset, and headers.
  - The container factory sets the deserializer, the ack mode, and the concurrency. Concurrency higher than the partition count leaves threads idle.

- **How do you read the latest messages from Kafka?**

  - A new group with `auto.offset.reset=latest` starts at the end and reads only new records.
  - To jump an existing group to the end I reset the offsets. `latest` does nothing once the group has a committed offset.

- **How do you take care of the offset in an environment where you need immediate acknowledgment?**

  - I commit the offset as soon as the record is safely handed off, for example written to our database, not when the poll returns.
  - "Immediate" still means after the durable write. Committing before processing loses the message on a crash.

- **Do you need to manually store the messages consumed from Kafka?**

  - Kafka already stores them until retention. I store the business result, not a second copy of the payload.
  - I do store the message id I have applied, so a redelivery is recognized.

- **What if your consumers are different and each wants to consume different messages (consumer groups / topic design)?**

  - If both need every event, they are two groups on one topic.
  - If they need different events, I use different topics. A consumer that filters and skips still has to read those records, and it is the wrong split.

- **If your Kafka consumer is down for some time, what happens to the messages?**

  - They stay on the log. Lag grows. When the consumer returns it continues from the last committed offset.
  - If it is down longer than retention, the records are gone. Retention has to cover the longest outage I am willing to recover from.

- **You have multiple pods — how do you make sure a message is consumed by only one of them?**

  - All pods use the same `group.id`. Kafka assigns each partition to one pod.
  - Two groups would both process every message. A pod count above the partition count leaves extra pods idle.

- **What are the most important consumer properties to set when configuring a new consumer?**

  - `group.id`, key and value deserializers, `auto.offset.reset`, and `enable.auto.commit=false`.
  - Also `max.poll.records` and `max.poll.interval.ms`, so a slow batch does not get the consumer kicked out of the group.

- **What Kafka properties have you tuned (`max.poll.records`, `auto.offset.reset`, `acks`, `linger.ms`, `batch.size`, concurrency)?**

  - `max.poll.records` so one batch finishes inside `max.poll.interval.ms`. `acks=all` on the producer.
  - `linger.ms` and `batch.size` trade a little latency for fewer produce requests. Listener concurrency is at most the partition count.

- **What does `auto.offset.reset` do — when do you set `earliest` vs `latest`?**

  - It applies only when the group has no committed offset for that partition.
  - `earliest` reads from the start of the retained log. `latest` reads only records produced after the consumer starts. I use `earliest` for a new service that must catch up, and `latest` when history does not matter.

- **What does `enable.auto.commit` do, and when do you disable it? Do you use auto-commit or manual commit, and why?**

  - Auto-commit commits the last polled offset on a timer, including records I have not finished.
  - I disable it and commit after the database transaction commits. Auto-commit can lose a record I polled and then failed to process.

- **What is the difference between `session.timeout.ms` and `max.poll.interval.ms`?**

  - `session.timeout.ms` is how long the broker waits for a heartbeat before it treats the consumer as dead.
  - `max.poll.interval.ms` is how long processing may take between `poll` calls. Slow work that exceeds it triggers a rebalance even if heartbeats are still arriving.

- **What do `fetch.min.bytes` and `fetch.max.wait.ms` change?**

  - `fetch.min.bytes` tells the broker to wait until that much data is ready, instead of returning a tiny fetch.
  - `fetch.max.wait.ms` caps that wait. Together they trade a little latency for fewer, larger fetches.

- **A `@KafkaListener` with `concurrency=6` processes messages for the same key out of order. Why, and how do you keep per-key order?**

  - Kafka orders records only inside one partition. Six listener threads read different partitions. If the same key is not pinned to one partition, those records can be handled by different threads.
  - The producer must use a stable key, such as the order id. Same key, same partition, one consumer thread, and the original order is kept.

- **How are offsets managed when there are multiple consumers on a topic?**

  - Offsets are stored per group and per partition, in the internal `__consumer_offsets` topic.
  - Two groups each have their own offsets. Two consumers in one group commit only the partitions they own.

- **What happens when Kafka does a rebalance? How can you minimize rebalancing?**

  - Partitions are revoked and reassigned. A consumer stops processing a partition it lost, and the new owner starts at the committed offset.
  - I use a cooperative sticky assignor, avoid wild changes in pod count, and keep processing inside `max.poll.interval.ms`. A rebalance on every deploy is the one I cannot remove. I keep the deploy short.

- **What is the process to manually update or skip the offset for a consumer group?**

  - Stop the consumers, or the reset will be rejected while they are in the group. Run `kafka-consumer-groups --reset-offsets` to an offset or to `--to-datetime`.
  - Then start them. Skipping a poison offset is a last resort after the record is in the dead-letter topic. I record why.

- **If a consumer is down, how does Kafka ensure delivery once it comes back?**

  - It does not push. The log retains the records, and the group still has its last committed offset.
  - On startup the consumer fetches from that offset. Delivery resumes as long as the records have not expired.

- **If retention expires while the consumer is still down, how do you maintain resiliency?**

  - Those records are deleted. Kafka will not bring them back.
  - Retention is set longer than a realistic outage, and the source of the event, the outbox or the database, can republish. A consumer that must not miss history does not run with a one-hour retention.

- **How is a Kafka consumer configured with `@KafkaListener` to consume JSON events?**

  - A `JsonDeserializer` trusted for my event type, or a `StringDeserializer` plus Jackson in the method. I set the default type or a type header.
  - `ErrorHandlingDeserializer` wraps it so a bad payload becomes an error the handler can send to a dead-letter topic instead of a crash loop.

- **What does `isolation.level=read_committed` do?**

  - The consumer does not return records from a transaction the producer aborted. It waits until the transaction commits.
  - `read_uncommitted` is the default and can show records that are later aborted. I set `read_committed` when the producer uses transactions.

- **When do you choose Kafka Streams instead of a regular consumer?**

  - Streams when I need a join, a windowed aggregate, or state restored after a restart, kept inside the Kafka cluster's topics.
  - A regular consumer when the job is "read a record, write a row." Streams is a library in the application, not a separate processing cluster.

### Serialization & Poison Messages

- **What deserializer should a consumer use to consume JSON messages properly?**

  - `JsonDeserializer` with a concrete event type, or `StringDeserializer` and Jackson if I want the parse in my code.
  - The producer and the consumer agree on the schema. Avro with a schema registry is the stricter version of the same idea.

- **What happens if the consumer uses a JSON deserializer but the producer sends a plain string?**

  - Deserialization throws. That record blocks the partition if nothing handles the error.
  - The producer must send the bytes the consumer expects. A type header, or a schema, makes the mismatch obvious.

- **If a consumer fails to deserialize one message, will it continue to process other messages?**

  - Not by default. The listener retries that record and does not move the offset, so the partition stalls.
  - `DefaultErrorHandler` with a dead-letter publisher handles it, commits past it, and the next record is processed.

- **If the consumer fails to deserialize a message and doesn't commit the offset, how can you consume that message and move it to a DLQ?**

  - Wrap the deserializer in `ErrorHandlingDeserializer`. The error handler publishes the raw bytes to a dead-letter topic and then commits the offset.
  - The dead-letter record keeps the original topic, partition, and offset in headers, so I can see exactly which record failed.

- **Should you have two consumers — one for normal processing (JSON deserializer) and a custom one (StringDeserializer) for bad messages?**

  - No. A second group reads every record, including the good ones, and races the first group.
  - One listener, an error handler, and a dead-letter topic. The bad-message handler reads that topic, not the original one.

- **How do you ensure the custom consumer does not interfere with the main consumer?**

  - It uses a different topic, the dead-letter topic, or a different group only if it is supposed to see every event.
  - The same group id would steal partitions from the main consumer. That is the interference I avoid.

- **How do you find the offset for a bad/poison message?**

  - The exception and the dead-letter headers carry the topic, partition, and offset. The listener can log `ConsumerRecord.offset()`.
  - `kafka-consumer-groups --describe` shows lag. It does not by itself point at the poison record. The log line does.

- **How do you add and consume headers along with messages in Kafka?**

  - The producer sets `ProducerRecord` headers. `KafkaTemplate` can send a `Message` with `MessageHeaders`.
  - The listener takes `@Header("traceId") String traceId`, or the whole `ConsumerRecord`. Headers are the place for a trace id and a type, not for the business payload.

- **What message types can you publish in Kafka, and how can you encrypt messages?**

  - Bytes, a string, JSON, or Avro. Kafka stores bytes. The serializer gives them meaning.
  - TLS encrypts the connection. If the payload itself must be unreadable to the broker, the application encrypts it and the consumer decrypts it. I do not put that key in the message.

- **How do you separate a poison message from a transient failure, and when do you skip retries straight to a dead-letter topic?**

  - A timeout or a database outage is transient and is retried with backoff.
  - A deserialization error or a validation failure will never succeed. It goes to the dead-letter topic on the first failure. Retrying it only blocks the partition.

- **How do you implement retry with exponential backoff in Spring Kafka (`DefaultErrorHandler`)?**

  - `new DefaultErrorHandler(recoverer, new ExponentialBackOff(interval, multiplier))` on the container factory.
  - The recoverer is a `DeadLetterPublishingRecoverer`. Non-retryable exceptions are listed so they skip the backoff.

- **What does `ErrorHandlingDeserializer` protect you from?**

  - A deserializer exception that would otherwise kill the poll before the error handler can see the record.
  - It returns a record that carries the exception. `DefaultErrorHandler` then sends it to the dead-letter topic. The partition keeps moving.

### Reliability, Idempotency & Exactly-Once

- **How do you design a Kafka consumer system where no messages are lost, with error handling and no duplicates?**

  - Commit the offset only after the database transaction commits. A crash before the commit redelivers the record.
  - A unique constraint on the event id makes the second delivery a no-op. Poison records go to a dead-letter topic instead of being skipped silently.

- **How do you build a highly fault-tolerant Kafka-based application (DLQ, idempotency, circuit breaker)?**

  - An idempotent consumer, a dead-letter topic, and retries with a limit.
  - A circuit breaker on the downstream call inside the consumer, so a dead dependency does not burn the retry budget. Lag is alerted on.

- **How do you implement a retry mechanism (with backoff) in a Kafka-based application?**

  - `DefaultErrorHandler` with exponential backoff for transient exceptions, then the dead-letter topic.
  - For a delay longer than I want to block the partition, I publish to a retry topic and a consumer reads it later. The original partition stays free.

- **How do you detect if you are receiving a duplicate message?**

  - The event has a stable id. I insert that id into a processed-message table in the same transaction as the business write.
  - A unique-key violation means I have seen it. I commit the offset and move on.

- **How do you ensure duplicate messages are not processed when your consumer runs on multiple instances?**

  - The group already gives a partition to one instance. Duplicates still happen on redelivery.
  - The unique event id is in the shared database, so whichever instance receives the copy, the second write fails.

- **Does using a shared persistent store for idempotency checks impact performance — is it worth it?**

  - It is one extra unique insert per event, on the same transaction I am already committing.
  - It is worth it wherever a duplicate payment or a duplicate claim is worse than that write. I do not add a remote call just for the check.

- **If database insertion fails after reading a Kafka message, will the message be rolled back to Kafka?**

  - No. Kafka does not share the database transaction. There is nothing to roll back on the topic.
  - If I have not committed the offset, the next poll delivers the same record again. That is redelivery, not a rollback.

- **What happens if DB insertion fails after reading a message with auto-commit enabled?**

  - Auto-commit may already have committed the polled offset. The insert failed and the offset is gone.
  - That record is lost unless I can republish it. This is why I turn auto-commit off.

- **How can you avoid data loss when a DB insert fails after consuming (manual commit, DLQ, transactional outbox)?**

  - Manual commit after a successful commit of the insert. A failed insert leaves the offset uncommitted, so the record is delivered again.
  - A poison failure goes to the dead-letter topic and then the offset is committed. The outbox is the producer-side version of the same idea.

- **How do you ensure no data loss and transaction sanity in a Kafka + DB pipeline?**

  - Producer side: business row and outbox row in one transaction. Consumer side: business write and processed-id in one transaction, offset commit after.
  - I do not commit the offset first, and I do not mark the outbox sent before the broker acknowledges.

- **After reading a message from Kafka, how do you ensure transactional processing so a failure neither loses nor duplicates the message?**

  - One database transaction does the work and records the event id. The offset is committed only after that commit returns.
  - A failure retries the record. The stored event id makes the retry harmless. Kafka's transactional consumer is the heavier option when I also produce a downstream topic.

- **With auto-commit set to false, how do you ensure no message loss during a failed database insert?**

  - The acknowledgement mode is manual, and I acknowledge only after the insert commits.
  - The failed insert throws, the offset stays put, and the record is delivered again. I still deduplicate that second delivery.

- **If the same message is consumed twice, how will your system handle it?**

  - The second attempt hits the unique event id and does not apply the business change again.
  - It commits the offset. The caller, or the next consumer, sees one result.

- **What do you do if a message fails during processing (retry, DLQ, skip)?**

  - Retry a transient failure with backoff and a max count.
  - Then publish it to the dead-letter topic and commit the offset. I do not skip it with no record. Someone can replay from the dead-letter topic after the fix.

- **How do you generate unique message IDs programmatically (UUID, Snowflake)?**

  - A UUID when the id only needs to be unique. The producer sets it before the send, and a retry reuses it.
  - A Snowflake id when it also needs to be time-ordered and smaller. I do not generate a new id on each delivery.

- **Kafka is slow or lagging — how do you debug consumer lag (partitions, processing time, DB calls inside the consumer)?**

  - Consumer lag by partition shows whether one partition is hot or every partition is behind.
  - Then the time inside the listener. A database call or a remote call per record is the usual cause. I batch those, add partitions only if the consumers are actually CPU-bound, and I do not add consumers past the partition count.

- **How did you ensure Kafka events or order transactions were not lost during processing?**

  - The order and the outbox commit together. The consumer commits its offset only after the order update commits.
  - `acks=all` and `min.insync.replicas=2` cover the broker. Alerts fire on lag and on a growing outbox.

### Retention & Performance

- **What is the purpose of the retention period in a Kafka cluster? What retention period does your project use?**

  - Retention is how long Kafka keeps a record, by time or by size. It is the replay window, not a processing deadline.
  - A business event topic is kept long enough to recover a consumer, often 7 days. A log topic is shorter. The database remains the system of record after that.

- **How does topic retention affect message availability and processing?**

  - A consumer can restart and reread anything still inside the window. A longer window costs disk.
  - Once a segment ages out, a group whose offset pointed into it jumps forward or fails, depending on the reset policy. I do not use retention as the only copy of a financial event.

- **How does Kafka manage the purging (deletion) of old data? If no consumer reads the messages, will Kafka still delete them?**

  - It deletes old log segments when they pass `retention.ms` or `retention.bytes`. Compaction keeps the latest record per key instead, on a compacted topic.
  - Yes. Unread messages are deleted too. Retention does not wait for a consumer.

- **What Kafka compression types have you used, and why are they important?**

  - `lz4` or `zstd` on the producer. `gzip` compresses more and costs more CPU. `snappy` is the older middle ground.
  - Compression cuts disk and network use. The batch is what gets compressed, so a tiny batch gains little.

- **Explain how to tune Kafka for optimal performance.**

  - Partitions match the parallelism I need. The producer batches with `linger.ms` and `batch.size`. The consumer pulls a batch it can finish in time.
  - I measure lag and produce latency before I change broker threads. A faster disk and a sane replication factor beat a pile of untuned settings.

- **How do you design Kafka topics and partitions to handle large data volumes (e.g., millions of records)?**

  - One topic per event type. Partition count is the number of parallel consumers I expect, with headroom. The key spreads the volume.
  - Millions of records a day is a modest Kafka load if the payload is small. I watch the hot key and the disk, not a guess that I need hundreds of partitions.

- **Explain the term "Log Anatomy." What is a Data Log in Kafka?**

  - A partition is a log: an ordered, append-only sequence of records, each with an offset.
  - The log is split into segment files. Each segment has an index so a fetch can jump to an offset. Kafka's data log is that structure, not an application log file.

- **What is a Kafka log segment, and why does Kafka split the log that way?**

  - A segment is one chunk of a partition log: a `.log` file, an offset `.index`, and a `.timeindex`. Only the newest segment accepts writes.
  - Retention deletes whole expired segments instead of rewriting one giant file. A segment rolls when it hits `log.segment.bytes` or the roll time, whichever comes first.

### Kafka Streams & Comparisons

- **What are the features of Kafka Streams? What is stream processing in Kafka?**

  - Stream processing reads a topic, transforms or aggregates the records, and writes a result, continuously.
  - Kafka Streams gives you `KStream` and `KTable`, windowed counts, joins, and local state restored from a changelog topic. It runs inside the application.

- **Explain the role of the Streams API and the Connector API.**

  - The Streams API is for computation on topics. The Connector API is for moving data in and out of Kafka.
  - A source connector reads a database. A sink connector writes a topic to another system. I use a connector when I would otherwise write a polling loop.

- **Explain some Kafka Streams real-time use cases.**

  - A running count of orders per minute, or joining an order topic with a customer topic into a read model.
  - Fraud scoring on a stream of payments, with a window. A simple "save this event" path does not need Streams.

- **Compare RabbitMQ vs Apache Kafka. What are the key differences?**

  - RabbitMQ is a message broker. It routes a message to a queue, and the queue deletes it once acknowledged. It is strong at routing and request-reply.
  - Kafka is a log. The message stays for the retention period, many groups can reread it, and throughput is higher. I use Kafka for events and RabbitMQ for a task queue with complex routing.

- **What are the differences between ActiveMQ and Kafka?**

  - ActiveMQ is a JMS broker with queues and topics. A consumed message is gone from the queue.
  - Kafka keeps the log and lets each group keep its own offset. I reach for ActiveMQ or IBM MQ when the other system already speaks JMS.

- **Compare traditional queuing systems vs Apache Kafka.**

  - A queue pushes work to one consumer and then forgets it. Scaling means competing consumers on that queue.
  - Kafka stores the stream, scales by partition, and lets a new consumer replay. It is clumsy for "run this job exactly once and delete it."

- **What is the main difference between Kafka and Flume?**

  - Flume collects and ships log data, often into Hadoop. A Flume channel can even be Kafka.
  - Kafka is the durable stream itself. I do not replace a service bus with Flume.

- **What are the types of Kafka system tools?**

  - `kafka-topics` creates and describes topics. `kafka-consumer-groups` shows lag and resets offsets.
  - `kafka-console-producer` and `kafka-console-consumer` inspect a topic. `kafka-configs` changes a dynamic configuration. MirrorMaker 2 replicates between clusters.

- **What is the importance of Java in Apache Kafka?**

  - The broker and the reference clients are Java. Spring Kafka is the client I use.
  - Other languages have clients. The operations, the heap, and the garbage collector of the broker are still JVM concerns.

### JMS / IBM MQ

- **Have you worked with IBM MQ or JMS? Explain how JMS works.**

  - Yes. JMS is the API. A `ConnectionFactory` gives a connection, a session gives a producer or a consumer, and a destination is a queue or a topic.
  - IBM MQ is one provider behind that API. The application sends a message. The queue manager stores it until a consumer acknowledges it.

- **Why do you need JMS? Walk through a step-by-step implementation.**

  - I need JMS when the other system is a queue manager, often a mainframe, and it does not speak Kafka.
  - Look up the connection factory, create a connection and a session, open the queue, send or receive, and commit the session. Spring's `JmsTemplate` hides those steps.

- **What is the difference between JMS and Kafka — when would you choose each?**

  - JMS delivers a message to a queue and removes it on acknowledge. It fits a task and an existing enterprise bus.
  - Kafka keeps a replayable log. I choose Kafka for new event flow between our services, and JMS to integrate with a system that is already on MQ.

- **What are the steps to connect to an MQ queue manager from Java?**

  - Set the host, port, channel, and queue-manager name on an `MQQueueManager`, or through a JMS connection factory.
  - Open the queue for input or output, get or put the message, and close the resources. A TLS cipher is set when the channel requires it.

- **What connection parameters are required to create an MQ connection in Java?**

  - Queue manager name, host, port, and the server-connection channel. The queue name is separate, for the open.
  - A user and password, or a certificate, when the channel authenticates. The CCSID matters when the bytes are not Unicode.

- **What happens to a message sent to MQ if the queue manager goes down before acknowledging it?**

  - A persistent message inside a committed unit of work stays on the queue and survives the restart.
  - If the put was not committed, it rolls back. A non-persistent message can be lost when the queue manager stops.

- **How do you ensure message retry after the queue manager comes back up? What strategies can replay or resend messages?**

  - A persistent message is still on the queue after the restart, and the consumer reads it again.
  - A poison message is backed out. After the backout threshold, MQ moves it to the backout queue. I fix it and replay from that queue. I do not lose the original.

- **Are you familiar with binding mode vs client mode in MQ?**

  - Bindings mode connects inside the same host, through shared memory, with no network channel.
  - Client mode connects over TCP using a server-connection channel. Our Java services use client mode. Bindings mode is for an application on the queue-manager machine.

- **Have you integrated legacy systems like mainframes with Java — was it distributed MQ or another type?**

  - Yes, through IBM MQ. The mainframe queue manager and the distributed queue manager are connected, and the Java service talks to the distributed one in client mode.
  - The message is often a fixed-width or copybook payload, not JSON. The integration layer translates it.

- **How do you read and convert messages from a mainframe (IBM MQ) into a readable format in Java?**

  - Read the bytes and decode them with the mainframe code page, commonly IBM037 or IBM1047, then map the copybook fields.
  - I do not construct a `String` with the platform default charset. That corrupts EBCDIC. A library such as a COBOL copybook mapper does the field layout.

- **What code page (character set) setting is needed in Java to read mainframe MQ messages? What is Java's default character set?**

  - Set the MQ character set, the CCSID, to the one the sender used, often 037 or 1047, and decode with `Charset.forName("IBM037")`.
  - Java strings are UTF-16 in memory. `Charset.defaultCharset()` is usually UTF-8 on a modern server. That default is wrong for raw EBCDIC bytes.

- **Is UTF-8 a widely supported character set in Java, and will it support Chinese characters?**

  - Yes. UTF-8 is the usual charset for files and for JSON, and Java supports it fully.
  - It encodes Chinese characters. A `String` in Java holds them once the bytes were decoded with the correct charset.

- **If the upstream system sends data in a different code page, should you read it as UTF-8 or as the specific code page?**

  - Read it as the code page the sender used. Decoding EBCDIC as UTF-8 produces the wrong characters.
  - After that decode, the Java string is Unicode, and I can write it out as UTF-8. The conversion happens at the edge, once.

## System flow

```mermaid
flowchart LR
  subgraph publish [Publish]
    app[Producer app] --> template[KafkaTemplate]
    template --> serializer[Serializer]
    serializer --> key[Partitioner and key]
    key --> producer[Producer]
    producer --> leader[Leader replica]
    leader --> isr[In-sync replicas]
    isr --> leader
    leader --> producer
    producer --> app
  end
  subgraph cluster [Cluster]
    kraft[KRaft] --> broker[Broker]
    broker --> topic[Topic]
    topic --> partition[Partition log]
    partition --> leader
  end
  subgraph consume [Consume]
    leader --> group[Consumer group]
    group --> listener[KafkaListener]
    listener --> deser[Deserializer]
    deser --> handler[Handler]
    handler --> db[(Database)]
    db --> handler
    handler --> offset[Offset commit]
    offset --> broker
    handler --> retry[Retry]
    retry --> dlq[Dead-letter topic]
  end
  subgraph other [Streams and MQ]
    partition --> streams[Kafka Streams]
    streams --> partition
    connect[Connect] --> topic
    mq[MQ queue manager] --> java[Java consumer]
    java --> mq
  end
```
