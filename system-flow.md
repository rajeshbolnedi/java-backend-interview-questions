# System flow

One generic request-and-response flow for each technology category. Each diagram shows the hops in both directions.

## Spring Boot and Spring Framework

```mermaid
flowchart LR
  subgraph request [Request]
    client[Client] --> dns[DNS]
    dns --> tls[TLS]
    tls --> lb[Load balancer]
    lb --> security[Security filter chain]
    security --> cors[CORS filter]
    cors --> dispatcher[Dispatcher servlet]
    dispatcher --> mapping[Handler mapping]
    mapping --> controller[Controller]
    controller --> binding[Request binding]
    binding --> validator[Validation]
    validator --> service[Service]
    service --> tx[Transaction manager]
    tx --> repository[Repository]
    repository --> jdbc[JDBC]
    jdbc --> pool[Connection pool]
    pool --> db[(Database)]
  end
  subgraph response [Response]
    db2[(Database)] --> pool2[Connection pool]
    pool2 --> jdbc2[JDBC]
    jdbc2 --> repository2[Repository]
    repository2 --> service2[Service]
    service2 --> controller2[Controller]
    controller2 --> advice[Response advice]
    advice --> dispatcher2[Dispatcher servlet]
    dispatcher2 --> security2[Security filter chain]
    security2 --> client2[Client]
  end
```

## Microservices

```mermaid
flowchart LR
  subgraph request [Request]
    client[Client] --> dns[DNS]
    dns --> edge[Edge proxy]
    edge --> gateway[API gateway]
    gateway --> limit[Rate limit]
    limit --> auth[Authentication]
    auth --> discovery[Service discovery]
    discovery --> serviceA[Service]
    serviceA --> breaker[Circuit breaker]
    breaker --> dbA[(Own database)]
    serviceA --> outbox[Outbox]
    outbox --> broker[Message broker]
    broker --> serviceB[Other service]
    serviceB --> dbB[(Own database)]
  end
  subgraph response [Response]
    dbB2[(Own database)] --> serviceB2[Other service]
    serviceB2 --> broker2[Message broker]
    broker2 --> serviceA2[Service]
    dbA2[(Own database)] --> serviceA2
    serviceA2 --> gateway2[API gateway]
    gateway2 --> edge2[Edge proxy]
    edge2 --> client2[Client]
  end
```

## Kafka and messaging

```mermaid
flowchart LR
  subgraph publish [Publish]
    app[Producer app] --> serializer[Serializer]
    serializer --> partitioner[Partitioner]
    partitioner --> producer[Producer client]
    producer --> broker[Broker]
    broker --> topic[Topic]
    topic --> partition[Partition]
    partition --> leader[Leader replica]
    leader --> isr[In-sync replicas]
    isr --> ack[Replica ack]
    ack --> producer
    producer --> app
  end
  subgraph consume [Consume]
    leader2[Leader replica] --> fetch[Fetch request]
    fetch --> group[Consumer group]
    group --> deserializer[Deserializer]
    deserializer --> consumer[Consumer app]
    consumer --> process[Business handler]
    process --> offset[Offset commit]
    offset --> broker2[Broker]
    process --> retry[Retry topic]
    retry --> dlq[Dead-letter topic]
  end
```

## AWS and Cloud

```mermaid
flowchart LR
  subgraph request [Request]
    user[User] --> dns[DNS]
    dns --> waf[WAF]
    waf --> lb[Load balancer]
    lb --> listener[Listener]
    listener --> rule[Listener rule]
    rule --> target[Target group]
    target --> health[Health check]
    health --> subnet[Private subnet]
    subnet --> sg[Security group]
    sg --> compute[Private compute]
    compute --> role[IAM role]
    role --> secrets[Secrets store]
    role --> db[(Managed database)]
    role --> cache[Cache]
    role --> storage[Object storage]
    role --> queue[Queue]
    compute --> logs[Logs and metrics]
  end
  subgraph response [Response]
    db2[(Managed database)] --> compute2[Private compute]
    cache2[Cache] --> compute2
    storage2[Object storage] --> compute2
    queue2[Queue] --> compute2
    compute2 --> target2[Target group]
    target2 --> lb2[Load balancer]
    lb2 --> user2[User]
  end
```

## React / Frontend

```mermaid
flowchart LR
  subgraph request [Request]
    browser[Browser] --> bundle[JavaScript bundle]
    bundle --> router[Router]
    router --> guard[Route guard]
    guard --> page[Page component]
    page --> child[Child component]
    child --> hooks[Hooks]
    hooks --> local[Local state]
    hooks --> context[Shared context]
    hooks --> cache[Server-state cache]
    cache --> http[HTTP client]
    http --> interceptor[Request interceptor]
    interceptor --> api[Backend API]
  end
  subgraph response [Response]
    api2[Backend API] --> interceptor2[Response interceptor]
    interceptor2 --> cache2[Server-state cache]
    cache2 --> child2[Child component]
    local2[Local state] --> child2
    context2[Shared context] --> child2
    child2 --> reconcile[Reconcile]
    reconcile --> dom[DOM update]
    dom --> browser2[Browser]
  end
```

## Terraform, DevOps, CI/CD, Docker and Kubernetes

```mermaid
flowchart LR
  subgraph deliver [Deliver]
    dev[Developer] --> git[Git repository]
    git --> pr[Pull request]
    pr --> ci[CI pipeline]
    ci --> checkout[Checkout]
    checkout --> build[Build]
    build --> tests[Tests]
    tests --> scan[Security scan]
    scan --> package[Package]
    package --> image[Container image]
    image --> registry[Image registry]
    iac[Infrastructure as code] --> plan[Plan]
    plan --> apply[Apply]
    apply --> network[Network and IAM]
    network --> cluster[Orchestrator]
    registry --> pull[Image pull]
    pull --> cluster
    cluster --> rollout[Rollout]
    rollout --> workload[Running workload]
    workload --> probe[Health probe]
    probe --> service[Cluster service]
  end
  subgraph feedback [Feedback]
    service2[Cluster service] --> logs[Logs and metrics]
    logs --> ci2[CI pipeline]
    ci2 --> dev2[Developer]
  end
```

## SQL and Databases

```mermaid
flowchart LR
  subgraph request [Request]
    app[Application] --> pool[Connection pool]
    pool --> conn[Connection]
    conn --> session[Session]
    session --> parser[SQL parser]
    parser --> rewrite[Rewriter]
    rewrite --> planner[Query planner]
    planner --> optimizer[Optimizer]
    optimizer --> executor[Executor]
    executor --> buffer[Buffer cache]
    buffer --> index[Index]
    index --> heap[Table pages]
    heap --> disk[(Disk)]
  end
  subgraph response [Response]
    disk2[(Disk)] --> heap2[Table pages]
    heap2 --> rows[Matching rows]
    rows --> lock[Row lock]
    lock --> wal[Write-ahead log]
    wal --> executor2[Executor]
    executor2 --> conn2[Connection]
    conn2 --> app2[Application]
    app2 --> commit[Commit or rollback]
    commit --> disk2
    disk2 --> ack[Ack]
    ack --> app2
  end
```

## LangChain4j and Spring AI

```mermaid
flowchart LR
  subgraph request [Request]
    app[Application] --> template[Prompt template]
    template --> system[System prompt]
    system --> memory[Chat memory]
    app --> retriever[Retriever]
    retriever --> embed[Embedding model]
    embed --> vectors[(Vector store)]
    vectors --> chunks[Top chunks]
    chunks --> rerank[Reranker]
    memory --> window[Context window]
    rerank --> window
    window --> model[Model]
    model --> schema[Tool schema]
    schema --> tool[Tool]
    tool --> validate[Argument check]
    validate --> model
  end
  subgraph response [Response]
    model2[Model] --> parser[Output parser]
    parser --> memory2[Chat memory]
    memory2 --> app2[Application]
  end
```

## Angular

```mermaid
flowchart LR
  subgraph request [Request]
    browser[Browser] --> bootstrap[Bootstrap]
    bootstrap --> router[Router]
    router --> guard[Route guard]
    guard --> resolver[Resolver]
    resolver --> component[Component]
    component --> service[Service]
    service --> interceptor[HTTP interceptor]
    interceptor --> api[Backend API]
  end
  subgraph response [Response]
    api2[Backend API] --> interceptor2[HTTP interceptor]
    interceptor2 --> service2[Service]
    service2 --> component2[Component]
    component2 --> binding[Template binding]
    binding --> detect[Change detection]
    detect --> dom[DOM update]
    dom --> browser2[Browser]
  end
```

## Spring Data JPA and Hibernate

```mermaid
flowchart LR
  subgraph write [Write]
    repo[Repository] --> query[Query method]
    query --> em[Entity manager]
    em --> context[Persistence context]
    context --> cache1[First-level cache]
    cache1 --> entity[Managed entity]
    entity --> dirty[Dirty check]
    dirty --> flush[Flush]
    flush --> generator[SQL generator]
    generator --> jdbc[JDBC]
    jdbc --> pool[Connection pool]
    pool --> db[(Database)]
    tx[Transaction] --> commit[Commit]
    commit --> flush
  end
  subgraph read [Read]
    db2[(Database)] --> pool2[Connection pool]
    pool2 --> jdbc2[JDBC]
    jdbc2 --> result[Result set]
    result --> hydrate[Hydration]
    hydrate --> context2[Persistence context]
    context2 --> repo2[Repository]
  end
```

## Redis

```mermaid
flowchart LR
  subgraph hit [Cache hit]
    app[Application] --> client[Redis client]
    client --> pool[Connection]
    pool --> command[GET command]
    command --> cache[(Redis)]
    cache --> value[Cached value]
    value --> decode[Deserialize]
    decode --> app2[Application]
  end
  subgraph miss [Cache miss]
    app3[Application] --> client3[Redis client]
    client3 --> cache3[(Redis)]
    cache3 --> missNode[Miss]
    missNode --> source[(Source of truth)]
    source --> app4[Application]
    app4 --> encode[Serialize]
    encode --> ttl[Set with TTL]
    ttl --> cache4[(Redis)]
    cache4 --> evict[Eviction policy]
    evict --> ack[Ack]
    ack --> app5[Application]
  end
```

## MongoDB

```mermaid
flowchart LR
  subgraph request [Request]
    app[Application] --> driver[Driver]
    driver --> pool[Connection pool]
    pool --> db[(Database)]
    db --> collection[Collection]
    collection --> parser[Query parser]
    parser --> planner[Query planner]
    planner --> index[Index]
    index --> document[Document]
    document --> project[Projection]
  end
  subgraph response [Response]
    project2[Projection] --> cursor[Cursor]
    cursor --> driver2[Driver]
    driver2 --> decode[Decode document]
    decode --> app2[Application]
  end
  subgraph write [Write]
    app3[Application] --> driver3[Driver]
    driver3 --> collection3[Collection]
    collection3 --> journal[Journal]
    journal --> disk[(Disk)]
    disk --> ack[Write ack]
    ack --> app4[Application]
  end
```
