# Terraform, DevOps, CI/CD, Docker & Kubernetes

35 questions.

### Terraform

- What was your experience and involvement with Terraform in your recent project?
- What are the high-level steps to write Terraform for AWS resource provisioning?
- How do you use Terraform workspaces to manage multiple environments?

### CI/CD & Build

- What CI/CD tools have you used in your projects (Jenkins, CodePipeline)?
- What do you need in your project to run a Jenkins CI/CD pipeline successfully?
- What do Maven goals like `clean`, `compile`, `package`, `install`, and `test` do?
- What is your approach when a build fails due to JUnit test failures or low SonarQube code coverage?
- Describe a recent use case or issue you faced with SonarQube in CI/CD.
- How do you ensure good code quality (SonarQube, unit tests, SOLID principles)?
- How do you deploy applications through various environments (dev → QA → prod)?
- How do you manage separate Git repos/branches per environment in CI/CD?
- How do you organize YAML/application config across dev, test, and prod?
- What is blue-green deployment? How do you ensure zero-downtime deployments?
- A deployment failed in production — what steps do you take? How do you roll back a bad release?
- What checks do you do before pushing to production?
- The pipeline is failing — how do you debug it?
- You migrated repositories to GitLab — what did that involve?
- How did you use Docker and Kubernetes in your day-to-day development activities?
- What is canary deployment, and how does it differ from blue-green?
- How does a Jenkins pipeline fail a build when the SonarQube quality gate fails?

### SonarQube

- What does SonarQube report (bugs, vulnerabilities, code smells, coverage, technical debt)?
- What is a quality gate, and how do you publish JaCoCo coverage into SonarQube?
- What is a false positive in SonarQube, and how do teams use technical-debt time to prioritize fixes?

### Kubernetes & Configuration

- What is the difference between a Docker image and a container, and what are the key instructions in a Dockerfile?
- What is the difference between a Pod, a Deployment, and a Service in Kubernetes?
- How does Kubernetes scale and replace a failed pod?
- What is the difference between liveness and readiness probes in Kubernetes?
- Will Kubernetes restart a pod if the readiness probe fails?
- How do you run initialization scripts and mount certificates/files automatically at startup in AWS or Kubernetes?
- Where do you keep files that need to be mounted automatically when the application starts?
- Where do you store sensitive files and configuration, and how do you manage environment separation?

### Security & Monitoring

- What is the difference between one-way SSL and two-way (mutual) SSL?
- How do you check and track logs for issue verification and troubleshooting?
- What monitoring tools have you used (Splunk, CloudWatch, Autosys, Control-M)?
- Can you write Splunk queries?
