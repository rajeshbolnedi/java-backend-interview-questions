# Scenario-Based / Behavioral / HR

64 questions.

### Introduction & Background

- Briefly introduce yourself and summarize your experience and technical skills.
- What was your specific role in your most recent project? What were your day-to-day responsibilities?
- Can you describe the monolithic system you modernized and its characteristics? Was it originally written in Java?
- What role do you typically play (leadership, design, coding, testing, troubleshooting)?
- What percentage of your day is hands-on coding? What percentage backend vs frontend?
- How many years of experience do you have?
- Which Java versions, frameworks, and cloud platforms have you used across your career?
- On a scale from 1 to 10, how would you rate your Java skills? Which areas of Java are you most excited about?
- What is your typical tool stack for development?
- Are you using any AI coding assistants like GitHub Copilot in your development work?
- Who is your current employer? Are you fine working in specific locations (e.g., New Jersey, New York, Pittsburgh)?
- What framework do you use in your current project? Give a detailed background.
- Are you using Spring Boot in your current application?
- Other than Java backend development, what additional responsibilities did you handle (e.g., Python for automation, monitoring, operational support)?
- Can you tell me about the team structure and working style at your current company?
- Is there a learning curve with your in-house frameworks, and what qualities do you look for in new team members?
- How important is software quality and defect prevention in your team?

### Problem Solving & Ownership

- Describe a difficult technical issue you faced and how you solved it.
- Describe a time you struggled for hours before finding a solution.
- Describe the most interesting/complex project you worked on and why.
- Give an example of taking ownership beyond your assigned responsibilities.
- Describe working on a task with unclear or vague requirements — how did you approach it and what was the outcome?
- Tell me about a time you failed or learned something from an issue.
- A project went off track — what happened and how did you fix it?
- Recall a time your manager was unavailable when a problem arose. How did you handle it? Who did you consult?

### Communication & Collaboration

- Describe a time you explained technical details (or a technical limitation) to non-technical stakeholders.
- Tell me about a time you disagreed with your manager or had to convince someone to change a technical decision.
- Describe an experience working with a challenging client and how you handled it. What was the key to dealing with them effectively?
- Do you prefer to work alone or as part of a team?
- What is your code-review approach, and which coding standards do you enforce?

### Prioritization & Pressure

- How do you handle urgent requests when you already have prioritized issues?
- How do you prioritize and manage multiple issues under a heavy workload?
- What do you do if your manager asks you to immediately switch to a new urgent issue?
- Describe working under pressure, unrealistic deadlines, or competing priorities.
- How do you handle work-life balance during critical releases?

### Troubleshooting Process

- How comfortable are you with troubleshooting? What is your usual approach to debugging production issues?
- What steps do you take when a client creates a vague ticket saying only "we have a problem"?
- When you're stuck on an issue, how long do you try to resolve it yourself before reaching out for help?
- What websites or resources do you use when you get stuck?
- Walk me through your process for troubleshooting a slow-running integration.

### Production Debugging Scenarios

- The application is slow in production — where do you start?
- Users report a duplicate data issue — how do you investigate?
- One microservice is failing intermittently — what will you check?
- The logs show nothing — how do you debug?
- How do you trace a request across microservices?
- Describe a problem that wasn't caught in development but surfaced in production with client impact (e.g., Kafka consumer lag under real traffic) — how did you tackle it?
- What was the most challenging technical problem you have worked on?
- A thread pool's queue keeps growing and memory climbs. What is misconfigured, and how do you fix it?
- Two service instances increment the same Redis counter and the final count is too low. What is the race, and how do you make the increment atomic?
- The application throws `ConcurrentModificationException` in production but never in tests. What is different, and how do you fix the shared collection?
- A scheduled job takes longer on every run until the application hangs. What thread-level check do you do first?
- You suspect a memory leak is actually threads that never exit. How do you confirm a thread leak, and what usually causes it?
- `ExecutorService.shutdown()` returns in tests but the process hangs in production. What is missing from the shutdown path?
- A `synchronized` block that used to be cheap is now the bottleneck after traffic grew 10x. How do you tell lock contention from a slow query or a GC pause?
- Explain a production multithreading issue you solved: the symptom, how you diagnosed it, and the fix.

### HR / Closing

- Why are you interested in this specific role? What are you looking for in your next role?
- Why did you leave your last project/employer?
- Where do you see yourself in 3–5 years?
- What is your top skill / technical superpower that others come to you for?
- What is your style of learning new things?
- Are you actively looking? Any late-stage interviews? What is your availability to join?
- What are your compensation expectations?
- What is the one question we didn't ask that we should have?
- What questions do you have for us?
