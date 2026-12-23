# Spring Boot & Spring Framework

143 questions. Each answer is one or two technical points.

### Basics & Core Concepts

- **What is Spring Boot? How is it different from the Spring Framework?**

  - Spring Framework is the core: dependency injection, MVC, and data access. You wire most of it yourself.
  - Spring Boot sits on that core and starts an application from the classpath, with embedded server, starters, and auto-configuration.

- **Why choose Spring Boot over Spring MVC? What challenges have you faced with Spring Boot?**

  - Spring MVC is the web layer. Boot is how you run it without a separate Tomcat install and a long XML setup.
  - The hard part is auto-configuration you did not expect. I exclude the one I do not want, or I replace its bean with my own.

- **What are the main features of Spring Boot?**

  - Starters, auto-configuration, an embedded server, production defaults, and Actuator.
  - Externalized configuration and profiles so the same jar runs in dev, test, and prod.

- **Explain the concept of "convention over configuration" in Spring Boot.**

  - If `spring-boot-starter-web` is on the classpath, Boot starts MVC and Tomcat without a custom setup.
  - You write configuration only where your app differs from that default.

- **What are the advantages of using Spring Boot for building applications?**

  - A service starts from `main` with one jar, and production features such as health and metrics are already there.
  - Teams spend time on business code instead of repeating the same infrastructure setup.

- **What is a Spring Boot Starter? Name some commonly used starters.**

  - A starter is a dependency that pulls a consistent set of libraries for one job.
  - Common ones are `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-security`, `spring-boot-starter-validation`, and `spring-boot-starter-actuator`.

- **What is the `@SpringBootApplication` annotation?**

  - It combines `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan` on the main class.
  - The scan starts at that class's package, so the application class belongs in the root package.

- **What is the use of `@EnableAutoConfiguration`?**

  - It turns on Boot's auto-configuration. Boot registers beans that match what is on the classpath.
  - It is already included in `@SpringBootApplication`. You rarely add it by itself.

- **What are the different ways to run a Spring Boot application?**

  - `java -jar` on the repackaged jar, the IDE, or `mvn spring-boot:run`.
  - In production the same jar runs as a container process. An external Tomcat is the exception, for a war build.

- **What is the role of `pom.xml` (Maven) or `build.gradle` (Gradle) in Spring Boot?**

  - It declares the Boot parent or the BOM, the starters, and the plugin that builds the executable jar.
  - The parent manages dependency versions so starters stay compatible with each other.

### Dependency Injection & Beans

- **What is Inversion of Control, and what is the `ApplicationContext`?**

  - Inversion of Control means the container creates objects and supplies their dependencies. The class does not call `new` for them.
  - `ApplicationContext` is that container. It reads the configuration, creates the beans, and applies injection, AOP, and events.

- **What is Dependency Injection in Spring Boot?**

  - The container creates objects and passes their collaborators in. Your class does not call `new` on them.
  - That is what makes a service testable: the test passes a fake repository.

- **What are the different types of Dependency Injection in Spring?**

  - Constructor, setter, and field injection.
  - Constructor injection is the one I use. The dependencies are required, immutable, and visible in the signature.

- **How does Spring Boot handle bean creation and management?**

  - Component scan finds `@Component` and its stereotypes. `@Bean` methods declare the rest.
  - The container creates them, injects dependencies, calls init callbacks, and on shutdown calls destroy callbacks.

- **What are the scopes of Spring beans?**

  - `singleton` is one instance per context, and it is the default. `prototype` is a new instance per request from the container.
  - Web scopes are `request`, `session`, and `application`.

- **What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?**

  - All four are picked up by component scan and become beans.
  - `@Repository` also translates persistence exceptions. `@Controller` is the web stereotype. `@Service` marks the business layer. `@Component` is the generic one.

- **Can you replace `@Service` with `@Component` — what are the implications?**

  - Yes. Both create a singleton bean. Behavior does not change.
  - You lose the layer name, and only `@Repository` has extra behavior: exception translation. `@Service` does not.

- **What is the difference between `@Autowired` and `@Inject`?**

  - Both request injection. `@Inject` is the Jakarta standard. `@Autowired` is Spring's annotation.
  - `@Autowired` can be `required = false`. I prefer one constructor and no annotation at all, which Boot treats as the injection point.

- **What is the difference between `@Bean` and `@Configuration`?**

  - `@Configuration` marks a class that declares beans. `@Bean` marks a method whose return value is a bean.
  - A `@Bean` method belongs inside a `@Configuration` class so calls between bean methods return the same singleton.

- **What is the difference between `@Qualifier` and `@Primary`?**

  - `@Primary` is the default bean when several beans share a type.
  - `@Qualifier` picks a specific bean by name at the injection point. Qualifier wins over primary.

- **Constructor vs field vs setter injection: which do you prefer, and why?**

  - Constructor injection. The object is not usable with a missing dependency, and fields can be `final`.
  - Field injection hides dependencies and is awkward to construct in a unit test. Setter injection is for an optional dependency.

- **What happens if you inject a prototype bean into a singleton, and how do you get a new instance each time?**

  - The singleton is created once, so it receives one prototype and keeps it.
  - Inject `ObjectProvider<PrototypeBean>` and call `getObject()` when you need a new one. `@Lookup` is the other option.

- **What is the Spring bean lifecycle?**

  - Create the instance, inject dependencies, run `BeanPostProcessor`s, then `@PostConstruct` or `InitializingBean`.
  - On context close, `@PreDestroy` or `DisposableBean` runs. The bean is then eligible for collection.

- **What is the difference between `@Component` and `@Configuration`?**

  - `@Component` is a bean. `@Configuration` is a bean that also declares other beans with `@Bean` methods.
  - `@Configuration` is proxied, so one `@Bean` method calling another returns the container's singleton. A `@Bean` method on a plain `@Component` does not.

- **Are `@Controller`, `@Service`, `@Repository`, and `@Component` singletons by default?**

  - Yes. One instance per application context unless you set `@Scope`.

- **What is aspect-oriented programming in Spring, and where is it used?**

  - AOP runs code around a method without putting that code in the method. Spring does it with a proxy.
  - `@Transactional` and method security are the uses that matter. I do not add a custom aspect unless the cross-cutting rule is real.

- **What are a join point, a pointcut, and an advice in Spring AOP?**

  - A join point is a place advice can run, and in Spring that is a method call. A pointcut is the expression that selects those methods.
  - Advice is the code that runs. `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, and `@Around` are the advice types. `@Around` can skip the method or change its result.

- **What is the difference between `@Bean` and `@Component`?**

  - `@Component` marks a class so component scanning registers it. `@Bean` marks a method on a `@Configuration` class, and the return value becomes the bean.
  - I use `@Bean` for a type I do not own, such as a client from a library. I use `@Component` for my own classes.

- **What does `SpringApplication.run` do, and which properties file does Boot load by default?**

  - `SpringApplication.run` creates the context, applies auto-configuration, and starts the embedded server.
  - Boot loads `application.properties` or `application.yml` from the classpath. A profile file such as `application-prod.yml` overrides it when that profile is active.

- **What is Spring Expression Language?**

  - SpEL evaluates an expression at runtime, such as `#{...}` in a value or a security rule. `@PreAuthorize("hasRole('ADMIN')")` and `@Value("#{...}")` use it.
  - I keep SpEL short. A long rule belongs in a method, not in an annotation string.

- **How do you schedule a task in Spring?**

  - `@EnableScheduling` and `@Scheduled` on a method. `fixedDelay` waits after the previous run finishes. `cron` uses a cron expression.
  - On more than one instance the same job runs on each instance unless a lock, such as ShedLock, lets only one run.

- **What is the difference between `@Cacheable`, `@CachePut`, and `@CacheEvict`?**

  - `@Cacheable` returns the cached value and skips the method on a hit. `@CachePut` always runs the method and writes the result into the cache.
  - `@CacheEvict` removes an entry, usually after a write. The key must match the key `@Cacheable` used, or the stale value stays.

- **What is `JdbcTemplate`, and what is `DataAccessException`?**

  - `JdbcTemplate` runs SQL and maps rows, and it closes the statement and the connection handling. I use it when the query is SQL and a JPA repository is the wrong fit.
  - Spring translates vendor SQL errors into `DataAccessException`, so the service catches one hierarchy instead of a database-specific error code.

- **What is a Principal in Spring Security?**

  - The `Principal` is the authenticated user on the current request. In a controller I inject `Authentication` or use `@AuthenticationPrincipal`.
  - The name and the authorities come from the token or the session. I do not trust a user id sent in the request body.

- **How do you expose a custom metric with Actuator?**

  - I register a Micrometer `Counter`, `Timer`, or `Gauge` and increment it where the business event happens. Actuator exposes it on `/actuator/metrics` or the Prometheus endpoint.
  - The metric name stays stable, and I tag it with a small set of values. A tag per user id creates too many time series.

- **What is backpressure in a reactive stream?**

  - Backpressure is the consumer telling the producer to slow down when it cannot keep up. Without it, a fast source fills memory.
  - In WebFlux the subscriber requests a number of items. I do not call a blocking JDBC driver on that thread, because it defeats the non-blocking path.

- **What is Spring Batch chunk processing?**

  - A chunk job reads items, processes them, and writes the chunk in one transaction. A failure rolls back that chunk, not the whole file.
  - I use it for a nightly import. A request-path API is the wrong place for a batch job.

- **How do you deploy a Spring Boot app in a container?**

  - The image contains the JAR and a Java runtime, and the container gets config from environment variables or a mounted secret. The process listens on the port the platform expects and handles `SIGTERM` so in-flight requests can finish.
  - Health checks use Actuator. I do not bake the production password into the image.

- **What is a cross-cutting concern, and how do you enable AOP in Spring?**

  - A concern is one job, such as posting a claim. A cross-cutting concern cuts across jobs: logging, transactions, security. AOP keeps that code out of each method.
  - `@EnableAspectJAutoProxy` turns AOP on, and `@Aspect` marks the class. Boot enables it when the AOP starter is on the classpath.

- **What is the template pattern in Spring JDBC?**

  - `JdbcTemplate` owns the repeated steps: open the connection, run the statement, translate the error, and close the resources. My code supplies the SQL and the row mapping.
  - That is why I do not write the `try/finally` close logic around every query.

- **What happened to `WebSecurityConfigurerAdapter`?**

  - It was the old base class for Spring Security configuration. It is removed. I declare a `SecurityFilterChain` bean and configure the `HttpSecurity` object.
  - A Boot 3 app that still extends the adapter will not compile.

- **How does Spring support internationalization?**

  - Message files such as `messages.properties` and `messages_fr.properties` hold the text. `MessageSource` resolves a key for the request locale.
  - The locale comes from `Accept-Language` or a user setting. I do not hard-code the English sentence in the controller.

- **How do you store a password in a Spring application?**

  - I never store the raw password. Spring Security's `PasswordEncoder`, usually BCrypt, hashes it. Login compares the hash.
  - The database password itself comes from a secret store or an environment variable, not from a committed properties file.

- **What is the difference between Spring Integration and Spring Batch?**

  - Spring Batch runs a finite job: read a file, process chunks, write the result, then stop. Spring Integration moves messages between systems with channels, filters, and routers.
  - A nightly import is Batch. A flow that reacts to a file drop or a queue message is Integration.

- **How does Spring support GraphQL, and when is it better than REST?**

  - Spring for GraphQL maps a schema to controller methods. The client asks for the fields it needs in one request.
  - I use GraphQL when screens need different shapes of the same graph. A simple resource API stays REST, because caching and authorization are easier to reason about.

### Auto Configuration & Properties

- **What is auto-configuration in Spring Boot, and how does it configure beans automatically?**

  - Auto-configuration classes declare beans that appear only when a condition matches, usually a class on the classpath or a property.
  - A DataSource appears because the JDBC driver and `spring.datasource.url` are present. Your own bean of that type replaces the default.

- **How does Spring Boot decide which auto-configurations apply, and what replaced `spring.factories` in Boot 3?**

  - Boot loads the list of auto-configuration classes and keeps the ones whose `@Conditional` matches.
  - Boot 3 reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. `spring.factories` is the Boot 2 mechanism.

- **How do you disable specific auto-configurations?**

  - `spring.autoconfigure.exclude`, or the `exclude` attribute on `@SpringBootApplication`.
  - Defining your own bean of the same type is the other way, when you want a replacement rather than nothing.

- **What is the role of `@ConfigurationProperties`?**

  - It binds a prefix such as `app.kafka` to a typed object, with validation.
  - Register it with `@EnableConfigurationProperties` or `@ConfigurationPropertiesScan`. It replaces a pile of `@Value` fields.

- **How do you map a nested YAML block into Java with `@ConfigurationProperties`?**

  - The prefix class holds the group, and a nested class holds the child keys. Field names match the YAML keys.
  - `app.connection.timeout` binds to `timeout` on a `Connection` object inside `AppProperties`. The nested type needs a setter or a JavaBean structure so Boot can bind it.

- **How do you externalize configuration in Spring Boot (`application.properties` / `application.yml`)?**

  - `application.properties` or `application.yml` sits in the jar. The same keys can be overridden by a file outside the jar, an environment variable, or a command-line argument.
  - Secrets stay out of the file. They come from the environment or a secret store.

- **What are application profiles, and how do you define, activate, and manage them (`@Profile`)?**

  - A profile is a named set of beans and properties, such as `dev` or `prod`.
  - `application-prod.yml` holds the properties. `@Profile("prod")` holds the beans. Activate it with `spring.profiles.active`.

- **How do you activate the right profile when the same jar is deployed to Dev, UAT, QA, and Production?**

  - The image does not change. The platform sets `SPRING_PROFILES_ACTIVE=prod`, or the start command passes `--spring.profiles.active=prod`.
  - Only `application-prod.yml` is applied on top of the shared file. Dev secrets are not in the production deployment.

- **How do you manage multi-environment configuration in Spring Boot?**

  - Common settings stay in `application.yml`. Each environment has `application-<profile>.yml` or, better, values injected by the platform.
  - The image is the same. The environment supplies the database URL, the pool size, and the secrets.

- **What is the order of precedence for externalized configuration (files, environment variables, command-line arguments)?**

  - Command-line arguments override environment variables. Environment variables override profile files. Profile files override `application.properties`.
  - A key set in more than one place uses the highest source. Test property sources sit above all of these.

- **How would you configure logging in Spring Boot?**

  - `logging.level.com.example=DEBUG` for levels, and a console or JSON pattern for the format.
  - A `logback-spring.xml` is only for appenders the properties cannot express. Production logs go to stdout so the platform collects them.

### Spring MVC & REST

- **What is Spring MVC, and how is it used in Spring Boot?**

  - Spring MVC maps an HTTP request to a controller method and writes the response.
  - `spring-boot-starter-web` turns it on and embeds Tomcat. You write the controller, not the servlet setup.

- **What is the role of `@RestController` vs `@Controller`?**

  - `@Controller` returns a view name unless a method is marked `@ResponseBody`.
  - `@RestController` is `@Controller` plus `@ResponseBody`, so every method returns the body, usually JSON.

- **What is the use of `@RequestMapping`, `@GetMapping`, `@PostMapping`, etc.?**

  - `@RequestMapping` maps a path and can restrict the method. `@GetMapping` and `@PostMapping` are shortcuts for one HTTP method.
  - Path, consumes, and produces live on the same annotation.

- **How does Spring handle exceptions globally (`@RestControllerAdvice`, `@ExceptionHandler`, `ResponseEntity`)?**

  - `@RestControllerAdvice` is a global `@ExceptionHandler` for controller exceptions.
  - The handler returns a `ResponseEntity` with the status and a small error body. One place maps `IllegalArgumentException` to 400 and an unknown failure to 500.

- **How do you handle custom exceptions in your microservices, especially using interceptors or handler classes?**

  - Throw a typed exception from the service, such as `ClaimNotFoundException`.
  - The advice class maps that type to a status. An interceptor is for cross-cutting request work, not for turning exceptions into HTTP responses.

- **How do you handle CORS in Spring Boot?**

  - `@CrossOrigin` on one controller, or a `CorsConfigurationSource` bean for the application.
  - I allow the real frontend origin, the methods I use, and credentials only when the browser sends them. I do not allow every origin with credentials.

- **What is Spring Boot's embedded server? Name the different types.**

  - The server runs inside the application process. Tomcat is the default.
  - Jetty and Undertow are the alternatives, selected by swapping the starter.

- **How do you configure and use an embedded Tomcat server?**

  - `server.port` and `server.servlet.context-path` cover the usual settings.
  - A `TomcatServletWebServerFactory` bean is for a connector setting the properties do not expose. You do not install Tomcat yourself.

- **What is the purpose of the service layer? Can business logic be placed in the controller instead?**

  - The service owns the business rule and the transaction. The controller maps HTTP to that call.
  - Logic in the controller cannot be reused by a listener or a job, and it is harder to test without HTTP.

- **How do you handle validation of incoming requests? What is the difference between `@Valid` and `@Validated`?**

  - Bean Validation annotations sit on the request object. `@Valid` on the parameter triggers them, and a failure becomes 400.
  - `@Validated` is Spring's annotation. Use it when you need validation groups. On a class, it also enables method validation.

- **What HTTP status codes do you return for exceptions — what do 400 and 503 mean? Walk through the common HTTP status code families.**

  - 400 is a bad request from the client. 503 is the service unavailable, usually a dependency it cannot reach.
  - 2xx is success, 3xx is a redirect, 4xx is the caller's fault, and 5xx is the server's fault. 401 is unauthenticated, 403 is unauthorized, 404 is missing, 409 is a conflict.

- **How do you manage multiple databases within a single Spring Boot application and perform CRUD operations against each?**

  - Two `DataSource` beans, each with its own `EntityManagerFactory` and transaction manager.
  - Each `@EnableJpaRepositories` points at one entity manager and one package. A repository then talks to only that database.

- **What database configurations does Spring Boot support?**

  - Boot can use an embedded database such as H2, or an external database through the datasource URL, username, and driver.
  - JDBC and JPA are both supported. A second database is a second `DataSource`, not a change in the controller.

- **What is the `DispatcherServlet`, and what is the path of a request from client to database?**

  - `DispatcherServlet` is the front controller. It chooses the controller method from the request.
  - The path is filter chain, dispatcher, controller, service, repository, database, then the JSON response back out.

- **What is the difference between `@RequestParam`, `@PathVariable`, and `@RequestBody`?**

  - `@PathVariable` is a segment of the path, such as `/claims/{id}`. `@RequestParam` is a query parameter.
  - `@RequestBody` is the deserialized body, usually JSON.

- **A consumer already calls `/api/v1/accounts`, and a new consumer needs a different contract. How do you add it without breaking the first consumer?**

  - Leave `/api/v1` unchanged and add `/api/v2` for the new request and response. Both controllers call the same service method.
  - The service speaks the domain object. Each version maps its own JSON onto that object, so the business rule is not copied.

- **What is the difference between `application.properties` and `application.yml`?**

  - The same keys and the same precedence. YAML nests keys. Properties uses dots.
  - I use YAML for a file people read. Multiple documents in one YAML file are easy to break, so profiles usually get their own file.

### Reactive (WebFlux / WebClient)

- **What is the difference between `RestTemplate` and `WebClient`?**

  - `RestTemplate` blocks the calling thread until the response arrives. It is in maintenance mode.
  - `WebClient` is non-blocking and returns `Mono` or `Flux`. It is the client I use when the rest of the call is already reactive.

- **What type of response do you get when using Spring WebFlux (`Mono` / `Flux`)?**

  - `Mono` is zero or one item. `Flux` is zero to many.
  - Nothing runs until you subscribe. A controller can return either type and WebFlux subscribes for you.

- **How do you handle errors in reactive frameworks like WebFlux?**

  - `onErrorResume` or `onErrorReturn` replaces the failure with a fallback stream.
  - `onErrorMap` turns a low-level error into a domain exception. I do not block inside the operator.

- **How do you handle HTTP error codes when a WebClient call fails?**

  - `onStatus` decides which status is an error and maps the body to an exception.
  - A 4xx from the downstream service is the caller's problem. A 5xx is a dependency failure I can retry or open the circuit on.

- **How do you implement retry mechanisms for failed WebClient API calls?**

  - `retryWhen` with a backoff, and only for 5xx and timeouts. A 4xx is not retried.
  - Cap the attempts. An idempotent call is safe to retry. A payment POST is not, unless it carries an idempotency key.

- **What is the difference between `RestTemplate`, `WebClient`, and `RestClient`?**

  - `RestTemplate` is the old blocking client. `WebClient` is non-blocking.
  - `RestClient`, since Boot 3.2, is the blocking fluent client that replaces `RestTemplate`. I use `RestClient` for ordinary MVC services.

- **When would you pick WebFlux over Spring MVC, and how do virtual threads change that choice?**

  - WebFlux when the service streams events or calls many slow I/O services and must not hold a thread per request.
  - For a typical CRUD service, MVC on virtual threads gives the same throughput with blocking code. I do not adopt WebFlux just to be async.

- **Have you worked with reactive client architecture for service-to-service calls?**

  - Yes, where one request fans out to several services and combines the results.
  - `WebClient` with `Mono.zip`, a timeout on each call, and a circuit breaker. JDBC stayed off that path because the driver blocks.

- **When would you use Feign (or `@HttpExchange`) instead of `RestTemplate` or `WebClient`?**

  - When the downstream API is a stable interface and I want a typed client instead of URL strings.
  - `@HttpExchange` is the Spring version of that interface. OpenFeign is the Spring Cloud version and also brings load balancing.

- **What does `@LoadBalanced` do?**

  - It wraps a `RestClient` or `WebClient` builder so a host name is resolved through Spring Cloud LoadBalancer.
  - `http://claim-service/claims` picks an instance. It does not retry or open a circuit by itself.

### Transactions

- **Does `@Transactional` cover both database and Kafka/JMS operations, or only the database?**

  - By default it wraps only the database transaction manager.
  - A Kafka send inside that method is not in the database transaction. A crash after the commit and before the send, or the reverse, leaves them inconsistent.

- **Can `@Transactional` coordinate DB + messaging atomically? Have you used two-phase commit (2PC)?**

  - Only with a JTA transaction manager spanning both resources. That is two-phase commit, and I avoid it.
  - The outbox pattern is the replacement: write the business row and the event row in one database transaction, then a publisher sends the event.

- **Why does `@Transactional` sometimes not run (self-invocation, method visibility, checked exceptions)?**

  - A call from one method of the class to another does not pass through the proxy, so the annotation is ignored.
  - The method must be public. A checked exception does not roll back unless `rollbackFor` says so. `RuntimeException` does.

- **What is the difference between transaction propagation `REQUIRED` and `REQUIRES_NEW`?**

  - `REQUIRED` joins the current transaction, or starts one if there is none. It is the default.
  - `REQUIRES_NEW` suspends the current transaction and commits its own. I use it for an audit row that must survive the outer rollback.

### Testing

- **How do you test Spring Boot applications?**

  - A unit test builds the service with a mocked repository and does not start Spring.
  - A slice test or `@SpringBootTest` starts the part of the context I need. Testcontainers supplies the real database for the repository.

- **What annotations are used for unit testing in Spring Boot?**

  - JUnit 5 and Mockito. `@ExtendWith(MockitoExtension.class)` when I am not starting Spring.
  - `@SpringBootTest` is an integration test, not a unit test.

- **Explain the difference between `@WebMvcTest` and `@SpringBootTest`.**

  - `@WebMvcTest` loads MVC, the one controller, and validation. Collaborators are mocked.
  - `@SpringBootTest` loads the whole application. It is slower and is for a path that crosses layers.

- **How do you write integration tests in Spring Boot?**

  - `@SpringBootTest(webEnvironment = RANDOM_PORT)` and `TestRestTemplate` or `WebTestClient`.
  - Testcontainers starts PostgreSQL or Kafka. Flyway migrates it. The test hits the real beans.

- **How do you mock beans in Spring Boot testing?**

  - `@MockitoBean` replaces a bean in the context. The older annotation is `@MockBean`.
  - I mock a downstream client. I do not mock the repository if the point of the test is the query.

- **What is the difference between `@Mock` and `@MockitoBean`?**

  - `@Mock` builds a Mockito fake with no Spring context. Use it in a plain unit test.
  - `@MockitoBean` puts that fake into the application context in place of the real bean. Use it when the test starts Spring and one collaborator must be stubbed.

- **What does `@DataJpaTest` load, and when do you use Testcontainers?**

  - `@DataJpaTest` loads only JPA, repositories, and an in-memory database by default. It rolls back each test.
  - I add Testcontainers when the query uses PostgreSQL-specific SQL that H2 will not catch.

### Spring Security & JWT

- **What is Spring Security? How is it integrated with Spring Boot?**

  - Spring Security is a filter chain in front of the servlet. It authenticates the caller and checks authorization.
  - `spring-boot-starter-security` adds the chain. Boot 3 configures it with a `SecurityFilterChain` bean, not by extending `WebSecurityConfigurerAdapter`.

- **What are the common Spring Security components?**

  - The filter chain, `AuthenticationManager`, `UserDetailsService`, and `SecurityContext`.
  - For a resource server, a JWT decoder replaces the user-details lookup on each request.

- **What are the different ways to implement authentication in Spring Boot?**

  - Form login and HTTP Basic for simple apps. JWT for a stateless API. OAuth2 login for SSO.
  - The API I work on is an OAuth2 resource server. It validates a bearer token and does not create a session.

- **What is the role of `@PreAuthorize` and `@Secured`?**

  - Both run before the method. `@Secured` takes role names. `@PreAuthorize` takes a SpEL expression.
  - I use `@PreAuthorize("hasAuthority('claim:write')")` because it can check roles, scopes, and a parameter.

- **How do you configure role-based authorization?**

  - The token or the user carries authorities. `requestMatchers("/admin/**").hasRole("ADMIN")` checks them on the path.
  - Method security covers a rule the path cannot see, such as "only the owner of this claim."

- **What is CSRF, and how does Spring Security protect against it?**

  - CSRF is a browser sending the user's cookie to your site from another site.
  - Session apps use a CSRF token on unsafe methods. A stateless bearer-token API does not use a cookie for auth, so I disable CSRF there.

- **How do you configure HTTP Basic Authentication?**

  - `http.httpBasic(Customizer.withDefaults())` on the security filter chain.
  - The caller sends `Authorization: Basic`. I use it for an internal actuator or a tool, not for the public API.

- **How do you configure JWT authentication in Spring Boot?**

  - The API is an OAuth2 resource server: `http.oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))`.
  - `spring.security.oauth2.resourceserver.jwt.jwk-set-uri` or the issuer URI supplies the key. Boot rejects a bad signature and an expired token.

- **What is the difference between stateless and stateful authentication?**

  - Stateful stores a session on the server and a session cookie in the browser.
  - Stateless puts the claims in a signed JWT. Any instance can validate it, and there is no session to replicate.

- **How does Spring Security handle session management?**

  - `SessionCreationPolicy.IF_REQUIRED` is the default for a form app. `STATELESS` creates no session.
  - A JWT API uses `STATELESS`. Concurrent session control applies only when a session exists.

- **What are Security Filters in Spring Security, and how do they work?**

  - Filters run in order before the controller. One authenticates, later ones authorize.
  - A JWT filter reads `Authorization`, validates the token, and sets the `SecurityContext`. If it does not, the authorization filter returns 401.

- **How do you implement custom authentication/authorization logic?**

  - Authentication: an `AuthenticationProvider`, or a resource-server converter that maps JWT claims to authorities.
  - Authorization: `@PreAuthorize` or a custom `AuthorizationManager`. I keep the rule in one of those, not in the controller body.

- **How can you protect your application from brute-force attacks?**

  - Rate-limit the login endpoint, lock the account after repeated failures, and do not reveal whether the user exists.
  - The identity provider should do this. The API also limits requests per token so a stolen token cannot hammer it.

- **How do you handle OAuth2 and social login (Google, Facebook) in Spring Security?**

  - `oauth2Login` redirects the browser to the provider and takes the authorization code back.
  - For an API, I do not do the social login in the resource server. The identity provider does, and the API only validates the resulting JWT.

- **Walk through the end-to-end authentication flow using Spring Security with JWT, starting from the React frontend.**

  - The React app logs in at the identity provider and sends the access token as `Authorization: Bearer` on each API call.
  - The resource server checks the signature, expiry, issuer, and audience, maps the scopes to authorities, and the controller runs only if the rule passes.

- **If you want to expose your REST API to the outside world or another team, how do you ensure the call is secure?**

  - TLS, a bearer token from our identity provider, and a scope limited to what that team needs.
  - The gateway checks the token once. The service checks it again. I do not trust a header the caller can set themselves.

- **How do you implement a middle layer (e.g., a JWT authentication filter) to secure REST APIs?**

  - A `OncePerRequestFilter` before `UsernamePasswordAuthenticationFilter` reads the bearer token and sets the authentication.
  - Boot's resource-server filter already does this. I write my own only to map custom claims. Paths that are public are `permitAll` and skip it.

- **How do you write code to create and validate JWT tokens? What configuration is required?**

  - The identity provider creates the token. I validate it. Creating tokens inside every service is the older pattern.
  - Validation needs the issuer, the audience, and the key. HMAC uses a shared secret. RSA uses the provider's public key from the JWKS endpoint.

- **How does the server verify that a JWT token has the correct signature (public key validation)?**

  - The header names the key id and the algorithm. The server loads that public key from the JWKS document.
  - It recomputes the signature and compares. A mismatch, a wrong issuer, or a wrong algorithm is a rejection. I do not accept `alg: none`.

- **What happens when a JWT access token expires — what is the role of a refresh token?**

  - The API returns 401. The access token is short-lived, often minutes.
  - The refresh token, stored so script cannot read it, is sent to the token endpoint to get a new access token. It is not sent on the API call.

- **How is a user session continued seamlessly when the access token expires?**

  - The frontend, or the gateway, calls the refresh endpoint once, stores the new access token, and retries the original request.
  - One refresh runs at a time. A failed refresh sends the user to login.

- **What happens in your system if a JWT token is expired or tampered with?**

  - The resource server rejects it before the controller. The response is 401.
  - Tampering fails the signature check. Expiry fails the `exp` check. The body does not say which, beyond an invalid token.

- **A user has access to one API but not another — how do you enforce that (fine-grained authorization)?**

  - The token carries scopes or authorities. Each endpoint declares the one it requires.
  - A missing authority is 403, not 401, because the caller is known but not allowed.

- **How do you support multiple login providers (SSO + OAuth)?**

  - One identity provider brokers the others. The API trusts only that issuer.
  - I do not add Google, SAML, and a local login as three separate verifiers in the service. The claims that reach the service look the same.

- **How do you secure APIs from external attacks?**

  - TLS, short-lived tokens, authorization on every route, and input validation.
  - Rate limits, a size limit on the body, security headers, and no stack traces in the error body. Dependencies are scanned in the build.

- **How do you secure a REST API with Spring Security and JWT on Boot 3 (`SecurityFilterChain`, OAuth2 Resource Server)?**

  - A `SecurityFilterChain` bean sets `csrf` off, sessions to `STATELESS`, and `oauth2ResourceServer().jwt()`.
  - `authorizeHttpRequests` permits health and requires an authenticated token everywhere else. Method security handles the finer rules.

- **What is the difference between authentication and authorization?**

  - Authentication is who the caller is. A valid token establishes it.
  - Authorization is what that caller may do. It runs after authentication and returns 403 when the identity is real but the right is missing.

- **How do you expose one public API and one authenticated API in the same application?**

  - `requestMatchers("/public/**").permitAll()` and `anyRequest().authenticated()` on the same filter chain.
  - The public matcher is declared first. A public route still validates its input. It just does not require a token.

- **How would you secure every API under `/v1` and leave `/v2` open?**

  - Match `/v1/**` as authenticated and `/v2/**` as `permitAll`.
  - I would not leave a version open by accident. An open `/v2` is a deliberate public contract, documented, and still rate-limited.

### Actuator, WebSocket, Caching

- **What is Spring Boot Actuator? What are the common endpoints, and how do you secure/customize them?**

  - Actuator exposes operational endpoints. `health`, `info`, and `metrics` are the ones I turn on.
  - `management.endpoints.web.exposure.include` controls the list. Health can be public. `env` and `heapdump` stay authenticated, or off.

- **How does the Actuator health endpoint work, and how do you add a check for one dependency?**

  - `GET /actuator/health` runs every `HealthIndicator`. The aggregate is UP only when all of them are UP. The datasource indicator is included once JDBC is on the classpath.
  - A custom check is a `HealthIndicator` bean that returns `Health.up()` or `Health.down(exception)`. The dependency is `spring-boot-starter-actuator`.

- **What is WebSocket, and how does Spring Boot support it? What is `@ServerEndpoint`?**

  - WebSocket is a long-lived two-way connection. Spring supports it with STOMP over WebSocket and `@EnableWebSocketMessageBroker`.
  - `@ServerEndpoint` is the raw Jakarta WebSocket API. I use Spring's messaging model unless I am tying into an existing JSR-356 endpoint.

- **How do you create a WebSocket application with Spring Boot?**

  - Add `spring-boot-starter-websocket`, enable the message broker, and register the endpoint the browser connects to.
  - A `@MessageMapping` method handles the incoming message. The reply goes to a topic the client has subscribed to.

- **How do you enable caching in Spring Boot, and how does it work with providers like Redis?**

  - `@EnableCaching` and `@Cacheable` on a read method. `@CacheEvict` on the write.
  - A `RedisCacheManager` stores the entries outside the process, so every instance sees them. I set a TTL. A cache with no expiry grows until memory fails.

- **How do you enable and configure async processing in Spring Boot?**

  - `@EnableAsync` and `@Async` on a method. It runs on a supplied executor and returns `CompletableFuture`.
  - I define the executor with a bounded queue. The default executor is not something I want in production. `@Async` on a private or self-invoked method does not run async.

- **What is the difference between `@Async` and composing `CompletableFuture` directly?**

  - `@Async` is declarative. Spring runs that method on the configured executor. The caller does not choose the pool inside the method.
  - A `CompletableFuture` chain stays in your code: `supplyAsync`, `thenCompose`, and `exceptionally`. I use that when one method must combine several async calls.

- **Your Spring Boot application is slow to start. What do you check?**

  - The auto-configuration report from `--debug`, a component scan that is wider than the application package, and `@PostConstruct` work that calls a remote system.
  - `spring.main.lazy-initialization=true` is a diagnostic, not the production fix. It shows whether startup is paying for beans the first request does not need.

### Spring Cloud

- **How does Spring Boot help you build microservices?**

  - Each service is its own Boot application with an embedded server, so it can be built and deployed separately.
  - Starters cover the web layer and the database. Actuator exposes health. Spring Cloud then adds discovery, shared config, and a gateway.

- **What is Spring Cloud? How does it relate to Spring Boot?**

  - Spring Cloud is a set of libraries for distributed systems, built as Boot starters.
  - Gateway, config, the load balancer, and circuit breakers are the pieces. Boot still runs each service.

- **How would you implement service discovery with Spring Boot (Eureka)?**

  - A Eureka server, and each service uses the Eureka client to register its host and port.
  - Callers look up the name. On Kubernetes I skip Eureka and use the Service DNS name instead.

- **What is Spring Cloud Config, and how is it used?**

  - A config server serves `application.yml` from Git, by application name and profile.
  - Clients fetch it at startup. Secrets are encrypted or, more often, left in the platform secret store rather than Git.

- **How does Spring Boot handle load balancing in a microservices architecture?**

  - Spring Cloud LoadBalancer picks an instance for a service name. `@LoadBalanced` installs it on the HTTP client.
  - Kubernetes can do the same with a Service. I use one of them, not both in series.

- **How do you implement the Circuit Breaker pattern with Spring Boot (Hystrix / Resilience4j)?**

  - Resilience4j. `@CircuitBreaker(name = "claims")` around the downstream call, with a fallback method.
  - Hystrix is retired. The fallback returns a degraded answer or a clear error, not a silent empty success.

- **Walk through a typical Spring Cloud layout (Gateway, Eureka, Config Server, LoadBalancer, Resilience4j, tracing, Kafka or RabbitMQ).**

  - The gateway is the only public entry. It routes by path. Config server or the platform supplies configuration.
  - Services call each other through the load balancer, wrap fragile calls in Resilience4j, emit traces, and use Kafka for events that must survive a restart.

- **What replaced Hystrix, Ribbon, Zuul, and Sleuth?**

  - Resilience4j replaced Hystrix. Spring Cloud LoadBalancer replaced Ribbon.
  - Spring Cloud Gateway replaced Zuul. Micrometer Tracing replaced Sleuth.

- **How does Eureka registration and heartbeat work, and when do you skip Eureka on Kubernetes?**

  - A service registers on startup and sends a heartbeat about every 30 seconds. Missed heartbeats get it evicted.
  - On Kubernetes the platform already knows the pods. A Service and DNS replace Eureka, so I do not run both.

- **In Spring Cloud Gateway, what is the difference between a route, a predicate, and a filter?**

  - A route sends a request to a downstream URI. A predicate decides whether the route matches, usually by path or header.
  - A filter changes the request or the response, such as adding a header or applying a rate limit.

- **How do you refresh configuration without restarting the application?**

  - `@RefreshScope` on the beans that must rebuild, then a POST to the refresh actuator.
  - Spring Cloud Bus pushes that refresh over Kafka or RabbitMQ so you do not call every instance. A change to a `final` field read once at startup still needs a restart.

- **What are the circuit breaker states (CLOSED, OPEN, HALF_OPEN), and how do you configure Resilience4j?**

  - CLOSED lets calls through and counts failures. OPEN fails fast. HALF_OPEN lets a few calls through to test recovery.
  - Resilience4j is configured with the failure-rate threshold, the wait in OPEN, and the number of permitted calls in HALF_OPEN. A slow-call threshold belongs there too.

## System flow

```mermaid
flowchart LR
  subgraph startup [Startup]
    build[Maven or Gradle] --> jar[Application jar]
    jar --> run[SpringApplication.run]
    run --> boot[Auto-configuration]
    props[Profiles and external config] --> boot
    boot --> context[ApplicationContext]
    context --> beans[Controller, service, repository]
    context --> aop[AOP proxy]
  end
  subgraph request [Request]
    client[Client] --> tls[TLS]
    tls --> tomcat[Embedded Tomcat]
    tomcat --> security[Security filter chain]
    security --> jwt[JWT or OAuth2]
    jwt --> cors[CORS]
    cors --> dispatcher[DispatcherServlet]
    dispatcher --> controller[RestController]
    controller --> valid[Validation]
    valid --> service[Service]
    service --> tx[Transaction]
    tx --> repo[Repository]
    repo --> pool[Connection pool]
    pool --> db[(Database)]
  end
  subgraph response [Response]
    db --> pool
    pool --> repo
    repo --> service
    service --> controller
    controller --> advice[Exception advice]
    advice --> dispatcher
    dispatcher --> security
    security --> client
  end
  subgraph side [Side calls]
    service --> cache[Redis cache]
    cache --> service
    service --> http[WebClient or Feign]
    http --> other[Other service]
    other --> http
    gateway[Cloud Gateway] --> eureka[Eureka]
    eureka --> breaker[Resilience4j]
    breaker --> service
    config[Config server] --> props
    actuator[Actuator] --> service
  end
```
