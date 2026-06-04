# Practical Report: Docker Fundamentals & Architecture

**Date:** 5 March 2026

**Subject:** Docker, DevOps, CI/CD & Containerization

**Report Type:** Practical

---

## 1. Introduction

This practical session introduced Docker as a containerization platform and explored its role in modern DevOps workflows. The session covered Docker's core architecture, the distinction between containers and virtual machines and how Docker integrates into CI/CD pipelines to streamline software delivery.

---

## 2. Objectives

- Understand what Docker is and why it is used in modern software development.
- Learn the core components of Docker's architecture.
- Distinguish between containerization and traditional virtualization (VMs).
- Understand CI/CD concepts and how Docker supports them.
- Explore the advantages of adopting a DevOps approach.

---

## 3. Key Concepts Covered

### 3.1 What is Docker?

Docker is a platform that packages an application along with all of its dependencies — libraries, configuration files, runtime environments — into a single unit called a **container**. This container can be run identically on any machine that has Docker installed, regardless of the underlying operating system or hardware.

### 3.2 Why Use Docker?

| Benefit | Description |
|---|---|
| **Consistency** | Eliminates "works on my machine" problems by ensuring the same environment everywhere |
| **Easy Deployment** | Containers can be shipped and run with minimal configuration |
| **Isolation** | Each container runs independently, preventing conflicts between applications |
| **Lightweight** | Shares the host OS kernel; far less overhead than virtual machines |
| **CI/CD Support** | Integrates seamlessly into automated build, test, and deployment pipelines |

---

## 4. Docker Architecture

Docker follows a **client-server architecture** with the following components:

```
Docker Client
     │
     ▼
Docker Host
     │
     ▼
Docker Engine (Daemon)
     │
     ├── Images
     └── Containers
          │
          ▼
     Docker Registry (e.g., Docker Hub)
```

| Component | Role |
|---|---|
| **Docker Client** | The CLI interface through which users send commands (e.g., `docker run`, `docker build`) |
| **Docker Host** | The machine on which the Docker Engine runs |
| **Docker Engine (Daemon)** | The background service that manages containers, images, networks, and storage |
| **Images** | Read-only templates used to create containers |
| **Containers** | Running instances of images |
| **Docker Registry** | Remote storage for Docker images (Docker Hub is the default public registry) |

---

## 5. Key Containerization Concepts

- **Container** — A lightweight, standalone, executable package that includes everything needed to run a piece of software.
- **Image** — A read-only template (blueprint) used to instantiate containers.
- **Container Engine** — The software (Docker Engine) responsible for creating and managing containers.
- **Isolation** — Containers are isolated from each other and from the host system, improving security and stability.
- **Portability** — Containers can run on any system that supports Docker, across different OS environments and cloud platforms.
- **Lightweight** — Containers share the host OS kernel and do not require a full OS per instance.

---

## 6. Virtual Machines vs Docker Containers

| Feature | Virtual Machines (VMs) | Docker Containers |
|---|---|---|
| **Boot Time** | Minutes | Seconds |
| **Size** | Gigabytes (GBs) | Megabytes (MBs) |
| **OS** | Separate OS per VM | Shares host OS kernel |
| **Resource Usage** | High (full OS overhead) | Low (minimal overhead) |
| **Portability** | Less portable | Highly portable |
| **Isolation** | Strong (hardware-level) | Process-level isolation |
| **Use Case** | Full OS environments, legacy apps | Microservices, cloud-native apps |

**Summary:** Docker containers are preferred for modern, scalable applications due to their speed and efficiency, while VMs are better suited for scenarios requiring complete OS isolation.

---

## 7. CI/CD and Docker

### 7.1 Continuous Integration (CI)

CI is the practice of **automatically integrating and testing code changes** from multiple developers into a shared repository. Every commit triggers automated builds and tests, catching bugs early.

### 7.2 Continuous Delivery/Deployment (CD)

CD extends CI by **automatically delivering or deploying** the tested application to staging or production environments. It reduces manual intervention in the release process.

### 7.3 How Docker Supports CI/CD

- Docker containers ensure the **same environment** is used across development, testing, and production.
- Docker images are **versioned and reproducible**, making rollbacks straightforward.
- Docker integrates with CI/CD tools like Jenkins, GitHub Actions, and GitLab CI to automate the full software delivery lifecycle (SDLC).

---

## 8. DevOps Advantages

Adopting a DevOps approach — supported by tools like Docker — provides the following benefits:

1. **Faster Releases** — Automation reduces time-to-market for new features and fixes.
2. **Better Collaboration** — Development and operations teams work together through shared tooling and pipelines.
3. **Higher Quality** — Continuous testing catches defects early, improving overall software reliability.
4. **Reduced Errors** — Automation of repetitive tasks (builds, tests, deployments) minimises human error.
5. **Scalability** — Containerised applications can be scaled horizontally with ease.

---

## 9. Summary

This session established a foundational understanding of Docker and its role in modern software development and operations. Docker containers provide a consistent, portable, and lightweight alternative to virtual machines, making them ideal for CI/CD workflows and DevOps environments. The Docker architecture — from the client and daemon to images, containers, and registries — forms the backbone of containerised application delivery.

---

## 10. References

- Docker Official Documentation: [https://docs.docker.com](https://docs.docker.com)
- Docker Hub: [https://hub.docker.com](https://hub.docker.com)
- DevOps Handbook — Gene Kim et al.