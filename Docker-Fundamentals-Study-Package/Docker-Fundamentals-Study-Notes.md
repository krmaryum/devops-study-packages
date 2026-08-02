# Docker Fundamentals — Study Notes

## Learning objectives

After completing this module, you should be able to:

- explain containers and the purpose of Docker;
- identify Docker architecture and its main components;
- distinguish images, containers, registries, repositories, and tags;
- run, inspect, stop, restart, and remove containers;
- build images with a Dockerfile;
- use volumes, bind mounts, networks, ports, environment variables, and logs;
- explain Docker Compose fundamentals;
- apply basic security, resource, image-building, and troubleshooting practices;
- complete a small containerized web-server lab.

## 1. What is Docker?

Docker is an open platform for developing, shipping, and running applications. It packages an application and its dependencies into a container image. A container is a runnable instance of that image.

Common uses include:

- creating consistent development and testing environments;
- packaging applications with required libraries;
- deploying services quickly;
- isolating processes and dependencies;
- supporting CI/CD pipelines;
- running microservices;
- reproducing application environments;
- simplifying local multi-container labs with Docker Compose.

## 2. Containers versus virtual machines

| Containers | Virtual machines |
|---|---|
| Share the host kernel | Include a guest operating system and kernel |
| Usually start quickly | Usually take longer to boot |
| Commonly smaller and lighter | Commonly require more storage and memory |
| Process-level isolation | Hardware-level virtualization through a hypervisor |
| Image packages application filesystem and metadata | VM image includes a full operating system |

Containers are isolated processes, not miniature virtual machines. They share the host kernel, so container isolation and permissions must be designed carefully.

## 3. Docker architecture and components

| Component | Purpose |
|---|---|
| Docker client | CLI that sends requests such as `docker run` or `docker build` |
| Docker daemon (`dockerd`) | Manages images, containers, networks, volumes, and API requests |
| Docker Engine API | Interface used by clients and tools to communicate with the daemon |
| Image | Read-only package containing filesystem layers and runtime metadata |
| Container | Runnable instance of an image with a writable container layer |
| Registry | Service that stores and distributes images |
| Repository | Named collection of related image versions in a registry |
| Tag | Human-readable image version label, such as `nginx:1.27` |
| Dockerfile | Text instructions used to build an image |
| Build context | Files available to the build process |
| Volume | Docker-managed persistent storage |
| Network | Communication and isolation mechanism for containers |
| Compose | Tool/specification for defining multi-container applications in YAML |

### Basic flow

1. The user runs a command through the Docker client.
2. The client sends an API request to the Docker daemon.
3. The daemon checks for the requested image locally.
4. If required, it pulls image layers from a registry.
5. The daemon creates a container, adds a writable layer, configures networking and mounts, and starts the container process.

## 4. Check Docker

```bash
docker version
docker info
sudo systemctl status docker
```

`docker version` shows client and server information when the daemon is reachable. `docker info` provides broader daemon, storage, runtime, network, and host details.

### Permission caution

Access to the Docker daemon is highly privileged. Membership in the `docker` group normally provides root-level capabilities on the host. Add users only when authorized, and consider rootless mode where appropriate.

## 5. Images, containers, registries, repositories, and tags

Example image reference:

```text
docker.io/library/nginx:1.27
```

| Part | Example |
|---|---|
| Registry | `docker.io` |
| Namespace | `library` |
| Repository | `nginx` |
| Tag | `1.27` |

If no tag is specified, Docker commonly uses `latest`. `latest` is only a tag; it does not guarantee that an image is the newest, safest, or suitable for production. Pin a deliberate version or digest when reproducibility matters.

## 6. Essential image commands

```bash
docker image ls
docker pull nginx:1.27
docker image inspect nginx:1.27
docker image history nginx:1.27
docker image rm nginx:1.27
docker image prune
```

`docker image prune` removes unused images according to its options. Preview what exists and understand the scope before cleanup.

## 7. Run and manage containers

```bash
docker run --name web01 -d -p 8080:80 nginx:1.27
docker container ls
docker container ls -a
docker container inspect web01
docker logs web01
docker logs -f web01
docker exec -it web01 sh
docker stop web01
docker start web01
docker restart web01
docker rm web01
```

Important `docker run` options:

| Option | Meaning |
|---|---|
| `--name web01` | Assign a container name |
| `-d` | Run detached in the background |
| `-it` | Allocate an interactive terminal |
| `--rm` | Automatically remove the container when it exits |
| `-p 8080:80` | Publish host port 8080 to container port 80 |
| `-e KEY=value` | Set an environment variable |
| `--env-file file` | Load environment variables from a file |
| `--mount ...` | Attach a volume, bind mount, or tmpfs mount |
| `--network name` | Connect to a selected network |
| `--memory 512m` | Limit memory |
| `--cpus 1.0` | Limit CPU allocation |
| `--read-only` | Make the container root filesystem read-only |

## 8. Container lifecycle

```text
create → start → running → stop → exited → remove
```

- `docker create` creates without starting.
- `docker start` starts an existing container.
- `docker run` normally combines pull-if-needed, create, and start.
- `docker stop` sends a graceful stop signal and later forces termination if necessary.
- `docker kill` sends a signal immediately; use it only when appropriate.
- `docker rm` removes a stopped container unless forced.

Deleting a container does not delete its image. Data in the container's writable layer is lost when the container is removed unless it was stored in persistent storage.

## 9. Logs, processes, statistics, and inspection

```bash
docker logs --tail 100 web01
docker logs --since 10m web01
docker top web01
docker stats
docker inspect web01
docker port web01
docker diff web01
docker events
```

`docker inspect` returns detailed JSON. You can use `--format` with Go templates:

```bash
docker inspect --format '{{.State.Status}}' web01
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web01
```

## 10. Dockerfile fundamentals

Example:

```dockerfile
# syntax=docker/dockerfile:1
FROM nginx:1.27-alpine

LABEL org.opencontainers.image.title="training-web"

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost/ || exit 1
```

Build and run:

```bash
docker build -t training-web:1.0 .
docker run --name training-web -d -p 8080:80 training-web:1.0
```

Common instructions:

| Instruction | Purpose |
|---|---|
| `FROM` | Select a base image and start a build stage |
| `RUN` | Execute a build-time command and create a layer |
| `COPY` | Copy files from build context into the image |
| `WORKDIR` | Set the working directory |
| `ENV` | Define an environment variable in the image |
| `ARG` | Define a build-time variable |
| `EXPOSE` | Document the intended container port |
| `USER` | Select the default runtime user |
| `ENTRYPOINT` | Configure the main executable |
| `CMD` | Supply default command or arguments |
| `HEALTHCHECK` | Define a container health test |

`EXPOSE` documents a port but does not publish it to the host. Use `-p` or a Compose port mapping to publish a port.

## 11. Build context and `.dockerignore`

The build context is the set of files the builder can access. In this command, `.` is the context:

```bash
docker build -t app:1.0 .
```

Use `.dockerignore` to exclude files that should not be sent to the builder:

```text
.git
*.log
.env
node_modules
build-output
```

Do not put secrets into the build context or use ordinary `ARG`/`ENV` for secret values that must remain protected. Use supported build-secret mechanisms.

## 12. Image layers and build cache

Dockerfile instructions create image layers. BuildKit can reuse cached results when inputs and relevant instructions have not changed.

Practical cache pattern:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "server.js"]
```

Copy dependency files before frequently changing source code so dependency installation can remain cached when only application code changes.

## 13. Multi-stage builds

Multi-stage builds use multiple `FROM` instructions. Build tools can remain in an earlier stage while only final artifacts are copied into a smaller runtime image.

```dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.24 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM alpine:3.22
COPY --from=build /out/app /usr/local/bin/app
USER 10001
ENTRYPOINT ["/usr/local/bin/app"]
```

Benefits include a smaller final image, fewer unnecessary tools, and a reduced attack surface.

## 14. Persistent storage

Container writable layers are not the preferred place for persistent application data.

### Named volume

Docker manages the storage location:

```bash
docker volume create app-data
docker run -d --name db \
  --mount type=volume,src=app-data,dst=/var/lib/postgresql/data \
  postgres:17
docker volume inspect app-data
```

### Bind mount

A specific host path is mounted into the container:

```bash
docker run --rm \
  --mount type=bind,src="$PWD",dst=/workspace,readonly \
  alpine:3.22 ls -la /workspace
```

| Named volume | Bind mount |
|---|---|
| Managed by Docker | Uses a chosen host path |
| Portable Docker storage abstraction | Coupled to host filesystem layout |
| Preferred for container-generated persistent data | Useful for source code, configuration, and direct host access |

Bind mounts have host-write access by default. Use `readonly` when writes are unnecessary. Mounting over a non-empty container directory obscures the original directory contents while the mount is present.

## 15. Networking and published ports

List and inspect networks:

```bash
docker network ls
docker network inspect bridge
docker network create app-net
```

Run containers on a user-defined bridge:

```bash
docker run -d --name db --network app-net postgres:17
docker run -d --name web --network app-net -p 127.0.0.1:8080:80 nginx:1.27
```

On a user-defined network, containers can normally communicate by container name. Port publishing is needed for access through host interfaces, not merely for container-to-container communication on the same Docker network.

Port mapping format:

```text
HOST_IP:HOST_PORT:CONTAINER_PORT
```

Publishing without a host IP may expose the port on all host interfaces depending on configuration. Bind to `127.0.0.1` when service access should remain local to the host.

## 16. Environment variables and secrets

```bash
docker run --rm -e APP_ENV=training alpine:3.22 env
docker run --rm --env-file app.env myapp:1.0
```

Environment variables may be visible through inspection, logs, process environments, or platform tooling. Do not treat them as inherently secret. Use an approved secrets mechanism and prevent sensitive values from being committed to source control.

## 17. Docker Compose fundamentals

`compose.yaml`:

```yaml
services:
  web:
    image: nginx:1.27
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
    restart: unless-stopped

  cache:
    image: redis:7.4
    volumes:
      - cache-data:/data

volumes:
  cache-data:
```

Commands:

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f
docker compose exec web sh
docker compose down
docker compose down --volumes
```

`docker compose down` does not remove named volumes by default. Adding `--volumes` removes declared named and anonymous volumes associated with the project, so verify data-retention requirements first.

## 18. Restart policies and health checks

Examples:

```bash
docker run -d --restart unless-stopped --name web nginx:1.27
docker inspect --format '{{.State.Health.Status}}' web
```

A restart policy controls whether Docker restarts a stopped container under defined conditions. A health check reports application health but does not by itself guarantee remediation in every runtime context.

## 19. Resource controls

Containers have no resource limits by default. Set appropriate constraints:

```bash
docker run -d --name limited-web \
  --memory 512m \
  --cpus 1.0 \
  nginx:1.27
```

Monitor with:

```bash
docker stats limited-web
docker inspect limited-web
```

Test limits with representative workloads. Memory exhaustion can terminate processes, and an incorrect limit can harm availability.

## 20. Security fundamentals

1. Use trusted, maintained base images.
2. Pin deliberate versions or digests for reproducibility.
3. Choose minimal runtime images where practical.
4. Rebuild frequently to receive updated dependencies and base layers.
5. Run the application as a non-root user when possible.
6. Avoid `--privileged` unless it is explicitly required and approved.
7. Do not mount the Docker socket inside ordinary application containers.
8. Drop unnecessary Linux capabilities and avoid host namespaces.
9. Use read-only mounts and a read-only root filesystem where feasible.
10. Set CPU, memory, and process limits appropriate to the workload.
11. Scan images and review software composition and vulnerabilities.
12. Protect registry credentials and secrets.

Example hardening options:

```bash
docker run --rm \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 256m \
  myapp:1.0
```

Applications may need selected capabilities or writable locations. Test hardening in a representative environment.

## 21. Troubleshooting workflow

```bash
docker version
docker info
sudo systemctl status docker
sudo journalctl -u docker --since "30 minutes ago"
docker container ls -a
docker logs --tail 100 CONTAINER
docker inspect CONTAINER
docker top CONTAINER
docker stats --no-stream
docker port CONTAINER
docker network inspect NETWORK
docker volume inspect VOLUME
docker events --since 10m
```

| Symptom | Checks |
|---|---|
| Cannot reach daemon | Service status, socket, context, permissions, client/server connection |
| Container exits immediately | Main process, exit code, logs, command, entrypoint, configuration |
| Port unavailable | Existing listeners, port mapping, host address, firewall |
| Application unreachable | Container status, logs, published port, network, bind address, health |
| Data disappears | Storage location, named volume/bind mount, removal command |
| Permission denied in mount | Host ownership, mode, UID/GID mapping, SELinux/AppArmor policy |
| Image build is slow | Context size, `.dockerignore`, cache order, base image, network |
| Disk usage grows | `docker system df`, images, stopped containers, volumes, build cache, logs |

Use cleanup commands carefully:

```bash
docker system df
docker container prune
docker image prune
docker volume prune
docker network prune
docker system prune
```

Prune commands can remove unused resources. Inspect scope, backups, and application dependencies first. Avoid `--volumes` unless you explicitly intend to remove unused persistent volumes.

## 22. Mini hands-on lab

### Project structure

```text
docker-web-lab/
├── Dockerfile
├── compose.yaml
└── site/
    └── index.html
```

### `site/index.html`

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<title>Docker Lab</title>
<h1>Docker lab is running</h1>
```

### `Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1
FROM nginx:1.27-alpine
COPY site/index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

### `compose.yaml`

```yaml
services:
  web:
    build: .
    ports:
      - "127.0.0.1:8080:80"
    restart: unless-stopped
```

### Run and verify

```bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
curl http://127.0.0.1:8080
docker compose logs
docker compose down
```

## 23. Interview quick review

**What is a Docker image?**  
A read-only package of filesystem layers and metadata used to create containers.

**What is a container?**  
A runnable instance of an image with runtime configuration and a writable container layer.

**Image versus container?**  
An image is the template; a container is an instance created from that template.

**Volume versus bind mount?**  
A volume is managed by Docker; a bind mount directly maps a selected host path.

**What does `-p 8080:80` mean?**  
Traffic reaching host port 8080 is forwarded to container port 80.

**Does `EXPOSE 80` publish port 80?**  
No. It documents intended network use. Publishing requires `-p` or equivalent configuration.

**`CMD` versus `ENTRYPOINT`?**  
`ENTRYPOINT` defines the main executable; `CMD` commonly provides default command or arguments that can be overridden.

**Why use multi-stage builds?**  
To separate build tooling from runtime content and produce a smaller, cleaner final image.

**Why does a container exit?**  
A container normally remains running only while its main process is running.

**How do you troubleshoot an exited container?**  
Inspect its state and exit code, read logs, verify the command/entrypoint and configuration, then reproduce safely.

## 24. Command cheat sheet

```bash
docker version
docker info
docker image ls
docker pull IMAGE:TAG
docker build -t NAME:TAG .
docker run --name NAME -d -p HOST:CONTAINER IMAGE:TAG
docker container ls -a
docker logs -f CONTAINER
docker exec -it CONTAINER sh
docker inspect CONTAINER
docker stats
docker stop CONTAINER
docker rm CONTAINER
docker network ls
docker volume ls
docker compose config
docker compose up -d
docker compose ps
docker compose down
docker system df
```

## Official references

- [Docker overview](https://docs.docker.com/get-started/docker-overview/)
- [Docker run reference](https://docs.docker.com/engine/containers/run/)
- [Storage overview](https://docs.docker.com/engine/storage/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Networking overview](https://docs.docker.com/engine/network/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker Compose reference](https://docs.docker.com/reference/compose-file/)

