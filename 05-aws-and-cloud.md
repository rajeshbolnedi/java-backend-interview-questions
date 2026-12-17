# AWS & Cloud

30 questions. Each answer is one or two technical points.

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

- **How did you expose a Lambda API, and how did you get data from external sources (like a dashboard) into it?**

  - API Gateway exposes the function as HTTPS. The dashboard calls that API, or it drops a file in S3 and the event is the input.
  - Secrets come from Secrets Manager. They are not placed in the event payload.

- **Do you know the limits of a Lambda function (timeout, memory, payload size)?**

  - Timeout maxes out at 15 minutes. Memory is 128 MB to 10 GB. A synchronous payload is about 6 MB.
  - A job past those limits belongs on ECS.

- **How did you use AWS Lambda and AWS EventBridge in your project?**

  - EventBridge is the schedule and the event bus. A rule matches an event and invokes Lambda, which does one small job.
  - The services that own the data stay on ECS. Lambda is the edge, not the system of record.

- **How do you invoke a microservice from Lambda (and vice versa)?**

  - Lambda calls the service over HTTPS, with IAM auth. The service invokes Lambda with the AWS SDK, or it publishes an event and a rule invokes the function.
  - I pass an id, not a large payload. The data stays in the database or in S3.

- **How do you configure S3 event notifications to trigger Lambda?**

  - The bucket gets an event notification for `s3:ObjectCreated`, with a prefix and a suffix filter, and the destination is the function.
  - The function's resource policy must allow that bucket to invoke it. Without that, the notification is denied.

- **After uploading a file to S3, how does the application track and retrieve it (metadata, pre-signed URLs)?**

  - I store the bucket and the key in the database, not the file bytes.
  - The browser uploads and downloads through a pre-signed URL that expires in minutes. The bucket stays private.

- **How do Kafka, AWS Lambda, and microservices interact in your system architecture?**

  - The service publishes the business event to Kafka. A consumer on ECS does the durable work.
  - Lambda is only for an edge such as an S3 arrival or a schedule. It may publish into Kafka or call a service. It is not the consumer of the business topic.

- **How do you combine multiple async Lambda/API responses before returning to the UI?**

  - I do not hold the HTTP request open until every function finishes. The API starts the work and returns a job id.
  - Each Lambda writes its result under that id. The UI polls, or subscribes, until every part is present.

### Databases on AWS

- **Describe a specific AWS use case where you chose a NoSQL database, and explain why.**

  - Session data and a high-write event log went to DynamoDB, because the access is by key and the shape changes.
  - Orders and payments stayed in Aurora. They need joins and transactions. DynamoDB was the wrong place for those.

- **Does data structure (structured vs semi-structured) influence your choice between NoSQL and relational databases?**

  - Yes. Stable rows with relationships go to PostgreSQL. A document looked up by one key, whose fields differ per record, goes to DynamoDB.
  - I do not pick NoSQL just because the payload is JSON. JSON fits in a relational column when I need transactions.

- **How do you read/write data in DynamoDB from a microservice?**

  - The AWS SDK v2 `DynamoDbClient`, with the table and region from config and credentials from the task role.
  - `GetItem` and `PutItem` for one key, and `Query` on the partition key. I do not scan the table.

- **Why choose Aurora PostgreSQL over DynamoDB for read-heavy workloads (and vice versa)?**

  - Aurora when I need SQL, joins, and a read replica for reporting.
  - DynamoDB when the read is a single key at a scale where a single-digit millisecond latency matters more than an ad-hoc query.

- **How do you add a column (field) in a NoSQL database?**

  - In DynamoDB I start writing the new attribute. Old items simply do not have it, and the code treats it as optional.
  - There is no `ALTER TABLE`. A relational column is a migration. This is not.

### Deployment

- **Have you deployed applications to the cloud? Was your application hosted on AWS or on-premises?**

  - Both. New services run on AWS. A few legacy systems stayed on-premises.
  - The cloud service calls them through a private network path, not over the public internet.

- **Describe step-by-step deployment of a brand-new app into a new AWS account.**

  - Lock down the account, create the VPC and the task role, put the image in ECR, and define the ECS service behind a load balancer.
  - Create the database and the secrets, point the pipeline at that account, then attach DNS and the certificate before any traffic.

- **How do you deploy your application binaries to AWS? What is S3's role in the deployment process?**

  - The build pushes the image to ECR. ECS pulls that image. The running service does not download a jar from S3 on startup.
  - S3 holds files, static assets, and sometimes the pipeline artifacts.

- **How do you upload and deploy binaries to S3 in production without using the CLI?**

  - The pipeline does it, with an IAM role on the build agent.
  - A person does not get standing write access to the production bucket.

- **How do you deploy applications to multiple environments (dev, test, production) in AWS?**

  - The same pipeline, a different account or cluster, and parameters per environment for the image tag, CPU, and secrets.
  - Dev deploys on every merge. Production waits for a manual approval.

- **How do you manage state and structure across multiple environments in an AWS-based application?**

  - Terraform holds the structure, with a separate state file per environment.
  - Config that changes per environment is in the task definition or in Parameter Store. It is not baked into the image.

- **What authorization/secrets management is needed for CI/CD deployment (IAM, Secrets Manager)?**

  - The pipeline assumes a role that can push to ECR and update the ECS service, and nothing else.
  - Database passwords and API keys live in Secrets Manager. The task role reads them at startup.

- **Do you need certificates for build/deploy authorization? How are SSL/TLS certs handled (ACM)?**

  - The build authenticates with IAM, not with a client certificate.
  - The public certificate is in ACM and attached to the load balancer. I do not put a certificate file inside the image.

- **Can you explain your experience with AWS deployment pipelines and CI/CD?**

  - A merge builds the jar, runs tests, builds the image, pushes it to ECR, and updates the ECS service.
  - Dev is automatic. Production waits for approval and can roll back to the previous task definition.

- **What AWS services have you used, and how did you integrate them with Java?**

  - ECS, ECR, S3, Lambda, EventBridge, Secrets Manager, and Aurora, through the AWS SDK v2.
  - The application asks for a task role. It does not read an access key from a properties file.

- **How did you connect Java Spring Boot applications with AWS S3 and other cloud services?**

  - An `S3Client` bean uses the default credentials chain, which on ECS is the task role. Bucket and region come from configuration.
  - The same pattern covers Secrets Manager and EventBridge.

- **How did you manage AWS credentials and secure access from Java applications?**

  - No access keys in the repo or in the image. Locally I use a short-lived SSO profile.
  - On ECS the task role is the only credential, scoped to the buckets and tables that service needs.

- **Which cloud technologies are you comfortable with?**

  - AWS first: ECS, Lambda, S3, Aurora, and IAM.
  - I have also run the same services on Kubernetes, so the application is not tied to one vendor except at the edges.
