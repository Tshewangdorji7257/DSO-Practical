# Practical Report: Jenkins, Networking & Data Persistence

**Date:** 16 April 2026
**Subject:** Jenkins Automation, Docker Networking & Container Data Persistence
**Report Type:** Practical

---

## 1. Introduction

This session covered three interconnected topics essential to real-world DevOps workflows: Jenkins as a CI/CD automation tool, networking concepts relevant to Docker container access, and data persistence strategies to ensure container data survives restarts and failures. A Python/Flask stack was also introduced as a practical application context.

---

## 2. Objectives

- Understand what Jenkins is and its role in the CI/CD pipeline.
- Learn how MAC addresses function in network identity.
- Understand the two methods of accessing a Docker container's UI.
- Distinguish between volatile (RAM) and non-volatile (persistent) storage.
- Learn how to mount a volume to persist Jenkins data across container restarts.

---

## 3. Jenkins

### 3.1 What is Jenkins?

Jenkins is an open-source **automation server** used to automate the building, testing, and delivery of software. It is one of the most widely used CI/CD tools in DevOps environments.

| Aspect | Detail |
|---|---|
| **Type** | Automation / CI/CD server |
| **Primary Use** | Automate build, test, and delivery pipelines |
| **Language** | Java-based; supports pipelines written in Groovy |
| **Deployment** | Commonly run as a Docker container |
| **Plugin Ecosystem** | Thousands of plugins for integrating with Git, Docker, Slack, AWS, and more |

### 3.2 What Jenkins Does NOT Do

Jenkins automates the **build, test, and delivery** stages of the software pipeline — it does **not** deploy itself. Jenkins must be set up and configured externally (e.g., via Docker or a server installation) before it can automate other processes.

```
Developer pushes code
        │
        ▼
    Jenkins picks up change
        │
        ├──▶ Build the application
        ├──▶ Run automated tests
        └──▶ Deliver/package the artifact
                    │
                    ▼
          (Deployment tool / manual step)
```

---

## 4. Networking

### 4.1 MAC Address

A **MAC address (Media Access Control address)** is a unique hardware identifier assigned to a network interface card (NIC) on a device.

| Property | Detail |
|---|---|
| **Full Name** | Media Access Control address |
| **Purpose** | Uniquely identifies a device on a local network |
| **Format** | 6 pairs of hexadecimal digits — e.g., `00:1A:2B:3C:4D:5E` |
| **Assigned By** | Manufacturer (burned into the hardware) |
| **Scope** | Local network only (does not route across the internet) |
| **vs IP Address** | IP = logical, can change; MAC = physical, fixed to the hardware |

---

### 4.2 Accessing Docker Container UI

There are two ways to access a Docker container's web interface (UI) from outside the container:

#### Method 1 — Via the Internet
The container is exposed publicly through a cloud provider or public-facing server. The UI is accessed through the container's public IP or domain name over the internet.

#### Method 2 — Port Mapping with the Docker Host (External IP)
The container's internal port is mapped to a port on the Docker host machine, making the UI accessible via the host's external IP address.

```bash
docker run -p 8080:8080 jenkins/jenkins
```

| Part | Meaning |
|---|---|
| `-p 8080:8080` | Map host port `8080` to container port `8080` |
| `jenkins/jenkins` | The official Jenkins Docker image |

Access the UI at: `http://<host-external-IP>:8080`

```
Browser (user)
      │
      ▼
Host Machine (external IP : 8080)
      │   [port mapping]
      ▼
Container (internal port : 8080)
      │
      ▼
Jenkins UI
```

Port mapping is the standard approach for local and on-premise deployments where the container is not exposed directly to the internet.

---

## 5. Data Persistence

### 5.1 Volatile vs Non-Volatile Storage

| Property | RAM (Volatile) | Hard Drive / Disk (Non-Volatile) |
|---|---|---|
| **Data survives power loss?** | No | Yes |
| **Data survives container restart?** | No | Yes |
| **Speed** | Very fast | Slower |
| **Use case** | Active computation, temporary state | Long-term data storage |

By default, **all data written inside a Docker container is stored in the container's writable layer**, which is lost when the container stops or is removed. This is the volatile behaviour of containers.

---

### 5.2 Why Persistence Matters for Jenkins

Jenkins stores critical data locally — including:
- Build history and logs
- Pipeline configurations
- Plugin settings
- Credentials

Without persistence, all of this is lost every time the Jenkins container is restarted or recreated. This makes data persistence a **non-negotiable requirement** for any production Jenkins setup.

---

### 5.3 Persisting Jenkins Data with a Volume Mount

To persist Jenkins data, a local directory on the host machine is created and **mounted as a volume** into the container. Docker then writes data to the host's filesystem instead of the container's temporary layer.

**Step 1 — Create a local directory on the host:**
```bash
mkdir my-jenkins-data
```

**Step 2 — Run Jenkins with the volume mounted:**
```bash
docker run -p 8080:8080 \
  -v $(pwd)/my-jenkins-data:/var/jenkins_home \
  jenkins/jenkins
```

| Flag / Part | Meaning |
|---|---|
| `-v` | Volume flag — mounts a host directory into the container |
| `$(pwd)/my-jenkins-data` | The local host directory to use for storage |
| `/var/jenkins_home` | The path inside the container where Jenkins stores its data |

```
Container (Jenkins)
        │
        │ writes data to /var/jenkins_home
        │
        ▼
Host Machine (my-jenkins-data/)   ←── persists on disk
```

Now, even if the container is stopped, removed, or recreated, the Jenkins data remains safe in `my-jenkins-data/` on the host and is remounted automatically when the container runs again.

---

## 6. Related Stack: Python, Flask & pip

The session also introduced a Python-based web application stack used in conjunction with Docker:

| Tool | Role |
|---|---|
| **Python** | Programming language for writing the application |
| **Flask** | Lightweight Python web framework for building web APIs and UIs |
| **pip** | Python's package installer — used to install Flask and other dependencies |

This stack is commonly containerised with Docker, where the `Dockerfile` installs dependencies via `pip` and runs a Flask application inside the container. It serves as a practical example of an application that benefits from Docker's consistency and data persistence features.

---

## 7. Summary

This session connected three critical DevOps concepts. Jenkins provides the automation backbone of a CI/CD pipeline, handling build and test workflows — but requires careful setup including proper network access and data persistence to function reliably. Port mapping enables external access to containerised services like Jenkins, while volume mounts ensure that critical data such as build history and configurations survive container lifecycles. The Python/Flask stack illustrated how these concepts apply to real application development and deployment.

---

## 8. References

- Jenkins Official Documentation: [https://www.jenkins.io/doc](https://www.jenkins.io/doc)
- Jenkins Docker Image: [https://hub.docker.com/r/jenkins/jenkins](https://hub.docker.com/r/jenkins/jenkins)
- Docker Volumes: [https://docs.docker.com/storage/volumes](https://docs.docker.com/storage/volumes)
- Flask Documentation: [https://flask.palletsprojects.com](https://flask.palletsprojects.com)