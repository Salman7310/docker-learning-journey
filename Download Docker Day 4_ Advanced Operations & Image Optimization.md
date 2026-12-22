# Docker Learning Journey: Day 04 - Advanced Operations and Image Optimization

> **Focus:** Docker lifecycle, troubleshooting, save/load, commit, safe cleanup, restart policies, multi-stage builds, and Docker AI.  
> **Sources:** Supplied lecture transcript and CloudDevOpsHub Batch 45 instructor notes (16 November 2026).  
> **Learning goal:** Be able to perform the complete Docker workflow without copying commands blindly.

## 1. Big picture: daily Docker workflow

```text
Dockerfile --build--> Image --run--> Container
                       |  ^           |
                  tag/push/pull   start/stop/restart
                       |              |
                    Registry       inspect/logs/stats
                       |
                save/load TAR backup

Container --commit--> New image (use mainly for experiments)
```

- **Image:** reusable, read-only template.
- **Container:** instance of an image; may be created, running, paused, exited, or removed.
- `docker create` creates a container **without starting it**. `docker start` starts it. `docker run` does both.
- **Pending** and **CrashLoopBackOff** are Kubernetes terms, not normal Docker container lifecycle states.

## 2. Prepare a safe practice environment

Use Docker Desktop on Windows/macOS or Docker Engine on a Linux machine/VM. On Windows, Docker Desktop commonly uses WSL 2. Ensure virtualization and WSL are configured and that the machine has adequate resources. The lecture's “50% free RAM/CPU” is a rough suggestion, not a universal requirement. If using AWS EC2 or Google Compute Engine, configure budget alerts and delete unused VMs, disks and snapshots after the lab.

```bash
docker --version
docker info
docker ps -a
docker image ls
```

On Linux, prepend `sudo` if required. Only trusted users should be granted access to the Docker socket because it is effectively root-level access.

## 3. Daily lifecycle commands

| Task | Command | What to remember |
|---|---|---|
| Create without starting | `docker create --name demo nginx:stable` | Container exists but is not running |
| Start existing | `docker start demo` | Does not create another container |
| List running/all | `docker ps` / `docker ps -a` | Includes exited containers with `-a` |
| Stop gracefully | `docker stop demo` | Requests graceful shutdown |
| Restart | `docker restart demo` | Stops then starts |
| Kill | `docker kill demo` | Sends SIGKILL by default; can still be started later |
| Pause/resume | `docker pause demo` / `docker unpause demo` | Suspends/resumes processes |
| Remove | `docker rm demo` | Container must be stopped unless `-f` used |
| Temporary run | `docker run --rm alpine:3.20 echo hello` | Removes container after exit |
| Time a command | `time docker run --rm hello-world` | Linux/macOS shell timing; includes CLI overhead, not app readiness |

### Hands-on: create, start, stop, restart

```bash
docker pull nginx:stable
docker create --name day4-web -p 8080:80 nginx:stable
docker ps -a
docker start day4-web
curl http://localhost:8080
docker stop day4-web
docker start day4-web
docker restart day4-web
docker rm -f day4-web
```

If port 8080 is occupied, choose another host port (e.g. `-p 8081:80`).

## 4. Troubleshooting a slow or crashing container

A real production example from the lecture involved users unable to access an application under high load. **OOM** means out of memory. Do not assume every slowdown is OOM: confirm evidence first.

```bash
docker ps -a
docker logs --tail 100 <container>
docker logs --since 10m <container>
docker stats --no-stream
docker inspect <container>
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' <container>
docker inspect -f '{{.HostConfig.Memory}}' <container>
docker events --since 10m
```

**Troubleshooting sequence:**
1. Confirm scope: affected users, time, request errors, latency, and incident severity under your organization's rules.
2. Check container status, exit code, logs and recent deployments.
3. Check CPU, memory, host pressure and configured limits. Exit code **137** may indicate SIGKILL, including OOM, but is not proof by itself.
4. Check application dependencies, connection pools, traffic, and health checks.
5. Mitigate safely (rollback, scale, adjust limits or restart if appropriate), then investigate root cause.
6. Document root cause, prevention, alerting and load-test results.

`docker network inspect <network>` shows network membership/configuration; it is **not** the primary tool for CPU/memory diagnosis. Use `docker stats`, `docker inspect` and host/application metrics.

### Run a command without opening an interactive shell

```bash
docker run -d --name day4-shell alpine:3.20 sleep 300
docker exec day4-shell cat /etc/os-release
docker exec day4-shell ls /
docker exec -it day4-shell sh  # interactive alternative
docker rm -f day4-shell
```

## 5. Image backup: save and load

Use `docker save` for a portable **image archive** and `docker load` to restore it. A TAR archive is not a running container or a volume backup.

```bash
docker pull alpine:3.20
docker save -o alpine-backup.tar alpine:3.20
ls -lh alpine-backup.tar
docker load -i alpine-backup.tar
docker image ls alpine
```

To move the archive to another host, transfer it through an approved secure method, verify its checksum and then run `docker load`. You may store an archive in Amazon S3, but S3 is object storage, **not a container registry**; compare storage, retrieval and operational costs before claiming it is cheaper than ECR or Docker Hub.

**Interview distinction:**
- `docker save` / `docker load`: preserve image layers and tags.
- `docker export` / `docker import`: export/import a container filesystem as a flattened image, without the original image history.

## 6. Container to image: docker commit

`docker commit` captures changes in a container's writable filesystem layer into a new image. It does **not** include data stored in mounted volumes.

```bash
docker run -d --name day4-commit alpine:3.20 sleep 300
docker exec day4-commit sh -c 'echo practice > /note.txt'
docker commit day4-commit day4-snapshot:v1
docker run --rm day4-snapshot:v1 cat /note.txt
docker rm -f day4-commit
```

**Use for:** quick experiments or debugging. **For production:** record changes in a version-controlled Dockerfile, rebuild, test and publish the image so the result is reproducible.

## 7. Run multiple containers with a loop

One image can create many containers. Start with **five**, not 100, on a laptop.

```bash
docker pull alpine:3.20
for i in 1 2 3 4 5; do
  docker run -d --name "day4-alpine-$i" alpine:3.20 sleep 300
done
docker ps
docker stats --no-stream
```

Cleanup only these practice containers:

```bash
for i in 1 2 3 4 5; do docker rm -f "day4-alpine-$i"; done
```

The `sleep 300` process keeps each container alive for about five minutes. A container is **not** a full virtual machine or server; capacity depends on CPU, RAM and workload.

## 8. Docker disk usage and safe cleanup

```bash
docker system df
docker image ls -f dangling=true
docker ps -a
```

| Command | Effect |
|---|---|
| `docker rm <name>` | Removes one stopped container |
| `docker rmi <image>` | Removes a local image reference, if not needed by containers |
| `docker image prune` | Removes dangling images |
| `docker image prune -a` | Removes images unused by any container |
| `docker system prune` | Removes stopped containers, unused networks, dangling images and unused build cache |
| `docker system prune -a` | Also removes images not referenced by any container |

**Warning:** Prune is destructive. On shared/production hosts, inspect first and obtain required approval. Do **not** run `docker system prune --volumes` unless you have verified that the unused volumes contain no required data. Removing build cache can slow future builds. Dangling images are untagged images, not necessarily failed or incomplete builds.

## 9. Container auto-restart after VM reboot

Docker must start when the host boots, and the container needs a suitable restart policy.

```bash
# On Ubuntu Linux:
sudo systemctl enable --now docker

# Run a web server that returns after daemon/VM restart
# unless you intentionally stopped it:
docker run -d --name day4-restart \
  --restart unless-stopped -p 8080:80 nginx:stable

docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' day4-restart

# Change an existing container:
docker update --restart unless-stopped day4-restart
```

| Policy | Behavior |
|---|---|
| `no` | No automatic restart (default) |
| `on-failure` | Restart on nonzero exit, subject to optional retry limit |
| `always` | Restart after exit/daemon restart; manual stop is respected until daemon restart or manual start |
| `unless-stopped` | Similar, but remains stopped across daemon restarts if manually stopped |

**Test:** On a disposable VM, verify the policy, reboot the VM, reconnect, and run `docker ps` and `docker logs day4-restart`. Restart policies do not recover a terminated VM, fix application crashes, or guarantee readiness. Cleanup: `docker rm -f day4-restart`.

## 10. Dockerfile optimization and multi-stage builds

### Why optimize?

- Smaller image transfers and less storage.
- Fewer unnecessary runtime tools and dependencies.
- Better CI/CD cache behavior and potentially faster deployments.
- Image size alone does **not** guarantee faster app startup or better security.

### Important Dockerfile practices

| Instruction/technique | Practical meaning |
|---|---|
| `FROM` | Choose a maintained, compatible base (e.g. `python:3.12-slim`) |
| `RUN` | Build-time operations; combine related package install and cleanup steps |
| `COPY` | Preferred for ordinary local files |
| `ADD` | Use only if extra archive/remote-source features are needed |
| `WORKDIR` | Define working directory explicitly |
| `ENV` / `ARG` | Runtime image environment / build-time variable; neither is a secret store |
| `EXPOSE` | Documents a port; does **not** publish it |
| `CMD` / `ENTRYPOINT` | Default runtime command/arguments / executable |
| `LABEL` | Metadata; use instead of deprecated `MAINTAINER` |
| `.dockerignore` | Exclude unnecessary files from build context |

### A working two-stage Python example

Create a new directory and three files:

**`app.py`**

```python
from flask import Flask
app = Flask(__name__)

@app.get("/")
def home():
    return "Hello from an optimized Docker image!"
```

**`requirements.txt`**

```text
flask>=3,<4
```

**`Dockerfile`**

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY app.py .
ENV PATH="/opt/venv/bin:$PATH"
EXPOSE 5000
CMD ["flask", "--app", "app", "run", "--host=0.0.0.0", "--port=5000"]
```

**`.dockerignore`**

```text
.git
.env
__pycache__/
*.pyc
venv/
```

Build and test:

```bash
docker build -t day4-flask:optimized .
docker run -d --name day4-flask -p 5000:5000 day4-flask:optimized
curl http://localhost:5000
docker image ls day4-flask
docker history day4-flask:optimized
docker logs day4-flask
docker rm -f day4-flask
```

This is a **learning example** using Flask's development server; production services should use a production-grade WSGI server such as Gunicorn. For some simple Python applications, a single-stage slim image may be equally small or smaller. Multi-stage builds help most when they exclude compilers, build dependencies or intermediate artifacts.

**Lecture comparison:** An approximately **1.24 GB** image was compared with an approximately **390 MB** optimized image. These are instructor demonstration figures, not guaranteed outcomes; measure your own images. The sample multi-stage Dockerfile above is an independent reproducible exercise, not the exact instructor project.

## 11. Docker AI / Gordon: useful, but verify

The lecture demonstrated Docker Desktop's AI assistant, **Gordon**, through `docker ai` for natural-language help with containers and Dockerfiles. Availability, licensing, supported platforms, command syntax and offline operation depend on the installed Docker Desktop version and configuration. Do not assume it always works without internet.

Example prompts to try **if your installation supports it**:

- “Explain why container `day4-web` exited.”
- “Show the Docker CLI command to inspect container memory.”
- “Suggest a smaller Dockerfile for this Python application.”

**Safety:** Review suggested commands before approving execution, especially `rm`, `prune`, privileged operations, credential handling and changes to production resources. Learn the CLI first; use AI to accelerate, not replace, diagnosis.

## 12. Ten-day daily practice plan (45–60 minutes/day)

| Day | Exercise | Proof of completion |
|---|---|---|
| 1 | Pull, list, inspect and remove an image | `docker image ls` output |
| 2 | Create, start, stop, restart and remove Nginx | `docker ps -a` output |
| 3 | Write Dockerfile and build a custom image | Dockerfile and `docker build` result |
| 4 | Tag image with `v1` and `v2` | Both tags in image list |
| 5 | Log in, push and pull from Docker Hub | Registry tag and pull result |
| 6 | Save and load image TAR | Archive and restored image |
| 7 | Modify a container and `docker commit` | New image and verified file |
| 8 | Create named volume and test persistence | Data survives container recreation |
| 9 | Run Nginx with port mapping; inspect logs | `curl`, `docker port`, `docker logs` |
| 10 | Complete lifecycle + troubleshoot + safe cleanup | Commands, observations and lessons learned |

### Extra advanced challenges

- [ ] Run five Alpine containers with a Bash loop and monitor `docker stats`.
- [ ] Compare `docker save/load` with `docker commit` and explain the difference.
- [ ] Configure `unless-stopped` and test after a **disposable VM** reboot.
- [ ] Build the Python example, inspect image history, and compare with a single-stage variant.
- [ ] Run `docker system df` and identify what is safe to delete **without running broad prune commands**.
- [ ] Diagnose a deliberately stopped or failed container using `logs`, `inspect` and `stats`.

### Daily GitHub practice note template

```markdown
# Docker Practice - YYYY-MM-DD
## Objective
## Commands executed
## Expected result
## Actual result
## Error and troubleshooting
## Key learning
## Screenshot or terminal output
```

Suggested folder: `docker-learning-journey/docker-daily-practice/`.

## 13. Quick interview questions

1. **`docker run` vs `docker start`?** `run` creates a new container; `start` starts an existing one.
2. **`docker create` vs `docker run`?** `create` does not start the container; `run` does.
3. **`docker save` vs `docker export`?** Image archive with metadata/layers vs flattened container filesystem.
4. **`docker load` vs `docker import`?** Restore image archive vs create image from filesystem archive.
5. **What does `docker commit` do?** Creates an image from container filesystem changes, excluding mounted volumes.
6. **How do you troubleshoot OOM?** Inspect logs, OOM flag, exit code, stats, limits and host metrics; fix root cause.
7. **`docker exec` without interactive shell?** `docker exec NAME cat /etc/os-release`.
8. **`docker image prune` vs `docker system prune`?** Dangling images only vs several categories of unused Docker objects.
9. **Why multi-stage builds?** Keep build tools and intermediates out of final runtime image when appropriate.
10. **What is `--restart unless-stopped`?** Restarts a container unless deliberately stopped, including after daemon restart.
11. **Does `EXPOSE` publish a port?** No; use `docker run -p`.
12. **How do you run many containers from one image?** A loop, Compose or orchestration, with adequate resource planning.

## References

- [CloudDevOpsHub Session 32: Docker Lifecycle and Dockerfile](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/tree/main/Session-32-Docker-Lifecycle-Dockerfile)
- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)
- [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage/)

*Adapted from the supplied lecture and instructor notes. Repetitions removed, important inaccuracies corrected, and hands-on exercises added. Commands have not been executed against your Docker host.*
