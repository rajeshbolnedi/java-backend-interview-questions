# Spring Boot & Spring Framework

113 questions.

### Basics & Core Concepts

- What is Spring Boot? How is it different from the Spring Framework?
- Why choose Spring Boot over Spring MVC? What challenges have you faced with Spring Boot?
- What are the main features of Spring Boot?
- Explain the concept of "convention over configuration" in Spring Boot.
- What are the advantages of using Spring Boot for building applications?
- What is a Spring Boot Starter? Name some commonly used starters.
- What is the `@SpringBootApplication` annotation?
- What is the use of `@EnableAutoConfiguration`?
- What are the different ways to run a Spring Boot application?
- What is the role of `pom.xml` (Maven) or `build.gradle` (Gradle) in Spring Boot?

### Dependency Injection & Beans

- What is Dependency Injection in Spring Boot?
- What are the different types of Dependency Injection in Spring?
- How does Spring Boot handle bean creation and management?
- What are the scopes of Spring beans?
- What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?
- Can you replace `@Service` with `@Component` — what are the implications?
- What is the difference between `@Autowired` and `@Inject`?
- What is the difference between `@Bean` and `@Configuration`?
- What is the difference between `@Qualifier` and `@Primary`?
- Constructor vs field vs setter injection: which do you prefer, and why?
- What happens if you inject a prototype bean into a singleton, and how do you get a new instance each time?
- What is the Spring bean lifecycle?
- What is the difference between `@Component` and `@Configuration`?
- Are `@Controller`, `@Service`, `@Repository`, and `@Component` singletons by default?
- What is aspect-oriented programming in Spring, and where is it used?

### Auto Configuration & Properties

- What is auto-configuration in Spring Boot, and how does it configure beans automatically?
- How does Spring Boot decide which auto-configurations apply, and what replaced `spring.factories` in Boot 3?
- How do you disable specific auto-configurations?
- What is the role of `@ConfigurationProperties`?
- How do you externalize configuration in Spring Boot (`application.properties` / `application.yml`)?
- What are application profiles, and how do you define, activate, and manage them (`@Profile`)?
- How do you manage multi-environment configuration in Spring Boot?
- What is the order of precedence for externalized configuration (files, environment variables, command-line arguments)?
- How would you configure logging in Spring Boot?

### Spring MVC & REST

- What is Spring MVC, and how is it used in Spring Boot?
- What is the role of `@RestController` vs `@Controller`?
- What is the use of `@RequestMapping`, `@GetMapping`, `@PostMapping`, etc.?
- How does Spring handle exceptions globally (`@RestControllerAdvice`, `@ExceptionHandler`, `ResponseEntity`)?
- How do you handle custom exceptions in your microservices, especially using interceptors or handler classes?
- How do you handle CORS in Spring Boot?
- What is Spring Boot's embedded server? Name the different types.
- How do you configure and use an embedded Tomcat server?
- What is the purpose of the service layer? Can business logic be placed in the controller instead?
- How do you handle validation of incoming requests? What is the difference between `@Valid` and `@Validated`?
- What HTTP status codes do you return for exceptions — what do 400 and 503 mean? Walk through the common HTTP status code families.
- How do you manage multiple databases within a single Spring Boot application and perform CRUD operations against each?
- What is the `DispatcherServlet`, and what is the path of a request from client to database?
- What is the difference between `@RequestParam`, `@PathVariable`, and `@RequestBody`?
- What is the difference between `application.properties` and `application.yml`?

### Reactive (WebFlux / WebClient)

- What is the difference between `RestTemplate` and `WebClient`?
- What type of response do you get when using Spring WebFlux (`Mono` / `Flux`)?
- How do you handle errors in reactive frameworks like WebFlux?
- How do you handle HTTP error codes when a WebClient call fails?
- How do you implement retry mechanisms for failed WebClient API calls?
- What is the difference between `RestTemplate`, `WebClient`, and `RestClient`?
- When would you pick WebFlux over Spring MVC, and how do virtual threads change that choice?
- Have you worked with reactive client architecture for service-to-service calls?
- When would you use Feign (or `@HttpExchange`) instead of `RestTemplate` or `WebClient`?
- What does `@LoadBalanced` do?

### Transactions

- Does `@Transactional` cover both database and Kafka/JMS operations, or only the database?
- Can `@Transactional` coordinate DB + messaging atomically? Have you used two-phase commit (2PC)?
- Why does `@Transactional` sometimes not run (self-invocation, method visibility, checked exceptions)?
- What is the difference between transaction propagation `REQUIRED` and `REQUIRES_NEW`?

### Testing

- How do you test Spring Boot applications?
- What annotations are used for unit testing in Spring Boot?
- Explain the difference between `@WebMvcTest` and `@SpringBootTest`.
- How do you write integration tests in Spring Boot?
- How do you mock beans in Spring Boot testing?
- What does `@DataJpaTest` load, and when do you use Testcontainers?

### Spring Security & JWT

- What is Spring Security? How is it integrated with Spring Boot?
- What are the common Spring Security components?
- What are the different ways to implement authentication in Spring Boot?
- What is the role of `@PreAuthorize` and `@Secured`?
- How do you configure role-based authorization?
- What is CSRF, and how does Spring Security protect against it?
- How do you configure HTTP Basic Authentication?
- How do you configure JWT authentication in Spring Boot?
- What is the difference between stateless and stateful authentication?
- How does Spring Security handle session management?
- What are Security Filters in Spring Security, and how do they work?
- How do you implement custom authentication/authorization logic?
- How can you protect your application from brute-force attacks?
- How do you handle OAuth2 and social login (Google, Facebook) in Spring Security?
- Walk through the end-to-end authentication flow using Spring Security with JWT, starting from the React frontend.
- If you want to expose your REST API to the outside world or another team, how do you ensure the call is secure?
- How do you implement a middle layer (e.g., a JWT authentication filter) to secure REST APIs?
- How do you write code to create and validate JWT tokens? What configuration is required?
- How does the server verify that a JWT token has the correct signature (public key validation)?
- What happens when a JWT access token expires — what is the role of a refresh token?
- How is a user session continued seamlessly when the access token expires?
- What happens in your system if a JWT token is expired or tampered with?
- A user has access to one API but not another — how do you enforce that (fine-grained authorization)?
- How do you support multiple login providers (SSO + OAuth)?
- How do you secure APIs from external attacks?
- How do you secure a REST API with Spring Security and JWT on Boot 3 (`SecurityFilterChain`, OAuth2 Resource Server)?
- What is the difference between authentication and authorization?
- How do you expose one public API and one authenticated API in the same application?
- How would you secure every API under `/v1` and leave `/v2` open?

### Actuator, WebSocket, Caching

- What is Spring Boot Actuator? What are the common endpoints, and how do you secure/customize them?
- What is WebSocket, and how does Spring Boot support it? What is `@ServerEndpoint`?
- How do you enable caching in Spring Boot, and how does it work with providers like Redis?
- How do you enable and configure async processing in Spring Boot?

### Spring Cloud

- What is Spring Cloud? How does it relate to Spring Boot?
- How would you implement service discovery with Spring Boot (Eureka)?
- What is Spring Cloud Config, and how is it used?
- How does Spring Boot handle load balancing in a microservices architecture?
- How do you implement the Circuit Breaker pattern with Spring Boot (Hystrix / Resilience4j)?
- Walk through a typical Spring Cloud layout (Gateway, Eureka, Config Server, LoadBalancer, Resilience4j, tracing, Kafka or RabbitMQ).
- What replaced Hystrix, Ribbon, Zuul, and Sleuth?
- How does Eureka registration and heartbeat work, and when do you skip Eureka on Kubernetes?
- In Spring Cloud Gateway, what is the difference between a route, a predicate, and a filter?
- How do you refresh configuration without restarting the application?
- What are the circuit breaker states (CLOSED, OPEN, HALF_OPEN), and how do you configure Resilience4j?
