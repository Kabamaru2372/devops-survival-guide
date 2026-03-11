# Docker Reference — Junior DevOps Survival Guide

## Table of Contents
1. Mental Model
2. Essential Commands
3. Dockerfile Explained
4. Docker Compose
5. Registries
6. Debugging Containers
7. Best Practices
8. Real-World Scenarios

---

## 1. Mental Model

- **Image** = a recipe (a snapshot of your app + everything it needs to run)
- **Container** = a dish made from the recipe (a running instance of an image)
- **Dockerfile** = the instructions to create the recipe
- **Registry** = the cookbook shelf (Docker Hub, Azure ACR, AWS ECR — where images are stored)
- **Volume** = a USB drive you plug into the container (persistent storage)
- **Network** = the wifi network containers use to talk to each other

You can run multiple containers from the same image, just like you can cook the same recipe twice.

## 2. Essential Commands

### Images
```bash
docker images                              # list local images
docker pull <image>:<tag>                  # download an image
docker build -t <name>:<tag> .             # build image from Dockerfile in current dir
docker build -t <name>:<tag> -f <path>  .  # build from a specific Dockerfile
docker tag <image> <new-name>:<tag>        # rename/retag an image
docker push <registry>/<name>:<tag>        # push to a registry
docker rmi <image>                         # remove a local image
docker image prune                         # remove unused images
```

### Containers
```bash
docker ps                                  # list running containers
docker ps -a                               # list ALL containers (including stopped)
docker run <image>                         # run a container
docker run -d <image>                      # run in background (detached)
docker run -p 8080:80 <image>              # map host:8080 → container:80
docker run -e MY_VAR=value <image>         # set environment variable
docker run --name my-app <image>           # give it a name
docker run -v /host/path:/container/path <image>  # mount a volume
docker run -it <image> /bin/bash           # interactive shell

docker stop <container>                    # graceful stop
docker start <container>                   # start a stopped container
docker restart <container>                 # stop + start
docker rm <container>                      # remove a stopped container
docker rm -f <container>                   # force remove (even if running)
```

### Inspecting & Debugging
```bash
docker logs <container>                    # view logs
docker logs -f <container>                 # follow logs in real-time
docker logs --tail 100 <container>         # last 100 lines
docker exec -it <container> /bin/bash      # get a shell inside
docker exec <container> <command>          # run a single command
docker inspect <container>                 # JSON dump of everything about it
docker stats                               # live resource usage (CPU, mem)
docker top <container>                     # processes running inside
```

### Cleanup
```bash
docker system prune                        # remove unused containers, networks, images
docker system prune -a                     # remove ALL unused images (not just dangling)
docker volume prune                        # remove unused volumes
docker system df                           # show disk usage
```

## 3. Dockerfile Explained

```dockerfile
# Start from a base image (keep it small — use alpine or slim variants)
FROM node:20-alpine

# Set working directory inside the container
WORKDIR /app

# Copy dependency files first (for better caching)
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy the rest of your app
COPY . .

# Create a non-root user (security best practice)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Document which port the app uses (doesn't actually expose it)
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -qO- http://localhost:3000/health || exit 1

# The command to run when the container starts
CMD ["node", "server.js"]
```

### Key Dockerfile instructions:
- **FROM** — base image. Always start here. Use specific tags, never `latest` in production.
- **WORKDIR** — sets the "current directory" inside the container
- **COPY** — copies files from your machine into the image
- **RUN** — executes a command during build (install packages, compile code)
- **ENV** — set environment variables
- **EXPOSE** — documents the port (informational, doesn't actually open it)
- **CMD** — the default command when the container starts
- **ENTRYPOINT** — like CMD but harder to override. Used for "this container IS this command"

### Build Cache Optimization
Docker caches each layer. If a layer hasn't changed, Docker reuses it. Order your Dockerfile
from least-frequently-changed to most-frequently-changed:

1. Base image (rarely changes)
2. System dependencies (changes occasionally)
3. App dependencies (changes when you add packages)
4. App source code (changes constantly)

This is why we `COPY package*.json` before `COPY . .` — if your code changes but dependencies
don't, Docker skips the `npm install` step.

## 4. Docker Compose

Docker Compose lets you define multi-container applications in one file. Perfect for local
development environments.

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .                        # build from Dockerfile in current dir
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=mongodb://db:27017/myapp
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache
    volumes:
      - .:/app                      # mount your code for hot-reload
      - /app/node_modules           # but don't overwrite node_modules

  db:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db         # persist database data

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  mongo-data:                       # named volume for persistence
```

### Docker Compose commands:
```bash
docker compose up                   # start everything
docker compose up -d                # start in background
docker compose up --build           # rebuild images before starting
docker compose down                 # stop and remove containers
docker compose down -v              # also remove volumes (careful!)
docker compose logs                 # view all logs
docker compose logs -f app          # follow logs for one service
docker compose ps                   # see running services
docker compose exec app /bin/sh     # shell into a running service
docker compose build                # rebuild images without starting
```

## 5. Registries

### Docker Hub (public)
```bash
docker login
docker push myusername/myapp:v1.0
docker pull myusername/myapp:v1.0
```

### Azure Container Registry (ACR)
```bash
az acr login --name <registry-name>
docker tag myapp <registry>.azurecr.io/myapp:v1.0
docker push <registry>.azurecr.io/myapp:v1.0
```

### AWS Elastic Container Registry (ECR)
```bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com
docker tag myapp <account>.dkr.ecr.<region>.amazonaws.com/myapp:v1.0
docker push <account>.dkr.ecr.<region>.amazonaws.com/myapp:v1.0
```

## 6. Debugging Containers

### Container won't start
```bash
docker logs <container>                  # check error messages
docker inspect <container> | grep -i error
docker run -it <image> /bin/sh           # run interactively to see what happens
```

### Container is running but app doesn't work
```bash
docker exec -it <container> /bin/sh      # get inside
curl localhost:<port>/health             # test from inside
env                                      # check environment variables
cat /etc/hosts                           # check DNS resolution
```

### Port not accessible from host
- Is the port mapping correct? (`docker ps` shows port mappings)
- Is the app binding to `0.0.0.0` (not `127.0.0.1`)?
- Is a firewall blocking the port?

### Out of disk space
```bash
docker system df                         # see what's using space
docker system prune -a                   # nuclear option — clean everything unused
```

## 7. Best Practices

1. **Use specific image tags** — `node:20.11-alpine`, not `node:latest`
2. **Keep images small** — use alpine/slim variants, multi-stage builds
3. **Don't run as root** — create a non-root user in your Dockerfile
4. **One process per container** — don't put your app + database in the same container
5. **Use .dockerignore** — exclude `node_modules`, `.git`, `.env` files from the build context
6. **Never put secrets in images** — use environment variables or secret managers
7. **Tag meaningfully** — use semver (`v1.2.3`), git SHA, or build number

### Multi-stage build (keeps images small):
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (only what's needed to run)
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER node
CMD ["node", "dist/server.js"]
```

## 8. Real-World Scenarios

### "Containerize an existing app"
1. Figure out: what language/runtime? what dependencies? what port?
2. Write a Dockerfile starting from the appropriate base image
3. Add a `.dockerignore` file
4. Build: `docker build -t myapp:v1 .`
5. Test: `docker run -p 8080:3000 myapp:v1`
6. Push to registry when it works

### "The container works locally but not in Kubernetes"
- Check environment variables (might be different)
- Check if the image was pushed to the registry Kubernetes is pulling from
- Check resource limits (might be OOMKilled)
- Check if the app needs network access to other services (DNS resolution differs)
