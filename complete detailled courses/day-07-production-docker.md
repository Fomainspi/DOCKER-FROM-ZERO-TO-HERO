# Day 7 — Production Docker: Image Hardening, Nginx, TLS, Deployment and Operations

**FOMA | Docker From Zero to Hero** · Instructor: William Foma

![Nginx reverse proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/images/reverse-proxy.png)

## Learning objectives
Design a production-oriented container deployment, configure a reverse proxy, explain TLS and rollout strategies, and create an operational runbook.

## 1. Production mindset
A container that runs on a laptop is not automatically production-ready. Production requires security, observability, availability, data protection, performance, repeatable release artefacts and documented operations. Compose can be useful on one host but is not automatically a highly available orchestrator.

## 2. Production image checklist
- Use maintained, deliberate base-image versions; consider digest pinning.
- Use multi-stage builds and exclude build tools not required at runtime.
- Run as a non-root user.
- Keep secrets out of image layers and build arguments.
- Add .dockerignore and keep the build context small.
- Use explicit exec-form process commands.
- Add meaningful health checks.
- Scan images, generate SBOMs where appropriate and rebuild for security updates.
- Record immutable release tags and image digest.

## 3. Reverse proxy architecture
A reverse proxy receives client traffic and forwards it to upstream services. It may centralize TLS termination and routing. It does not by itself make an application highly available or secure.

Example Nginx HTTP routing configuration:

```nginx
server {
    listen 80;
    server_name example.com;
    location / {
        proxy_pass http://frontend:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    location /api/ {
        proxy_pass http://api:3000/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

This is only an HTTP routing illustration. Public production traffic needs a valid TLS certificate, secure protocol policy, renewal automation, secure key storage, expiry monitoring and correct redirect behavior. Validate with nginx -t.

## 4. Health, restart and graceful shutdown
A running container can be unhealthy. A health check should be fast, bounded and meaningful. Restart policies can restart a process after exit but do not fix crash loops or provide high availability. Applications should handle termination signals, stop accepting new work, finish/cancel in-flight requests and close connections within the grace period.

## 5. Deployment strategies
- **Recreate:** stop old service and start new version; downtime may occur.
- **Rolling:** replace instances in batches; needs spare capacity and compatible state.
- **Blue/green:** run old and new stacks then shift traffic after validation; uses extra resources.
- **Canary:** route a small share of traffic to a new version and expand after observing results.

Single-host Compose does not automatically provide all orchestration semantics. Treat these as strategies and select a platform that implements the desired behavior.

## 6. TLS lifecycle
TLS authenticates endpoints and protects data in transit. Certificates require issuance, secure private-key storage, renewal, expiry monitoring and emergency rotation procedures. When TLS terminates at a proxy, also assess proxy-to-upstream traffic and trust boundaries.

## 7. Production operations
Maintain centralized structured logs with redaction and retention; metrics for request rate, errors, latency, CPU, memory, disk and restarts; alerts with actionable runbooks; tested backups; a release record containing source commit, image digest, configuration and deployment time; and an approved rollback process.

A backup never restored is not a proven recovery plan. Database backup must use database-consistent methods.

## 8. Release runbook
1. Confirm approved source commit and build provenance.
2. Verify tests and image scan.
3. Record immutable image digest.
4. Confirm configuration and secrets.
5. Confirm migration compatibility and backup state.
6. Deploy to staging and run smoke tests.
7. Deploy using approved strategy.
8. Verify health, logs, metrics and user transactions.
9. Roll back if defined failure thresholds are breached.
10. Record outcome and follow-up actions.

## Practical lab
Write a reverse proxy configuration for a test frontend and API, validate it using Nginx, document certificate renewal and produce a deployment/rollback runbook.

## Knowledge check
1. What makes an image production-ready?
2. Why run as non-root?
3. What does a reverse proxy do?
4. Why must TLS certificates be renewed?
5. What is a health check?
6. Why is a restart policy not high availability?
7. Explain rolling deployment.
8. Explain blue/green deployment.
9. What should a release record contain?
10. Why test database restore?

## Homework
Prepare a production-readiness checklist for the capstone, including security, networking, logging, metrics, backup/restore and rollback.

## References
- [Docker production guidance](https://docs.docker.com/build/building/best-practices/)
- [Nginx reverse proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Let's Encrypt](https://letsencrypt.org/docs/)
- [Docker health checks](https://docs.docker.com/reference/dockerfile/#healthcheck)

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
