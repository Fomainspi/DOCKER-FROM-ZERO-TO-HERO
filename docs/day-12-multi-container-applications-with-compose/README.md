# Day 12: Multi-Container Applications with Compose

**Course:** Docker From Zero to Hero – Complete Practical Course  
**Instructor:** William Foma | Foundation of Mastering Automation (FOMA)  
**Website:** https://www.foma.life | **#foma.life**

## Learning objectives
By the end of this lesson, you should be able to:
- Explain the core ideas and terminology covered today.
- Operate the relevant Docker commands safely and interpret their output.
- Complete the practical lab and troubleshoot common failures.
- Apply the topic to a maintainable, secure delivery workflow.

## 1. Concepts and theory
- **application tiers:** application tiers.
- **internal networks:** internal networks.
- **service DNS:** service DNS.
- **dependency ordering versus readiness:** dependency ordering versus readiness.
- **healthchecks:** healthchecks.
- **named volumes:** named volumes.
- **database initialization:** database initialization.

Docker packages applications and their runtime dependencies into portable images. A container is an isolated process created from an image; it is not a complete virtual machine. Keep the distinction clear between an image (the packaged artifact), a container (a running or stopped instance), and the host (the machine providing the kernel and resources).

### Mental model
- **Build/package:** create a versioned image from source and dependencies.
- **Distribute:** store and retrieve the image from a registry.
- **Run/operate:** configure the container's network, storage, resources, identity and lifecycle.
- **Observe/improve:** inspect logs and metrics, scan artifacts, test recovery and update safely.

## 2. Command-line reference
Run commands in a disposable lab environment. Replace placeholders such as `CONTAINER`, `YOUR_DOCKERHUB_USER` and paths with your own values.

```bash
Create a Compose stack with `web` (Nginx) and `db` (PostgreSQL) using a named data volume and a private network. Configure database credentials through an ignored `.env` file. Add a PostgreSQL healthcheck and verify with `docker compose ps`.
```

**Command discipline:** read help with `docker COMMAND --help`; verify the target before destructive operations; do not paste secrets into terminal history; and never remove volumes or prune resources until you understand what data will be lost.

## 3. Hands-on lab
Build a two-service application environment. Demonstrate that the web service can reach the database by service name and that database data survives `docker compose down` when volumes are retained.

### Lab procedure
1. Record your operating system, Docker client/server version and current working directory.
2. Create a dedicated folder for this lab and keep all files inside it.
3. Run each command one at a time. Read the output before proceeding.
4. Verify the expected behavior using a second command or an application-level test.
5. Capture the relevant logs, inspect output or HTTP response as evidence.
6. Clean up only the resources created for this lab. Preserve any data needed for the next lesson.

## 4. Real-world application
A DevOps engineer uses this capability to make application delivery repeatable across developer laptops, CI agents, test environments and production hosts. The exact implementation must fit the organization's platform, threat model, data sensitivity and operational requirements. Document assumptions instead of relying on undocumented manual steps.

## 5. Troubleshooting and safety
`depends_on` alone does not mean a database is ready to accept connections. Use healthchecks and application retry logic. Do not publish a database port unless host access is needed.

Use this diagnostic sequence:
1. Confirm the host and Docker daemon are healthy.
2. Identify the exact image, container, network or volume involved.
3. Inspect state and configuration before changing anything.
4. Read application and daemon logs; check ports, DNS, permissions and disk space where relevant.
5. Make one controlled change, retest, and document the result.

## 6. Knowledge check
Answer all ten questions without looking at the answer guide first.

1. Explain the key concept in this lesson in your own words.
2. Which Docker component or command is responsible for the task demonstrated?
3. What is one important difference between a development and production setup?
4. What evidence would you collect to verify that the configuration works?
5. What is a likely failure mode and how would you diagnose it?
6. Which data or credential could be exposed if this is configured carelessly?
7. How would you make this workflow reproducible for another engineer?
8. What would you monitor after deploying this configuration?
9. Which command or configuration change would you use to safely roll back?
10. Describe one real-world scenario where this lesson is useful.

### Instructor answer guide / marking rubric
1. A complete explanation should define the concept, its purpose and how it relates to Docker's runtime model.
2. Name the exact component or command and explain its role rather than only listing it.
3. Production requires repeatability, controlled configuration, security and operational visibility.
4. Use command output, application response, inspect metadata, logs or automated test results as appropriate.
5. Start with logs and inspect data, isolate the failing layer, then change one variable at a time.
6. Credentials, personal data, host files, network services and registry access are common examples.
7. Version the configuration, pin relevant versions and document prerequisites and expected results.
8. Monitor availability, errors, resource use, restarts and relevant application-level signals.
9. Use a known-good image/configuration and a documented rollback procedure; verify the rollback.
10. Answers vary; use a realistic service delivery or operations example and explain the benefit.

Award one point per question when the learner gives a technically correct explanation and a relevant example or verification method. Accept equivalent answers that are justified.

## 7. Homework and submission
Submit compose.yaml, sanitized .env.example, architecture diagram and evidence of persistent database data.

Submit:
- Commands executed and sanitized terminal output.
- Configuration files or Dockerfiles created during the lab.
- A short explanation of what worked, what failed and how you resolved it.
- A security note identifying any exposed ports, privileges, credentials or persistent data.

## 8. Completion checklist
- [ ] I can explain the key concepts without memorizing definitions.
- [ ] I completed the lab in my own environment.
- [ ] I verified the result with evidence.
- [ ] I can diagnose at least one common failure.
- [ ] I cleaned up lab resources safely and documented remaining data.

---

**Foundation of Mastering Automation (FOMA)**  
*Learn. Build. Automate. Secure. Deliver.*  
https://www.foma.life | #foma.life
