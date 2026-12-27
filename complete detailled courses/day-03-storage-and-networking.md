# Day 3 — Docker Storage, Volumes, Bind Mounts and Networking

**FOMA | Docker From Zero to Hero** · Instructor: William Foma

![Docker mount types](https://docs.docker.com/engine/storage/images/types-of-mounts.png)

## Learning objectives
Choose persistent storage, mount host files safely, explain Docker network drivers and connect containers without exposing databases publicly.

## 1. Container storage model
Writes made inside a container normally go into its writable layer. That layer is coupled to the container lifecycle and is not suitable for data that must outlive a replaceable container. Put persistent state in a named volume or deliberate bind mount.

## 2. Named volumes
Docker manages the location and lifecycle of named volumes. They are common for database data and application state.

```bash
docker volume create db-data
docker volume ls
docker volume inspect db-data
docker run -d --name db-lab \
  -e MYSQL_ROOT_PASSWORD='lab-only-password' \
  -e MYSQL_DATABASE=training \
  -v db-data:/var/lib/mysql mysql:8.4
docker logs db-lab
docker stop db-lab
docker rm db-lab
# Recreate with the same volume to demonstrate persistence:
docker run -d --name db-lab \
  -e MYSQL_ROOT_PASSWORD='lab-only-password' \
  -e MYSQL_DATABASE=training \
  -v db-data:/var/lib/mysql mysql:8.4
```

The password is for a disposable lab only. Real deployments need managed secrets and credential rotation. Check the selected database image documentation for supported configuration variables.

## 3. Bind mounts and tmpfs
Bind mounts map a specific host path into a container. They suit development source sharing and controlled configuration exchange but depend on host paths and permissions.

```bash
mkdir -p "$HOME/docker-lab/site"
echo 'FOMA bind mount lab' > "$HOME/docker-lab/site/index.html"
docker run -d --name bind-web -p 8083:80 \
  --mount type=bind,src="$HOME/docker-lab/site",dst=/usr/share/nginx/html,readonly \
  nginx:alpine
curl http://localhost:8083
docker rm -f bind-web
```

A tmpfs mount is temporary memory-backed storage and is removed when the container stops.

## 4. Backup concept
For a basic file archive lab, a helper container can read a volume and create an archive. Stop writers or use application-native consistent backup tooling for databases. A tar taken during database writes may not be consistent.

```bash
mkdir -p backups
docker run --rm -v db-data:/data:ro -v "$PWD/backups:/backup" \
  alpine sh -c 'tar -czf /backup/db-data.tgz -C /data .'
```

## 5. Docker networking

![Docker bridge network](https://docs.docker.com/engine/network/tutorials/bridge/images/bridge_network.svg)

- **Bridge:** common single-host networking. User-defined bridges provide container-name DNS.
- **Host:** uses host networking namespace on supported platforms; ordinary port publishing is not used.
- **None:** no ordinary network connectivity.
- **Overlay:** links services across hosts in supported Swarm configurations.

Prefer user-defined bridge networks over the legacy default bridge for service-to-service communication.

```bash
docker network create app-net
docker network ls
docker network inspect app-net
docker run -d --name web --network app-net nginx:alpine
docker run --rm --network app-net busybox nslookup web
docker run --rm --network app-net busybox wget -qO- http://web
docker network disconnect app-net web
docker network rm app-net
```

## 6. Port publishing and boundaries
`-p 127.0.0.1:8080:80` binds host loopback only. `-p 8080:80` commonly binds all host interfaces and may expose the service to other machines depending on firewall/routing. Do not publish database ports merely so another container can connect; attach both containers to a private network.

## 7. Mini-project: private database network
```bash
docker network create training-net
docker volume create training-db
docker run -d --name training-db --network training-net \
  -e MYSQL_ROOT_PASSWORD='lab-only-password' -e MYSQL_DATABASE=appdb \
  -v training-db:/var/lib/mysql mysql:8.4
docker run --rm --network training-net busybox nslookup training-db
# Cleanup containers/network only after verification:
docker rm -f training-db
docker network rm training-net
# Keep the volume until the instructor confirms it is no longer needed.
```

## Troubleshooting
- Data vanished: inspect mounts and verify writes reached the volume.
- Permission denied: compare UID/GID and host directory permissions; avoid chmod 777.
- Cannot resolve peer: check shared user-defined network and service/container name.
- Connection refused: check readiness, listening address, container port and logs.
- Host cannot connect: inspect publish mapping, bind address and firewall.

## Practical lab
Create a named volume, demonstrate persistence through container recreation, mount a local web folder read-only, then connect two containers on a user-defined bridge and verify name-based DNS.

## Knowledge check
1. Why is a container writable layer unsuitable for durable data?
2. What manages a named volume?
3. When is a bind mount useful?
4. What is tmpfs?
5. How does a user-defined bridge help?
6. What does publishing a port do?
7. Why keep database ports private?
8. How do you inspect a volume?
9. Why can a file archive be an inconsistent database backup?
10. How do you diagnose a DNS failure between containers?

## Homework
Document a simple web-plus-database network. Show which ports are public, which are private, where persistent data lives and how it is backed up safely.

## References
- [Docker storage](https://docs.docker.com/engine/storage/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Networking](https://docs.docker.com/engine/network/)

---
FOMA — Foundation of Mastering Automation · https://www.foma.life
