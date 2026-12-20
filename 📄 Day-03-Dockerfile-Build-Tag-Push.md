# Day 03: Dockerfile, Image Build, Tag and Push

> **Docker Learning Journey | Beginner-friendly notes**  
> **Based on:** Day 3 lecture transcript and CloudDevOpsHub Batch 45 session notes (13 November 2026).  
> **Goal:** Write your own Dockerfile, build an image, run it, and publish it to Docker Hub.

## What you will learn

- The difference between an **image** and a **container**.
- The main Dockerfile instructions, especially `FROM`, `RUN`, `COPY`, `CMD` and `ENTRYPOINT`.
- The complete **build → tag → login → push → pull** workflow.
- Useful lifecycle commands and common troubleshooting steps.

## 1. Quick recap

| Term | Simple meaning |
|---|---|
| Dockerfile | Recipe containing instructions to build an image |
| Image | Reusable, read-only template for containers |
| Container | An instance of an image that may be running or stopped |
| Docker Hub | Registry for storing and sharing images |
| Docker Compose | Tool for defining and running multi-container apps |
| Kubernetes | Orchestrator for containerized workloads across clusters |

**Remember:** `Dockerfile → docker build → Image → docker run → Container`.

One image can create many independent containers. Docker Compose is useful for local/multi-service setups; Kubernetes adds cluster scheduling, scaling and self-healing. Neither universally replaces the other.

## 2. Prepare Docker

On an Ubuntu learning VM, you can install Docker using the Ubuntu package:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo docker version
```

The instructor also demonstrated the convenience script from `get.docker.com`:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
less get-docker.sh
sudo sh get-docker.sh --dry-run
# Run only after reviewing it, on a disposable test VM:
# sudo sh get-docker.sh
```

**Safety:** Prefer the documented Docker repository/package installation for managed machines. The script's `--dry-run` is specific to that script; it is not a universal shell feature. Avoid blindly running downloaded scripts. `sudo docker` is used in these examples; membership in the Docker group grants root-equivalent privileges.

## 3. Your first Dockerfile: Custom Nginx webpage

Instead of installing Nginx from scratch on Ubuntu, build on the maintained Nginx image. This is simpler and usually produces a smaller, more reproducible application image.

### Step A: Create project files

```bash
mkdir -p ~/docker-day3
cd ~/docker-day3
cat > index.html <<'HTML'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Docker Day 3</title></head>
<body><h1>Hello from Salman - Docker Day 3!</h1></body>
</html>
HTML
```

Create a file named **`Dockerfile`** (capital D, no extension):

```dockerfile
FROM nginx:stable
LABEL org.opencontainers.image.title="Docker Day 3 Nginx Demo"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

`FROM` chooses a base image; `LABEL` adds metadata; `COPY` adds your HTML; `EXPOSE` documents the port Nginx listens on. **`EXPOSE` does not publish the port**; `docker run -p` does that.

### Step B: Build the image

```bash
sudo docker build -t docker-day3-web:v1 .
sudo docker image ls
```

- `-t docker-day3-web:v1` sets the image name and tag.
- The final `.` is the **build context**, meaning the current directory.
- Dockerfile instructions are processed in order, but **not every instruction creates a filesystem layer**.

### Step C: Run and verify

```bash
sudo docker run -d --name day3-web -p 8080:80 docker-day3-web:v1
sudo docker ps
curl http://localhost:8080
sudo docker logs day3-web
```

Open `http://localhost:8080` on the host. For a cloud VM, use `http://<VM_EXTERNAL_IP>:8080` only after allowing the port from a trusted source IP in firewall rules.

### Step D: Clean up the demo container

```bash
sudo docker stop day3-web
sudo docker rm day3-web
```

## 4. Dockerfile instructions explained

| Instruction | When it acts | Purpose / example |
|---|---|---|
| `FROM` | Build | Base image, e.g. `FROM python:3.12-slim` |
| `RUN` | Build | Executes a build command, e.g. `RUN apt-get update` |
| `COPY` | Build | Copies local files from the build context |
| `ADD` | Build | Like COPY, plus extra capabilities such as archive extraction and URL/Git sources; prefer COPY for simple local files |
| `WORKDIR` | Build and runtime | Sets working directory for following instructions |
| `ENV` | Build and runtime | Defines environment variables in the image |
| `ARG` | Build | Build-time variables; **not for secrets** |
| `EXPOSE` | Image metadata | Documents an intended listening port; does not publish it |
| `CMD` | Container start | Default command or arguments; may be overridden |
| `ENTRYPOINT` | Container start | Defines the main executable; often combined with CMD defaults |
| `USER` | Build and runtime | Selects user for subsequent instructions and runtime |
| `VOLUME` | Image metadata | Declares a mount point; does not by itself configure durable named storage |
| `HEALTHCHECK` | Runtime | Defines how to test container health |
| `LABEL` | Image metadata | Adds key-value metadata; preferred over deprecated `MAINTAINER` |

**Important corrections:** Dockerfile instruction names are case-insensitive, but uppercase is conventional. `MAINTAINER` is deprecated; use `LABEL org.opencontainers.image.authors="..."`. A Dockerfile can use multiple `FROM` statements for multi-stage builds. You can use another filename with `docker build -f Dockerfile.dev ...`.

### `RUN` vs `CMD` vs `ENTRYPOINT`

- **`RUN`** executes **while building** the image and saves its filesystem changes.
- **`CMD`** provides the **default command/arguments when a container starts**.
- **`ENTRYPOINT`** configures the executable that the container runs; `CMD` can supply default arguments to it.

Example:

```dockerfile
FROM alpine:3.20
RUN mkdir -p /app
WORKDIR /app
ENTRYPOINT ["echo"]
CMD ["Hello from Docker"]
```

```bash
sudo docker build -t cmd-demo:v1 -f Dockerfile .
sudo docker run --rm cmd-demo:v1
# Hello from Docker
sudo docker run --rm cmd-demo:v1 "Custom message"
# Custom message
```

> Run the example above in a separate folder or replace the earlier Dockerfile temporarily. A Dockerfile's `CMD` and `ENTRYPOINT` are not analogous to the Windows Run dialog and Command Prompt.

## 5. Build → Tag → Login → Push → Pull

You need a Docker Hub account and the correct **username**, not your email address. Replace `YOUR_DOCKERHUB_USERNAME` below.

### Step 1: Build (already done)

```bash
sudo docker build -t docker-day3-web:v1 .
```

### Step 2: Tag for Docker Hub

```bash
sudo docker tag docker-day3-web:v1 YOUR_DOCKERHUB_USERNAME/docker-day3-web:v1
sudo docker image ls
```

Tagging creates another reference to the same local image; it does not rebuild or duplicate the image data.

### Step 3: Log in

```bash
sudo docker login
```

Follow the supported browser/device authentication flow or use an access token. Because the examples use `sudo docker`, login credentials belong to that Docker CLI context. Do not commit tokens or passwords to GitHub.

### Step 4: Push

```bash
sudo docker push YOUR_DOCKERHUB_USERNAME/docker-day3-web:v1
```

Verify the repository and `v1` tag in Docker Hub. Check visibility before publishing: a public repository exposes the image contents to anyone. Some accounts or organizations require repository creation or specific permissions first.

### Step 5: Pull and test

On another Docker host, or after removing the local tag:

```bash
sudo docker pull YOUR_DOCKERHUB_USERNAME/docker-day3-web:v1
sudo docker run --rm -p 8082:80 YOUR_DOCKERHUB_USERNAME/docker-day3-web:v1
```

Visit `http://localhost:8082`. The final command runs in the foreground; press Ctrl+C to stop it.

**Production tip:** Use immutable version tags and/or image digests rather than relying only on `latest`.

## 6. Everyday container commands

| Task | Command |
|---|---|
| Docker help | `sudo docker help` |
| Version | `sudo docker --version` |
| List images | `sudo docker images` |
| List running/all containers | `sudo docker ps` / `sudo docker ps -a` |
| Pull image | `sudo docker pull alpine:3.20` |
| Start existing container | `sudo docker start <name>` |
| Graceful stop | `sudo docker stop <name>` |
| Immediate termination | `sudo docker kill <name>` |
| Remove container | `sudo docker rm <name>` |
| Remove image | `sudo docker rmi <image>` |
| View logs | `sudo docker logs <name>` |
| CPU/memory usage | `sudo docker stats` |
| Processes in container | `sudo docker top <name>` |
| Inspect configuration | `sudo docker inspect <name>` |
| Run command inside container | `sudo docker exec -it <name> sh` |

**Remember:** `stop` and `kill` both stop a container; **both can be restarted** with `docker start` unless removed. `rm` removes a container; `rmi` removes an image. `--rm` automatically removes a container when it exits.

## 7. Optional labs

### Run five temporary Alpine containers

```bash
for i in {1..5}; do
  sudo docker run -d --name "day3-alpine-$i" alpine:3.20 sleep 300
done
sudo docker ps
sudo docker stats --no-stream
```

Clean up only the containers created by this lab:

```bash
for i in {1..5}; do sudo docker rm -f "day3-alpine-$i"; done
```

**Note:** Each is a container, not a full virtual server. Running dozens is possible but depends on available memory, CPU, limits and workloads. `time docker ...` measures command duration, not necessarily application readiness.

### Run Jenkins with persistent storage

```bash
sudo docker volume create day3_jenkins_home
sudo docker run -d --name day3-jenkins \
  -p 8081:8080 \
  -v day3_jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts
sudo docker logs day3-jenkins
sudo docker exec day3-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Open `http://localhost:8081` on the host. Restrict access if on a cloud VM. Jenkins state is stored in the named volume; without a volume, removing the container can lose its jobs, plugins and configuration. Never share the initial admin password.

## 8. Troubleshooting: Real interview scenarios

1. **`docker build` cannot find Dockerfile:** Check `pwd`, `ls -la`, filename capitalization, and the final `.`; use `-f` for a different filename.
2. **`COPY` fails:** Ensure the source file exists inside the build context and is not excluded by `.dockerignore`.
3. **`docker push` says access denied:** Check `docker login`, the correct Docker Hub username/repository, tag, visibility and permissions.
4. **Image pushed but others cannot pull:** Verify exact tag and whether the repository is private.
5. **Container exits immediately:** Check `docker ps -a`, `docker logs`, and its main process. `EXPOSE` alone does not keep a container running.
6. **Browser cannot reach app:** Check `-p HOST:CONTAINER`, service listening address, `docker port`, and host/cloud firewalls.
7. **Old application still running after rebuild:** A rebuilt image does not change existing containers; replace them through a controlled deployment.
8. **Jenkins data disappears:** Mount `/var/jenkins_home` to a persistent named volume and back it up.
9. **`docker ps` permission denied:** Try `sudo docker ps`, inspect the daemon; grant Docker group access only to trusted users.
10. **VM bill keeps increasing:** Check compute, disks, snapshots, reserved IPs and egress; stop/delete unused resources and set budget alerts.

## 9. Interview Q&A: 15 essentials

1. **What is a Dockerfile?** A set of instructions used to build an image.
2. **What does `FROM` do?** Selects the base image for a build stage.
3. **`RUN` vs `CMD`?** Build-time command vs default container-start command.
4. **`CMD` vs `ENTRYPOINT`?** CMD supplies defaults; ENTRYPOINT sets the main executable and can use CMD as default arguments.
5. **`COPY` vs `ADD`?** COPY is simpler for local files; ADD supports extra features, including archives and remote sources.
6. **What is `WORKDIR`?** Sets the working directory for following build instructions and runtime.
7. **What does `EXPOSE 80` do?** Documents port 80; use `-p` to publish it.
8. **Why use `LABEL`?** To add metadata such as authorship or source information.
9. **What does `docker build -t app:v1 .` mean?** Build an image named `app:v1` using the current directory as context.
10. **What is a tag?** A mutable label identifying an image version or variant.
11. **Why tag before push?** The image reference must include the target registry namespace/repository.
12. **How do you share an image?** Tag, authenticate, push to a registry, then others pull it.
13. **Can one image run many containers?** Yes; containers have separate runtime state.
14. **`docker stop` vs `docker kill`?** Graceful termination request vs immediate signal (SIGKILL by default).
15. **How to update 100 containers safely?** Rebuild, test, scan, publish a versioned image, and roll out via CI/CD/orchestration with health checks and rollback.

## 10. Day 3 checklist

- [ ] Explain `FROM`, `RUN`, `COPY`, `CMD`, `ENTRYPOINT`, `WORKDIR`, `ENV`, `EXPOSE`.
- [ ] Create `Dockerfile` and `index.html`.
- [ ] Build `docker-day3-web:v1` and verify with `docker image ls`.
- [ ] Run Nginx on host port 8080 and test with `curl`.
- [ ] Create a Docker Hub account and verify your username.
- [ ] Tag, log in, push, and verify your image in Docker Hub.
- [ ] Pull the published image and run it on another host/port.
- [ ] Practice `ps`, `logs`, `stop`, `start`, `kill`, `rm`, `rmi`.
- [ ] Optional: run five Alpine containers and Jenkins with a volume.
- [ ] Restrict cloud firewall access and delete unused lab resources.

## Sources

- CloudDevOpsHub, **Session 32: Docker Lifecycle and Dockerfile**: https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/tree/main/Session-32-Docker-Lifecycle-Dockerfile
- Docker documentation: https://docs.docker.com/build/concepts/dockerfile/
- Dockerfile reference: https://docs.docker.com/reference/dockerfile/
- Docker Hub: https://hub.docker.com/
- Jenkins Docker guide: https://www.jenkins.io/doc/book/installing/docker/

*Rewritten for personal learning from the supplied lecture and instructor notes. Technical misconceptions were corrected, and examples are intended for a disposable learning environment.*
