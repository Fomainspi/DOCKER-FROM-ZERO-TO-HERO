# Day 8 — Capstone: Build, Secure, Automate and Deploy a Complete Application

**FOMA | Docker From Zero to Hero** · Instructor: William Foma

![Three-tier application architecture](https://docs.docker.com/compose/images/compose-application-model.png)

## Learning objectives
Demonstrate end-to-end Docker skills by building, securing, publishing and deploying an application and explaining design decisions and operational risks.

## 1. Capstone brief
Build a small but complete task manager, inventory tracker or student registration application containing a frontend, backend API and database. The objective is container engineering rather than application feature complexity.

## 2. Target architecture
```mermaid
flowchart TB
  User[Browser / User] -->|HTTP or HTTPS| Proxy[Nginx Reverse Proxy]
  Proxy --> Frontend[Frontend Container]
  Frontend --> API[Backend API Container]
  API -->|Private SQL connection| DB[(Database Container)]
  DB --> Volume[(Persistent Volume)]
  CI[CI Pipeline] -->|Build, test, scan| Registry[(Image Registry)]
  Registry -->|Immutable digest| Deploy[Deployment Environment]
```

Only the reverse proxy should be published in the lab design. Keep API and database on private networks as appropriate. Do not expose the database to the internet.

## 3. Required deliverables
1. Source repository with README and architecture diagram.
2. Dockerfile for each custom application service.
3. .dockerignore files.
4. Compose configuration with named volumes, explicit networks and health checks.
5. Non-root execution for custom app containers.
6. Externalized configuration and no committed secrets.
7. Automated test/build workflow.
8. Image scan evidence and remediation notes.
9. Registry image tagged with source commit; record its digest.
10. Deployment and rollback runbook.
11. Sanitized screenshots or command output.

## 4. Suggested sequence
```bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
docker compose logs --tail=100
docker stats
curl -i http://localhost:8080/health
# Create a record in the application, restart the DB service,
# then verify the record remains.
docker compose restart db
# Remove containers and networks; preserve volumes unless approved.
docker compose down
```

Replace service names and routes with project values. The /health endpoint must be implemented; do not assume it exists.

## 5. Acceptance criteria

| Area | Evidence |
|---|---|
| Images | Build succeeds; tags and digest recorded |
| Runtime | Services start and stay healthy |
| Networking | Service communication works; DB is not public |
| Storage | Data survives container recreation |
| Security | Non-root app; no committed secrets; scan reviewed |
| CI/CD | Workflow tests and builds reproducibly |
| Operations | Logs/diagnostics and rollback documented |
| Communication | Learner explains architecture and trade-offs |

## 6. Troubleshooting practical
Instructor introduces controlled failures: wrong image tag, missing variable, occupied port, bind-mount permission issue, incorrect network, unavailable database, failed health check and invalid Dockerfile instruction. Learners diagnose using logs, inspect, events, network and storage commands rather than guessing.

## 7. Final assessment rubric

| Category | Weight |
|---|---:|
| Docker concepts and command fluency | 10% |
| Dockerfiles and image quality | 15% |
| Networking and persistent storage | 15% |
| Compose architecture and reliability | 15% |
| Security and vulnerability management | 15% |
| CI/CD and registry publishing | 15% |
| Troubleshooting and presentation | 15% |

Suggested pass mark: 70%. Learners must also show that no secrets are committed and destructive cleanup is handled safely.

## 8. Oral knowledge check
1. Why is a container not a virtual machine?
2. How do image and container differ?
3. Why should application data live in a volume?
4. Why use a user-defined bridge network?
5. What does port publishing do?
6. How do CMD and ENTRYPOINT differ?
7. Why run an application as non-root?
8. How does CI ensure the deployed image matches the tested image?
9. What evidence proves a backup can be restored?
10. How would you troubleshoot a running but unhealthy container?

## 9. Beyond Docker
Continue into Kubernetes, cloud orchestration, infrastructure as code, observability, platform engineering and software supply-chain security. Modern Kubernetes clusters commonly use containerd rather than Docker Engine as the node runtime.

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
