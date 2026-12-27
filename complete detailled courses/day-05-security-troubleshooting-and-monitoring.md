# Day 5 — Docker Security, DevSecOps, Troubleshooting and Monitoring

**FOMA | Docker From Zero to Hero** · Instructor: William Foma

![Docker security](https://docs.docker.com/engine/security/images/privileged.png)

## Learning objectives
Apply container hardening, scan images, read runtime diagnostics, constrain resources and troubleshoot using evidence.

## 1. Security starts with the host
Containers share the host kernel in common Linux deployments. A misconfigured daemon or container escape can affect the host. Use layered controls: patched host and engine, least privilege, minimal images, non-root processes, restricted capabilities, network isolation, safe secrets handling and vulnerability management.

## 2. Run applications as non-root
```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY --chown=node:node package*.json ./
RUN npm ci --omit=dev
COPY --chown=node:node . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Adapt runtime, package manager and user to the project. Confirm write locations are accessible to the app user. Non-root is a baseline, not a complete security boundary.

## 3. Runtime hardening demonstration
```bash
docker run -d --name hardened-nginx \
  --read-only --tmpfs /var/cache/nginx --tmpfs /var/run \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --pids-limit 100 -p 127.0.0.1:8084:8080 \
  nginxinc/nginx-unprivileged:stable-alpine
```

This is a hardening exercise and paths/capabilities must be tested for the selected image. The unprivileged Nginx image commonly listens on 8080. Do not apply read-only or dropped-capability settings blindly to arbitrary applications.

Understand these Linux controls:
- **Capabilities:** split root privilege into narrower units.
- **seccomp:** filters system calls.
- **AppArmor/SELinux:** mandatory access-control systems.
- **Namespaces:** isolate process, network, mount and other views.
- **cgroups:** account for and limit resource use.
- **Rootless mode:** runs daemon/containers without a root daemon, with feature trade-offs.

## 4. Image vulnerability scanning
Trivy scans OS and language packages for known vulnerabilities:

```bash
trivy image nginx:alpine
trivy image --severity HIGH,CRITICAL nginx:alpine
```

Interpret findings: installed version, fixed version, exploitability, reachability, severity and image provenance matter. A scan is a point-in-time signal, not proof an image is safe. Define policy for blocking findings and time-limited exceptions.

## 5. Secrets handling
Never put passwords, tokens, private keys or certificates in Dockerfiles, image layers, committed Compose files or ordinary build arguments. If a secret is committed, rotate/revoke it; deleting the line does not remove historical copies. Use least-privilege secret managers and rotation.

## 6. Runtime visibility and monitoring
```bash
docker ps -a
docker logs --tail 100 CONTAINER
docker logs -f CONTAINER
docker inspect CONTAINER
docker stats
docker top CONTAINER
docker events --since 10m
docker port CONTAINER
docker system df
```

Logs explain application output; inspect reveals detailed configuration/state; stats shows live use; events streams daemon events. Redact secrets and personal data, centralize logs and define retention.

## 7. Resource limits
```bash
docker run -d --name limited-web --memory=256m --cpus=0.50 --pids-limit=100 nginx:alpine
docker stats limited-web
docker inspect limited-web --format '{{.HostConfig.Memory}}'
```

Memory exhaustion may cause a process to be killed. CPU constraints limit scheduling. Choose budgets using load tests and metrics, not guesses.

## 8. Evidence-based troubleshooting
1. Describe expected versus actual behavior and failure time.
2. Check docker ps -a and exit status.
3. Read application logs.
4. Inspect image, command, environment, mounts, ports and networks.
5. Test DNS/connectivity from the correct network.
6. Check permissions, health, CPU, memory and disk.
7. Form one hypothesis, change one variable, verify.
8. Record cause, correction and prevention.

Exit 137 often indicates SIGKILL and can relate to OOM, but confirm using kernel/daemon evidence. Exit 126/127 commonly relate to command execution/not found; inspect actual logs and state.

## Practical lab
Harden a non-root test container, scan an image with Trivy, run a container with memory/CPU limits, and diagnose a deliberately misconfigured test container.

## Knowledge check
1. Why is non-root execution valuable?
2. What is a Linux capability?
3. What does seccomp control?
4. Why are secrets not safe in Docker ARG or ENV?
5. What does Trivy report?
6. What does docker stats show?
7. What can docker inspect reveal?
8. What can exit 137 indicate, and why must it be verified?
9. Why set resource limits?
10. What is a systematic troubleshooting sequence?

## Homework
Create a security checklist for one image. Include user, capabilities, filesystem, ports, secrets, vulnerability scan and update policy.

## References
- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Docker rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Trivy documentation](https://trivy.dev/)
- [Docker runtime resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
