# The Complete VPS Mastery Guide: From Zero to Production Infrastructure Engineer

> **Target Audience:** Software developers who write code (Node.js, React, Python, etc.) and want to independently buy, configure, secure, deploy, monitor, troubleshoot, and scale production **VPS (Virtual Private Server)** infrastructure without relying on a system administrator.
>
> **Primary Operating System:** **Ubuntu Server LTS (Long-Term Support)** — specifically Ubuntu 22.04 LTS / 24.04 LTS. Where commands differ for **RHEL (Red Hat Enterprise Linux)**, **CentOS**, or **Rocky Linux**, the differences are explicitly noted.
>
> **How to Use This Guide:** Every major technical concept follows a consistent 9-part learning framework:
> 1. **What is it?** (Plain-English definition + analogy)
> 2. **Why does it exist?** (The problem it solved historically)
> 3. **Why do we need it?** (What breaks or becomes impossible without it)
> 4. **How does it work internally?** (Under-the-hood mechanics)
> 5. **Where is it used in real-world applications?** (Practical production context)
> 6. **How do I configure it?** (Step-by-step setup with verification)
> 7. **Which commands should I know?** (Essential CLI tools)
> 8. **What mistakes should I avoid?** (Common production pitfalls)
> 9. **How do I troubleshoot it?** (Diagnostic steps when things go wrong)

---

## Table of Contents

- [1. VPS Fundamentals](#1-vps-fundamentals)
- [2. VPS Architecture and Infrastructure](#2-vps-architecture-and-infrastructure)
- [3. VPS Providers and Pricing](#3-vps-providers-and-pricing)
- [4. Linux Operating System Mastery](#4-linux-operating-system-mastery)
- [5. SSH and Remote Server Management](#5-ssh-and-remote-server-management)
- [6. Networking Mastery](#6-networking-mastery)
- [7. Storage and Disk Management](#7-storage-and-disk-management)
- [8. VPS Security and Hardening](#8-vps-security-and-hardening)
- [9. Web Hosting and Application Deployment](#9-web-hosting-and-application-deployment)
- [10. Domains, DNS, and SSL](#10-domains-dns-and-ssl)
- [11. Process and Service Management](#11-process-and-service-management)
- [12. Docker and Containers](#12-docker-and-containers)
- [13. Database Administration](#13-database-administration)
- [14. Performance and Resource Monitoring](#14-performance-and-resource-monitoring)
- [15. Backups and Disaster Recovery](#15-backups-and-disaster-recovery)
- [16. Advanced Cloud and Networking Concepts](#16-advanced-cloud-and-networking-concepts)
- [17. CI/CD and Production DevOps](#17-cicd-and-production-devops)
- [18. Real-World Projects (Beginner to Production)](#18-real-world-projects-beginner-to-production)
- [19. Real Production Scenarios: Multi-App VPS Management](#19-real-production-scenarios-multi-app-vps-management)
- [20. Troubleshooting Handbook](#20-troubleshooting-handbook)
- [21. Command Reference Cheat Sheet](#21-command-reference-cheat-sheet)
- [22. 30-Day Learning Roadmap and Mastery Tests](#22-30-day-learning-roadmap-and-mastery-tests)

---

## 1. VPS Fundamentals

Before typing a single command, you must understand what a server actually is and what you are renting when you pay a cloud provider every month.

### 1.1 What is a Server?

* **What is it?** A **server** is simply a computer designed to stay powered on 24/7, connected to a fast, reliable internet connection, waiting to receive requests from other computers (called **clients**, such as your browser or mobile app) and send back responses.
* **Analogy:** Think of your laptop as a personal kitchen where you cook for yourself and close up when you sleep. A server is a commercial restaurant kitchen that stays open 24/7, has industrial power and backup generators, and serves hundreds of customers simultaneously.
* **Why does it exist & why do we need it?** Your laptop goes to sleep, disconnects from Wi-Fi, has a dynamic home IP address that changes, and sits behind your home router. You cannot reliably host a business website or API on it. A server lives in a **data centre** with redundant power, cooling, and high-speed fiber optic internet.
* **How does it work internally?** Hardware-wise, it has the same core parts as your PC: **CPU (Central Processing Unit)**, **RAM (Random Access Memory)**, **Storage (SSD/NVMe/HDD)**, and a **NIC (Network Interface Card)**. However, server hardware uses **ECC (Error-Correcting Code)** RAM to prevent memory corruption, enterprise-grade CPUs (like AMD EPYC or Intel Xeon) with dozens of cores, and no monitor or keyboard attached (called **headless** operation).

### 1.2 What is a VPS (Virtual Private Server)?

* **What is it?** A **VPS (Virtual Private Server)** is a slice of one powerful physical server that behaves like its own completely independent computer. It has its own **OS (Operating System)**, its own dedicated or allocated CPU, RAM, disk space, and its own **IP (Internet Protocol)** address.
* **Analogy:** Imagine a massive 20-story apartment building (the **physical server**). You don't need to buy the whole building to live in it. Instead, you rent one locked apartment (the **VPS**). You have your own front door key (**root access**), your own kitchen and bathroom (**OS, RAM, disk**), and your neighbors cannot walk into your apartment or see your furniture. However, you all share the building's foundation and main water/electricity pipes (**physical hardware and network**).
* **Why does it exist?** A real physical server might have 128 CPU cores and 512 GB of RAM—far too expensive and overkill for a developer hosting a Node.js API and a React frontend. Virtualization lets a provider split that giant machine into 50 smaller, affordable VPS instances.

### 1.3 Virtualization & Hypervisors

* **What is Virtualization?** Virtualization is the software technology that tricks an operating system into thinking it is running on its own dedicated physical hardware, even though it is actually sharing one physical machine with many other virtual machines.
* **What is a Hypervisor?** A **hypervisor** (also called a **VMM — Virtual Machine Monitor**) is the specialized software layer installed on the physical server that creates, runs, and isolates multiple VPS instances (called **VMs — Virtual Machines** or **guests**) on top of the physical machine (the **host**).

#### Hypervisor Types & Technologies

| Technology | Full Name / Type | How It Works | Where Used in Real World |
| :--- | :--- | :--- | :--- |
| **KVM** | Kernel-based Virtual Machine (Type 1 built into Linux kernel) | Turns the Linux kernel itself into a bare-metal hypervisor. Uses hardware virtualization extensions (`Intel VT-x` / `AMD-V`) for near-native speed. | **DigitalOcean, Hetzner, Vultr, Linode, Google Cloud, AWS (historically)** |
| **QEMU** | Quick Emulator | Emulates hardware devices (network cards, disks, BIOS). Almost always paired with **KVM** (`KVM + QEMU`) so KVM handles fast CPU/RAM execution and QEMU emulates virtual devices. | Standard pairing on most modern Linux VPS providers |
| **AWS Nitro** | Custom Hardware-Assisted Hypervisor | Offloads virtualization overhead (networking, storage, security) onto dedicated AWS Nitro hardware cards, giving near-100% bare-metal performance. | **AWS EC2** (modern instances like `t3`, `c5`, `m6i`) |
| **VMware ESXi** | Enterprise Type 1 Hypervisor | Commercial bare-metal hypervisor heavily used in corporate private data centres. | Enterprise private clouds, some legacy VPS hosts |
| **Xen** | Type 1 Microkernel Hypervisor | Separates hardware drivers into a privileged control domain (`Dom0`). | Older AWS EC2 instances, some specialized hosts |
| **OpenVZ / LXC** | OS-Level Virtualization (Containers, not full VMs) | Shares one Linux kernel among all guests. Lighter, but you cannot load custom kernel modules or run a different OS kernel. | Ultra-cheap budget VPS plans (avoid for serious production) |

> [!TIP]
> **What should you look for when buying a VPS?** Always choose **KVM** (or **AWS Nitro**). Avoid OpenVZ for production workloads because shared-kernel virtualization can restrict Docker, VPNs (like WireGuard), and custom firewall rules.

### 1.4 Compute, Memory, and Storage Concepts

#### CPU, vCPU, CPU Sharing, and CPU Steal Time
* **Physical Core vs. Thread:** A physical CPU has **cores** (independent processing units). Using **SMT (Simultaneous Multithreading)** (Intel calls it Hyper-Threading), one physical core can handle 2 hardware threads simultaneously.
* **What is a vCPU (Virtual CPU)?** A **vCPU** is the unit of CPU power assigned to your VPS by the hypervisor. Usually, 1 vCPU maps to 1 hardware thread (or a time-sliced share of a physical core).
* **Dedicated vs. Shared CPU:**
  * **Shared CPU (Standard / Burstable):** Your vCPUs share underlying physical cores with other customers ("noisy neighbors"). Fine for websites, APIs, staging, and normal workloads.
  * **Dedicated CPU:** Physical cores are pinned exclusively to your VPS. Zero neighbor interference. Needed for heavy video encoding, high-throughput databases, or latency-sensitive workloads.
* **What is CPU Steal Time (`%st`)?** When your VPS wants to run a calculation on its vCPU, but the hypervisor makes it wait because another customer's VPS on the same physical host is currently using that physical core, the waiting time is recorded as **CPU steal time**.
  * **How to check it:** Run `top` and look at the `%Cpu(s)` line for `st` (steal). If `st` is consistently above `5%–10%`, your VPS has a "noisy neighbor" problem or your provider is **overselling** CPU.

#### RAM (Random Access Memory) & Swap Memory
* **What is RAM?** RAM is ultra-fast temporary memory where your OS and running programs (Node.js, MySQL, Nginx) store active data and code while running. When power is lost, RAM is wiped.
* **What happens when RAM runs out?** The Linux kernel triggers the **OOM Killer (Out-Of-Memory Killer)**, which ruthlessly terminates processes (often MySQL or your Node.js app!) to keep the kernel alive.
* **What is Swap Memory?** **Swap** is a designated file or partition on your disk (SSD/NVMe) that Linux uses as emergency overflow when physical RAM is full.
  * **Why do we need it?** Swap prevents instant OOM crashes during sudden traffic spikes.
  * **Warning:** Disk is 100x–1000x slower than RAM. If your server is constantly reading/writing to swap (**thrashing**), performance will crawl. Swap is a safety net, not a replacement for buying enough RAM.

#### Storage Types: HDD vs. SATA SSD vs. NVMe SSD

| Storage Type | Full Name | Speed (Typical) | Analogy | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **HDD** | Hard Disk Drive (Spinning magnetic platters) | ~80–160 MB/s, very slow random I/O | Searching a physical filing cabinet | Cold backups, large archival storage |
| **SATA SSD** | Serial ATA Solid State Drive | ~500 MB/s, fast random I/O | Searching an indexed digital spreadsheet | General web hosting, older VPS plans |
| **NVMe SSD** | Non-Volatile Memory Express (Direct PCIe bus) | ~3,000–7,000+ MB/s, ultra-low latency | Data sitting right next to the CPU | Production databases (MySQL/Postgres), Docker, high-traffic apps |

### 1.5 Networking, Uptime, IPs, and Root Access

* **Bandwidth vs. Network Throughput:**
  * **Network Throughput (Port Speed):** How wide the pipe is—the maximum speed at any instant, measured in **Mbps (Megabits per second)** or **Gbps (Gigabits per second)** (e.g., 1 Gbps port).
  * **Bandwidth (Monthly Data Transfer):** The total volume of water that flows through the pipe in a month, measured in **GB (Gigabytes)** or **TB (Terabytes)** (e.g., 2 TB/month included).
* **Server Uptime:** The percentage of time a server stays online and reachable. `99.9%` ("three nines") allows ~43 minutes of downtime per month. `99.99%` ("four nines") allows ~4.3 minutes per month.
* **Public IP vs. Private IP:**
  * **Public IP:** Globally unique address routable on the open internet (e.g., `203.0.113.45`). Anyone in the world can reach your server via this IP.
  * **Private IP:** Internal address used only inside a data centre's private network / **VPC (Virtual Private Cloud)** (e.g., `10.0.1.15`, `172.16.x.x`, `192.168.x.x`). Not reachable from the internet; used for fast, free, secure communication between your app server and database server.
* **IPv4 vs. IPv6:**
  * **IPv4:** 32-bit address written as four numbers (`192.0.2.10`). Only ~4.3 billion exist, so they are scarce and many cloud providers now charge extra per IPv4 address.
  * **IPv6:** 128-bit address written in hexadecimal (`2001:0db8:85a3::8a2e:0370:7334`). Virtually unlimited supply (`3.4 × 10^38` addresses).
* **Root Access:** `root` is the Linux superuser account (UID `0`) with unrestricted power over the entire OS—installing software, opening ports, editing system files, or even deleting the entire OS.

### 1.6 Hosting Models Compared

| Hosting Model | What It Is | Isolation | Control | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Shared Hosting** | Hundreds of websites share one OS, one web server, and one resource pool (cPanel). | Very Low | No root access | Simple static sites, hobby WordPress blogs |
| **VPS Hosting** | Virtual machine sharing physical hardware via a hypervisor (shared or dedicated vCPU). | High (dedicated OS & kernel) | Full `root` access | 90% of developer workloads: APIs, React/Next.js, databases, Docker |
| **VDS (Virtual Dedicated Server)** | A VPS with **strictly dedicated** physical CPU cores and RAM (no overselling). | Very High | Full `root` access | CPU-heavy apps, consistent low-latency databases |
| **Dedicated / Bare Metal Server** | You rent the entire physical machine—zero hypervisor, zero neighbors. | Complete (physical) | Full hardware & OS control | Massive databases, custom virtualization, strict compliance |
| **Cloud Server** | A VPS backed by cloud orchestration (APIs, instant scaling, elastic block storage, VPCs). | High | Full `root` + cloud API | Production apps needing snapshots, load balancers, auto-scaling |
| **Virtual Machine (VM)** | The technical term for any virtualized computer running a full guest OS on a hypervisor. | High | Full `root` | Running isolated OS environments |
| **Container (e.g., Docker)** | Packages an app + its dependencies sharing the host Linux kernel (lighter than a VM). | Process-level | App-level inside container | Microservices, reproducible deployments (usually run *inside* a VPS!) |
| **Serverless (e.g., AWS Lambda)** | Cloud runs your single function on demand and bills per millisecond; you never manage a server. | Function-level | Code only (no OS access) | Event-driven webhooks, spiky background jobs |

---

## 2. VPS Architecture and Infrastructure

### 2.1 End-to-End Infrastructure Layers

When you click **"Create Droplet"** or **"Launch Instance"**, your VPS is placed inside a massive, multi-layered physical facility:

1. **Physical Data Centre:** A fortress-like building with biometric security, redundant power grids + diesel generators, **UPS (Uninterruptible Power Supply)** batteries, precision HVAC cooling, and multiple Tier-1 fiber internet carriers.
2. **Server Racks & Physical Servers:** Racks hold stacked **1U/2U blade servers**—each packed with dual AMD EPYC/Intel Xeon CPUs, hundreds of GB of ECC RAM, and arrays of NVMe SSDs.
3. **Top-of-Rack (ToR) Switches & Routers:** High-speed 25Gbps/100Gbps fiber switches connect every physical server in the rack to the data centre's core routers and out to the public internet.
4. **Virtualization Layer (Hypervisor):** The host Linux OS + KVM/QEMU (or AWS Nitro) divides physical CPU, RAM, and NVMe storage into isolated virtual machines.
   * **Virtual NIC (`vNIC` / `virtio-net`):** A software network card inside your VPS bridged to the physical server's NIC.
   * **Virtual Disk (`vda` / `nvme0n1`):** A virtual block device mapped either to a local NVMe partition or a **networked distributed storage volume** (like AWS **EBS — Elastic Block Store** or Ceph).
5. **Regions & Availability Zones (AZs):**
   * **Region:** A geographic location (e.g., `us-east-1` N. Virginia, `ap-south-1` Mumbai, `fsn1` Falkenstein). Pick the region closest to your users to minimize **latency** (round-trip time).
   * **Availability Zone (AZ):** One or more physically separate data centres within the same region, with independent power and cooling, linked by ultra-low-latency fiber. If AZ-1 floods or loses power, AZ-2 stays online.

### 2.2 Architecture Diagrams

#### Diagram 1: Data Centre → Physical Server → Hypervisor → Multiple VPS Instances

```mermaid
flowchart TD
    DC["Physical Data Centre (Power, Cooling, Fiber Internet)"] --> RACK["Server Rack + Top-of-Rack Switch"]
    RACK --> HW["Physical Server Hardware (64-Core CPU, 512 GB ECC RAM, NVMe Pool, 25Gbps NIC)"]
    HW --> HYP["Hypervisor Layer (Linux Host + KVM / QEMU / AWS Nitro)"]
    HYP --> VPS1["VPS 1: Ubuntu 24.04 (4 vCPU, 8 GB RAM, 80 GB Virtual Disk)"]
    HYP --> VPS2["VPS 2: Ubuntu 22.04 (2 vCPU, 4 GB RAM, 40 GB Virtual Disk)"]
    HYP --> VPS3["VPS 3: Rocky Linux 9 (8 vCPU, 16 GB RAM, 160 GB Virtual Disk)"]
```

#### Diagram 2: How a User's Browser Connects to a VPS-Hosted Application

```mermaid
sequenceDiagram
    participant User as User Browser
    participant DNS as DNS Resolver
    participant FW as VPS Firewall (UFW / Security Group)
    participant Nginx as Nginx Reverse Proxy (:443)
    participant App as Node.js API (:3000)
    participant DB as MySQL Database (:3306)

    User->>DNS: Where is api.example.com?
    DNS-->>User: Returns VPS Public IP (203.0.113.45)
    User->>FW: HTTPS Request (TCP Port 443)
    FW->>Nginx: Allowed! Forward to Nginx
    Nginx->>Nginx: Decrypt TLS/SSL Certificate
    Nginx->>App: Proxy HTTP to localhost:3000
    App->>DB: Query data on localhost:3306
    DB-->>App: Return rows
    App-->>Nginx: JSON Response
    Nginx-->>User: Encrypted HTTPS Response
```

#### Diagram 3: Multiple Applications Running Safely on One VPS

```mermaid
flowchart LR
    Internet((Internet)) -->|Port 80/443| Nginx["Nginx Reverse Proxy"]
    Nginx -->|"app1.example.com"| React1["Static React Build (/var/www/app1)"]
    Nginx -->|"api1.example.com"| Node1["PM2: Node.js API #1 (127.0.0.1:3001)"]
    Nginx -->|"api2.example.com"| Node2["PM2: Node.js API #2 (127.0.0.1:3002)"]
    Nginx -->|"analytics.example.com"| Py1["Systemd/Docker: FastAPI (127.0.0.1:8000)"]
    Node1 --> MySQL[("MySQL Server 127.0.0.1:3306")]
    Node2 --> MySQL
    Py1 --> Redis[("Redis Cache 127.0.0.1:6379")]
```

### 2.3 What Happens Internally When You Provision a VPS?

1. **API Request:** You click "Create" in the web dashboard (or run `terraform apply` / CLI). An orchestration API receives your specs (OS, vCPU, RAM, region, SSH key).
2. **Scheduler Selection:** The provider's scheduler finds a physical host in that region/AZ with enough free CPU, RAM, and disk.
3. **Storage Provisioning:** A virtual disk is cloned from a golden **OS image** (e.g., Ubuntu 24.04 cloud image) in seconds using copy-on-write storage.
4. **Network Allocation:** A virtual NIC is created, assigned a private IP (and optionally a public IPv4/IPv6), and attached to the provider's virtual switch with your **Security Group / Cloud Firewall** rules.
5. **Cloud-Init Injection:** On first boot, a tool called **`cloud-init`** reads metadata from the provider, resizes the filesystem to fill your virtual disk, sets the hostname, and injects your **SSH public key** into `/root/.ssh/authorized_keys` (or `/home/ubuntu/.ssh/authorized_keys`).
6. **Boot Complete:** Within 20–60 seconds, `sshd` starts listening on port `22`, and you can log in.

---

## 3. VPS Providers and Pricing

### 3.1 Major Providers Compared

| Provider | Strengths | Weaknesses | Best For | Official Pricing Page |
| :--- | :--- | :--- | :--- | :--- |
| **AWS EC2** | Massive ecosystem (S3, RDS, IAM, VPC, Auto Scaling), global regions, enterprise compliance | Complex UI/billing, expensive outbound bandwidth (egress) | Enterprise apps, deep AWS integration | [aws.amazon.com/ec2/pricing](https://aws.amazon.com/ec2/pricing/) |
| **DigitalOcean** | Very developer-friendly UI, clean docs, predictable monthly caps, Managed DBs | Pricier per vCPU/RAM than Hetzner | Beginners, startups, rapid prototyping | [digitalocean.com/pricing](https://www.digitalocean.com/pricing) |
| **Hetzner Cloud** | Exceptional price-to-performance, NVMe storage, generous bandwidth (20 TB in EU) | Strict account verification; fewer global regions (EU, US, Singapore) | Cost-conscious production apps, high performance | [hetzner.com/cloud](https://www.hetzner.com/cloud) |
| **Vultr** | Many global locations (30+ cities), bare metal & GPU options, clean UI | Support can be slower on base tiers | Apps needing specific geographic locations | [vultr.com/pricing](https://www.vultr.com/pricing/) |
| **Linode (Akamai)** | Reliable, great documentation, predictable flat billing, good support | Smaller ecosystem than AWS | Traditional Linux VPS hosting | [linode.com/pricing](https://www.linode.com/pricing/) |
| **Contabo** | Huge RAM/storage for very low price | Higher CPU overselling, slower support, setup fees | Non-critical staging, high-RAM personal labs | [contabo.com/en/vps](https://contabo.com/en/vps/) |
| **Oracle Cloud (OCI)** | Generous "Always Free" ARM (`Ampere`) tier (up to 4 OCPU / 24 GB RAM) | Confusing UI, strict free-tier capacity limits & account closures if idle | Free learning labs, ARM-based side projects | [oracle.com/cloud/pricing](https://www.oracle.com/cloud/pricing/) |

> [!NOTE]
> **Never rely on memorized or third-party blog prices.** Cloud providers regularly adjust compute, IPv4, and egress fees. Always check the official pricing calculators linked above before budgeting.

### 3.2 Understanding Instance Types, Families, and Pricing Models

* **Instance Families:** Providers group servers by workload profile:
  * **General Purpose** (e.g., AWS `t3`/`m6i`, DO `Basic`): Balanced CPU-to-RAM ratio (typically 1:2 or 1:4, e.g., 2 vCPU / 4 GB RAM). Default choice for web apps.
  * **Compute-Optimized** (e.g., AWS `c6i`, DO `CPU-Optimized`): Higher CPU-to-RAM ratio, dedicated cores. For APIs doing heavy math, video, or CI builds.
  * **Memory-Optimized** (e.g., AWS `r6i`, DO `Memory-Optimized`): Huge RAM relative to CPU. For Redis, Elasticsearch, or large databases.
* **Pricing Models:**
  * **Pay-As-You-Go / Hourly:** You pay only for the hours (or seconds) the server exists. Note: **Stopping/powering off** a VPS usually *still charges you* for compute + disk because your hardware slot is reserved—you must **destroy/terminate** it to stop billing.
  * **Monthly Cap:** Providers like DigitalOcean/Hetzner cap hourly billing at a flat monthly maximum (e.g., 672 hours).
  * **Reserved Instances / Savings Plans:** Commit to 1 or 3 years in exchange for 30%–60% discounts (common on AWS).
  * **Spot / Preemptible Instances:** Rent unused spare capacity at up to 70%–90% off, *but the provider can reclaim the server with a 30–120 second warning*. Never use for standalone databases.

### 3.3 Hidden Costs & How to Calculate Real Monthly Production Cost

Many beginners look only at the base VPS price and get surprised by their bill. Always add up **all 6 cost components**:

$$\text{Total Monthly Cost} = \text{Compute} + \text{Storage} + \text{Public IPv4} + \text{Bandwidth Egress} + \text{Backups/Snapshots} + \text{Add-ons (LB, Managed DB)}$$

1. **Compute:** Base instance fee (hourly rate × 730 hours/month, or monthly cap).
2. **Block Storage:** Root disk (sometimes included, on AWS EBS billed separately per GB-month) + any extra attached volumes.
3. **Public IPv4 Address:** Since IPv4 addresses are exhausted, AWS, Hetzner, DigitalOcean, and others now charge a small monthly fee per public IPv4 address (whereas IPv6 is usually free).
4. **Bandwidth (Egress):** Inbound traffic (uploads to your server) is almost always free. **Outbound traffic (egress)**—downloads, API responses, images served from your VPS—is free up to a quota (e.g., 1 TB–20 TB on DO/Hetzner), after which overages cost per GB. On AWS EC2, egress is billed per GB from the very first gigabyte (after a small free tier).
5. **Backups & Snapshots:** Automated weekly backups typically add ~20% of the VPS base price; manual snapshots are billed per GB-month of actual stored data.
6. **Region Selection:** Some regions (like São Paulo, Tokyo, or Mumbai) cost slightly more than US/EU regions due to local power, taxes, and bandwidth costs.

---
## 4. Linux Operating System Mastery

Almost 90%+ of public cloud servers run **Linux**. Unlike Windows, Linux is open-source, lightweight, designed for multi-user networking, and can run for years without requiring a reboot for routine software updates.

### 4.1 Linux Fundamentals & Terminology

* **Linux Kernel vs. Linux Distribution:**
  * **Linux Kernel:** The core engine of the OS (created by Linus Torvalds in 1991). It talks directly to hardware (CPU, RAM, disk, network cards) and enforces security and process scheduling. By itself, the kernel is just an engine—you can't type commands into it directly.
  * **Linux Distribution (Distro):** A complete OS built by wrapping the **Linux Kernel** with system tools (**GNU tools**), a **package manager** (`apt` or `dnf`), an **init system** (`systemd`), and default configurations.
* **Ubuntu vs. Debian vs. CentOS vs. Rocky Linux:**
  * **Debian:** The ultra-stable grandparent. Very conservative package updates; rock-solid for servers.
  * **Ubuntu Server LTS (Long-Term Support):** Built on top of Debian. Released every 2 years (e.g., `22.04`, `24.04`) with **5 years of free security updates**. Huge community, best cloud support, modern packages. **Our primary OS in this guide.**
  * **CentOS (Legacy) & Rocky Linux:** Part of the **RHEL (Red Hat Enterprise Linux)** family. Uses `.rpm` packages and `dnf`/`yum` instead of `apt`. Common in large enterprises; Rocky Linux replaced CentOS Linux after Red Hat shifted CentOS to a rolling preview ("CentOS Stream").
* **Ubuntu Server vs. Ubuntu Desktop:**
  * **Ubuntu Desktop:** Includes a **GUI (Graphical User Interface — GNOME)**, browser, office suite. Wastes 1–2 GB of RAM just to draw windows.
  * **Ubuntu Server:** **CLI-only (Command-Line Interface)**. Zero GUI overhead, smaller attack surface, boots in seconds, uses ~150–300 MB RAM idle.
* **Terminal, Shell, and Bash:**
  * **Terminal:** The window/program on your screen (e.g., Windows Terminal, macOS Terminal) that displays text and sends your keystrokes to the server.
  * **Shell:** The command-interpreter program running *on the server* that reads your text commands and tells the Linux kernel what to execute.
  * **Bash (Bourne Again SHell):** The default shell on Ubuntu (`echo $SHELL` prints `/bin/bash`).

### 4.2 The Linux Boot Process (Simplified)

1. **BIOS / UEFI:** Virtual firmware initializes virtual hardware and finds the bootable disk.
2. **Bootloader (GRUB):** Loads the Linux **Kernel** (`vmlinuz`) and initial RAM disk (`initrd`) into memory.
3. **Kernel Initialization:** Mounts the root filesystem (`/`) and starts PID 1.
4. **`systemd` (PID 1):** The master service manager starts networking, SSH (`sshd`), Nginx, MySQL, and all background daemons.

### 4.3 The Linux Filesystem Hierarchy

In Linux, **there are no `C:\` or `D:\` drive letters**. Everything starts at a single root directory called `/` (forward slash).

| Directory | Purpose | Real-World Examples |
| :--- | :--- | :--- |
| `/` | **Root directory** — the top of the entire filesystem tree | Contains all other directories |
| `/home` | Personal home directories for normal users | `/home/deploy`, `/home/ubuntu` |
| `/root` | Home directory specifically for the `root` superuser | `/root/.ssh/authorized_keys` |
| `/etc` | **"Et cetera"** — system-wide configuration files | `/etc/nginx/nginx.conf`, `/etc/ssh/sshd_config` |
| `/var` | **Variable data** — files that grow and change over time | Databases (`/var/lib/mysql`), web roots (`/var/www`) |
| `/var/log` | System and application log files | `/var/log/syslog`, `/var/log/nginx/error.log` |
| `/opt` | Optional / third-party software packages | Custom binaries, monitoring agents |
| `/usr` | User programs, shared libraries, read-only system binaries | `/usr/bin/node`, `/usr/bin/python3` |
| `/tmp` | Temporary files (often wiped on reboot) | Installer scratch files, socket files |
| `/dev` | **Device files** — hardware represented as files | `/dev/sda`, `/dev/vda`, `/dev/null` |
| `/proc` | Virtual filesystem exposing live kernel & process info in RAM | `/proc/cpuinfo`, `/proc/meminfo` |
| `/sys` | Virtual filesystem exposing kernel hardware/driver attributes | `/sys/class/net/` |

### 4.4 Essential Linux Commands with Practical Examples

#### Navigation & File Management
* `pwd` — Print working directory (where am I?): `pwd` → `/home/deploy`
* `ls` — List files: `ls -lah` (`-l` long details, `-a` show hidden `.` files, `-h` human-readable sizes)
* `cd` — Change directory: `cd /etc/nginx` | `cd ~` (go home) | `cd ..` (go up one level) | `cd -` (previous directory)
* `mkdir` — Make directory: `mkdir -p /var/www/myapp/public` (`-p` creates missing parent folders)
* `touch` — Create an empty file (or update timestamp): `touch .env`
* `cp` — Copy files/folders: `cp nginx.conf nginx.conf.bak` | `cp -r src/ backup/` (`-r` recursive for folders)
* `mv` — Move or rename: `mv oldname.txt newname.txt` | `mv app.log /tmp/`
* `rm` — Remove files/folders. **WARNING:** There is no Recycle Bin on Linux!
  * `rm file.txt` (delete file)
  * `rm -rf folder/` (**DANGER:** recursively force-deletes `folder/` without asking; never run `rm -rf /` or `rm -rf *` blindly!)

#### Viewing & Editing Files
* `cat` — Print entire small file to screen: `cat /etc/os-release`
* `less` — Page through large files safely (press `q` to quit, `/` to search): `less /var/log/syslog`
* `nano` — Beginner-friendly terminal text editor (`Ctrl+O` then `Enter` to save, `Ctrl+X` to exit): `sudo nano /etc/nginx/sites-available/myapp`
* `vim` — Powerful modal editor (`i` to type, `Esc` then `:wq` + `Enter` to save & quit, `:q!` to quit without saving).

#### Searching & Finding
* `grep` — Search text inside files:
  * `grep -rn "error" /var/log/nginx/` (`-r` recursive, `-n` line numbers)
  * `grep -i "failed password" /var/log/auth.log` (`-i` case-insensitive)
* `find` — Search for files/folders by name, size, or age:
  * `find /var/www -name "*.conf"`
  * `find /var/log -type f -size +100M` (find files larger than 100 MB)

#### Permissions, Ownership, Users, Groups, `sudo`, and `root`

Every file and folder in Linux has an **Owner (User)**, a **Group**, and **Permissions** for three audiences:
1. **Owner (`u`)**
2. **Group (`g`)**
3. **Others (`o`)**

Each audience has three possible permissions:
* `r` (**Read** = `4`)
* `w` (**Write** = `2`)
* `x` (**Execute** = `1` — required to run a script or `cd` into a directory)

When you run `ls -l`, you see `-rwxr-xr--`:
* `-` = regular file (`d` = directory, `l` = symlink)
* `rwx` = Owner (`4+2+1 = 7`)
* `r-x` = Group (`4+0+1 = 5`)
* `r--` = Others (`4+0+0 = 4`)
* Numeric form: **`754`**. Common secure defaults: `644` for config files, `755` for directories/scripts, `600` for SSH private keys and `.env` secrets.

Commands:
* `chmod` — Change permissions: `chmod 600 ~/.ssh/id_ed25519` | `chmod +x deploy.sh`
* `chown` — Change owner and group: `sudo chown -R www-data:www-data /var/www/myapp`
* **Users & `sudo`:** Instead of logging in as `root` directly, create a normal user (e.g., `deploy`) and add them to the `sudo` group (`usermod -aG sudo deploy` on Ubuntu; `wheel` group on Rocky/CentOS). Prefixing a command with `sudo` ("SuperUser DO") runs that single command with root privileges and logs it for auditing.

#### System, Processes, Packages, Network, and Archives
* `df -h` — Disk free space by filesystem (human-readable)
* `du -sh /var/log` — Disk usage summary of a specific directory
* `free -h` — RAM and Swap usage
* `top` / `htop` — Live interactive process & CPU/RAM monitor (`q` to quit)
* `ps aux` — Snapshot of all running processes
* `kill <PID>` / `kill -9 <PID>` — Gracefully stop (`SIGTERM`) or force-kill (`SIGKILL`) a process
* `systemctl` — Control `systemd` services: `sudo systemctl status nginx`, `sudo systemctl restart nginx`, `sudo systemctl enable nginx`
* `journalctl` — View `systemd` service logs: `sudo journalctl -u nginx -n 50 --no-pager`
* `apt` (Ubuntu/Debian package manager — RHEL/Rocky uses `dnf`):
  * `sudo apt update` (refresh package index)
  * `sudo apt upgrade -y` (install updates)
  * `sudo apt install -y nginx`
* `curl -I https://example.com` — Fetch HTTP headers / test APIs from CLI
* `wget <URL>` — Download a file from a URL
* `tar` — Create/extract `.tar.gz` archives: `tar -czvf backup.tar.gz /var/www` (create), `tar -xzvf backup.tar.gz` (extract)
* `zip` / `unzip` — Work with `.zip` files: `zip -r site.zip /var/www/site`, `unzip site.zip`
* `rsync` — Fast incremental file sync (local or over SSH): `rsync -avz --progress ./dist/ deploy@<YOUR_VPS_IP>:/var/www/myapp/`

---

## 5. SSH and Remote Server Management

### 5.1 What is SSH and How Does It Work?

* **What is it?** **SSH (Secure Shell)** is an encrypted network protocol (default TCP port `22`) that lets you securely control a remote Linux server's terminal over an untrusted internet connection.
* **Why does it exist?** Older remote protocols like Telnet sent your username, password, and every keystroke in plain text—anyone on the same Wi-Fi or ISP could sniff your password. SSH encrypts all traffic end-to-end.
* **Client vs. Server:**
  * **SSH Server (`sshd` — OpenSSH Daemon):** Runs 24/7 on your VPS listening on port `22`.
  * **SSH Client (`ssh`):** Runs on your Windows/Mac/Linux laptop and initiates the connection.

### 5.2 Password Auth vs. SSH Key Authentication

* **Password Authentication:** You type a password. Vulnerable to automated bots trying thousands of passwords per minute (**brute-force attacks**).
* **SSH Key Authentication (Asymmetric Cryptography):** You generate a mathematically linked pair of keys on your laptop:
  * **Private Key (`id_ed25519`):** Stays **secret on your laptop**. Never share or upload it to the server.
  * **Public Key (`id_ed25519.pub`):** Safe to share. You paste this single line into `~/.ssh/authorized_keys` on the VPS.
  * **How it works internally:** When you connect, the VPS sends a random encrypted challenge using your public key. Only your private key can decrypt and prove your identity—no password ever crosses the network.

### 5.3 Step-by-Step: Connecting from Windows to an Ubuntu VPS

#### Method 1: Windows PowerShell / Windows Terminal (Recommended)
Modern Windows 10/11 includes OpenSSH built in!

1. **Generate an Ed25519 SSH key pair on Windows PowerShell:**
   ```powershell
   ssh-keygen -t ed25519 -C "your_email@example.com"
   ```
   Press `Enter` to accept the default path (`C:\Users\<YourName>\.ssh\id_ed25519`). Optionally enter a passphrase for extra security.

2. **View your public key:**
   ```powershell
   Get-Content ~\.ssh\id_ed25519.pub
   ```
   Copy the output (starts with `ssh-ed25519 AAAA...`). If you pasted this into your cloud provider's dashboard when creating the VPS, you can log in immediately!

3. **Connect to your Ubuntu VPS:**
   ```powershell
   ssh root@<YOUR_VPS_IP>
   ```
   Type `yes` when asked about the host fingerprint on first connection.

4. **If you already have a VPS with password login and want to upload your key from Windows:**
   ```powershell
   type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh root@<YOUR_VPS_IP> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
   ```

#### Method 2: PuTTY (Legacy Windows Tool)
If you use PuTTY, generate keys with **PuTTYgen**, save the `.ppk` private key, and paste the OpenSSH public key into `~/.ssh/authorized_keys` on the server. In PuTTY: enter `<YOUR_VPS_IP>`, Port `22`, and load your `.ppk` under **Connection → SSH → Auth → Credentials**.

#### Method 3: VS Code Remote - SSH
1. Install Microsoft's **Remote - SSH** extension in VS Code.
2. Create/edit `C:\Users\<YourName>\.ssh\config`:
   ```sshconfig
   Host prod-vps
       HostName <YOUR_VPS_IP>
       User deploy
       Port 22
       IdentityFile ~/.ssh/id_ed25519
   ```
3. Press `F1` in VS Code → **Remote-SSH: Connect to Host...** → select `prod-vps`. You can now edit server files directly in VS Code and open an integrated terminal.

### 5.4 File Transfers & SSH Tunneling (Port Forwarding)

* **SCP (Secure Copy):** Quick one-off file copy over SSH:
  ```powershell
  scp .\local-file.zip deploy@<YOUR_VPS_IP>:/home/deploy/
  scp deploy@<YOUR_VPS_IP>:/var/log/nginx/error.log .\error.log
  ```
* **SFTP (SSH File Transfer Protocol):** Interactive file browser over SSH (works in terminal with `sftp deploy@<YOUR_VPS_IP>` or GUI apps like FileZilla/WinSCP).
* **SSH Tunneling (Local Port Forwarding):** Securely access a private database or internal dashboard running on the VPS (`127.0.0.1:3306`) from your laptop without exposing port `3306` to the internet!
  ```powershell
  ssh -L 3307:127.0.0.1:3306 deploy@<YOUR_VPS_IP>
  ```
  Now point MySQL Workbench / DBeaver on your Windows laptop to `127.0.0.1:3307`—all traffic travels encrypted inside your SSH tunnel.

### 5.5 How to Recover Access If SSH Stops Working

If you accidentally lock yourself out (bad firewall rule, broken `/etc/ssh/sshd_config`, or lost SSH key):
1. **Use your Provider's Web Console (VNC / Serial Console):** Every major provider (DigitalOcean "Droplet Console", Hetzner "Console", AWS "EC2 Serial Console" / "Instance Connect", Vultr "View Console") gives you a virtual keyboard and monitor attached directly to the VM, bypassing SSH and the network firewall completely.
2. Log in via the console with your root/sudo user password.
3. Fix the issue:
   * Check SSH config syntax: `sudo sshd -t`
   * Restart SSH: `sudo systemctl restart ssh` (on Ubuntu 22.04/24.04, the service may be `ssh` or `ssh.socket`)
   * Temporarily allow SSH in firewall: `sudo ufw allow 22/tcp`
4. Verify SSH works from a new terminal *before* closing the web console.

---
## 6. Networking Mastery

Networking is where most developers struggle when moving into server administration. Understanding how packets travel from a user's browser to your Node.js/Python app will make debugging 10x faster.

### 6.1 Core Networking Building Blocks

* **What is a Network?** Two or more computers connected together so they can exchange data packets.
* **IP Address (Internet Protocol Address):** The logical mailing address of a device on a network (e.g., `203.0.113.45`).
  * **Public vs. Private IP:** Public IPs are globally routable on the internet. Private IPs (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) only work inside a local network or VPC.
  * **Static vs. Dynamic IP:** A **static IP** stays fixed forever (essential for servers and DNS records). A **dynamic IP** is leased temporarily by **DHCP (Dynamic Host Configuration Protocol)**—like your home router giving your phone a temporary IP when you join Wi-Fi.
* **MAC Address (Media Access Control):** A permanent hardware serial number burned into a physical (or virtual) network card (`00:1A:2B:3C:4D:5E`). Used only for local delivery on the *same* switch/subnet; routers strip and replace MAC headers at every hop.
* **Subnet Mask & CIDR Notation:**
  * A **subnet** is a logical slice of an IP network.
  * **CIDR (Classless Inter-Domain Routing)** writes an IP range as `<IP>/<prefix_length>`, e.g., `10.0.1.0/24`.
  * The `/24` means the first 24 bits (3 octets: `10.0.1`) are the **network ID**, and the remaining 8 bits (`32 - 24 = 8`) are for hosts: $2^8 - 2 = 254$ usable IP addresses (`10.0.1.1` to `10.0.1.254`).
  * `/32` means **one exact single IP address** (e.g., `203.0.113.10/32` in a firewall rule).
  * `0.0.0.0/0` means **every IPv4 address on the entire internet**.
* **Default Gateway & Routing:**
  * When your VPS wants to send a packet to an IP outside its local subnet (like `8.8.8.8`), it hands the packet to the **Default Gateway** (the local router).
  * **Routing Table:** A lookup table inside Linux (`ip route`) that decides which network interface and gateway to send packets through.
* **NAT (Network Address Translation):** Allows many devices with *private* IPs (like servers in a private subnet or devices on your home Wi-Fi) to share one *public* IP to access the internet by rewriting source IP/port numbers on the router.

### 6.2 Protocols, Ports, and Sockets

* **TCP (Transmission Control Protocol):** Reliable, ordered, connection-oriented protocol using a **3-way handshake** (`SYN` → `SYN-ACK` → `ACK`). Guarantees every byte arrives in order. Used for HTTP/HTTPS, SSH, MySQL, PostgreSQL.
* **UDP (User Datagram Protocol):** Fast, connectionless "fire-and-forget" protocol—no handshake, no delivery guarantee. Used for **DNS**, video streaming, gaming, and **WireGuard VPN**.
* **ICMP (Internet Control Message Protocol):** Diagnostic/control protocol used by `ping` and `traceroute` to test reachability and latency.
* **HTTP vs. HTTPS vs. TLS/SSL:**
  * **HTTP:** Plain-text web protocol (port `80`). Anyone on the network can read passwords and cookies.
  * **TLS (Transport Layer Security)** (historically called **SSL**): Cryptographic layer that encrypts HTTP traffic and proves the server's identity via a digital certificate.
  * **HTTPS:** HTTP running inside an encrypted TLS tunnel (port `443`).
* **Ports & Sockets:**
  * If an **IP address** is the street address of an office building, a **Port** (`0` to `65535`) is the specific suite/door number inside that building so multiple apps can share one IP.
  * A **Socket** is the exact combination of `IP:Port` + Protocol (e.g., `127.0.0.1:3000` over TCP).

#### Common Ports You Must Memorize

| Port | Protocol | Service | Should It Be Publicly Open? |
| :--- | :--- | :--- | :--- |
| **22** | TCP | **SSH** (Remote terminal) | Yes (or restricted to your IP / VPN) |
| **53** | UDP/TCP | **DNS** (Domain Name System) | Only if running a DNS server |
| **80** | TCP | **HTTP** (Unencrypted web) | Yes (only to redirect to 443 & for Let's Encrypt) |
| **443** | TCP | **HTTPS** (Encrypted web) | Yes (main public web/API port) |
| **3306** | TCP | **MySQL / MariaDB** | **NO!** Keep on `127.0.0.1` or private VPC |
| **5432** | TCP | **PostgreSQL** | **NO!** Keep on `127.0.0.1` or private VPC |
| **3000 / 3001** | TCP | **Node.js / React Dev / Express API** | **NO!** Put behind Nginx on `443` |
| **8080** | TCP | **Alternative HTTP / Tomcat / Proxy** | Only if intentionally used; usually behind Nginx |

### 6.3 Reverse Proxy, Load Balancer, and Firewall

* **Firewall (Inbound & Outbound Traffic):** A security gatekeeper that inspects packets and allows or drops them based on rules (IP, port, protocol). **Inbound (Ingress)** = traffic coming *into* your VPS. **Outbound (Egress)** = traffic leaving your VPS.
* **Reverse Proxy (e.g., Nginx):** A front-door server that sits in front of your backend apps. Clients talk to Nginx on port `443`; Nginx handles SSL decryption, rate limiting, and static files, then forwards API requests to internal apps on `127.0.0.1:3000` or `127.0.0.1:3001`.
* **Load Balancer:** Distributes incoming traffic across *multiple* backend servers (e.g., 3 VPS instances) so no single server gets overwhelmed and if one crashes, the others keep serving traffic.

### 6.4 What Happens When a User Opens `https://example.com`?

```mermaid
flowchart TD
    B["1. User Browser types https://example.com"] --> DNS["2. DNS Lookup resolves example.com -> 203.0.113.45"]
    DNS --> TCP["3. TCP 3-Way Handshake + TLS Handshake to 203.0.113.45:443"]
    TCP --> FW["4. Cloud Firewall + UFW allow TCP 443"]
    FW --> NGX["5. Nginx (:443) decrypts HTTPS & checks server_name example.com"]
    NGX -->|"/ (Static Frontend)"| STATIC["6a. Serves /var/www/example/index.html"]
    NGX -->|"/api/* (Dynamic API)"| APP["6b. proxy_pass http://127.0.0.1:3000"]
    APP --> DB["7. Node.js queries MySQL on 127.0.0.1:3306"]
    DB --> APP --> NGX --> B
```

1. **DNS Resolution:** Browser checks cache → OS cache → Router → ISP/Cloudflare DNS (`1.1.1.1`) → Root/TLD/Authoritative nameservers to get `203.0.113.45`.
2. **TCP & TLS Handshake:** Browser connects to `203.0.113.45:443`, verifies the SSL certificate for `example.com`, and negotiates an encrypted session key.
3. **Firewall Check:** Cloud Security Group + Linux `ufw` verify port `443` is allowed inbound.
4. **Nginx Routing:** Nginx decrypts the HTTPS request, reads the `Host: example.com` header, and either serves static React files or forwards `/api/` to `http://127.0.0.1:3000`.
5. **App & Database:** Node.js processes the request, queries MySQL on `127.0.0.1:3306`, builds JSON, and sends it back through Nginx encrypted over HTTPS.

### 6.5 Essential Networking Commands

```bash
ip addr show          # Show network interfaces (eth0, lo) and IP addresses
ip route show         # Show routing table and default gateway
ss -tulpn             # Show all listening TCP/UDP ports and which process owns them
ping -c 4 8.8.8.8     # Test internet connectivity and latency
dig example.com +short # Query DNS A record
curl -Iv https://example.com # Inspect full HTTP/TLS connection & headers
```

---

## 7. Storage and Disk Management

Running out of disk space is one of the top reasons production servers suddenly break.

### 7.1 Disks, Partitions, Filesystems, and Inodes

* **Disk vs. Partition:** A **disk** (`/dev/vda` or `/dev/nvme0n1`) is the raw storage device. A **partition** (`/dev/vda1`, `/dev/vda2`) is a logical slice of that disk.
* **Filesystem (`ext4` vs. `XFS`):** Formatting a partition creates a **filesystem**—the index structure that tracks where files live.
  * **`ext4`:** Ubuntu's default. Rock-solid, supports shrinking and growing, battle-tested.
  * **`XFS`:** Default on RHEL/Rocky Linux. Great for huge files, can grow online, **cannot be shrunk**.
* **Inodes:** Every file and folder consumes 1 **inode** (metadata entry storing permissions, owner, timestamps, and disk block pointers).
  * **Gotcha:** If an app creates millions of tiny 1 KB cache/session files, you can hit **100% inode usage (`df -i`)** and get `"No space left on device"` even when `df -h` shows 40% free gigabytes!
* **Mount Points:** In Linux, you attach a partition to a folder (e.g., mounting `/dev/vdb1` at `/mnt/data` or `/var/lib/mysql`).

### 7.2 Storage Types in the Cloud

| Storage Type | What It Is | Durability / Speed | Best For |
| :--- | :--- | :--- | :--- |
| **Root Volume** | Main boot disk holding `/` and OS | High | OS, binaries, small apps |
| **Block Storage (e.g., AWS EBS, DO Volumes)** | Network-attached virtual hard drive you can detach and attach to another VPS | High durability, snapshots | Growing databases, user uploads |
| **Object Storage (e.g., AWS S3, DO Spaces, Cloudflare R2)** | HTTP API storage for files/blobs (no filesystem, no OS mounting needed) | 99.999999999% durability, cheap per GB | Images, videos, PDFs, backups |
| **Snapshots** | Point-in-time copy of an entire block volume | Stored in object storage | Pre-upgrade safety nets, cloning servers |

* **LVM (Logical Volume Manager):** A flexible layer between physical disks and filesystems that lets you pool multiple disks into one logical volume and resize partitions easily.
* **RAID (Redundant Array of Independent Disks):** Combines multiple physical disks for redundancy (RAID 1 mirroring) or speed+redundancy (RAID 10). Cloud block volumes already handle RAID underneath for you.

### 7.3 Essential Storage Commands

```bash
lsblk                 # Tree view of disks, partitions, sizes, and mount points
lsblk -f              # Show filesystem types (ext4, xfs) and UUIDs
sudo fdisk -l         # Detailed partition table info
df -h                 # Free/used space on all mounted filesystems
df -i                 # Check inode usage (detect millions-of-tiny-files issue)
du -sh /var/log       # Total size of /var/log
du -h --max-depth=1 /var | sort -hr # Find which subfolder in /var is eating space
free -h               # Check RAM and Swap usage
mount | head -n 20    # Show active mounts
findmnt               # Clean tree view of all mount points
```

### 7.4 Emergency Scenario: What Happens When a VPS Disk Hits 97%–100% Full?

**What breaks:** MySQL/PostgreSQL refuses writes and may corrupt transactions; Nginx cannot write logs; Docker fails to start containers; `apt` fails; even `ssh` or `sudo` can fail if `/tmp` or `/var/log` cannot be written.

#### Step-by-Step Recovery & Cleanup

1. **Find where the space went:**
   ```bash
   df -h
   sudo du -h --max-depth=1 / | sort -hr
   ```
   Drill down into the biggest directory (usually `/var/log`, `/var/lib/docker`, or `/home`):
   ```bash
   sudo find / -type f -size +100M -exec ls -lh {} + 2>/dev/null
   ```

2. **Safely clean common space hogs:**
   * **Systemd journal logs** (limit to 200 MB):
     ```bash
     sudo journalctl --vacuum-size=200M
     ```
   * **Unused Docker images/containers/build cache** (**WARNING:** `-a` removes all unused images, not just dangling ones):
     ```bash
     docker system df
     docker system prune -f
     ```
   * **Old `apt` package cache:**
     ```bash
     sudo apt clean && sudo apt autoremove -y
     ```
   * **Truncate a runaway log file without breaking the running process** (never `rm` an open log file—the process keeps holding the disk space until restarted! Instead, empty it in place):
     ```bash
     sudo truncate -s 0 /var/log/nginx/access.log
     ```

3. **Expand Storage (If Cleanup Isn't Enough):**
   * Increase the disk/volume size in your cloud provider dashboard (e.g., 40 GB → 80 GB).
   * Grow the partition and filesystem on Ubuntu (assuming `/dev/vda1` is your root partition):
     ```bash
     lsblk
     sudo growpart /dev/vda 1
     sudo resize2fs /dev/vda1      # For ext4 (use 'sudo xfs_growfs /' for XFS)
     df -h                         # Verify new size!
     ```

---
## 8. VPS Security and Hardening

The moment a new VPS gets a public IPv4 address, automated bots begin scanning it for weak SSH passwords, open databases, and unpatched software within **minutes**. Security is not optional—it is your first task after booting a server.

### 8.1 Principle of Least Privilege & Non-Root User

Never run day-to-day tasks or applications as `root`. Create a dedicated admin user (e.g., `deploy`) with `sudo` privileges:

```bash
# Run as root on first login
adduser deploy
usermod -aG sudo deploy

# Copy root's authorized SSH keys to the new user
mkdir -p /home/deploy/.ssh
cp /root/.ssh/authorized_keys /home/deploy/.ssh/
chown -R deploy:deploy /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys
```

**Verify BEFORE changing SSH settings:** Open a **second** terminal on your laptop and confirm `ssh deploy@<YOUR_VPS_IP>` logs in without a password and `sudo whoami` returns `root`.

### 8.2 SSH Hardening (Safely!)

> [!CAUTION]
> **CRITICAL SAFETY RULE:** Never disable SSH password authentication (`PasswordAuthentication no`) or root login (`PermitRootLogin no`) until you have:
> 1. **Verified** in a separate terminal that SSH key login works for your `deploy` user, AND
> 2. **Confirmed** you have working **web/serial recovery console access** in your cloud provider's dashboard in case anything goes wrong.

Edit `/etc/ssh/sshd_config` (or create a drop-in file `/etc/ssh/sshd_config.d/99-hardening.conf` on Ubuntu 22.04/24.04):

```ini
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
X11Forwarding no
```

Test syntax and reload **without disconnecting your current session**:
```bash
sudo sshd -t
sudo systemctl reload ssh
```
**Verification:** Open a *new* terminal and test `ssh deploy@<YOUR_VPS_IP>` (should succeed) and `ssh root@<YOUR_VPS_IP>` (should be rejected).

### 8.3 Firewalls: UFW, `iptables`, and `nftables`

* **`iptables` & `nftables`:** The low-level Linux kernel packet-filtering engines (`nftables` is the modern replacement for `iptables` in newer kernels). Powerful, but syntax is complex and error-prone.
* **UFW (Uncomplicated Firewall):** Ubuntu's clean, human-friendly frontend for `iptables`/`nftables`. (On Rocky/RHEL, use `firewalld` instead of UFW.)

**Safe UFW Setup:**
```bash
sudo ufw default deny incoming     # Block all inbound traffic by default
sudo ufw default allow outgoing    # Allow server to reach internet (apt, npm, APIs)
sudo ufw allow OpenSSH             # CRITICAL: Allow port 22 BEFORE enabling UFW!
sudo ufw allow 80/tcp              # HTTP
sudo ufw allow 443/tcp             # HTTPS
sudo ufw enable                    # Activate firewall
sudo ufw status verbose            # Verify active rules
```
* **Consequence of forgetting `ufw allow OpenSSH`:** You immediately lock yourself out of SSH and must use the cloud provider's web console to recover.

### 8.4 Brute-Force Protection with Fail2ban

* **What is Fail2ban?** A background security daemon that watches log files (like `/var/log/auth.log` for SSH) and automatically bans any IP address that fails authentication too many times (e.g., 5 failures in 10 minutes) using firewall rules.

```bash
sudo apt update && sudo apt install -y fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```
Edit `/etc/fail2ban/jail.local` under `[sshd]`:
```ini
[sshd]
enabled = true
port = ssh
maxretry = 5
bantime = 1h
findtime = 10m
```
Enable and verify:
```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

### 8.5 Automatic Security Updates

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```
This automatically installs critical OS security patches daily so known vulnerabilities don't sit unpatched.

### 8.6 Application, Secrets, and DDoS Basics

* **Secrets Management:** Never commit `.env` files, database passwords, or JWT secrets to Git! Store `.env` on the server with strict permissions (`chmod 600 .env`) owned by the app user.
* **Database Security:** Bind MySQL/PostgreSQL to `127.0.0.1` (`localhost`) only. Never expose ports `3306` or `5432` to `0.0.0.0/0`.
* **DDoS (Distributed Denial of Service) Basics:** Put **Cloudflare** (or a cloud WAF/CDN) in front of your domain to absorb volumetric traffic spikes and hide your VPS's real IP address, plus configure Nginx `limit_req_zone` rate limiting for API endpoints.
* **Security Monitoring & Audit Logs:** Regularly check `/var/log/auth.log` for suspicious logins, `ss -tulpn` for unexpected open ports, and `last` for recent login history.

---

## 9. Web Hosting and Application Deployment

### 9.1 The Production Stack Explained

* **Nginx vs. Apache:** Both are web servers. **Nginx** uses an asynchronous event-driven architecture—it handles tens of thousands of concurrent connections with minimal RAM and is the industry standard for **reverse proxying** Node.js/Python apps and serving React static files. **Apache** is process/thread-based (often used with `.htaccess` and PHP/WordPress).
* **Node.js + Express.js + PM2:** Express runs your backend API on an internal port (e.g., `127.0.0.1:3000`). **PM2** keeps Node.js alive 24/7, restarts it if it crashes, and starts it on server reboot.
* **React / Next.js:**
  * **React (SPA — Vite/CRA):** Compiles into static HTML/CSS/JS files (`dist/`). Nginx serves them directly—no Node.js server needed in production!
  * **Next.js (SSR):** Runs as a Node.js server (managed by PM2) behind Nginx.
* **Python FastAPI:** Runs via `uvicorn`/`gunicorn` behind Nginx.
* **MySQL / PostgreSQL + Prisma:** Relational databases storing structured data; **Prisma** is a Node.js/TypeScript ORM that connects to them and manages schema migrations.
* **Redis:** Ultra-fast in-memory key-value store used for caching, rate-limiting, and job queues.

### 9.2 Complete Real-World Deployment: React + Express + MySQL + Nginx + SSL

**Target Architecture:**
`Browser` → `https://example.com` (React) & `https://example.com/api` (Express on `:3000`) → `UFW (:80, :443)` → `Nginx` → `Node.js/PM2 (:3000)` → `MySQL (127.0.0.1:3306)`

#### Step 1: Install Node.js (LTS), Nginx, MySQL, and PM2
```bash
# Install Nginx and MySQL
sudo apt update
sudo apt install -y nginx mysql-server

# Install Node.js 20 LTS via NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Install PM2 globally
sudo npm install -g pm2

# Verify versions
node -v && npm -v && nginx -v && pm2 -v
```

#### Step 2: Set Up MySQL Database & App User
```bash
sudo mysql_secure_installation
sudo mysql
```
Inside the MySQL prompt:
```sql
CREATE DATABASE myapp_db;
CREATE USER 'myapp_user'@'localhost' IDENTIFIED BY 'StrongUniquePasswordHere!';
GRANT ALL PRIVILEGES ON myapp_db.* TO 'myapp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### Step 3: Deploy the Node.js Express Backend
```bash
sudo mkdir -p /var/www/myapp-api
sudo chown -R deploy:deploy /var/www/myapp-api
cd /var/www/myapp-api
# Clone your repo (or upload via rsync/scp)
git clone https://github.com/<your-org>/<your-api-repo>.git .
npm ci --omit=dev
```
Create `/var/www/myapp-api/.env` (`chmod 600 .env`):
```env
PORT=3000
NODE_ENV=production
DATABASE_URL="mysql://myapp_user:StrongUniquePasswordHere!@localhost:3306/myapp_db"
```
Start with PM2 and enable boot persistence:
```bash
pm2 start src/server.js --name "myapp-api"
pm2 save
pm2 startup   # Copy and run the exact 'sudo env PATH=...' command it prints!
pm2 status    # Verify status is 'online'
```

#### Step 4: Deploy the React Frontend Build
Build locally (or on server if it has >= 2 GB RAM) and place static files in `/var/www/myapp-web`:
```bash
sudo mkdir -p /var/www/myapp-web
sudo chown -R deploy:deploy /var/www/myapp-web
# Upload your Vite/React dist/ contents here
```

#### Step 5: Configure Nginx Reverse Proxy
Create `/etc/nginx/sites-available/example.com`:
```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    # Serve React Static Frontend
    root /var/www/myapp-web;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Proxy API requests to Node.js Express on port 3000
    location /api/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```
Enable the site, test syntax, and reload Nginx:
```bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```
**Verify:** `curl -I http://localhost` returns `200 OK` and `curl http://localhost/api/health` hits Express.

---

## 10. Domains, DNS, and SSL

### 10.1 How Domains & DNS Work

* **Domain Registration:** Renting a human-friendly name (`example.com`) from a registrar (Namecheap, Cloudflare, Porkbun).
* **Nameservers (`NS`) & DNS Hosting:** Nameservers are the authoritative servers (e.g., Cloudflare DNS, Route 53) that store your domain's address book (**DNS Zone**).
* **TTL (Time To Live):** How many seconds (e.g., `300` = 5 minutes) DNS resolvers worldwide cache a record before checking for updates. Lower TTL before migrations!
* **DNS Propagation:** The time (minutes to 48 hours) it takes for cached DNS records worldwide to expire and pick up new values.

#### Essential DNS Record Types

| Record | Purpose | Real-World Example |
| :--- | :--- | :--- |
| **`A`** | Maps a domain/subdomain to an **IPv4** address | `api.example.com` → `203.0.113.45` |
| **`AAAA`** | Maps a domain/subdomain to an **IPv6** address | `api.example.com` → `2001:db8::1` |
| **`CNAME`** | Alias pointing one domain name to another domain name | `www.example.com` → `example.com` |
| **`MX`** | Specifies mail servers for receiving email | `@` → `10 mail.protonmail.ch` |
| **`TXT`** | Arbitrary text used for domain ownership verification & email security (`SPF`, `DKIM`, `DMARC`) | `@` → `"v=spf1 include:_spf.google.com ~all"` |
| **`NS`** | Delegates DNS authority to specific nameservers | `@` → `ns1.cloudflare.com` |
| **`PTR`** | **Reverse DNS** — maps an IP address back to a hostname (critical for email deliverability) | `45.113.0.203.in-addr.arpa` → `mail.example.com` |

### 10.2 Free HTTPS with Let's Encrypt & Certbot

* **Let's Encrypt:** A free, automated, nonprofit **CA (Certificate Authority)** trusted by all browsers.
* **Certbot:** The official CLI tool that proves to Let's Encrypt you own `example.com` (via HTTP challenge on port `80`), downloads your TLS certificate, and automatically updates your Nginx config to enable HTTPS on port `443`!

**Example (`api.example.com` → VPS IP → Nginx → Node.js):**
1. Add an `A` record in your DNS provider: `api` → `<YOUR_VPS_IP>`.
2. Verify DNS resolves: `dig api.example.com +short` (must print `<YOUR_VPS_IP>`).
3. Install Certbot and issue certificate:
   ```bash
   sudo apt install -y certbot python3-certbot-nginx
   sudo certbot --nginx -d example.com -d www.example.com -d api.example.com
   ```
4. **Verify Auto-Renewal:** Let's Encrypt certificates expire every 90 days; Certbot installs a systemd timer to renew automatically around day 60. Test it with:
   ```bash
   sudo certbot renew --dry-run
   ```
   Official docs: [letsencrypt.org/docs](https://letsencrypt.org/docs/) and [certbot.eff.org](https://certbot.eff.org/).

---
## 11. Process and Service Management

If you run `node server.js` directly in your SSH terminal and close your laptop, the process dies immediately. Production servers require background process supervisors.

### 11.1 Processes, Threads, PIDs, and Daemons

* **Process:** An active, running instance of a program in memory, isolated with its own memory space.
* **Thread:** A lightweight unit of execution *inside* a process (sharing the process's memory).
* **PID & PPID:** Every process gets a unique **PID (Process ID)** and has a **PPID (Parent Process ID)** that spawned it. `systemd` is always `PID 1`.
* **Daemon:** A background service that runs continuously without a terminal attached (by convention ending in `d`, like `sshd`, `mysqld`, `dockerd`).

### 11.2 `systemd` and `systemctl`

`systemd` is Ubuntu's built-in service manager. Use it for system services (Nginx, MySQL, Python FastAPI/uvicorn, Go binaries).

Example custom systemd unit `/etc/systemd/system/fastapi-app.service`:
```ini
[Unit]
Description=FastAPI Production Backend
After=network.target

[Service]
User=deploy
Group=deploy
WorkingDirectory=/var/www/fastapi-app
EnvironmentFile=/var/www/fastapi-app/.env
ExecStart=/var/www/fastapi-app/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```
Commands:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now fastapi-app
sudo systemctl status fastapi-app
sudo journalctl -u fastapi-app -f   # Follow live logs
```

### 11.3 PM2, Log Rotation, Cron Jobs, and Systemd Timers

* **PM2 (for Node.js):** Manages cluster mode, zero-downtime reloads (`pm2 reload app`), and logs (`pm2 logs`, `pm2 monit`).
* **Log Rotation (`logrotate`):** Without log rotation, `/var/log/*.log` or PM2 logs will eventually fill 100% of your disk. Ubuntu includes `/etc/logrotate.conf` and `/etc/logrotate.d/`. For PM2, install `pm2 install pm2-logrotate`.
* **Cron Jobs (`crontab -e`):** Schedule recurring tasks (backups, cleanup scripts). Format: `minute hour day-of-month month day-of-week command`.
  ```cron
  # Run database backup every day at 02:30 AM
  30 2 * * * /home/deploy/scripts/backup_db.sh >> /var/log/db_backup.log 2>&1
  ```
* **Systemd Timers:** Modern alternative to cron (used by `certbot` and `apt`) that logs cleanly to `journalctl` and handles missed runs if the server was rebooted.

### 11.4 How to Diagnose a Backend Process That Crashes Repeatedly

1. **Check status & exit code:** `pm2 status` (look at `↺` restart count) or `sudo systemctl status myapp`.
2. **Read the crash logs:**
   * PM2: `pm2 logs myapp --err --lines 100`
   * Systemd: `sudo journalctl -u myapp -n 100 --no-pager`
3. **Check if the Linux OOM Killer killed it:** `sudo dmesg -T | grep -i -E "oom|killed process"`
4. **Run manually in foreground** to see immediate startup errors (missing `.env`, syntax error, `EADDRINUSE` port conflict):
   `cd /var/www/myapp && node src/server.js`

---

## 12. Docker and Containers

### 12.1 Docker Fundamentals

* **What is Docker?** A platform that packages your application, its runtime (Node.js/Python), and all system libraries into a single portable **Container**.
* **Container vs. Virtual Machine:** A **VM (VPS)** virtualizes hardware and runs a full separate OS kernel (~hundreds of MB RAM overhead, boots in ~30s). A **Container** shares the host VPS's Linux kernel and isolates only the process/filesystem (~few MB overhead, starts in < 1 second).
* **Docker Image vs. Container:** An **Image** is a read-only blueprint/template (built from a `Dockerfile`). A **Container** is a live running instance of that image.
* **Volumes vs. Bind Mounts:** Containers are **ephemeral**—data inside a container is wiped when it is deleted!
  * **Named Volume (`mysql_data:/var/lib/mysql`):** Managed by Docker; best for databases.
  * **Bind Mount (`./app:/usr/src/app`):** Maps an exact host folder into the container; best for config files or local dev.
* **Container Networking:** Docker creates an isolated virtual bridge network so containers can talk to each other by **service name** (e.g., `mysql` instead of an IP).

### 12.2 Real-World Node.js + MySQL Docker Compose Deployment

Install Docker Engine on Ubuntu (official docs: [docs.docker.com/engine/install/ubuntu](https://docs.docker.com/engine/install/ubuntu/)).

`Dockerfile` (for Node.js API):
```dockerfile
FROM node:20-alpine
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

`docker-compose.yml`:
```yaml
services:
  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend_net

  api:
    build: .
    restart: unless-stopped
    depends_on:
      - db
    ports:
      - "127.0.0.1:3000:3000"   # Bind ONLY to localhost so Nginx proxies to it!
    environment:
      PORT: 3000
      DATABASE_URL: mysql://${MYSQL_USER}:${MYSQL_PASSWORD}@db:3306/${MYSQL_DATABASE}
    networks:
      - backend_net

volumes:
  mysql_data:

networks:
  backend_net:
```

**Essential Docker Commands:**
```bash
docker compose up -d --build   # Build and start in background
docker compose ps              # Check running containers
docker compose logs -f api     # Stream API logs
docker compose down            # Stop containers (keeps mysql_data volume safe!)
```

> [!WARNING]
> **Container Security Rule:** Notice `127.0.0.1:3000:3000` above! By default, Docker's `"3000:3000"` binds to `0.0.0.0:3000` and **bypasses UFW firewall rules** because Docker manipulates `iptables` directly. Always prefix internal ports with `127.0.0.1:` when sitting behind Nginx!

---

## 13. Database Administration

### 13.1 MySQL & PostgreSQL Essentials

* **Installing on Ubuntu:**
  * MySQL: `sudo apt install -y mysql-server` (port `3306`)
  * PostgreSQL: `sudo apt install -y postgresql postgresql-contrib` (port `5432`)
* **Why Production Databases Must NOT Be Exposed to the Public Internet:**
  1. Bots constantly scan `3306` and `5432` for brute-force logins and zero-day vulnerabilities.
  2. Unencrypted database connections leak sensitive user data.
  3. **Rule:** Always bind databases to `127.0.0.1` (same VPS) or a **private VPC IP** (dedicated DB server). Use **SSH Tunneling** (`ssh -L`) or **Tailscale** when you need to connect from DBeaver/TablePlus on your laptop.

### 13.2 Users, Backups, Restoration, and Performance

* **PostgreSQL User & DB Setup:**
  ```bash
  sudo -u postgres psql -c "CREATE USER myapp WITH PASSWORD 'StrongPassword!';"
  sudo -u postgres psql -c "CREATE DATABASE myapp_db OWNER myapp;"
  ```
* **Logical Backups & Restores:**
  * **MySQL Dump:**
    ```bash
    mysqldump -u myapp_user -p --single-transaction myapp_db | gzip > myapp_$(date +%F).sql.gz
    # Restore:
    gunzip < myapp_2026-12-11.sql.gz | mysql -u myapp_user -p myapp_db
    ```
  * **PostgreSQL Dump:**
    ```bash
    pg_dump -U myapp -h localhost myapp_db | gzip > myapp_$(date +%F).sql.gz
    # Restore:
    gunzip < myapp_2026-12-11.sql.gz | psql -U myapp -h localhost myapp_db
    ```
* **Connection Pooling:** Opening a new DB connection on every HTTP request exhausts `max_connections` (MySQL default `151`, Postgres default `100`) and spikes CPU. Always configure a **connection pool** in your app (e.g., Prisma, `mysql2/promise` pool, `pg.Pool`) or use `PgBouncer` for Postgres.
* **Disk & Logs:** Enable slow query logging to catch missing indexes, and clean up old binary logs (`PURGE BINARY LOGS`) in MySQL if they consume too much disk.
* **Migrations:** Always take a quick `mysqldump` / `pg_dump` *before* running `npx prisma migrate deploy` in production.

---
## 14. Performance and Resource Monitoring

### 14.1 Essential Monitoring Commands

Install helpful monitoring tools once:
```bash
sudo apt install -y htop sysstat iotop iftop
```

| Command | What It Monitors | Key Thing to Look For |
| :--- | :--- | :--- |
| `uptime` | How long server has been up + **Load Average** (1m, 5m, 15m) | Load > number of vCPUs = CPU/disk bottleneck |
| `htop` / `top` | Live CPU, RAM, Swap, and top processes | `%st` (CPU steal), `%wa` (I/O wait), top CPU/RAM PIDs |
| `free -h` | Total, used, free, and **available** RAM + Swap | Look at `available` (not `free`—Linux caches disk in unused RAM) |
| `df -h` | Disk space usage | Anything > `85%` needs attention |
| `iostat -xz 1` | Disk I/O throughput & latency | `%util` near `100%` or high `await` = disk bottleneck |
| `vmstat 1` | CPU, memory, swap-in/out (`si`/`so`), I/O | Non-zero `si`/`so` = server is swapping (thrashing) |
| `sudo iotop -o` | Which exact process is hammering the disk right now | Useful when MySQL or logs spike disk I/O |
| `sudo iftop` | Live network bandwidth by remote IP | Spot traffic spikes or DDoS/scraper IPs |
| `ss -tulpn` | Listening ports and owning processes | Verify expected services are listening |
| `ps aux --sort=-%mem \| head` | Top RAM-consuming processes | Spot memory leaks in Node.js/Python |

### 14.2 Emergency Performance Playbooks

* **CPU reaches 100%:** Run `htop` (press `P` to sort by CPU). Identify the PID. If it's Node.js, check `pm2 logs` for an infinite loop or traffic spike; if it's MySQL, run `SHOW PROCESSLIST;` inside MySQL to find slow unindexed queries. Check `%st`—if high, your provider's host is overloaded.
* **RAM is exhausted:** Run `free -h` and `ps aux --sort=-%mem | head`. Restart leaking app (`pm2 reload app`), add temporary swap (`fallocate -l 2G /swapfile`) as a buffer, or upgrade VPS RAM.
* **Disk reaches 97%:** Follow Section 7.4 immediately (`du -h --max-depth=1`, `journalctl --vacuum-size=200M`, `truncate -s 0` on huge logs).
* **Backend stops responding:** Check `pm2 status`, `sudo systemctl status nginx`, `ss -tulpn | grep 3000`, and `tail -n 50 /var/log/nginx/error.log`.
* **Database connections spike:** Check `SHOW STATUS LIKE 'Threads_connected';` in MySQL or `SELECT count(*) FROM pg_stat_activity;` in Postgres. Ensure your app uses connection pooling and doesn't leak connections.
* **Network traffic spikes:** Run `sudo iftop -n` and `tail -n 200 /var/log/nginx/access.log` to spot abusive IPs/bots, then block them via UFW/Fail2ban or enable Cloudflare "Under Attack" mode.

---

## 15. Backups and Disaster Recovery

**Rule of Thumb:** RAID is not a backup. Snapshots on the same provider account are not enough if your account is compromised or suspended. Always follow the **3-2-1 Backup Rule**: 3 copies of data, on 2 different media, with 1 copy **offsite** (e.g., AWS S3 / Backblaze B2 / Cloudflare R2).

### 15.1 Key Concepts

* **Full Backup:** Complete copy of all data. Fast to restore, slowest/largest to create.
* **Incremental Backup:** Backs up only changes since the *last* backup (full or incremental). Tiny and fast, slower to restore.
* **Differential Backup:** Backs up all changes since the *last full* backup.
* **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time (e.g., RPO = 24 hours → daily backups; RPO = 1 hour → hourly backups).
* **RTO (Recovery Time Objective):** Maximum acceptable downtime to restore service (e.g., RTO = 30 minutes).
* **Restore Testing:** An untested backup is Schrödinger's backup—you don't know if it works until disaster strikes. Test restoring onto a temporary VPS quarterly!

### 15.2 Production Node.js + MySQL Backup Strategy

1. **Automated Daily DB Dump + File Backup (Cron at 02:30 AM):**
   ```bash
   #!/bin/bash
   set -e
   DATE=$(date +%F_%H-%M)
   BACKUP_DIR="/home/deploy/backups"
   mkdir -p "$BACKUP_DIR"

   # 1. Dump MySQL safely without locking InnoDB tables
   mysqldump --defaults-extra-file=/home/deploy/.my.cnf --single-transaction myapp_db | gzip > "$BACKUP_DIR/db_$DATE.sql.gz"

   # 2. Archive app uploads & .env configs
   tar -czf "$BACKUP_DIR/files_$DATE.tar.gz" /var/www/myapp-api/.env /var/www/uploads

   # 3. Upload offsite to S3 / R2 (using aws-cli or rclone)
   rclone copy "$BACKUP_DIR" remote_s3:my-vps-backups/prod/

   # 4. Retention policy: Delete local backups older than 7 days
   find "$BACKUP_DIR" -type f -mtime +7 -delete
   ```
2. **Weekly Provider Snapshots:** Enable automated weekly full-disk snapshots in DigitalOcean/Hetzner for fast OS-level recovery.

---

## 16. Advanced Cloud and Networking Concepts

### 16.1 CRITICAL DISTINCTION: VPS vs. VPC

Many beginners confuse **VPS** and **VPC** because their acronyms differ by one letter. They are completely different things:

| Concept | Full Name | What It Is (Analogy) | Role |
| :--- | :--- | :--- | :--- |
| **VPS** | **Virtual Private Server** | A **house** (compute, RAM, disk, OS) | Runs your actual code and databases |
| **VPC** | **Virtual Private Cloud** | The **gated neighborhood & private roads** around your houses | An isolated virtual network where multiple VPSs, Load Balancers, and Databases talk privately over private IPs (`10.0.x.x`) |

**How they relate:** Your VPS instances live *inside* a VPC. A single VPC can contain 5 different VPS instances (2 web servers, 2 API servers, 1 database server) communicating securely over private networking without touching the public internet.

### 16.2 Cloud Networking Building Blocks

* **Public Subnet vs. Private Subnet:**
  * **Public Subnet:** Has a route to an **Internet Gateway (IGW)**—servers here can have public IPs (e.g., Nginx reverse proxy, Load Balancer, **Bastion Host**).
  * **Private Subnet:** Has **no** direct route from the internet—ideal for backend APIs and databases. To download `apt` updates outbound, instances in a private subnet route through a **NAT Gateway** in the public subnet.
* **Security Groups vs. Network ACLs (NACLs):**
  * **Security Group:** Stateful virtual firewall attached to a specific VPS/instance (allow rules only; if you allow inbound `443`, outbound return traffic is automatically allowed).
  * **Network ACL:** Stateless firewall at the subnet boundary (supports explicit deny rules; must allow both inbound and outbound).
* **Elastic IP:** A static public IPv4 address you own on AWS that you can instantly remap from a crashed VPS to a healthy replacement VPS.
* **Bastion Host (Jump Box):** A hardened SSH-only server in a public subnet that you SSH into first before jumping to servers in private subnets.
* **VPN, WireGuard, & Tailscale:**
  * **WireGuard:** Modern, ultra-fast, lightweight kernel-level VPN protocol.
  * **Tailscale:** Zero-config mesh VPN built on WireGuard. Gives your laptop and all your VPSs private `100.x.y.z` IPs so you can close port `22` to the public internet completely and SSH/DB-connect only over Tailscale!
* **CDN (Content Delivery Network — e.g., Cloudflare):** Caches static assets (images, JS, CSS) at edge locations worldwide close to users, reducing latency and VPS bandwidth bills.
* **WAF (Web Application Firewall):** Inspects HTTP traffic and blocks SQL injection, XSS, and malicious bots before they reach Nginx.

### 16.3 Scaling & High Availability

* **Vertical Scaling (Scale Up):** Upgrading your single VPS from `2 vCPU / 4 GB` to `8 vCPU / 32 GB`. Simple, but has a hardware ceiling and requires a brief reboot.
* **Horizontal Scaling (Scale Out):** Adding *more* VPS instances (e.g., 3 API servers) behind a **Load Balancer**, with a shared database/Redis.
* **High Availability (HA) & Multi-Region:** Eliminating single points of failure by running redundant servers across multiple **Availability Zones** (or multiple geographic **Regions** with global DNS routing) so if one server or data centre fails, users experience zero downtime.

---

## 17. CI/CD and Production DevOps

### 17.1 Core DevOps Concepts

* **CI/CD:**
  * **CI (Continuous Integration):** Automatically running tests, linters, and builds whenever code is pushed to GitHub.
  * **CD (Continuous Deployment):** Automatically deploying passing builds to your staging or production VPS.
* **Environment Separation:** Keep **Development** (your laptop), **Staging** (a mirror VPS for testing), and **Production** (live users) strictly separated with different `.env` secrets and databases.
* **Deployment Strategies:**
  * **Rolling / Zero-Downtime (`pm2 reload`):** Starts new worker processes before stopping old ones so no user request drops.
  * **Blue-Green Deployment:** Two identical environments (Blue = live, Green = new version). Test Green, then flip Nginx/Load Balancer traffic to Green instantly; instant **rollback** by flipping back to Blue.
  * **Canary Deployment:** Route 5% of users to the new version first to verify no errors before rolling out to 100%.

### 17.2 Example GitHub Actions Pipeline (Node.js → Ubuntu VPS)

Store your VPS IP, username (`deploy`), and dedicated deployment SSH private key in **GitHub Repository Settings → Secrets and variables → Actions** (`VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`).

Create `.github/workflows/deploy.yml`:
```yaml
name: Deploy Node.js API to VPS

on:
  push:
    branches: [ "main" ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js & Run Tests
        uses: actions/setup-node@v4
        with:
          node-version: "20"
      - run: npm ci
      - run: npm test

      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /var/www/myapp-api
            git pull origin main
            npm ci --omit=dev
            npx prisma migrate deploy
            pm2 reload myapp-api --update-env
```
Official docs: [docs.github.com/en/actions](https://docs.github.com/en/actions).

---
## 18. Real-World Projects (Beginner to Production)

Work through these 12 hands-on projects in order. Replace `<YOUR_VPS_IP>` and `example.com` with your real values.

### Project 1: Create Your First Ubuntu VPS and Connect Using SSH
* **Objective:** Provision an Ubuntu 24.04 LTS VPS and connect securely from Windows PowerShell.
* **Architecture:** `Windows Laptop (SSH Client)` → `Internet (:22)` → `Ubuntu VPS (sshd)`.
* **Requirements:** Cloud account (DigitalOcean/Hetzner/Vultr), Windows 10/11 PowerShell.
* **Steps:**
  1. On Windows: `ssh-keygen -t ed25519 -C "admin@example.com"`
  2. Copy key: `Get-Content ~\.ssh\id_ed25519.pub`
  3. Create Ubuntu 24.04 LTS VPS (1–2 vCPU, 1–2 GB RAM), paste your public key during creation.
  4. Connect: `ssh root@<YOUR_VPS_IP>`
* **Expected Output:** Ubuntu welcome banner and `root@<hostname>:~#` prompt.
* **Verification:** Run `lsb_release -a` and `uptime`.
* **Common Errors & Troubleshooting:** *Connection timed out* → check VPS IP and cloud firewall port `22`. *Permission denied (publickey)* → verify you pasted `.pub` key, not private key.

### Project 2: Secure the VPS (Non-Root User, SSH Keys, UFW, Fail2ban)
* **Objective:** Harden the server against automated bots.
* **Architecture:** `Internet` → `UFW (:22, :80, :443)` → `Fail2ban` → `sshd (Key-only, no root)`.
* **Steps:**
  1. Create user: `adduser deploy && usermod -aG sudo deploy`
  2. Copy SSH keys to `/home/deploy/.ssh/authorized_keys` (`chmod 700` dir, `chmod 600` file, `chown -R deploy:deploy /home/deploy/.ssh`).
  3. **Verify** `ssh deploy@<YOUR_VPS_IP>` works in a second window AND verify web recovery console works.
  4. Disable root/password SSH in `/etc/ssh/sshd_config.d/99-hardening.conf`, run `sudo sshd -t && sudo systemctl reload ssh`.
  5. Enable UFW (`allow OpenSSH`, `allow 80`, `allow 443`, `ufw enable`) and install `fail2ban`.
* **Verification:** `sudo ufw status verbose` and `sudo fail2ban-client status sshd`.
* **Common Errors:** Locked out after `ufw enable` → forgot `ufw allow OpenSSH`; recover via provider web console.

### Project 3: Host a React Website Using Nginx
* **Objective:** Serve a production React (`npm run build`) static site on port `80`.
* **Architecture:** `Browser (:80)` → `Nginx` → `/var/www/react-app/index.html`.
* **Steps:**
  1. `sudo apt install -y nginx`
  2. Upload `dist/` to `/var/www/react-app`.
  3. Create `/etc/nginx/sites-available/react-app` with `root /var/www/react-app;` and `try_files $uri $uri/ /index.html;`.
  4. Enable symlink, `sudo nginx -t && sudo systemctl reload nginx`.
* **Verification:** `curl -I http://<YOUR_VPS_IP>` returns `HTTP/1.1 200 OK`.
* **Common Errors:** *403 Forbidden* → check folder permissions (`chmod 755 /var/www/react-app`) and `index.html` existence. *404 on React Router refresh* → missing `try_files $uri $uri/ /index.html;`.

### Project 4: Deploy a Node.js Express API Using PM2
* **Objective:** Run an Express API 24/7 behind Nginx.
* **Architecture:** `Browser (:80/api)` → `Nginx` → `127.0.0.1:3000 (PM2 + Express)`.
* **Steps:**
  1. Install Node.js 20 LTS and `sudo npm install -g pm2`.
  2. Clone API to `/var/www/api`, run `npm ci --omit=dev`.
  3. Start: `pm2 start src/server.js --name api && pm2 save && pm2 startup`.
  4. Add `location /api/ { proxy_pass http://127.0.0.1:3000; ... }` in Nginx.
* **Verification:** `pm2 status` shows `online`; `curl http://<YOUR_VPS_IP>/api/health` returns `200 OK`.
* **Common Errors:** *502 Bad Gateway* → Express crashed or is listening on wrong port. Check `pm2 logs api`.

### Project 5: Connect a MySQL Database to the Backend
* **Objective:** Install MySQL, create an isolated DB user, and connect Express.
* **Architecture:** `Express (:3000)` → `127.0.0.1:3306 (MySQL)`.
* **Steps:**
  1. `sudo apt install -y mysql-server && sudo mysql_secure_installation`.
  2. Create DB `app_db` and user `'app_user'@'localhost'`.
  3. Put `DATABASE_URL` in `/var/www/api/.env` (`chmod 600 .env`).
  4. Restart: `pm2 restart api --update-env`.
* **Verification:** `curl http://localhost:3000/api/db-check` succeeds; `ss -tulpn | grep 3306` shows `127.0.0.1:3306` only.
* **Common Errors:** *ECONNREFUSED* → `sudo systemctl status mysql` or wrong port/password in `.env`.

### Project 6: Configure a Domain and HTTPS
* **Objective:** Point `example.com` and `api.example.com` to the VPS and enable free SSL.
* **Steps:**
  1. Add DNS `A` records (`@` and `api`) pointing to `<YOUR_VPS_IP>`.
  2. Set `server_name example.com api.example.com;` in Nginx.
  3. Run `sudo apt install -y certbot python3-certbot-nginx && sudo certbot --nginx -d example.com -d api.example.com`.
* **Verification:** `curl -I https://example.com` shows `HTTP/2 200`; `sudo certbot renew --dry-run` passes.
* **Common Errors:** *Certbot challenge failed* → DNS not propagated yet or port `80` blocked in UFW/Cloud Firewall.

### Project 7: Deploy Multiple Applications on One VPS Using Subdomains
* **Objective:** Host `app1.example.com` (`:3001`) and `app2.example.com` (`:3002`) cleanly on one VPS.
* **Steps:**
  1. Run App 1 with `pm2 start app1.js --name app1` on `127.0.0.1:3001`.
  2. Run App 2 with `pm2 start app2.js --name app2` on `127.0.0.1:3002`.
  3. Create separate Nginx server blocks `/etc/nginx/sites-available/app1.example.com` and `app2.example.com`, symlink both, run `sudo nginx -t && sudo systemctl reload nginx`, and run `certbot`.
* **Verification:** `curl https://app1.example.com` and `curl https://app2.example.com` route to their respective apps.

### Project 8: Configure Docker and Docker Compose
* **Objective:** Containerize a Node.js + MySQL stack.
* **Steps:** Install Docker Engine + Compose plugin, write `Dockerfile` and `docker-compose.yml` (binding API to `127.0.0.1:3000:3000`), run `docker compose up -d --build`.
* **Verification:** `docker compose ps` shows `Up`; `docker compose logs -f` shows clean startup.

### Project 9: Configure Automated Backups
* **Objective:** Automate daily MySQL dumps + `.env` archives + offsite S3/R2 sync.
* **Steps:** Write `/home/deploy/scripts/backup.sh` (`chmod +x`), configure `rclone`, add daily `02:30` cron job via `crontab -e`.
* **Verification:** Run `./backup.sh` manually, verify `.sql.gz` exists locally and in S3/R2 bucket, and test restoring into a scratch DB.

### Project 10: Monitor CPU, RAM, Disk, and Network Usage
* **Objective:** Set up baseline observability and disk/RAM alerts.
* **Steps:** Install `htop sysstat iotop iftop`; configure `pm2 install pm2-logrotate`; write a lightweight cron disk-alert script that warns if `df /` exceeds `85%`.
* **Verification:** Run `htop`, `free -h`, `df -h`, `iostat -xz 1 3`.

### Project 11: Configure Tailscale for Private Server Access
* **Objective:** Access SSH and internal admin tools privately over WireGuard mesh VPN.
* **Steps:**
  1. Install on VPS: `curl -fsSL https://tailscale.com/install.sh | sh && sudo tailscale up`
  2. Install Tailscale on Windows laptop and log in to the same Tailnet.
  3. Allow Tailscale interface in UFW: `sudo ufw allow in on tailscale0`
  4. Test SSH via Tailscale IP: `ssh deploy@100.x.y.z`.
* **Verification:** `tailscale status` shows both laptop and VPS online. (Official docs: [tailscale.com/kb](https://tailscale.com/kb/)).

### Project 12: Production-Ready Multi-Application VPS Infrastructure
* **Objective:** Combine Projects 1–11 into a cohesive production server: UFW + Fail2ban + Tailscale + Nginx + PM2 + Docker + MySQL + Certbot + Offsite Backups + GitHub Actions CI/CD.
* **Verification:** Reboot the VPS (`sudo reboot`), wait 60 seconds, and verify all websites, APIs, databases, and SSL certs come back online automatically with zero manual intervention.

---

## 19. Real Production Scenarios: Multi-App VPS Management

Suppose you are managing **one production VPS** (e.g., 4 vCPU, 8 GB RAM, 160 GB NVMe) hosting multiple real-world projects simultaneously:
* **BJP Karyakarta Management Backend** (`karyakarta-api.example.com` → Node.js on `:3001`, React Admin Panel at `karyakarta.example.com`)
* **Ranneeti Survey Backend** (`ranneeti-api.example.com` → Node.js on `:3002`, React Admin Panel at `ranneeti.example.com`)
* **Instagram Analytics Dashboard** (`insta.example.com` → FastAPI/Node on `:3003`)
* **Shared Services:** MySQL (`127.0.0.1:3306`), Redis (`127.0.0.1:6379`), Nginx (`:80/:443`), and **AWS S3** for media/survey image uploads.

### How a Senior Admin Prevents Apps from Interfering with Each Other

1. **Port & Process Isolation:**
   * Assign a strict port registry in `/etc/nginx/README_PORTS.md`: `:3001` Karyakarta, `:3002` Ranneeti, `:3003` Insta Analytics.
   * Run each app under PM2 with `--max-memory-restart 1G` so a memory leak in the Instagram scraper cannot trigger the Linux OOM Killer and crash the Karyakarta or Ranneeti APIs!
2. **Database Isolation (Separate Databases & Least-Privilege Users):**
   * Never let all 3 apps use `root` or the same MySQL user. Create `karyakarta_db` (`karyakarta_user`), `ranneeti_db` (`ranneeti_user`), and `insta_db` (`insta_user`). If one app's credentials leak, the other databases remain protected.
3. **Directory & Secret Isolation:**
   * `/var/www/karyakarta/api/.env`
   * `/var/www/ranneeti/api/.env`
   * `/var/www/insta/api/.env`
   * Each has its own Git repo, its own `.env` (`chmod 600`), and its own PM2 process name.
4. **Disk Management (Offload Media to S3):**
   * Survey photos and analytics exports can fill a VPS disk fast. Upload user media directly to **AWS S3** (or Cloudflare R2) using pre-signed URLs—keeping your VPS NVMe fast and lean for OS + MySQL.
5. **Nginx Routing & Rate Limiting:**
   * Each subdomain has its own `/etc/nginx/sites-available/<subdomain>.conf` and its own access/error log (`/var/log/nginx/ranneeti.error.log`) so debugging one app is instant.
6. **Unified Backups & Monitoring:**
   * Daily `mysqldump` backs up all 3 databases individually to S3. `htop` / Netdata / Uptime Kuma alerts you if CPU, RAM, disk, or any subdomain `/health` endpoint goes down.

---
## 20. Troubleshooting Handbook

Every issue below follows the 5-part diagnostic framework: **Meaning**, **Likely Causes**, **Diagnostic Commands**, **How to Fix**, and **How to Prevent**.

### 20.1 Cannot Connect Using SSH / Connection Timed Out
* **Meaning:** Your laptop sent a TCP `SYN` packet to port `22`, and nothing answered back.
* **Likely Causes:** Wrong IP address, VPS is powered off, Cloud Security Group / UFW is blocking port `22`, or Fail2ban banned your IP.
* **Diagnostic Commands:**
  * Laptop: `ping <YOUR_VPS_IP>` and `Test-NetConnection <YOUR_VPS_IP> -Port 22` (PowerShell)
  * Via Web Recovery Console on VPS: `sudo ufw status` | `sudo fail2ban-client status sshd`
* **Fix:** Allow port `22` in Cloud Firewall / `sudo ufw allow OpenSSH`, or unban your IP: `sudo fail2ban-client set sshd unbanip <YOUR_IP>`.
* **Prevent:** Always allow SSH before enabling UFW; add your static IP/Tailscale to `ignoreip` in `jail.local`.

### 20.2 Connection Refused (SSH or Any Service)
* **Meaning:** The server is reachable, and the OS actively rejected the connection because **nothing is listening on that port**.
* **Likely Causes:** `sshd` (or target app) crashed, isn't started, or is listening on a different port.
* **Diagnostic Commands:** (Via console) `sudo systemctl status ssh` | `sudo ss -tulpn | grep 22`
* **Fix:** `sudo sshd -t` (fix syntax errors if any), then `sudo systemctl restart ssh`.
* **Prevent:** Always run `sudo sshd -t` before reloading SSH; enable services with `systemctl enable`.

### 20.3 Permission Denied (`publickey` or File Permissions)
* **Meaning:** SSH key didn't match, or file permissions are too open/restrictive.
* **Likely Causes:** Wrong username (`root` vs `ubuntu` vs `deploy`), private key not passed, or `~/.ssh` permissions not `700`/`600`.
* **Diagnostic Commands:** `ssh -vvv deploy@<YOUR_VPS_IP>` (client) | `sudo tail -n 30 /var/log/auth.log` (server via console)
* **Fix:** Ensure `chmod 700 ~/.ssh` and `chmod 600 ~/.ssh/authorized_keys` and correct ownership (`chown -R deploy:deploy /home/deploy/.ssh`).
* **Prevent:** Test new SSH keys in a second terminal before closing your working session.

### 20.4 Nginx `502 Bad Gateway`
* **Meaning:** Nginx is healthy and received the request, but **your backend app (Node.js/Python) did not respond**.
* **Likely Causes:** Node.js/PM2 crashed, wrong `proxy_pass` port in Nginx, or app bound to `localhost` vs IPv6 `::1` mismatch.
* **Diagnostic Commands:** `pm2 status` | `pm2 logs --lines 50` | `ss -tulpn | grep 3000` | `sudo tail -n 30 /var/log/nginx/error.log`
* **Fix:** Start/fix the crashed backend (`pm2 restart myapp`), verify `proxy_pass http://127.0.0.1:3000;` matches the port your app actually listens on.
* **Prevent:** Use `pm2 save && pm2 startup`, health checks, and `--max-memory-restart`.

### 20.5 Nginx `403 Forbidden`
* **Meaning:** Nginx found the path, but **lacks Linux permission** to read the files or directory.
* **Likely Causes:** `index.html` is missing, `www-data` cannot traverse `/home/user/...`, or `chmod`/`chown` is wrong.
* **Diagnostic Commands:** `ls -la /var/www/myapp` | `sudo tail -n 20 /var/log/nginx/error.log`
* **Fix:** Place web files under `/var/www/`, set `sudo chown -R www-data:www-data /var/www/myapp` and `sudo chmod -R 755 /var/www/myapp`.
* **Prevent:** Never serve web files out of `/root` or `/home/<user>`—always use `/var/www/`.

### 20.6 Nginx `404 Not Found`
* **Meaning:** Nginx cannot find the requested URL/file, or React Router sub-paths (`/dashboard`) aren't falling back to `index.html`.
* **Likely Causes:** Wrong `root` path, missing `try_files $uri $uri/ /index.html;`, or wrong `location /api/` trailing slash behavior.
* **Diagnostic Commands:** `sudo nginx -T | grep -A 15 "server_name"` | `sudo tail -n 20 /var/log/nginx/error.log`
* **Fix:** Correct `root` path and add `try_files $uri $uri/ /index.html;` for SPAs.
* **Prevent:** Test `curl -I https://example.com/some-route` after every Nginx change.

### 20.7 Port Already in Use (`EADDRINUSE`)
* **Meaning:** Another process is already bound to that `IP:Port`.
* **Likely Causes:** Duplicate Node.js process running in background, or Apache running on port `80` blocking Nginx.
* **Diagnostic Commands:** `sudo ss -tulpn | grep :3000` (or `:80`)
* **Fix:** Stop the conflicting process (`sudo kill <PID>` or `sudo systemctl stop apache2`) and restart your service.
* **Prevent:** Maintain a port registry for all apps on the VPS.

### 20.8 MySQL Connection Refused
* **Meaning:** Backend cannot reach `127.0.0.1:3306`.
* **Likely Causes:** `mysql` service stopped (often OOM-killed), wrong host/port in `.env`, or MySQL bound to socket only.
* **Diagnostic Commands:** `sudo systemctl status mysql` | `ss -tulpn | grep 3306` | `sudo tail -n 50 /var/log/mysql/error.log`
* **Fix:** `sudo systemctl start mysql`. If OOM-killed, free RAM or add swap.
* **Prevent:** Add swap + monitor RAM + set `pm2 --max-memory-restart` on Node apps so they don't starve MySQL.

### 20.9 Out of Memory (OOM)
* **Meaning:** RAM + Swap hit 100%, and the Linux kernel killed a process to survive.
* **Likely Causes:** Memory leak in Node.js, too many concurrent builds (`npm run build` on 1 GB RAM), or unoptimized MySQL buffer pool.
* **Diagnostic Commands:** `free -h` | `sudo dmesg -T | grep -i -E "oom|killed"` | `ps aux --sort=-%mem | head`
* **Fix:** Restart leaked process, add 2 GB swap (`sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`), or upgrade VPS RAM.
* **Prevent:** Build React apps in GitHub Actions (not on a 1 GB production VPS) and cap Node memory.

### 20.10 Disk Full
* **Meaning:** 100% disk space or 100% inodes used.
* **Likely Causes:** Unrotated logs, Docker build cache, old backups, or huge temp files.
* **Diagnostic Commands:** `df -h` | `df -i` | `sudo du -h --max-depth=1 /var | sort -hr`
* **Fix:** `sudo journalctl --vacuum-size=200M`, `docker system prune -f`, `sudo truncate -s 0 <huge_log>`.
* **Prevent:** Configure `logrotate`, offload uploads to S3, and set disk usage alerts at `80%`.

### 20.11 High CPU Usage
* **Meaning:** CPU cores are saturated (`100%`), making all requests slow.
* **Likely Causes:** Infinite loop in code, heavy unindexed MySQL query, crypto-miner malware, or high CPU steal (`%st`).
* **Diagnostic Commands:** `htop` | `uptime` | `ps aux --sort=-%cpu | head`
* **Fix:** Kill/fix runaway process, add missing DB indexes, or scale up vCPUs.
* **Prevent:** Index DB columns, cache heavy queries in Redis, enable Cloudflare rate limiting.

### 20.12 PM2 Process Stopped / Errored
* **Meaning:** PM2 shows `stopped` or `errored` after repeated crashes.
* **Likely Causes:** Syntax error, missing `.env` variable, uncaught exception, or DB unavailable at startup.
* **Diagnostic Commands:** `pm2 status` | `pm2 logs <app> --err --lines 50`
* **Fix:** Fix root error in code/`.env`, then `pm2 restart <app>`.
* **Prevent:** Test in staging first; handle `unhandledRejection` gracefully in Node.js.

### 20.13 SSL Certificate Failure
* **Meaning:** Browser shows `NET::ERR_CERT_DATE_INVALID` or Certbot fails to renew.
* **Likely Causes:** Certbot timer failed, port `80` blocked (blocking HTTP-01 challenge), or Cloudflare proxy misconfigured.
* **Diagnostic Commands:** `sudo certbot certificates` | `sudo certbot renew --dry-run` | `sudo systemctl status certbot.timer`
* **Fix:** Ensure port `80` is open in UFW & Cloud Firewall, run `sudo certbot renew --force-renewal`.
* **Prevent:** Test `certbot renew --dry-run` after initial setup and monitor expiry with Uptime Kuma.

### 20.14 DNS Not Resolving
* **Meaning:** Browser says `DNS_PROBE_FINISHED_NXDOMAIN` or points to old IP.
* **Likely Causes:** Missing `A` record, typo in subdomain, nameservers not updated at registrar, or old TTL cache.
* **Diagnostic Commands:** `dig api.example.com +short` | `dig @1.1.1.1 api.example.com +short`
* **Fix:** Fix `A` record at your active DNS host and wait for TTL expiration.
* **Prevent:** Lower DNS TTL to `300` before server migrations.

### 20.15 Application Unavailable After Reboot
* **Meaning:** VPS rebooted (e.g., kernel update or provider maintenance) and your site is down.
* **Likely Causes:** Forgot `systemctl enable`, forgot `pm2 startup` + `pm2 save`, or Docker missing `restart: unless-stopped`.
* **Diagnostic Commands:** `pm2 status` | `sudo systemctl status nginx mysql` | `docker ps -a`
* **Fix:** Start services, then run `pm2 save && pm2 startup` and `sudo systemctl enable nginx mysql`.
* **Prevent:** **Always test `sudo reboot` on every new server before declaring it production-ready!**

---

## 21. Command Reference Cheat Sheet

| Category | Command | What It Does | Example | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **System** | `uname -a` | Print kernel & OS architecture | `uname -a` | Check Linux kernel version |
| **System** | `lsb_release -a` | Show Ubuntu version | `lsb_release -a` | Verify Ubuntu 22.04 vs 24.04 |
| **System** | `uptime` | Show uptime & load averages | `uptime` | Quick server health check |
| **Files** | `ls -lah` | List files with permissions & sizes | `ls -lah /var/www` | Inspect permissions & hidden files |
| **Files** | `find` | Search files by name/size | `find /var/log -size +100M` | Hunt down huge files |
| **Files** | `chmod` / `chown` | Set permissions / ownership | `chmod 600 .env` | Secure keys, `.env`, web roots |
| **Disk** | `df -h` / `df -i` | Check free disk space / inodes | `df -h` | Check if disk is full |
| **Disk** | `du -sh *` | Folder sizes in current dir | `du -sh /var/*` | Find what is eating disk space |
| **Memory** | `free -h` | RAM & Swap usage | `free -h` | Diagnose OOM or swapping |
| **Processes** | `htop` | Interactive CPU/RAM monitor | `htop` | Live troubleshooting of CPU/RAM |
| **Processes** | `systemctl` | Manage OS services | `sudo systemctl reload nginx` | Start/stop/enable Nginx, MySQL |
| **Logs** | `journalctl` | View systemd service logs | `sudo journalctl -u ssh -n 50` | Debug service crashes |
| **Network** | `ss -tulpn` | Show listening ports & PIDs | `sudo ss -tulpn` | Verify ports `80/443/3000/3306` |
| **Network** | `dig` | Query DNS records | `dig example.com +short` | Verify DNS propagation |
| **Network** | `curl -Iv` | Test HTTP/HTTPS & TLS | `curl -Iv https://example.com` | Debug Nginx & SSL headers |
| **Security** | `ufw` | Manage Ubuntu firewall | `sudo ufw status verbose` | Verify open/blocked ports |
| **Security** | `fail2ban-client` | Check banned IPs | `sudo fail2ban-client status sshd` | Debug SSH brute-force bans |
| **Node** | `pm2` | Manage Node.js processes | `pm2 reload all` | Zero-downtime app restarts |
| **Docker** | `docker compose` | Manage multi-container apps | `docker compose up -d` | Start/update containerized stacks |

---

## 22. 30-Day Learning Roadmap and Mastery Tests

### Phase 1: Beginner (Days 1–7) — Linux, SSH, and Security Basics
* **Days 1–2:** Study Sections 1–3. Provision your first Ubuntu 24.04 VPS. Connect via Windows PowerShell SSH.
* **Days 3–4:** Practice Section 4 commands (`ls`, `cd`, `grep`, `find`, `chmod`, `chown`, `nano`).
* **Days 5–7:** Complete **Projects 1 & 2** (non-root `deploy` user, SSH keys, UFW, Fail2ban, unattended-upgrades).
* **Checkpoint Quiz:** What is CPU steal (`%st`)? Why must you test SSH key login in a *second* terminal before disabling `PasswordAuthentication`?

### Phase 2: Intermediate (Days 8–15) — Networking, Nginx, Databases, Domains & SSL
* **Days 8–9:** Study Sections 6 & 7 (CIDR, TCP/UDP, ports, `ss`, `dig`, `df -h`, `du -sh`).
* **Days 10–12:** Complete **Projects 3, 4, & 5** (React + Nginx + Express/PM2 + MySQL).
* **Days 13–15:** Complete **Projects 6 & 7** (DNS `A` records, Certbot HTTPS, multiple subdomains on one VPS).
* **Troubleshooting Challenge:** Intentionally stop your Express API (`pm2 stop api`) and observe Nginx returning `502 Bad Gateway`. Trace it in `/var/log/nginx/error.log`.

### Phase 3: Advanced (Days 16–23) — Docker, Monitoring, Backups & Private Networking
* **Days 16–18:** Study Sections 11–13 & complete **Project 8** (Docker + Docker Compose with `127.0.0.1` port binding).
* **Days 19–20:** Study Sections 14–15 & complete **Projects 9 & 10** (automated `mysqldump` + S3/R2 backups, `htop`, `iostat`, `vmstat`).
* **Days 21–23:** Study Section 16 (VPS vs VPC) & complete **Project 11** (Tailscale private mesh access).

### Phase 4: Production Administrator (Days 24–30) — CI/CD, Multi-App & Final Exam
* **Days 24–26:** Study Section 17 (GitHub Actions CI/CD) & Section 19 (multi-app isolation).
* **Days 27–28:** Practice Section 20 Troubleshooting drills (simulate full logs, test `certbot renew --dry-run`, test DB restore).
* **Days 29–30 — Final Production Deployment Examination (Project 12):**
  1. Provision a fresh Ubuntu 24.04 VPS from scratch.
  2. Harden SSH, UFW, Fail2ban, and Tailscale.
  3. Deploy a React frontend + Node.js API (PM2 or Docker) + MySQL database on custom subdomains with HTTPS.
  4. Configure GitHub Actions auto-deploy on `git push main`.
  5. Configure automated daily offsite DB backups and verify a test restore.
  6. Run `sudo reboot`—confirm everything recovers automatically with zero manual commands.

---

### Official Documentation References
* **Ubuntu Server Documentation:** [ubuntu.com/server/docs](https://ubuntu.com/server/docs)
* **Nginx Documentation:** [nginx.org/en/docs](https://nginx.org/en/docs/)
* **Docker Engine on Ubuntu:** [docs.docker.com/engine/install/ubuntu](https://docs.docker.com/engine/install/ubuntu/)
* **Let's Encrypt & Certbot:** [letsencrypt.org/docs](https://letsencrypt.org/docs/) | [certbot.eff.org](https://certbot.eff.org/)
* **Tailscale Knowledge Base:** [tailscale.com/kb](https://tailscale.com/kb/)
* **GitHub Actions:** [docs.github.com/en/actions](https://docs.github.com/en/actions)
