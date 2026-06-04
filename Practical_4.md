# Practical Report: Docker Deep Dive & Cloud Computing

**Date:** 23 March 2026
**Subject:** Docker Containers vs Images, Docker Editions & Cloud Computing (IaaS, PaaS, SaaS)
**Report Type:** Practical

---

## 1. Introduction

This session provided a deeper understanding of Docker's core concepts specifically the distinction between images and containers and introduced the two editions of Docker available for different use cases. The session then extended into Cloud Computing, covering the three primary service models: IaaS, PaaS, and SaaS.

---

## 2. Objectives

- Clearly distinguish between a Docker Image and a Docker Container.
- Understand the difference between Docker Community Edition and Enterprise Edition.
- Understand what Cloud Computing is and why it is used.
- Learn the three cloud service models: IaaS, PaaS, and SaaS, with real-world examples.

---

## 3. Docker Deep Dive

### 3.1 Container vs Image

These two terms are central to Docker and are often confused. They refer to different stages in the Docker workflow:

| | Docker Image | Docker Container |
|---|---|---|
| **Definition** | A read-only blueprint or template | A live, running instance of an image |
| **State** | Static — does not change at runtime | Dynamic — active process running on the host |
| **Created By** | A `Dockerfile` (build instructions) | The `docker run` command |
| **Analogy** | A class definition in programming | An object instantiated from that class |
| **Persistence** | Stored in a registry or locally | Exists while running; can be stopped/removed |

**Key relationship:** An image is built once and can be used to spin up many containers. The image itself is never modified by running containers — each container gets its own isolated writable layer on top of the read-only image.

```
Dockerfile  ──build──▶  Image  ──run──▶  Container (live instance)
                          │
                          └──run──▶  Container (another instance)
                          │
                          └──run──▶  Container (and another...)
```

---

### 3.2 Docker CE vs Docker EE

Docker is available in two editions, suited to different environments and use cases:

| Feature | Docker CE (Community Edition) | Docker EE (Enterprise Edition) |
|---|---|---|
| **Cost** | Free | Paid |
| **Target Users** | Developers, students, hobbyists | Large organisations, enterprises |
| **Use Case** | Development, learning, experimentation | Production workloads requiring enterprise-grade reliability |
| **Security** | Standard | Enhanced security features and compliance tools |
| **Support** | Community forums | Official commercial support from Docker |
| **Features** | Core Docker functionality | Includes advanced management, role-based access control (RBAC), and image signing |

**Summary:** Docker CE is the appropriate choice for development and learning environments, while Docker EE is designed for teams running Docker in production at scale with strict security and support requirements.

---

## 4. Cloud Computing

### 4.1 What is Cloud Computing?

Cloud Computing refers to the delivery of **on-demand IT services over the internet** including servers, storage, databases, networking, software, and more without the need to own or maintain physical hardware.

**Key characteristics:**
- **On-demand** — Resources are available instantly when needed.
- **Scalable** — Capacity can be increased or decreased based on demand.
- **Pay-as-you-go** — Users pay only for what they consume.
- **Accessible anywhere** — Services are accessible via the internet from any device.

---

### 4.2 Cloud Service Models

Cloud computing is typically delivered in three service models, each offering a different level of control and abstraction:

---

#### IaaS — Infrastructure as a Service

The cloud provider supplies the **raw virtual hardware**  servers, networking and storage. The user is responsible for installing and managing the operating system, middleware, and applications.

| | Detail |
|---|---|
| **What is provided** | Virtual machines, storage, networking |
| **User manages** | OS, runtime, applications, data |
| **Best for** | Teams needing full control over their environment |
| **Example** | AWS EC2, Microsoft Azure VMs, Google Compute Engine |

**Analogy:** Renting an empty building you get the structure, but you furnish and run it yourself.

---

#### PaaS — Platform as a Service

The cloud provider supplies the **infrastructure plus a development platform** runtime environments, frameworks, databases and tools. The user only writes and deploys code.

| | Detail |
|---|---|
| **What is provided** | Infrastructure + OS + runtime + development tools |
| **User manages** | Application code and data only |
| **Best for** | Developers who want to focus solely on writing code |
| **Example** | Google App Engine, Heroku, Microsoft Azure App Service |

**Analogy:** Renting a fully furnished kitchen you just cook; someone else handles the equipment and maintenance.

---

#### SaaS — Software as a Service

The cloud provider delivers a **fully operational, ready-to-use application** over the internet. The user simply logs in and uses it — no installation, configuration or maintenance required.

| | Detail |
|---|---|
| **What is provided** | Complete, ready-to-use software application |
| **User manages** | Nothing — only their data and account settings |
| **Best for** | End users and businesses needing software without IT overhead |
| **Example** | Gmail, Microsoft Office 365, Google Docs, Zoom, Dropbox |

**Analogy:** Eating at a restaurant — everything is prepared and served; you just consume it.

---

### 4.3 Cloud Service Models — Side-by-Side Comparison

| Aspect | IaaS | PaaS | SaaS |
|---|---|---|---|
| **Infrastructure** | Provider | Provider | Provider |
| **Operating System** | User | Provider | Provider |
| **Runtime/Platform** | User | Provider | Provider |
| **Application Code** | User | User | Provider |
| **Data** | User | User | User (within app) |
| **Control Level** | High | Medium | Low |
| **Technical Skill Required** | High | Medium | Low |
| **Example** | AWS EC2 | Google Cloud / Heroku | Gmail, Office 365 |

---

## 5. Summary

This session deepened the understanding of Docker by clarifying the image-to-container relationship and distinguishing between the two Docker editions. It then introduced Cloud Computing as the broader infrastructure context in which containerised applications are typically deployed. The three service models — IaaS, PaaS, and SaaS — represent a spectrum from full user control (IaaS) to zero infrastructure management (SaaS), each suited to different technical needs and use cases. Docker containers are commonly deployed on IaaS or PaaS cloud environments, making these concepts directly complementary.

---

## 6. References

- Docker Documentation — Images & Containers: [https://docs.docker.com/get-started/overview](https://docs.docker.com/get-started/overview)
- AWS EC2 (IaaS Example): [https://aws.amazon.com/ec2](https://aws.amazon.com/ec2)
- Google App Engine (PaaS Example): [https://cloud.google.com/appengine](https://cloud.google.com/appengine)
- NIST Definition of Cloud Computing: [https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf)