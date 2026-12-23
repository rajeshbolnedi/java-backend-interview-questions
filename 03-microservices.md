# Microservices

63 questions. Each answer is one or two technical points.

### Fundamentals

- **What are microservices? Explain how you implement microservice architecture using Spring Boot.**

  - A microservice owns one business capability, its data, and its deployable unit. Other services reach it through an API or an event.
  - Each one is a Spring Boot jar, its own database, a pipeline, and a health check. I do not split a service until the boundary is clear.

- **How do microservices communicate with each other?**

  - Synchronous HTTP when the caller needs the answer to finish the request.
  - Asynchronous Kafka when the work can finish later and the sender must not fail because the receiver is down.

- **How does one microservice call another microservice's API and get a response?**

  - A typed client, `RestClient` or `@HttpExchange`, calls the other service by its name through the load balancer.
  - The call has a timeout, a limited retry for safe methods, and a circuit breaker. The response is mapped to a DTO, not to the other service's entity.

- **What are the basic differences between synchronous and asynchronous communication?**

  - Synchronous means the caller waits and gets a success or a failure in that request.
  - Asynchronous means the caller publishes a message and moves on. The result arrives later, and the caller needs a way to learn it.

- **What libraries do you use for synchronous vs asynchronous inter-service calls?**

  - Synchronous: `RestClient` or Spring's `@HttpExchange`, with Resilience4j.
  - Asynchronous: Spring Kafka. I do not use `@Async` HTTP as a substitute for a broker.

- **How do you implement asynchronous calls between microservices?**

  - The producer writes the business change and an outbox row in one transaction. A publisher sends the row to a Kafka topic.
  - The consumer is idempotent. It applies the event once, even if the message is delivered again.

- **What are the primary reasons to choose REST over SOAP when building new microservices?**

  - REST is JSON over HTTP, easy to call from any client, and cacheable where the method allows it.
  - SOAP is a formal XML contract. I use it only to reach a system that already exposes SOAP.

### Monolith vs Microservices

- **Why migrate from monolith to microservices instead of staying monolithic?**

  - When parts of the system need to scale, deploy, or fail independently, and teams are blocked on one codebase.
  - I do not split a small system that one team ships every day. The network and the data split have a cost.

- **Why can a monolith slow down releases even though it is a single deployment unit?**

  - Every change goes through one build, one test suite, and one release window. Unrelated teams wait on each other.
  - A risky change in one module forces a deploy of the whole application.

- **If a small monolith (4–5 services) performs fine, why still choose microservices?**

  - I would not, if one team owns it and the release is fast.
  - Split only the piece with a different scaling need or a different change rate. Four services for four packages is overhead.

- **When should you choose microservices over a monolith in a cost-sensitive large organization?**

  - When independent deploy and a hard data boundary save more than they cost in platform, tracing, and on-call.
  - If the budget cannot fund observability and a platform team, a modular monolith is the cheaper system that still ships.

### Architecture & Design

- **What is your typical microservices design or architecture (event-driven or other patterns)?**

  - Synchronous calls for a query the user is waiting on. Kafka events for a fact other services need to react to.
  - Each service owns its tables. The gateway is the only public entry.

- **Why use Domain-Driven Design (DDD) and event-driven architecture vs other styles?**

  - DDD draws the service boundary on the business language, so two teams do not share a table.
  - Events carry what happened across that boundary. A shared database is simpler until the teams need to change on different schedules.

- **What other architectures exist besides DDD (monolith, SOA, layered, event-driven), and what are DDD's advantages?**

  - A monolith is one deployable. SOA is coarser services, often sharing data and an ESB. A layered app separates controller, service, and repository inside one process.
  - DDD's advantage is a bounded context: one model, one owner, and an explicit event or API at the edge.

- **How are domain events tracked in a DDD + Kafka system, and how does DDD event handling differ from synchronous REST calls?**

  - The event is a past fact, such as `ClaimSubmitted`, stored in the outbox and then on a topic. Consumers keep their own copy of what they need.
  - REST asks for the current state and waits. An event does not call back. The consumer applies it when it can.

- **How do you decide between synchronous vs asynchronous calls and database architecture for a new system?**

  - If the user is waiting and the answer is required, it is a synchronous call. If the work is a reaction, it is an event.
  - One database per service. A join that crosses services becomes an API call or a local read model, not a foreign key.

- **How do you call third-party/external APIs from microservices and pass request/response data?**

  - A client class with a timeout, a retry only for safe failures, and a circuit breaker. Map their JSON to our DTO at the edge.
  - I do not let a vendor schema leak into the domain. Their ids are stored as references.

- **How do you call two or more APIs asynchronously and combine their responses into one?**

  - `CompletableFuture` or `Mono.zip` runs the calls together, each with its own timeout.
  - I combine the results in the aggregator. If one is optional, its failure becomes a partial response. If it is required, the request fails.

- **How do you handle an async POST flow where Kafka persists data to a database?**

  - The API validates, writes an outbox row, and returns 202 with an id. It does not pretend the consumer has finished.
  - The consumer inserts in its database and is idempotent on that id. The client polls or listens for the completion event.

- **What are the advantages of async calls, and how have you implemented retries?**

  - The caller stays up when the receiver is down, and a spike is absorbed by the topic.
  - Retries use backoff and a max count, then a dead-letter topic. The consumer deduplicates so a retry is safe.

- **How do you implement retries in reactive service-to-service calls when a dependency is down?**

  - `retryWhen` with exponential backoff, only on timeout and 5xx, with a limit.
  - A 4xx is not retried. The circuit breaker opens if the failures continue, so the retries stop.

- **Can you elaborate on an orchestration framework you used (reactive/event-driven) and its benefits?**

  - For a short fan-out I orchestrate in one service with `CompletableFuture` and a timeout.
  - For a long business process I use a saga of events, not a distributed transaction. Each step has a compensating action.

### Data & Boundaries

- **Explain your database choices and how you connect them with microservices.**

  - PostgreSQL for transactional data, through Spring Data JPA and a pool per service.
  - A service never opens another service's database. Kafka carries the facts it is allowed to know.

- **How do you create entities for parent-child relationships (e.g., Employee and Address) in your microservices?**

  - If they change together and one service owns them, they are one aggregate: `Employee` and `Address` in the same database, `@OneToMany`.
  - If another service owns addresses, the employee stores an address id, not a foreign key across databases.

- **How do you handle parent-child updates using Kafka in an event-driven architecture?**

  - The owning service publishes one event for the aggregate, including the child state that others may store.
  - Consumers upsert their local copy by id. They do not reach into the owner's tables to join parent and child.

- **Why avoid heavy cross-service foreign-key joins, and how does tagging/reference-by-ID help?**

  - A foreign key across services couples their deploys and their schemas. A join across the network is a hidden distributed query.
  - Store the other service's id. When you need a name, call the API or keep a small local copy updated by events.

- **How do you logically segregate data and maintain bounded contexts across microservices?**

  - Each context has its own model and its own schema. The same person can be a `Customer` in billing and a `Patient` in claims.
  - They share an id. They do not share a table or a Java entity.

- **How do you manage database references/relationships in a microservices architecture?**

  - Inside one service, real foreign keys. Across services, an id and an event.
  - Referential integrity across the network is checked in the application, and it is eventually consistent.

- **Why give each microservice its own database, and what problems does that create?**

  - So one service can change its schema and scale its data without taking the others down.
  - You lose cross-service joins and a single transaction. Consistency becomes sagas, idempotency, and read models.

### Resilience & Consistency

- **Explain the concept of idempotency. Why is it critical for a Kafka consumer?**

  - Doing the operation twice has the same effect as doing it once. A unique key on the message id makes the second insert a no-op.
  - Kafka delivers at least once. Without idempotency, a rebalance or a retry writes the payment twice.

- **Are you familiar with the saga pattern for distributed transactions?**

  - A saga is a sequence of local transactions. Each step publishes an event that starts the next.
  - If a step fails, later services run a compensating action. There is no global rollback.

- **Have you worked with the inbox/outbox pattern?**

  - The outbox writes the event in the same database transaction as the business change, then a relay publishes it.
  - The inbox stores the consumed message id in the same transaction as the update, so a redelivery does not apply twice.

- **How are Kafka failures handled in an event-driven system (retries, DLQ, saga, idempotency)?**

  - A transient failure is retried with backoff. A poison message goes to a dead-letter topic after the limit.
  - The consumer is idempotent. A saga step that fails publishes a compensation event rather than leaving the other services committed.

- **How did you achieve graceful degradation in your APIs?**

  - A non-critical dependency has a fallback: cached data, or a response that says that part is unavailable.
  - The request still returns. A critical dependency fails the request with a clear 503 instead of hanging.

- **What is the role of the circuit breaker pattern in fault tolerance for your Spring Boot microservice?**

  - After a threshold of failures it stops calling the bad dependency and fails fast.
  - That protects our threads and the other service. Half-open lets a few calls through to see if it recovered.

- **Have you worked on distributed architectures? Explain a real-time use case from your project.**

  - A claim submission returns as soon as it is accepted. Pricing, documents, and notification run off the `ClaimSubmitted` event.
  - The user sees status by polling or a push. The services do not call each other in one long request.

- **How did you implement distributed transactions across multiple microservices?**

  - I do not use a two-phase commit across services.
  - Each service commits locally. The outbox publishes the event. A saga compensates if a later step fails.

- **What approach did you follow to avoid data inconsistency in distributed systems?**

  - One owner for each piece of data, idempotent consumers, and an outbox so the event is not lost after the commit.
  - Read models are allowed to be a few seconds behind. A balance the user just changed is read from the owner, not from a replica that may lag.

- **How did you implement the saga pattern with retries, compensating transactions, and rollback handling? What happens if one saga step fails?**

  - Each step has a forward action and a compensation. A failure event tells the earlier services to undo.
  - Retries cover a timeout. If compensation itself fails, the saga stays in a failed state for a person or a job to resolve. There is no automatic global rollback.

- **How do you ensure database consistency when inserting data from a third-party web service that may timeout or respond slowly?**

  - Set a timeout. Send an idempotency key. If I time out, I ask the vendor whether the operation landed before I retry.
  - I commit my row only when I know their result, or I store a pending state and reconcile it. I do not insert twice because the first call was slow.

- **Service A depends on Service B and B is down — what do you do (fallback, circuit breaker, queue)?**

  - If A can answer without B, return the fallback and open the circuit.
  - If the work must happen, put it on a queue and return 202. If the user needed B's answer now, return 503.

- **How do you design retry logic without creating duplicates?**

  - Retry only idempotent operations, and send the same idempotency key on every attempt.
  - The receiver stores that key uniquely. A duplicate request returns the first result.

- **What is the risk of combining retries with a circuit breaker, and how do you avoid a retry storm?**

  - Many callers retrying a sick service multiply the traffic and keep it down.
  - The breaker opens so retries stop. Backoff has jitter. A limit on attempts, and the retry sits behind the breaker, not around it in a tight loop.

- **What is the Bulkhead pattern, and how does Resilience4j implement it?**

  - A bulkhead isolates a dependency so a slow call cannot use every thread in the process.
  - Resilience4j's bulkhead caps the concurrent calls, or the thread-pool bulkhead gives that dependency its own pool. Extra calls fail fast.

- **What are the core principles of a REST API, and what is the difference between PUT and PATCH?**

  - Resources have URIs. Use the HTTP methods. The server holds the state. Responses say what happened with a status code.
  - PUT replaces the whole resource. PATCH applies a partial change. PUT is idempotent. PATCH is idempotent only if the patch says so.

- **What does idempotency mean for a REST API?**

  - Repeating the same request does not change the outcome again. GET, PUT, and DELETE are defined that way.
  - POST is not, so a create that the client may retry takes an `Idempotency-Key` header and returns the original response.

- **What is rate limiting, and how would you implement it?**

  - A cap on requests per client in a window, so one caller cannot exhaust the service.
  - A gateway or Bucket4j with Redis counts the key, usually the client id. Over the limit returns 429 with `Retry-After`.

- **If an aggregator depends on a slow downstream service and requests pile up, how do you stop a cascading failure?**

  - A timeout shorter than our own deadline, a bulkhead so the slow calls use only their threads, and a circuit breaker.
  - Shed load with a limit on concurrent requests. The aggregator fails fast instead of queueing until it runs out of memory.

- **Why do distributed transactions get hard once each microservice owns its database?**

  - A business step such as place-order, charge, and reserve-stock now spans several databases. One local commit cannot roll the others back.
  - If payment succeeds and inventory fails, you need an explicit undo. A single `BEGIN`/`COMMIT` is no longer available.

- **What are the trade-offs of two-phase commit across microservices?**

  - A coordinator asks every participant to prepare, then tells them all to commit or abort. The result is strong consistency.
  - It is slow, the coordinator is a single point of failure, and a crash can leave participants holding locks. I do not use it as the default across services.

- **When is a compensating action not enough?**

  - A refund, a cancel, or a stock release can undo a completed step. A package that has already shipped cannot be un-shipped by a database update.
  - Compensation also needs a record of which steps finished. Without that, the undo does not know what to reverse.

- **Where should idempotency keys be stored, and how do you handle two duplicate requests at the same time?**

  - Redis is the usual store: low latency and a TTL. A payment also keeps a unique constraint in the database.
  - Claim the key with `SETNX` / `setIfAbsent`, not a check followed by a set. The loser gets 409, or waits and then returns the first response.

- **A client retries the same request after a timeout. How do you keep the result consistent?**

  - A timeout can mean the response was lost after the server finished. The retry must return the stored result, not run the charge again.
  - Keep a state such as pending, processing, and completed. Forward the same idempotency key to the downstream gateway so it does not charge twice either.

### Scaling & Observability

- **How did you scale your Spring Boot microservices during peak traffic conditions? How do you handle sudden high traffic?**

  - Horizontal scale: more instances behind the load balancer, and a pool and a database that can take the extra connections.
  - Autoscale on CPU or on request latency. A sudden spike is also absorbed by a queue for work that is not part of the response.

- **What was your role in implementing Kubernetes auto-scaling and load balancing?**

  - The Service load-balances across pods. An HPA adds pods from CPU or from a custom metric such as consumer lag.
  - I set requests and limits so the scheduler can place the pod, and a readiness probe so traffic does not hit a pod that is not ready.

- **How did you implement distributed tracing and centralized logging in your project?**

  - Micrometer Tracing puts a trace id on the log line and on the outbound call. OpenTelemetry exports the spans.
  - Logs go to stdout and are collected in one place, indexed by trace id, so one id finds the whole request.

- **How do you trace a request flow across multiple microservices and Kafka events?**

  - The trace id travels on HTTP headers. For Kafka it travels in a message header, and the consumer starts a child span.
  - I can follow the request from the gateway through the service and into the consumer that handled the event.

- **How did you integrate a React frontend with backend Spring Boot microservices?**

  - The browser talks only to the gateway, not to each service. It sends the bearer token.
  - The UI uses the API's DTOs. It does not know how many services sit behind one screen.

### Security

- **How would you secure APIs, a single-page application, and enable SSO — which protocols would you use for each?**

  - SSO uses OIDC, which is OAuth2 plus identity. The SPA uses authorization code with PKCE.
  - The API is a resource server and accepts only the access token. SAML is for an older enterprise identity provider, brokered by the same login service.

- **Give a scenario where you used SAML for authentication.**

  - A company identity provider that only speaks SAML. The user signs in there, and our login service turns the assertion into the session or the token our API understands.
  - The resource server still sees a JWT. It does not parse SAML.

- **Give a scenario where you used JWT for authentication.**

  - The SPA calls the API with a bearer access token. Every instance validates the signature locally.
  - No session is stored. Authorization is the scopes inside the token.

- **How do you use the OAuth 2.0 client-credentials flow when one service calls another?**

  - The caller sends its own client id and secret to the token endpoint and gets an access token. No user is involved.
  - It calls the other service with `Authorization: Bearer`. That service checks the signature and requires the scope for the operation.

- **How does mTLS work between two microservices, and what does the receiver check?**

  - TLS is Transport Layer Security. Mutual TLS means the caller also presents a certificate, so both sides prove who they are.
  - The receiver trusts the certificate only if it chains to a known CA, is unexpired, and names a service that is allowed to call. A failed check ends the connection before the controller runs.
