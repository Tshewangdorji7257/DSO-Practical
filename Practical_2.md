# Practical Report: Traditional Software Deployment & SDLC

**Dates:** 9 March 2026 & 16 March 2026

**Subjects:** Traditional Deployment, SDLC Models, CI/CD & DevOps Roadmap

**Report Type:** Practical

---

## Session 1 — 9 March 2026: Traditional Software Deployment

### 1. Introduction

Before containerisation tools like Docker became mainstream, deploying software required a lengthy manual process involving multiple steps across different environments. This session examined the traditional deployment method, its inherent disadvantages, and how Docker addresses these limitations.

---

### 2. Objectives

- Understand the step-by-step process of traditional software deployment.
- Identify the key disadvantages of manual deployment approaches.
- Understand how Docker resolves traditional deployment challenges.

---

### 3. The Traditional Deployment Process

In a traditional setup, deploying an application involves the following manual steps carried out in sequence:

| Step | Action |
|---|---|
| **1** | Install the Operating System on the target machine |
| **2** | Install required libraries and runtime environments |
| **3** | Install application dependencies |
| **4** | Copy the application source code to the server |
| **5** | Configure environment variables and settings |
| **6** | Start the application manually |

Each step must be repeated for every new server, environment (development, staging, production), or team member's machine.

---

### 4. Disadvantages of Traditional Deployment

| Disadvantage | Description |
|---|---|
| **Time-Consuming** | Every setup must be done manually, from OS installation to app configuration |
| **Hard to Scale** | Adding new servers means repeating the entire process each time |
| **Configuration Errors** | Human error during setup leads to inconsistent or broken environments |
| **Dependency Conflicts** | Different apps may require conflicting versions of the same library |
| **"Works on My Machine" Problem** | Code runs on a developer's machine but fails in production due to environment differences |
| **Difficult Migration** | Moving an application to a new server or cloud environment is complex and error-prone |

---

### 5. How Docker Solves These Problems

Docker eliminates these issues by **containerising the entire environment** — the OS layer, libraries, dependencies, configuration, and application code are all bundled into a single Docker image.

- The same image runs identically on any machine with Docker installed.
- No manual setup steps are needed on target servers.
- Dependency conflicts are avoided as each container is isolated.
- Scaling is as simple as spinning up additional containers.
- Migration is trivial — push the image to a registry and pull it anywhere.

---

### 6. Summary

Traditional deployment methods are fragile, inconsistent, and costly in time and effort. Docker addresses every major shortcoming by packaging applications and their environments together, ensuring consistent, repeatable deployments across all stages of development and production.

---

## Session 2 — 16 March 2026: SDLC, CI/CD & DevOps Roadmap

### 1. Introduction

This session provided a broader view of the software development process, introducing the Software Development Life Cycle (SDLC) and its various models. It also clarified how CI/CD fits within the SDLC and outlined the technical roadmap covered throughout the module.

---

### 2. Objectives

- Understand what the SDLC is and why it is used.
- Compare major SDLC models and their trade-offs.
- Understand where CI/CD sits within the SDLC.
- Distinguish between the concepts of developing and building software.
- Review the overall learning roadmap for the module.

---

### 3. What is the SDLC?

The **Software Development Life Cycle (SDLC)** is a structured framework that guides a software project from its initial conception through to its eventual retirement. It defines phases, processes, and best practices to ensure software is built systematically, on time, and to a defined quality standard.

**Typical SDLC Phases:**
1. Planning
2. Requirements Analysis
3. System Design
4. Development (Coding)
5. Testing
6. Deployment
7. Maintenance & Retirement

---

### 4. SDLC Models

#### 4.1 Waterfall Model

A **sequential** model where each phase must be completed before the next begins. Changes mid-project are expensive and difficult to incorporate.

- **Strengths:** Clear structure, well-documented, easy to manage for fixed-scope projects.
- **Weaknesses:** Inflexible, costly to change requirements late in the cycle.

#### 4.2 Agile Model

An **iterative and incremental** model that breaks development into short cycles called sprints. Requirements and solutions evolve through collaboration.

- **Strengths:** Highly flexible, adapts to changing requirements, cheaper to make changes.
- **Weaknesses:** Less predictable in scope/timeline; requires close team collaboration.

#### 4.3 Spiral Model

Combines iterative development with systematic risk analysis. Each loop (spiral) involves planning, risk analysis, engineering, and evaluation.

- **Strengths:** Excellent for high-risk or complex projects; catches issues early.
- **Weaknesses:** Complex to manage; not suited for smaller projects.

#### 4.4 V-Model (Validation and Verification Model)

An extension of Waterfall where **testing is planned at every development stage**, not just at the end. Each development phase has a corresponding testing phase.

- **Strengths:** Defects caught early; rigorous testing discipline.
- **Weaknesses:** Still relatively inflexible; changes are costly.

---

### 5. Agile vs Waterfall — Comparison

| Feature | Waterfall | Agile |
|---|---|---|
| **Approach** | Sequential | Iterative |
| **Flexibility** | Low | High |
| **Cost of Changes** | High | Low |
| **Customer Involvement** | Minimal after requirements | Continuous |
| **Delivery** | Single release at end | Frequent incremental releases |
| **Best For** | Fixed, well-defined projects | Evolving or complex projects |

**Conclusion:** Agile is generally preferred in modern software development due to its flexibility, lower cost of making changes, and ability to deliver working software incrementally.

---

### 6. CI/CD as a Subset of SDLC

CI/CD does not replace the SDLC — it **automates specific stages within it**, primarily the Build, Test, and Deployment phases.

```
SDLC Phases:
Planning → Requirements → Design → Development → Build → Test → Deploy → Maintain
                                                  |_______________|________|
                                                        CI/CD automates these
```

- **Continuous Integration (CI):** Automatically builds and tests code every time a developer pushes a change.
- **Continuous Delivery/Deployment (CD):** Automatically delivers the tested application to staging or production environments.

By automating these stages, CI/CD reduces manual effort, speeds up release cycles, and improves software quality.

---

### 7. Developing vs Building

These two terms are often used interchangeably but refer to distinct activities:

| Term | Definition | Example |
|---|---|---|
| **Developing** | Writing and editing source code | Authoring `.py`, `.java`, or `.js` files |
| **Building** | Compiling or packaging source code into a runnable application | Producing a `.exe`, `.jar`, or Docker image |

Building is the process that transforms human-readable code into an artifact that a machine can execute or a server can run.

---

### 8. Module Roadmap

The following learning roadmap was covered across the module, progressing from foundational infrastructure topics to containerisation:

```
Linux File Permissions
        │
        ▼
  Networking Basics
        │
        ▼
Subnetting / DHCP / Ports
        │
        ▼
    Virtualisation
        │
        ▼
  Containerisation
        │
        ▼
      Docker
```

This progression builds from OS-level fundamentals up to modern containerised deployment — reflecting how a real-world DevOps or cloud infrastructure engineer develops their skill set.

---

### 9. Summary

The SDLC provides a structured framework for delivering software reliably and consistently. Different models (Waterfall, Agile, Spiral, V-Model) suit different project types, with Agile being the most widely adopted today for its flexibility and iterative nature. CI/CD operates as an automation layer within the SDLC, streamlining build, test, and deployment stages. Understanding the distinction between developing and building software, and following a structured learning roadmap, forms the foundation for working effectively in modern DevOps environments.

---

## References

- Docker Official Documentation: [https://docs.docker.com](https://docs.docker.com)
- Agile Manifesto: [https://agilemanifesto.org](https://agilemanifesto.org)
- Pressman, R.S. — *Software Engineering: A Practitioner's Approach*
- Sommerville, I. — *Software Engineering*, 10th Edition