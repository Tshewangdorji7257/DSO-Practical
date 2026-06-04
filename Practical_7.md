# Practical Report: Dockerfile — The 5-Step Skeleton

**Date:** 27 April 2026
**Subject:** Writing Dockerfiles — Instructions, Base Images & Lab Challenge
**Report Type:** Practical

---

## 1. Introduction

This session introduced the **Dockerfile** — a plain text file containing a set of instructions that Docker reads to automatically build a container image. Rather than manually configuring an environment, a Dockerfile defines every step declaratively, making builds reproducible and version-controllable. The session covered the core Dockerfile instructions and concluded with a hands-on lab challenge to write a Dockerfile for a Node.js application.

---

## 2. Objectives

- Understand the purpose and structure of a Dockerfile.
- Learn the six core Dockerfile instructions and their roles.
- Understand what a base image is and common examples.
- Apply knowledge in a lab challenge to write a Node.js Dockerfile from scratch.

---

## 3. What is a Dockerfile?

A Dockerfile is a script of instructions used by Docker to **build a custom image**. Each instruction adds a layer to the image. When the build is complete, the resulting image can be run as a container on any machine with Docker installed.

```
Dockerfile (instructions)
        │
        ▼
  docker build .
        │
        ▼
  Docker Image (built artifact)
        │
        ▼
  docker run → Container (live instance)
```

---

## 4. The Core Dockerfile Instructions

### 4.1 FROM — Base Image

```dockerfile
FROM python:3.10-slim
```

**The first and mandatory instruction in every Dockerfile.** Specifies the base image — the pre-built starting point that all subsequent instructions build upon. Every Dockerfile must begin with `FROM`.

| Part | Meaning |
|---|---|
| `python` | The official Python image from Docker Hub |
| `3.10` | Version tag — Python 3.10 specifically |
| `slim` | A lightweight variant with fewer pre-installed packages (smaller image size) |

---

### 4.2 WORKDIR — Set Working Directory

```dockerfile
WORKDIR /app
```

Sets the **working directory inside the container** for all subsequent instructions (`COPY`, `RUN`, `CMD`). Equivalent to running `cd /app` — if the directory does not exist, Docker creates it automatically.

All file operations after this point happen relative to `/app` inside the container.

---

### 4.3 COPY — Copy Files Into the Container

```dockerfile
COPY . .
```

Copies files from the **host machine** into the container's filesystem.

| Argument | Meaning |
|---|---|
| First `.` | Source — the current directory on the **host** (where `docker build` is run) |
| Second `.` | Destination — the current `WORKDIR` inside the **container** (`/app`) |

This transfers the application's source code and any other local files into the container at build time.

---

### 4.4 RUN — Execute Commands at Build Time

```dockerfile
RUN pip install flask
```

Executes a shell command **during the image build process** — not when the container runs. Used to install dependencies, configure the environment, or run setup scripts. Each `RUN` instruction adds a new layer to the image.

> **RUN vs CMD:** `RUN` executes at **build time** (once, when creating the image). `CMD` executes at **run time** (every time the container starts).

---

### 4.5 CMD — Default Start Command

```dockerfile
CMD ["python", "app.py"]
```

Defines the **default command executed when the container starts**. Uses JSON array (exec) format — the first element is the executable, followed by its arguments.

| Format | Example | Notes |
|---|---|---|
| Exec (recommended) | `CMD ["python", "app.py"]` | No shell wrapper; signals handled correctly |
| Shell | `CMD python app.py` | Runs via `/bin/sh -c`; less preferred |

Only one `CMD` is effective per Dockerfile. If multiple are defined, only the last one applies.

---

### 4.6 EXPOSE — Declare Listening Port

```dockerfile
EXPOSE 8080
```

Documents the **port number the application listens on** inside the container. This is informational — it does not publish the port to the host automatically. Actual port publishing is done at runtime with the `-p` flag:

```bash
docker run -p 8080:8080 my-image
```

---

## 5. Summary of Dockerfile Instructions

| Instruction | When It Runs | Purpose | Example |
|---|---|---|---|
| `FROM` | Build time | Sets the base image | `FROM python:3.10-slim` |
| `WORKDIR` | Build time | Sets the working directory inside the container | `WORKDIR /app` |
| `COPY` | Build time | Copies files from host into the container | `COPY . .` |
| `RUN` | Build time | Executes commands to configure the image | `RUN pip install flask` |
| `CMD` | Run time | Default command when the container starts | `CMD ["python", "app.py"]` |
| `EXPOSE` | Documentation | Declares the port the app listens on | `EXPOSE 8080` |

---

## 6. Base Images

A **base image** is a pre-built image used as the foundation of a custom Dockerfile. It is specified in the `FROM` instruction and typically includes an OS and/or a runtime environment.

| Base Image | Description |
|---|---|
| `python` | Official Python runtime |
| `node` | Official Node.js runtime |
| `nginx` | Lightweight web/proxy server |
| `ubuntu` | Full Ubuntu Linux environment |
| `alpine` | Minimal Linux (~5MB); used for smallest possible images |

**Slim vs Alpine variants:**
- `python:3.10-slim` — Debian-based, fewer extras than the full image, good compatibility.
- `python:3.10-alpine` — Alpine-based, smallest footprint, but some packages may require extra steps to compile.

---

## 7. Lab Challenge: Dockerfile for a Node.js Application

### 7.1 Task

Write a Dockerfile to containerise a Node.js web server application.

### 7.2 Solution

```dockerfile
# Step 1 — Use lightweight Node.js 18 on Alpine Linux as the base image
FROM node:18-alpine

# Step 2 — Set the working directory inside the container
WORKDIR /usr/src/app

# Step 3 — Copy package files first (for efficient layer caching)
COPY package*.json ./

# Step 4 — Install Node.js dependencies
RUN npm i

# Step 5 — Declare the port the app will listen on
EXPOSE 8080

# Step 6 — Start the application when the container runs
CMD node server.js
```

### 7.3 Instruction-by-Instruction Explanation

| Instruction | Explanation |
|---|---|
| `FROM node:18-alpine` | Uses Node.js version 18 on Alpine Linux — minimal image size for production efficiency |
| `WORKDIR /usr/src/app` | Sets `/usr/src/app` as the working directory; all subsequent operations happen here |
| `COPY package*.json ./` | Copies `package.json` and `package-lock.json` before the rest of the code — enables Docker layer caching so `npm i` only re-runs when dependencies change |
| `RUN npm i` | Installs all Node.js dependencies listed in `package.json` at build time |
| `EXPOSE 8080` | Documents that the Node.js server listens on port 8080 |
| `CMD node server.js` | Starts the Node.js server when the container launches |

### 7.4 Why Copy `package*.json` Before the Rest of the Code?

Copying dependency files separately before copying all source code is a **Docker layer caching optimisation**:

```
Layer 1: FROM node:18-alpine          ← rarely changes
Layer 2: WORKDIR /usr/src/app         ← rarely changes
Layer 3: COPY package*.json ./        ← only changes when dependencies change
Layer 4: RUN npm i                    ← only re-runs if Layer 3 changed
Layer 5: (COPY . . if added)          ← changes frequently (source code)
Layer 6: CMD node server.js           ← rarely changes
```

If only source code changes but `package.json` stays the same, Docker reuses the cached `npm i` layer — significantly speeding up subsequent builds.

---

## 8. Summary

A Dockerfile defines the complete blueprint for building a Docker image in a repeatable, automated way. The six core instructions — `FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD`, and `EXPOSE` — cover the full lifecycle from selecting a base environment to starting the application. The Node.js lab challenge applied all these concepts in a real configuration, including the important best practice of separating dependency installation from source code copying for optimal build caching.

---

## 9. References

- Dockerfile Reference: [https://docs.docker.com/engine/reference/builder](https://docs.docker.com/engine/reference/builder)
- Docker Best Practices: [https://docs.docker.com/develop/develop-images/dockerfile_best-practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices)
- Official Node.js Docker Image: [https://hub.docker.com/_/node](https://hub.docker.com/_/node)
- Official Python Docker Image: [https://hub.docker.com/_/python](https://hub.docker.com/_/python)