# Design Patterns & System Design

38 questions.

### Design Patterns

- Have you worked with design patterns when adding new functionality? Which ones and why?
- What design patterns have you used in Spring Boot applications — list them.
- What design pattern did you use when breaking a monolith into microservices (strangler fig), and what benefits did you observe?
- Are you familiar with the circuit breaker pattern? Which library do you prefer (Resilience4j, Hystrix)?
- Explain the saga pattern for distributed transactions — with one example. What is the difference between choreography and orchestration?
- When would you choose two-phase commit, a saga, or event-driven eventual consistency for a cross-service workflow?
- What is Domain-Driven Design (DDD)?
- How is the builder pattern used in Spring Boot apps (complex constructors, reducing boilerplate)?
- What is the singleton pattern and how is it implemented in Spring? Give a real scenario where you used it.
- Explain the inbox/outbox pattern (transactional outbox).
- Explain idempotency as a design principle — why is it critical in event-driven systems?
- How do you write a thread-safe Singleton in plain Java (enum, holder idiom, double-checked locking)?
- Strategy vs Factory: when do you use each?
- What is CQRS, and when is it worth the complexity?
- What is Event Sourcing, and what are the benefits and drawbacks?
- What is API Composition, and when would you use it instead of CQRS?
- How does Spring Modulith help before you split a monolith?
- How do you version REST APIs and events without breaking consumers?
- What is the Observer pattern, and where does Spring use it?

### System Design & Architecture

- Walk through / draw the architecture of your last project. What diagramming tools do you use (draw.io, PlantUML)?
- Explain horizontal scaling vs vertical scaling.
- How do you diagnose and fix performance/scalability bottlenecks end-to-end?
- What are some non-functional requirements you are familiar with (scalability, reliability, performance, security)?
- How would you design a full-stack app with ~20 forms supporting save, edit, update, and download?
- How would you process up to 1000 rows, each requiring external API calls, within a 5-minute microservice timeout?
- How would you design a similarity-matching approach for duplicate detection (deduplication) in a case-management system?
- Explain an end-to-end flow: validation → DB persist → Kafka → reporting/CDC.
- What API gateway did you use, and where does SSO (e.g., Azure AD) sit in the architecture?
- Was your validation real-time or batch — and why?
- Have you used telemetry/observability and distributed tracing to debug microservices?
- What message formats have you used (XML, JSON), and which do you prefer? Why JSON over XML?
- How do you escape special characters like `&` in XML? Is there a way to include a literal `&` without escaping (CDATA)?
- How would you design a service expected to handle about 10,000 requests per second at peak?
- How would you design a notification fan-out so one event reaches several independent consumers?
- How would you design an audit-log pipeline with Kafka?
- How would you design a cache for a read-heavy service, including invalidation?
- How would you design retries with exponential backoff for a flaky downstream call?
- How would you design a leaderboard that many clients read while one writer updates the score?
