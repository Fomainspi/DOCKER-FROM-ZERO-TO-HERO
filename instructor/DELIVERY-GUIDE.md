# FOMA Docker — Instructor Delivery Guide

**Instructor:** William Foma · **Delivery:** Live · **Primary lab:** Ubuntu 22.04 LTS · **Slides:** [30-day master deck](../slides/ALL-30-DAYS.md)

## Standard live-class plan (2 hours 30 minutes)

| Segment | Time | Instructor action |
|---|---:|---|
| Welcome and recap | 10 min | Connect to previous lesson; state outcomes. |
| Concept teaching | 20 min | Explain problem, mental model and vocabulary. |
| Architecture whiteboard | 10 min | Draw components, data flow and trust boundaries. |
| Instructor demo | 25 min | Run commands slowly; ask learners to predict output. |
| Guided student lab | 35 min | Students execute; coach and verify evidence. |
| Independent challenge | 20 min | Students solve a changed requirement independently. |
| Troubleshooting clinic | 10 min | Diagnose a failure using evidence-first reasoning. |
| Knowledge check/homework | 10 min | Use ten questions; assign documented work. |

## Before each class
1. Verify client and daemon with docker version and docker info.
2. Confirm internet/image access and extra tools required (Trivy, kubectl, Jenkins, etc.).
3. Test demos on disposable environment; check ports, disk and memory.
4. Prepare a known-good fallback and one intentional failure scenario.
5. Prepare a whiteboard diagram and expected evidence.
6. Remind students never to share credentials, tokens, keys or customer data.

## Live teaching technique
- Ask learners to predict before running commands.
- Explain flags/placeholders and pause to interpret outputs.
- Require verification using state, logs, inspect, health, metrics or HTTP request.
- Diagnose in order: state → logs/exit status → inspect/config → dependencies → network/storage/resources → smallest safe fix → retest.
- Do not run broad prune commands or delete volumes as routine cleanup.

## Technical guardrails
- Containers share the host kernel; they are not lightweight VMs.
- Docker socket access is highly privileged; never expose it to untrusted workloads.
- Do not put secrets in Dockerfile ARG/ENV, source control or logs; use BuildKit secret mounts or a secret manager.
- Compose depends_on alone does not guarantee readiness; use healthchecks and application retry logic.
- An unhealthy status alone does not automatically restart a container.
- Modern Kubernetes uses CRI-compatible runtimes such as containerd; Docker Engine is not required as Kubernetes runtime.
- A raw copy of a live database directory may be inconsistent; use database-native backup or quiesce writes.
- Successful container start is not proof the application is ready or correct.

## Assessment rubric (100 points)
| Area | Points | Evidence |
|---|---:|---|
| Conceptual understanding | 20 | Explains purpose, lifecycle and trade-offs. |
| Command execution | 20 | Correct commands, flags and safe sequencing. |
| Verification | 20 | Uses logs, inspect, health, metrics or app tests. |
| Troubleshooting | 20 | Evidence-based hypothesis and root-cause correction. |
| Security/documentation | 20 | Least privilege, secret hygiene and reproducible notes. |

## Student submission standard
Require objective, environment details (no secrets), commands, sanitized output, screenshot/diagram, verification evidence, one issue and resolution, and short reflection. Grade reasoning and safe execution, not copied command lists.

**FOMA | William Foma | https://www.foma.life | #foma.life