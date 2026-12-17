# Kafka & Messaging

129 questions.

### Fundamentals

- What is Apache Kafka? Why is Kafka significant to use?
- What is Kafka's main usage in your project, and how are messages persisted in Kafka?
- What are the main components of Kafka (Topic, Producer, Consumer, Broker)?
- Describe Kafka topology and how the key components relate to each other.
- What is a Kafka topic? What is a partition?
- What is a Kafka broker?
- What is a Consumer Group? What is your experience with consumer groups?
- Explain the role of the offset in Kafka.
- What is the role of ZooKeeper in Kafka? Is it possible to use Kafka without ZooKeeper?
- What are the main APIs of Kafka (Producer, Consumer, Streams, Connector)?
- Explain the concept of Leader and Follower in Kafka.
- What ensures load balancing of the server in Kafka?
- What is the process for starting a Kafka server?
- Is Apache Kafka a distributed streaming platform — what can you do with it?
- What are the types of traditional message transfer methods (queuing vs publish-subscribe)?
- What is the maximum size of a message that Kafka can receive? Can you restrict the producer message size?
- Enlist Apache Kafka operations and use cases. What are the most notable applications of Kafka?
- What are the disadvantages of Apache Kafka?
- What guarantees does Kafka provide?
- What is the difference between ZooKeeper mode and KRaft mode?
- What is the difference between at-most-once, at-least-once, and exactly-once delivery?
- A topic has 3 partitions and 2 consumers in one group. What happens to the third partition?
- A topic has more partitions than consumers, and one consumer dies. What happens to its partitions?
- What is a hot partition, and how do you fix it?
- You add a fourth broker to a three-broker cluster. Do existing partitions move on their own?
- Does Kafka store messages on disk, and why is that still fast?
- What is backpressure in Kafka?
- What is ksqlDB, and what is the Kafka REST Proxy?

### Replication & Fault Tolerance

- What roles do Replicas and ISR (In-Sync Replicas) play? Why are replications critical?
- If a replica stays out of the ISR for a long time, what does it signify?
- Will all replicas be on different brokers?
- Explain the term "Topic Replication Factor."
- How do you maintain resilience in Kafka at the broker, producer, partition, and consumer levels?
- Is it resilient to have two brokers, two topics, and a replication factor of three?
- How do you handle Kafka broker failures while publishing to avoid data loss — what parameters should you configure (`acks`, `retries`, `min.insync.replicas`)?
- What changes would you make in your application to handle broker failures and ensure message durability?
- What is geo-replication in Kafka?
- Explain multi-tenancy in Kafka.
- What are replication tools and their types?

### Producers

- Explain the role of a Kafka Producer and the Producer API.
- How does a producer send a message to a topic — explain `KafkaTemplate` usage in Spring Boot.
- How does the producer choose the partition (manual, key-based, round-robin)?
- Why do you use partitions? If you have a date and a timestamp, how would you partition by date — and would you follow the same process for timestamp?
- In the Producer, when does `QueueFullException` occur?
- How do you handle errors when producing messages to a Kafka topic?
- What does a Kafka producer send callback do?
- How do you handle Kafka outages or downstream failures when producing messages?
- What is the difference between `acks=0`, `acks=1`, and `acks=all`?
- How do you configure a producer for financial messages so you avoid both loss and duplicates (`acks`, `enable.idempotence`, `retries`, `max.in.flight.requests`)?
- How do you expose a Kafka producer as a REST API in Spring Boot?

### Consumers, Offsets & Rebalancing

- What are Kafka consumers, and what is the role of the Consumer API?
- How do you create a consumer in Kafka, and how do you assign consumer groups?
- How does a consumer listen to a topic — explain `@KafkaListener` usage in Spring Boot.
- How do you read the latest messages from Kafka?
- How do you take care of the offset in an environment where you need immediate acknowledgment?
- Do you need to manually store the messages consumed from Kafka?
- What if your consumers are different and each wants to consume different messages (consumer groups / topic design)?
- If your Kafka consumer is down for some time, what happens to the messages?
- You have multiple pods — how do you make sure a message is consumed by only one of them?
- What are the most important consumer properties to set when configuring a new consumer?
- What Kafka properties have you tuned (`max.poll.records`, `auto.offset.reset`, `acks`, `linger.ms`, `batch.size`, concurrency)?
- What does `auto.offset.reset` do — when do you set `earliest` vs `latest`?
- What does `enable.auto.commit` do, and when do you disable it? Do you use auto-commit or manual commit, and why?
- How are offsets managed when there are multiple consumers on a topic?
- What happens when Kafka does a rebalance? How can you minimize rebalancing?
- What is the process to manually update or skip the offset for a consumer group?
- If a consumer is down, how does Kafka ensure delivery once it comes back?
- If retention expires while the consumer is still down, how do you maintain resiliency?
- How is a Kafka consumer configured with `@KafkaListener` to consume JSON events?
- What does `isolation.level=read_committed` do?
- When do you choose Kafka Streams instead of a regular consumer?

### Serialization & Poison Messages

- What deserializer should a consumer use to consume JSON messages properly?
- What happens if the consumer uses a JSON deserializer but the producer sends a plain string?
- If a consumer fails to deserialize one message, will it continue to process other messages?
- If the consumer fails to deserialize a message and doesn't commit the offset, how can you consume that message and move it to a DLQ?
- Should you have two consumers — one for normal processing (JSON deserializer) and a custom one (StringDeserializer) for bad messages?
- How do you ensure the custom consumer does not interfere with the main consumer?
- How do you find the offset for a bad/poison message?
- How do you add and consume headers along with messages in Kafka?
- What message types can you publish in Kafka, and how can you encrypt messages?
- How do you separate a poison message from a transient failure, and when do you skip retries straight to a dead-letter topic?
- How do you implement retry with exponential backoff in Spring Kafka (`DefaultErrorHandler`)?
- What does `ErrorHandlingDeserializer` protect you from?

### Reliability, Idempotency & Exactly-Once

- How do you design a Kafka consumer system where no messages are lost, with error handling and no duplicates?
- How do you build a highly fault-tolerant Kafka-based application (DLQ, idempotency, circuit breaker)?
- How do you implement a retry mechanism (with backoff) in a Kafka-based application?
- How do you detect if you are receiving a duplicate message?
- How do you ensure duplicate messages are not processed when your consumer runs on multiple instances?
- Does using a shared persistent store for idempotency checks impact performance — is it worth it?
- If database insertion fails after reading a Kafka message, will the message be rolled back to Kafka?
- What happens if DB insertion fails after reading a message with auto-commit enabled?
- How can you avoid data loss when a DB insert fails after consuming (manual commit, DLQ, transactional outbox)?
- How do you ensure no data loss and transaction sanity in a Kafka + DB pipeline?
- After reading a message from Kafka, how do you ensure transactional processing so a failure neither loses nor duplicates the message?
- With auto-commit set to false, how do you ensure no message loss during a failed database insert?
- If the same message is consumed twice, how will your system handle it?
- What do you do if a message fails during processing (retry, DLQ, skip)?
- How do you generate unique message IDs programmatically (UUID, Snowflake)?
- Kafka is slow or lagging — how do you debug consumer lag (partitions, processing time, DB calls inside the consumer)?
- How did you ensure Kafka events or order transactions were not lost during processing?

### Retention & Performance

- What is the purpose of the retention period in a Kafka cluster? What retention period does your project use?
- How does topic retention affect message availability and processing?
- How does Kafka manage the purging (deletion) of old data? If no consumer reads the messages, will Kafka still delete them?
- What Kafka compression types have you used, and why are they important?
- Explain how to tune Kafka for optimal performance.
- How do you design Kafka topics and partitions to handle large data volumes (e.g., millions of records)?
- Explain the term "Log Anatomy." What is a Data Log in Kafka?

### Kafka Streams & Comparisons

- What are the features of Kafka Streams? What is stream processing in Kafka?
- Explain the role of the Streams API and the Connector API.
- Explain some Kafka Streams real-time use cases.
- Compare RabbitMQ vs Apache Kafka. What are the key differences?
- What are the differences between ActiveMQ and Kafka?
- Compare traditional queuing systems vs Apache Kafka.
- What is the main difference between Kafka and Flume?
- What are the types of Kafka system tools?
- What is the importance of Java in Apache Kafka?

### JMS / IBM MQ

- Have you worked with IBM MQ or JMS? Explain how JMS works.
- Why do you need JMS? Walk through a step-by-step implementation.
- What is the difference between JMS and Kafka — when would you choose each?
- What are the steps to connect to an MQ queue manager from Java?
- What connection parameters are required to create an MQ connection in Java?
- What happens to a message sent to MQ if the queue manager goes down before acknowledging it?
- How do you ensure message retry after the queue manager comes back up? What strategies can replay or resend messages?
- Are you familiar with binding mode vs client mode in MQ?
- Have you integrated legacy systems like mainframes with Java — was it distributed MQ or another type?
- How do you read and convert messages from a mainframe (IBM MQ) into a readable format in Java?
- What code page (character set) setting is needed in Java to read mainframe MQ messages? What is Java's default character set?
- Is UTF-8 a widely supported character set in Java, and will it support Chinese characters?
- If the upstream system sends data in a different code page, should you read it as UTF-8 or as the specific code page?
