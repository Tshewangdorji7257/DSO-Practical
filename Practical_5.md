# Practical Report: Docker Commands & Container Management

**Dates:** 26 March 2026 & 30 March 2026
**Subject:** Docker CLI — Running Containers, Management Commands & Exit Codes
**Report Type:** Practical

---

## Session 1 — 26 March 2026: Docker Commands & Container Management

### 1. Introduction

This practical session introduced hands-on Docker CLI usage, focusing on running containers interactively, inspecting the container environment, and managing images. Real Linux distributions were pulled and run as containers to demonstrate Docker's ability to isolate and run different operating system environments on a single host machine.

---

### 2. Objectives

- Run a Docker container interactively using the terminal.
- Inspect the operating system environment inside a running container.
- Exit a container and return to the host system.
- Pull and manage Docker images locally.

---

### 3. Commands Practiced

#### 3.1 Running a Container Interactively

```bash
docker run -it centos:7 bash
```
![alt text](asset/image.png)

| Flag / Argument | Meaning |
|---|---|
| `docker run` | Create and start a new container |
| `-i` | Interactive — keeps STDIN open so input can be typed |
| `-t` | TTY — allocates a pseudo-terminal (makes it feel like a real shell) |
| `centos:7` | The image to use (`centos` image, version tag `7`) |
| `bash` | The command to run inside the container (opens a Bash shell) |

This command pulls the CentOS 7 image from Docker Hub (if not already available locally) and drops the user directly into a Bash terminal inside the container.

---

#### 3.2 Checking the OS Version Inside a Container

```bash
cat /etc/*release*
```

Displays the OS release information of the environment currently running. When executed inside the CentOS 7 container, it confirms that the container is running CentOS Linux 7, independent of the host machine's operating system. This demonstrates Docker's **isolation** — the container runs its own OS environment.

![alt text](asset/image-1.png)

---

#### 3.3 Exiting the Container

```bash
exit
```
![alt text](asset/image-2.png)

Terminates the Bash session inside the container and returns the user to the host machine's terminal. Since `bash` was the main process of the container, exiting it also **stops the container**.

---

### 4. Images Downloaded in This Session

| Image | Purpose |
|---|---|
| `hello-world` | Minimal test image to verify Docker is installed and working correctly |
| `ubuntu` | Full Ubuntu Linux environment as a container |
| `mysql` | MySQL database server running inside a container |
| `centos:7` | CentOS 7 Linux environment (used in the interactive session above) |

These images are stored locally and can be listed with `docker images`.

![alt text](asset/image-3.png)

---

### 5. Summary

This session demonstrated how Docker can run isolated Linux environments interactively through the CLI. The `-it` flags are essential for any container that requires user input or shell access. Checking the OS release inside the container highlighted the power of Docker's isolation — a CentOS environment ran inside what may be a completely different host OS.

---
---

## Session 2 — 30 March 2026: Docker Commands & Exit Codes

### 1. Introduction

This session extended practical Docker CLI skills to include inspecting and managing running containers, executing commands inside live containers, running persistent background-style processes, and understanding what Docker exit codes mean for diagnosing container behaviour.

---

### 2. Objectives

- List and inspect running containers.
- Execute commands inside an already-running container.
- Run a persistent looping process inside a container.
- Understand Docker exit codes and what they indicate about how a container stopped.

---

### 3. Commands Practiced

#### 3.1 Listing Running Containers

```bash
docker ps
```
![alt text](asset/image-4.png)

Displays all **currently running** containers with details including Container ID, image name, command, creation time, status, ports, and name.

> To list **all** containers (including stopped ones), use:
> ```bash
> docker ps -a
> ```

![alt text](asset/image-5.png)

---

#### 3.2 Executing a Command Inside a Running Container

```bash
docker exec <CID> cat /etc/*
```

| Part | Meaning |
|---|---|
| `docker exec` | Run a command inside an already-running container |
| `<CID>` | Container ID (or name) of the target container |
| `cat /etc/*` | The command to execute — prints all files in `/etc/` |

Unlike `docker run` (which creates a new container), `docker exec` connects to an **existing running container** and executes a command within it. This is useful for inspecting a live container without stopping it.

---

#### 3.3 Running a Persistent Loop Inside a Container

```bash
docker run alpine sh -c "while true; do date; sleep 1; done"
```

| Part | Meaning |
|---|---|
| `alpine` | Lightweight Linux image (~5MB), ideal for testing |
| `sh -c "..."` | Run a shell command string |
| `while true; do date; sleep 1; done` | Infinite loop that prints the current date every second |

This command simulates a **long-running process** inside a container — useful for understanding how Docker manages persistent containers and how they can be stopped externally.

---

### 4. Docker Exit Codes

When a container stops, Docker records an **exit code** that indicates how and why it terminated. Understanding these codes is essential for debugging container behaviour in development and production.

| Exit Code | Signal | Cause | Description |
|---|---|---|---|
| `0` | — | Normal exit | The process completed successfully with no errors |
| `130` | SIGINT | `Ctrl + C` | The user manually interrupted the process from the terminal |
| `137` | SIGKILL | Force kill or OOM | The container was killed forcefully — either by `docker kill` or by the OS due to Out of Memory (OOM) |
| `143` | SIGTERM | `docker stop` | Docker sent a graceful termination signal, giving the process time to shut down cleanly |

![alt text](asset/image-6.png)

**Exit code calculation:** Exit codes from signals follow the formula `128 + signal number`.
- SIGINT = signal 2 → `128 + 2 = 130`
- SIGKILL = signal 9 → `128 + 9 = 137`
- SIGTERM = signal 15 → `128 + 15 = 143`

#### Graceful vs Forceful Termination

```
docker stop <CID>
    │
    ├── Sends SIGTERM → gives container 10 seconds to shut down cleanly
    │
    └── If still running after 10s → sends SIGKILL (exit code 137)

docker kill <CID>
    │
    └── Sends SIGKILL immediately → exit code 137
```

---

### 5. Additional Notes

- **Socket I/O** — To be studied further; relates to how Docker communicates between the client and the Docker daemon via a Unix socket (`/var/run/docker.sock`).
- **Jenkins** — To be installed; an open-source automation server widely used for CI/CD pipelines, often run as a Docker container itself.

---

### 6. Summary

This session built on foundational Docker knowledge by introducing commands to inspect and interact with running containers (`docker ps`, `docker exec`) and to simulate persistent processes. Understanding Docker exit codes is a critical skill for diagnosing why containers stop unexpectedly — whether due to user interruption, out-of-memory errors, or graceful shutdowns. These concepts are directly applicable to debugging real-world containerised applications and CI/CD pipelines.

---

## References

- Docker CLI Reference: [https://docs.docker.com/engine/reference/commandline/cli](https://docs.docker.com/engine/reference/commandline/cli)
- Docker Exit Codes: [https://docs.docker.com/engine/reference/run/#exit-status](https://docs.docker.com/engine/reference/run/#exit-status)
- Alpine Linux Image: [https://hub.docker.com/_/alpine](https://hub.docker.com/_/alpine)
- Jenkins Official Site: [https://www.jenkins.io](https://www.jenkins.io)