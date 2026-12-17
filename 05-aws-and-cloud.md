# AWS & Cloud

30 questions.

### Services & Architecture

- Which AWS services did you use for deployment (ECS, Lambda, EC2, S3)?
- What is AWS ECS used for, and how does it compare to managing EC2 directly? Is maintenance lower with ECS?
- What key factors do you consider when choosing between ECS and EKS for complex use cases?
- What is your experience with AWS Lambda?
- How did you expose a Lambda API, and how did you get data from external sources (like a dashboard) into it?
- Do you know the limits of a Lambda function (timeout, memory, payload size)?
- How did you use AWS Lambda and AWS EventBridge in your project?
- How do you invoke a microservice from Lambda (and vice versa)?
- How do you configure S3 event notifications to trigger Lambda?
- After uploading a file to S3, how does the application track and retrieve it (metadata, pre-signed URLs)?
- How do Kafka, AWS Lambda, and microservices interact in your system architecture?
- How do you combine multiple async Lambda/API responses before returning to the UI?

### Databases on AWS

- Describe a specific AWS use case where you chose a NoSQL database, and explain why.
- Does data structure (structured vs semi-structured) influence your choice between NoSQL and relational databases?
- How do you read/write data in DynamoDB from a microservice?
- Why choose Aurora PostgreSQL over DynamoDB for read-heavy workloads (and vice versa)?
- How do you add a column (field) in a NoSQL database?

### Deployment

- Have you deployed applications to the cloud? Was your application hosted on AWS or on-premises?
- Describe step-by-step deployment of a brand-new app into a new AWS account.
- How do you deploy your application binaries to AWS? What is S3's role in the deployment process?
- How do you upload and deploy binaries to S3 in production without using the CLI?
- How do you deploy applications to multiple environments (dev, test, production) in AWS?
- How do you manage state and structure across multiple environments in an AWS-based application?
- What authorization/secrets management is needed for CI/CD deployment (IAM, Secrets Manager)?
- Do you need certificates for build/deploy authorization? How are SSL/TLS certs handled (ACM)?
- Can you explain your experience with AWS deployment pipelines and CI/CD?
- What AWS services have you used, and how did you integrate them with Java?
- How did you connect Java Spring Boot applications with AWS S3 and other cloud services?
- How did you manage AWS credentials and secure access from Java applications?
- Which cloud technologies are you comfortable with?
