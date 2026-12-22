# Self Introduction: "Tell me about yourself" + My Project Story

[← All days](../README.md)

> **In short:** My ready-to-speak answers: the short self intro, a 30-second version for recruiter calls, the full RoboShop project story, how I supported DevOps on the IAM side, answers for the career gap, follow-up questions, and real troubleshooting stories. Practise them **out loud**; don't memorise word for word.

## Table of Contents

1. [Intro vs project: what to say when](#1-intro-vs-project-what-to-say-when)
2. [Self intro (about 75 seconds)](#2-self-intro-about-75-seconds)
3. [30-second version (recruiter call)](#3-30-second-version-recruiter-call)
4. ["Explain your project": RoboShop (about 2 minutes)](#4-explain-your-project-roboshop-about-2-minutes)
5. [My other projects (when they ask)](#5-my-other-projects-when-they-ask)
6. [How I supported the DevOps team on the IAM side](#6-how-i-supported-the-devops-team-on-the-iam-side)
7. [Career gap and "are you working now?"](#7-career-gap-and-are-you-working-now)
8. [Follow-up questions to be ready for](#8-follow-up-questions-to-be-ready-for)
9. [Real troubleshooting stories](#9-real-troubleshooting-stories)
10. [Speaking tips](#10-speaking-tips)

---

## 1. Intro vs project: what to say when

**Rule:** mention projects in **one line** in the intro (a hook), and tell the full story **only when they ask**.

| | Self intro | "Tell me about your project" |
|---|---|---|
| Length | About **60–90 seconds** | About **2 minutes** |
| Projects | **One line** each, as a hook | Full story: stages, tools, problems, fixes |
| Goal | Make them **want to ask** | Prove I **really built it** |

If I explain the whole project in the intro, it gets too long, they stop listening, and I have nothing new to say when they ask.

```
 Intro (75 s) ──► hook: "built step by step: manual → scripts → Ansible → Docker → EKS"
                        │
                        ▼
 They ask: "Why in stages?" / "Tell me about your project"
                        │
                        ▼
 Project story (2 min) ──► they dig in ──► troubleshooting stories (section 9)
```

---

## 2. Self intro (about 75 seconds)

> Hi, I'm Abhigna. I have around six years of IT experience in Linux administration, IT operations and cloud engineering.
>
> I started at RMSI as a Linux administrator, managing servers and user access. Then at Infosys BPM, I worked in IT operations support for microservices projects. My last role was Senior Cloud Engineer at LTIMindtree, where my main work was IAM access management and infrastructure provisioning with Terraform. I gave the DevOps team secure access, like IAM roles instead of access keys, OIDC for GitHub Actions, Secrets Manager and Pod Identity in EKS. That's what pulled me fully into DevOps.
>
> After moving to Portugal, I worked on a short hotel contract while waiting for my residency card, and I used that time to upskill fully in DevOps on AWS.
>
> My main project is RoboShop, a microservices e-commerce app, which I built step by step: first manually on EC2, then with shell scripts and Ansible, then in Docker, and finally on Kubernetes on Amazon EKS. I've also built a GitHub Actions DevSecOps pipeline, where I cut test time by seventy-three percent, and Terraform modules for multi-environment infrastructure.
>
> I now have my residency card, I'm ready to join immediately, and I'm looking for a remote DevOps role.

---

## 3. 30-second version (recruiter call)

> I'm Abhigna, a Cloud and DevOps Engineer with around six years of IT experience in Linux administration, IT operations and cloud engineering. My last role was Senior Cloud Engineer at LTIMindtree, working on IAM access and Terraform provisioning. After moving to Portugal, I upskilled in DevOps on AWS and built real projects: a microservices e-commerce app taken from EC2 to Ansible, Docker and EKS, a GitHub Actions DevSecOps pipeline that cut test time by seventy-three percent, and Terraform modules for multiple environments. I have my residency card and I'm looking for a remote DevOps role.

---

## 4. "Explain your project": RoboShop (about 2 minutes)

Full version with the architecture, the stage table, questions per stage and detailed troubleshooting stories: **[RoboShop project story](roboshop-project-story/README.md)**.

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

**Why this story works:**

| What they hear | What it shows |
|---|---|
| Manual → scripts → Ansible → Docker → EKS | I understand **why** each tool exists |
| 4–5 hours → about 2 hours | Automation saves real time |
| Order waited in RabbitMQ, processed in 0.5 s | I test resilience |
| Plain text → Vault → Secrets Manager | I think about security |
| Layer-by-layer debugging | I can troubleshoot |

**Keep projects separate:** RoboShop did **not** use Argo CD or GitHub Actions. If asked, "Did RoboShop use Argo CD?", the honest answer is: "No, I did GitOps in my EKS platform project."

---

## 5. My other projects (when they ask)

**GitHub Actions DevSecOps pipeline**

> I built a lint, test, build and deploy pipeline in GitHub Actions with CodeQL security scanning, Dependabot, required PR checks and automatic rollback. I used reusable workflows, composite actions and a self-hosted runner on EC2. By running the tests as a parallel matrix, I cut the test time by seventy-three percent, from 120 seconds to 32.

**Terraform for multiple environments**

> I wrote reusable Terraform modules for the VPC, security groups, IAM and EC2, and called the same modules for dev, staging and prod with different variable values. The state is stored remotely in S3, so it's safe and shared, and every environment is created the same way instead of by clicking in the console.

**EKS platform (in progress)**

> I'm building a production-style EKS platform. Terraform creates a three-AZ VPC and the EKS cluster with separate system and application node groups. Every image is scanned with Trivy and signed with cosign before it goes to a private ECR. I'm adding GitOps with Argo CD, autoscaling and monitoring step by step.

Say **"in progress"** for the parts not done yet; interviewers dig into what you list.

---

## 6. How I supported the DevOps team on the IAM side

**Definition:** An IAM engineer makes sure **every person, pipeline and server has exactly the access it needs, no more and no less**. DevOps work breaks without the right access, so the two teams work closely.

| DevOps need | What I did |
|---|---|
| An app on EC2 must read S3 | Attached an **IAM role** (instance profile) to the EC2 instead of putting **access keys** on the server |
| GitHub Actions must deploy to AWS | Connected it with **OIDC**: GitHub's token is swapped for short-lived credentials of one role, so no keys are stored in GitHub |
| Apps need passwords | Stored them in **Secrets Manager**, and allowed each app's role to read only its own secret |
| Pods in EKS need AWS access | Used **Pod Identity**, so each service account gets its own role instead of every pod sharing the node's role |
| Terraform must create infrastructure | Gave its role the rights to create resources and read/write the state in S3 |
| "Access denied" in a pipeline | Found the missing permission and added it with least privilege |

```
 ❌ BAD:  access key pasted in code / pipeline  →  can leak, rarely rotated
 ✅ GOOD: identity attached to the thing         →  short-lived credentials, auto-rotated
          EC2 → IAM role      pipeline → OIDC role      pod → Pod Identity
```

**How I say it:**

> On the access side, I attached IAM roles to EC2 so servers could read S3 without access keys, connected GitHub Actions to AWS with OIDC so pipelines didn't need stored keys, moved passwords into Secrets Manager, and used Pod Identity so pods in EKS got only the permissions they needed. I also fixed "access denied" issues in pipelines with least privilege.

---

## 7. Career gap and "are you working now?"

**"What did you do after April 2024?"**

> I moved to Portugal and first worked on a short contract at a hotel to support myself. To work in IT here, I needed a residency card, so while I waited for it, I trained myself in DevOps: AWS, Kubernetes, Terraform, Ansible and CI/CD. All my projects are on my GitHub. Now I have my residency card, and I'm ready to start.

**"Are you working right now?"**

> Not at the moment. I've been fully focused on upskilling in DevOps and building hands-on projects on AWS. Now that I have my residency card, I'm ready to join immediately.

| What they hear | What it shows |
|---|---|
| Took a hotel contract | Responsible, not afraid of work |
| Waited for the residency card | A real reason, not a "break" |
| Upskilled during the wait | Motivated and self-driven |
| "Ready to join immediately" | No notice period, no visa problem |

---

## 8. Follow-up questions to be ready for

| They ask | Short answer |
|---|---|
| Why an IAM role instead of access keys on EC2? | Keys can leak and are rarely rotated. A role gives short-lived credentials that rotate automatically. |
| How does GitHub OIDC work with AWS? | GitHub gives the pipeline a signed token. AWS trusts GitHub's OIDC provider and swaps the token for temporary credentials of one role, limited to one repo and branch. |
| Pod Identity vs the node role? | The node role gives **every pod** on the node the same rights. Pod Identity gives **each service account** its own role. |
| How did the app get its password from Secrets Manager? | Its IAM role was allowed to read only its own secret, and the app fetched it when it started. |
| Why store Terraform state in S3? | It's a shared, safe copy of the state, and locking stops two people from running apply at the same time. |
| Dev and prod with the same Terraform code? | The same modules are called with different variable values per environment. |
| Why did you build RoboShop in stages? | To feel the pain of each stage: manual work was slow and error-prone, scripts weren't idempotent, so Ansible; servers were heavy, so containers; containers needed orchestration, so Kubernetes. |
| Why StatefulSet for databases? | Each pod gets a fixed name, its own disk (PVC) and ordered start/stop; a headless Service gives each pod its own DNS name. |
| How did you get 73% faster tests? | I split the tests into a parallel matrix, so they run at the same time instead of one after another: 120 s → 32 s. |

---

## 9. Real troubleshooting stories

Saying "here's a real problem I hit and how I fixed it" is what convinces interviewers I built it myself.

**RoboShop**

| Problem | How I found it | Fix |
|---|---|---|
| User service showed `redis: false` | DNS ✅, security group ✅, Redis listening ✅, but the connection **opened then closed**, so Redis itself was refusing me | Redis **protected mode** was on; turned it off and **restarted** Redis (a `start` on a running service does nothing) |
| Shipping (Java) failed to connect over TLS | Logs showed TLS handshake errors | Fixed the Java TLS settings so the handshake succeeded |
| MySQL refused the app's host | Error: host blocked after many connection errors | Ran `FLUSH HOSTS` and fixed the cause of the failed connections |
| Orders while dispatch was down | Stopped dispatch on purpose | Orders waited in RabbitMQ and were processed in 0.5 s after restart, none lost |

**EKS platform**

| Problem | Cause | Fix |
|---|---|---|
| EBS CSI driver couldn't get AWS permissions | The instance metadata **hop limit was 1**, which blocks pods from using the node role | Gave the driver its **own Pod Identity role** |
| Trivy failed the build | npm vulnerabilities in the Node base image | Removed npm after installing packages, upgraded the Alpine packages |
| ECR scan found CRITICAL CVEs that Trivy rated lower | Old zlib/openssl in the image | Added `apk upgrade` to the backend image |
| ECR couldn't scan the image | Docker 29 pushed it as an OCI index | Built with `--provenance=false` |

**How to tell a story (STAR):** **S**ituation (what broke) → **T**ask (what I needed) → **A**ction (how I checked, layer by layer) → **R**esult (fixed + what I learned).

---

## 10. Speaking tips

- **Practise out loud** 4–5 times until it flows; don't memorise word for word.
- **Pause** briefly after each paragraph; speak slowly on the numbers: **"seventy-three percent"**, **"ten services on eleven servers"**.
- **Stop after the last line** ("ready to join immediately") and let them choose what to ask.
- **Leave hooks:** "73%", "step by step to EKS", "Secrets Manager" invite questions I'm ready for.
- **Only claim what I did.** If I don't know something, say: "I haven't used that yet, but here's how I'd approach it."
