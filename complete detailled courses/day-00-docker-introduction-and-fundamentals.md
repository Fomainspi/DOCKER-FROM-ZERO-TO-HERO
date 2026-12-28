# FOMA — Docker from Zero to Hero
## Day 00: Introduction to Docker and Containerization

**Training institution:** Foundation of Mastering Automation (FOMA)  
**Instructor:** William Foma  
**Website:** https://www.foma.life  
**Level:** Beginner  
**Suggested duration:** 2–3 practical sessions of approximately 2 hours each

---

## Learning objectives

By the end of this class, students should be able to:

1. Explain what Docker is and why teams use containers.
2. Compare virtual machines and containers.
3. Describe the Docker client, daemon, registry, images and containers.
4. Check and manage the Docker daemon/service.
5. Pull, list, inspect and remove images.
6. Create, list, start, stop, inspect and remove containers.
7. Read container logs and execute commands inside running containers.
8. Explain port publishing and Docker networking.
9. Create and attach volumes for persistent data.
10. Write a basic Dockerfile and build a custom image.
11. Use Docker Compose to manage a multi-container application.
12. Explain the role of Supervisor/process managers and Docker restart policies.

---

# 1. Introduction: the problem Docker helps solve

Imagine that you develop an application on your laptop. Everything works perfectly. You send the application to another developer or deploy it to a production server, and suddenly it stops working.

Possible reasons include:

- Different operating-system configurations.
- Different software or runtime versions.
- Missing dependencies.
- Different environment variables.
- Different library versions.
- Differences between development, test and production environments.

Developers often describe this with the phrase: **“It works on my machine!”**

Docker helps reduce these environment inconsistencies by packaging an application and the files, libraries and configuration it needs into an image. Containers created from that image can run consistently across compatible environments.

## 1.1 Definition of Docker

**Docker is an open-source platform and ecosystem used to build, package, distribute and run applications in containers.**

Docker helps teams:

- Build application images.
- Run containers from images.
- Isolate application processes.
- Package application dependencies.
- Connect containers through networks.
- Persist data using volumes.
- Reproduce application environments.
- Support consistent software delivery.

## 1.2 Why are containers lightweight?

Containers are generally lightweight because they share the host operating-system kernel rather than each running a complete guest operating system.

For example, on a Linux host, several Linux containers can share the host Linux kernel while having isolated process, filesystem, network and resource views.

Benefits often include:

- Faster startup than full virtual machines.
- Smaller application delivery units.
- Efficient use of host resources.
- Repeatable deployments.
- Easier scaling and replacement.

**Important:** Lightweight does not mean resource-free. Containers still use CPU, memory, storage and network resources. Container isolation also depends on kernel and runtime security boundaries.

---

# 2. Docker versus virtual machines

## 2.1 What is a virtual machine?

A virtual machine (VM) is a virtual computer running on physical hardware. A hypervisor such as VMware, VirtualBox or Hyper-V creates and manages virtual machines.

Each VM normally has its own guest operating system, kernel, applications and dependencies.

A physical server might host:

- An Ubuntu virtual machine.
- A Windows Server virtual machine.
- Another Linux virtual machine.

Each VM has its own guest OS installation.

## 2.2 What is a container?

A container is an isolated process environment created from an image. Containers on a host generally share the host kernel, while the container runtime configures isolation and resource controls.

One image can be used to create multiple containers.

## 2.3 Comparison

| Feature | Virtual machine | Container |
|---|---|---|
| Virtualization layer | Hypervisor | OS-level container runtime |
| Operating system | Separate guest OS | Shares host kernel |
| Size | Usually larger | Usually smaller |
| Startup | Usually slower | Usually faster |
| Resource use | Often higher | Often lower |
| Isolation | Virtual machine boundary | Kernel/process isolation |
| Portability | VM images | Container images |
| Typical use | Full OS virtualization | Application packaging and deployment |

**Example:** An application stack might include a Java backend, Python worker and Node.js frontend. Instead of installing all three stacks directly on the host, teams can package each application into its own container.

**Class discussion:** Why might an organization prefer application containers for many independently deployable services instead of creating a separate virtual machine for every service?

---

# 3. Docker architecture

Docker uses a client-server architecture.

Its key components are:

### 3.1 Docker Client

The Docker CLI is the command-line interface used to send requests to the Docker Engine.

Example:

```bash
docker run nginx
```

### 3.2 Docker Daemon

The Docker daemon, `dockerd`, manages Docker objects such as images, containers, networks and volumes. The client communicates with the daemon through the Docker Engine API.

### 3.3 Docker Registry

A registry stores and distributes images. Docker Hub is a commonly used public registry. Organizations can also operate private registries.

### 3.4 Docker Images

Images are read-only templates used to create containers.

### 3.5 Docker Containers

Containers are created from images. A container may be running, stopped, paused or otherwise in a lifecycle state.

## 3.6 What happens when we run `docker run nginx`?

1. The Docker CLI sends a request to the Docker daemon.
2. The daemon checks whether the requested image is available locally.
3. If needed, Docker pulls the image from its configured registry.
4. Docker creates a container from the image.
5. Docker configures the container's filesystem, networking and other settings.
6. Docker starts the container's configured main process.

The exact details depend on the Docker Engine configuration and runtime.

---

# 4. Checking and managing the Docker service

On Ubuntu systems using Docker Engine with systemd:

Check status:

```bash
sudo systemctl status docker
```

Start Docker:

```bash
sudo systemctl start docker
```

Stop Docker:

```bash
sudo systemctl stop docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Enable Docker at boot:

```bash
sudo systemctl enable docker
```

Check version:

```bash
docker version
```

Show engine information:

```bash
docker info
```

If the daemon is stopped or inaccessible, Docker CLI commands requiring daemon access will fail. On Docker Desktop, service management is handled through Docker Desktop rather than necessarily through a systemd service on the host.

---

# 5. Docker images

## 5.1 What is an image?

A Docker image is a read-only template used to create containers. It includes a filesystem and metadata describing how the container should be configured and started.

An image may contain:

- Base filesystem.
- Application code.
- Runtime.
- Libraries and dependencies.
- Configuration files.
- Default command and metadata.

Images are commonly built from reusable layers.

## 5.2 Pull images

Download Nginx:

```bash
docker pull nginx
```

Download Ubuntu:

```bash
docker pull ubuntu
```

Download Python:

```bash
docker pull python
```

Pull a specific tag:

```bash
docker pull nginx:1.27
```

The tag identifies an image variant or version. Do not assume the `latest` tag means the newest secure or production-tested version. Prefer deliberate version selection and image maintenance.

## 5.3 List images

```bash
docker images
docker image ls
```

Illustrative output:

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
nginx        latest    abc123456789   2 days ago    192MB
ubuntu       latest    def123456789   1 week ago    78MB
python       3.12      ghi123456789   3 days ago    1.02GB
```

Values above are examples; actual image sizes and IDs vary.

## 5.4 Inspect image metadata and layers

```bash
docker image inspect nginx
docker history nginx
```

## 5.5 Delete images

Remove an image:

```bash
docker rmi nginx
```

Remove by ID:

```bash
docker rmi IMAGE_ID
```

Remove multiple images:

```bash
docker rmi nginx ubuntu python
```

Remove dangling images:

```bash
docker image prune
```

Remove all images not referenced by any container:

```bash
docker image prune -a
```

An image referenced by a container generally cannot be removed normally until that reference is removed. Avoid force deletion unless you understand the impact.

Useful commands:

| Command | Purpose |
|---|---|
| `docker pull nginx` | Download an image |
| `docker images` | List local images |
| `docker image inspect nginx` | Inspect image metadata |
| `docker history nginx` | View image layer history |
| `docker rmi nginx` | Remove an image |
| `docker image prune` | Remove dangling images |

---

# 6. Docker containers

## 6.1 What is a container?

A container is an instance created from an image. It is an isolated environment for running an application process.

Remember:

- **Image = template**
- **Container = instance**

One image can create many containers.

## 6.2 Run a container

```bash
docker run nginx
```

This creates and starts a container. Without detached mode, the terminal is attached to the container's output.

Run in the background:

```bash
docker run -d nginx
```

The `-d` option means detached mode.

Give the container a name:

```bash
docker run -d --name my-nginx nginx
```

## 6.3 Publish a port

Nginx listens on port 80 inside its container. To access it through host port 8080:

```bash
docker run -d \
  --name my-nginx \
  -p 8080:80 \
  nginx
```

Port publishing uses this format:

```text
HOST_PORT:CONTAINER_PORT
```

Therefore, `8080:80` means traffic to host port 8080 is forwarded to port 80 in the container.

Open:

```text
http://localhost:8080
```

Another example:

```bash
docker run -d --name web-server -p 9090:80 nginx
```

Open `http://localhost:9090`.

## 6.4 List containers

Running containers:

```bash
docker ps
```

All containers, including stopped ones:

```bash
docker ps -a
```

Equivalent commands:

```bash
docker container ls
docker container ls -a
```

## 6.5 Stop, start and restart

```bash
docker stop my-nginx
docker start my-nginx
docker restart my-nginx
```

Pause and unpause:

```bash
docker pause my-nginx
docker unpause my-nginx
```

## 6.6 Remove containers

Stop and remove:

```bash
docker stop my-nginx
docker rm my-nginx
```

Force-remove a running container:

```bash
docker rm -f my-nginx
```

Remove stopped containers:

```bash
docker container prune
```

Removing a container does not automatically remove the image it came from. Named volumes are also not normally removed when a container is removed.

## 6.7 Container lifecycle commands

| Command | Action |
|---|---|
| `docker create` | Create a container without starting it |
| `docker start` | Start an existing container |
| `docker run` | Create and start a container |
| `docker stop` | Gracefully stop a container |
| `docker kill` | Send a kill signal |
| `docker restart` | Restart a container |
| `docker rm` | Remove a container |

---

# 7. Inspect containers, read logs and execute commands

These are essential troubleshooting skills for a DevOps engineer.

## 7.1 Inspect a container

```bash
docker inspect my-nginx
```

Inspect output can include:

- Container ID and image.
- State and configuration.
- Network settings and IP addresses.
- Mount points.
- Environment variables.
- Port bindings.

Retrieve the container IP address on a bridge network:

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my-nginx
```

## 7.2 Read logs

```bash
docker logs my-nginx
```

Last 20 lines:

```bash
docker logs --tail 20 my-nginx
```

Follow logs live:

```bash
docker logs -f my-nginx
```

Show timestamps:

```bash
docker logs -t my-nginx
```

Combine options:

```bash
docker logs -f --tail 50 my-nginx
```

Docker logs normally show the container process's captured standard output and standard error. Applications that write only to internal log files may require a different logging approach.

## 7.3 Execute a shell inside a running container

```bash
docker exec -it my-nginx bash
```

Options:

| Option | Meaning |
|---|---|
| `docker exec` | Execute a command in a running container |
| `-i` | Keep standard input open |
| `-t` | Allocate a terminal |
| `my-nginx` | Container name |
| `bash` | Shell to run |

Inside the container:

```bash
ls
pwd
ps aux
cat /etc/os-release
```

Exit:

```bash
exit
```

If Bash is unavailable, use:

```bash
docker exec -it my-nginx sh
```

Execute one command without opening an interactive shell:

```bash
docker exec my-nginx ls /usr/share/nginx/html
```

**Important:** `docker exec` operates on a running container. It does not start a stopped container.

---

# 8. Docker networking

## 8.1 What is Docker networking?

Docker networking allows containers to communicate with one another, the host and external systems.

Consider an application with:

- Frontend.
- Backend API.
- Database.

The frontend sends requests to the backend. The backend communicates with the database. Docker networking provides the connectivity for this architecture.

## 8.2 Common network drivers

| Driver | Explanation |
|---|---|
| Bridge | Connects containers on one Docker host |
| Host | Shares the host network namespace |
| None | Disables normal external container networking |
| Overlay | Connects containers across multiple Docker hosts in supported orchestrated environments |
| Macvlan | Gives containers MAC addresses on a physical network |

For this lesson, focus on bridge networks.

## 8.3 List networks

```bash
docker network ls
```

## 8.4 Create a network

```bash
docker network create my-network
```

## 8.5 Run containers on the network

```bash
docker run -d \
  --name web1 \
  --network my-network \
  nginx
```

```bash
docker run -d \
  --name web2 \
  --network my-network \
  nginx
```

Containers on a user-defined bridge network can resolve one another by container name.

Check name resolution:

```bash
docker run --rm \
  --network my-network \
  busybox nslookup web2
```

Test HTTP communication:

```bash
docker run --rm \
  --network my-network \
  curlimages/curl:latest \
  http://web2
```

## 8.6 Inspect and remove networks

```bash
docker network inspect my-network
docker network rm my-network
```

A network normally cannot be removed while containers are still connected to it.

---

# 9. Docker volumes and persistent storage

## 9.1 Why do we need volumes?

Imagine running a database in a container. You save customer records and then remove the container.

Data stored only in the container's writable layer is removed with the container. Database data must therefore be stored persistently.

Docker volumes provide storage managed by Docker and can be mounted into containers.

## 9.2 Create and list a volume

```bash
docker volume create my-volume
docker volume ls
```

Inspect it:

```bash
docker volume inspect my-volume
```

## 9.3 Attach a volume to a container

Run Ubuntu:

```bash
docker run -it \
  --name ubuntu-data \
  -v my-volume:/data \
  ubuntu bash
```

Inside the container:

```bash
echo "Welcome to FOMA Docker Training" > /data/message.txt
cat /data/message.txt
exit
```

Remove the container:

```bash
docker rm ubuntu-data
```

Create another container using the same volume:

```bash
docker run -it \
  --name ubuntu-test \
  -v my-volume:/data \
  ubuntu bash
```

Inside:

```bash
cat /data/message.txt
```

The file remains because it was stored in the volume, not only in the first container's writable layer.

## 9.4 Bind mounts versus volumes

| Feature | Volume | Bind mount |
|---|---|---|
| Location | Managed by Docker | Explicit host path |
| Management | Docker-managed | User-managed |
| Common use | Persistent application data | Development files |
| Host path | Docker chooses location | User specifies location |

Example bind mount:

```bash
docker run -d \
  --name nginx-dev \
  -p 8080:80 \
  -v "$(pwd)/website:/usr/share/nginx/html" \
  nginx
```

This maps the local `website` directory to Nginx's document root.

## 9.5 Remove volumes

```bash
docker volume rm my-volume
```

Remove unused volumes:

```bash
docker volume prune
```

**Warning:** Removing a volume can permanently delete its data. Confirm that the data is no longer needed before deleting it.

---

# 10. Dockerfile: build your own image

## 10.1 What is a Dockerfile?

A Dockerfile is a text file containing instructions used to build a Docker image.

It can define:

- Base image.
- Working directory.
- Application files.
- Dependencies.
- Environment variables.
- Documented ports.
- Default startup command.

## 10.2 Create a project

```bash
mkdir foma-docker-app
cd foma-docker-app
```

Create an HTML page:

```bash
nano index.html
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <title>FOMA Docker Training</title>
</head>
<body>
    <h1>Welcome to FOMA!</h1>
    <p>Learning Docker from Zero to Hero.</p>
</body>
</html>
```

## 10.3 Create a Dockerfile

```bash
nano Dockerfile
```

Add:

```dockerfile
FROM nginx:alpine

WORKDIR /usr/share/nginx/html

COPY index.html .

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

## 10.4 Understand Dockerfile instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Select base image |
| `WORKDIR` | Set working directory |
| `COPY` | Copy files from build context |
| `ADD` | Copy files with additional features, such as local archive extraction |
| `RUN` | Execute commands during image build |
| `ENV` | Set environment variables |
| `EXPOSE` | Document a container port |
| `CMD` | Set default startup command |
| `ENTRYPOINT` | Configure the main executable |
| `ARG` | Define build-time variables |
| `USER` | Set the user for subsequent instructions and runtime |
| `LABEL` | Add image metadata |

### RUN versus CMD

`RUN` executes during image building.

`CMD` defines the default command when the container starts.

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl

CMD ["sleep", "infinity"]
```

## 10.5 Build an image

Run from the directory containing the Dockerfile:

```bash
docker build -t foma-web:v1 .
```

Explanation:

- `docker build`: build an image.
- `-t`: assign a name and tag.
- `foma-web`: image name.
- `v1`: image tag.
- `.`: current directory is the build context.

List images:

```bash
docker images
```

## 10.6 Run the custom image

```bash
docker run -d \
  --name foma-website \
  -p 8080:80 \
  foma-web:v1
```

Open:

```text
http://localhost:8080
```

The browser should display the FOMA welcome page.

## 10.7 Build a new version

After changing `index.html`, rebuild:

```bash
docker build -t foma-web:v2 .
```

Replace the existing container:

```bash
docker rm -f foma-website

docker run -d \
  --name foma-website \
  -p 8080:80 \
  foma-web:v2
```

An existing image does not automatically update when source files change. Rebuild and recreate the container to use the new image.

---

# 11. Docker Compose

## 11.1 What is Docker Compose?

Docker Compose is a tool for defining and managing multi-container applications through a YAML file.

Imagine a project containing:

- Frontend.
- Backend API.
- Database.
- Redis cache.

Starting and configuring every container manually requires remembering names, ports, networks, environment variables and volumes.

Compose describes the application services and their configuration in one file, commonly `compose.yaml`.

## 11.2 Check Compose

```bash
docker compose version
```

Modern Docker installations commonly include the Compose plugin. The recommended command syntax is `docker compose`.

## 11.3 Create a Compose project

```bash
mkdir foma-compose
cd foma-compose
nano compose.yaml
```

Add:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    networks:
      - foma-network

  database:
    image: postgres:16
    environment:
      POSTGRES_DB: foma
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: change-this-password
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - foma-network

volumes:
  postgres-data:

networks:
  foma-network:
    driver: bridge
```

**Security note:** This is a classroom example only. Do not commit real credentials to Git. For real deployments, use appropriate secrets management and secure configuration. The example password must be replaced before any non-lab use.

## 11.4 Understand the file

- `services`: defines the application services/containers.
- `image`: image used by a service.
- `ports`: publishes host and container ports.
- `environment`: configures environment variables.
- `volumes`: mounts persistent storage.
- `networks`: connects services to a network.

Services on the same Compose network can reach one another using service names. For example, an application service can use `database` as the PostgreSQL hostname.

## 11.5 Start all services

```bash
docker compose up -d
```

Compose reads the YAML file, pulls images when needed, creates the network and volume, creates containers and starts the services.

Check status:

```bash
docker compose ps
```

Read logs:

```bash
docker compose logs
docker compose logs -f
docker compose logs database
```

Execute a command in a service:

```bash
docker compose exec database bash
```

Connect to PostgreSQL:

```bash
docker compose exec database psql -U admin -d foma
```

Inside PostgreSQL:

```sql
\l
\q
```

## 11.6 Stop and remove services

Stop services without removing them:

```bash
docker compose stop
```

Start existing services:

```bash
docker compose start
```

Restart:

```bash
docker compose restart
```

Remove containers and project network:

```bash
docker compose down
```

Remove containers, network and project-managed named volumes:

```bash
docker compose down -v
```

**Warning:** `down -v` can delete database data stored in named volumes. Use it only when that data is disposable or backed up.

## 11.7 Compose command reference

| Command | Purpose |
|---|---|
| `docker compose up` | Create and start services |
| `docker compose up -d` | Start in background |
| `docker compose down` | Remove containers and project network |
| `docker compose ps` | List project services |
| `docker compose logs` | Display logs |
| `docker compose logs -f` | Follow logs |
| `docker compose exec` | Execute a command in a service |
| `docker compose build` | Build service images |
| `docker compose pull` | Pull service images |
| `docker compose restart` | Restart services |
| `docker compose stop` | Stop services |
| `docker compose down -v` | Also remove project-managed named volumes |

---

# 12. Multi-container application architecture

Modern applications commonly consist of several independent components.

An e-commerce platform might contain:

| Component | Responsibility |
|---|---|
| Frontend | User interface |
| Backend | API and business logic |
| Database | Persistent application data |
| Redis | Cache and temporary data |
| Nginx | Reverse proxy |

The frontend sends requests to the backend. The backend communicates with the database and cache.

Docker networking allows these components to communicate. Compose can define and start them together.

For example, a backend service can connect to PostgreSQL using the Compose service hostname:

```text
database
```

Using service names is preferable to relying on container IP addresses that can change.

Benefits of multi-container architecture include:

- Independent deployment.
- Separation of responsibilities.
- Easier maintenance.
- Independent scaling.
- Easier troubleshooting.
- Support for different technology stacks.

---

# 13. Supervisor and background processes

## 13.1 What is Supervisor?

Supervisor is a process-control system for Unix-like operating systems. It can start, monitor and restart configured processes.

Other process managers include:

- systemd.
- PM2.
- Cron, for scheduled tasks.
- Application-specific worker managers.

In traditional server administration, an administrator might use Supervisor to manage a web application and background workers.

## 13.2 How does Docker manage processes?

A container normally has one primary application process. This process runs as PID 1 inside the container's process namespace.

For example:

```dockerfile
CMD ["node", "server.js"]
```

When the main process exits, the container normally stops.

Docker does not automatically restart every child process inside a container. Docker manages the container lifecycle.

## 13.3 Docker restart policies

A restart policy can be configured:

```bash
docker run -d \
  --name my-app \
  --restart unless-stopped \
  my-app:v1
```

Common policies:

| Policy | Explanation |
|---|---|
| `no` | Do not automatically restart |
| `always` | Always attempt to restart |
| `on-failure` | Restart after a failure exit |
| `unless-stopped` | Restart unless explicitly stopped |

Restart policies are not a replacement for application health checks or process supervision inside a container.

## 13.4 Should Supervisor run inside a container?

Not necessarily.

Suppose an application needs:

- Nginx.
- PHP-FPM.
- Redis.
- A background worker.

A common container architecture uses separate containers for Nginx, PHP-FPM, Redis and the worker. Each container has its own main responsibility and lifecycle.

There are legitimate cases where Supervisor or another process manager is useful inside a container to manage multiple tightly coupled processes. However, splitting independently deployable services is usually easier to operate.

**Teaching principle:** One main responsibility per container is a design guideline, not an absolute technical rule.

---

# 14. Docker troubleshooting

A DevOps engineer must know how to investigate failures.

## 14.1 Container is not running

```bash
docker ps -a
docker inspect my-container
docker logs my-container
```

Check the state, exit code, configuration and logs.

## 14.2 Port is already allocated

Example:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Another application or container is already using host port 8080.

Use another host port:

```bash
docker run -d -p 8081:80 nginx
```

## 14.3 Container exits immediately

```bash
docker ps -a
docker logs container-name
```

A container stops when its main process exits.

For example:

```bash
docker run ubuntu
```

The Ubuntu image does not automatically start a permanent service.

Run an interactive shell:

```bash
docker run -it ubuntu bash
```

## 14.4 Containers cannot communicate

```bash
docker network ls
docker network inspect my-network
```

Check whether both containers are on the intended network and whether the service is listening on the expected port.

## 14.5 Database data is missing

```bash
docker volume ls
docker volume inspect postgres-data
```

Check that the database's data directory is mounted to persistent storage.

---

# 15. Docker best practices

1. Use trusted images from reliable publishers.
2. Prefer specific, maintained image tags.
3. Use lightweight base images where appropriate.
4. Avoid running applications as root unnecessarily.
5. Never commit secrets or passwords in Dockerfiles or source control.
6. Use volumes for persistent application data.
7. Use dedicated networks for application services.
8. Monitor and investigate container logs.
9. Scan and update images regularly.
10. Use `.dockerignore` to exclude unnecessary build-context files.
11. Use multi-stage builds where appropriate.
12. Configure suitable CPU and memory limits.
13. Use health checks where appropriate.
14. Separate unrelated application responsibilities where practical.

Example `.dockerignore`:

```text
.git
node_modules
.env
*.log
coverage
```

---

# 16. Practical classroom labs

Students should execute these labs themselves. Do not simply copy and paste without understanding each command.

## Lab 1 — Docker fundamentals

**Objective:** Understand images and containers.

Tasks:

1. Pull the Nginx image.
2. List local images.
3. Run an Nginx container named `foma-nginx`.
4. Publish host port 8080 to container port 80.
5. Open the website in a browser.
6. Stop the container.
7. Start it again.
8. Remove the container.
9. Remove the image.

Commands:

```bash
docker pull nginx
docker images
docker run -d --name foma-nginx -p 8080:80 nginx
docker ps
docker stop foma-nginx
docker start foma-nginx
docker rm -f foma-nginx
docker rmi nginx
```

## Lab 2 — Container troubleshooting

**Objective:** Inspect and troubleshoot a running container.

Tasks:

1. Start an Nginx container.
2. Inspect the container.
3. Display its logs.
4. Follow logs in real time.
5. Enter the container.
6. List its files.
7. Check running processes.
8. Exit the container.

Commands:

```bash
docker run -d --name foma-web nginx
docker inspect foma-web
docker logs foma-web
docker logs -f foma-web
docker exec -it foma-web bash
ls
ps aux
exit
```

## Lab 3 — Networking

**Objective:** Make two containers communicate.

Tasks:

1. Create a network named `foma-net`.
2. Start two Nginx containers on that network.
3. Inspect the network.
4. Resolve the hostname of the second container.
5. Test HTTP communication.
6. Remove the containers and network.

Commands:

```bash
docker network create foma-net

docker run -d --name web1 --network foma-net nginx
docker run -d --name web2 --network foma-net nginx

docker network inspect foma-net

docker run --rm --network foma-net \
  curlimages/curl:latest http://web2
```

## Lab 4 — Persistent storage

**Objective:** Understand Docker volumes.

Tasks:

1. Create a volume.
2. Attach it to an Ubuntu container.
3. Create a text file inside the volume.
4. Remove the container.
5. Create another container.
6. Mount the same volume.
7. Retrieve the original file.

Commands:

```bash
docker volume create foma-data

docker run -it --name first \
  -v foma-data:/data ubuntu bash
```

Inside:

```bash
echo "Docker Persistence Lab" > /data/test.txt
exit
```

Continue:

```bash
docker rm first

docker run -it --name second \
  -v foma-data:/data ubuntu bash

cat /data/test.txt
```

## Lab 5 — Build a custom image

**Objective:** Build and run a custom image.

Tasks:

1. Create an HTML website.
2. Write a Dockerfile.
3. Build `foma-web:v1`.
4. Run a container.
5. Access the website.
6. Modify the HTML page.
7. Build `foma-web:v2`.
8. Replace the old container with the new version.

Commands:

```bash
docker build -t foma-web:v1 .

docker run -d \
  --name foma-website \
  -p 8080:80 \
  foma-web:v1

docker build -t foma-web:v2 .

docker rm -f foma-website

docker run -d \
  --name foma-website \
  -p 8080:80 \
  foma-web:v2
```

## Lab 6 — Docker Compose

**Objective:** Deploy multiple services through one YAML file.

Tasks:

1. Create a Compose project.
2. Define an Nginx service.
3. Define a PostgreSQL service.
4. Configure a network.
5. Configure a persistent volume.
6. Start all services.
7. Inspect service status.
8. Read service logs.
9. Connect to PostgreSQL.
10. Stop and remove the application.

Main commands:

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose exec database bash
docker compose down
```

---

# 17. Docker command cheat sheet

| Task | Command |
|---|---|
| Check Docker version | `docker version` |
| Check Docker service | `sudo systemctl status docker` |
| Download image | `docker pull nginx` |
| List images | `docker images` |
| Delete image | `docker rmi nginx` |
| Run container | `docker run nginx` |
| Run in background | `docker run -d nginx` |
| Run with name | `docker run --name web nginx` |
| Map ports | `docker run -p 8080:80 nginx` |
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| Stop container | `docker stop web` |
| Start container | `docker start web` |
| Restart container | `docker restart web` |
| Delete container | `docker rm web` |
| Inspect container | `docker inspect web` |
| View logs | `docker logs web` |
| Follow logs | `docker logs -f web` |
| Enter container | `docker exec -it web sh` |
| List networks | `docker network ls` |
| Create network | `docker network create net1` |
| List volumes | `docker volume ls` |
| Create volume | `docker volume create data1` |
| Build image | `docker build -t app:v1 .` |
| Start Compose | `docker compose up -d` |
| Stop Compose | `docker compose down` |
| Clean stopped containers | `docker container prune` |
| Clean dangling images | `docker image prune` |

---

# 18. Knowledge assessment

Answer these questions after completing the practical labs.

1. What is Docker?
2. What is the main architectural difference between a virtual machine and a container?
3. Why are containers generally lightweight?
4. What is a Docker image?
5. What is a Docker container?
6. What happens when you execute `docker run nginx`?
7. What is the Docker daemon responsible for?
8. What does detached mode mean?
9. Explain the port mapping `8080:80`.
10. What is the difference between `docker stop` and `docker rm`?
11. Which command displays container logs?
12. What is the purpose of `docker exec -it`?
13. Why do we create user-defined Docker networks?
14. What is a Docker volume?
15. What is the difference between a volume and a bind mount?
16. What is a Dockerfile?
17. Explain the difference between `RUN` and `CMD`.
18. What is Docker Compose?
19. How do containers communicate in a Compose network?
20. What happens when the main process inside a container exits?

## Instructor answer guide

1. A platform for building, distributing and running applications in containers.
2. VMs run separate guest operating systems; containers normally share the host kernel.
3. They do not each require a complete guest OS.
4. A read-only template used to create containers.
5. An instance created from an image.
6. Docker checks/pulls the image, creates a container and starts its main process.
7. Manages Docker objects and engine operations.
8. Runs the container in the background.
9. Host port 8080 forwards to container port 80.
10. Stop stops the process; remove deletes the container object.
11. `docker logs`.
12. Runs a command interactively inside a running container.
13. To provide connectivity and DNS-based service discovery between containers.
14. Docker-managed persistent storage.
15. Volumes are Docker-managed; bind mounts use a specified host path.
16. A file of instructions used to build an image.
17. RUN executes during build; CMD sets a default runtime command.
18. A tool for defining and managing multi-container applications using YAML.
19. Using service names on a shared Compose network.
20. The container normally stops.

---

# 19. Instructor's closing remarks

Docker is more than a tool for starting containers. It is an important part of modern software delivery.

A developer writes code. Docker packages the application. Docker Compose coordinates multiple services. CI/CD automates builds and deployments. Kubernetes can orchestrate containers across a cluster.

Do not simply memorize Docker commands. Understand what happens behind every command.

When you execute `docker run`, know what Docker is doing. When a container crashes, investigate it. When data disappears, understand why volumes matter. When applications need to communicate, understand networking.

**A good DevOps engineer does not just run commands. A good DevOps engineer understands the infrastructure behind those commands.**

---

## FOMA — Foundation of Mastering Automation

**DevOps from Zero to Hero**

*Learn. Practice. Automate. Deploy.*

Instructor: William Foma  
Website: https://www.foma.life

#foma.life
