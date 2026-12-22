# Day 2 - Linux Troubleshooting Scenarios (Real-Time Interview Q&A)

[← All days](../README.md)

> **In short:** 42 real interview scenarios: a slow server (CPU, memory, disk I/O), disk full, zombie and hung processes, OOM kills, networking and DNS, EC2 internet, app-to-DB checks, users and permissions, services, logs, backups with rsync and cron, and Linux basics like links, `/proc` and `>/dev/null 2>&1`. Every answer is written the way you would **say it in an interview**: check → find the cause → fix → prevent.

## Table of Contents

**Part 1: Slow server and processes**
1. [CPU at 100%](#1-cpu-at-100)
2. [Is it CPU, memory or disk I/O?](#2-is-it-cpu-memory-or-disk-io)
3. [Java process using high memory](#3-java-process-using-high-memory)
4. [High load average](#4-high-load-average)
5. [Zombie process](#5-zombie-process)
6. [Hung process: strace and lsof](#6-hung-process-strace-and-lsof)
7. [Which process did the OOM killer kill?](#7-which-process-did-the-oom-killer-kill)
8. [Clear the filesystem cache safely](#8-clear-the-filesystem-cache-safely)
9. [Process vs thread vs job](#9-process-vs-thread-vs-job)

**Part 2: Disk and logs**

10. [Disk full suddenly](#10-disk-full-suddenly)
11. [Clean old log files safely](#11-clean-old-log-files-safely)
12. [Follow and filter logs](#12-follow-and-filter-logs)
13. [Rotate an oversized log](#13-rotate-an-oversized-log)
14. [Logs stopped updating](#14-logs-stopped-updating)
15. [Alert when disk is over 80%](#15-alert-when-disk-is-over-80)

**Part 3: Networking**

16. [Ping by IP works, by hostname fails](#16-ping-by-ip-works-by-hostname-fails)
17. [Find the process using a port](#17-find-the-process-using-a-port)
18. [SSH connection refused](#18-ssh-connection-refused)
19. [EC2 can't reach the internet](#19-ec2-cant-reach-the-internet)
20. [App can't reach the DB on 3306](#20-app-cant-reach-the-db-on-3306)
21. [ping vs traceroute vs mtr](#21-ping-vs-traceroute-vs-mtr)
22. ["Destination Host Unreachable"](#22-destination-host-unreachable)

**Part 4: Users, permissions and SSH access**

23. [User cannot log in](#23-user-cannot-log-in)
24. [Create, lock, unlock a user](#24-create-lock-unlock-a-user)
25. [/etc/passwd vs /etc/shadow](#25-etcpasswd-vs-etcshadow)
26. [Add a user to multiple groups](#26-add-a-user-to-multiple-groups)
27. [Fix "Permission denied"](#27-fix-permission-denied)
28. [Allow SSH only for certain users or groups](#28-allow-ssh-only-for-certain-users-or-groups)

**Part 5: Services and system info**

29. [restart vs reload vs daemon-reload](#29-restart-vs-reload-vs-daemon-reload)
30. [CPU, memory, disk and network info](#30-cpu-memory-disk-and-network-info)
31. [Uptime and last boot](#31-uptime-and-last-boot)
32. [/proc and /sys](#32-proc-and-sys)
33. [Hardlink vs symlink](#33-hardlink-vs-symlink)

**Part 6: Files, backups and cron**

34. [Create and extract .tar.gz and .zip](#34-create-and-extract-targz-and-zip)
35. [rsync: copy with excludes, sync between servers](#35-rsync-copy-with-excludes-sync-between-servers)
36. [rsync vs scp](#36-rsync-vs-scp)
37. [Daily backup with cron](#37-daily-backup-with-cron)
38. [Find old and recently changed files](#38-find-old-and-recently-changed-files)
39. [What `>/dev/null 2>&1` means](#39-what-devnull-21-means)

**Part 7: Revision**

40. [Troubleshooting flow (one picture)](#40-troubleshooting-flow-one-picture)
41. [Quick interview questions](#41-quick-interview-questions)

---

# Part 1: Slow server and processes

## 1. CPU at 100%

**Scenario:** The application server is slow and CPU is at 100%. How do you troubleshoot?

**How I answer (4 steps):** confirm → find the process → fix now → prevent.

1. **Confirm it's real and lasting**, not a 2-second spike. In `top`/`htop`, look at `%id` (idle): near **0%** means the CPU is fully busy. Check `uptime` for the load average too.
2. **Find the process.** Sort processes by CPU to see the top consumer.
3. **Understand before killing.** Is it the app itself under a traffic spike (then scale out), a runaway loop or stuck job (restart it and send the details to the dev team), or something unexpected like a crypto-miner (security incident)?
4. **Prevent it:** a CPU alert (CloudWatch / Prometheus), autoscaling, and a fix for the root cause.

Show a live view of CPU per process (press `P` in `top` to sort by CPU):

```bash
top
```

List the top 10 processes by CPU usage:

```bash
ps -eo pid,ppid,user,%cpu,%mem,cmd --sort=-%cpu | head -11
```

See which **threads** inside one process are using the CPU:

```bash
top -H -p <PID>
```

> **Source fix:** `ps -ef PID` is not a valid way to find the top CPU process; use `ps -eo ... --sort=-%cpu` or `top`. And killing the process is only a **temporary** fix; always find out *why*.

> **One-liner:** Confirm the CPU is really busy with `top`, find the process with `ps --sort=-%cpu`, fix it (scale or restart), then add alerts and fix the root cause.

## 2. Is it CPU, memory or disk I/O?

**Scenario:** The app is slow. How do you find which resource is the problem?

**Definition:** A server slows down when one of **3 resources** runs out: **CPU** (too much work), **memory** (RAM full, so it swaps to disk), or **disk I/O** (processes waiting for the disk).

`top` shows all three in its header:

```
%Cpu(s): 2.0 us, 1.0 sy, 0.0 id, 95.0 wa      ← us/sy high = CPU, wa high = disk I/O
MiB Mem : 7800 total, 120 free, 7500 used     ← low "avail Mem" + swap used = memory
MiB Swap: 2048 total, 1500 used
```

| Problem | Sign | Command to confirm |
|---|---|---|
| **CPU** | `%id` near 0, `us`/`sy` high | `top`, `ps --sort=-%cpu` |
| **Memory** | Low **available** memory, **swap** used, `si`/`so` > 0 | `free -m`, `vmstat 1` |
| **Disk I/O** | High **`wa`** (I/O wait), disk `%util` near 100 | `iostat -x 1`, `iotop` |

Show memory, including the **available** column (that's what really matters, not "free"):

```bash
free -m
```

Show memory and swap activity every second (`si`/`so` = swap in/out; non-zero means memory pressure):

```bash
vmstat 1 5
```

Show per-disk usage and wait time every second (`iostat` comes from the `sysstat` package):

```bash
iostat -x 1 3
```

Show which processes are doing the most disk I/O:

```bash
sudo iotop -o
```

> **One-liner:** Use `top`: high `us/sy` = CPU, high `wa` = disk I/O, low available memory with swap in use = memory; confirm with `ps`, `free`/`vmstat` and `iostat`/`iotop`.

## 3. Java process using high memory

**Scenario:** A Java process uses a lot of memory. How do you analyze and control it?

**Definition:** Java keeps its objects in the **heap**, a memory area whose maximum size is set with **`-Xmx`**. High memory is either a **heap set too big**, **real load**, or a **memory leak** (objects never freed, so memory keeps growing).

1. **Confirm the PID** and its memory (`RES` column) with `top` (press `M`).
2. **Check the heap and garbage collection (GC)**: is the heap full and GC running all the time?
3. **Find what fills the heap**: a histogram of objects, or a heap dump for the dev team.
4. **Control it:** set `-Xms`/`-Xmx` correctly, set container memory limits, and share the heap dump with the developers to fix a leak.

Show heap and GC usage every 5 seconds (`jstat` comes with the JDK):

```bash
jstat -gcutil <PID> 5000
```

Show the classes using the most memory:

```bash
jmap -histo:live <PID> | head -20
```

Save a heap dump file for the developers to analyze:

```bash
jcmd <PID> GC.heap_dump /tmp/app-heap.hprof
```

Set the heap limits when starting the app:

```bash
java -Xms512m -Xmx1g -jar app.jar
```

> **Source fix:** "check with the application team" is right, but say **what you collect first**: heap usage (`jstat`), top objects (`jmap -histo`) and a heap dump (`jcmd`). That shows you can analyze it yourself.

> **One-liner:** Confirm with `top`, check heap and GC with `jstat`, find big objects with `jmap -histo` or a heap dump, then set `-Xmx` correctly and give the dump to the devs if it's a leak.

## 4. High load average

**Scenario:** The server load average is very high. What does it mean and how do you check?

**Definition:** **Load average** is the average number of processes that are **running or waiting** (for CPU, or for disk in "D" state) over the last **1, 5 and 15 minutes**.

Show the load averages:

```bash
uptime
```
```
 10:42:01 up 12 days,  3 users,  load average: 7.90, 6.10, 3.20
                                                1 min  5 min 15 min
```

Show the number of CPU cores to compare with:

```bash
nproc
```

| Load vs cores (4 cores) | Meaning |
|---|---|
| Load **2** | 50% busy, fine |
| Load **4** | Fully used |
| Load **8** | Overloaded: 4 processes always waiting |
| 1-min **higher** than 15-min | Getting **worse** |
| 1-min **lower** than 15-min | Getting **better** |

High load with **low CPU** usage usually means processes are stuck waiting on **disk or network storage** (check `wa` in `top` and `iostat`).

> **One-liner:** Load average is the number of running plus waiting processes over 1, 5 and 15 minutes; compare it to `nproc`. Load above the core count means overloaded, and high load with low CPU means I/O wait.

## 5. Zombie process

**Scenario:** A process shows as a zombie. What's the cause and how do you clean it?

**Definition:** A **zombie** (state `Z`, shown as `<defunct>`) is a process that has **finished**, but its **parent hasn't read its exit status** yet. It uses no CPU or memory, only a slot in the process table.

```
 parent (PID 100) ──started──► child (PID 200) ── finished ──► Z (zombie)
        │                                                        ▲
        └── never called wait() to collect the exit code ────────┘
```

List zombie processes with their parent PID (PPID):

```bash
ps -eo pid,ppid,stat,cmd | awk '$3 ~ /Z/'
```

| Fix | How |
|---|---|
| Ask the parent to collect them | `kill -s SIGCHLD <PPID>` |
| Parent still doesn't | Restart or kill the **parent**; the zombies are adopted by `systemd` (PID 1), which cleans them up |
| Many zombies keep coming | It's a bug in the parent program; report it to the devs |

**You can't kill a zombie** with `kill -9`: it's already dead. You fix the **parent**.

> **Source fix:** `ps -ef | grep top` doesn't find zombies; filter on the **`Z` state** as shown above.

> **One-liner:** A zombie is a finished child whose parent hasn't read its exit status; you can't kill it, so you signal or restart the parent, and PID 1 cleans it up.

## 6. Hung process: strace and lsof

**Scenario:** A process is hung. How do you debug it?

- **`strace`** shows the **system calls** a process is making right now, so you can see what it's stuck on (reading a file, waiting on the network, waiting for a lock).
- **`lsof`** lists the **open files and network connections** of a process.

Check the process state first (`D` = waiting on disk/IO, `S` = sleeping, `R` = running):

```bash
ps -o pid,stat,wchan:20,cmd -p <PID>
```

Attach to the process and watch its system calls live (Ctrl+C to stop):

```bash
sudo strace -p <PID>
```

List the files and network connections it has open:

```bash
sudo lsof -p <PID>
```

| `strace` shows it stuck on | Meaning | Check |
|---|---|---|
| `read(` / `recvfrom(` on a socket | Waiting for a reply from another server | Is the DB/API up? `lsof -p` shows which host |
| `connect(` | Can't connect to a host | DNS, security group, firewall |
| `futex(` | Waiting for a lock between threads | App bug / deadlock; take a thread dump |
| `write(` to a file | Disk full or slow | `df -h`, `iostat` |

> **One-liner:** Check the state with `ps`, see what it's stuck on with `strace -p`, see which file or connection with `lsof -p`, then fix that resource or restart the process.

## 7. Which process did the OOM killer kill?

**Definition:** When the server runs **out of memory**, the kernel's **OOM killer** (Out Of Memory) kills a process to save the system, usually the one using the most memory.

Search the kernel log for OOM kills, with readable timestamps:

```bash
sudo dmesg -T | grep -i -E "out of memory|killed process"
```

Search the kernel messages through journald (works after `dmesg` has rolled over):

```bash
sudo journalctl -k | grep -i "killed process"
```

```
Out of memory: Killed process 4321 (java) total-vm:4500000kB, anon-rss:3900000kB
```

The line shows the **PID**, the **name** and how much memory it used. Older logs are also in `/var/log/messages` (RHEL) or `/var/log/syslog` (Ubuntu).

**Prevent:** right-size memory, set app limits (`-Xmx`, container memory limits), add a memory alert, and fix leaks.

> **One-liner:** `dmesg -T | grep -i "killed process"` shows the PID, name and memory of the process the OOM killer killed; then fix limits or the leak.

## 8. Clear the filesystem cache safely

**Definition:** Linux uses free RAM as a **page cache** (the `buff/cache` column in `free -m`) to keep recently read files in memory. This cache is **given back automatically** when apps need memory, so a big cache is **normal, not a problem**.

Show memory; `buff/cache` is the cache, `available` is what apps can really use:

```bash
free -m
```

If you really need to drop it (for example before a performance test), first write pending data to disk:

```bash
sync
```

Then drop the cache (`1` = page cache, `2` = dentries and inodes, `3` = both):

```bash
echo 1 | sudo tee /proc/sys/vm/drop_caches
```

> **Source fix:** `free -m` only **shows** memory; it doesn't clear anything. And on production you usually **don't** clear the cache: it makes the server slower for a while because files must be read from disk again.

> **One-liner:** The cache is reused automatically, so it's normally left alone; if needed, run `sync` then `echo 1 > /proc/sys/vm/drop_caches`.

## 9. Process vs thread vs job

| | What it is | Memory | See it with |
|---|---|---|---|
| **Process** | A running program with its **own** memory | Own | `ps -ef` |
| **Thread** | A smaller task **inside** a process | **Shared** with the process | `top -H`, `ps -eLf` |
| **Job** | A command you started from **your shell** (foreground or background `&`) | — | `jobs`, `fg`, `bg` |

> **One-liner:** A process has its own memory, threads share their process's memory, and a job is a command started from your current shell.

---

# Part 2: Disk and logs

## 10. Disk full suddenly

**Scenario:** The disk is suddenly full. How do you find large files, including deleted ones?

1. **Which filesystem is full?**
2. **Which folder is big?** Go down level by level.
3. **Which files are big?**
4. **Deleted but still open?** If `df` says full but `du` can't find the space, a process is still holding a **deleted** file (very common with log files).
5. **Out of inodes?** Free space but "No space left on device" means you ran out of inodes (too many small files).

Show which filesystem is full:

```bash
df -h
```

Show the biggest folders under `/`, staying on the same filesystem (`-x`):

```bash
sudo du -xh --max-depth=1 / | sort -h | tail -10
```

Find files bigger than 500 MB:

```bash
sudo find / -xdev -type f -size +500M -exec ls -lh {} \;
```

Find files that are **deleted but still open** (still using space):

```bash
sudo lsof +L1
```

Free that space by restarting the process that holds the file (or empty the file through `/proc` if you can't restart):

```bash
sudo systemctl restart <service>
```

Check inode usage:

```bash
df -i
```

> **One-liner:** `df -h` to find the full filesystem, `du` and `find -size` to find big folders and files, `lsof +L1` for deleted files still held open, and `df -i` for inodes.

## 11. Clean old log files safely

Preview which log files are older than 30 days **before** deleting (always check first):

```bash
sudo find /var/log -type f -name "*.log*" -mtime +30 -print
```

Delete them once the list looks right:

```bash
sudo find /var/log -type f -name "*.log*" -mtime +30 -delete
```

Keep only 30 days of the systemd journal:

```bash
sudo journalctl --vacuum-time=30d
```

**Best practice:** don't clean logs by hand; let **logrotate** rotate, compress and delete them on a schedule (see [section 13](#13-rotate-an-oversized-log)).

> **Source fix:** `find /var/log -type f -mtime +30 -delete` with no name filter can delete files an app still needs; filter by name and run it with `-print` first.

> **One-liner:** Preview with `find ... -mtime +30 -print`, then `-delete`; use `journalctl --vacuum-time` for the journal and logrotate to automate it.

## 12. Follow and filter logs

Follow a log live; `-F` keeps following even after the file is rotated:

```bash
tail -F /var/log/messages
```

Follow a systemd service's logs live:

```bash
journalctl -u nginx -f
```

Search for "error" in any case, with 2 lines of context before and after:

```bash
grep -i -B2 -A2 "error" /var/log/messages
```

Show a service's logs for a time window:

```bash
journalctl -u nginx --since "2026-12-22 10:00" --until "2026-12-22 11:00"
```

Show only errors (priority `err` and worse) since 1 hour ago:

```bash
journalctl -p err --since "1 hour ago"
```

> **Source fix:** `grep` filters by **keyword** only; for **time**, use `journalctl --since/--until` (or `awk`/`sed` on the timestamps of a plain log file).

> **One-liner:** `tail -F` or `journalctl -f` to follow, `grep -i` to filter by keyword, and `journalctl --since/--until` to filter by time.

## 13. Rotate an oversized log

**Definition:** **Log rotation** renames the current log (`app.log` → `app.log.1`), compresses old ones, deletes the oldest, and gives the app a fresh empty file. **logrotate** does this on a schedule.

**Catch:** if you just `mv` the file, the app **keeps writing to the moved file** (it holds the open file), until it's restarted or told to reopen its log.

| Way | Command | When |
|---|---|---|
| Run logrotate now | `sudo logrotate -f /etc/logrotate.d/app` | Best: uses the app's own rules |
| Move + restart | `mv app.log app.log.1` → `systemctl restart app` → `gzip app.log.1` | App can be restarted |
| Empty it in place | `sudo truncate -s 0 /var/log/app.log` | Emergency: disk full, can't restart |

An example rule file at `/etc/logrotate.d/app`: daily, keep 7, compress, and `copytruncate` (copy then empty the file, so the app doesn't need a restart):

```
/var/log/app.log {
    daily
    rotate 7
    compress
    missingok
    notifempty
    copytruncate
}
```

> **Source fix:** the source's `systemctl restart` was missing the service name, and it didn't explain why the restart is needed (the app still holds the old file).

> **One-liner:** Rotate with `logrotate -f`; if you move the file by hand, restart the app (it still writes to the old file), or use `truncate` / `copytruncate` when you can't restart.

## 14. Logs stopped updating

**Scenario:** An app's log file stopped updating. Find the reason.

| # | Check | Command |
|---|---|---|
| 1 | Is the app still running, or hung? | `systemctl status <svc>`, `ps` |
| 2 | Is the disk full? | `df -h`, `df -i` |
| 3 | Can the app write there? | `ls -ld /var/log/app` (owner, permissions) |
| 4 | Did rotation break it? The app may be writing to a **deleted or renamed** file | `sudo lsof -p <PID> \| grep log`, `lsof +L1` |
| 5 | For syslog-based logs: is the log service running? | `systemctl status rsyslog systemd-journald` |
| 6 | Is the app logging somewhere else now? | App config, `journalctl -u <svc>` |

> **One-liner:** Check the process is alive, the disk isn't full, the app can write to the folder, rotation didn't leave it writing to a deleted file (`lsof`), and rsyslog/journald are running.

## 15. Alert when disk is over 80%

Print filesystems above 80% usage (`NR>1` skips the header line, `-P` keeps each filesystem on one line):

```bash
df -hP | awk 'NR>1 && $5+0 > 80 {print $6, $5}'
```

A small script that emails when any filesystem is over 80% (run it from cron every 15 minutes):

```bash
#!/bin/bash
ALERT=$(df -hP | awk 'NR>1 && $5+0 > 80 {print $6, $5}')
if [ -n "$ALERT" ]; then
  echo "$ALERT" | mail -s "Disk alert on $(hostname)" ops-team@example.com
fi
```

Run it every 15 minutes (add this with `crontab -e`):

```
*/15 * * * * /opt/scripts/disk-alert.sh >/dev/null 2>&1
```

**In real projects:** use a monitoring tool instead: the **CloudWatch agent** with an alarm, or **Prometheus node exporter** with an Alertmanager rule.

> **One-liner:** `df -hP | awk '$5+0 > 80'` in a cron script for a quick alert; in production, a CloudWatch or Prometheus alert on disk usage.

---

# Part 3: Networking

## 16. Ping by IP works, by hostname fails

**Definition:** If the **IP** works but the **name** doesn't, the network is fine and **DNS** (name → IP lookup) is broken.

```
 ping 10.0.1.25         ✅  network OK
 ping db.example.com    ❌  "Name or service not known"  →  DNS problem
```

| # | Check | Command |
|---|---|---|
| 1 | Which DNS server is set? | `cat /etc/resolv.conf` |
| 2 | Does that server answer? | `dig db.example.com`, `nslookup db.example.com` |
| 3 | Is there a wrong entry in the local hosts file? | `cat /etc/hosts` |
| 4 | What does the system itself resolve (hosts file + DNS)? | `getent hosts db.example.com` |
| 5 | Can I reach the DNS server at all (port 53)? | `dig @8.8.8.8 db.example.com` |

> **One-liner:** IP works but the name fails means DNS: check `/etc/resolv.conf`, `/etc/hosts`, and test with `dig` / `getent hosts`.

## 17. Find the process using a port

Show which process is listening on port 8080 (`ss` is the modern replacement for `netstat`):

```bash
sudo ss -tulnp | grep :8080
```

Another way to show the process using the port:

```bash
sudo lsof -i :8080
```

> **One-liner:** `ss -tulnp | grep :8080` or `lsof -i :8080` shows the PID and name of the process using the port.

## 18. SSH connection refused

**Definition:** **"Connection refused"** means the server **answered** but **nothing is listening** on port 22 (or a firewall actively rejected it). A **timeout** is different: the packets never got an answer, which usually means a **security group / firewall drop** or a wrong IP.

| Error | Layer | Check |
|---|---|---|
| `Connection refused` | sshd not running / wrong port | `systemctl status sshd`, `ss -tlnp \| grep sshd` |
| `Connection timed out` | Security group, NACL, firewall, wrong IP | AWS SG inbound 22 from your IP, `firewall-cmd --list-all` |
| `Permission denied (publickey)` | Login: wrong key or user | Right key, right user (`ec2-user`), key file permissions |

Check whether sshd is running (from the console or SSM if you can't SSH in):

```bash
sudo systemctl status sshd
```

Check which port sshd is listening on:

```bash
sudo ss -tlnp | grep sshd
```

Test the sshd config for mistakes **before** restarting (a broken config is a common cause):

```bash
sudo sshd -t
```

Read sshd's recent log messages:

```bash
sudo journalctl -u sshd --since "30 min ago"
```

> **One-liner:** Refused = nothing listening (check `systemctl status sshd`, `ss`, `sshd -t`); timeout = security group or firewall; permission denied = wrong key or user.

## 19. EC2 can't reach the internet

```
 PUBLIC subnet:   EC2 (public IP) ──► route 0.0.0.0/0 ──► Internet Gateway ──► internet
 PRIVATE subnet:  EC2 (no public IP) ──► route 0.0.0.0/0 ──► NAT Gateway (in a public subnet) ──► IGW ──► internet
```

| # | Check | What it must be |
|---|---|---|
| 1 | Route table of the instance's subnet | Public: `0.0.0.0/0 → igw-…`. Private: `0.0.0.0/0 → nat-…` |
| 2 | Public IP | Public subnet instances need a **public IP or Elastic IP**; private ones use the NAT's |
| 3 | NAT Gateway (private subnet) | Exists, is in a **public** subnet, state **Available** |
| 4 | Security group **outbound** | Allows 80/443 (the default "all traffic" is fine) |
| 5 | NACL | Allows outbound 80/443 **and inbound return traffic on ports 1024–65535** (NACLs are stateless) |
| 6 | DNS | `dig google.com` works; VPC has DNS resolution enabled |

Test from the instance: first an IP (network), then a name (DNS):

```bash
curl -sI https://1.1.1.1 | head -1
curl -sI https://www.google.com | head -1
```

> **One-liner:** Check the route (IGW for public, NAT for private), a public IP for public subnets, SG outbound, NACL return ports 1024–65535, and DNS.

## 20. App can't reach the DB on 3306

**How I answer: layer by layer, from the app server.** Stop at the first layer that fails.

| # | Layer | Command (from the app server unless noted) | If it fails |
|---|---|---|---|
| 1 | **DNS** | `dig +short db.example.com` | Fix the DNS record |
| 2 | **Network / security group** | `nc -zv db.example.com 3306` (or `telnet`) | Timeout → DB SG must allow 3306 **from the app's SG**; check NACLs |
| 3 | **DB running and listening** | On the DB: `ss -tlnp \| grep 3306` | Refused → start MySQL; if it listens on `127.0.0.1`, set `bind-address = 0.0.0.0` |
| 4 | **DB user allowed from this host** | `mysql -h db.example.com -u app -p` | `Access denied` → grant `'app'@'%'` or the app's IP; check the password |
| 5 | **App config** | Env vars / config file | Wrong host, port or secret |

The error text tells you the layer:

| Error | Layer |
|---|---|
| `Unknown host` | DNS |
| `Connection timed out` | Security group / NACL / route |
| `Connection refused` | MySQL not running or listening only on localhost |
| `Access denied for user` | DB user, password or host grant |
| `Host is blocked because of many connection errors` | MySQL blocked the app's host; run `FLUSH HOSTS` and fix the cause |

> **One-liner:** Go layer by layer: DNS (`dig`), network/SG (`nc -zv host 3306`), DB listening (`ss`, `bind-address`), DB user grants, then the app config; the error text tells you which layer.

## 21. ping vs traceroute vs mtr

| Tool | What it does | Use it to answer |
|---|---|---|
| `ping` | Sends ICMP echo, measures the round-trip time | "Is the host reachable? How fast?" |
| `traceroute` | Shows **every router hop** on the way | "**Where** on the path does it stop or slow down?" |
| `mtr` | `ping` + `traceroute` **live**, with loss % per hop | "Which hop is losing packets, over time?" |

Note: many cloud hosts block ICMP, so a failed `ping` doesn't always mean the host is down; test the real port with `nc -zv host 443`.

> **One-liner:** ping checks reachability, traceroute shows the path hop by hop, and mtr combines both live with packet loss per hop.

## 22. "Destination Host Unreachable"

**Definition:** Your machine (or a router on the way) has **no way to deliver** the packet: there's **no route** to that network, or the target in the **same subnet** didn't answer ARP (it's down or the IP is wrong).

| Check | Command |
|---|---|
| Is there a route / default gateway? | `ip route` |
| Is the network interface up? | `ip link show` |
| Did the neighbor answer ARP? (`FAILED` = no answer) | `ip neigh` |
| Is the IP and subnet mask right? | `ip addr show` |

> **One-liner:** "Destination Host Unreachable" means no route or no ARP answer; check `ip route`, `ip link`, `ip neigh` and the IP/subnet.

---

# Part 4: Users, permissions and SSH access

## 23. User cannot log in

| # | Check | Command | Fix |
|---|---|---|---|
| 1 | Account locked? (`L` / `LK`) | `sudo passwd -S <user>` | `sudo passwd -u <user>` |
| 2 | Locked after too many wrong passwords? | `sudo faillock --user <user>` | `sudo faillock --user <user> --reset` |
| 3 | Password or account expired? | `sudo chage -l <user>` | `sudo chage -E -1 <user>` (no expiry) |
| 4 | Login shell allowed? (`/sbin/nologin` blocks login) | `grep <user> /etc/passwd` | `sudo usermod -s /bin/bash <user>` |
| 5 | SSH allows this user? | `grep -E "AllowUsers\|AllowGroups\|DenyUsers" /etc/ssh/sshd_config` | Add the user/group |
| 6 | SSH key permissions right? | `ls -la ~<user>/.ssh` | `.ssh` = 700, `authorized_keys` = 600, owned by the user |
| 7 | What do the logs say? | `/var/log/secure` (RHEL), `/var/log/auth.log` (Ubuntu) | The exact reason is here |

> **One-liner:** Check lock (`passwd -S`, `faillock`), expiry (`chage -l`), shell in `/etc/passwd`, `AllowUsers` in sshd_config, `.ssh` permissions, and `/var/log/secure`.

## 24. Create, lock, unlock a user

Create a user with a home directory and bash as the shell:

```bash
sudo useradd -m -s /bin/bash devuser
```

Set the user's password:

```bash
sudo passwd devuser
```

Lock the account (password login is blocked):

```bash
sudo passwd -l devuser
```

Unlock it:

```bash
sudo passwd -u devuser
```

Delete the user and their home directory:

```bash
sudo userdel -r devuser
```

Note: `passwd -l` blocks **password** login only; a user with an SSH key can still log in. To block everything, also expire the account: `sudo usermod -e 1 devuser`.

> **One-liner:** `useradd -m` creates, `passwd -l` / `-u` lock and unlock the password, `usermod -e 1` blocks key logins too, and `userdel -r` removes the user and home.

## 25. /etc/passwd vs /etc/shadow

| | `/etc/passwd` | `/etc/shadow` |
|---|---|---|
| Holds | Username, UID, GID, home, shell | **Hashed** password, password age and expiry |
| Who can read | Everyone | **Only root** |
| Example | `devuser:x:1001:1001::/home/devuser:/bin/bash` | `devuser:$6$abc...:20000:0:99999:7:::` |

The `x` in `/etc/passwd` means "the password is in `/etc/shadow`". Passwords are **hashed** (one-way, `$6$` = SHA-512), not encrypted.

> **One-liner:** `/etc/passwd` holds account info and is readable by all; `/etc/shadow` holds hashed passwords and expiry and only root can read it.

## 26. Add a user to multiple groups

Add the user to two extra groups **without removing** their existing ones (`-a` = append):

```bash
sudo usermod -aG docker,wheel devuser
```

Check the user's groups:

```bash
id devuser
```

Without `-a`, `-G` **replaces** all the user's groups. The user must **log out and in** for new groups to apply.

> **Source fix:** the source command `usermod -aG group1,group2` was missing the **username** at the end.

> **One-liner:** `usermod -aG g1,g2 user` adds groups; never forget `-a`, or the user loses their other groups.

## 27. Fix "Permission denied"

| # | Check | Command |
|---|---|---|
| 1 | Owner, group and permissions of the file | `ls -l file` |
| 2 | **Every folder on the path** needs `x` to enter it | `namei -l /path/to/file` |
| 3 | Extra ACL rules on the file | `getfacl file` |
| 4 | SELinux blocking it (RHEL)? | `ls -Z file`, `sudo ausearch -m avc -ts recent` |
| 5 | Which user is the app really running as? | `ps -o user= -p <PID>` |

Give the right owner and group:

```bash
sudo chown appuser:appgroup /data/app.conf
```

Give the owner read and write permission:

```bash
sudo chmod u+rw /data/app.conf
```

Avoid `chmod 777`: it fixes the error by giving **everyone** full access, which is a security hole.

> **One-liner:** Check `ls -l`, `x` on every parent folder (`namei -l`), ACLs and SELinux, then fix with `chown` / `chmod`, never `777`.

## 28. Allow SSH only for certain users or groups

Open the SSH server config file:

```bash
sudo vim /etc/ssh/sshd_config
```

Add the users and groups that are allowed (everyone else is refused):

```
AllowUsers admin devops
AllowGroups sysadmin
```

Test the config for mistakes before applying it:

```bash
sudo sshd -t
```

Apply it (a reload is enough; existing sessions stay open):

```bash
sudo systemctl reload sshd
```

**Safety tip:** keep your current SSH session open and test with a **new** session, so a mistake doesn't lock you out.

> **One-liner:** Add `AllowUsers` / `AllowGroups` to `sshd_config`, test with `sshd -t`, reload sshd, and test from a new session.

---

# Part 5: Services and system info

## 29. restart vs reload vs daemon-reload

| Command | What it does | Downtime? | Use when |
|---|---|---|---|
| `systemctl restart nginx` | Stops then starts the service | Short, yes | Code change, or the service can't reload |
| `systemctl reload nginx` | Re-reads its **config** without stopping | No | Config change (only if the service supports it) |
| `systemctl daemon-reload` | systemd re-reads the **unit files** (`.service`) | No (the service itself isn't touched) | You edited a `.service` file; then restart the service |

Run this after editing a unit file, then restart the service so it uses the new unit:

```bash
sudo systemctl daemon-reload && sudo systemctl restart myapp
```

> **One-liner:** restart = stop + start, reload = re-read the app's config without stopping, daemon-reload = systemd re-reads `.service` files after you edit them.

## 30. CPU, memory, disk and network info

| What | Command |
|---|---|
| CPU model and cores | `lscpu`, `nproc`, `cat /proc/cpuinfo` |
| Memory | `free -h`, `cat /proc/meminfo` |
| Disks and partitions | `lsblk`, `df -h` |
| Network interfaces and IPs | `ip addr show` |
| Interface speed | `ethtool eth0` |
| OS version | `cat /etc/os-release` |

> **One-liner:** `lscpu` for CPU, `free -h` for memory, `lsblk`/`df -h` for disks, `ip addr` for network.

## 31. Uptime and last boot

Show how long the server has been up, plus the load average:

```bash
uptime
```

Show the exact time of the last boot:

```bash
uptime -s
```

Show the history of reboots:

```bash
last reboot | head -5
```

> **Source fix:** `uptime` shows how long the server has been running, not the boot time; use `uptime -s` or `who -b` for the last boot.

> **One-liner:** `uptime` for how long it's been up, `uptime -s` or `who -b` for the last boot time, `last reboot` for the history.

## 32. /proc and /sys

| | `/proc` | `/sys` |
|---|---|---|
| What | A **virtual** filesystem (in memory, not on disk) showing **kernel and process** info | A virtual filesystem showing **devices and kernel settings** |
| Examples | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>/status` | `/sys/class/net/eth0/`, `/sys/block/` |
| Used for | Monitoring: tools like `top`, `free`, `ps` read from here | Device info and tuning |

Kernel settings in `/proc/sys` are changed with `sysctl` (for example `sysctl vm.swappiness`), and made permanent in `/etc/sysctl.conf`.

> **One-liner:** `/proc` is a virtual filesystem with process and kernel info (what `top` and `free` read), and `/sys` exposes devices and kernel settings.

## 33. Hardlink vs symlink

**Definition:** Every file's data is found through an **inode** (the file's ID). A **hardlink** is another name for the **same inode**; a **symlink** is a small file that holds a **path** to another file.

```
 hardlink:  file1 ──┐                     symlink:  link ──► "file1" (a path) ──► inode 1234
                    ├──► inode 1234 (data)
            file2 ──┘
```

| | Hardlink | Symlink (soft link) |
|---|---|---|
| Points to | The **inode** (same data) | A **path** |
| Original deleted | Still works (data stays until the last name is gone) | **Breaks** (dangling link) |
| Across filesystems | ❌ No | ✅ Yes |
| Link to a folder | ❌ No | ✅ Yes |
| Command | `ln file1 file2` | `ln -s file1 link` |

> **One-liner:** A hardlink is another name for the same inode and survives the original's deletion; a symlink is a pointer to a path, breaks if the target is deleted, and can cross filesystems.

---

# Part 6: Files, backups and cron

## 34. Create and extract .tar.gz and .zip

Create a compressed archive of `/data` (`c` create, `z` gzip, `v` verbose, `f` file name):

```bash
tar -czvf backup.tar.gz /data
```

List what's inside without extracting:

```bash
tar -tzf backup.tar.gz
```

Extract it into `/restore`:

```bash
tar -xzvf backup.tar.gz -C /restore
```

Create a zip of `/data`:

```bash
zip -r archive.zip /data
```

Extract a zip into `/restore`:

```bash
unzip archive.zip -d /restore
```

> **Source fix:** the source listed `zip` to **create** a zip but never showed how to **extract** one; that's `unzip`.

> **One-liner:** `tar -czvf` creates, `tar -xzvf` extracts (`-C` for the target folder), `zip -r` / `unzip` for zip files.

## 35. rsync: copy with excludes, sync between servers

Copy a folder but skip all `.log` files (`-a` keeps permissions and times, `-v` verbose):

```bash
rsync -av --exclude='*.log' /source/ /destination/
```

Sync to another server over SSH, compressed (`-z`):

```bash
rsync -avz /data/ user@remote:/backup/
```

Do a **dry run** first to see what would change, without copying:

```bash
rsync -avzn /data/ user@remote:/backup/
```

| Detail | Meaning |
|---|---|
| `/source/` (with `/`) | Copy the **contents** of the folder |
| `/source` (no `/`) | Copy the **folder itself** into the destination |
| `--delete` | Also delete files at the destination that no longer exist at the source (exact mirror; use carefully) |

> **One-liner:** `rsync -avz src/ user@host:/dst/` syncs only changes over SSH; use `--exclude` to skip files and `-n` for a dry run first.

## 36. rsync vs scp

| | `rsync` | `scp` |
|---|---|---|
| Copies | Only the **changes** | Everything, every time |
| Resume after a break | ✅ Yes (`--partial`) | ❌ No |
| Excludes, dry run, mirror | ✅ Yes | ❌ No |
| Best for | Big or repeated transfers, backups | A quick one-time copy of a file |

> **One-liner:** rsync copies only what changed and can resume, so it's better for backups and big transfers; scp is fine for a quick one-off copy.

## 37. Daily backup with cron

Open your crontab to add a job:

```bash
crontab -e
```

Run the backup every day at 2 AM, and send both normal output and errors to a log file:

```
0 2 * * * rsync -az /data/ /backup/ >> /var/log/backup.log 2>&1
```

```
 ┌──── minute (0)
 │ ┌── hour (2 = 2 AM)
 │ │ ┌ day of month (* = every)
 │ │ │ ┌ month (* = every)
 │ │ │ │ ┌ day of week (* = every)
 0 2 * * *  command
```

**Tips:** cron has a very short `PATH`, so use **full paths** in scripts; check that it ran in the log (or `grep CRON /var/log/cron` on RHEL); and **test restoring** a backup, not just creating it.

> **One-liner:** `0 2 * * * rsync -az /data/ /backup/ >> /var/log/backup.log 2>&1` runs a daily 2 AM backup and logs output and errors.

## 38. Find old and recently changed files

Delete files older than 30 days in `/backup` (check with `-print` first):

```bash
find /backup -type f -mtime +30 -delete
```

Find files changed in the last 24 hours:

```bash
find /var/log -type f -mtime -1
```

Find files changed in the last 30 minutes:

```bash
find /etc -type f -mmin -30
```

| Option | Meaning |
|---|---|
| `-mtime +30` | Modified **more** than 30 days ago |
| `-mtime -1` | Modified **less** than 1 day ago |
| `-mmin -30` | Modified less than 30 **minutes** ago |

> **One-liner:** `find -mtime +30` for old files, `-mtime -1` or `-mmin -30` for recent ones; preview with `-print` before `-delete`.

## 39. What `>/dev/null 2>&1` means

**Definition:** Every command has 2 outputs: **stdout** (number **1**, normal output) and **stderr** (number **2**, errors). **`/dev/null`** is a "black hole" file that throws away anything written to it.

| Part | Meaning |
|---|---|
| `>/dev/null` | Send **stdout** to the black hole |
| `2>&1` | Send **stderr** to the same place as stdout |
| Together | Throw away **all** output and errors |

```
 0 2 * * * /opt/backup.sh >/dev/null 2>&1      ← cron job runs silently (no emails)
```

**Order matters:** `>/dev/null 2>&1` hides both, but `2>&1 >/dev/null` still shows errors (stderr was pointed at the screen before stdout moved).

In real jobs, prefer logging (`>> /var/log/job.log 2>&1`) over throwing everything away, so you can debug failures.

> **One-liner:** `>/dev/null 2>&1` throws away both normal output and errors, so a cron job runs silently.

---

# Part 7: Revision

## 40. Troubleshooting flow (one picture)

```
                         Server is slow
                               │
                         top / uptime
           ┌───────────────────┼────────────────────┐
     %id ≈ 0 (CPU)       wa high (disk I/O)    low available mem / swap
           │                   │                    │
   ps --sort=-%cpu        iostat -x, iotop      free -m, vmstat 1
   top -H -p PID          df -h, lsof +L1       dmesg -T | grep -i killed
           │                   │                    │
   scale / restart /      clean disk, fix       fix leak, -Xmx /
   fix the code           the heavy job         limits, more RAM
           └───────────────────┼────────────────────┘
                     add alerts + fix root cause

                   Can't connect to something
                               │
    DNS (dig) → network/SG (nc -zv host port) → service listening (ss -tlnp)
              → config / auth (logs: journalctl, /var/log/secure)
```

> **One-liner:** For slowness, find which resource is full (CPU, memory or I/O) and the process behind it; for connections, go DNS → network → service → config/auth.

## 41. Quick interview questions

1. **CPU at 100%, first step?** Confirm with `top` (`%id` near 0), then find the process with `ps -eo pid,%cpu,cmd --sort=-%cpu`.
2. **How do you tell CPU, memory and I/O problems apart?** In `top`: high `us/sy` = CPU, high `wa` = I/O, low available memory plus swap = memory.
3. **What is load average?** Running plus waiting processes over 1, 5 and 15 minutes; compare it with `nproc`.
4. **High load but low CPU?** Processes are waiting on disk or network storage (I/O wait).
5. **Can you kill a zombie?** No, it's already dead; signal or restart its parent.
6. **How do you see what a hung process is doing?** `strace -p <PID>` for system calls, `lsof -p <PID>` for open files and connections.
7. **Which process did the OOM killer kill?** `dmesg -T | grep -i "killed process"`.
8. **Should you clear the page cache?** Usually no: Linux frees it automatically when apps need memory.
9. **`df` says full but `du` doesn't find the files?** Deleted files still held open: `lsof +L1`, then restart that process.
10. **Free space but "No space left on device"?** Out of inodes: `df -i`.
11. **You moved a log file but the disk didn't free up. Why?** The app still writes to the moved file; restart it or use `copytruncate`.
12. **IP works but hostname doesn't?** DNS: check `/etc/resolv.conf`, `/etc/hosts`, `dig`.
13. **Which process uses port 8080?** `ss -tulnp | grep :8080` or `lsof -i :8080`.
14. **SSH refused vs timed out?** Refused = nothing listening on 22; timed out = security group or firewall.
15. **Private EC2 needs internet. What does it need?** A route `0.0.0.0/0` to a NAT Gateway that sits in a public subnet.
16. **App can't reach MySQL. Your steps?** DNS → `nc -zv host 3306` → MySQL listening and `bind-address` → user grants → app config.
17. **ping vs traceroute vs mtr?** Reachability, the path hop by hop, and both live with packet loss.
18. **User can't log in. What do you check?** `passwd -S`, `faillock`, `chage -l`, shell, `AllowUsers`, `.ssh` permissions, `/var/log/secure`.
19. **What's the risk of `usermod -G` without `-a`?** It removes the user from all their other groups.
20. **Why does a folder need `x` permission?** Without `x` you can't enter the folder or reach files inside it.
21. **reload vs restart vs daemon-reload?** Reload re-reads the config without stopping; restart stops and starts; daemon-reload makes systemd re-read edited `.service` files.
22. **Hardlink vs symlink?** A hardlink shares the inode and survives deletion of the original; a symlink stores a path and breaks.
23. **rsync vs scp?** rsync copies only changes and can resume; scp copies everything each time.
24. **What does `>/dev/null 2>&1` do?** It throws away both normal output and errors.
