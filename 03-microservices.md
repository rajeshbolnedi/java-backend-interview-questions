# Microservices

56 questions.

### Fundamentals

- What are microservices? Explain how you implement microservice architecture using Spring Boot.
- How do microservices communicate with each other?
- How does one microservice call another microservice's API and get a response?
- What are the basic differences between synchronous and asynchronous communication?
- What libraries do you use for synchronous vs asynchronous inter-service calls?
- How do you implement asynchronous calls between microservices?
- What are the primary reasons to choose REST over SOAP when building new microservices?

### Monolith vs Microservices

- Why migrate from monolith to microservices instead of staying monolithic?
- Why can a monolith slow down releases even though it is a single deployment unit?
- If a small monolith (4–5 services) performs fine, why still choose microservices?
- When should you choose microservices over a monolith in a cost-sensitive large organization?

### Architecture & Design

- What is your typical microservices design or architecture (event-driven or other patterns)?
- Why use Domain-Driven Design (DDD) and event-driven architecture vs other styles?
- What other architectures exist besides DDD (monolith, SOA, layered, event-driven), and what are DDD's advantages?
- How are domain events tracked in a DDD + Kafka system, and how does DDD event handling differ from synchronous REST calls?
- How do you decide between synchronous vs asynchronous calls and database architecture for a new system?
- How do you call third-party/external APIs from microservices and pass request/response data?
- How do you call two or more APIs asynchronously and combine their responses into one?
- How do you handle an async POST flow where Kafka persists data to a database?
- What are the advantages of async calls, and how have you implemented retries?
- How do you implement retries in reactive service-to-service calls when a dependency is down?
- Can you elaborate on an orchestration framework you used (reactive/event-driven) and its benefits?

### Data & Boundaries

- Explain your database choices and how you connect them with microservices.
- How do you create entities for parent-child relationships (e.g., Employee and Address) in your microservices?
- How do you handle parent-child updates using Kafka in an event-driven architecture?
- Why avoid heavy cross-service foreign-key joins, and how does tagging/reference-by-ID help?
- How do you logically segregate data and maintain bounded contexts across microservices?
- How do you manage database references/relationships in a microservices architecture?
- Why give each microservice its own database, and what problems does that create?

### Resilience & Consistency

- Explain the concept of idempotency. Why is it critical for a Kafka consumer?
- Are you familiar with the saga pattern for distributed transactions?
- Have you worked with the inbox/outbox pattern?
- How are Kafka failures handled in an event-driven system (retries, DLQ, saga, idempotency)?
- How did you achieve graceful degradation in your APIs?
- What is the role of the circuit breaker pattern in fault tolerance for your Spring Boot microservice?
- Have you worked on distributed architectures? Explain a real-time use case from your project.
- How did you implement distributed transactions across multiple microservices?
- What approach did you follow to avoid data inconsistency in distributed systems?
- How did you implement the saga pattern with retries, compensating transactions, and rollback handling? What happens if one saga step fails?
- How do you ensure database consistency when inserting data from a third-party web service that may timeout or respond slowly?
- Service A depends on Service B and B is down — what do you do (fallback, circuit breaker, queue)?
- How do you design retry logic without creating duplicates?
- What is the risk of combining retries with a circuit breaker, and how do you avoid a retry storm?
- What is the Bulkhead pattern, and how does Resilience4j implement it?
- What are the core principles of a REST API, and what is the difference between PUT and PATCH?
- What does idempotency mean for a REST API?
- What is rate limiting, and how would you implement it?
- If an aggregator depends on a slow downstream service and requests pile up, how do you stop a cascading failure?

### Scaling & Observability

- How did you scale your Spring Boot microservices during peak traffic conditions? How do you handle sudden high traffic?
- What was your role in implementing Kubernetes auto-scaling and load balancing?
- How did you implement distributed tracing and centralized logging in your project?
- How do you trace a request flow across multiple microservices and Kafka events?
- How did you integrate a React frontend with backend Spring Boot microservices?

### Security

- How would you secure APIs, a single-page application, and enable SSO — which protocols would you use for each?
- Give a scenario where you used SAML for authentication.
- Give a scenario where you used JWT for authentication.
