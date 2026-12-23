# AWS & Cloud

67 questions. Each answer is one or two technical points.

### AWS fundamentals

- **How do a Region, an Availability Zone, and an edge location differ?**

  - A Region is a geographic area. An Availability Zone is an isolated location inside that Region, and I run the service in at least two AZs.
  - An edge location serves CloudFront close to the user. It is not a place where I launch the Spring Boot service.

- **What is the shared responsibility model for a Java service on AWS?**

  - AWS secures the cloud: data centers, hardware, and the managed service underneath. I secure what I configure: IAM, the security group, the data, and the application.
  - On ECS Fargate I do not patch the host. I still own the image, the task role, and who can read the database.

- **How do S3, EBS, and EFS differ?**

  - S3 stores objects and the app reads them by API. EBS is a block volume attached to one instance in one AZ.
  - EFS is a shared file system several instances can mount. A Spring service stores uploads in S3, not on the container disk.

### IAM

- **What is the difference between an IAM user, an IAM role, and IAM Identity Center?**

  - A user is a long-lived identity with a password or access key. A role is assumed and returns temporary credentials.
  - People sign in through IAM Identity Center. The Java service uses a task role. I do not create an IAM user for the application.

- **How does AWS decide whether a request is allowed?**

  - Access starts denied. A matching allow can grant it, and an explicit deny wins over any allow.
  - I also check the resource policy, the permissions boundary, and the account SCP when a call that should work returns `AccessDenied`.

- **How do an identity policy, a resource policy, and an SCP differ?**

  - An identity policy is attached to the role and says what that role may do. A resource policy is attached to the bucket or the key and says who may use it.
  - An SCP is an account guardrail. It can block an action. It does not grant access by itself.

- **What is the difference between an ECS task role and a task execution role?**

  - The task role is what the Spring Boot code uses to call S3, SQS, or Secrets Manager.
  - The execution role is what ECS uses to pull the image from ECR and write logs. The application should not need those permissions.

- **How does a Spring Boot service on ECS read one S3 prefix securely?**

  - The task role allows only the needed S3 actions on that bucket and prefix. The SDK uses the default credential chain and picks up the temporary role credentials.
  - If the bucket uses SSE-KMS, the key policy must also allow that role. An access key in `application.yml` is the wrong design.

- **How do you troubleshoot `AccessDenied` from a Java service?**

  - Confirm which role the task is using, then the action, the resource ARN, and any condition such as encryption or source VPC.
  - Check the identity policy, the bucket or key policy, and CloudTrail for the denied call. I do not widen the role to `*` just to make the error go away.

### VPC and networking

- **What is a VPC, and what is a subnet?**

  - A VPC is the private network for the account in one Region. A subnet is a slice of that address range in one Availability Zone.
  - The load balancer, the ECS tasks, and Aurora each sit in subnets. I size the CIDR so later services still have addresses.

- **What makes a subnet public or private?**

  - A public subnet has a route to an internet gateway. A private subnet does not.
  - The Spring Boot tasks and the database stay in private subnets. Only the load balancer is public.

- **What do an internet gateway and a NAT gateway do?**

  - The internet gateway lets a public resource send and receive internet traffic.
  - A NAT gateway lets a private task open an outbound connection, such as calling a vendor API, without giving that task a public address. Inbound traffic still cannot start a connection to the task.

- **How is a security group different from a network ACL?**

  - A security group is stateful and attaches to the task or the database. Return traffic is allowed automatically. I use it as the main control.
  - A network ACL is stateless and attaches to the subnet. It can explicitly deny. I leave it simple and put the real rules in security groups.

- **What is the difference between a gateway endpoint and an interface endpoint?**

  - A gateway endpoint sends S3 or DynamoDB traffic over the AWS network by adding a route. It has no hourly endpoint charge.
  - An interface endpoint is a private network interface for services such as ECR, Secrets Manager, or SQS. A private task uses these so image pulls and secret reads do not depend on the NAT gateway.

- **How do you place a Java service in a three-tier VPC?**

  - Public subnets hold the load balancer. Private subnets hold the ECS tasks. Isolated private subnets hold Aurora, with no route to the internet.
  - The load balancer security group accepts HTTPS. The task security group accepts traffic only from the load balancer. The database security group accepts traffic only from the tasks.

### Services & Architecture

- **Which AWS services did you use for deployment (ECS, Lambda, EC2, S3)?**

  - ECS runs the long-lived Spring Boot services. Lambda handles a short event-driven job. S3 stores files and build artifacts.
  - EC2 is for a machine I have to control. The load balancer and the database sit beside the service, not inside the container.

- **What is AWS ECS used for, and how does it compare to managing EC2 directly? Is maintenance lower with ECS?**

  - ECS runs the container and restarts it. I choose the CPU and memory. I do not patch the OS or build an auto-scaling group by hand.
  - Yes. Day-to-day maintenance is lower than raw EC2. I still own the image, the task role, and the health check.

- **What key factors do you consider when choosing between ECS and EKS for complex use cases?**

  - ECS when there are a few services and I want AWS to run the control plane.
  - EKS when I need Kubernetes features, a portable cluster, or a team that already runs Kubernetes. EKS costs more to operate.

- **What is your experience with AWS Lambda?**

  - I use Lambda for work that is triggered and finishes quickly: a file landing in S3, a schedule, or an EventBridge event.
  - I do not put a request that can run past the timeout, or a long Spring Boot service, on Lambda.

- **Do you know the limits of a Lambda function (timeout, memory, payload size)?**

  - Timeout maxes out at 15 minutes. Memory is 128 MB to 10 GB. A synchronous payload is about 6 MB.
  - A job past those limits belongs on ECS.

- **After uploading a file to S3, how does the application track and retrieve it (metadata, pre-signed URLs)?**

  - I store the bucket and the key in the database, not the file bytes.
  - The browser uploads and downloads through a pre-signed URL that expires in minutes. The bucket stays private.

- **How did you expose a Lambda API, and how did you get data from external sources (like a dashboard) into it?**

  - API Gateway exposes the function as HTTPS. The dashboard calls that API, or it drops a file in S3 and the event is the input.
  - Secrets come from Secrets Manager. They are not placed in the event payload.

- **How did you use AWS Lambda and AWS EventBridge in your project?**

  - EventBridge is the schedule and the event bus. A rule matches an event and invokes Lambda, which does one small job.
  - The services that own the data stay on ECS. Lambda is the edge, not the system of record.

- **How do you configure S3 event notifications to trigger Lambda?**

  - The bucket gets an event notification for `s3:ObjectCreated`, with a prefix and a suffix filter, and the destination is the function.
  - The function's resource policy must allow that bucket to invoke it. Without that, the notification is denied.

- **How do you invoke a microservice from Lambda (and vice versa)?**

  - Lambda calls the service over HTTPS, with IAM auth. The service invokes Lambda with the AWS SDK, or it publishes an event and a rule invokes the function.
  - I pass an id, not a large payload. The data stays in the database or in S3.

- **How do Kafka, AWS Lambda, and microservices interact in your system architecture?**

  - The service publishes the business event to Kafka. A consumer on ECS does the durable work.
  - Lambda is only for an edge such as an S3 arrival or a schedule. It may publish into Kafka or call a service. It is not the consumer of the business topic.

- **How do you combine multiple async Lambda/API responses before returning to the UI?**

  - I do not hold the HTTP request open until every function finishes. The API starts the work and returns a job id.
  - Each Lambda writes its result under that id. The UI polls, or subscribes, until every part is present.

### Load balancing

- **When do you use an ALB, and when do you use an NLB?**

  - An ALB routes HTTP and HTTPS by host or path, which fits a Spring Boot API.
  - An NLB handles TCP or UDP and very high connection rates. I use it when the protocol is not HTTP or the client needs a static address.

- **What are a listener, a listener rule, and a target group?**

  - The listener is the port the load balancer accepts, such as 443. A rule matches the host or path and forwards to a target group.
  - The target group holds the ECS tasks and the health check. A task that fails the health check stops receiving requests.

- **What makes a load balancer health check useful for a Spring Boot service?**

  - It calls a path that proves the app can serve traffic, not only that the port is open. Actuator health is the usual choice, and it should fail when a required dependency is down.
  - The interval and the unhealthy threshold must be long enough for startup, or ECS replaces tasks that are still booting.

### Databases on AWS

- **Does data structure (structured vs semi-structured) influence your choice between NoSQL and relational databases?**

  - Yes. Stable rows with relationships go to PostgreSQL. A document looked up by one key, whose fields differ per record, goes to DynamoDB.
  - I do not pick NoSQL just because the payload is JSON. JSON fits in a relational column when I need transactions.

- **Why choose Aurora PostgreSQL over DynamoDB for read-heavy workloads (and vice versa)?**

  - Aurora when I need SQL, joins, and a read replica for reporting.
  - DynamoDB when the read is a single key at a scale where a single-digit millisecond latency matters more than an ad-hoc query.

- **Describe a specific AWS use case where you chose a NoSQL database, and explain why.**

  - Session data and a high-write event log went to DynamoDB, because the access is by key and the shape changes.
  - Orders and payments stayed in Aurora. They need joins and transactions. DynamoDB was the wrong place for those.

- **How do you add a column (field) in a NoSQL database?**

  - In DynamoDB I start writing the new attribute. Old items simply do not have it, and the code treats it as optional.
  - There is no `ALTER TABLE`. A relational column is a migration. This is not.

- **How do you read/write data in DynamoDB from a microservice?**

  - The AWS SDK v2 `DynamoDbClient`, with the table and region from config and credentials from the task role.
  - `GetItem` and `PutItem` for one key, and `Query` on the partition key. I do not scan the table.

### RDS and Aurora

- **What is the difference between RDS and Aurora?**

  - RDS is managed MySQL, PostgreSQL, and other engines on an instance I size. Aurora is AWS's engine, compatible with MySQL or PostgreSQL, with storage that grows and replicates across AZs.
  - I use Aurora PostgreSQL for the transactional Java service when I want faster failover and read replicas. Plain RDS is enough for a smaller database.

- **What is the difference between Multi-AZ and a read replica?**

  - Multi-AZ keeps a standby in another AZ and fails over when the primary fails. The standby is for availability, not for serving the app's reads.
  - A read replica is a copy the app can query. It is usually asynchronous, so a read right after a write can be stale. I send reports to the replica and payments to the writer.

- **How do RDS snapshots and point-in-time recovery differ?**

  - A snapshot restores the database to the moment the snapshot was taken. Automated backups also keep transaction logs.
  - Point-in-time recovery restores to a chosen second inside the retention window. I use it when a bad migration or a bad delete must be undone.

- **How do you secure Aurora for a Java service?**

  - The cluster stays in private subnets. The security group accepts traffic only from the task security group. Connections use TLS.
  - The password lives in Secrets Manager, encryption at rest is on, and deletion protection stays enabled in production.

- **When do you put RDS Proxy in front of Aurora?**

  - RDS Proxy pools connections and holds them open across a failover, so a burst of Spring instances does not exhaust the database connections.
  - I still size the application pool. The proxy helps Lambda and a large ECS service. It does not fix a slow query.

### DynamoDB and ElastiCache

- **How do a DynamoDB partition key, sort key, Query, and Scan differ?**

  - The partition key decides where the item lives. The sort key orders items that share that partition key.
  - `Query` reads one partition key and is the normal access path. `Scan` reads the table and is the expensive fallback. A new access pattern usually needs an index, not a scan.

- **When do you use ElastiCache, and how is Redis different from Memcached?**

  - ElastiCache is the managed cache in front of Aurora or DynamoDB. Redis, or Valkey, supports richer types, replication, and persistence options. Memcached is a simpler distributed cache.
  - I use Redis when the Java service needs a shared cache, a lock, or a rate-limit counter. A cache is not the system of record.

- **How does cache-aside work, and how do you handle stale data?**

  - The service reads ElastiCache first. On a miss it reads the database, writes the cache with a TTL, and returns the value.
  - A write updates the database and deletes the cache key. I set a TTL even then, so a missed invalidation cannot live forever.

### Messaging and serverless

- **What is the difference between SQS, SNS, and EventBridge?**

  - SQS is a queue. One consumer processes each message, and the message stays until it is deleted. I use it to buffer work for a Java consumer.
  - SNS fans one message out to several subscribers. EventBridge routes events by rules to targets such as Lambda, SQS, or another account. A business event that many services need can go to EventBridge or SNS, with SQS in front of each consumer.

- **What are a Lambda cold start, concurrency, and throttling?**

  - A cold start is the delay while Lambda creates a new execution environment. Reusing a warm environment avoids that init cost.
  - Concurrency is how many invocations run at once. When the account or the function has no concurrency left, Lambda throttles the extra calls. A Spring service that must stay warm does not belong on Lambda.

### Deployment

- **Which cloud technologies are you comfortable with?**

  - AWS first: ECS, Lambda, S3, Aurora, and IAM.
  - I have also run the same services on Kubernetes, so the application is not tied to one vendor except at the edges.

- **Have you deployed applications to the cloud? Was your application hosted on AWS or on-premises?**

  - Both. New services run on AWS. A few legacy systems stayed on-premises.
  - The cloud service calls them through a private network path, not over the public internet.

- **What AWS services have you used, and how did you integrate them with Java?**

  - ECS, ECR, S3, Lambda, EventBridge, Secrets Manager, and Aurora, through the AWS SDK v2.
  - The application asks for a task role. It does not read an access key from a properties file.

- **How did you connect Java Spring Boot applications with AWS S3 and other cloud services?**

  - An `S3Client` bean uses the default credentials chain, which on ECS is the task role. Bucket and region come from configuration.
  - The same pattern covers Secrets Manager and EventBridge.

- **How did you manage AWS credentials and secure access from Java applications?**

  - No access keys in the repo or in the image. Locally I use a short-lived SSO profile.
  - On ECS the task role is the only credential, scoped to the buckets and tables that service needs.

- **How do you deploy your application binaries to AWS? What is S3's role in the deployment process?**

  - The build pushes the image to ECR. ECS pulls that image. The running service does not download a jar from S3 on startup.
  - S3 holds files, static assets, and sometimes the pipeline artifacts.

- **How do you upload and deploy binaries to S3 in production without using the CLI?**

  - The pipeline does it, with an IAM role on the build agent.
  - A person does not get standing write access to the production bucket.

- **Do you need certificates for build/deploy authorization? How are SSL/TLS certs handled (ACM)?**

  - The build authenticates with IAM, not with a client certificate.
  - The public certificate is in ACM and attached to the load balancer. I do not put a certificate file inside the image.

- **Can you explain your experience with AWS deployment pipelines and CI/CD?**

  - A merge builds the jar, runs tests, builds the image, pushes it to ECR, and updates the ECS service.
  - Dev is automatic. Production waits for approval and can roll back to the previous task definition.

- **How do you deploy applications to multiple environments (dev, test, production) in AWS?**

  - The same pipeline, a different account or cluster, and parameters per environment for the image tag, CPU, and secrets.
  - Dev deploys on every merge. Production waits for a manual approval.

- **How do you manage state and structure across multiple environments in an AWS-based application?**

  - Terraform holds the structure, with a separate state file per environment.
  - Config that changes per environment is in the task definition or in Parameter Store. It is not baked into the image.

- **What authorization/secrets management is needed for CI/CD deployment (IAM, Secrets Manager)?**

  - The pipeline assumes a role that can push to ECR and update the ECS service, and nothing else.
  - Database passwords and API keys live in Secrets Manager. The task role reads them at startup.

- **Describe step-by-step deployment of a brand-new app into a new AWS account.**

  - Lock down the account, create the VPC and the task role, put the image in ECR, and define the ECS service behind a load balancer.
  - Create the database and the secrets, point the pipeline at that account, then attach DNS and the certificate before any traffic.

### Monitoring and resilience

- **What is the difference between CloudWatch, CloudTrail, and AWS Config?**

  - CloudWatch holds metrics, logs, and alarms for the running service. CloudTrail records who called which AWS API.
  - AWS Config records how a resource's configuration changed. I use CloudWatch to see the outage, CloudTrail to see who changed IAM, and Config to see that a security group was opened.

- **How do you set a useful CloudWatch alarm for a Java service?**

  - I alarm on a symptom the user feels: 5xx rate, latency, or queue age, not only on CPU.
  - The alarm names the owner and the first check. An alarm that pages on every brief spike gets ignored.

- **How do you trace one request across AWS services?**

  - The service writes a trace id on the log line and passes it on the outbound call. X-Ray or OpenTelemetry records the spans for the load balancer, the app, and the database call.
  - I search the logs by that id. Separate timestamps in three log groups are not a trace.

- **What is the difference between high availability and disaster recovery?**

  - High availability keeps the service running through an expected failure, such as one AZ going down. The tasks and Aurora run in more than one AZ.
  - Disaster recovery restores the service after a larger loss, such as a Region. That needs backups, a recovery time target, and a tested restore.

- **How do you keep one slow dependency from taking down the Java service?**

  - Every outbound call has a timeout. A safe retry uses a limit and jitter. A dependency that keeps failing trips a circuit breaker or returns a fallback.
  - The thread pool for that dependency is bounded, so a hung vendor call cannot use every request thread.

### Production checks

- **Users get 502 or 503 through the ALB. What do you check first?**

  - I compare load balancer 5xx with target 5xx. A load balancer 5xx usually means no healthy target or a connection failure. A target 5xx means the Spring app returned the error.
  - Then I check target health, the deployment, and the app logs for that time. I do not restart everything before I know which side failed.

- **A private ECS task cannot read S3. How do you tell a network problem from a permissions problem?**

  - A timeout or a DNS failure points at the route, the VPC endpoint, or the security group. `AccessDenied` points at the task role, the bucket policy, or the KMS key.
  - I test from the same task role and the same subnet. A successful call from my laptop does not prove the task can reach S3.

- **RDS connections suddenly time out. Is the instance size the problem?**

  - Not always. I check whether the endpoint still resolves, whether a failover just happened, and whether the path from the task to the database is open.
  - Then I check the pool size and the database connection limit. A connection leak in the Java service looks like a database outage.

- **An SQS backlog keeps growing. How do you find the bottleneck?**

  - I compare the arrival rate with the completion rate, and I look at the age of the oldest message. If consumers are busy and healthy, I scale the consumers within the downstream limit.
  - If failures and retries are rising, I fix the dependency or move the poison message to the dead-letter queue. Adding consumers does not help a message that always fails.

## System flow

```mermaid
flowchart LR
  subgraph network [Network]
    region[Region] --> az[Availability zones]
    az --> vpc[VPC]
    vpc --> public[Public subnet]
    vpc --> private[Private subnet]
    public --> igw[Internet gateway]
    private --> nat[NAT gateway]
    private --> endpoint[VPC endpoint]
    sg[Security group] --> private
    nacl[Network ACL] --> vpc
  end
  subgraph request [Request]
    user[User] --> dns[DNS]
    dns --> waf[WAF]
    waf --> alb[ALB]
    alb --> acm[ACM]
    alb --> listener[Listener and target group]
    listener --> health[Health check]
    health --> ecs[ECS task]
    private --> ecs
  end
  subgraph identity [Identity]
    sso[Identity Center] --> role[Task role]
    execRole[Execution role] --> ecs
    ecs --> role
    role --> policy[IAM policy and SCP]
  end
  subgraph data [Data]
    role --> aurora[(Aurora)]
    aurora --> replica[Read replica]
    aurora --> proxy[RDS Proxy]
    role --> dynamo[(DynamoDB)]
    role --> cache[ElastiCache]
    role --> s3[S3]
    s3 --> presign[Pre-signed URL]
    role --> sqs[SQS]
    role --> sns[SNS]
    role --> events[EventBridge]
    events --> lambda[Lambda]
    lambda --> apigw[API Gateway]
  end
  subgraph response [Response]
    aurora --> ecs
    dynamo --> ecs
    cache --> ecs
    s3 --> ecs
    ecs --> alb
    alb --> user
  end
  subgraph operate [Operate]
    pipeline[CI/CD] --> ecr[ECR]
    ecr --> ecs
    secrets[Secrets Manager] --> ecs
    terraform[Terraform state] --> vpc
    ecs --> watch[CloudWatch]
    ecs --> trail[CloudTrail]
    ecs --> config[AWS Config]
  end
```
