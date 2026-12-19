# Day 02: Docker Containers, Nginx, Volumes and Jenkins

> **Focus:** Docker installation, image comparison, container lifecycle, Nginx, ports, persistent storage and Jenkins.  
> **Reference:** CloudDevOpsHub Batch 45, Day 2 (12 November 2026), plus the supplied lecture transcript.

## 1. Core concepts

- **Dockerfile:** Instructions to build an image.
- **Image:** Read-only template used to create containers.
- **Container:** An instance of an image; it may be running or stopped. One image can create many containers.
- **Docker host/node:** The machine or VM running the container runtime. A *node* generally means a machine participating in a cluster, not simply any machine with software installed.
- **Registry:** Stores images, such as Docker Hub or a private enterprise registry.
- **Persistence:** A container's writable layer is normally lost when that container is removed. Use volumes or bind mounts for data that must survive replacement.

**Workflow:** Write Dockerfile → `docker build` → image → `docker run` → container.

## 2. Install Docker on an Ubuntu VM

A Google Cloud Compute Engine VM is one option; a local Ubuntu machine also works. Restrict SSH access and remember to delete unused cloud resources to avoid charges.

For a basic Ubuntu lab:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo docker --version
```

The lecture also demonstrates Docker's convenience installation script. It is useful for testing, but **not recommended for production installation** without reviewing it. The `--dry-run` option belongs to that script, not to arbitrary shell commands:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
less get-docker.sh                # inspect before execution
sudo sh get-docker.sh --dry-run   # preview script actions
# For a disposable test VM only, after reviewing:
# sudo sh get-docker.sh
```

**Important:** Do not assume the script works on every OS, including Windows. For managed servers, use the official installation instructions and pinned packages. In this guide, use `sudo docker` unless your account has Docker access; membership in the `docker` group is effectively root-level access.

## 3. Why Docker images are lightweight

Containers share the host kernel and package application user-space dependencies rather than a complete guest operating system. This often reduces image size and startup overhead compared with VMs.

| Example | Approximate size mentioned in the lecture | Caution |
|---|---:|---|
| Ubuntu VM | 2.6 GB download / ~10 GB extracted | VM image sizes depend on provider and configuration |
| Ubuntu container image | ~163 MB | Tag, architecture, and size metric matter |
| CentOS VM / container image | ~1.4 GB / ~163 MB | Historical illustrative figures, not universal |
| Alpine container image | ~13 MB | Alpine tags and platforms differ |

**Alpine in production:** Yes, when tested and compatible. Its `musl` C library can cause issues with software expecting `glibc`. Smaller is not automatically safer or faster at runtime.

**Portability nuance:** Linux images require a compatible Linux kernel/runtime and CPU architecture. Docker Desktop on Windows/macOS typically uses a Linux VM; environment-specific settings and external services still matter.

### Try three images

```bash
sudo docker pull ubuntu:24.04
sudo docker pull alpine:3.20
sudo docker pull nginx:stable
sudo docker image ls
sudo docker run --rm -it ubuntu:24.04 bash
sudo docker run --rm -it alpine:3.20 sh
```

CentOS images and tags vary in maintenance status; for a modern RPM-based comparison, consider an actively maintained Rocky Linux or AlmaLinux image.

## 4. Essential commands

| Task | Command |
|---|---|
| Check Docker | `sudo docker version` |
| Download image | `sudo docker pull nginx:stable` |
| List images | `sudo docker images` |
| List running containers | `sudo docker ps` |
| List all containers | `sudo docker ps -a` |
| View logs | `sudo docker logs <container>` |
| Start stopped container | `sudo docker start <container>` |
| Stop running container | `sudo docker stop <container>` |
| Remove stopped container | `sudo docker rm <container>` |
| Force-remove container | `sudo docker rm -f <container>` |
| Remove unused image | `sudo docker rmi <image>` |
| Run command inside container | `sudo docker exec -it <container> sh` |

> Removing an image may fail if existing containers reference it. Stop and remove containers before deleting their image when appropriate.

## 5. Practical lab: Run an Nginx website

### A. Start a web server

```bash
sudo docker pull nginx:stable
sudo docker run -d --name salman-web -p 8080:80 nginx:stable
sudo docker ps
```

- `-d`: detached mode (runs in background).
- `--name`: gives the container a recognizable name.
- `-p 8080:80`: **host port 8080** forwards to **container port 80**.
- `nginx:stable`: image and tag.

Test on the VM:

```bash
curl http://localhost:8080
sudo docker logs salman-web
```

From your browser, visit `http://<VM_EXTERNAL_IP>:8080` **only if** the cloud firewall permits TCP 8080 and the VM has a reachable public IP. Restrict access to your own IP for a learning lab.

### B. Customize the webpage with a bind mount

Create a host directory and an HTML page:

```bash
mkdir -p "$HOME/docker-nginx-html"
cat > "$HOME/docker-nginx-html/index.html" <<'HTML'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Docker Lab</title></head>
<body><h1>Hello from Salman's Docker Lab!</h1></body>
</html>
HTML
```

Replace the earlier container with one that serves your HTML:

```bash
sudo docker rm -f salman-web
sudo docker run -d \
  --name salman-web \
  -p 8080:80 \
  -v "$HOME/docker-nginx-html:/usr/share/nginx/html:ro" \
  nginx:stable

curl http://localhost:8080
```

**Bind mount:** `-v host_path:container_path:ro` exposes host files inside the container as read-only. Edit `index.html` on the host and refresh the page. For static HTML, Nginx usually serves the change without restarting the container.

> Bind mounts and Docker-managed named volumes are different. Both can persist data outside a container's writable layer; a bind mount points to a specific host path. Never rely on a container's writable layer for important data.

## 6. Common mistakes and fixes

| Symptom | Likely cause and fix |
|---|---|
| `docker run nginx` keeps terminal busy | Foreground mode; use `-d` to detach. `Ctrl+C` can stop the foreground container. |
| Nginx works on VM but not browser | Missing `-p`, cloud firewall rule, VM firewall rule, or wrong IP/port. |
| `port is already allocated` | Another process/container uses the host port. Try `-p 8081:80`. |
| Container name already in use | Use `docker start <name>`, remove the old container, or choose a new name. |
| `docker rm` refuses running container | Stop first with `docker stop`, or use `docker rm -f` carefully. |
| Website shows 403 Forbidden | Check that `index.html` exists in the mounted directory and permissions allow Nginx to read it. |
| Container exits immediately | Inspect `docker ps -a` and `docker logs <name>`. |
| Permission denied for Docker socket | Use `sudo docker` or configure access deliberately. |

**Port rule:** Two containers cannot both bind the same host IP and TCP port simultaneously. They *can* both listen on port 80 internally if you map them to different host ports.

## 7. Bonus: Run Jenkins in Docker

Jenkins is an optional exercise from this lecture. The official LTS image is a better starting point than an unqualified `jenkins` image.

```bash
sudo docker volume create jenkins_home
sudo docker run -d \
  --name jenkins-lab \
  -p 8081:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk17

sudo docker ps
sudo docker logs jenkins-lab
```

Open `http://localhost:8081` on the host, or `http://<VM_EXTERNAL_IP>:8081` if network access is explicitly configured. Avoid exposing Jenkins publicly for a basic lab. Port 50000 is needed only for certain inbound agent configurations and can be omitted otherwise.

Retrieve the initial administrator password:

```bash
sudo docker exec jenkins-lab \
  cat /var/jenkins_home/secrets/initialAdminPassword
```

Then follow the Jenkins setup wizard. The named volume `jenkins_home` preserves Jenkins state when the container is recreated. Keep that password private.

## 8. Interview quick revision

1. **Can one image create multiple containers?** Yes, each container has its own writable layer and runtime state.
2. **What does `-d` do?** Runs the container detached from your terminal.
3. **What does `-p 8080:80` mean?** Map host port 8080 to container port 80.
4. **What does `--name` do?** Assigns a memorable container name.
5. **What does `-v` do?** Mounts a bind path or named volume inside a container.
6. **`docker run` vs `docker start`?** `run` creates and starts a new container; `start` restarts an existing stopped one.
7. **`docker ps` vs `docker ps -a`?** Running containers vs all containers.
8. **Why use `docker logs`?** To inspect a container's stdout/stderr output.
9. **Why use `docker exec`?** To run a command inside a running container.
10. **Does a Linux image work on every OS?** Not directly: Linux containers need a compatible Linux kernel/runtime and CPU architecture; Docker Desktop provides a Linux VM on Windows/macOS.

## 9. Scenario-based interview practice

1. **Nginx container runs but page is unreachable:** Check `docker ps`, `docker logs salman-web`, `docker port salman-web`, `curl localhost:8080`, then firewall/IP rules.
2. **`-d` returned immediately:** That is expected; verify with `docker ps` and logs.
3. **Container exits immediately:** Check `docker ps -a`, exit code, logs, and the main process/entrypoint.
4. **HTML edits do not appear:** Verify the bind mount path, correct `index.html`, permissions and browser cache.
5. **Data disappeared after recreation:** Store persistent state in a named volume or bind mount; restore from backups if needed.
6. **App listens on 3000, host needs 8080:** Publish `-p 8080:3000` and ensure app binds to `0.0.0.0` inside the container.
7. **Need to inspect a running container:** `docker exec -it <name> sh` (or `bash` if installed).
8. **`/bin/bash` not found:** Try `/bin/sh`; minimal images often lack Bash.
9. **Choosing Alpine for production:** Test libc compatibility, packages, certificates, patching and runtime behavior.
10. **Works on my machine:** Build and promote the same image digest; validate configuration, platform and external dependencies.
11. **Two Nginx containers:** Use different names and host ports, e.g. `-p 8081:80` and `-p 8082:80`.
12. **Find container image:** `docker inspect <name>`; check `Config.Image` and image ID.
13. **Host port conflict:** Choose a free port or stop/reconfigure the existing service safely.
14. **Share editable website files:** Use `-v "$PWD/html:/usr/share/nginx/html:ro"` with an existing `html` directory.
15. **Application errors despite running container:** Check logs, environment variables, mounts, dependencies and health checks.
16. **Graceful restart:** `docker stop <name>` then `docker start <name>`.
17. **Container removed, named volume remains:** Check `docker volume ls`; reuse the same volume, avoiding prune commands.
18. **New image built but old app still running:** Recreate the container using the new image; a build does not update existing containers.
19. **Deployment failure investigation:** Collect `docker ps -a`, `docker logs`, `docker inspect`, and deployment timestamps.
20. **Static site demo:** Create `index.html`, pull Nginx, mount the folder, map the port, test with `curl`, and review logs.

### Useful diagnostics

```bash
sudo docker port salman-web
sudo docker inspect salman-web
sudo docker logs --tail 50 salman-web
sudo docker volume ls
sudo docker stats --no-stream
```

## 10. Practice checklist

- [ ] Install Docker and verify its version.
- [ ] Pull Ubuntu, Alpine and Nginx; compare their image sizes.
- [ ] Pull `nginx:stable` and inspect images.
- [ ] Run Nginx detached on host port 8080.
- [ ] Open the default Nginx page and inspect logs.
- [ ] Create a custom `index.html` and bind mount it.
- [ ] Stop, start and remove a container.
- [ ] Trigger a port conflict, then resolve it using port 8081.
- [ ] Optional: launch Jenkins and retrieve the initial password.
- [ ] Stop/delete unused cloud VMs and close unnecessary firewall ports.

**Suggested GitHub path:** `02-docker-commands/Day-02-Docker-Containers-Practical.md`

## Sources

- [CloudDevOpsHub Session 31: Docker Installation and Basics](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/blob/main/Session-31-Docker-Installation-Basics/README.md)
- [CloudDevOpsHub Batch 45 Day 2 lecture notes](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/blob/main/Session-31-Docker-Installation-Basics/Day-2%20of%20Docker%20Basic%20to%20Intermediate%20with%20Batch-45%20_%2012th%20Nov%202026%20at%208AM%20IST.md)

## Further reading

- [Docker documentation](https://docs.docker.com/)
- [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [Jenkins Docker installation](https://www.jenkins.io/doc/book/installing/docker/)

*Adapted from the user-supplied transcript and Day 2 reference notes; technical claims were clarified and examples were made reproducible.*
