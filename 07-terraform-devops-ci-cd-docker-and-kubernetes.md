# Terraform, DevOps, CI/CD, Docker & Kubernetes

35 questions. Each answer is one or two technical points.

### Terraform

- **What was your experience and involvement with Terraform in your recent project?**

  - Terraform creates the VPC, the cluster, the database, and the IAM roles. The application pipeline deploys the image on top of that.
  - I write the module, review the plan, and apply through the pipeline. I do not click resources together in the console.

- **What are the high-level steps to write Terraform for AWS resource provisioning?**

  - Declare the provider and the backend for state. Write the resources, or call a module, with variables for the environment.
  - `terraform plan` shows the diff. `apply` creates it. State is remote, locked, and not on a laptop.

- **How do you use Terraform workspaces to manage multiple environments?**

  - A workspace is a separate state name, such as `dev` and `prod`, for the same configuration.
  - I still prefer a separate state file and a separate account per environment. A workspace shares one backend and makes a wrong apply too easy.

### CI/CD & Build

- **What CI/CD tools have you used in your projects (Jenkins, CodePipeline)?**

  - Jenkins and GitHub Actions for the build and the tests. The deploy step updates ECS or the Kubernetes deployment.
  - CodePipeline is the same shape when the source and the image already live in AWS.

- **What do you need in your project to run a Jenkins CI/CD pipeline successfully?**

  - A Jenkinsfile, a build agent with Java and Docker, and credentials in the Jenkins store rather than in the file.
  - The job checks out, tests, builds the image, pushes it, and deploys. The agent role can do those things and nothing more.

- **What do Maven goals like `clean`, `compile`, `package`, `install`, and `test` do?**

  - `clean` deletes `target`. `compile` compiles main sources. `test` compiles and runs the tests.
  - `package` builds the jar. `install` puts that jar in the local `.m2` repository. The Boot plugin then repackages an executable jar.

- **What is your approach when a build fails due to JUnit test failures or low SonarQube code coverage?**

  - A failed test stops the pipeline. I fix the test or the code. I do not skip the test to go green.
  - Coverage below the gate means a missing test on the code I just changed, not a lowered threshold.

- **Describe a recent use case or issue you faced with SonarQube in CI/CD.**

  - A new method dropped coverage under the gate, and a security hotspot flagged string-built SQL.
  - I added the test and switched the query to a parameter. I marked a false positive only with a comment that says why.

- **How do you ensure good code quality (SonarQube, unit tests, SOLID principles)?**

  - Unit tests on the service, a coverage gate, and Sonar on bugs and vulnerabilities. The pull request does not merge through a red gate.
  - SOLID shows up as small classes with one reason to change. The tool does not prove that. Review does.

- **How do you deploy applications through various environments (dev → QA → prod)?**

  - The same artifact is promoted. Dev deploys on merge. QA deploys that image for test. Prod deploys the same digest after approval.
  - I do not rebuild for production. A rebuild is a different binary.

- **How do you manage separate Git repos/branches per environment in CI/CD?**

  - I do not keep a long-lived branch per environment. `main` is the source. The environment is a parameter and a separate account or namespace.
  - A branch per environment drifts. A config repo or the deploy parameters hold the differences.

- **How do you organize YAML/application config across dev, test, and prod?**

  - Shared settings in the image. Environment values in the platform: a ConfigMap, a task definition, or Spring profiles supplied at startup.
  - Secrets are in a secret store, referenced by name. They are not in the YAML in Git.

- **What is blue-green deployment? How do you ensure zero-downtime deployments?**

  - Blue is the live environment. Green is the new one. Traffic moves to green after its health check passes, and blue stays up for rollback.
  - The database change is backward compatible, so both versions run during the switch. Readiness fails until the new instance can serve.

- **A deployment failed in production — what steps do you take? How do you roll back a bad release?**

  - Stop the rollout. Read the new pod's logs and the probe failures. If the release is bad, point the service back at the previous image or task definition.
  - A database migration that already ran needs a planned backward-compatible change, or a forward fix. I do not drop the column the old version still reads.

- **What checks do you do before pushing to production?**

  - Tests and the quality gate are green. The image is the one that passed QA. Migrations are compatible with the running version.
  - Alerts exist for the new path, and someone can roll back. A feature flag covers a change I may need to turn off.

- **The pipeline is failing — how do you debug it?**

  - Read the first failed stage, not the last red line. Reproduce the command locally if it is a test or a build.
  - If it is an environment failure, check credentials, the agent, and the downstream service. I do not rerun a flaky stage without knowing why.

- **You migrated repositories to GitLab — what did that involve?**

  - Import the Git history, recreate the CI file as GitLab CI, and move secrets into GitLab CI variables.
  - Update the remote, protect `main`, and run one pipeline end to end before switching the team.

- **How did you use Docker and Kubernetes in your day-to-day development activities?**

  - The app runs in a container locally the same way it runs in the cluster. Compose starts the database and Kafka.
  - Kubernetes is where that image is deployed. I read logs with `kubectl`, and I do not debug by shelling into a production pod as the first step.

- **What is canary deployment, and how does it differ from blue-green?**

  - A canary sends a small share of traffic to the new version and watches errors before shifting the rest.
  - Blue-green switches the whole audience at once and keeps the old environment for a fast rollback. Canary limits the blast radius.

- **How does a Jenkins pipeline fail a build when the SonarQube quality gate fails?**

  - The pipeline runs the scanner and then waits for the quality-gate webhook or polls the gate status.
  - A failed gate returns a non-zero status, so the stage fails and the deploy does not run. `waitForQualityGate` is the usual step.

### SonarQube

- **What does SonarQube report (bugs, vulnerabilities, code smells, coverage, technical debt)?**

  - Bugs and vulnerabilities are defects. Code smells are maintainability. Coverage comes from the test report you upload.
  - Technical debt is Sonar's time estimate to fix the open smells. The gate usually fails on new bugs, new vulnerabilities, and coverage on new code.

- **What is a quality gate, and how do you publish JaCoCo coverage into SonarQube?**

  - A quality gate is the pass rule, such as no new blocker and at least 80 percent coverage on new code.
  - JaCoCo writes `jacoco.xml` during `verify`. The scanner is given `sonar.coverage.jacoco.xmlReportPaths`. Sonar does not run the tests itself.

- **What is a false positive in SonarQube, and how do teams use technical-debt time to prioritize fixes?**

  - A false positive is a finding that is not a real defect in this code. I resolve it as false positive with a reason, or I suppress it with a narrow `// NOSONAR` and a comment.
  - Debt time ranks the real smells. A security hotspot is fixed before a style smell with a large estimate.

### Kubernetes & Configuration

- **What is the difference between a Docker image and a container, and what are the key instructions in a Dockerfile?**

  - An image is the built filesystem and the start command. A container is a running instance of that image.
  - `FROM`, `COPY`, `RUN`, `EXPOSE`, `USER`, and `ENTRYPOINT` are the ones that matter. I run as a non-root user and I do not copy a secret into the image.

- **What is the difference between a Pod, a Deployment, and a Service in Kubernetes?**

  - A Pod is one or more containers that share a network and a lifecycle. It is ephemeral.
  - A Deployment keeps a desired number of pod replicas and rolls them out. A Service gives those pods a stable DNS name and load-balances to the ready ones.

- **How does Kubernetes scale and replace a failed pod?**

  - The Deployment's replica count is the desired number. A dead pod is replaced because the current count dropped.
  - The HPA changes that count from a metric. The Service stops sending traffic to a pod that fails readiness.

- **What is the difference between liveness and readiness probes in Kubernetes?**

  - Readiness says the pod can take traffic. A failure removes it from the Service and leaves it running.
  - Liveness says the process is stuck. A failure kills the container so it restarts. I do not point liveness at a dependency the process cannot fix by restarting.

- **Will Kubernetes restart a pod if the readiness probe fails?**

  - No. Readiness only stops traffic.
  - The container restarts when the liveness probe fails, or when the process exits.

- **How do you run initialization scripts and mount certificates/files automatically at startup in AWS or Kubernetes?**

  - An init container runs the script to completion before the app container starts.
  - Certificates and config files come from a mounted Secret or ConfigMap. On ECS they come from Secrets Manager into the task. The image does not contain them.

- **Where do you keep files that need to be mounted automatically when the application starts?**

  - In a ConfigMap for plain config, or a Secret for a certificate. The pod mounts it as a file.
  - A large or rarely changing file can live in S3 and be fetched at startup. A secret does not live in the Git repo.

- **Where do you store sensitive files and configuration, and how do you manage environment separation?**

  - Secrets Manager or a Kubernetes Secret sourced from it. Each environment has its own secret and its own account or namespace.
  - The application reads the secret at startup. Dev cannot read the prod secret because the role does not allow it.

### Security & Monitoring

- **What is the difference between one-way SSL and two-way (mutual) SSL?**

  - One-way TLS means the client checks the server's certificate. That is normal HTTPS.
  - Mutual TLS means the server also checks a client certificate. I use it between services that must prove their identity without a bearer token.

- **How do you check and track logs for issue verification and troubleshooting?**

  - Start with the trace id from the failing request and pull every log line with that id.
  - Then the health of the dependency and the metric for errors and latency. I do not grep a single pod and assume the others are fine.

- **What monitoring tools have you used (Splunk, CloudWatch, Autosys, Control-M)?**

  - CloudWatch for AWS metrics, logs, and alarms. Splunk when the company aggregates logs there.
  - Autosys or Control-M schedules batch jobs. They are not the application metrics. The app still exposes health and Micrometer metrics.

- **Can you write Splunk queries?**

  - Yes. An index, a sourcetype, and a filter on the trace id or the error string, then `stats count by status`.
  - `index=app sourcetype=spring traceId=abc | stats count by logger` is the shape. I look at the time window of the incident, not the whole day.

## System flow

```mermaid
flowchart LR
  subgraph infra [Infrastructure]
    tf[Terraform] --> plan[Plan]
    plan --> state[Remote state]
    state --> apply[Apply]
    apply --> cloud[Network, cluster, IAM]
  end
  subgraph build [Build]
    git[Git push] --> ci[CI pipeline]
    ci --> maven[Maven build]
    maven --> junit[JUnit]
    junit --> sonar[SonarQube gate]
    sonar --> image[Docker image]
    image --> registry[Registry]
  end
  subgraph run [Run]
    registry --> deploy[Deployment]
    cloud --> deploy
    deploy --> pod[Pod]
    secret[ConfigMap and Secret] --> pod
    pod --> live[Liveness probe]
    pod --> ready[Readiness probe]
    ready --> svc[Service]
    svc --> ingress[Ingress and TLS]
  end
  subgraph release [Release]
    ingress --> blue[Blue-green]
    ingress --> canary[Canary]
    blue --> rollback[Rollback]
    canary --> rollback
    pod --> logs[Logs]
    logs --> monitor[Splunk or CloudWatch]
    monitor --> ci
  end
```
