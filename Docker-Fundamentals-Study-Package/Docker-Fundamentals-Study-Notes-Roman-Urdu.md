# Docker Fundamentals — Roman Urdu Study Notes

## Learning objectives

Is module ke baad aap:

- Docker aur containers ka purpose samajh saken ge;
- Docker client, daemon, image, container aur registry identify kar saken ge;
- containers run, inspect, stop aur remove kar saken ge;
- Dockerfile se image build kar saken ge;
- volumes, bind mounts, networks, ports aur Compose use kar saken ge;
- security, resource control aur troubleshooting ki basic practices apply kar saken ge.

## 1. Docker kya hai?

Docker applications ko develop, ship aur run karne ka platform hai. Application aur us ki dependencies ko ek **container image** mein package kiya jata hai. Is image ka runnable instance **container** kehlata hai.

Common uses:

- development aur test environments ko consistent banana;
- application dependencies package karna;
- services jaldi deploy karna;
- processes isolate karna;
- CI/CD pipelines support karna;
- microservices run karna;
- Docker Compose se multi-container lab banana.

## 2. Container aur Virtual Machine ka farq

| Container | Virtual Machine |
|---|---|
| Host kernel share karta hai | Guest OS aur apna kernel rakhti hai |
| Aam tor par jaldi start hota hai | Boot mein zyada time lag sakta hai |
| Chhota aur lightweight hota hai | Zyada memory aur storage leti hai |
| Process-level isolation | Hypervisor ke zariye hardware virtualization |

Container ek chhoti VM nahi. Woh host kernel share karne wala isolated process environment hai.

## 3. Docker architecture aur components

| Component | Roman Urdu mein kaam |
|---|---|
| Docker client | `docker` CLI se request bhejta hai |
| Docker daemon | Images, containers, networks aur volumes manage karta hai |
| Engine API | Client aur daemon ke darmiyan interface |
| Image | Read-only package aur filesystem layers |
| Container | Image ka runnable instance |
| Registry | Images store aur distribute karti hai |
| Repository | Related image versions ka named collection |
| Tag | Human-readable version label, jaise `nginx:1.27` |
| Dockerfile | Image build instructions |
| Build context | Build ko available files |
| Volume | Docker-managed persistent data |
| Network | Containers ki communication aur isolation |
| Compose | YAML mein multi-container application definition |

Flow:

```text
Docker Client → Engine API → Docker Daemon → Image / Container / Network / Volume
                                      ↕
                                   Registry
```

## 4. Docker check karein

```bash
docker version
docker info
sudo systemctl status docker
```

`docker version` client aur server information dikhata hai. `docker info` daemon, storage, runtime, network aur host ki detail deta hai.

> `docker` group membership aam tor par host par root-level capabilities de sakti hai. Sirf authorized users ko access dein aur rootless mode ko zarurat ke mutabiq consider karein.

## 5. Image reference samjhein

```text
docker.io/library/nginx:1.27
```

| Part | Example |
|---|---|
| Registry | `docker.io` |
| Namespace | `library` |
| Repository | `nginx` |
| Tag | `1.27` |

`latest` sirf ek tag hai. Yeh guarantee nahi karta ke image sab se new ya production ke liye best hai. Reproducibility ke liye deliberate version ya digest pin karein.

## 6. Image commands

```bash
docker image ls
docker pull nginx:1.27
docker image inspect nginx:1.27
docker image history nginx:1.27
docker image rm nginx:1.27
docker image prune
```

Prune command use karne se pehle scope aur dependencies samjhein.

## 7. Container run aur manage karna

```bash
docker run --name web01 -d -p 8080:80 nginx:1.27
docker container ls
docker container ls -a
docker container inspect web01
docker logs -f web01
docker exec -it web01 sh
docker stop web01
docker start web01
docker restart web01
docker rm web01
```

Important options:

| Option | Kaam |
|---|---|
| `--name web01` | Container ka naam |
| `-d` | Background mein detached run |
| `-it` | Interactive terminal |
| `--rm` | Exit ke baad automatic removal |
| `-p 8080:80` | Host 8080 ko container 80 par publish karta hai |
| `-e KEY=value` | Environment variable set karta hai |
| `--mount` | Volume, bind ya tmpfs mount |
| `--network` | Network select karta hai |
| `--memory 512m` | Memory limit |
| `--cpus 1.0` | CPU limit |
| `--read-only` | Root filesystem read-only |

## 8. Container lifecycle

```text
create → start → running → stop → exited → remove
```

- `docker run` zarurat par image pull, container create aur start karta hai.
- `docker stop` graceful signal bhejta hai.
- `docker kill` signal foran bhejta hai.
- `docker rm` container remove karta hai.

Container remove karne se image delete nahi hoti. Writable layer ka data persistent storage mein na ho to container removal ke saath khatam ho jata hai.

## 9. Logs aur inspection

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

Formatted inspect:

```bash
docker inspect --format '{{.State.Status}}' web01
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web01
```

## 10. Dockerfile fundamentals

```dockerfile
# syntax=docker/dockerfile:1
FROM nginx:1.27-alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost/ || exit 1
```

Build aur run:

```bash
docker build -t training-web:1.0 .
docker run --name training-web -d -p 8080:80 training-web:1.0
```

| Instruction | Kaam |
|---|---|
| `FROM` | Base image aur build stage |
| `RUN` | Build-time command |
| `COPY` | Context se file image mein copy |
| `WORKDIR` | Working directory |
| `ENV` | Image environment variable |
| `ARG` | Build-time variable |
| `EXPOSE` | Intended port document karta hai |
| `USER` | Default runtime user |
| `ENTRYPOINT` | Main executable |
| `CMD` | Default command ya arguments |
| `HEALTHCHECK` | Health test |

`EXPOSE` host par port publish nahi karta. Publishing ke liye `-p` use karein.

## 11. Build context aur `.dockerignore`

```bash
docker build -t app:1.0 .
```

Final `.` current directory ko build context banata hai.

`.dockerignore`:

```text
.git
*.log
.env
node_modules
build-output
```

Is se unwanted files builder ko nahi jati. Secrets ko context, ordinary `ARG`, ya image layers mein na rakhein.

## 12. Layers aur build cache

Dockerfile instructions layers create karte hain. BuildKit unchanged inputs ke results cache se reuse kar sakta hai.

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "server.js"]
```

Dependency files ko source code se pehle copy karne se code change par dependency layer cache mein reh sakti hai.

## 13. Multi-stage builds

Multiple `FROM` instructions multiple stages banati hain:

```dockerfile
FROM golang:1.24 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/app

FROM alpine:3.22
COPY --from=build /out/app /usr/local/bin/app
USER 10001
ENTRYPOINT ["/usr/local/bin/app"]
```

Build tools final image mein nahi jate. Is se image size aur attack surface kam hota hai.

## 14. Persistent storage

### Named volume

```bash
docker volume create app-data
docker run -d --name db \
  --mount type=volume,src=app-data,dst=/var/lib/postgresql/data \
  postgres:17
docker volume inspect app-data
```

### Bind mount

```bash
docker run --rm \
  --mount type=bind,src="$PWD",dst=/workspace,readonly \
  alpine:3.22 ls -la /workspace
```

| Volume | Bind mount |
|---|---|
| Docker manage karta hai | Specific host path use hota hai |
| Persistent container data ke liye preferred | Source code aur host config ke liye useful |
| Host layout se kam coupled | Host filesystem layout se coupled |

Bind mount default mein host par write kar sakta hai. Zarurat na ho to `readonly` use karein.

## 15. Networking aur ports

```bash
docker network ls
docker network inspect bridge
docker network create app-net
docker run -d --name db --network app-net postgres:17
docker run -d --name web --network app-net \
  -p 127.0.0.1:8080:80 nginx:1.27
```

User-defined bridge par containers naam se communicate kar sakte hain.

```text
HOST_IP:HOST_PORT:CONTAINER_PORT
```

Host IP omit karne se port multiple interfaces par expose ho sakta hai. Sirf local access ke liye `127.0.0.1` bind karein.

## 16. Environment variables aur secrets

```bash
docker run --rm -e APP_ENV=training alpine:3.22 env
docker run --rm --env-file app.env myapp:1.0
```

Environment variables inspection, logs ya process environment mein nazar aa sakte hain. Unhein automatically secret na samjhein. Approved secrets mechanism use karein.

## 17. Docker Compose

```yaml
services:
  web:
    image: nginx:1.27
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro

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

`docker compose down --volumes` persistent volumes remove kar sakta hai. Data-retention requirement confirm karein.

## 18. Restart, health aur resource controls

```bash
docker run -d --restart unless-stopped --name web nginx:1.27

docker run -d --name limited-web \
  --memory 512m \
  --cpus 1.0 \
  nginx:1.27

docker stats limited-web
```

Containers par default resource limits nahi hotin. Real workload test ke baad appropriate CPU aur memory limits set karein.

## 19. Security fundamentals

1. Trusted aur maintained base image use karein.
2. Version ya digest pin karein.
3. Minimal runtime image choose karein.
4. Images frequently rebuild aur scan karein.
5. App ko non-root user se run karein.
6. `--privileged` avoid karein.
7. Docker socket ordinary container mein mount na karein.
8. Unnecessary capabilities drop karein.
9. Read-only mounts aur root filesystem consider karein.
10. Resource limits set karein.
11. Registry credentials aur secrets protect karein.

Example:

```bash
docker run --rm \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 256m \
  myapp:1.0
```

## 20. Troubleshooting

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
docker system df
```

| Problem | Kya check karein |
|---|---|
| Daemon connect nahi | Service, socket, context, permissions |
| Container exit | Main process, exit code, logs, command |
| Port busy | Existing listener aur mapping |
| App unreachable | Status, logs, port, network aur bind address |
| Data disappear | Volume ya bind mount configured tha ya nahi |
| Mount permission | Ownership, mode, UID/GID, SELinux/AppArmor |
| Slow build | Context, `.dockerignore`, cache order |
| Disk full | Images, containers, volumes, cache aur logs |

Prune commands carefully use karein:

```bash
docker container prune
docker image prune
docker volume prune
docker system prune
```

## 21. Mini lab

`Dockerfile`:

```dockerfile
FROM nginx:1.27-alpine
COPY site/index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

`compose.yaml`:

```yaml
services:
  web:
    build: .
    ports:
      - "127.0.0.1:8080:80"
```

Run:

```bash
docker compose config
docker compose build
docker compose up -d
docker compose ps
curl http://127.0.0.1:8080
docker compose logs
docker compose down
```

## 22. Interview quick review

**Image kya hai?**  
Read-only layers aur metadata ka package jo container banane ke liye use hota hai.

**Container kya hai?**  
Image ka runnable instance.

**Volume aur bind mount mein farq?**  
Volume Docker manage karta hai; bind mount selected host path map karta hai.

**`-p 8080:80` ka matlab?**  
Host port 8080 se traffic container port 80 par jata hai.

**Container foran kyun exit karta hai?**  
Container aam tor par tab tak running rehta hai jab tak us ka main process run karta hai.

**Multi-stage build kyun?**  
Build tools ko runtime image se bahar rakh kar image chhoti aur safer banane ke liye.

## 23. Command cheat sheet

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
docker compose up -d
docker compose down
docker system df
```

## Summary

```text
Dockerfile se image build hoti hai
Image se container create hota hai
Registry images store karti hai
Network traffic connect karta hai
Volume data persist karta hai
Compose multi-container app define karta hai
```

