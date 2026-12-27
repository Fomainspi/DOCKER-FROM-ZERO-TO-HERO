# Docker From Zero to Hero — Complete Practical Course

> **From Zero to Hero. From Learning to Production.**

A 30-day, hands-on Docker curriculum by the **Foundation of Mastering Automation (FOMA)**.

- **Instructor:** William Foma
- **Institution:** Foundation of Mastering Automation (FOMA)
- **Website:** https://www.foma.life
- **Level:** Beginner → Intermediate → Advanced → Production
- **Primary lab:** Ubuntu Linux 22.04 or a supported later LTS release
- **Approach:** Learn concepts, run commands, complete labs, troubleshoot and document evidence.

## Course outcomes

By completing the course, learners should be able to install and operate Docker; understand images, containers, networks and storage; build optimized images; run multi-container applications with Compose; apply security and scanning controls; publish images; automate CI/CD; monitor and troubleshoot workloads; and explain how Docker fits with Swarm and Kubernetes.

## Complete 30-day lesson index

Every day has its own lesson page with learning objectives, concepts, command-line exercises, a practical lab, real-world context, troubleshooting, a 10-question knowledge check, instructor answer guidance and homework.

| Day | Lesson |
|---:|---|
| 01 | [Introduction to Docker](docs/day-01-introduction-to-docker/README.md) |
| 02 | [Docker Architecture and Installation](docs/day-02-docker-architecture-and-installation/README.md) |
| 03 | [Images, Layers and Registries](docs/day-03-images-layers-and-registries/README.md) |
| 04 | [Container Lifecycle and Management](docs/day-04-container-lifecycle-and-management/README.md) |
| 05 | [Running Containers: Exec, Logs, Stats and Inspect](docs/day-05-running-containers-exec-logs-stats-and-inspect/README.md) |
| 06 | [Docker Networking Fundamentals](docs/day-06-docker-networking-fundamentals/README.md) |
| 07 | [Persistent Storage: Volumes, Bind Mounts and tmpfs](docs/day-07-persistent-storage-volumes-bind-mounts-and-tmpfs/README.md) |
| 08 | [Building Images with Dockerfile](docs/day-08-building-images-with-dockerfile/README.md) |
| 09 | [Dockerfile Best Practices and Image Optimization](docs/day-09-dockerfile-best-practices-and-image-optimization/README.md) |
| 10 | [Environment Variables, Configuration and Secrets](docs/day-10-environment-variables-configuration-and-secrets/README.md) |
| 11 | [Docker Compose Fundamentals](docs/day-11-docker-compose-fundamentals/README.md) |
| 12 | [Multi-Container Applications with Compose](docs/day-12-multi-container-applications-with-compose/README.md) |
| 13 | [Container Resource Limits and Runtime Controls](docs/day-13-container-resource-limits-and-runtime-controls/README.md) |
| 14 | [Healthchecks and Container Resilience](docs/day-14-healthchecks-and-container-resilience/README.md) |
| 15 | [Docker Security Fundamentals](docs/day-15-docker-security-fundamentals/README.md) |
| 16 | [Image Scanning and Software Supply Chain](docs/day-16-image-scanning-and-software-supply-chain/README.md) |
| 17 | [Docker Registry: Push, Pull and Private Images](docs/day-17-docker-registry-push-pull-and-private-images/README.md) |
| 18 | [Docker Logging and Monitoring](docs/day-18-docker-logging-and-monitoring/README.md) |
| 19 | [Docker Troubleshooting and Debugging](docs/day-19-docker-troubleshooting-and-debugging/README.md) |
| 20 | [Docker on Linux, Windows and macOS](docs/day-20-docker-on-linux-windows-and-macos/README.md) |
| 21 | [Docker Compose Production Patterns](docs/day-21-docker-compose-production-patterns/README.md) |
| 22 | [Multi-Stage Builds and BuildKit](docs/day-22-multi-stage-builds-and-buildkit/README.md) |
| 23 | [Docker Build and Deployment Automation with GitHub Actions](docs/day-23-docker-build-and-deployment-automation-with-github-actions/README.md) |
| 24 | [Docker with Jenkins CI/CD](docs/day-24-docker-with-jenkins-ci-cd/README.md) |
| 25 | [Docker and Kubernetes: How They Fit Together](docs/day-25-docker-and-kubernetes-how-they-fit-together/README.md) |
| 26 | [Docker Swarm and Native Orchestration Concepts](docs/day-26-docker-swarm-and-native-orchestration-concepts/README.md) |
| 27 | [Production Deployment, Reverse Proxy and TLS](docs/day-27-production-deployment-reverse-proxy-and-tls/README.md) |
| 28 | [Docker Backup, Restore and Disaster Recovery](docs/day-28-docker-backup-restore-and-disaster-recovery/README.md) |
| 29 | [Capstone Project: Containerize a Production-Ready Application](docs/day-29-capstone-project-containerize-a-production-ready-application/README.md) |
| 30 | [Final Assessment, Troubleshooting Exam and Next Steps](docs/day-30-final-assessment-troubleshooting-exam-and-next-steps/README.md) |


## Live teaching package (new)

- [30-day instructor slide decks](slides/ALL-30-DAYS.md) — 12-slide lesson structure per day, with instructor prompts, terminal demonstrations, guided labs, independent challenges, troubleshooting, production practices, knowledge checks and homework.
- [30-day student slide decks](slides/STUDENT-SLIDES-30-DAYS.md) — same lesson sequence without instructor cues, ready to share with learners.
- [Instructor delivery guide](instructor/DELIVERY-GUIDE.md) — class timing, preparation checklist, teaching method, technical guardrails and assessment rubric.
- [Student learning guide](student/STUDENT-LEARNING-GUIDE.md) — preparation, participation, submission standards, projects and lab safety.
- [Assessment and capstone rubric](assessments/QUIZ-AND-CAPSTONE-RUBRIC.md) — practical skill evidence and final project scoring.

**Live-class format:** approximately 2 hours 30 minutes per lesson. The slide source is Markdown and can be presented/exported with a Marp-compatible presentation tool.

## Major practical projects

1. **Nginx static website:** Build and serve a custom website image.
2. **Java + database:** Containerize a Spring Boot service and connect it to a database.
3. **Three-tier application:** Frontend, backend API and database using Compose.
4. **Secure production image:** Multi-stage build, non-root execution, .dockerignore and vulnerability scanning.
5. **CI/CD pipeline:** Build, test, tag and publish an image using GitHub Actions or Jenkins.

## Final capstone

Build and document a production-oriented application that demonstrates:
- A frontend, backend API and database.
- Dockerfiles and Compose configuration.
- Private networks and persistent volumes.
- Healthchecks and dependency readiness.
- Non-root execution and resource limits.
- Image scanning and software supply-chain awareness.
- CI/CD automation and immutable image versioning.
- Logs, monitoring, backup/restore and rollback documentation.

## How to study

1. Complete lessons in order and run commands in your own disposable lab.
2. Read each command's output; do not blindly copy commands.
3. Keep credentials, tokens, certificates and private keys out of Git.
4. Record sanitized terminal output, screenshots and configuration files.
5. Complete the quiz and homework before moving on.
6. Never run destructive cleanup commands until you understand what data they remove.

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── day-01-.../
│   ├── day-02-.../
│   └── ... day-30-.../
├── labs/
├── projects/
├── assessments/
└── resources/
    ├── diagrams/
    ├── cheatsheets/
    └── troubleshooting/
```

## Lab conventions

- Commands target Bash on Ubuntu unless explicitly stated.
- Use `sudo docker` until Docker group access is deliberately configured.
- Replace placeholders with values from your own environment.
- Verify commands using container state, logs, inspect output or application requests.
- Clean up only resources created for the exercise; preserve data needed for later labs.

## Official references

- [Docker documentation](https://docs.docker.com/)
- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Trivy](https://trivy.dev/)

---

**Foundation of Mastering Automation (FOMA)**  
**Instructor:** William Foma  
https://www.foma.life

#FOMA #Docker #DevOps #Containerization #ZeroToHero
