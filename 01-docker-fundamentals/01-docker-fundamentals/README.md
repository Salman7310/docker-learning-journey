# Day 01: Docker Fundamentals and Containerization

> **Learning series:** Docker Learning Journey  
> **Session reference:** Docker Batch 44, 3 August 2026  
> **Goal:** Understand why containers exist, how Docker works, and run your first containers.

## Learning outcomes

By the end of this lesson, you should be able to:
- Explain the **"works on my machine"** problem.
- Compare virtual machines and containers.
- Describe Docker client, daemon, images, containers, and registries.
- Install Docker on an Ubuntu VM and run `hello-world` and Ubuntu.
- Explain where Kubernetes fits into a container-based architecture.

## 1. Why Docker?

Applications may work on a developer's laptop but fail in QA or production because runtime versions, libraries, environment variables, operating-system packages, or configuration differ.

**Docker** is a platform for building, distributing, and running applications in containers. A container packages application code with its user-space dependencies while **sharing the host kernel** (or the kernel of a lightweight Linux VM on Docker Desktop).

**Typical workflow:**

1. Write application code and a `Dockerfile`.
2. Build a versioned image.
3. Push the image to a registry.
4. Pull and run that same image in test and production, with environment-specific secrets and configuration supplied at runtime.

> Docker greatly improves reproducibility, but does not guarantee identical behavior across different CPU architectures, kernels, network policies, external services, or configurations.

## 2. Virtual machines vs containers

| Dimension | Virtual machine | Container |
|---|---|---|
| Isolation | Virtualized hardware and guest OS | Isolated processes using OS features such as namespaces and cgroups |
| Kernel | Each VM has its own guest kernel | Shares the host's kernel |
| Typical footprint | Often GBs including guest OS | Often MBs to hundreds of MBs, depending on image |
| Startup | Usually slower | Usually faster |
| Portability | VM image and hypervisor compatibility | Image plus compatible runtime, OS/kernel and CPU architecture |
| Best fit | Strong OS separation, different guest OS, legacy workloads | Reproducible application packaging, microservices, CI/CD |

**Important:** Containers do not make VMs obsolete. Production container hosts are frequently cloud VMs. Size claims such as “Ubuntu image = 161 MB” or “Alpine = 13 MB” vary by image tag, platform, and measurement method. Check actual sizes with `docker image ls`.

## 3. Docker architecture

| Component | Responsibility |
|---|---|
| Docker CLI/client | Accepts commands such as `docker run`, `docker pull`, `docker build` |
| Docker daemon (`dockerd`) | Docker Engine service that manages images, networks, volumes and containers |
| Docker host | Machine or VM where the engine runs |
| Registry | Stores and distributes images (Docker Hub, Amazon ECR, Azure Container Registry, Google Artifact Registry) |
| Docker image | Immutable, layered template containing filesystem and metadata |
| Docker container | Created instance of an image; may be running, stopped, or exited |
| Dockerfile | Text instructions to build an image |

### What happens with `docker run hello-world`?

1. The client asks Docker Engine to create and start a container.
2. The daemon checks for the required image locally.
3. If missing, Docker pulls it from the configured registry (Docker Hub by default for unqualified image names).
4. Docker creates and starts the container from the image.
5. The container prints its message and exits successfully.

**Image vs container:** An image is a blueprint; a container is an instance created from it. A container does not have to remain running.

## 4. Dockerfile, image, container: a tiny example

Create a file named `Dockerfile`:

```dockerfile
FROM alpine:3.20
CMD ["echo", "Hello from my Docker image!"]
```

Build and run it:

```bash
docker build -t docker-day1:1.0 .
docker run --rm docker-day1:1.0
```

- `FROM` selects a base image.
- `CMD` sets the default command.
- `-t` gives the image a name and tag.
- `--rm` removes the container after it exits.

> The conventional filename is `Dockerfile` without an extension, but Docker can use another filename via `docker build -f path/to/file`.

## 5. Registries and image security

- **Docker Hub:** Common public registry; prefer trusted publishers and official images where available.
- **Amazon ECR / Azure Container Registry / Google Artifact Registry:** Common choices for private enterprise images.
- Use least-privilege registry access, image scanning, pinned versions or digests, and avoid storing secrets in images.
- A private registry is not automatically restricted to a private network; configure network access and IAM appropriately.
- Alpine can reduce image size, but its `musl` libc may be incompatible with some binaries. Choose base images based on application requirements, not size alone.

## 6. Docker, Compose and Kubernetes

- **Docker Engine:** Builds and runs containers on a host.
- **Docker Compose:** Defines and runs multi-container applications, typically using a `compose.yaml` file.
- **Kubernetes:** Orchestrates containerized workloads across clusters, supporting scheduling, scaling, service discovery, rolling updates, and self-healing.
- **Docker Swarm:** An alternative container orchestration system.

**Accuracy note:** Modern Kubernetes typically uses runtimes such as `containerd` or CRI-O via the Container Runtime Interface; Kubernetes does not require Docker Engine. Docker does not inherently run on Kubernetes.

## 7. Monoliths and microservices

**Monolith:** Application components are deployed together. A failure may affect the whole application, but good fault handling can limit impact.

**Microservices:** Services are independently deployable and communicate through APIs or messaging. Containers are useful for packaging them, but microservices can still fail together due to shared dependencies or cascading failures.

Example: a web frontend, API, worker, and database can run in separate containers. Use volumes for persistent database data and a network for communication.

## 8. Hands-on lab: Ubuntu 24.04 VM

### A. Provision a VM

For example, create a **Google Compute Engine** VM running Ubuntu 24.04 LTS. Choose a suitable machine size and disk, allow SSH only from trusted sources, and avoid enabling HTTP/HTTPS firewall rules unless your lab needs them. Cloud resources may incur charges: stop or delete them after practice.

### B. Install Docker

For a basic Ubuntu learning VM, install the distribution package:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo docker --version
sudo systemctl status docker --no-pager
```

> Ubuntu's `docker.io` version may differ from Docker's official upstream packages. You do **not** need to switch to root using `sudo -i`. Use `sudo docker ...` for this lab. Membership in the `docker` group grants root-equivalent privileges.

### C. First commands

```bash
# Check the installation
sudo docker info

# Run a test image
sudo docker run --rm hello-world

# Pull and list images
sudo docker pull ubuntu:24.04
sudo docker image ls

# Open an interactive Ubuntu shell
sudo docker run --rm -it ubuntu:24.04 bash
# Inside the container:
cat /etc/os-release
exit

# Inspect containers, including exited ones
sudo docker ps
sudo docker ps -a

# Try a minimal Alpine container
sudo docker run --rm alpine:3.20 cat /etc/os-release
```

**Expected observations:** `hello-world` prints a confirmation and exits; the Ubuntu command opens a shell; `docker image ls` lists downloaded images. Exact output and sizes depend on your environment.

### D. Optional resource comparison

```bash
sudo docker image ls
sudo docker stats --no-stream
free -h
```

Record image sizes, VM RAM allocation, and running-container memory usage. Do not compare an image's compressed download size directly with an entire VM's disk usage as though they were equivalent metrics.

## 9. Interview questions and concise answers

1. **What is Docker?** A platform for building, shipping and running containerized applications.
2. **Why use Docker?** To make dependencies and runtime packaging consistent across environments.
3. **What is containerization?** Running applications as isolated processes with packaged user-space dependencies.
4. **VM vs container?** A VM has a guest OS/kernel; a Linux container shares the host kernel.
5. **Why do containers start quickly?** They usually start processes rather than booting a full guest OS.
6. **What is an image?** A read-only, layered template for creating containers.
7. **What is a container?** An instance of an image that can run or exit.
8. **What is Docker Hub?** A public image registry that also supports private repositories.
9. **What is a registry?** A service that stores and distributes container images.
10. **What is a Dockerfile?** Build instructions for a container image.
11. **What is `dockerd`?** The Docker daemon managing Docker objects and operations.
12. **What is the Docker client?** CLI/API client communicating with the daemon.
13. **Explain Docker architecture.** Client requests operations from the daemon, which manages local objects and interacts with registries.
14. **What does `docker run hello-world` do?** Finds or pulls an image, creates a container, runs it and prints output.
15. **Image vs container?** Template versus instance.
16. **What is Alpine?** A small Linux distribution commonly used as a base image.
17. **Why choose Alpine?** Potentially smaller downloads and footprint, if dependencies are compatible.
18. **What is orchestration?** Automated scheduling, deployment, scaling and lifecycle management of containers.
19. **Why Kubernetes?** To operate containerized workloads reliably across multiple nodes.
20. **Kubernetes vs Swarm?** Kubernetes offers a broad orchestration ecosystem; Swarm is simpler but has different adoption and feature trade-offs.

## 10. Scenario-based interview practice

| Scenario | Practical answer |
|---|---|
| 1. Works locally, fails in production | Build and test the same image across environments; check configuration and external dependencies. |
| 2. Image is 2 GB | Inspect layers; use multi-stage builds, `.dockerignore`, smaller compatible bases and fewer build artifacts. |
| 3. Move from AWS to Azure | Move OCI-compatible images, then adapt cloud-specific networking, storage, IAM and deployment settings. |
| 4. Dev/QA/UAT/prod consistency | Promote one immutable image digest, varying only required runtime configuration. |
| 5. 500 applications | Evaluate containerization per workload; keep VMs where isolation or compatibility requires them. |
| 6. Offline, image absent | Pre-pull or load the image from an archive; otherwise a registry pull cannot succeed. |
| 7. No public application images | Use a private registry with IAM, scanning and network restrictions. |
| 8. Container deleted | Recreate from the image; restore persistent state from volumes or backups. |
| 9. One microservice crashes | Design retries, timeouts, isolation and graceful degradation; failures can cascade. |
| 10. Avoid untrusted Hub images | Use approved publishers, pin digests, scan images and enforce policies. |
| 11. Does Docker replace VMs? | No; containers commonly run on cloud VMs. |
| 12. Fast scale-out needed | Use prebuilt images, readiness checks and orchestration; startup still depends on the app. |
| 13. Repeatable deployments | Use versioned images and automated CI/CD promotion. |
| 14. Thousands of containers | Use Kubernetes or another orchestrator. |
| 15. Laptop lacks RAM | Use a suitably sized cloud VM or optimize local Docker Desktop resource limits. |
| 16. Slow CI image downloads | Optimize layers, caching, multi-stage builds and registry locality. |
| 17. Images must stay private | Use private endpoints/networking plus registry IAM and audit controls. |
| 18. Developer changes code | Rebuild and retag the image; redeploy instead of patching running containers. |
| 19. Frontend, API and database | Use separate services/containers as appropriate, with networks and persistent volumes. |
| 20. Why not install manually? | Containers improve reproducibility, rollback, CI/CD automation and deployment consistency. |

## 11. Day-01 exercises and checklist

- [ ] Explain Docker in your own words in 2 sentences.
- [ ] Install Docker on Ubuntu or a local learning environment.
- [ ] Run `hello-world`, Ubuntu and Alpine.
- [ ] Capture `docker image ls` and `docker ps -a` output.
- [ ] Write down three differences between VMs and containers.
- [ ] Build and run the sample `Dockerfile`.
- [ ] Answer five interview questions without looking at the notes.

**Suggested repo location:** `01-docker-fundamentals/Day-01-Docker-Fundamentals.md`

## Sources and further reading

- [CloudDevOpsHub: Docker Batch 44 Day 1 notes](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/blob/main/Session-30-Docker-Introduction/%F0%9F%9A%80%20Day-1%20of%20Docker%20Batch-44%20%7C%203rd%20Aug%202026%20%3A%20Docker%20Fundamentals%20%26%20Containerization%20Basics.md)
- [CloudDevOpsHub: Session 30 README](https://github.com/CloudDevOpsHub/MultiCloud-DevOps-AI-Challenge/blob/main/Session-30-Docker-Introduction/README.md)
- [Docker documentation](https://docs.docker.com/)

*Adapted and reorganized for personal study; examples and technical clarifications added. Source material credited above.*
