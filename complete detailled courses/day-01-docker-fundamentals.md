# Day 1 — Docker Fundamentals, Architecture and Installation

**FOMA | Docker From Zero to Hero** · Instructor: William Foma · https://www.foma.life

![Docker architecture](https://docs.docker.com/get-started/images/docker-architecture.webp)

## Learning objectives
Explain containerization, compare containers with VMs, identify Docker components, install Docker and run a first container.

## 1. Why Docker exists
Applications depend on source code, runtimes, OS libraries, configuration and environment variables. A developer laptop and production server often differ. Docker packages an application and its user-space dependencies into an image so it can run consistently across supported environments.

A container is an isolated process created from an image. It shares the host kernel in common Linux deployments, unlike a virtual machine, which runs a guest OS kernel. Containers are usually smaller and faster to start, but are not automatically as strongly isolated as a VM.

## 2. Containers versus virtual machines

| Area | Container | Virtual machine |
|---|---|---|
| Kernel | Shares host kernel | Has guest OS kernel |
| Isolation | Namespaces, cgroups, capabilities and other controls | Hardware virtualization and guest OS |
| Footprint | Commonly smaller | Commonly larger |
| Startup | Usually fast | Usually slower |
| Use | Portable application processes | Different OS/kernel or stronger VM boundary |

Neither is universally safer; security depends on configuration and threat model.

## 3. Docker vocabulary
- **Image:** read-only, layered template with metadata and default runtime settings.
- **Container:** created instance of an image with runtime configuration and a writable layer.
- **Registry:** service that stores and distributes images, for example Docker Hub.
- **Dockerfile:** instructions used by a builder to create an image.
- **Volume:** persistent data storage managed by Docker.
- **Network:** connectivity and name resolution between containers.
- **Compose:** declarative definition for multi-container applications.

## 4. Docker architecture
The Docker CLI sends requests through the Engine API to the daemon, dockerd. The daemon manages images, containers, networks and volumes. Modern Docker Engine uses containerd and an OCI runtime such as runc to create containers. Registries supply images. Docker Desktop runs the Linux engine in a managed environment; native Linux generally runs it on the host.

## 5. Install and verify
Use the official installation instructions for your operating system. On Ubuntu, avoid mixing packages from unrelated repositories. After installation:

```bash
cat /etc/os-release
uname -m
sudo systemctl status docker
sudo docker version
sudo docker info
sudo docker run --rm hello-world
```

`docker version` shows client/server versions. `docker info` reports daemon configuration. `hello-world` verifies client-to-daemon communication and image execution.

To run Docker without sudo, add only a trusted user to the Docker group and start a fresh login session:

```bash
sudo usermod -aG docker "$USER"
```

**Security warning:** membership of the Docker group commonly grants root-equivalent control of the host. Do not add untrusted users. Use sudo or consider rootless Docker where this risk is not acceptable.

## 6. First Nginx container
```bash
docker run -d --name web-demo -p 8080:80 nginx:alpine
docker ps
docker logs web-demo
docker inspect web-demo
docker exec -it web-demo sh
# Inside container: nginx -v
exit
curl -I http://localhost:8080
docker stop web-demo
docker rm web-demo
```

`-d` means detached; `--name` assigns a readable name; `-p HOST:CONTAINER` publishes a host port to a container port. `exec` starts another process inside an existing container; it differs from `attach`.

![Container lifecycle](https://docs.docker.com/get-started/images/docker-create.webp)

A container can be created, started, run, stopped and removed. Removing a container does not automatically remove its image or named volumes.

## 7. Instructor analogy
An image is like a recipe or class; a container is a running instance. A registry is a distribution warehouse. The Docker daemon performs requested work. Emphasize: a container is an isolated process, not a miniature dedicated server.

## 8. Troubleshooting
- Cannot connect to daemon: check service status, Docker context, socket permissions and daemon logs.
- Socket permission denied: use sudo or refresh group membership; never fix it with `chmod 666`.
- Port already allocated: choose another host port or identify the process/container using it.
- Image pull failure: check DNS, connectivity, authentication, rate limits and image name/tag.

## Practical lab and evidence
1. Verify Docker versions and daemon info.
2. Run hello-world.
3. Launch Nginx on host port 8080.
4. Inspect, exec into, stop and remove the container.
5. Capture sanitized command output and explain each command.

## Knowledge check
1. What problem does containerization address?
2. How does a container differ from a VM?
3. What is an image?
4. What does dockerd manage?
5. What does -p 8080:80 mean?
6. What is the purpose of a registry?
7. Why is Docker group membership sensitive?
8. How do you view a container's logs?
9. Does removing a container remove its image?
10. How do you confirm Nginx is reachable?

## Homework
Repeat the lab from a clean environment, publish Nginx on another host port, and write a short runbook containing prerequisites, commands, verification and cleanup.

## References
- [Docker overview](https://docs.docker.com/get-started/overview/)
- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [Docker architecture](https://docs.docker.com/get-started/docker-overview/)

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
