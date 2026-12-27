# FOMA Docker — Assessment and Capstone Rubric

## Daily knowledge checks
Each daily deck contains ten questions. Use oral checks, written exit tickets or quizzes. Require students to explain why, not merely name a command.

## Practical skill evidence
| Skill | Expected evidence |
|---|---|
| Lifecycle | Creates, inspects, stops and removes a lab container safely. |
| Images | Pulls/builds/tags; explains layers, versions and digests. |
| Networking | Tests port publishing, private networks and service discovery. |
| Storage | Demonstrates persistence and a validated restore. |
| Dockerfile | Builds reproducibly with .dockerignore and non-root execution. |
| Compose | Runs multi-service stack with healthchecks and secure config. |
| Security | Applies least privilege, scanning and secret hygiene. |
| CI/CD | Builds/publishes using protected credentials and scoped permissions. |
| Operations | Diagnoses using state/logs/inspect/metrics and documents recovery. |

## Capstone: 100 points
- Architecture and service boundaries: 15
- Dockerfiles and image quality: 15
- Compose networking and persistence: 15
- Healthchecks and resilience: 10
- Security and supply-chain controls: 15
- CI/CD and image versioning: 10
- Logging, monitoring and troubleshooting: 10
- Backup/restore and runbook: 5
- Live demonstration and explanation: 5

**Pass guidance:** 70/100, with no critical security or data-loss issue left unexplained. Learners must demonstrate a working system and explain recovery—not merely submit YAML files.