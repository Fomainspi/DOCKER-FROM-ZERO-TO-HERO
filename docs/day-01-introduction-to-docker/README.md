# Day 01 — Introduction to Docker and Containerization

**Course:** Docker From Zero to Hero — Complete Practical Course  
**Institution:** Foundation of Mastering Automation (FOMA)  
**Instructor:** William Foma  
**Website:** https://www.foma.life  
**Level:** Beginner  
**Duration:** 1 training day  
**Learning approach:** Concept first, then guided terminal practice

---

## 1. Lesson overview

Today we will understand the problem Docker solves before learning its commands. We will explore containerization, compare containers with virtual machines, identify the major Docker components and run our first containers.

### Learning objectives

By the end of this lesson, you should be able to:

1. Explain Docker and containerization in your own words.
2. Describe why application environments can behave differently.
3. Compare containers and virtual machines.
4. Distinguish an image from a container.
5. Identify the Docker client, daemon, Engine, containerd and registry.
6. Explain the basic workflow behind a Docker run command.
7. Inspect your Linux environment.
8. Run the Hello World container.
9. Start an Nginx web server in a container and access it from a browser.
10. Diagnose basic Docker installation, daemon, permission and port errors.

### Prerequisites

- A computer with administrator access.
- Ubuntu 22.04 or a supported later Ubuntu release, physical or virtual.
- A terminal and a text editor.
- Internet access to download container images.
- Basic familiarity with Linux commands is helpful, but not mandatory.

Docker installation is covered in detail on Day 2. If Docker is not installed yet, complete the environment-inspection exercises today and return to the container labs after Day 2.

---

## 2. The problem Docker solves

Imagine that you develop a Java Spring Boot application on your laptop. It works correctly. You send it to a colleague, but it fails. You deploy it to a test server and it fails again.

The application may depend on:

- A particular operating system or system library.
- A specific Java runtime version.
- Particular application libraries.
- Environment variables and configuration files.
- A database or another service.
- A specific network port.

The development laptop, test server and production server may not have the same dependencies or configuration. The application can therefore behave differently in each environment.

This is commonly summarized as: “It works on my machine.”

### Traditional deployment

In a traditional deployment, engineers may manually install the operating system packages, language runtime, application dependencies, database client, configuration and monitoring agents on each server.

This can work, but it creates operational challenges:

- Environment drift between servers.
- Time-consuming setup and upgrades.
- Difficult rollback when dependencies change.
- Conflicts between applications requiring different versions.
- Inconsistent developer, test and production environments.

### The Docker approach

Docker lets a team package application code and the dependencies needed to run it into an image. The image can be stored in a registry and used to create containers in different environments.

The goal is repeatable packaging and deployment. The host still needs a compatible container runtime and operating-system kernel, and environment-specific configuration, secrets, storage and networking must still be handled correctly.

### Analogy: standardized shipping containers

Before standardized shipping containers, goods were packed in many shapes and sizes. Loading, unloading and transferring cargo between ships, trains and trucks was difficult.

Standardized shipping containers made transport predictable.

Docker applies a similar idea to software: package an application into a standard unit that can be stored, transferred and run by a compatible container platform.

**Remember:** Docker does not magically make every application compatible with every operating system. It standardizes the application packaging and execution model.

---

## 3. What is Docker?

Docker is a platform and ecosystem for building, distributing and running applications using containers.

Developers and operations teams use Docker to:

- Build application images.
- Run and manage containers.
- Connect services using container networks.
- Persist data using volumes and mounts.
- Distribute images through registries.
- Define multi-container applications using Docker Compose.
- Integrate container builds into CI/CD pipelines.

### Essential vocabulary

| Term | Meaning |
|---|---|
| Dockerfile | Text file containing instructions to build an image |
| Image | Packaged, read-only template used to create containers |
| Container | An isolated process environment created from an image |
| Registry | Service that stores and distributes images |
| Docker Hub | A widely used hosted image registry |
| Docker Engine | Docker's core containerization product, including its daemon and API |
| Docker CLI | Command-line client used to send requests to Docker |
| Docker Compose | Tool for defining and managing multi-container applications |
| Volume | Docker-managed persistent data storage |
| Network | Mechanism for container connectivity |

### Image versus container

Use the blueprint analogy:

- An image is like a blueprint or recipe.
- A container is an instance created from that blueprint.

One image can be used to create many containers. Each container has its own writable container layer, process state and runtime configuration, while image layers can be shared.

A container is not the same thing as an image, and a container does not automatically preserve its writable data after it is removed. Important data should be stored in a volume or another persistent storage system.

---

## 4. What is containerization?

Containerization is the practice of packaging an application and its required runtime dependencies into an image, then running it as an isolated container.

On Linux, containers use operating-system features to isolate processes and control resources. They do not normally boot a separate guest operating system.

Important Linux technologies include:

### Namespaces

Namespaces provide isolation views for resources such as:

- Process IDs.
- Network interfaces and routing tables.
- Mount points.
- Hostname and domain name.
- Inter-process communication.
- User and group IDs.

### Control groups (cgroups)

Control groups account for and control resource use, including:

- CPU.
- Memory.
- Block I/O.
- Process counts.

### Layered filesystems

Container images are built from layers. Layers can be reused between images, which helps reduce duplicated storage and can speed up builds and downloads.

### Simplified architecture

    Physical server or cloud virtual machine
                    |
             Host operating system
                    |
             Docker Engine / daemon
                    |
          Container runtime components
             /         |         \
        Container 1 Container 2 Container 3
          App A       App B       App C
             \         |         /
                 Host kernel

Containers share the host kernel. They have isolated process and resource views, but they are not separate virtual machines.

---

## 5. Containers versus virtual machines

Both technologies help isolate workloads, but they work differently.

### Virtual machine architecture

A typical virtual machine environment contains:

1. Physical hardware or a cloud host.
2. A hypervisor.
3. One or more virtual machines.
4. A guest operating system inside each VM.
5. Applications and their dependencies.

Each VM has its own guest operating system kernel.

### Container architecture

A typical Linux container environment contains:

1. Physical hardware or a virtual machine.
2. A host operating system and kernel.
3. A container runtime.
4. Isolated application processes and their dependencies.

Containers share the host kernel.

### Comparison

| Feature | Virtual machine | Container |
|---|---|---|
| Isolation model | Hardware virtualization | Operating-system-level isolation |
| Guest OS | Normally has its own guest OS | Shares host kernel |
| Startup | Usually slower | Usually faster |
| Resource footprint | Usually higher | Usually lower |
| Packaging | VM image | Container image |
| Kernel | Guest kernel per VM | Host kernel shared |
| Typical use | Different OS environments, strong VM boundaries | Packaging and running application services |

Neither technology makes the other obsolete. Containers commonly run inside virtual machines in cloud environments and enterprise data centers.

### Important platform note

Linux containers require a compatible Linux kernel. Docker Desktop on Windows and macOS uses a Linux virtual machine or another supported virtualization layer to provide the Linux environment for Linux containers.

---

## 6. Docker architecture and components

A common Docker workflow uses a client-server architecture.

### Docker CLI / client

The CLI is the command-line tool that users interact with.

Example:

~~~bash
docker run hello-world
~~~

The CLI sends a request to the Docker daemon through the Docker API.

### Docker daemon

The daemon process is commonly named dockerd. It listens for Docker API requests and manages Docker objects such as images, containers, networks and volumes.

### Docker Engine

Docker Engine is Docker's core containerization product. It includes the daemon, API and CLI components.

### containerd and runc

Docker Engine uses lower-level runtime components. containerd manages container lifecycle operations. A low-level runtime such as runc is commonly used to create and run containers according to the OCI runtime specification.

The exact implementation details can vary by Docker Engine version and platform.

### Registry

A registry stores and distributes container images. Examples include:

- Docker Hub.
- Amazon Elastic Container Registry (ECR).
- GitHub Container Registry (GHCR).
- Private company registries.

### What happens when you run an image?

When you execute:

~~~bash
docker run hello-world
~~~

A simplified sequence is:

1. The CLI receives the command.
2. The CLI sends a request to the Docker daemon.
3. Docker checks whether the requested image exists locally.
4. If it is missing, Docker pulls it from a configured registry.
5. Docker prepares a container from the image.
6. The runtime creates and starts the container process.
7. The program runs and prints its message.
8. The process exits, so the container stops.

The container may still appear in the list of all containers even though it has exited.

### Architecture flow

    User
     |
     v
    Docker CLI
     |
     | Docker API request
     v
    Docker daemon (dockerd)
     |
     +------ Image store / Registry
     |
     +------ containerd
                  |
                  v
                runc
                  |
                  v
             Container process

---

## 7. Why organizations use Docker

Consider a company with several developers, test environments, staging servers and production servers.

Without standardized application packaging, every environment can accumulate different dependencies and configuration.

With Docker, a team can build an image once, test it and promote that same image through environments. Configuration and secrets are injected separately for each environment.

    Developer source code
             |
             v
       Build image
             |
             v
       Test the image
             |
             v
       Image registry
          /   |   \
         v    v    v
       Dev   QA  Production

### Benefits

1. **Consistency:** The same image can be promoted through environments.
2. **Portability:** Images can be transferred between compatible container platforms.
3. **Efficiency:** Containers usually avoid the overhead of a separate guest OS per application.
4. **Automation:** Container builds and deployments fit CI/CD workflows.
5. **Isolation:** Processes and resources can be isolated from other workloads.
6. **Scalability:** Multiple instances can be created when the application architecture supports it.
7. **Repeatability:** Teams can recreate an environment from versioned image and configuration definitions.

### Where Docker is used

- Local development environments.
- Automated testing.
- Microservices.
- Web applications and APIs.
- Databases for development and testing.
- CI/CD build agents.
- Cloud deployments.
- Kubernetes workloads.

---

## 8. Prepare and inspect the Ubuntu environment

Open a terminal. Run each command and read the explanation before continuing.

### Step 1 — Identify the operating system

~~~bash
cat /etc/os-release
~~~

Explanation:

- cat prints a file's contents.
- /etc/os-release contains Linux distribution identification details.

Example output:

~~~text
NAME="Ubuntu"
VERSION="22.04.5 LTS (Jammy Jellyfish)"
ID=ubuntu
VERSION_ID="22.04"
~~~

Your release may be different.

### Step 2 — Check the kernel

~~~bash
uname -r
~~~

This prints the running kernel release. Containers share the host kernel, so kernel compatibility matters.

### Step 3 — Inspect CPU information

~~~bash
lscpu
~~~

This displays CPU architecture, core and processor details.

### Step 4 — Inspect memory

~~~bash
free -h
~~~

The -h option formats memory values in readable units.

### Step 5 — Check available disk space

~~~bash
df -h
~~~

This reports mounted filesystems and available space. Docker images and container writable layers consume disk space.

### Step 6 — Check whether Docker CLI is installed

~~~bash
docker --version
~~~

If Docker is installed, this prints the CLI version. If the command is not found, Docker may not be installed or may not be in the shell PATH. Installation is covered on Day 2.

---

## 9. Practical Lab 1 — Run the Hello World container

**Objective:** Verify that the Docker client can communicate with the daemon and run a container.

If Docker is installed and the daemon is available, run:

~~~bash
sudo docker run hello-world
~~~

Explanation:

| Part | Meaning |
|---|---|
| sudo | Runs the command with elevated privileges |
| docker | Calls the Docker CLI |
| run | Creates and starts a container |
| hello-world | Image used to create the container |

Expected result includes a message beginning:

~~~text
Hello from Docker!
This message shows that your installation appears to be working correctly.
~~~

### What happened?

1. Docker looked for the image locally.
2. It downloaded the image if it was not present.
3. It created a container.
4. The container ran a small program.
5. The program printed a message and exited.

### Verify the container

~~~bash
sudo docker ps
~~~

This shows running containers. The Hello World container has already exited, so it may not appear.

Now run:

~~~bash
sudo docker ps -a
~~~

The -a option includes stopped containers. Find the Hello World container and inspect its status.

### View downloaded images

~~~bash
sudo docker images
~~~

This lists images stored locally.

---

## 10. Practical Lab 2 — Run an Nginx web server

**Objective:** Launch a web server without installing Nginx directly on the Ubuntu host.

### Step 1 — Start Nginx

~~~bash
sudo docker run -d --name foma-nginx -p 8080:80 nginx:stable
~~~

Explanation:

| Option | Meaning |
|---|---|
| run | Create and start a container |
| -d | Detached mode; run in the background |
| --name foma-nginx | Give the container a readable name |
| -p 8080:80 | Publish host port 8080 to container port 80 |
| nginx:stable | Use the stable Nginx image tag |

The port mapping format is HOST_PORT:CONTAINER_PORT.

### Step 2 — Verify the container

~~~bash
sudo docker ps
~~~

Look for the foma-nginx container and its port mapping.

### Step 3 — Test using curl

~~~bash
curl http://localhost:8080
~~~

Expected result: HTML content for the default Nginx welcome page.

### Step 4 — Open in a browser

On the same machine, open:

http://localhost:8080

You should see the Nginx welcome page.

If you are using a remote Ubuntu VM, localhost in your laptop browser refers to your laptop, not the VM. Use the VM's reachable IP address and ensure the relevant network and firewall rules permit access.

### Step 5 — Inspect the logs

~~~bash
sudo docker logs foma-nginx
~~~

This displays the container's standard output and error streams. Nginx access and error logs may be routed to these streams in the official image.

### Step 6 — Inspect the container configuration

~~~bash
sudo docker inspect foma-nginx
~~~

This displays detailed metadata, including configuration, networking, mounts and state. The output is long; later lessons will show how to filter it.

### Step 7 — Stop the container

~~~bash
sudo docker stop foma-nginx
~~~

This asks the container's main process to stop gracefully, subject to the configured timeout.

### Step 8 — Start it again

~~~bash
sudo docker start foma-nginx
~~~

The existing container is restarted. Docker does not create a new container in this step.

### Step 9 — Remove the lab container

When you have finished the exercise:

~~~bash
sudo docker rm -f foma-nginx
~~~

This removes the container. It does not remove the Nginx image. Do not use this command on a container containing data you need.

---

## 11. Understand port mapping

The Nginx process listens on port 80 inside its container. The command publishes host port 8080 and forwards traffic to container port 80.

    Browser / curl
    localhost:8080
          |
          v
    Docker host port 8080
          |
          v
    Container port 80
          |
          v
    Nginx web server

The host port and container port do not have to be the same.

For example, 9090:80 means host port 9090 forwards to container port 80.

---

## 12. Common errors and troubleshooting

### Error: docker command not found

Possible cause:
- Docker CLI is not installed.
- The binary is not in PATH.

Action:
- Complete the installation lesson on Day 2.
- Confirm the installation method and CLI location.

### Error: Cannot connect to the Docker daemon

Possible cause:
- Docker Engine is not running.
- The CLI is configured to use an unavailable Docker context or endpoint.

On a typical Ubuntu Docker Engine installation using systemd:

~~~bash
sudo systemctl status docker
~~~

If the service is stopped and you have permission to manage it:

~~~bash
sudo systemctl start docker
~~~

Service management differs when using Docker Desktop or other environments.

### Error: permission denied while trying to connect to the Docker socket

Possible cause:
- The current user cannot access the Docker daemon socket.

For this introductory lab, use sudo. Day 2 explains Docker group access and its security implications. Membership in the docker group grants powerful root-equivalent control over the host; only trusted users should receive it.

### Error: port is already allocated

Possible cause:
- Another process or container already uses host port 8080.

Inspect the port:

~~~bash
sudo ss -ltnp | grep ':8080'
~~~

Choose another host port, for example:

~~~bash
sudo docker run -d --name foma-nginx-alt -p 8081:80 nginx:stable
~~~

Then test http://localhost:8081.

### Browser cannot access Nginx

Check:

~~~bash
sudo docker ps
sudo docker logs foma-nginx
sudo docker port foma-nginx
~~~

Confirm:
- The container is running.
- The port mapping is correct.
- The host firewall allows the connection.
- You are using the correct host or VM IP address.

### Image pull fails

Possible causes:
- No internet connectivity.
- Registry connectivity or DNS issue.
- Rate limit or authentication requirement.
- Incorrect image name or tag.

Check network access and the exact image reference before retrying.

---

## 13. Day 1 best practices

- Use trusted, maintained images from reputable publishers.
- Prefer explicit image tags for repeatable builds; avoid depending on a moving latest tag in production.
- Do not put passwords, tokens or private keys in Dockerfiles or images.
- Store important data in volumes or external persistent storage, not only in a container's writable layer.
- Avoid privileged containers unless there is a carefully justified requirement.
- Understand host-to-container port mappings.
- Use readable container names.
- Check logs and status before deleting a failed container.
- Treat Docker daemon access as highly privileged.
- Document the exact commands and image versions used in a lab.

---

## 14. Knowledge assessment — 12 multiple-choice questions

Choose one answer for each question. The instructor can use this list for a written quiz or convert it into an online assessment.

1. What is Docker primarily used for?
   - A. Creating programming languages
   - B. Building, distributing and running containerized applications
   - C. Replacing all operating systems
   - D. Editing spreadsheets

2. What is a Docker image?
   - A. A running process
   - B. A template used to create containers
   - C. A physical server
   - D. A network cable

3. What is a container?
   - A. An isolated execution environment created from an image
   - B. A complete physical computer
   - C. A Docker registry
   - D. A source-code editor

4. What do Linux containers normally share?
   - A. The host kernel
   - B. All application data
   - C. All passwords
   - D. The same process ID namespace

5. Which Docker component manages containers, images, networks and volumes?
   - A. Docker Hub
   - B. Docker daemon
   - C. Nginx
   - D. Maven

6. What is Docker Hub?
   - A. A Linux kernel
   - B. A container image registry
   - C. A container network
   - D. A programming framework

7. Which Linux feature provides process and resource isolation?
   - A. Namespaces and cgroups
   - B. HTML and CSS
   - C. DNS and HTTP only
   - D. Git branches

8. What does the -d option do in docker run?
   - A. Deletes an image
   - B. Runs the container in detached mode
   - C. Downloads a file from the host
   - D. Disables networking

9. What does -p 8080:80 mean?
   - A. Host port 8080 maps to container port 80
   - B. Container port 8080 maps to host port 80
   - C. Both ports are disabled
   - D. It creates two containers

10. Which command lists running containers?
    - A. docker images
    - B. docker ps
    - C. docker build
    - D. docker login

11. Which command lists running and stopped containers?
    - A. docker ps -a
    - B. docker run -a
    - C. docker images -a
    - D. docker start -a

12. Why should important application data be stored in a volume or external persistent storage?
    - A. A container's writable layer is not a reliable persistence strategy when the container is removed
    - B. Volumes make images executable
    - C. Containers cannot write files
    - D. Volumes replace the Docker daemon

### Instructor answer key

1. B
2. B
3. A
4. A
5. B
6. B
7. A
8. B
9. A
10. B
11. A
12. A

Suggested pass mark: 9 out of 12 (75%). Ask learners to explain why each correct answer is right, not merely memorize the letter.

---

## 15. Homework and practical submission

### Assignment 1 — Explain the concepts

Write short explanations in your own words:

1. What is Docker?
2. What problem does containerization solve?
3. What is the difference between an image and a container?
4. What is the difference between a container and a virtual machine?
5. What are namespaces?
6. What are cgroups?
7. What does the Docker daemon do?
8. What is a container registry?

### Assignment 2 — Linux environment report

Run the following commands and record the outputs:

~~~bash
cat /etc/os-release
uname -r
lscpu
free -h
df -h
~~~

Include your operating system version, kernel release, CPU architecture, memory and available disk space.

### Assignment 3 — Docker practical

After Docker is installed, execute:

~~~bash
sudo docker run hello-world
sudo docker run -d --name homework-nginx -p 8082:80 nginx:stable
sudo docker ps
curl http://localhost:8082
sudo docker logs homework-nginx
sudo docker stop homework-nginx
sudo docker rm homework-nginx
~~~

Explain what every command does and provide the expected or actual result.

### Assignment 4 — Architecture diagram

Draw and label the following:

- Developer.
- Docker CLI.
- Docker daemon.
- Image.
- Container.
- Registry.
- Host operating system and kernel.

Use arrows to show how a request to run an image becomes a running container.

### Submission checklist

- [ ] Linux environment report.
- [ ] Hello World output.
- [ ] Nginx browser or curl result.
- [ ] Container status and log output.
- [ ] Architecture diagram.
- [ ] Written answers to the homework questions.
- [ ] Quiz score.

Do not include passwords, access tokens, private keys or other secrets in screenshots or submissions.

---

## 16. Day 1 completion checklist

A learner is ready to proceed when they can:

- [ ] Explain Docker and containerization without reading notes.
- [ ] Explain image versus container.
- [ ] Compare containers and virtual machines.
- [ ] Identify the main Docker architecture components.
- [ ] Explain namespaces and cgroups at a high level.
- [ ] Inspect their Ubuntu environment.
- [ ] Run the Hello World container.
- [ ] Start and access an Nginx container.
- [ ] Explain host-to-container port mapping.
- [ ] Inspect logs and container status.
- [ ] Complete the quiz and homework.

---

## 17. Preview of Day 2

**Day 2 — Docker Architecture and Installation**

Next lesson topics:

1. Deep dive into Docker client-server architecture.
2. Docker Engine installation on Ubuntu 22.04.
3. Docker Desktop on Windows and macOS.
4. Installing Docker Engine using the official repository.
5. Starting and enabling the Docker service.
6. Docker users, groups and socket permissions.
7. Understanding /var/run/docker.sock.
8. Verifying the Docker installation.
9. Troubleshooting installation and daemon errors.
10. Practical installation laboratory.

---

**FOUNDATION OF MASTERING AUTOMATION (FOMA)**  
**Instructor: William Foma**  
https://www.foma.life

*From Zero to Hero. From Learning to Production.*

#FOMA #Docker #DevOps #Containerization #DockerTraining
