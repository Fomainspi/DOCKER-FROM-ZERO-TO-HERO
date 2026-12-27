# Day 2 — Docker Images, Dockerfiles, Builds and Registries

**FOMA | Docker From Zero to Hero** · Instructor: William Foma

![Docker image layers](https://docs.docker.com/get-started/images/docker-filesystems.webp)

## Learning objectives
Explain image layers and tags, write Dockerfiles, build reproducible images, optimize build context and publish an image.

## 1. Image fundamentals
An image is a read-only template assembled from layers and metadata such as default command, environment and working directory. Layers can be shared by images. A container adds a writable layer. Tags are movable labels; digests identify exact image content. Do not treat `latest` as proof of newest, tested or safe software. Use deliberate versions and consider digest pinning for production.

## 2. Image commands
```bash
docker pull nginx:1.27-alpine
docker images
docker image inspect nginx:1.27-alpine
docker image history nginx:1.27-alpine
docker image tag nginx:1.27-alpine YOUR_USER/web-demo:v1
docker image save -o nginx-image.tar nginx:1.27-alpine
docker image load -i nginx-image.tar
docker image rm nginx:1.27-alpine
```

`save` exports image layers and metadata; `load` imports them. This differs from exporting a container filesystem.

## 3. Build a custom image
```bash
mkdir -p docker-course/day2-web && cd docker-course/day2-web
cat > index.html <<'EOF'
<!doctype html><html lang="en"><head><meta charset="utf-8"><title>FOMA</title></head>
<body><h1>Hello from a custom Docker image</h1><p>FOMA Docker training lab.</p></body></html>
EOF
cat > Dockerfile <<'EOF'
FROM nginx:1.27-alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
EOF
cat > .dockerignore <<'EOF'
.git
*.log
.env
node_modules
EOF
docker build -t foma-web:1.0 .
docker run -d --name foma-web -p 8081:80 foma-web:1.0
curl http://localhost:8081
docker rm -f foma-web
```

The final dot is the build context: files made available to the builder. Keep it small and exclude credentials, Git history, dependencies and generated files through `.dockerignore`.

## 4. Dockerfile instructions

| Instruction | Meaning |
|---|---|
| FROM | Select base image/build stage |
| WORKDIR | Set working directory |
| COPY | Copy files into image or from another stage |
| ADD | Copy plus archive/URL features; prefer COPY for ordinary files |
| RUN | Execute build-time commands |
| ENV | Set image environment defaults |
| ARG | Build-time variable; not a secret store |
| EXPOSE | Document intended port; does not publish it |
| USER | Select user for later steps and default runtime |
| ENTRYPOINT | Main executable / entrypoint |
| CMD | Default command or arguments |
| HEALTHCHECK | Configure a container health check |

RUN happens at build time. CMD and ENTRYPOINT define runtime process behavior. Prefer exec form:

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

## 5. Multi-stage build
```dockerfile
FROM node:22-alpine AS build
WORKDIR /src
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.27-alpine AS runtime
COPY --from=build /src/dist /usr/share/nginx/html
EXPOSE 80
```

Adapt `/src/dist` to the real framework output directory. Multi-stage builds leave build tools out of the runtime image when they are not needed there.

## 6. BuildKit and cache
BuildKit is the modern builder. Copy dependency manifests before frequently changed source files so dependency layers can be reused. Use cache mounts for package-manager caches where appropriate. A cache is a performance optimization, not a source of truth.

```bash
DOCKER_BUILDKIT=1 docker build --progress=plain -t foma-web:2.0 .
```

Never pass credentials through ordinary ARG or ENV. Use BuildKit secret mounts for build-only secrets.

## 7. Push to Docker Hub
```bash
docker login
docker tag foma-web:1.0 YOUR_USER/foma-web:1.0
docker push YOUR_USER/foma-web:1.0
docker pull YOUR_USER/foma-web:1.0
docker run --rm -p 8082:80 YOUR_USER/foma-web:1.0
```

Use access tokens where supported. Never commit credentials. For production, use controlled private registries, immutable release tags, least-privilege permissions and scanning.

## Troubleshooting
- File not found: check current directory, Dockerfile name and build context.
- Unexpected cache: inspect instruction order; use `--no-cache` only to diagnose.
- Large image: inspect `docker history`, reduce context and use multi-stage builds.
- Push denied: verify registry namespace, identity, token scope and repository permissions.
- Architecture mismatch: inspect target platform and dependency support.

## Practical lab
Build a custom Nginx image, serve a custom page, tag it, push it to a Docker Hub repository, pull it on a clean environment and verify the page.

## Knowledge check
1. What is an image layer?
2. What is the difference between a tag and digest?
3. What does build context mean?
4. Why use .dockerignore?
5. Explain RUN versus CMD.
6. Explain ENTRYPOINT versus CMD.
7. What does EXPOSE do?
8. Why use multi-stage builds?
9. Why should ARG not carry secrets?
10. What does docker image save do?

## Homework
Build a small static website image, document the Dockerfile line by line, compare image sizes before and after optimization, and publish a versioned image.

## References
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Build cache](https://docs.docker.com/build/cache/)
- [Docker Hub](https://hub.docker.com/)

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
