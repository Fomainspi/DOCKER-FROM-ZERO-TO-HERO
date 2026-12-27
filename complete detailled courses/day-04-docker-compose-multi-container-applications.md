# Day 4 — Docker Compose and Multi-Container Applications

**FOMA | Docker From Zero to Hero** · Instructor: William Foma

![Compose application model](https://docs.docker.com/compose/images/compose-application-model.png)

## Learning objectives
Describe a multi-container application in Compose YAML, start and inspect services, persist database data and reason about readiness.

## 1. Why Compose
Applications often consist of frontend, API, database, cache and reverse proxy. Compose defines the desired application in YAML and manages its lifecycle, replacing long manual docker run commands.

## 2. Example Compose file
Create compose.yaml:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
    depends_on:
      - api

  api:
    image: hashicorp/http-echo:1.0.0
    command: ["-text=FOMA API is running"]
    expose:
      - "5678"

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: training
      POSTGRES_USER: training
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in your environment}
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U training -d training"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  db-data:
```

This YAML teaches features; it is not a fully wired three-tier application. Nginx is not configured to proxy the API, and the sample API is not connected to PostgreSQL. State this clearly; use real application code and documented proxy configuration for the capstone.

Set a disposable lab password outside Git, then validate and run:

```bash
export DB_PASSWORD='replace-with-a-unique-lab-value'
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
```

Do not publish rendered configuration to public logs if it contains interpolated secrets.

## 3. Compose concepts
- **services:** application components.
- **networks:** communication boundaries; Compose creates a project network by default.
- **volumes:** persistent storage.
- **ports:** host-to-container published ports.
- **expose:** internal service port declaration; does not publish a host port.
- **depends_on:** startup ordering; simple form does not mean the dependency is ready.
- **healthcheck:** service health probe; can be used with healthy dependency conditions where supported.
- **profiles:** optional groups of services.

## 4. Commands
```bash
docker compose up -d
docker compose ps
docker compose logs -f web
docker compose exec web sh
docker compose config
docker compose pull
docker compose build
docker compose restart api
docker compose down
# Destructive to project named volumes: only when data can be discarded.
docker compose down -v
```

`down -v` removes project-managed named volumes. Do not run against valuable data without a verified backup and explicit approval.

## 5. Three-tier architecture
```mermaid
flowchart LR
  Browser --> Web[Nginx / Frontend]
  Web --> API[Backend API]
  API --> DB[(PostgreSQL)]
  DB --- V[(Named volume)]
```

Build an actual frontend, backend and database. The backend should read its DB endpoint and credentials from external configuration, implement readiness/health endpoints and retry transient database connection failures. The frontend calls the backend through an explicit route. Publish only the web tier; keep DB on private networks.

## 6. Configuration and secrets
Commit .env.example with dummy values and ignore the real .env. Environment variables may be visible through inspection and process environments. They are not a complete secret-management system. Use supported Compose secrets for local cases or an external secret manager in production. Never bake credentials into image layers.

## Troubleshooting
- YAML error: check indentation and run docker compose config.
- Missing variable: check shell exports and .env location.
- Dependency not ready: add health checks and retry logic in the application.
- Name resolution failure: use service names on a shared network, not IPs.
- Data reset: verify volume declaration and avoid down -v.
- Port conflict: change host port or identify the process using it.

## Practical lab
Deploy a real three-tier stack, configure a private DB network and persistent volume, verify health/readiness and demonstrate data surviving a service recreation.

## Knowledge check
1. Why use Compose?
2. What is a Compose service?
3. What does expose do compared with ports?
4. Does simple depends_on guarantee readiness?
5. What is a named volume?
6. What does docker compose config do?
7. What does down -v remove?
8. Why are service names preferable to container IPs?
9. Why should .env not be committed?
10. How will you test database persistence?

## Homework
Write a Compose file for a frontend, API and database. Include health checking and named storage. Explain how you would keep the database unreachable from the public host.

## References
- [Docker Compose overview](https://docs.docker.com/compose/)
- [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [Compose startup order](https://docs.docker.com/compose/how-tos/startup-order/)

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
