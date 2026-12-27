# Day 27: Production Deployment, Reverse Proxy and TLS

**Course:** Docker From Zero to Hero – Complete Practical Course  
**Instructor:** William Foma | Foundation of Mastering Automation (FOMA)  
**Website:** https://www.foma.life | **#foma.life**

## Learning objectives
- Explain today's concepts and their role in containerized delivery.
- Use the commands below and interpret their output.
- Complete the practical lab and troubleshoot common failures.
- Apply security, reliability and operational best practices.

## 1. Concepts and theory
- **Reverse proxy:** Understand its purpose, configuration, operational impact and trade-offs.
- **host routing:** Understand its purpose, configuration, operational impact and trade-offs.
- **TLS termination:** Understand its purpose, configuration, operational impact and trade-offs.
- **certificate lifecycle:** Understand its purpose, configuration, operational impact and trade-offs.
- **health checks:** Understand its purpose, configuration, operational impact and trade-offs.
- **least exposure:** Understand its purpose, configuration, operational impact and trade-offs.
- **firewall:** Understand its purpose, configuration, operational impact and trade-offs.
- **zero-downtime deployment.:** Understand its purpose, configuration, operational impact and trade-offs.

Docker images package application artifacts; containers are isolated processes created from those images. The host supplies the kernel and resources. Production delivery also requires deliberate configuration of networking, storage, identity, resource limits, security and observability.

## 2. Command-line reference
Run commands in a disposable lab. Replace placeholders with your own values.

```bash
docker compose config
docker compose up -d
docker compose ps
curl -I http://localhost
# Validate TLS in a controlled environment with: openssl s_client -connect YOUR_HOST:443
```

Use `docker COMMAND --help` to inspect options. Verify targets before destructive operations. Never commit credentials or private keys.

## 3. Hands-on lab
Deploy a sample application behind Nginx. Validate proxy routing, headers, health endpoint and HTTPS configuration. For a local lab, use a self-signed certificate only for testing.

### Procedure
1. Record OS and Docker client/server versions.
2. Create a dedicated working directory and keep lab files there.
3. Run commands one at a time and inspect their output.
4. Verify behavior independently using HTTP, inspect, logs, DNS or metrics.
5. Save sanitized evidence and configuration files.
6. Clean up only resources created for this exercise; preserve required data.

## 4. Real-world application
DevOps engineers use this capability to make delivery reproducible across developer machines, CI agents, test environments and production hosts. Document assumptions and align implementation with the platform, threat model, data sensitivity and operational requirements.

## 5. Troubleshooting and safety
Do not expose Docker daemon TCP ports publicly. Automate certificate renewal, redirect HTTP to HTTPS and never place private keys in source control or image layers.

Diagnostic sequence: confirm the host and daemon; identify the exact resource; inspect state and configuration; read logs; check ports, DNS, permissions and disk space; change one variable; retest and document.

## 6. Knowledge check
1. Explain the main concept and its purpose.
2. Which Docker component or command performs the task?
3. What differs between development and production?
4. What evidence proves the configuration works?
5. Name a likely failure and how to diagnose it.
6. What data, credential or host resource could be exposed?
7. How would you make the workflow reproducible?
8. What should be monitored after deployment?
9. How would you safely roll back?
10. Give a realistic operational use case.

### Instructor answer guide
1. Define the concept and connect it to the Docker runtime model.
2. Name the exact command/component and explain its role.
3. Production requires repeatability, controlled configuration, security and visibility.
4. Use command output, application response, inspect metadata, logs or tests.
5. Start with evidence, isolate the failing layer and change one variable at a time.
6. Consider credentials, personal data, host files, network services and registry access.
7. Version configuration, pin versions and document prerequisites.
8. Monitor availability, errors, resource use, restarts and application signals.
9. Use a known-good image/configuration and verify the rollback.
10. Use a realistic service delivery or operations example.

Award one point per technically correct answer supported by an explanation or verification example.

## 7. Homework and submission
Submit production deployment diagram, exposed-port inventory and TLS renewal plan.

Submit command output, configuration files, a brief explanation of what worked and failed, and a security note covering exposed ports, privileges, credentials and persistent data.

## 8. Completion checklist
- [ ] I can explain the concepts.
- [ ] I completed the lab myself.
- [ ] I verified the result with evidence.
- [ ] I can diagnose a common failure.
- [ ] I cleaned up safely and documented retained data.

---
**Foundation of Mastering Automation (FOMA)**  
*Learn. Build. Automate. Secure. Deliver.*  
https://www.foma.life | #foma.life
