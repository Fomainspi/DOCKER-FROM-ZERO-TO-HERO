# FOMA — DOCKER FROM ZERO TO HERO

## Complete Detailed Courses (8-Day Intensive Program)

**Instructor:** William Foma  
**Foundation of Mastering Automation:** https://www.foma.life

This folder contains the accelerated eight-day instructor-led course. The original 30-day materials elsewhere in this repository are retained.

![Docker architecture](./images/docker-architecture.svg)

All course diagrams are stored locally in the `images/` subfolder so they render from this repository without relying on external image hosts.

![Docker architecture](./images/docker-architecture.svg)

All course diagrams are stored locally in the `images/` subfolder so they render from this repository without relying on external image hosts.

![Docker architecture](https://docs.docker.com/get-started/images/docker-architecture.webp)

## Course index

1. [Day 1 — Docker Fundamentals, Architecture and Installation](./day-01-docker-fundamentals.md)
2. [Day 2 — Docker Images, Dockerfiles, Builds and Registries](./day-02-images-dockerfiles-and-registries.md)
3. [Day 3 — Docker Storage, Volumes, Bind Mounts and Networking](./day-03-storage-and-networking.md)
4. [Day 4 — Docker Compose and Multi-Container Applications](./day-04-docker-compose-multi-container-applications.md)
5. [Day 5 — Docker Security, DevSecOps, Troubleshooting and Monitoring](./day-05-security-troubleshooting-and-monitoring.md)
6. [Day 6 — Docker in DevOps: GitHub Actions, Jenkins, DevSecOps and AWS](./day-06-docker-cicd-and-cloud.md)
7. [Day 7 — Production Docker: Image Hardening, Nginx, TLS, Deployment and Operations](./day-07-production-docker.md)
8. [Day 8 — Capstone: Build, Secure, Automate and Deploy a Complete Application](./day-08-capstone-and-final-assessment.md)

## Suggested daily delivery

| Activity | Duration |
|---|---:|
| Concepts and diagrams | 90 min |
| Instructor live demonstration | 90 min |
| Guided practical lab | 120 min |
| Breaks and troubleshooting clinic | 45 min |
| Knowledge check and homework | 30 min |

Plan extra independent practice; this is an intensive program.

## Prerequisites

- Ubuntu 22.04/24.04 or Windows with WSL2 and Docker Desktop.
- Docker Engine or Docker Desktop, Docker Compose v2, Git and GitHub.
- Optional: Docker Hub, Trivy, AWS CLI and controlled cloud training account.
- 8 GB RAM minimum; 16 GB recommended for multi-service labs.

## Safety rules

- Use disposable lab data; never target production systems.
- Never commit passwords, tokens, private keys or real `.env` files.
- Docker group membership is effectively root-equivalent on many Linux hosts.
- Do not publish database ports unnecessarily.
- Understand `docker system prune`, `docker volume prune` and `docker compose down -v` before use; these can delete data.
- Cloud resources may incur charges; check budgets and clean up deliberately.

## Every lesson includes

Learning objectives, detailed explanations, diagrams, commands, practical exercises, verification steps, troubleshooting, knowledge checks, homework and instructor assessment guidance.

## Official references

- [Docker documentation](https://docs.docker.com/)
- [Docker Engine](https://docs.docker.com/engine/)
- [Docker CLI](https://docs.docker.com/reference/cli/docker/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Trivy](https://trivy.dev/)

---

**FOMA — Foundation of Mastering Automation**  
https://www.foma.life  
*From Zero to Hero. Learn. Build. Secure. Automate. Deploy.*
