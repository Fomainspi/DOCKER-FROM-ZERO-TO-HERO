# FOMA Docker — Student Learning Guide

Welcome to **Docker From Zero to Hero**, a 30-day live programme from Foundation of Mastering Automation (FOMA), led by William Foma.

## Learning outcomes
Install and operate Docker; understand images, containers, networks and volumes; build and optimize images; run multi-service applications; apply security controls; publish images; automate builds; monitor and troubleshoot workloads; and complete a production-oriented capstone.

## Preparation
- Ubuntu 22.04 LTS or supported later LTS release for the primary lab.
- Terminal, editor, internet connection and permission to run Docker.
- Dedicated folder for daily labs and notes.
- Use disposable training resources; never use production credentials or customer data.

## How to participate
1. Predict what a command will do before running it.
2. Type commands yourself where possible.
3. Read outputs and errors carefully.
4. Verify with Docker state, logs, inspect or an application request.
5. Ask for help using sanitized commands/output only.
6. Clean up only resources created for the lab.

## Daily slide sequence
Outcomes → real-world context → concepts → architecture → live demo → output interpretation → guided lab → independent challenge → troubleshooting → production practices → knowledge check → homework.

## Submission checklist
- [ ] Objective and environment stated
- [ ] Commands included and explained
- [ ] Output sanitized; no secrets
- [ ] Screenshot or diagram included
- [ ] Success verified, not merely assumed
- [ ] One issue and its resolution documented
- [ ] Ten knowledge-check questions answered

## Course projects
1. Nginx static website image.
2. Java/Spring Boot service with a database.
3. Frontend, API and PostgreSQL three-tier application.
4. Secure multi-stage image with non-root execution and vulnerability scan.
5. CI/CD pipeline that tests, builds, tags and publishes an image.
6. Final capstone with persistence, healthchecks, monitoring and recovery documentation.

## Safety rules
- Never commit .env files containing credentials, tokens or private keys.
- Never bake secrets into Dockerfile ARG or ENV.
- Do not expose Docker socket to untrusted workloads.
- Do not use --privileged as a generic troubleshooting fix.
- Do not delete volumes or run broad prune commands without understanding data impact.
- Use database-native or quiesced backups for live databases.

**FOMA | William Foma | https://www.foma.life | #foma.life**