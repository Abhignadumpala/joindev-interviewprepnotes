# Day 1 - DevOps Basics, Linux, Networking & Troubleshooting

[← All days](../README.md)

> **In short:** What DevOps is, the SDLC, Agile vs Waterfall, SLI/SLO/SLA, then the Linux every DevOps engineer uses daily: files, permissions, users, processes, packages, services, disks, cron, logs, networking and troubleshooting. Ends with a real interview task: a locked-down `jenkins` user.

## Table of Contents

**Part 1: DevOps basics**
1. [DevOps](#1-devops)
2. [SDLC](#2-sdlc)
3. [Agile vs Waterfall](#3-agile-vs-waterfall)
4. [SLI, SLO, SLA](#4-sli-slo-sla)

**Part 2: Linux**

5. [Linux and its components](#5-linux-and-its-components)
6. [Directory structure](#6-directory-structure)
7. [File commands](#7-file-commands)
8. [Permissions and ownership](#8-permissions-and-ownership)
9. [Users, groups and auth files](#9-users-groups-and-auth-files)
10. [Processes](#10-processes)
11. [Package management](#11-package-management)
12. [Services (systemd)](#12-services-systemd)
13. [Storage and mounting](#13-storage-and-mounting)
14. [Inodes, symlinks and hardlinks](#14-inodes-symlinks-and-hardlinks)
15. [Cron jobs](#15-cron-jobs)
16. [Logs](#16-logs)

**Part 3: Networking**

17. [How the internet works](#17-how-the-internet-works)
18. [Networking commands and DNS](#18-networking-commands-and-dns)
19. [Forward vs reverse proxy](#19-forward-vs-reverse-proxy)
20. [HTTP methods and status codes](#20-http-methods-and-status-codes)
21. [SSH](#21-ssh)

**Part 4: Troubleshooting and real task**

22. [Troubleshooting cheat sheet](#22-troubleshooting-cheat-sheet)
23. [Real task: a jenkins user with limited access](#23-real-task-a-jenkins-user-with-limited-access)
24. [Quick interview questions](#24-quick-interview-questions)

---

# Part 1: DevOps basics

## 1. DevOps

**Definition:** **DevOps** is a culture plus automation where **developers and operations work as one team** to build, test, release and run software **in small, frequent, safe steps**.

- Instead of testing and deploying only after all development is done, every change is **built, tested and deployed automatically**.
- Achieved with **CI** (continuous integration), **CD** (continuous delivery/deployment), **continuous testing**, **IaC** and **monitoring**.
- Result: **faster releases with fewer defects**.

| Practice | Meaning |
|---|---|
| Continuous Integration | Every commit is built and tested automatically |
| Continuous Delivery | Every good build is **ready** to release; a human clicks "deploy" |
| Continuous Deployment | Every good build goes to production **automatically** |
| Continuous Testing | Automated tests run at every stage |

> **One-liner:** DevOps is a culture of automation and shared ownership that lets teams ship small changes quickly and safely using CI/CD, IaC and monitoring.

## 2. SDLC

**Definition:** The **Software Development Life Cycle** is the set of stages a piece of software goes through, from idea to running in production.

```
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → Feedback ─┐
  ▲                                                                           │
  └───────────────────────────────────────────────────────────────────────────┘
```

> **One-liner:** SDLC is Plan → Code → Build → Test → Release → Deploy → Operate → Monitor, and feedback starts the loop again; DevOps automates this loop.

## 3. Agile vs Waterfall

| | Agile | Waterfall |
|---|---|---|
| Definition | **Iterative**: work in short **sprints** (1–4 weeks), deliver working software each sprint | **Sequential**: finish each phase fully before the next |
| Changes | ✅ Easy, every sprint | ❌ Hard and costly once a phase is done |
| Customer feedback | Every sprint | Mostly at the end |
| Fits | Most modern projects, DevOps | Fixed, well-known requirements |

> **One-liner:** Agile delivers in short sprints with constant feedback; Waterfall finishes one phase before starting the next, with little room for change.

## 4. SLI, SLO, SLA

**Definition:** SLI, SLO and SLA are how a team **measures**, **targets** and **promises** the reliability of a running application.

| Term | Plain question | Example (online shop) | Who sees it |
|---|---|---|---|
| **SLI** (Service Level **Indicator**) | "What **actually happened**?" | This month 999,500 of 1,000,000 requests succeeded = **99.95%** | The team (a number on a dashboard) |
| **SLO** (Service Level **Objective**) | "What **goal** do *we* set for ourselves?" | At least **99.9%** of requests must succeed | The team only (internal goal) |
| **SLA** (Service Level **Agreement**) | "What do we **promise the customer**, and what if we fail?" | **99.5%**, or the customer gets a **10% refund** | The customer (written contract) |

### What does an SLI measure?

**The user's experience of the running app**: did the request work, and how fast? It is **not** how fast the team delivers features.

| SLI type | Measures | How it's calculated | Example SLO |
|---|---|---|---|
| **Availability** ⭐ | Did requests **work**? | good (non-5xx) requests ÷ total requests | 99.9% succeed |
| **Latency** ⭐ | How **fast** was the answer? | % of requests faster than X ms | 95% answered in < 300 ms |
| **Error rate** | How many **failed**? | 5xx errors ÷ total requests | < 0.1% errors |
| **Throughput** | How much **load** it handles | requests per second | 1,000 req/s |
| **Durability** | Is stored **data safe**? | data kept ÷ data stored | 99.999999999% (S3) |

⭐ **Availability and latency** are the two used most.

**Where the numbers come from:** load balancer (ALB) logs and CloudWatch metrics (`HTTPCode_Target_5XX_Count`, `TargetResponseTime`), or Prometheus (`http_requests_total` by status code, request duration histograms), shown in Grafana with alerts.

### The goal, the promise, and the buffer between them

For a 30-day month:

| Level | Allowed failure per month |
|---|---|
| 99.95% (**SLI**, what happened) | 21 min of failures happened ✅ |
| 99.9% (**SLO**, our goal) | We allow ourselves **max 43 min** |
| 99.5% (**SLA**, our promise) | Down **more than 3.6 hours** → we pay a penalty 💰 |

```
100% ─────────────────────────────
 99.95%  ● SLI: what actually happened (good ✅)
 99.9%   ── SLO: our internal goal (alarm line)
          │  safety buffer
 99.5%   ── SLA: promise to customer (penalty line 💰)
```

**Why the SLO is stricter than the SLA:** the SLO is an **early warning line**. When the SLI drops below 99.9%, the team stops risky releases and fixes stability while it's still above 99.5%, so the customer promise isn't broken. If the goal and the promise were the same, the first miss would already cost money.

**Error budget** = 100% − SLO = the failure we're allowed. With a 99.9% SLO, that's about **43 minutes a month**. Budget left → keep releasing. Budget used up → freeze risky changes, fix reliability.

**Analogy (pizza delivery):** **SLI** = today's actual delivery time, 25 min. **SLO** = the kitchen's own goal, within 30 min. **SLA** = the menu promise, "within 45 min or the pizza is free". The kitchen aims for 30 so it never gets near 45.

### SLI vs DORA metrics (don't mix them up)

| | SLI / SLO / SLA | DORA metrics |
|---|---|---|
| Measures | The **app's** health for users | The **team's** delivery speed |
| Examples | Availability, latency, error rate | Deployment frequency, lead time for changes, change failure rate, time to restore (MTTR) |
| Question | "Is the app working well for users?" | "How fast and safely do we ship?" |

### How to answer in an interview

Structure: **define all 3 → one example with numbers → why the SLO is stricter → how you measure it** (about 30–40 seconds).

> "SLI, SLO and SLA are how we measure and promise reliability. The **SLI** is the actual measured metric of the user experience, usually **availability**, the percentage of requests that succeed, and **latency**, the percentage answered under a time limit. The **SLO** is our internal target for it, for example 99.9% of requests succeed and 95% respond in under 300 ms. The **SLA** is the formal promise to the customer with a penalty like a refund, for example 99.5%. We keep the SLO **stricter than the SLA** so the error budget warns us before we break the promise. We measure SLIs from load balancer metrics or Prometheus, like 5xx errors divided by total requests, and show them in Grafana with alerts."

**Follow-up questions:**

| They ask | Answer |
|---|---|
| What is an error budget? | 100% − SLO: the failure we're allowed. 99.9% = about 43 min a month. Used up → pause risky releases and fix stability. |
| Why not aim for 100%? | Impossible and very expensive; users don't notice 99.99% vs 100%, and an error budget lets us keep shipping features. |
| Which SLIs for a web app? | Availability (non-5xx ÷ total) and latency (p95/p99). For a data pipeline: freshness and correctness. |
| What's p95 latency? | 95% of requests are faster than this value. We use percentiles, not averages, because averages hide slow requests. |
| Who sets the SLA? | Business/legal with the customer. Engineering sets SLOs that make sure the SLA is met. |
| SLI vs DORA metrics? | SLIs measure the app for users; DORA measures the team's delivery (deployment frequency, lead time, change failure rate, MTTR). |

**Tips:** say real numbers (99.9%, 300 ms), say "error budget", and only claim what you actually did.

> **One-liner:** SLI is what actually happened (e.g. 99.95% of requests succeeded), SLO is our own target (99.9%), and SLA is the customer promise with a penalty (99.5% or a refund); the SLO is stricter so the error budget warns us before we break the promise.

---

# Part 2: Linux

## 5. Linux and its components

**Definition:** **Linux** is a free, open-source, Unix-like operating system. It runs most servers, containers and cloud systems because it's **stable, secure and free**.

| Component | Job |
|---|---|
| **Kernel** | The core: manages CPU, memory, disks and devices |
| **Shell** | The command interface between you and the kernel (bash) |
| **File system** | Organises and stores data on disks (ext4, xfs) |
| **Utilities** | Built-in programs: `ls`, `cp`, `grep`… |

```
 Applications / utilities   (ls, nginx, docker)
          │
 Shell                      (bash: you type commands)
          │
 Kernel                     (controls the hardware)
          │
 Hardware                   (CPU, RAM, disk, network)
```

**Distributions:** Ubuntu, Debian (apt) · RHEL, CentOS, Fedora, Amazon Linux (yum/dnf) · SUSE.

| Check | Command |
|---|---|
| Kernel version | `uname -r` |
| OS name and version | `cat /etc/os-release` |

> **One-liner:** Linux has 4 layers: hardware, the kernel that controls it, the shell you type into, and the applications on top.

## 6. Directory structure

| Folder | Holds |
|---|---|
| `/` | Root: the top of everything |
| `/home` | Users' home folders |
| `/root` | The root user's home |
| `/etc` | **Configuration** files |
| `/var` | Data that changes; **`/var/log`** = logs |
| `/bin`, `/sbin` | Essential commands (user / admin) |
| `/usr` | Installed programs and libraries |
| `/opt` | Optional / third-party software |
| `/tmp` | Temporary files (cleared on reboot) |
| `/boot` | Kernel and boot loader files |
| `/dev` | Device files (disks: `/dev/xvda`, `/dev/nvme0n1`) |
| `/proc` | Live kernel and process info (virtual) |

> **One-liner:** Config is in `/etc`, logs in `/var/log`, users in `/home`, third-party apps in `/opt`, devices in `/dev`, process info in `/proc`.

## 7. File commands

| Task | Command |
|---|---|
| List files (long format) | `ls -l` |
| Current folder | `pwd` |
| Change folder | `cd /path` |
| Create an empty file | `touch file` |
| Copy | `cp file1 file2` |
| Move / rename | `mv file1 file2` |
| Delete | `rm file` (folder: `rm -r dir`) |
| Show content | `cat file` |
| First / last 10 lines | `head -n 10 file` / `tail -n 10 file` |
| Follow a growing file | `tail -f file` |
| Find a file | `find / -name file` |
| Search text in files | `grep -i error file` |

## 8. Permissions and ownership

**Definition:** Every file has 3 permissions, **r** (read = 4), **w** (write = 2), **x** (execute = 1), for 3 groups of people: **user (owner), group, others**.

```
 -  rwx  r-x  r--
    │    │    └─ others: r-- = 4
    │    └────── group:  r-x = 4+1 = 5
    └─────────── user:   rwx = 4+2+1 = 7      → 754
```

| Permission | Number | Meaning |
|---|---|---|
| `rwxr-xr-x` | **755** | Owner full; everyone else read + run (scripts, folders) |
| `rwxr-xr--` | **754** | Same, but others can only read |
| `rw-r--r--` | **644** | Owner edits; others read (normal files) |
| `rwx------` | **700** | Only the owner |
| `rw-------` | **600** | Only the owner reads/writes (SSH keys) |

| Task | Command |
|---|---|
| Change permissions | `chmod 755 script.sh` |
| Change owner and group | `chown user:group file` |

> **One-liner:** r=4, w=2, x=1, added up for user, group and others; 755 = `rwxr-xr-x`, 644 = `rw-r--r--`.

## 9. Users, groups and auth files

| Task | Command |
|---|---|
| Create a user (with home) | `useradd -m devops` |
| Set password | `passwd devops` |
| Give sudo rights | Ubuntu: `usermod -aG sudo devops` · RHEL/Amazon Linux: `usermod -aG wheel devops` |
| Delete a user and home | `userdel -r devops` |
| Create a group | `groupadd developers` |
| Add user to a group | `usermod -aG developers devops` (`-a` = append, keeps old groups) |
| Show user's IDs and groups | `id devops` |
| Who am I | `whoami` |

| File | Holds |
|---|---|
| `/etc/passwd` | User accounts (name, UID, home, shell), no passwords |
| `/etc/shadow` | Encrypted passwords (root only) |
| `/etc/group` | Groups and members |
| `/etc/sudoers` | Who can use sudo (edit with `visudo`) |

> **One-liner:** Users are in `/etc/passwd`, password hashes in `/etc/shadow`, groups in `/etc/group`, sudo rules in `/etc/sudoers`; always use `usermod -aG` so the user keeps old groups.

## 10. Processes

**Definition:** A **process** is a running program. Each has a **PID** (process ID).

| Task | Command |
|---|---|
| All processes | `ps aux` or `ps -ef` |
| Live view (CPU, memory) | `top` / `htop` |
| Find a process by name | `pgrep nginx` |
| Details of one PID | `ps -p <PID> -o pid,user,%cpu,%mem,cmd` |
| Stop gracefully | `kill <PID>` |
| Force kill | `kill -9 <PID>` |
| Find zombie processes | `ps -el \| grep Z` |

**Interview: a service is using high CPU. How do you find it?**
1. Run `top` and press **P** to sort by CPU.
2. Note the **PID** at the top.
3. Run `ps -p <PID> -o pid,user,cmd` to see what it is.
4. Check its logs, then restart or fix it; `kill -9` only as a last resort.

> **One-liner:** `top` sorted by CPU gives the PID, `ps -p <PID>` shows what it is, then check logs before killing it.

## 11. Package management

| Distro | Tool | Install nginx | Update all |
|---|---|---|---|
| Ubuntu / Debian | `apt` | `apt install nginx` | `apt update && apt upgrade` |
| RHEL / CentOS / Amazon Linux | `yum` / `dnf` | `dnf install nginx` | `dnf update` |

| Check if installed | Command |
|---|---|
| RHEL family | `rpm -qa \| grep nginx` |
| Ubuntu | `dpkg -l \| grep nginx` |

## 12. Services (systemd)

**Definition:** **systemd** starts and manages background services (nginx, docker, sshd). **`systemctl`** is its command.

| Task | Command |
|---|---|
| Start / stop / restart | `systemctl start\|stop\|restart nginx` |
| Start on every boot | `systemctl enable nginx` |
| Status | `systemctl status nginx` |
| Full logs of a service | `journalctl -u nginx -xe` |

**Interview: a service fails to start. How do you debug?**
1. `systemctl status nginx`: see the error summary.
2. `journalctl -u nginx -xe`: see the full error.
3. Test the config: `nginx -t`.
4. Is the port already used? `ss -lntp | grep :80`.
5. Check permissions and disk space (`df -h`).

> **One-liner:** `systemctl status` shows that it failed, `journalctl -u <service>` shows why.

## 13. Storage and mounting

| Task | Command |
|---|---|
| List disks and partitions | `lsblk` |
| Disk space of mounted filesystems | `df -h` |
| Folder sizes | `du -sh *` |
| Partition details | `fdisk -l` |
| Create a filesystem | `mkfs -t xfs /dev/sdb1` |
| Mount | `mount /dev/sdb1 /mnt/data` |
| Unmount | `umount /mnt/data` |
| Mount at every boot | add a line to `/etc/fstab` |

> **One-liner:** `lsblk` finds the disk, `mkfs` formats it, `mount` attaches it to a folder, and `/etc/fstab` keeps it after a reboot.

## 14. Inodes, symlinks and hardlinks

**Inode:** a record that stores a file's **metadata** (size, owner, permissions, where its data blocks are), everything except its name.

| Task | Command |
|---|---|
| See a file's inode number | `ls -i` |
| Inode usage per disk | `df -i` |

> A disk can be "full" with free space left if it runs **out of inodes** (millions of tiny files). Check with `df -i`.

| | Symlink (soft link) | Hardlink |
|---|---|---|
| Definition | A **shortcut** that points to a file's **path** | A **second name** for the same **inode** (same data) |
| Original deleted | ❌ Link breaks | ✅ Still works (data stays until all names are gone) |
| Same inode? | No | Yes |
| Across disks / for folders | ✅ Yes | ❌ No |
| Command | `ln -s target link` | `ln target link` |

> **One-liner:** A symlink points to a path and breaks if the original is deleted; a hardlink shares the same inode, so the data survives.

## 15. Cron jobs

**Definition:** **cron** runs commands or scripts **automatically on a schedule**.

```
*  *  *  *  *   /path/to/script.sh
│  │  │  │  └── weekday (0–6, Sun=0)
│  │  │  └───── month (1–12)
│  │  └──────── day of month (1–31)
│  └─────────── hour (0–23)
└────────────── minute (0–59)
```

| Example | Runs |
|---|---|
| `0 2 * * *` | Every day at 2:00 AM |
| `*/5 * * * *` | Every 5 minutes |
| `0 9 * * 1` | Every Monday at 9:00 AM |

| Task | Command |
|---|---|
| Edit your cron jobs | `crontab -e` |
| List them | `crontab -l` |

> **One-liner:** cron runs jobs on a schedule of minute, hour, day, month, weekday, edited with `crontab -e`.

## 16. Logs

| Distro | Main system log |
|---|---|
| Ubuntu / Debian | `/var/log/syslog` |
| RHEL / Amazon Linux | `/var/log/messages` |
| Any systemd system | `journalctl` |

| Task | Command |
|---|---|
| Follow live | `tail -f /var/log/messages` |
| Find errors | `grep -i error /var/log/syslog` |
| Biggest log files | `du -sh /var/log/*` |

---

# Part 3: Networking

## 17. How the internet works

```
Browser ─► DNS lookup (name → IP) ─► TCP connection to the IP ─► HTTP/HTTPS request ─► Server ─► Response
```

1. You type `google.com`.
2. **DNS** turns the name into an **IP address**.
3. The browser connects to that IP (port 443 for HTTPS).
4. It sends an **HTTP request**; the server sends back the **response** (the page).

> **One-liner:** DNS turns the name into an IP, the browser connects to it, sends an HTTP(S) request and gets the response.

## 18. Networking commands and DNS

**DNS (Domain Name System):** translates a **domain name** into an **IP address**, like a phone book.

| Task | Command |
|---|---|
| Show IP addresses | `ip a` |
| Show routing table | `ip route` |
| Test connectivity | `ping google.com` |
| Open ports (listening) | `ss -tuln` (older: `netstat -lntp`) |
| Is a remote port open? | `telnet <ip> 8080` or `nc -zv <ip> 8080` |
| DNS lookup | `nslookup google.com` / `dig google.com` |
| DNS server in use | `cat /etc/resolv.conf` |

## 19. Forward vs reverse proxy

| | Forward proxy | Reverse proxy |
|---|---|---|
| Sits in front of | **Clients** | **Servers** |
| Controls | **Outbound** traffic (users → internet) | **Inbound** traffic (internet → servers) |
| Used for | Filtering, company internet access | **Load balancing**, SSL termination, caching |
| Examples | Squid, corporate proxy | **nginx**, HAProxy, AWS ALB |

> **One-liner:** A forward proxy acts for clients going out; a reverse proxy acts for servers, taking incoming traffic and spreading it across backends.

## 20. HTTP methods and status codes

| Method | Does |
|---|---|
| `GET` | Read data |
| `POST` | Create |
| `PUT` | Update (replace) |
| `DELETE` | Remove |

| Code | Meaning |
|---|---|
| **2xx** (200 OK) | Success |
| **3xx** (301, 302) | Redirect |
| **4xx** (403 Forbidden, 404 Not Found) | **Client** problem |
| **5xx** (500 Server Error, 502 Bad Gateway, 503 Unavailable) | **Server** problem |

## 21. SSH

**Definition:** **SSH** gives a secure, encrypted login to a remote server (port 22). Key login is safer than passwords.

| Task | Command |
|---|---|
| Create a key pair | `ssh-keygen` |
| Log in with a key | `ssh -i <private-key> <user>@<public-ip>` |

> The private key stays with you (`chmod 400`); the public key goes in the server's `~/.ssh/authorized_keys`.

---

# Part 4: Troubleshooting and real task

## 22. Troubleshooting cheat sheet

| Problem | Check with |
|---|---|
| High CPU | `top` (press P), `uptime` for load average |
| Memory leak / low memory | `free -m`, `top` (press M) |
| Disk full | `df -h`, then `du -sh /*` and `du -sh /var/log/*` |
| Out of inodes | `df -i` |
| Slow disk (I/O wait) | `iostat`, `wa` in `top` |
| Zombie processes | `ps -el \| grep Z` |
| Service won't start | `systemctl status`, `journalctl -u <svc>` |

**Interview: the server can't reach the internet. Steps:**

| Step | Command | If it fails |
|---|---|---|
| 1. Can I reach an IP? | `ping 8.8.8.8` | Network/route/firewall problem |
| 2. Is there a default route? | `ip route show` | Fix the gateway |
| 3. Is DNS working? | `cat /etc/resolv.conf`, `nslookup google.com` | Fix the DNS server |
| 4. Is a firewall blocking? | `iptables -L`, `firewall-cmd --list-all`, AWS SG / NACL | Open the rule |
| 5. Is the port open? | `ss -tuln`, `telnet <ip> <port>` | Start the service / open the port |

> **One-liner:** ping an IP first (network), then a name (DNS), then check routes, firewall and ports.

## 23. Real task: a jenkins user with limited access

**Task:** create a user `jenkins` that can access **only `/var/lib/jenkins`**.

**Steps:** create the user → give it ownership of the folder → lock the permissions.

Create the user with `/var/lib/jenkins` as its home:

```bash
sudo useradd -m -d /var/lib/jenkins -s /bin/bash jenkins
```

Make jenkins the owner of the folder and everything in it:

```bash
sudo chown -R jenkins:jenkins /var/lib/jenkins
```

Allow only the owner to access it:

```bash
sudo chmod 700 /var/lib/jenkins
```

**If a teammate also needs read access (group way):**

Create a group:

```bash
sudo groupadd jenkinsgrp
```

Add the teammate (`devops`) to it:

```bash
sudo usermod -aG jenkinsgrp devops
```

Give the folder to that group:

```bash
sudo chown -R jenkins:jenkinsgrp /var/lib/jenkins
```

Owner full access, group read and enter, others nothing:

```bash
sudo chmod 750 /var/lib/jenkins
```

**Best for a service (Jenkins running as a background service):** a **system user** with **no login shell**, so nobody can log in as it:

```bash
sudo useradd -r -s /usr/sbin/nologin -d /var/lib/jenkins jenkins
```

| Flag | Meaning |
|---|---|
| `-r` | System user (for services, low UID) |
| `-s /usr/sbin/nologin` | No interactive login |
| `-d /var/lib/jenkins` | Home folder |

> **Interview answer:** "I'd create a dedicated `jenkins` user, give it ownership of `/var/lib/jenkins` and set `chmod 700` so only Jenkins can access it. Since Jenkins runs as a service, I'd make it a system user with no login shell. If others need access, I'd add them to a group and use `chmod 750`."

## 24. Quick interview questions

1. **What is DevOps?** A culture plus automation where Dev and Ops work together to ship small changes quickly and safely with CI/CD, IaC and monitoring.
2. **Continuous Delivery vs Continuous Deployment?** Delivery: every build is ready, a human approves the release. Deployment: every good build goes to production automatically.
3. **SLI vs SLO vs SLA?** SLI = what actually happened (e.g. % of successful requests, p95 latency), SLO = our internal target (99.9%), SLA = customer contract with penalties (99.5%); the SLO is stricter so we get a warning first.
4. **Main parts of Linux?** Kernel, shell, file system, utilities.
5. **Where are config files and logs?** `/etc` and `/var/log`.
6. **What does `chmod 755` mean?** Owner rwx, group r-x, others r-x.
7. **What's in `/etc/passwd` vs `/etc/shadow`?** User accounts vs encrypted passwords.
8. **Why `usermod -aG` and not `-G`?** `-a` appends; without it the user is removed from all other groups.
9. **`kill` vs `kill -9`?** `kill` asks the process to stop cleanly (SIGTERM); `-9` forces it (SIGKILL) with no cleanup.
10. **What is a zombie process?** A finished process whose parent hasn't collected its exit status. Fix the parent or restart it.
11. **Symlink vs hardlink?** Symlink points to a path and breaks if the target is deleted; hardlink shares the inode and survives.
12. **Disk shows free space but you can't create files. Why?** Out of inodes; check `df -i`.
13. **How to make a mount survive a reboot?** Add it to `/etc/fstab`.
14. **Cron for every day at 2 AM?** `0 2 * * * /path/script.sh`.
15. **How to see open ports?** `ss -tuln`.
16. **Forward vs reverse proxy?** Forward serves clients (outbound), reverse serves servers (inbound, load balancing).
17. **404 vs 500 vs 502?** 404 = page not found (client side), 500 = app error, 502 = proxy got a bad answer from the backend.
18. **Server can't reach the internet: first steps?** `ping 8.8.8.8`, `ip route`, `/etc/resolv.conf`, firewall / security groups.
