# RoboShop Project Story (Interview Version)

[← Self introduction](../README.md)

> **In short:** My answer to "Tell me about your project". RoboShop is a microservices e-commerce app that I built **in stages**: manual on EC2 → shell scripts → Ansible → Docker → Kubernetes on EKS. Each stage showed me why the next tool exists. Speak it in about **2 minutes**.

## Table of Contents

1. [The app at a glance](#1-the-app-at-a-glance)
2. [The story (say it like this)](#2-the-story-say-it-like-this)
3. [The stages in one table](#3-the-stages-in-one-table)
4. [Questions they ask about each stage](#4-questions-they-ask-about-each-stage)
5. [Troubleshooting stories in detail](#5-troubleshooting-stories-in-detail)

---

## 1. The app at a glance

```
                     Internet
                        │
                 frontend (Nginx)
     ┌──────────┬───────┼────────┬───────────┐
 catalogue    user     cart    shipping    payment
 (Node.js)  (Node.js) (Node.js) (Java)    (Python)
     │        │   │      │        │           │
  MongoDB  MongoDB Redis Redis   MySQL     RabbitMQ ──► dispatch (Go)
 (products) (users) (sessions) (carts) (shipping data) (orders queue)
```

| Data store | What it keeps | Why this store |
|---|---|---|
| **MongoDB** | Products, users | Flexible JSON-like documents |
| **Redis** | Carts, sessions | In memory, very fast, changes all the time |
| **MySQL** | Shipping data (cities) | Fixed, table-shaped data |
| **RabbitMQ** | Orders from payment to dispatch | Payment doesn't wait; orders are safe in the queue |

---

## 2. The story (say it like this)

> My main project is RoboShop, a microservices e-commerce application. It has a frontend on Nginx and backend services in different languages: catalogue, user and cart in Node.js, shipping in Java, payment in Python and dispatch in Go. Each kind of data uses the store that suits it best: MongoDB for products and users, Redis for carts and sessions, MySQL for shipping data, and RabbitMQ to queue orders from payment to dispatch.
>
> I built it in stages, and each stage showed me why the next tool exists.
>
> First, I set it up manually on AWS: eleven EC2 servers, eleven security groups with only the needed ports open, and Route 53 private DNS so services find each other by name. It took me four to five hours, and I placed real orders end to end. I also tested resilience: I stopped the dispatch service and placed an order, and the order waited safely in RabbitMQ. When I started dispatch again, it was processed in half a second, with nothing lost.
>
> Then I automated it with shell scripts, which brought the setup down to about two hours. After that, I moved to Ansible, with reusable roles and handlers, so reruns only change what's really needed. I also improved the security of the passwords step by step: first they were in plain text, then I moved them to Ansible Vault, and finally to AWS Secrets Manager, accessed through a least-privilege IAM role.
>
> Next, I containerized the services with Docker, using Docker networks and Compose, and multi-stage builds to keep the images small.
>
> Finally, I moved it to Kubernetes on Amazon EKS. Each service runs as a Deployment behind a Service in its own namespace, with ConfigMaps for settings and Secrets for passwords. Readiness and liveness probes make sure broken pods are restarted and never get traffic, and rolling updates give zero-downtime releases. For the databases, I used StatefulSets with a headless Service, so each database pod gets a fixed name and its own EBS volume through a PVC and StorageClass. HPA scales the catalogue service automatically when CPU load goes up.
>
> Along the way, I troubleshot real problems layer by layer, checking DNS, then security groups, then the service, its config and its logs. For example, the user service couldn't connect to Redis. The network was fine, but Redis protected mode was rejecting remote clients. I also fixed Java TLS handshake errors in the shipping service and MySQL blocking a host after too many failed connections.

---

## 3. The stages in one table

| Stage | What I did | What it fixed | What was still painful (→ next stage) |
|---|---|---|---|
| **1. Manual on EC2** | 11 servers, 11 security groups, Route 53 private DNS, real orders | Learned every step and every port | 4–5 hours, typos, missed steps |
| **2. Shell scripts** | One script per service | About 2 hours, same steps every time | Not idempotent: reruns could break things |
| **3. Ansible** | Roles, handlers, Vault → Secrets Manager | Idempotent reruns, reusable roles, no plain-text passwords | Still full servers to manage, one app per VM |
| **4. Docker** | Dockerfiles, networks, Compose, multi-stage builds | Same image everywhere, small images | No self-healing or scaling across servers |
| **5. Kubernetes (EKS)** | Deployments, Services, ConfigMaps, Secrets, probes, StatefulSets, PVC/EBS, HPA | Self-healing, zero-downtime updates, autoscaling | — |

> **One-liner:** I built RoboShop manually, then with scripts, Ansible, Docker and finally EKS, so I understand the problem each tool solves, not just how to use it.

---

## 4. Questions they ask about each stage

| They ask | Short answer |
|---|---|
| **Why did you build it in stages?** | To feel the pain of each stage: manual work was slow and error-prone, scripts weren't idempotent, servers were heavy, and containers needed orchestration. |
| **Why 11 security groups?** | One per server, so each opens only its own port to only the services that call it (for example MongoDB 27017 only from catalogue and user). |
| **Why Route 53 private DNS?** | Services connect by name (`mongodb.<domain>`), so a server can be replaced without changing every config. |
| **Why RabbitMQ between payment and dispatch?** | Payment doesn't wait for dispatch. If dispatch is down, orders wait safely in the queue; I proved it: processed in 0.5 s after restart, none lost. |
| **What does idempotent mean?** | Running it again gives the same result and changes only what's different. Ansible modules check the state first; my shell scripts didn't. |
| **What are Ansible handlers?** | Tasks that run only when notified by a change, for example restart nginx only if its config file changed. |
| **Vault vs Secrets Manager?** | Vault encrypts secrets inside the repo, but someone still manages the vault password. Secrets Manager keeps them in AWS, and access is controlled by an IAM role. |
| **Why multi-stage builds?** | Build tools stay in the first stage; the final image has only the app, so it's smaller and safer. |
| **Readiness vs liveness probe?** | Readiness: is the pod ready for traffic? If not, it's removed from the Service. Liveness: is it alive? If not, Kubernetes restarts it. |
| **Why StatefulSet for the databases?** | Each pod gets a fixed name, its own disk (PVC → EBS) and ordered start/stop; the headless Service gives each pod its own DNS name. |
| **How does HPA work?** | It compares the pods' average CPU (as a % of their requests) with the target and adds or removes pods; it needs resource requests and the metrics server. |

---

## 5. Troubleshooting stories in detail

**How to tell each one (STAR):** **S**ituation → **T**ask → **A**ction (layer by layer) → **R**esult.

### Redis protected mode

| | |
|---|---|
| **Situation** | The user service health check showed `redis: false`, and its log said `Socket closed unexpectedly` every 2 seconds. |
| **Action** | DNS resolved correctly ✅, the security group allowed 6379 ✅, Redis was listening on `0.0.0.0` ✅. But the connection **opened and then closed**, so the network was fine and Redis itself was refusing me. The config still had `protected-mode yes`, which rejects remote clients when there's no password. |
| **Result** | Set `protected-mode no` and **restarted** Redis (my first try was `systemctl start`, which does nothing on a running service). The user service connected. **Lesson:** for remote Redis, change both `bind` and `protected-mode`, and restart after config changes. |

### Java TLS handshake errors (shipping)

| | |
|---|---|
| **Situation** | The shipping service (Java) failed when making secure connections. |
| **Action** | The logs showed TLS handshake errors, so the problem was in the TLS negotiation, not the network. |
| **Result** | Fixed the Java TLS settings so the handshake succeeded, and shipping worked end to end. |

### MySQL blocking the host

| | |
|---|---|
| **Situation** | Shipping suddenly couldn't connect to MySQL: "Host is blocked because of many connection errors". |
| **Action** | Earlier failed connection attempts had made MySQL block the shipping server's host. |
| **Result** | Ran `FLUSH HOSTS` to unblock it, and fixed the cause of the failed connections so it didn't happen again. |

### Resilience test (not a bug, a proof)

| | |
|---|---|
| **Situation** | I wanted to prove orders aren't lost if a service is down. |
| **Action** | Stopped dispatch on purpose, placed an order, and watched it wait in the RabbitMQ queue. |
| **Result** | After restarting dispatch, the order was processed in **0.5 seconds**, with nothing lost. |

> **One-liner:** I debug layer by layer: DNS, security group, is the service running, what address it listens on, its config, then its logs. The error text tells me which layer to look at.
