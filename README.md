# 🐳 Docker From Zero to Hero — Complete Practical Course

> **From Zero to Hero. From Learning to Production.**

A structured, hands-on Docker curriculum by the **Foundation of Mastering Automation (FOMA)**.

- **Instructor:** William Foma
- **Institution:** Foundation of Mastering Automation (FOMA)
- **Website:** https://www.foma.life
- **Duration:** 30 days
- **Level:** Beginner → Intermediate → Advanced → Production
- **Learning approach:** 30% theory, 70% practical labs
- **Primary lab environment:** Ubuntu Linux (22.04 or a supported later LTS release)

---

## Course outcomes

By completing this course, learners will be able to:

- Explain containerization, Docker architecture, images and containers.
- Install and configure Docker Engine and Docker Desktop.
- Operate, inspect and troubleshoot containers.
- Build maintainable, optimized Docker images with Dockerfiles.
- Manage persistent data using volumes and bind mounts.
- Design Docker networks and container communication.
- Build multi-service environments with Docker Compose.
- Containerize Nginx, Apache, databases, Java, Node.js, Python and React applications.
- Apply container security and image-scanning practices.
- Publish images to Docker Hub and Amazon ECR.
- Integrate Docker into GitHub Actions and Jenkins pipelines.
- Understand Docker Swarm, Kubernetes and production container operations.

## How to use this repository

1. Read the roadmap below.
2. Complete lessons in order.
3. Run every command in your own lab environment.
4. Record command output and screenshots in your lab notes.
5. Complete the quiz and homework before moving on.
6. Never put credentials, private keys or production secrets in source control.

Each lesson includes objectives, theory, analogies, architecture, explained commands, a practical lab, expected results, troubleshooting, best practices, at least 10 assessment questions and homework.

## 30-day roadmap

| Day | Module | Lesson | Main practical outcome |
|---:|---|---|---|
| 01 | Fundamentals | Introduction to Docker and Containerization | Run Hello World and Nginx |
| 02 | Fundamentals | Docker Architecture and Installation | Install and verify Docker |
| 03 | Fundamentals | Essential Docker Commands and Docker Hub | Pull, inspect and manage images |
| 04 | Containers | Container Lifecycle and Management | Operate containers |
| 05 | Containers | Logs, Troubleshooting and Resource Management | Diagnose container issues |
| 06 | Images | Images, Layers and Build Cache | Inspect image layers |
| 07 | Images | Writing Professional Dockerfiles | Build a custom image |
| 08 | Images | Multi-stage Builds and Optimization | Reduce image size |
| 09 | Images | Tagging, Versioning and Registries | Tag and publish an image |
| 10 | Storage | Volumes, Bind Mounts and tmpfs | Persist container data |
| 11 | Storage | Backup, Restore and Database Persistence | Back up and restore data |
| 12 | Networking | Docker Networking Fundamentals | Inspect Docker networks |
| 13 | Networking | Bridge Networks, DNS and Communication | Connect containers |
| 14 | Networking | Port Mapping and Network Troubleshooting | Diagnose connectivity |
| 15 | Compose | Docker Compose Fundamentals | Define a multi-service app |
| 16 | Compose | Multi-container Applications | Run an app and database |
| 17 | Compose | Health Checks and Production Compose | Add health checks and safe configuration |
| 18 | Applications | Nginx, Apache and Static Websites | Deploy a web server |
| 19 | Applications | MySQL, PostgreSQL and Redis | Run data services |
| 20 | Applications | Java Spring Boot and Node.js | Containerize backend services |
| 21 | Applications | Python, React and Three-tier Apps | Build a full-stack environment |
| 22 | Security | Docker Security Fundamentals | Apply container hardening |
| 23 | Security | Trivy, Docker Bench and Secrets | Scan and remediate images |
| 24 | CI/CD | Docker Hub and Amazon ECR | Publish versioned images |
| 25 | CI/CD | Docker with GitHub Actions and Jenkins | Build an automated pipeline |
| 26 | CI/CD | Automated Build, Test and Deployment | Deliver an image through CI/CD |
| 27 | Production | Monitoring, Logging and Resource Management | Observe container health |
| 28 | Orchestration | Docker Swarm Fundamentals | Deploy a Swarm service |
| 29 | Production | Docker, Kubernetes and Deployment Strategies | Understand orchestration hand-off |
| 30 | Capstone | Production Capstone and Final Assessment | Demonstrate a complete solution |

## Major practical projects

1. **Nginx static website:** Serve a custom website from a container.
2. **Java + MySQL:** Containerize a Spring Boot service and connect it to MySQL.
3. **Three-tier application:** React frontend, Node.js API and PostgreSQL database using Compose.
4. **Secure production image:** Use multi-stage builds, a non-root user, a .dockerignore file and Trivy scanning.
5. **CI/CD pipeline:** Build, test, tag and publish an image using GitHub Actions and Docker Hub or Amazon ECR.

Every project includes architecture, source code, Dockerfile, Compose configuration where appropriate, environment examples, execution commands, expected results, troubleshooting and production considerations.

## Final capstone requirements

Build and document a production-oriented application with:

- Frontend, backend API and database.
- Docker Compose, custom networks and persistent volumes.
- Health checks and dependency readiness.
- Secure Dockerfiles and non-root execution.
- Image vulnerability scanning.
- CI/CD automation.
- Logging and monitoring.
- Deployment and rollback documentation.

Learners must present the architecture, demonstrate the application and explain their implementation decisions.

## Repository structure

    .
    ├── README.md
    ├── docs/
    │   ├── day-01-introduction-to-docker/
    │   │   └── README.md
    │   └── day-02-docker-architecture-and-installation/
    ├── labs/
    ├── projects/
    ├── assessments/
    └── resources/
        ├── diagrams/
        ├── cheatsheets/
        └── troubleshooting/

## Day 1 lesson

[Open Day 1 — Introduction to Docker and Containerization](docs/day-01-introduction-to-docker/README.md)

## Lab conventions

- Commands are written for Bash on Ubuntu unless explicitly stated.
- Use sudo docker until Docker group access is deliberately configured.
- Replace placeholders such as CONTAINER_ID with actual values.
- Do not expose secrets in terminal screenshots or Git commits.
- Verify successful commands using output, container status or an application request.

## Official learning references

- [Docker documentation](https://docs.docker.com/)
- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Trivy documentation](https://trivy.dev/)

---

**Foundation of Mastering Automation (FOMA)**  
**Instructor:** William Foma  
https://www.foma.life

#FOMA #Docker #DevOps #Containerization #ZeroToHero
