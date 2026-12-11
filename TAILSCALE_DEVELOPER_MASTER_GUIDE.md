# Tailscale Developer Master Guide

**Document Version:** 1.0.0  
**Last Verified Against Official Documentation:** December 11, 2026  
**Target Audience:** Full-Stack Developers, DevOps Beginners, Linux & Cloud Learners  
**Primary Stack Covered:** Windows 10/11 (PowerShell), Ubuntu Linux, AWS EC2, Node.js, Express.js, React (Vite), MySQL, Prisma ORM, Nginx, PM2, Docker, VS Code, GitHub  

> [!NOTE]
> **Accuracy & Verification Labels Used in This Guide**
> - **[Verified Current]**: Behavior and syntax verified against current official Tailscale documentation (`tailscale.com/docs`, `tailscale.com/pricing`).
> - **[Paid Plan Only]**: Requires Standard, Premium, or Enterprise plan (or exceeds Personal free tier limits).
> - **[Experimental / Beta]**: Subject to change in future Tailscale releases.
> - **[Deprecated / Legacy]**: Still supported for backward compatibility, but replaced by a newer recommended approach.

---

## Table of Contents

1. [Introduction to Tailscale](#1-introduction-to-tailscale)
2. [Tailscale Architecture and Internal Working](#2-tailscale-architecture-and-internal-working)
3. [Networking Fundamentals Every Developer Must Understand](#3-networking-fundamentals-every-developer-must-understand)
4. [Installation and Initial Configuration](#4-installation-and-initial-configuration)
5. [All Important Tailscale Features (22 Chapters)](#5-all-important-tailscale-features)
6. [Real-World Developer Projects (10 Hands-On Tutorials)](#6-real-world-developer-projects)
7. [Tailscale Commands Master Reference](#7-tailscale-commands-master-reference)
8. [DNS and Domain Explanation](#8-dns-and-domain-explanation)
9. [Security and Professional Best Practices](#9-security-and-professional-best-practices)
10. [Pricing and Limitations](#10-pricing-and-limitations)
11. [Troubleshooting Master Guide](#11-troubleshooting-master-guide)
12. [Comparison with Other Technologies](#12-comparison-with-other-technologies)
13. [Advanced Topics](#13-advanced-topics)
14. [Complete Practical Lab: My Private Developer Network](#14-complete-practical-lab-my-private-developer-network)
15. [Learning Exercises (30 Challenges + Solutions)](#15-learning-exercises)
16. [Glossary](#16-glossary)
17. [Official References](#17-official-references)

---

## 1. Introduction to Tailscale

If you are a developer who builds apps on Windows and deploys them to Ubuntu servers (like AWS EC2), you have probably hit a frustrating wall: **how do I connect my laptop to my server, database, or local app securely without opening dangerous ports to the entire internet?**

Tailscale solves that problem. Let's break down every basic concept in simple English.

### 1.1 What is a Private Network?

Imagine an office building where employees have keycards. Inside the building, employees can talk to each other, share printers, and use internal files. People walking on the street outside **cannot** walk in and use those printers.

A **private network** works the same way for computers:
- Only authorized devices can see and talk to each other.
- Devices outside the network cannot reach the inside devices directly.
- Every device inside gets a private address (like an internal office extension number).

### 1.2 What is a VPN?

A **VPN (Virtual Private Network)** creates an encrypted (secret, scrambled) tunnel over the public internet so that two or more computers in different physical locations behave as if they are sitting in the same private office network.

- **Without a VPN:** Your Windows laptop in your home and your Ubuntu EC2 server in an AWS data center communicate over the open internet. If you open MySQL port `3306` on EC2, bots from all over the world will try to hack it within minutes.
- **With a VPN:** Your Windows laptop and your Ubuntu EC2 server talk through an encrypted tunnel. To the outside world, port `3306` is completely closed.

### 1.3 What is Tailscale?

**Tailscale** is a modern **mesh VPN** built on top of a fast, modern encryption protocol called **WireGuard**.

Instead of forcing you to set up a complicated central VPN server, edit firewall routing tables, and manually copy encryption keys between machines, Tailscale lets you:
1. Install a small app on your Windows PC, Ubuntu EC2, Mac, or phone.
2. Log in with your existing identity provider (Google, GitHub, Microsoft, Apple, etc.).
3. Instantly get a **private network (called a tailnet)** where every device gets a stable private IP (like `100.85.12.34`) and a readable name (like `ec2-backend.tail1234.ts.net`).

### 1.4 Why was Tailscale created?

Traditional corporate VPNs were built in the 1990s and 2000s for a world where:
- All servers lived in one physical office basement.
- Employees sat at desks in one building.
- A single "VPN concentrator" box sat at the office gate.

Today's developers use laptops at home or coffee shops, cloud servers on AWS/GCP/Azure, Docker containers, and SaaS tools. Traditional VPNs became slow bottlenecks and painful to configure. Tailscale was created to make **secure private networking as easy as logging into an app**.

### 1.5 What problems does Tailscale solve?

| Everyday Developer Problem | How Tailscale Solves It |
| :--- | :--- |
| Exposing SSH (port 22) or MySQL (port 3306) to the public internet on EC2 | Keep ports 22 and 3306 closed to the public; access them only over Tailscale's encrypted `100.x.x.x` network. |
| Home Wi-Fi IP changes every day, breaking AWS Security Group IP whitelists | Tailscale authenticates by **device identity**, not by your home Wi-Fi IP address. |
| Managing `.pem` SSH keys across multiple laptops and servers | **Tailscale SSH** lets you SSH using your Tailscale identity without managing `.pem` files. |
| Sharing a local React/Node app running on `localhost:5173` with a teammate or phone | Use Tailscale IP/MagicDNS privately, or **Tailscale Funnel** to share a temporary public HTTPS URL. |
| Complex router port forwarding behind CGNAT / mobile hotspots | Tailscale automatically punches through NAT firewalls using **NAT traversal** and **DERP relays**. |

### 1.6 How does Tailscale work? (Simple Version)

1. You install Tailscale on Device A (Windows PC) and Device B (Ubuntu EC2).
2. Both devices log into the same Tailscale account.
3. Tailscale's **Coordination Server** introduces Device A and Device B by sharing their public encryption keys and current network addresses.
4. Device A and Device B open a **direct, encrypted WireGuard tunnel** to each other.
5. Your actual data (SSH, MySQL queries, API requests) flows **directly between your devices**, encrypted end-to-end. Tailscale's servers cannot read your traffic.

### 1.7 What is the difference between Tailscale and a Traditional VPN?

In a **Traditional (Hub-and-Spoke) VPN**:
- Every device connects to one central VPN server.
- All traffic must travel through that central server (creating a bottleneck and single point of failure).
- If the central VPN server is in Virginia and you are in Mumbai talking to a server in Mumbai, your traffic still flies all the way to Virginia and back.

In **Tailscale (Mesh VPN)**:
- Devices connect **directly to each other** (peer-to-peer) whenever possible.
- Tailscale's central server only handles authentication and key exchange (the "phonebook"), not your actual data traffic (unless a strict firewall forces fallback to a DERP relay).

```mermaid
flowchart LR
    subgraph Traditional["Traditional Hub-and-Spoke VPN"]
        A1[Windows PC] --> VPN[Central VPN Server]
        B1[Ubuntu EC2] --> VPN
        C1[Phone] --> VPN
    end

    subgraph TailscaleMesh["Tailscale Mesh VPN"]
        A2[Windows PC] <-->|"Direct WireGuard Tunnel"| B2[Ubuntu EC2]
        A2 <-->|"Direct WireGuard Tunnel"| C2[Phone]
        B2 <-->|"Direct WireGuard Tunnel"| C2
    end
```

### 1.8 Is Tailscale a hosting provider?

**No.** Tailscale does not host your Node.js app, React frontend, or MySQL database. You still run your code on your Windows PC, AWS EC2, DigitalOcean, or local server. Tailscale only provides the **secure private network** connecting those machines.

### 1.9 Is Tailscale a replacement for AWS EC2?

**No.** AWS EC2 provides virtual computers (CPU, RAM, disk). Tailscale runs *inside* your EC2 instance and your laptop to connect them securely. They work together.

### 1.10 Is Tailscale a replacement for ngrok?

**Partially—for different use cases:**
- If you want **only yourself or your team** to access your local `localhost:3001` API, Tailscale is better than ngrok because it is private by default.
- If you want to **expose a local server publicly to the internet** (for example, to receive a Stripe webhook or show a client a demo), **Tailscale Funnel** does the same job as ngrok. However, ngrok has extra developer-focused features like a built-in HTTP request inspector/replay dashboard (`http://127.0.0.1:4040`), which Tailscale Funnel does not provide.

### 1.11 Difference between Tailscale, ngrok, and Cloudflare Tunnel

| Feature | Tailscale | ngrok | Cloudflare Tunnel (`cloudflared`) |
| :--- | :--- | :--- | :--- |
| **Primary Purpose** | Private mesh network connecting all your devices | Exposing `localhost` to the public internet (or webhooks) | Exposing private web/TCP services safely through Cloudflare's edge |
| **Default Visibility** | Private (only your tailnet) | Public URL (unless auth is added) | Public via Cloudflare domain (or protected by Cloudflare Access) |
| **Bidirectional Device Mesh** | Yes (PC ↔ EC2 ↔ DB ↔ Phone) | No (mainly tunnel local port to public URL) | No (mainly expose local service to Cloudflare edge) |
| **Public HTTPS Sharing** | Yes (via **Tailscale Funnel**) | Yes (core feature) | Yes (core feature) |
| **Requires Custom Domain** | No (`*.ts.net` provided automatically) | No (`*.ngrok-free.app` provided) | Yes (needs a domain on Cloudflare DNS for full use) |

### 1.12 What can developers build using Tailscale?

- **Zero-trust server management:** SSH into EC2 without opening port 22 to the world.
- **Private database access:** Connect Prisma ORM or MySQL Workbench on Windows directly to MySQL on EC2 without public exposure.
- **Private staging environments:** Host internal dashboards, Grafana, or admin panels accessible only to team members.
- **Cross-device testing:** Test a React/Vite app running on your Windows PC directly on your Android/iOS phone over Tailscale.
- **Multi-cloud / hybrid networks:** Connect AWS EC2 + home server + Docker containers as if they were on one local network.
- **CI/CD private deployments:** Let GitHub Actions temporarily join your tailnet to deploy code or run database migrations.

### 1.13 When should developers NOT use Tailscale?

- **Public consumer websites:** Do not require everyday website visitors (customers on Google/mobile) to install Tailscale to view your public e-commerce site or blog. Use Nginx + public DNS + HTTPS (or a CDN) for public users. (Tailscale Funnel is meant for sharing/testing/webhooks, not high-traffic production public websites.)
- **Ultra-high-throughput public APIs:** Public-facing production traffic should go through standard load balancers (AWS ALB, Cloudflare, Nginx).
- **When you need a consumer "privacy VPN" to hide your identity from websites:** Tailscale's Exit Node routes your traffic through *your own* server (like your EC2), not an anonymous third-party VPN provider. AWS knows you own that EC2 instance. (Note: Tailscale does offer a paid Mullvad VPN add-on for privacy exit nodes, but its core purpose is private networking.)

---

## 2. Tailscale Architecture and Internal Working

To use Tailscale like a senior engineer, you need to understand what happens under the hood.

### 2.1 Core Architectural Components

1. **WireGuard:**
   - WireGuard is a modern, super-fast, open-source VPN protocol built into the Linux kernel (and implemented in user-space on Windows/macOS).
   - It uses state-of-the-art cryptography (Noise protocol framework, ChaCha20-Poly1305, Curve25519) with a tiny codebase (~4,000 lines vs hundreds of thousands in OpenVPN).
   - **Why Tailscale uses it:** WireGuard is fast, battery-friendly, and extremely secure—but raw WireGuard requires manually sharing public keys and IP addresses. Tailscale automates all of that.

2. **Tailscale Client (`tailscaled` + `tailscale` CLI / GUI):**
   - **`tailscaled`** is the background system service (daemon) running on Windows and Ubuntu. It creates a virtual network adapter (named `Tailscale` on Windows, `tailscale0` on Linux) and manages WireGuard tunnels.
   - **`tailscale`** is the command-line tool (or system tray app on Windows) you use to talk to `tailscaled`.

3. **Tailnet:**
   - Short for **Tailscale Network**. It is your private, isolated network (for example, `example.gmail.com` or `my-org.github`).
   - Devices inside one tailnet can talk to each other (subject to ACLs/Grants). Devices in different tailnets cannot see each other unless explicitly shared.

4. **Coordination Server (`controlplane.tailscale.com`):**
   - Managed by Tailscale.
   - Acts like a **secure directory / phonebook**.
   - Responsibilities:
     - Verifies your identity (via Google, GitHub, Microsoft, etc.).
     - Stores each device's **public WireGuard key** and **current IP:port endpoints**.
     - Distributes **ACL / Grant rules** and **MagicDNS records** to your devices.
   - **Important:** Your **private WireGuard key NEVER leaves your device**. The coordination server never sees your private keys and cannot decrypt your traffic.

5. **Device Authentication & Key Exchange:**
   - When you run `tailscale up`, your device generates a **public/private WireGuard keypair** locally.
   - You log in via browser (OAuth/OIDC) or an **Auth Key**.
   - The coordination server verifies your identity, records your device's **public key**, and sends the list of other authorized devices (and their public keys) back to your device.

6. **Device Discovery & NAT Traversal:**
   - Most laptops and phones sit behind home routers using **NAT (Network Address Translation)**, which blocks unsolicited incoming connections.
   - Tailscale uses **STUN** (to discover your router's public IP and port) and **ICE / Disco** (a clever coordination protocol) so both devices send packets at the exact same moment—**punching a hole** through both firewalls to establish a direct peer-to-peer UDP connection.

7. **Direct Connections vs. DERP Relay Servers:**
   - **Direct connection (Best):** Traffic flows straight from Windows PC → Internet → Ubuntu EC2. Lowest latency, highest speed.
   - **DERP (Designated Encrypted Relay for Packets):** If a strict corporate firewall or symmetric NAT blocks direct UDP hole-punching, devices automatically fall back to a **DERP relay server** (operated globally by Tailscale over HTTPS/TCP port 443).
   - **Crucial security fact:** Even when traffic passes through a DERP server, it is still **end-to-end WireGuard encrypted**. The DERP server only sees encrypted packets and cannot read your data. Meanwhile, Tailscale keeps trying in the background to upgrade the connection back to a direct path.

8. **Tailscale IP Addresses (`100.64.0.0/10` and IPv6):**
   - Every device gets a stable **CGNAT IPv4 address** in the `100.64.0.0/10` range (from `100.64.0.1` to `100.127.255.254`), plus a unique **Tailscale IPv6 address** (`fd7a:115c:a1e0::/48`).
   - Why `100.64.0.0/10`? It is reserved by RFC 6598 for Carrier-Grade NAT, so it will almost never collide with your home Wi-Fi (`192.168.x.x`), office LAN (`10.x.x.x`), or Docker networks (`172.17.x.x`).

9. **MagicDNS & HTTPS Certificates:**
   - **MagicDNS** automatically maps device names (e.g., `ubuntu-api`) to their Tailscale IPs (`100.80.10.5`) so you don't have to memorize IP numbers.
   - **HTTPS Certificates:** Tailscale can automatically request real, browser-trusted **Let's Encrypt TLS certificates** for your `*.ts.net` device names.

### 2.2 Control Plane vs. Data Plane

Understanding this separation is key to trusting Tailscale:

| Plane | What It Handles | Where It Runs | Can Tailscale Read Your Data? |
| :--- | :--- | :--- | :--- |
| **Control Plane** | Login, device registry, public key distribution, ACL/Grant policies, MagicDNS list | Tailscale Coordination Server (`controlplane.tailscale.com`) | Only sees metadata (device names, public keys, IPs, who can talk to whom). |
| **Data Plane** | Your actual SSH sessions, MySQL queries, HTTP API calls, file transfers | **Directly between your devices** (WireGuard UDP) — or encrypted through DERP if NAT blocks direct | **No.** End-to-end encrypted with keys that never leave your devices. |

### 2.3 Complete Connection Walkthrough: Windows PC → Ubuntu EC2

Let's trace what happens internally when you type `ssh ubuntu@100.101.102.103` (or `ssh ubuntu@ec2-api`) on your Windows PC:

```mermaid
sequenceDiagram
    participant Win as Windows PC (100.70.1.5)
    participant Coord as Tailscale Coordination Server
    participant DERP as DERP Relay Server
    participant EC2 as Ubuntu EC2 (100.101.102.103)

    Note over Win,EC2: 1. Setup & Key Exchange (Control Plane)
    Win->>Coord: Authenticate & upload Windows Public Key + STUN IP:Port
    EC2->>Coord: Authenticate & upload EC2 Public Key + STUN IP:Port
    Coord-->>Win: Send EC2 Public Key, Endpoints, ACLs, MagicDNS
    Coord-->>EC2: Send Windows Public Key, Endpoints, ACLs, MagicDNS

    Note over Win,EC2: 2. Path Discovery & NAT Traversal
    Win->>DERP: Send initial encrypted packet (fallback ready immediately)
    DERP->>EC2: Forward encrypted packet
    Win-->>EC2: Send Disco probe (UDP hole punching)
    EC2-->>Win: Reply Disco probe (Direct path established!)

    Note over Win,EC2: 3. Direct Data Plane
    Win->>EC2: Direct WireGuard-encrypted SSH/MySQL/HTTP packets
    EC2->>Win: Direct WireGuard-encrypted response packets
```

1. **Instant Start:** Even before NAT traversal finishes (which takes milliseconds), Tailscale can send the first packet via the nearest DERP relay so your connection feels instant.
2. **Hole Punching:** Simultaneously, both devices exchange UDP Disco probes to open a direct path through your home router and AWS Security Group (outbound UDP).
3. **Direct Tunnel:** Once the direct UDP path succeeds, all traffic switches seamlessly to direct peer-to-peer WireGuard encryption.
4. **Does traffic go through Tailscale servers?**
   - **Normally: NO.** Traffic goes directly from your ISP to AWS EC2.
   - **Only when direct UDP is blocked:** Traffic passes through a Tailscale DERP server, still 100% encrypted end-to-end.

---

## 3. Networking Fundamentals Every Developer Must Understand

Before installing Tailscale, let's make sure every networking word in this guide makes 100% sense.

### 3.1 Public IP vs. Private IP

- **Public IP:** Like your home street address. Anyone on the global internet can try to reach it. Example: `54.210.12.88` (an AWS EC2 public IP).
- **Private IP:** Like an apartment number *inside* a building. Only devices inside the same local network (or VPN) can reach it.
  - Standard private IPv4 ranges (RFC 1918): `192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`.
  - **Tailscale private IPv4 range (CGNAT / RFC 6598):** `100.64.0.0/10` (e.g., `100.85.12.34`).

### 3.2 Static IP vs. Dynamic IP

- **Dynamic IP:** An IP address that changes over time (e.g., your home router gets a new public IP when you restart it, or an EC2 without an Elastic IP gets a new public IP when stopped and started).
- **Static IP:** An IP address that stays the same. **Tailscale gives every device a static Tailscale IP** (`100.x.x.x`) that stays the same even if you move your laptop from home Wi-Fi to a coffee shop or mobile hotspot!

### 3.3 LAN and WAN

- **LAN (Local Area Network):** Your local home or office Wi-Fi/Ethernet network (e.g., `192.168.1.0/24`).
- **WAN (Wide Area Network):** The broader internet connecting different LANs across cities and countries.

### 3.4 DNS and MagicDNS

- **DNS (Domain Name System):** The phonebook of the internet. It translates human-readable names (`google.com`) into IP addresses (`142.250.190.46`).
- **MagicDNS:** Tailscale's built-in private DNS. It automatically translates `ec2-backend` or `ec2-backend.tail1234.ts.net` into `100.101.102.103`—only for devices inside your tailnet.

### 3.5 Ports, TCP, and UDP

If an IP address is the **building**, a **port** (a number from `1` to `65535`) is the **specific door** for a specific app:
- **SSH:** Port `22`
- **HTTP:** Port `80`
- **HTTPS:** Port `443`
- **MySQL:** Port `3306`
- **Node.js / Express API (common dev port):** Port `3001` (or `3000`, `5000`, `8000`)
- **React (Vite dev server):** Port `5173`

- **TCP (Transmission Control Protocol):** Reliable, ordered delivery (checks that every packet arrived). Used by HTTP, HTTPS, SSH, MySQL.
- **UDP (User Datagram Protocol):** Fast, lightweight, no connection-handshake overhead. Used by **WireGuard** (Tailscale tunnels), DNS, video calls, and gaming.

### 3.6 HTTP, HTTPS, TLS Certificates, and Reverse Proxy

- **HTTP:** Plaintext web traffic (anyone on the network path could read it—unsafe on public networks).
- **HTTPS:** HTTP wrapped inside **TLS (Transport Layer Security)** encryption.
- **TLS Certificate:** A digital ID card proving a server really owns a domain name (e.g., `api.tail1234.ts.net`) and enabling HTTPS encryption.
- **Reverse Proxy (like Nginx or `tailscale serve`):** A traffic cop sitting in front of your app. For example, Nginx listens on port `443` (HTTPS), handles the TLS certificate, and forwards requests internally to your Node.js app on `localhost:3001`.

### 3.7 SSH (Secure Shell)

**SSH** is an encrypted command-line protocol that lets you log into a remote Linux server (like your Ubuntu EC2) and run terminal commands from your Windows PowerShell.

### 3.8 NAT and Port Forwarding

- **NAT (Network Address Translation):** Your home Wi-Fi router has **one** public IP from your ISP, yet your laptop (`192.168.1.10`), phone (`192.168.1.11`), and TV (`192.168.1.12`) all share it. The router translates between private LAN IPs and the single public IP.
- **Port Forwarding:** Manually telling your router: *"Send any incoming traffic on public port 5173 to `192.168.1.10:5173`."* **Why it's bad:** It exposes your PC to the internet, breaks on CGNAT/coffee-shop Wi-Fi, and is tedious. Tailscale eliminates the need for port forwarding.

### 3.9 Firewalls, Routing, Subnets, and CIDR Notation

- **Firewall:** A security guard that decides which traffic is allowed in or out (e.g., Windows Defender Firewall, Ubuntu `ufw`, AWS Security Groups).
- **Routing:** The set of rules telling a computer *which network interface* (Wi-Fi vs `tailscale0`) to send a packet through.
- **Subnet:** A smaller slice of a network (e.g., `192.168.1.0/24`).
- **CIDR Notation (e.g., `/24`, `/32`, `/10`):** A shorthand way to write a range of IP addresses:
  - `100.85.12.34/32` → **One exact IP address** (all 32 bits fixed).
  - `192.168.1.0/24` → **256 addresses** (`192.168.1.0` to `192.168.1.255`).
  - `100.64.0.0/10` → **Tailscale's entire CGNAT IPv4 pool** (~4.19 million addresses).

### 3.10 How All Your Developer Components Work Together

Imagine this real-world setup:
- **Your Windows 11 PC:** Home Wi-Fi IP `192.168.1.10` | Tailscale IP `100.70.1.5` | Running **React (Vite)** on port `5173`, **VS Code**, and **MySQL Workbench**.
- **Your Ubuntu EC2 Server:** AWS Private IP `172.31.10.20` | Tailscale IP `100.101.102.103` | Running **Node.js + Express + Prisma** on port `3001`, and **MySQL** on port `3306`.

```mermaid
flowchart LR
    subgraph Win["Windows 11 PC (Home Wi-Fi: 192.168.1.10)"]
        React["React / Vite (:5173)"]
        VSCode["VS Code / PowerShell"]
        MWB["MySQL Workbench"]
        WinTS["Tailscale (100.70.1.5)"]
    end

    subgraph EC2["Ubuntu AWS EC2"]
        EC2TS["Tailscale (100.101.102.103)"]
        Node["Node.js + Express + Prisma (:3001)"]
        MySQL["MySQL (:3306)"]
        SSH["SSH (:22)"]
    end

    WinTS <-->|"Encrypted WireGuard Tunnel (UDP)"| EC2TS
    VSCode -->|"SSH over Tailscale"| SSH
    MWB -->|"MySQL over Tailscale (:3306)"| MySQL
    React -->|"API calls (:3001)"| Node
    Node -->|"Prisma localhost:3306"| MySQL
```

Notice how clean and safe this is:
- AWS Security Group only needs to allow outbound traffic (and maybe HTTP/HTTPS `80/443` if you have a public website). **Ports `22` and `3306` do NOT need to be open to `0.0.0.0/0`!**
- Windows connects to `100.101.102.103:3001` for the API, `100.101.102.103:3306` for MySQL, and `100.101.102.103:22` for SSH.

---

## 4. Installation and Initial Configuration

### 4.1 Windows 10 / 11

#### Step 1: Download & Install
- **Option A (GUI Installer):** Download the official `.msi` / `.exe` installer from [https://tailscale.com/download/windows](https://tailscale.com/download/windows) and run it.
- **Option B (Windows PowerShell via `winget`):**
```powershell
winget install Tailscale.Tailscale
```

#### Step 2: Log In & Connect
1. Open **Tailscale** from the Start Menu (it appears as a small grid icon in your system tray near the clock).
2. Click the Tailscale tray icon → **Log in...**.
3. Your browser opens `login.tailscale.com`. Sign in with Google, GitHub, Microsoft, or Apple.
4. Click **Connect** to authorize your Windows PC into your tailnet.

#### Step 3: Connect, Disconnect, Find IP, and Check Status in PowerShell
Once installed, the `tailscale` CLI is available in PowerShell:

```powershell
# Check connection status and see all devices in your tailnet
tailscale status

# Find your Windows PC's Tailscale IPv4 address
tailscale ip -4

# Connect (if disconnected)
tailscale up

# Disconnect
tailscale down
```

**Expected `tailscale status` output:**
```text
100.70.1.5      win-dev-pc           you@github   windows -
100.101.102.103 ubuntu-ec2-api       you@github   linux   active; direct 54.210.12.88:41641, tx 1240 rx 980
```

#### Step 4: Enable Automatic Startup on Windows
Tailscale runs as a Windows service (`Tailscale`) that starts automatically when Windows boots. To verify in PowerShell (Run as Administrator):
```powershell
Get-Service Tailscale | Select-Object Name, Status, StartType
```
Expected `StartType`: `Automatic`. If you want Tailscale to connect even before a user logs into Windows (for example, on a Windows Server), enable **Unattended Mode** via the tray icon → **Preferences** → **Run unattended**.

---

### 4.2 Ubuntu Linux (e.g., AWS EC2 Ubuntu 22.04 / 24.04)

#### Step 1: Install Tailscale
SSH into your Ubuntu EC2 server and run the official one-line install script:
```bash
curl -fsSL https://tailscale.com/install.sh | sh
```
- `curl -fsSL`: Downloads the official install script securely (`-f` fail on HTTP errors, `-sS` silent except errors, `-L` follow redirects).
- `| sh`: Runs the script, which adds Tailscale's official `apt` repository, installs the `tailscale` package, and enables the `tailscaled` systemd service.

#### Step 2: Authenticate & Connect
```bash
sudo tailscale up
```
It will print a login URL:
```text
To authenticate, visit:

        https://login.tailscale.com/a/1a2b3c4d5e6f
```
Copy and paste that URL into your Windows browser, log in with the **exact same account** (e.g., the same GitHub or Google account), and click **Connect**.

> [!TIP]
> For automated servers or scripts, you can use an **Auth Key** instead of a browser URL:
> `sudo tailscale up --auth-key=tskey-auth-YOUR_KEY`

#### Step 3: Check IP, Status, Connect/Disconnect, and Auto-Start
```bash
# Find your Ubuntu server's Tailscale IPv4 address
tailscale ip -4

# Check connection status
tailscale status

# Disconnect temporarily (keeps credentials)
sudo tailscale down

# Reconnect
sudo tailscale up

# Verify automatic startup on boot (systemd)
sudo systemctl status tailscaled
sudo systemctl enable tailscaled
```

#### Step 4: Basic Connectivity Troubleshooting on Ubuntu
```bash
# Check UDP/NAT/DERP relay health
tailscale netcheck

# Ping your Windows PC over Tailscale
tailscale ping win-dev-pc
```

---

### 4.3 Other Operating Systems & Environments

| Platform | How to Install & Join the Same Tailnet |
| :--- | :--- |
| **macOS** | Download from Mac App Store or `https://tailscale.com/download/mac` (or `brew install --cask tailscale`). Log in with the same account. |
| **Other Linux (Debian, Fedora, Arch, Alpine)** | Run `curl -fsSL https://tailscale.com/install.sh | sh` (supports most major distros) and `sudo tailscale up`. |
| **Android** | Install **Tailscale** from Google Play Store, open app, tap **Sign in**, use the same account, and accept the Android VPN prompt. |
| **iOS (iPhone / iPad)** | Install **Tailscale** from Apple App Store, sign in with the same account, and allow adding the VPN configuration. |
| **Docker** | Run the official `tailscale/tailscale:latest` image with `TS_AUTHKEY` and `NET_ADMIN` / `NET_RAW` capabilities (covered in detail in Chapter 5.19 and Project 10). |

### 4.4 How All Devices Join the Same Tailnet

Your **tailnet** is tied to your **identity** (your email/organization domain or GitHub/Google account). As long as you log into Tailscale on Windows, Ubuntu EC2, Android, and macOS using the **same identity** (or invite team members into your organization's tailnet), every device automatically appears in the same private network in `https://login.tailscale.com/admin/machines`.

---

## 5. All Important Tailscale Features

### 5.1 Tailnets `[Verified Current]` `[Free & Paid]`

- **What it is:** Your private, isolated virtual network of devices and users.
- **Why it exists:** To group your machines and team members into one secure boundary separate from everyone else on Tailscale.
- **How it works:** When you first sign up, Tailscale creates a tailnet named after your organization/email (e.g., `myname.github`) and assigns a unique **Tailnet DNS name** (like `tail1a2b3.ts.net`).
- **When to use it:** Always—every Tailscale deployment lives inside a tailnet.
- **When NOT to use it:** If you need completely isolated environments for unrelated clients/companies, create separate tailnets rather than mixing everything in one.
- **Real-world developer example:** Your personal tailnet connects your Windows PC, home Raspberry Pi, and personal AWS EC2 test server. Your company tailnet connects your work laptop to staging and production servers.
- **Windows / Ubuntu Configuration:** Automatic when you run `tailscale up` and log in.
- **Commands:** `tailscale status` (shows your current tailnet peers).
- **Expected Result:** Only devices authenticated to your tailnet appear.
- **Common Errors:** Logging in with personal Gmail on Windows and GitHub on EC2 creates **two different tailnets**, so the devices cannot see each other. **Fix:** Log out (`tailscale logout`) on one and re-login with the matching account.
- **Security Considerations:** Enable **Device Approval** for team tailnets so unknown devices cannot join silently.

---

### 5.2 MagicDNS `[Verified Current]` `[Free & Paid]`

- **What it is:** Automatic private DNS inside your tailnet so you can reach devices by name (e.g., `ubuntu-ec2`) instead of IP (`100.101.102.103`).
- **Why it exists:** Memorizing `100.x.x.x` IPs for 10+ servers is error-prone.
- **How it works:** Tailscale runs a local DNS resolver at `100.100.100.100` on every connected device. When enabled in the Admin Console (**DNS** → **Enable MagicDNS**), queries for `ubuntu-ec2` or `ubuntu-ec2.tail1234.ts.net` resolve to its Tailscale IP.
- **When to use it:** Almost always—enabled by default on new tailnets.
- **When NOT to use it:** Only disable on a specific node (`--accept-dns=false`) if a custom Linux DNS setup (like Pi-hole or custom `systemd-resolved`) conflicts with `100.100.100.100`.
- **Real-world developer example:** In your Windows `.env` or SSH command, use `ssh ubuntu@ec2-api` or `http://ec2-api:3001/api` instead of hardcoding `100.101.102.103`.
- **Windows & Ubuntu Configuration:** Enabled globally in Admin Console → **DNS**. On clients, ensure DNS acceptance is on (default):
```powershell
# Windows: Test MagicDNS resolution
nslookup ubuntu-ec2
ping ubuntu-ec2
```
```bash
# Ubuntu: Ensure MagicDNS is accepted
sudo tailscale set --accept-dns=true
tailscale status
```
- **Expected Result:** `ping ubuntu-ec2` resolves to `100.101.102.103`.
- **Common Errors:** `Could not resolve hostname` if MagicDNS is turned off in Admin Console or `--accept-dns=false` is set.
- **Security Considerations:** MagicDNS names are only resolvable inside your tailnet (unless you explicitly enable Funnel).

---

### 5.3 Tailscale SSH `[Verified Current]` `[Free & Paid (Advanced features on Premium/Enterprise)]`

- **What it is:** Built-in SSH server inside Tailscale that authenticates SSH logins using your Tailscale identity instead of `.pem` or `id_ed25519` SSH key files.
- **Why it exists:** Managing, rotating, and securing SSH key files across developers and EC2 servers is hard and risky if a `.pem` file leaks.
- **How it works:** On Ubuntu, `tailscaled` intercepts port `22` on the `tailscale0` interface, checks your Tailscale ACLs/Grants, and logs you in if permitted. (Note: Tailscale SSH server is supported on **Linux**—not Windows—though Windows can act as the **client** connecting to Ubuntu.)
- **When to use it:** Connecting from Windows PowerShell / VS Code to Ubuntu EC2 without managing `.pem` keys.
- **When NOT to use it:** On Windows hosts as a server (Windows Tailscale cannot host Tailscale SSH), or if you require legacy SSH bastions that don't run Tailscale.
- **Real-world developer example:** SSH into your AWS EC2 from Windows without `-i my-key.pem`.
- **Ubuntu Configuration (Server):**
```bash
sudo tailscale up --ssh
# Or on an already running node:
sudo tailscale set --ssh=true
```
- **Windows Configuration (Client):**
```powershell
# Option 1: Using standard Windows OpenSSH over Tailscale
ssh ubuntu@ubuntu-ec2

# Option 2: Using Tailscale CLI wrapper
tailscale ssh ubuntu@ubuntu-ec2
```
- **Expected Result:** Instant shell prompt on `ubuntu-ec2` without password or `.pem` file (or a browser check prompt if your ACL uses `"action": "check"`).
- **Common Errors:** `Permission denied (tailscale)` → Your ACL/Grant policy does not have an `"ssh"` rule allowing your user to SSH as `ubuntu`. Add an `"ssh"` block in Admin Console → **Access Controls**.
- **Security Considerations:** Use `"action": "check"` in SSH ACLs for production servers so sensitive logins require fresh browser re-authentication. **Paid plan note:** Basic Tailscale SSH is free; session recording and advanced JIT/check controls have expanded capabilities on Premium/Enterprise.

---

### 5.4 Tailscale Serve `[Verified Current]` `[Free & Paid]`

- **What it is:** A built-in reverse proxy that exposes a local port (e.g., `localhost:3001`) or directory over **HTTPS** exclusively to **devices inside your tailnet**.
- **Why it exists:** Normally, `http://100.101.102.103:3001` is unencrypted HTTP (browsers complain about insecure contexts, cookies with `Secure` fail). Tailscale Serve gives your local app an automatic `https://device.tail1234.ts.net` URL with a valid TLS certificate—privately!
- **How it works:** `tailscaled` listens on port `443` on your Tailscale IP, fetches a Let's Encrypt certificate for your `.ts.net` name, and proxies requests to `127.0.0.1:3001`.
- **When to use it:** Sharing a local Node.js API, React app, or internal dashboard privately with HTTPS inside your tailnet.
- **When NOT to use it:** When people *outside* your tailnet (the public internet) need access—use **Tailscale Funnel** or Nginx for that.
- **Real-world developer example:** Expose your Express.js API running on `localhost:3001` on EC2 as `https://ec2-api.tail1234.ts.net` for your Windows React app.
- **Commands (Windows PowerShell & Ubuntu):**
```bash
# Run in foreground (Ctrl+C stops it)
tailscale serve 3001

# Run in background (persists across restarts)
tailscale serve --bg 3001

# Check active serve rules
tailscale serve status

# Stop serving port 3001
tailscale serve 3001 off
```
*(On Ubuntu, if not running as root, you may need `sudo tailscale serve ...` or set operator permissions with `sudo tailscale set --operator=$USER`.)*
- **Expected Result:** Visiting `https://ec2-api.tail1234.ts.net` from Windows loads your port `3001` app with a green HTTPS padlock!
- **Common Errors:** `Serve is not enabled on your tailnet` → Enable **HTTPS Certificates** in Admin Console → **DNS**.
- **Security Considerations:** Only members of your tailnet (permitted by ACLs/Grants) can reach a `tailscale serve` URL.

---

### 5.5 Tailscale Funnel `[Verified Current]` `[Free & Paid]`

- **What it is:** Exposes a local service (like `localhost:3001` or `localhost:5173`) to the **public internet** over HTTPS using your `.ts.net` domain.
- **Why it exists:** To test webhooks (Stripe, GitHub, Razorpay) or share a quick demo with a client without deploying to a server or buying a domain.
- **How it works:** Tailscale routes public internet traffic for `https://your-device.tail1234.ts.net` through a Tailscale Funnel ingress relay straight into your local machine's `tailscaled` proxy.
- **When to use it:** Webhook testing, temporary client demos, quick public testing from `localhost`.
- **When NOT to use it:** High-traffic production websites, or exposing sensitive databases/admin panels (Funnel is public to the whole world!).
- **Real-world developer example:** Receive GitHub or Stripe webhooks directly on your Windows PC running Express.js on port `3001`.
- **Prerequisites:** Enable **HTTPS Certificates** in Admin Console → **DNS**, and ensure your ACL/Grants include the `funnel` node attribute (Admin Console prompts you with a one-click link the first time you run it).
- **Commands (Windows & Ubuntu):**
```bash
# Expose local port 3001 publicly in the foreground
tailscale funnel 3001

# Expose in the background
tailscale funnel --bg 3001

# Check Funnel status and public URL
tailscale funnel status

# Turn off Funnel
tailscale funnel 3001 off
# Or reset all Funnel rules:
tailscale funnel reset
```
- **Expected Result:** Output prints `Available on the internet: https://win-dev-pc.tail1234.ts.net/`. Anyone in the world can open that URL.
- **Common Errors:** `Funnel is not available` → Enable MagicDNS + HTTPS in DNS settings and approve Funnel in Access Controls.
- **Security Considerations:** **Anyone on the internet can hit this URL!** Never Funnel a database port, admin dashboard without authentication, or unauthenticated debug endpoints. Turn it off (`tailscale funnel reset`) as soon as you finish testing.

---

### 5.6 Exit Nodes `[Verified Current]` `[Free & Paid (Mullvad add-on is Paid)]`

- **What it is:** Lets you route **all** of your device's internet traffic (including public websites like Google or `whatismyip.com`) through another device on your tailnet.
- **Why it exists:** Normally, Tailscale only handles traffic going to `100.x.x.x` (your tailnet). Public internet traffic still uses your local Wi-Fi. An Exit Node acts like a traditional full-tunnel VPN when you want one.
- **How it works:** You mark a machine (like your Ubuntu EC2) with `--advertise-exit-node`, approve it in the Admin Console, and select it on your Windows PC. All internet traffic from Windows is encrypted to EC2, then exits to the internet using EC2's IP.
- **When to use it:** On untrusted public coffee-shop Wi-Fi, or when you need your traffic to come from a specific AWS region/static IP (e.g., testing IP-restricted third-party APIs).
- **When NOT to use it:** All the time during normal coding—routing all YouTube/npm/Docker downloads through a small `t3.micro` EC2 will burn AWS bandwidth charges and add latency.
- **Real-world developer example:** A payment API only whitelists your EC2's Elastic IP. Turn on your EC2 Exit Node on Windows so your local Node.js test scripts appear to come from your EC2's IP!
- **Ubuntu Configuration (EC2 as Exit Node):**
```bash
# 1. Enable IP forwarding in Linux kernel
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf

# 2. Advertise as exit node
sudo tailscale up --advertise-exit-node
```
Then go to Admin Console → **Machines** → `...` on EC2 → **Edit route settings** → check **Use as exit node**.
- **Windows Configuration (Use Exit Node):**
  - GUI: Tray icon → **Exit Nodes** → select `ubuntu-ec2`.
  - PowerShell:
```powershell
tailscale up --exit-node=ubuntu-ec2
# Or with tailscale set:
tailscale set --exit-node=ubuntu-ec2
# Turn off exit node:
tailscale set --exit-node=
```
- **Expected Result:** Visiting `https://ifconfig.me` on Windows shows your EC2's public IP.
- **Common Errors:** Internet stops working when Exit Node is enabled → You forgot `net.ipv4.ip_forward = 1` on Ubuntu, or didn't approve the exit node in Admin Console.
- **Security Considerations:** Remember AWS charges for outbound data transfer from EC2. Turn off the Exit Node when you don't need it.

---

### 5.7 Subnet Routers `[Verified Current]` `[Free & Paid]`

- **What it is:** Lets a single Tailscale device act as a gateway to an entire physical or cloud network (like an AWS VPC `172.31.0.0/16` or home LAN `192.168.1.0/24`) containing devices that **cannot** install Tailscale.
- **Why it exists:** You might have an AWS RDS MySQL database, an IoT printer, or a legacy appliance where you cannot install the `tailscale` agent.
- **How it works:** Your Ubuntu EC2 (which *is* inside the AWS VPC) runs Tailscale and advertises `--advertise-routes=172.31.0.0/16`. Once approved, your Windows PC can reach `172.31.x.x` (like RDS) through the EC2.
- **When to use it:** Accessing AWS RDS, ElastiCache, or office LAN printers without installing Tailscale on them.
- **When NOT to use it:** If you *can* install Tailscale directly on the servers—direct Tailscale installation is faster and avoids a single-router bottleneck.
- **Ubuntu Configuration (EC2 Subnet Router):**
```bash
# Ensure IP forwarding is enabled (same sysctl command as Exit Nodes)
sudo tailscale up --advertise-routes=172.31.0.0/16
```
Approve the subnet route in Admin Console → **Machines** → **Edit route settings**.
- **Windows Configuration (Accept Routes):**
  - Windows accepts subnet routes by default (`--accept-routes=true`). On Linux clients, you must explicitly run `sudo tailscale up --accept-routes`.
- **Expected Result:** Windows can connect directly to private AWS VPC IPs like `172.31.45.10:3306`.
- **Common Errors:** Subnet overlaps with your home Wi-Fi (e.g., both are `192.168.1.0/24`). Avoid `192.168.1.0/24` in cloud VPCs; AWS defaults to `172.31.0.0/16` or `10.0.0.0/16`.
- **Security Considerations:** Restrict who can access subnet ranges using Grants/ACLs so developers don't accidentally reach production subnets they shouldn't touch.

---

### 5.8 ACLs (Access Control Lists) `[Verified Current — Legacy/Supported]` `[Free & Paid (Group limits apply)]`

- **What it is:** A JSON policy file in your Tailscale Admin Console that controls **who can talk to what** (and on which ports) inside your tailnet.
- **Why it exists:** By default, a new tailnet lets every device talk to every other device on all ports (`*:*`). In real teams or production, you want least-privilege rules.
- **How it works:** Edited in Admin Console → **Access Controls** (using HuJSON, which supports `//` comments). Uses `"action": "accept"`, `"src"`, and `"dst"` (`host:port`).
- **Status Note:** Tailscale still supports `"acls"`, but **Grants** (Chapter 5.9) is now the recommended modern syntax for new policies.
- **Example Legacy ACL:**
```jsonc
{
  "acls": [
    {
      "action": "accept",
      "src": ["autogroup:admin"],
      "dst": ["tag:backend:22,3001", "tag:db:3306"]
    }
  ]
}
```
- **Common Errors:** Removing the default `*:*` rule without adding a rule for your own user locks you out of your servers! Always test in the Admin Console policy preview/tests before saving.

---

### 5.9 Grants `[Verified Current — Recommended]` `[Free & Paid]`

- **What it is:** The modern, cleaner replacement for ACLs that unifies network access (`ip`), routing (`via`), and application-layer capabilities (`app`).
- **Why it exists:** Legacy ACLs jammed IPs and ports into one string (`"tag:db:3306"`) and couldn't express routing through App Connectors or Kubernetes RBAC impersonation.
- **How it works:** Configured under `"grants"` in Admin Console → **Access Controls**. Deny-by-default; no `"action": "accept"` needed.
- **When to use it:** All new tailnet access policies, App Connectors, and Kubernetes Operator setups.
- **Real-world developer example:** Allow developers to reach the Node.js API (`3001`) and SSH (`22`), and allow *only* the backend server (`tag:backend`) to reach MySQL (`3306`):
```jsonc
{
  "grants": [
    {
      "src": ["group:devs"],
      "dst": ["tag:backend"],
      "ip": ["tcp:22", "tcp:3001"]
    },
    {
      "src": ["tag:backend"],
      "dst": ["tag:db"],
      "ip": ["tcp:3306"]
    }
  ]
}
```
- **Plan Limits:** Personal (Free) allows up to **3 ACL groups**; Standard allows **10**; Premium allows **300**.

---

### 5.10 Device Authorization `[Verified Current]` `[Free & Paid]`

- **What it is:** The process of proving a device is allowed into your tailnet via user login (OAuth/OIDC) or a pre-generated Auth Key.
- **Why it exists:** Ensures random machines cannot join your private network even if they know your tailnet name.
- **How it works:** Every node has a **node key** with a default expiry (e.g., 180 days). When expired, the device must re-authenticate unless **Key Expiry is disabled** (common for servers).
- **Real-world developer example:** Disable key expiry on your Ubuntu EC2 server in Admin Console → **Machines** → `...` → **Disable key expiry**, so your production API doesn't disconnect after 6 months!
- **Security Considerations:** Keep key expiry enabled on developer laptops (Windows/Mac) so stolen/unused laptops automatically lose access.

---

### 5.11 Device Approval `[Verified Current]` `[Free & Paid]`

- **What it is:** A security toggle requiring an Admin to manually click **Approve** in the Admin Console before a newly logged-in device can join the tailnet.
- **Why it exists:** Even if a developer's GitHub/Google password is stolen, an attacker cannot silently add their own laptop to your company tailnet without admin approval.
- **How it works:** Enable in Admin Console → **Settings** → **Device management** → **Device approval**.
- **When to use it:** Any team or production tailnet.
- **Common Errors:** "Why isn't my new EC2 showing up as connected?" → Check Admin Console → **Machines** for a **"Needs approval"** badge.

---

### 5.12 Taildrop `[Verified Current]` `[Free & Paid]`

- **What it is:** Encrypted, peer-to-peer file sharing between your own devices on a tailnet (like Apple AirDrop, but across Windows, Linux, Android, iOS, and macOS).
- **Why it exists:** Sending `.env` files, database dumps, or screenshots from Windows to Ubuntu EC2 without uploading them to Google Drive or Slack.
- **How it works:** Uses Tailscale's PeerAPI over the encrypted WireGuard tunnel. **Note:** Taildrop only works between devices owned by the **same user** (not tagged servers or other users' devices).
- **When to use it:** Quick file transfers between your personal Windows PC, phone, and personal Ubuntu server.
- **When NOT to use it:** On tagged servers (`tag:server` has no single human owner, so Taildrop is disabled on tagged nodes—use `scp` or `sftp` instead).
- **Windows Configuration:** Right-click a file → **Send with Tailscale** (or use `tailscale file cp`).
- **Commands:**
```powershell
# Windows PowerShell: Send build.zip to ubuntu-ec2
tailscale file cp .\build.zip ubuntu-ec2:
```
```bash
# Ubuntu: Receive incoming Taildrop files into current directory
sudo tailscale file get .
```
- **Common Errors:** `cannot send to tagged node` → Remove the tag if it's a personal node, or use `scp` instead.

---

### 5.13 HTTPS Certificates `[Verified Current]` `[Free & Paid]`

- **What it is:** Automatic, free, browser-trusted TLS certificates issued by Let's Encrypt for your `<device>.<tailnet>.ts.net` domains.
- **Why it exists:** Browsers block or warn against self-signed certificates and plain HTTP for modern web APIs (Service Workers, clipboard, secure cookies).
- **How it works:** Enable **HTTPS Certificates** in Admin Console → **DNS**. Tailscale proves domain ownership via DNS-01 challenge automatically and delivers the certificate to your node.
- **Commands:**
```bash
# Fetch cert and private key for Nginx or Node.js on Ubuntu
sudo tailscale cert ubuntu-ec2.tail1234.ts.net
```
*(Or simply use `tailscale serve 3001`, which handles certificates automatically without manual renewal!)*
- **Security Considerations:** Domain names on Let's Encrypt are logged in public **Certificate Transparency (CT) logs**—so don't put secret project names in device hostnames if you enable HTTPS certs. (Only the hostname is in CT logs; your traffic and IP remain private.)

---

### 5.14 Device Sharing `[Verified Current]` `[Free & Paid]`

- **What it is:** Sharing a **single specific machine** (like one staging server) with an external developer or client who has their own Tailscale account, without letting them see the rest of your tailnet.
- **Why it exists:** You want a freelance frontend developer to test against your staging API on EC2 without inviting them into your entire company network.
- **How it works:** Admin Console → **Machines** → `...` → **Share...** → copy the invite link. They accept it in their own tailnet, and only that one machine appears in their list.
- **Security Considerations:** Shared-in users cannot use Subnet Routes or Exit Nodes unless explicitly configured, and you can revoke the share anytime with one click.

---

### 5.15 User Management `[Verified Current]` `[Free (up to 6 users) & Paid (unlimited users + SCIM)]`

- **What it is:** Inviting team members, assigning roles (Owner, Admin, Network Admin, IT Admin, Billing Admin, Auditor, Member), and managing user lifecycle.
- **Why it exists:** Teams need role separation—junior devs shouldn't be able to delete production ACLs.
- **Plan Differences:**
  - **Personal (Free):** Up to **6 users** (non-commercial).
  - **Standard / Premium:** Unlimited users (billed per active user), plus **SCIM** auto-provisioning from Okta/Entra ID/Google Workspace.
  - **Premium / Enterprise:** Granular admin roles (Auditor, Billing, IT Admin) and **User Approval**.

---

### 5.16 Tags and Tagged Devices `[Verified Current]` `[Free (50 tagged resources) & Paid]`

- **What it is:** Labels like `tag:backend`, `tag:db`, or `tag:ci` attached to servers and automated nodes instead of tying them to a human user.
- **Why it exists:** If a developer leaves the company and you delete their account, you do **not** want your production EC2 server to go offline! Tagged devices belong to the *organization/role*, not a person.
- **How it works:**
  1. Define who can assign tags under `"tagOwners"` in **Access Controls**:
     ```jsonc
     {
       "tagOwners": {
         "tag:backend": ["autogroup:admin"],
         "tag:db": ["autogroup:admin"]
       }
     }
     ```
  2. Apply the tag on Ubuntu EC2:
     ```bash
     sudo tailscale up --advertise-tags=tag:backend
     ```
  *(Or assign it directly in Admin Console → **Machines** → `...` → **Edit ACL tags**.)*
- **Important Behavior:** Tagged devices have **key expiry disabled** by default (when created with tags/auth-keys) and cannot use Taildrop.

---

### 5.17 App Connectors `[Verified Current]` `[Free & Paid]`

- **What it is:** Routes traffic for specific external SaaS apps or internal domains (like `*.internal.company.com` or `api.partner.com`) through designated Tailscale nodes so those requests appear to come from your connector's static IP.
- **Why it exists:** When a third-party API requires IP whitelisting, or you want centralized access to internal web apps without opening full subnet routing.
- **How it works:** Configured in Admin Console + **Grants** using `"via": ["tag:app-connector"]`, and running a node with `--advertise-connector`.

---

### 5.18 Kubernetes Integration `[Verified Current]` `[Free & Paid]`

- **What it is:** The official **Tailscale Kubernetes Operator** connects Kubernetes pods, Services, Ingresses, and the Kubernetes API server (`kubectl`) to your tailnet.
- **Why it exists:** Access private `kubectl` clusters and internal cluster services without exposing LoadBalancers to the public internet.
- **How it works:** Installed via Helm (`tailscale/tailscale-operator`). Uses **Grants** (`tailscale.com/cap/kubernetes`) to map Tailscale users/groups directly to Kubernetes RBAC impersonation groups.

---

### 5.19 Docker Integration `[Verified Current]` `[Free & Paid]`

- **What it is:** Running Tailscale inside Docker containers (usually as a **sidecar container**) so specific containers join your tailnet directly.
- **Why it exists:** Isolate a container's network so it has its own Tailscale IP and MagicDNS name (e.g., `staging-api.tail1234.ts.net`) without exposing ports to the Docker host.
- **How it works:** Use `tailscale/tailscale:latest` with `TS_AUTHKEY`, `TS_STATE_DIR`, `NET_ADMIN`/`NET_RAW`, and attach your app container via `network_mode: service:tailscale`. (Full working `docker-compose.yml` in Project 10.)

---

### 5.20 Tailscale API `[Verified Current]` `[Free & Paid]`

- **What it is:** A REST API (`https://api.tailscale.com/api/v2/...`) to automate device listing, deleting old nodes, generating auth keys, updating ACLs/Grants, and managing DNS.
- **Why it exists:** DevOps teams automate server provisioning (Terraform, GitHub Actions, custom Node.js scripts) rather than clicking in the Admin Console.
- **Authentication:** Use **OAuth Clients** (recommended, scoped permissions, doesn't expire with a user) or short-lived **API Access Tokens** (max 90 days).
- **Example (List devices via PowerShell):**
```powershell
$headers = @{ Authorization = "Bearer tskey-api-YOUR_TOKEN" }
Invoke-RestMethod -Uri "https://api.tailscale.com/api/v2/tailnet/-/devices" -Headers $headers
```

---

### 5.21 Access Logs and Network Monitoring `[Verified Current]` `[Configuration Logs: Free & Paid | Network Flow Logs: Premium/Enterprise]`

- **What it is:**
  - **Configuration Audit Logs (Free & Paid):** Records who logged in, who changed ACLs, who added/deleted devices.
  - **Network Flow Logs (`[Paid Plan Only]` — Premium & Enterprise):** Records metadata of connections (which node connected to which node, port, bytes transferred—never the encrypted payload) and can stream to AWS S3, Splunk, Datadog, etc.
- **When to use it:** Compliance, security auditing, and debugging unexpected traffic spikes.

---

### 5.22 Tailscale Clients and Network Configuration `[Verified Current]` `[Free & Paid]`

- **What it is:** Client-level settings controlled via `tailscale set` or `tailscale up`:
  - `--shields-up=true`: Blocks all *incoming* tailnet connections to your laptop while still letting you connect *out* (great on untrusted networks or if you only want one-way access).
  - `--accept-routes`: Whether to accept subnet routes advertised by other nodes.
  - `--accept-dns`: Whether to use Tailscale MagicDNS.
  - `--operator=$USER`: Lets a non-root Ubuntu user run `tailscale up/down/serve` without `sudo`.

---

## 6. Real-World Developer Projects

These 10 hands-on tutorials use your exact stack: **Windows 10/11, Ubuntu EC2, Node.js, Express.js, React (Vite), MySQL, Prisma ORM, PM2, Nginx, VS Code, and Docker**.

---

### Project 1: Windows PC to Ubuntu EC2 (Secure SSH)

**Goal:** Connect your local Windows 11 development PC to your AWS Ubuntu EC2 server over Tailscale without exposing SSH port `22` to the public internet.

#### Step 1: Install & Authenticate Tailscale on Both
- **Windows PowerShell:**
```powershell
winget install Tailscale.Tailscale
# Open Tailscale app, click Log in, sign in with your account
tailscale ip -4
# Example output: 100.70.1.5
```
- **Ubuntu EC2 (via your existing AWS EC2 SSH session):**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh
# Open the printed URL in your Windows browser and log in with the SAME account
tailscale ip -4
# Example output: 100.101.102.103
```
*(In Admin Console → **Machines**, rename your EC2 to `ec2-api` if desired, and click `...` → **Disable key expiry** so the server stays connected permanently.)*

#### Step 2: Test Connectivity from Windows PowerShell
```powershell
# Check that ec2-api appears in your tailnet
tailscale status

# Ping over Tailscale
tailscale ping ec2-api
```
Expected output:
```text
pong from ec2-api (100.101.102.103) via 54.210.12.88:41641 in 28ms
```

#### Step 3: Connect via SSH from Windows PowerShell
```powershell
# Option A: Using Tailscale SSH (no .pem key needed!)
ssh ubuntu@ec2-api

# Option B: Using Tailscale IP directly
ssh ubuntu@100.101.102.103
```

#### Step 4: Lock Down AWS Security Group (Optional but Recommended!)
Once you confirm `ssh ubuntu@ec2-api` works reliably:
1. Go to AWS EC2 Console → **Security Groups** → Inbound rules.
2. Delete the rule allowing `SSH (Port 22)` from `0.0.0.0/0` (or your home IP).
3. Keep Outbound rules allowing all traffic (`0.0.0.0/0`) so Tailscale can connect out.
*(Keep AWS EC2 Instance Connect or a backup console method in mind in case you ever stop `tailscaled`.)*

#### Troubleshooting SSH Errors
- `Connection refused`: On EC2, check `sudo systemctl status ssh` and `sudo tailscale set --ssh=true`.
- `Permission denied (tailscale)`: Check Admin Console → **Access Controls** has an `"ssh"` rule permitting your user to connect to `ubuntu`.

---

### Project 2: Secure MySQL Access from Windows to EC2

**Goal:** Connect **MySQL Workbench** and **Prisma ORM** on your Windows PC to a **MySQL 8** database on Ubuntu EC2 **without** opening MySQL port `3306` to the internet.

#### Step 1: Configure MySQL `bind-address` on Ubuntu EC2
By default, Ubuntu's MySQL only listens on `127.0.0.1` (localhost). Never set `bind-address = 0.0.0.0` unless your firewall strictly blocks public access! Instead, bind MySQL to `127.0.0.1` **and** your EC2's Tailscale IP (or bind `0.0.0.0` + strict UFW + closed AWS Security Group).

Binding explicitly to localhost + Tailscale IP in `/etc/mysql/mysql.conf.d/mysqld.cnf`:
```ini
[mysqld]
# Listen only on localhost (for EC2 Node.js) and Tailscale IP (for your Windows PC)
bind-address = 127.0.0.1,100.101.102.103
```
*(Note: MySQL 8.0.13+ supports comma-separated `bind-address` values. If `tailscale0` starts after `mysql` on reboot, MySQL might fail to bind the Tailscale IP unless you bind `0.0.0.0` and block port `3306` on non-Tailscale interfaces with UFW.)*

**Even More Reliable Approach (Works on Every Reboot):**
1. Keep `bind-address = 0.0.0.0` in `/etc/mysql/mysql.conf.d/mysqld.cnf`.
2. Restart MySQL: `sudo systemctl restart mysql`.
3. **Lock down Ubuntu Firewall (UFW)** so port `3306` is ONLY reachable via `tailscale0`:
```bash
sudo ufw allow in on tailscale0 to any port 3306 proto tcp
sudo ufw deny 3306/tcp
sudo ufw status
```
4. **AWS Security Group:** Ensure port `3306` is **NOT** in your EC2 Inbound rules at all!

#### Step 2: Create a MySQL User for Tailscale Subnet
Log into MySQL on EC2 (`sudo mysql`) and create a user restricted to Tailscale's `100.64.0.0/10` range (netmask `255.192.0.0`):
```sql
CREATE USER 'devuser'@'100.64.0.0/255.192.0.0' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON myapp_db.* TO 'devuser'@'100.64.0.0/255.192.0.0';
FLUSH PRIVILEGES;
```

#### Step 3: Connect from Windows MySQL Workbench
- **Connection Method:** Standard (TCP/IP)
- **Hostname:** `ec2-api` (or `100.101.102.103`)
- **Port:** `3306`
- **Username:** `devuser`
- **Password:** `StrongPassword123!`

#### Step 4: Connect Prisma ORM from Windows
In your Windows project's `.env` file:
```env
DATABASE_URL="mysql://devuser:StrongPassword123!@ec2-api:3306/myapp_db"
```
Run in PowerShell:
```powershell
npx prisma db pull
npx prisma studio
```
You are now running Prisma migrations and Studio from Windows against your EC2 database over an encrypted WireGuard tunnel!

---

### Project 3: Private Node.js / Express.js Backend on EC2

**Goal:** Run an Express.js REST API on Ubuntu EC2 (`port 3001`) managed by PM2, and call `http://100.101.102.103:3001/api/health` (or `http://ec2-api:3001/api/health`) privately from Postman/React on Windows.

#### Step 1: Express Server Binding on Ubuntu EC2
In `server.js`:
```javascript
const express = require('express');
const app = express();
app.use(express.json());

app.get('/api/health', (req, res) => {
  res.json({ ok: true, server: 'ec2-api', time: new Date().toISOString() });
});

const PORT = 3001;
// Bind to 0.0.0.0 (or your Tailscale IP 100.101.102.103) so Tailscale traffic can reach it.
// Do NOT bind only to '127.0.0.1' if you want direct Tailscale IP access without Tailscale Serve.
app.listen(PORT, '0.0.0.0', () => {
  console.log(`API running on port ${PORT}`);
});
```

#### Step 2: Run with PM2 & Secure Firewall
```bash
pm2 start server.js --name my-api
pm2 save

# Allow port 3001 ONLY on tailscale0 interface
sudo ufw allow in on tailscale0 to any port 3001 proto tcp
```
*(Keep port `3001` closed in AWS Security Groups!)*

#### Step 3: Test from Windows PowerShell & Postman
```powershell
Invoke-RestMethod -Uri "http://ec2-api:3001/api/health"
```
Expected output:
```text
ok   server  time
--   ------  ----
True ec2-api 2026-12-11T11:45:00.000Z
```
*(Remember: even over a private Tailscale network, still use JWT/API-key authentication in your Express routes as good defense-in-depth!)*

---

### Project 4: React (Vite) Dev Server on Windows Accessed from Another Device

**Goal:** Run React (`npm run dev` on port `5173`) on your Windows 11 PC and open it on your Android/iOS phone or Ubuntu server over Tailscale.

#### Step 1: Configure Vite Host
By default, Vite only listens on `localhost` (`127.0.0.1`), so other Tailscale devices cannot reach it. Update `vite.config.js`:
```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    host: true, // Listens on all interfaces, including Tailscale IP (100.70.1.5)
    port: 5173,
  },
});
```
Or pass `--host` on the command line in PowerShell:
```powershell
npm run dev -- --host
```

#### Step 2: Allow Port 5173 in Windows Firewall (If Prompted)
If Windows Firewall blocks incoming connections on port `5173`, allow it for the Tailscale/Private profile or run in Admin PowerShell:
```powershell
New-NetFirewallRule -DisplayName "Vite Dev 5173" -Direction Inbound -Protocol TCP -LocalPort 5173 -Action Allow
```

#### Step 3: Open on Your Phone or Another PC
Find your Windows Tailscale IP (`tailscale ip -4` → `100.70.1.5`) or MagicDNS name (`win-dev-pc`).
On your phone (connected to Tailscale), open Chrome/Safari and visit:
`http://win-dev-pc:5173` (or `http://100.70.1.5:5173`).

---

### Project 5: Remote Development Using VS Code Remote - SSH

**Goal:** Edit, debug, and run code directly on your Ubuntu EC2 from VS Code on Windows over Tailscale.

#### Step 1: Install the Extension
In VS Code on Windows, install **Remote - SSH** (by Microsoft, `ms-vscode-remote.remote-ssh`).

#### Step 2: Configure SSH Host (`C:\Users\<YourUser>\.ssh\config`)
```sshconfig
Host ec2-api
    HostName ec2-api
    User ubuntu
```
*(Because Tailscale SSH is enabled on `ec2-api` and MagicDNS is active, you don't even need an `IdentityFile` `.pem` line!)*

#### Step 3: Connect in VS Code
1. Press `Ctrl+Shift+P` → **Remote-SSH: Connect to Host...** → select `ec2-api`.
2. Choose **Linux** if prompted for the remote OS.
3. Open your project folder (e.g., `/home/ubuntu/my-api`).

#### Troubleshooting VS Code Remote-SSH
- **Timeout / "Could not establish connection":** Verify `tailscale ping ec2-api` works in PowerShell first.
- **EC2 freezes when opening VS Code:** `t2.micro` / `t3.micro` (1 GB RAM) can run out of memory when VS Code Server starts. Add a 2 GB swap file on Ubuntu (`sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`).

---

### Project 6: Private File Transfer (SCP, SFTP, and Taildrop)

Compare the three ways to move files between Windows and Ubuntu EC2 over Tailscale:

| Method | Best For | Works on Tagged Servers? | Command Example (from Windows PowerShell) |
| :--- | :--- | :--- | :--- |
| **SCP** | Automated scripts, single files/folders | Yes | `scp .\dist.zip ubuntu@ec2-api:/home/ubuntu/` |
| **SFTP** | Interactive browsing, drag-and-drop (FileZilla / WinSCP) | Yes | `sftp ubuntu@ec2-api` (or FileZilla: Host `sftp://ec2-api`, Port `22`) |
| **Taildrop** | Quick personal sharing between your own devices | No (personal nodes only) | `tailscale file cp .\notes.txt ec2-api:` (then `sudo tailscale file get .` on EC2) |

---

### Project 7: Public Access to `localhost` (Tailscale Funnel vs ngrok & Cloudflare Tunnel)

**Goal:** Temporarily expose your local Express.js webhook receiver (`localhost:3001`) on Windows to the public internet over HTTPS.

#### Step 1: Start Your Local Express Server on Windows
```powershell
node server.js
# Listening on http://localhost:3001
```

#### Step 2: Expose Publicly with Tailscale Funnel
```powershell
tailscale funnel 3001
```
**Expected Output:**
```text
Available on the internet:

https://win-dev-pc.tail1234.ts.net/
|-- proxy http://127.0.0.1:3001

Press Ctrl+C to exit.
```
Now Stripe, GitHub, or any client can send requests to `https://win-dev-pc.tail1234.ts.net/webhook`.

#### Step 3: Turn Off When Done
Press `Ctrl+C` (or if you used `--bg`, run `tailscale funnel 3001 off`).

**When to choose Funnel vs. ngrok vs. Cloudflare Tunnel:**
- **Tailscale Funnel:** Best if you already use Tailscale and want zero extra tools installed.
- **ngrok:** Best if you need a built-in HTTP request inspector & replay UI (`127.0.0.1:4040`).
- **Cloudflare Tunnel:** Best if you want to attach a custom production domain (`api.yourdomain.com`) with Cloudflare WAF/DDoS protection.

---

### Project 8: Private HTTPS Application (`tailscale serve` + MagicDNS)

**Goal:** Access your EC2 Node.js API (`localhost:3001`) from Windows over **trusted HTTPS** (`https://ec2-api.tail1234.ts.net`) without Nginx or manual Certbot setup—privately inside your tailnet only.

#### Step 1: Enable HTTPS Certificates in Admin Console
Go to Admin Console → **DNS** → Enable **MagicDNS** and **HTTPS Certificates**.

#### Step 2: Run `tailscale serve` on Ubuntu EC2
```bash
sudo tailscale serve --bg 3001
sudo tailscale serve status
```
**Expected Output:**
```text
https://ec2-api.tail1234.ts.net (tailnet only)
|-- / proxy http://127.0.0.1:3001
```

#### Step 3: Test from Windows
Open `https://ec2-api.tail1234.ts.net/api/health` in Chrome/Edge or PowerShell. You get a valid Let's Encrypt TLS certificate, and **no one outside your tailnet** can reach it! (Even better: your Node.js app can now bind strictly to `127.0.0.1:3001`!)

---

### Project 9: Multiple EC2 Servers (Micro-Segmented Architecture)

**Goal:** Connect a Windows Dev PC, a Backend EC2 (`tag:backend`), a Database EC2 (`tag:db`), and a Monitoring EC2 (`tag:monitoring`) with strict least-privilege rules.

```mermaid
flowchart LR
    Dev["Windows Dev PC (group:devs)"]
    BE["Backend EC2 (tag:backend :3001)"]
    DB["Database EC2 (tag:db :3306)"]
    Mon["Monitoring EC2 (tag:monitoring :3000)"]

    Dev -->|"TCP 22, 3001"| BE
    Dev -->|"TCP 22, 3000"| Mon
    BE -->|"TCP 3306 (MySQL)"| DB
    Mon -->|"TCP 9100 (Metrics)"| BE
    Mon -->|"TCP 9100 (Metrics)"| DB
```

#### Grants Policy in Admin Console → Access Controls
```jsonc
{
  "tagOwners": {
    "tag:backend": ["autogroup:admin"],
    "tag:db": ["autogroup:admin"],
    "tag:monitoring": ["autogroup:admin"]
  },
  "groups": {
    "group:devs": ["you@github"]
  },
  "grants": [
    // Devs can SSH & test API on Backend, and view Monitoring dashboard
    { "src": ["group:devs"], "dst": ["tag:backend"], "ip": ["tcp:22", "tcp:3001"] },
    { "src": ["group:devs"], "dst": ["tag:monitoring"], "ip": ["tcp:22", "tcp:3000"] },

    // ONLY Backend can talk to MySQL on Database EC2
    { "src": ["tag:backend"], "dst": ["tag:db"], "ip": ["tcp:3306"] },

    // Monitoring scrapes Node Exporter (9100) from Backend & DB
    { "src": ["tag:monitoring"], "dst": ["tag:backend", "tag:db"], "ip": ["tcp:9100"] }
  ]
}
```
Notice that **a compromised Monitoring server cannot connect to MySQL port `3306`**, and **Backend cannot SSH into Database**.

---

### Project 10: Docker and Tailscale (Sidecar Pattern)

**Goal:** Give an Nginx/Node.js Docker container its own private Tailscale identity (`docker-web.tail1234.ts.net`) without mapping any ports to the host machine.

```mermaid
flowchart LR
    Win["Windows PC (100.70.1.5)"] <-->|"WireGuard Tunnel"| TS["Docker: tailscale-sidecar"]
    TS <-->|"Shared Network Namespace (localhost)"| App["Docker: web-app (Node/Nginx :80)"]
```

#### `docker-compose.yml`
```yaml
services:
  tailscale:
    image: tailscale/tailscale:latest
    container_name: tailscale-sidecar
    hostname: docker-web
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_EXTRA_ARGS=--advertise-tags=tag:backend
    volumes:
      - tailscale-state:/var/lib/tailscale
    cap_add:
      - NET_ADMIN
      - NET_RAW
    restart: unless-stopped

  web:
    image: nginx:latest
    container_name: web-app
    depends_on:
      - tailscale
    # Shares the Tailscale container's network stack; NO host ports exposed!
    network_mode: service:tailscale
    restart: unless-stopped

volumes:
  tailscale-state:
```

#### Run & Verify
```bash
# Create .env with TS_AUTHKEY=tskey-auth-...
docker compose up -d
docker exec tailscale-sidecar tailscale status
```
**Security Note:** Never commit `TS_AUTHKEY` to Git! Store it in `.env` (listed in `.gitignore`) or use Docker secrets/OAuth clients.

---

## 7. Tailscale Commands Master Reference

### 7.1 Core Tailscale CLI Commands

| Command | What It Does | When to Use | Where to Run |
| :--- | :--- | :--- | :--- |
| `tailscale status` | Lists all peers, IPs, OS, and direct vs DERP relay status | Check if devices are online and how they connect | Windows PS / Ubuntu |
| `tailscale ip -4` | Prints this device's Tailscale IPv4 (`100.x.x.x`) | Quick IP lookup for scripts or configs | Windows PS / Ubuntu |
| `tailscale ip -6` | Prints this device's Tailscale IPv6 (`fd7a:...`) | IPv6 troubleshooting | Windows PS / Ubuntu |
| `tailscale ip <name>` | Looks up another device's Tailscale IP | Resolve a peer's IP from CLI | Windows PS / Ubuntu |
| `tailscale ping <peer>` | Tests connectivity & shows if path is direct or DERP | Verify latency and NAT traversal | Windows PS / Ubuntu |
| `tailscale up [flags]` | Connects to tailnet and applies flags | Initial login or applying major flags | Windows PS / Ubuntu (`sudo`) |
| `tailscale down` | Disconnects from tailnet (keeps login) | Temporarily pause Tailscale | Windows PS / Ubuntu (`sudo`) |
| `tailscale logout` | Disconnects and deletes local node credentials | Switching accounts or retiring a server | Windows PS / Ubuntu (`sudo`) |
| `tailscale netcheck` | Tests UDP, STUN, NAT type, and latency to all DERP regions | Diagnose slow/relayed connections | Windows PS / Ubuntu |
| `tailscale version` | Prints Tailscale client & daemon versions | Check if an upgrade is needed | Windows PS / Ubuntu |
| `tailscale set [flags]` | Updates individual settings without re-passing all `up` flags | Toggle `--ssh`, `--exit-node`, `--shields-up` | Windows PS / Ubuntu (`sudo`) |
| `tailscale ssh <user@host>` | Opens an SSH session via Tailscale SSH | Connect to Ubuntu servers from CLI | Windows PS / Ubuntu |
| `tailscale serve <target>` | Exposes local port/dir over HTTPS **inside tailnet** | Private HTTPS for dev/staging | Windows PS / Ubuntu (`sudo`) |
| `tailscale funnel <target>` | Exposes local port/dir over HTTPS **to public internet** | Webhooks and quick public demos | Windows PS / Ubuntu (`sudo`) |
| `tailscale file cp <file> <peer>:` | Sends a file via Taildrop | Quick personal file transfer | Windows PS / Ubuntu |

#### Example `tailscale netcheck` Output
```text
Report:
        * Time: 2026-12-11T11:50:00Z
        * UDP: true
        * IPv4: yes, 203.0.113.45:51820
        * IPv6: no, but OS has support
        * MappingVariesByDestIP: false
        * PortMapping:
        * Nearest DERP: Mumbai
        * DERP latency:
                - bom: 18.4ms  (Mumbai)
                - sin: 62.1ms  (Singapore)
```
*(Key line: `UDP: true` and `MappingVariesByDestIP: false` means direct peer-to-peer connections will work easily!)*

### 7.2 Essential Companion Diagnostic Commands

**Windows PowerShell:**
```powershell
# Test TCP port reachability (e.g., MySQL 3306 or Node 3001)
Test-NetConnection -ComputerName ec2-api -Port 3306

# Check DNS resolution
Resolve-DnsName ec2-api

# Check local Windows listening ports
Get-NetTCPConnection -State Listen | Select-Object LocalAddress, LocalPort
```

**Ubuntu Linux:**
```bash
# Check which ports are listening and on which IP (127.0.0.1 vs 0.0.0.0 vs 100.x.x.x)
sudo ss -tulpn

# Check Ubuntu firewall rules
sudo ufw status verbose

# Check Tailscale daemon logs
sudo journalctl -u tailscaled -n 50 --no-pager
```

---

## 8. DNS and Domain Explanation

### 8.1 What is the `.ts.net` Domain & Tailnet DNS Name?
Every tailnet receives a unique random-word or hex **Tailnet DNS name** (e.g., `tail1a2b3.ts.net` or `yak-orca.ts.net`), managed by Tailscale under the `ts.net` domain.

### 8.2 How Device Names Are Created and Resolved
When you add a machine named `ec2-api`:
- **Short MagicDNS name:** `ec2-api`
- **Full Tailnet FQDN:** `ec2-api.tail1a2b3.ts.net`

When MagicDNS is enabled, Tailscale's local resolver (`100.100.100.100`) intercepts DNS queries for `*.ts.net` (and short device names) and returns the device's `100.x.x.x` IPv4 (and `fd7a:...` IPv6) address.

### 8.3 Split DNS
**Split DNS** lets you send DNS queries for *specific internal domains* (e.g., `corp.internal`) to a private DNS server (like `10.0.0.2` inside AWS VPC via a Subnet Router), while all normal internet DNS (`google.com`, `github.com`) continues using your normal ISP/Cloudflare DNS. Configure it in Admin Console → **DNS** → **Nameservers** → **Add nameserver** → **Restrict to domain (Split DNS)**.

### 8.4 Custom Domains, Nginx, and `.ts.net` Public Accessibility
- **Is `.ts.net` publicly accessible?**
  - **By default: NO.** Even though public DNS can sometimes resolve `.ts.net` records to `100.x.x.x` (when HTTPS certs are enabled), `100.64.0.0/10` is a private CGNAT IP—people outside your tailnet **cannot** route to it.
  - **Exception:** If you explicitly turn on **Tailscale Funnel** on a machine, public DNS points that specific hostname to Tailscale's public Funnel relay, making that port reachable from the internet.
- **Can I use my own domain (e.g., `admin.myapp.com`)?**
  - Yes! Point an `A` record in your DNS provider (Cloudflare/Route53) to your server's Tailscale IP (`100.101.102.103`), and run Nginx on that EC2 listening on `100.101.102.103:443`. Only devices connected to your tailnet will be able to reach `https://admin.myapp.com`.
- **Can I use Tailscale alongside my existing public domain & Nginx?**
  - **Yes—this is a classic production setup!** Public users visit `https://myapp.com` via Nginx on ports `80/443`. Meanwhile, your SSH (`22`), MySQL (`3306`), and internal admin panel (`8080`) are accessible *only* over Tailscale.

### 8.5 Serve vs. Funnel Summary
| Feature | `tailscale serve` | `tailscale funnel` |
| :--- | :--- | :--- |
| **Who can access it?** | Only devices in your tailnet (subject to ACLs/Grants) | Anyone on the public internet |
| **HTTPS Certificate** | Automatic Let's Encrypt (`*.ts.net`) | Automatic Let's Encrypt (`*.ts.net`) |
| **Use case** | Private APIs, staging dashboards, internal tools | Webhooks, quick public demos |

---

## 9. Security and Professional Best Practices

1. **Identity-Based Access:** Tailscale ties network access to SSO identity (Google/GitHub/Microsoft/Okta) + device cryptographic keys, not fragile IP allowlists.
2. **Device Approval:** Enable **Device approval** in Admin Console for team/production tailnets so stolen credentials alone cannot add a rogue device.
3. **Grants & Least Privilege:** Replace the default `"*"` allow-all rule with explicit **Grants** (e.g., devs can reach `tag:backend:3001`, only `tag:backend` can reach `tag:db:3306`).
4. **SSH Security:** Use **Tailscale SSH** with `"action": "check"` on production servers so SSH requires fresh browser authentication. Close public port `22` in AWS Security Groups.
5. **Database Security:** **Never** expose MySQL (`3306`) or Redis (`6379`) to `0.0.0.0/0` in AWS Security Groups. Bind to `127.0.0.1` or restrict with `ufw allow in on tailscale0 to any port 3306`.
6. **Tags for Servers, Key Expiry for Laptops:** Tag all servers (`tag:backend`, `tag:db`) and disable key expiry on them; keep key expiry enabled (e.g., 90–180 days) on developer laptops.
7. **Authentication Keys (`tskey-auth-...`):** Use **single-use** and **ephemeral** keys for CI/CD (or better, **OAuth Clients** / **Workload Identity Federation**). Never commit auth keys to Git!
8. **If a Device Is Compromised (Lost/Stolen Laptop):** Immediately go to Admin Console → **Machines** → **Remove** (deletes its keys from the coordination server so peers reject it within seconds) and revoke the user's SSO session.
9. **What Tailscale Does NOT Protect Against:**
   - **Application vulnerabilities:** SQL injection, XSS, or weak Express.js auth inside your app.
   - **Malware already running on a trusted device:** If a laptop has malware, that malware can talk to whatever the laptop's Tailscale ACLs allow.
   - **Unsecured public Funnel endpoints:** Anything exposed via `tailscale funnel` is open to the internet.

### Production Developer Security Checklist
- [ ] AWS Security Groups close ports `22`, `3306`, `6379`, and internal dev ports to `0.0.0.0/0`.
- [ ] Ubuntu `ufw` allows sensitive ports only on `tailscale0`.
- [ ] Production servers use **Tags** (`tag:prod-api`, `tag:prod-db`), not personal user ownership.
- [ ] Default "allow all" ACL/Grant rule is replaced with least-privilege Grants.
- [ ] **Device Approval** is enabled for team tailnets.
- [ ] **Tailscale Funnel** is turned off (`tailscale funnel reset`) when not actively testing webhooks.
- [ ] No `TS_AUTHKEY` or API tokens are committed in `.env` or Git history.

---

## 10. Pricing and Limitations

*(Verified against `tailscale.com/pricing` as of December 2026. Note: Older plan names like "Starter" were renamed to **Standard**, and "Personal Plus" was folded into the free **Personal** plan.)*

| Plan | Price | Commercial Use? | User Limit | Device / Resource Limits | Key Features & Restrictions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Personal** | **$0 / Free forever** | **No** (Non-commercial / personal use only) | Up to **6 users** | **Unlimited** user devices; **50** tagged resources; 1,000 ephemeral mins/mo | Core mesh VPN, MagicDNS, HTTPS, Serve, Funnel, Tailscale SSH, Exit Nodes, Subnet Routers, up to **3 ACL groups**. |
| **Standard** | **$8 / active user / month** | **Yes** | **Unlimited** users | **Unlimited** user devices; 50 tagged resources included (+$1/mo each extra); 1,000 ephemeral mins/mo | Everything in Personal + commercial use, **SCIM** provisioning, MDM config, up to **10 ACL groups**, standard support. |
| **Premium** | **$18 / active user / month** | **Yes** | **Unlimited** users | **Unlimited** user devices; 50 tagged resources included (+add-ons); 10,000 ephemeral mins/mo | Everything in Standard + up to **300 ACL groups**, **Network Flow Logs**, log streaming, **MagicRoute**, JIT/advanced Tailscale SSH, EDR/XDR device posture, priority support. |
| **Enterprise** | **Custom** | **Yes** | **Custom / Unlimited** | Custom | Tailnet Lock, custom SLAs, PAM, multi-tailnet management, dedicated support. |

> [!IMPORTANT]
> **Commercial Usage Rule:** If you are using Tailscale for a business, client work, or a company team, you must use **Standard**, **Premium**, or **Enterprise**—the Free Personal plan is strictly for non-commercial personal use.

---

## 11. Troubleshooting Master Guide

| Issue | Symptoms | Possible Reason | Diagnostic Command | Solution & Verification |
| :--- | :--- | :--- | :--- | :--- |
| **Tailscale not connecting** | `tailscale status` says `Logged out` or hangs | Service stopped or auth needed | `sudo systemctl status tailscaled` (Ubuntu) / `Get-Service Tailscale` (Win) | Start service, then run `sudo tailscale up`. Verify with `tailscale status`. |
| **Device not in Admin Console** | Login succeeded, but peer missing | Logged into different account (e.g., Gmail vs GitHub) or Device Approval pending | `tailscale status` | Check Admin Console → **Machines** for "Needs approval", or `tailscale logout` and log into the same tailnet. |
| **MagicDNS not resolving** | `ping ec2-api` fails, `100.x.x.x` works | MagicDNS disabled or `--accept-dns=false` | `nslookup ec2-api` | Enable MagicDNS in Admin Console → **DNS**; run `sudo tailscale set --accept-dns=true`. |
| **SSH connection refused** | `ssh ubuntu@ec2-api` → `Connection refused` | `sshd` not running and `--ssh` not enabled | `sudo systemctl status ssh` | Run `sudo tailscale set --ssh=true` (or `sudo systemctl start ssh`). Verify with `ssh ubuntu@ec2-api`. |
| **Connection timed out** | `ping` or `curl` hangs forever | Wrong IP, device offline, or firewall blocking | `tailscale ping ec2-api` | If `tailscale ping` fails, bring device online. If `tailscale ping` works, check `ufw`/Windows Firewall. |
| **Cannot access MySQL** | Workbench/Prisma times out or access denied | MySQL bound to `127.0.0.1`, UFW blocks `3306`, or MySQL user host is `'localhost'` | `sudo ss -tulpn \| grep 3306` | Bind MySQL to `0.0.0.0`, `sudo ufw allow in on tailscale0 to any port 3306`, create `'user'@'100.64.0.0/255.192.0.0'`. Test with `Test-NetConnection ec2-api -Port 3306`. |
| **Cannot access Node.js API** | `http://ec2-api:3001` fails | Express bound to `127.0.0.1` instead of `0.0.0.0` | `sudo ss -tulpn \| grep 3001` | Use `app.listen(3001, '0.0.0.0')` (or use `tailscale serve 3001`). Test with `Invoke-RestMethod http://ec2-api:3001/api/health`. |
| **Windows Firewall blocking** | Ubuntu cannot ping/reach Windows Vite `:5173` | Windows Firewall treats Tailscale as Public network | `Get-NetConnectionProfile` | Allow port in Windows Firewall (`New-NetFirewallRule`) or allow Tailscale subnet `100.64.0.0/10`. |
| **Ubuntu Firewall (`ufw`) blocking** | Traffic reaches EC2 but app doesn't respond | `ufw` drops incoming `tailscale0` traffic | `sudo ufw status verbose` | Run `sudo ufw allow in on tailscale0` (or per-port rules). |
| **DERP relay used / slow** | `tailscale status` shows `relay "bom"` instead of `direct` | Symmetric NAT / strict corporate firewall blocking UDP | `tailscale netcheck` | Check if `UDP: true` and `MappingVariesByDestIP: false`. Allow outbound UDP in AWS Security Group / router. |
| **HTTPS certificate issues** | `tailscale cert` or `serve` fails | HTTPS Certificates not enabled in Admin Console | `tailscale serve status` | Enable **MagicDNS** + **HTTPS Certificates** in Admin Console → **DNS**. |
| **Funnel / Serve not working** | `Funnel is not available` | Node attribute `"funnel"` missing in ACLs or HTTPS off | `tailscale funnel status` | Enable HTTPS in DNS settings and approve Funnel in Access Controls. |
| **Expired auth / node keys** | Server suddenly disconnects after 180 days | Node key expired | `tailscale status` (shows `node key expired`) | Run `sudo tailscale up --force-reauth`, then **Disable key expiry** for servers in Admin Console. |

---

## 12. Comparison with Other Technologies

| Comparison | How Tailscale Differs | When to Choose Tailscale | When to Choose the Other Tool |
| :--- | :--- | :--- | :--- |
| **Tailscale vs. ngrok** | Tailscale is a private mesh VPN + optional public Funnel. ngrok is primarily for exposing `localhost` publicly with HTTP inspection. | Connecting PC, EC2, DBs, and team privately (plus occasional Funnel). | You need ngrok's built-in HTTP request replay/inspector UI (`127.0.0.1:4040`). |
| **Tailscale vs. ZeroTier** | Both are mesh VPNs with NAT traversal. Tailscale uses WireGuard + OIDC SSO + MagicDNS + Tailscale SSH + Serve/Funnel. ZeroTier uses a custom Layer-2/3 protocol. | Modern developer workflow, SSO login, SSH, Serve/Funnel, Kubernetes. | You specifically need **Layer-2 Ethernet bridging** (broadcast/multicast, LAN gaming). |
| **Tailscale vs. OpenVPN** | OpenVPN is a legacy hub-and-spoke VPN requiring manual PKI certs, server maintenance, and port forwarding. Tailscale is peer-to-peer WireGuard with SSO. | Almost every modern cloud/dev use case. | Legacy compliance mandates OpenVPN appliances. |
| **Tailscale vs. Raw WireGuard** | Tailscale *is* WireGuard underneath, adding automatic key exchange, NAT traversal, DERP relays, MagicDNS, and ACLs. | Anything with >2 devices or devices behind NAT/dynamic IPs. | Static server-to-server link with fixed public IPs and zero external control plane. |
| **Tailscale vs. Cloudflare Tunnel** | Tailscale connects devices bidirectionally in a private mesh. Cloudflare Tunnel exposes local apps through Cloudflare's global edge/WAF. | SSH, MySQL, VS Code Remote, multi-server private mesh. | Hosting public production web apps on a custom domain behind Cloudflare CDN/WAF. |
| **Tailscale vs. Traditional VPN** | Traditional VPNs route all traffic through one central office gateway. Tailscale connects peers directly. | Remote teams, multi-cloud (AWS + local), low-latency dev access. | Legacy on-prem office hardware firewalls. |
| **Tailscale vs. SSH Tunneling (`ssh -L`)** | `ssh -L 3306:localhost:3306` works per-port while the terminal stays open. Tailscale gives persistent OS-level networking for all apps, Prisma, Postman, and mobile. | Daily development, multi-service apps, mobile testing, team access. | Quick one-off emergency port forward on a server where you can't install Tailscale. |
| **Tailscale vs. AWS Client VPN** | AWS Client VPN is pricey (hourly endpoint + per-connection fees) and limited to AWS VPCs. Tailscale is free for personal, cheaper for teams, and works across AWS + local + other clouds. | Hybrid cloud, startup/dev teams, fast setup. | Strict AWS-native enterprise compliance requiring AWS Transit Gateway / Client VPN. |

---

## 13. Advanced Topics

### 13.1 Tailscale API & Automation
Use `https://api.tailscale.com/api/v2/tailnet/-/devices` with an **OAuth Client** (`Settings` → `OAuth clients`) to automate inventory, prune stale ephemeral nodes, or manage DNS/ACLs programmatically.

### 13.2 CI/CD Integration with GitHub Actions (`tailscale/github-action@v4`)
1. Add `"tagOwners": { "tag:ci": ["autogroup:admin"] }` and a Grant allowing `tag:ci` to reach `tag:backend:22` (or `:3001`).
2. Create an OAuth client with `auth_keys` write scope.
3. Add `TS_OAUTH_CLIENT_ID` and `TS_OAUTH_SECRET` to GitHub Repository Secrets (or use **Workload Identity Federation / OIDC** to avoid secrets).
4. Workflow snippet (`.github/workflows/deploy.yml`):
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Connect to Tailscale
        uses: tailscale/github-action@v4
        with:
          oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
          oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
          tags: tag:ci
      - name: Run Prisma migrations & restart PM2 on private EC2
        run: |
          ssh -o StrictHostKeyChecking=no ubuntu@ec2-api "cd /home/ubuntu/my-api && git pull && npx prisma migrate deploy && pm2 restart my-api"
```

### 13.3 Infrastructure as Code (Terraform)
Tailscale maintains an official Terraform provider (`tailscale/tailscale`) to manage ACLs/Grants, DNS settings, auth keys, and AWS/EC2 provisioning declaratively in Git.

### 13.4 Subnet Routing & High Availability
For production AWS VPCs, run **two** Ubuntu EC2 subnet routers advertising the same VPC CIDR (`172.31.0.0/16`). Tailscale automatically fails over to the healthy router if one EC2 reboots!

### 13.5 Multiple Tailnets & Enterprise Access
- You can belong to multiple tailnets (e.g., Personal + Work) and switch between them in the Windows tray app (**Switch tailnet**).
- Enterprise adds **Tailnet Lock** (cryptographic signing of node keys so not even Tailscale's coordination server could inject an untrusted key) and **Network Flow Logs** streaming to S3/Datadog.

---

## 14. Complete Practical Lab: My Private Developer Network

Let's put everything together in one end-to-end lab!

### Architecture
- **Windows 11 Dev PC** (`win-dev`): VS Code, PowerShell, Postman, MySQL Workbench, React/Vite (`:5173`)
- **Ubuntu EC2 Backend** (`ec2-api`, `tag:backend`): Node.js + Express + Prisma (`:3001`), PM2, Tailscale SSH
- **Ubuntu EC2 Database** (`ec2-db`, `tag:db`): MySQL 8 (`:3306`), Tailscale SSH

```mermaid
flowchart LR
    Win["Windows 11 PC (win-dev)"]
    API["Ubuntu EC2 Backend (ec2-api | tag:backend :3001)"]
    DB["Ubuntu EC2 Database (ec2-db | tag:db :3306)"]

    Win -->|"SSH (:22) & API (:3001) via MagicDNS"| API
    Win -->|"MySQL Workbench / Prisma (:3306)"| DB
    API -->|"Prisma MySQL (:3306)"| DB
```

### Step 1: Install & Connect All 3 Devices
1. **Windows 11:** `winget install Tailscale.Tailscale`, log in, verify `tailscale ip -4`.
2. **EC2 Backend (`ec2-api`):**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh --hostname=ec2-api --advertise-tags=tag:backend
```
3. **EC2 Database (`ec2-db`):**
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --ssh --hostname=ec2-db --advertise-tags=tag:db
```
*(In Admin Console → **Machines**, disable key expiry on `ec2-api` and `ec2-db`, and verify **MagicDNS** is enabled in **DNS**.)*

### Step 2: Configure Access Policy (Grants)
In Admin Console → **Access Controls**:
```jsonc
{
  "tagOwners": {
    "tag:backend": ["autogroup:admin"],
    "tag:db": ["autogroup:admin"]
  },
  "grants": [
    // Your personal devices (autogroup:admin) can SSH & access API/DB for dev
    { "src": ["autogroup:admin"], "dst": ["tag:backend"], "ip": ["tcp:22", "tcp:3001"] },
    { "src": ["autogroup:admin"], "dst": ["tag:db"], "ip": ["tcp:22", "tcp:3306"] },
    // Backend server can talk to MySQL on Database server
    { "src": ["tag:backend"], "dst": ["tag:db"], "ip": ["tcp:3306"] }
  ],
  "ssh": [
    {
      "action": "accept",
      "src": ["autogroup:admin"],
      "dst": ["tag:backend", "tag:db"],
      "users": ["ubuntu"]
    }
  ]
}
```

### Step 3: Set Up MySQL on `ec2-db`
```bash
sudo apt update && sudo apt install -y mysql-server
sudo sed -i 's/127.0.0.1/0.0.0.0/' /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql
sudo ufw allow in on tailscale0 to any port 3306 proto tcp
sudo ufw deny 3306/tcp

sudo mysql -e "CREATE DATABASE lab_db;"
sudo mysql -e "CREATE USER 'appuser'@'100.64.0.0/255.192.0.0' IDENTIFIED BY 'LabPass123!';"
sudo mysql -e "GRANT ALL PRIVILEGES ON lab_db.* TO 'appuser'@'100.64.0.0/255.192.0.0'; FLUSH PRIVILEGES;"
```

### Step 4: Set Up Node.js + Express + Prisma on `ec2-api`
```bash
# SSH from Windows PowerShell: ssh ubuntu@ec2-api
mkdir ~/lab-api && cd ~/lab-api
npm init -y
npm install express prisma @prisma/client
npx prisma init --datasource-provider mysql
```
Set `.env` on `ec2-api`:
```env
DATABASE_URL="mysql://appuser:LabPass123!@ec2-db:3306/lab_db"
```
Create `server.js`:
```javascript
const express = require('express');
const app = express();
app.get('/api/health', (req, res) => res.json({ status: 'ok', dbHost: 'ec2-db' }));
app.listen(3001, '0.0.0.0', () => console.log('Lab API on 3001'));
```
Start with PM2 & allow `tailscale0`:
```bash
sudo ufw allow in on tailscale0 to any port 3001 proto tcp
pm2 start server.js --name lab-api
```

### Step 5: Test Everything from Windows PowerShell
```powershell
tailscale status
tailscale ping ec2-api
tailscale ping ec2-db
Test-NetConnection -ComputerName ec2-db -Port 3306
Invoke-RestMethod -Uri "http://ec2-api:3001/api/health"
```
If all 5 checks succeed, you have built a production-grade private developer network with zero public SSH or MySQL exposure!

---

## 15. Learning Exercises

Try solving each exercise yourself before checking the **Solutions** section below!

### Beginner Exercises (1–10)
1. **Check Local IP:** Find your Windows PC's Tailscale IPv4 address from PowerShell.
2. **List Peers:** List all devices in your tailnet and see whether each connection is `direct` or `relay`.
3. **Test Latency:** Ping another device on your tailnet using `tailscale ping` (not standard `ping`).
4. **MagicDNS Check:** Resolve your Ubuntu EC2's hostname (`ec2-api`) to its `100.x.x.x` IP using PowerShell.
5. **Disconnect & Reconnect:** Temporarily disconnect Tailscale on Windows from PowerShell without logging out, then reconnect.
6. **Check NAT Health:** Run the diagnostic command that shows UDP status and nearest DERP relays.
7. **Enable Tailscale SSH:** Turn on Tailscale SSH on an already-running Ubuntu server without retyping all `tailscale up` flags.
8. **Send a File:** Send `notes.txt` from Windows to a personal (untagged) Ubuntu node using Taildrop.
9. **Receive a File:** Receive the Taildrop file on Ubuntu into `/tmp`.
10. **Check Daemon Service:** Verify that `tailscaled` is active and enabled on boot on Ubuntu.

### Intermediate Exercises (11–20)
11. **Private HTTPS:** Expose a local Express app on port `3001` privately over HTTPS inside your tailnet in the background.
12. **Public Webhook:** Temporarily expose local port `3001` to the public internet over HTTPS for a Stripe webhook test, then turn it off.
13. **Vite LAN/Tailnet Access:** Start a React Vite dev server on Windows so your phone on Tailscale can open it on port `5173`.
14. **UFW Lockdown:** Configure Ubuntu's `ufw` firewall so MySQL (`3306`) is reachable ONLY via `tailscale0` and blocked everywhere else.
15. **Prisma Over Tailscale:** Write the `.env` `DATABASE_URL` connecting Prisma on Windows to MySQL on `ec2-db` (`3306`).
16. **VS Code Remote-SSH:** Write the `~/.ssh/config` block to connect VS Code to `ec2-api` as user `ubuntu` over Tailscale SSH.
17. **Exit Node Setup:** Configure an Ubuntu EC2 to advertise itself as an Exit Node (including Linux IP forwarding).
18. **Use & Clear Exit Node:** Route all Windows traffic through `ec2-api`, verify, and then turn the Exit Node off.
19. **Shields Up:** Block all incoming Tailscale connections to your Windows laptop while keeping outbound access working.
20. **Fetch TLS Certs:** Generate a `.crt` and `.key` file on Ubuntu for `ec2-api.tail1234.ts.net` using Tailscale CLI.

### Advanced Exercises (21–30)
21. **Grants Policy:** Write a Grants rule allowing `group:devs` to access `tag:backend` on TCP `22` and `3001`, and `tag:backend` to access `tag:db` on TCP `3306`.
22. **Tag Owners:** Define `tagOwners` so `autogroup:admin` owns `tag:backend` and `tag:db`.
23. **Subnet Router:** Advertise an AWS VPC subnet `172.31.0.0/16` from an Ubuntu EC2.
24. **Accept Routes on Linux:** Make another Ubuntu server accept advertised subnet routes.
25. **Docker Sidecar:** Write a `docker-compose.yml` snippet where `app` shares `tailscale`'s network namespace with persistent state.
26. **Non-Root Operator:** Allow user `ubuntu` to run `tailscale serve` without `sudo`.
27. **Tailscale SSH Check Mode:** Write an `"ssh"` ACL rule requiring browser re-authentication (`check`) when `group:devs` SSH into `tag:prod`.
28. **GitHub Actions CI:** Configure `tailscale/github-action@v4` with OAuth secrets and `tag:ci`.
29. **Tailscale API Query:** Query the Tailscale v2 API from PowerShell to list all devices in your tailnet.
30. **Clean Reset:** Remove all active `serve` and `funnel` configurations on a machine in one command each.

---

### Exercise Solutions

1. `tailscale ip -4`
2. `tailscale status`
3. `tailscale ping <device-name>`
4. `Resolve-DnsName ec2-api` (or `nslookup ec2-api`)
5. `tailscale down` then `tailscale up`
6. `tailscale netcheck`
7. `sudo tailscale set --ssh=true`
8. `tailscale file cp .\notes.txt <ubuntu-node>:`
9. `sudo tailscale file get /tmp`
10. `sudo systemctl status tailscaled` and `sudo systemctl is-enabled tailscaled`
11. `tailscale serve --bg 3001`
12. `tailscale funnel 3001` (then `Ctrl+C` or `tailscale funnel 3001 off`)
13. `npm run dev -- --host` (or set `server: { host: true }` in `vite.config.js`)
14. `sudo ufw allow in on tailscale0 to any port 3306 proto tcp; sudo ufw deny 3306/tcp`
15. `DATABASE_URL="mysql://user:pass@ec2-db:3306/mydb"`
16. ```sshconfig
    Host ec2-api
        HostName ec2-api
        User ubuntu
    ```
17. `echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf && sudo sysctl -p /etc/sysctl.d/99-tailscale.conf && sudo tailscale up --advertise-exit-node` (and approve in Admin Console)
18. `tailscale set --exit-node=ec2-api` → verify at `ifconfig.me` → `tailscale set --exit-node=`
19. `tailscale set --shields-up=true`
20. `sudo tailscale cert ec2-api.tail1234.ts.net`
21. ```jsonc
    "grants": [
      { "src": ["group:devs"], "dst": ["tag:backend"], "ip": ["tcp:22", "tcp:3001"] },
      { "src": ["tag:backend"], "dst": ["tag:db"], "ip": ["tcp:3306"] }
    ]
    ```
22. ```jsonc
    "tagOwners": {
      "tag:backend": ["autogroup:admin"],
      "tag:db": ["autogroup:admin"]
    }
    ```
23. `sudo tailscale up --advertise-routes=172.31.0.0/16` (with IP forwarding enabled and approved in Admin Console)
24. `sudo tailscale set --accept-routes=true`
25. See **Project 10** (`network_mode: service:tailscale`, `TS_STATE_DIR=/var/lib/tailscale`, `cap_add: [NET_ADMIN, NET_RAW]`).
26. `sudo tailscale set --operator=$USER`
27. ```jsonc
    "ssh": [{ "action": "check", "src": ["group:devs"], "dst": ["tag:prod"], "users": ["ubuntu"] }]
    ```
28. See **Section 13.2** (`uses: tailscale/github-action@v4` with `oauth-client-id`, `oauth-secret`, `tags: tag:ci`).
29. `Invoke-RestMethod -Uri "https://api.tailscale.com/api/v2/tailnet/-/devices" -Headers @{ Authorization = "Bearer tskey-api-..." }`
30. `tailscale serve reset` and `tailscale funnel reset`

---

## 16. Glossary

- **ACL (Access Control List):** Legacy JSON ruleset controlling which devices/users can talk to which ports.
- **Auth Key (`tskey-auth-...`):** Pre-generated key to authenticate headless servers or containers without a browser.
- **CGNAT (`100.64.0.0/10`):** IPv4 address block reserved by RFC 6598 that Tailscale assigns to devices to avoid LAN IP conflicts.
- **Control Plane:** Tailscale's coordination servers managing identity, public keys, and policies (never sees your encrypted data).
- **Data Plane:** The encrypted WireGuard traffic flowing directly between your devices (or through DERP).
- **DERP (Designated Encrypted Relay for Packets):** Tailscale's global HTTPS/TCP relay servers used only when direct UDP hole-punching is blocked.
- **Exit Node:** A Tailscale device that routes all your public internet traffic through its own internet connection.
- **Funnel:** Tailscale feature that exposes a local service publicly to the entire internet over HTTPS.
- **Grants:** Modern, recommended replacement for ACLs supporting `ip`, `via` routing, and `app` capabilities.
- **MagicDNS:** Tailscale's built-in private DNS (`100.100.100.100`) mapping device names to `100.x.x.x` IPs.
- **NAT Traversal:** Techniques (STUN/ICE/Disco) used to establish direct peer-to-peer connections through routers/firewalls.
- **Serve:** Tailscale feature that exposes a local service over HTTPS privately inside your tailnet only.
- **Subnet Router:** A Tailscale device acting as a gateway to an entire physical or cloud subnet (e.g., AWS VPC `172.31.0.0/16`).
- **Taildrop:** Tailscale's encrypted peer-to-peer file transfer tool between your personal devices.
- **Tailnet:** Your private Tailscale network of users and devices.
- **WireGuard:** The fast, modern, open-source VPN encryption protocol powering Tailscale's tunnels.

---

## 17. Official References

- **Tailscale Official Documentation:** [https://tailscale.com/docs](https://tailscale.com/docs)
- **Tailscale Pricing & Plans:** [https://tailscale.com/pricing](https://tailscale.com/pricing)
- **Tailscale CLI Reference:** [https://tailscale.com/kb/1080/cli](https://tailscale.com/kb/1080/cli)
- **Tailscale Serve & Funnel Docs:** [https://tailscale.com/kb/1242/tailscale-serve](https://tailscale.com/kb/1242/tailscale-serve) & [https://tailscale.com/kb/1223/funnel](https://tailscale.com/kb/1223/funnel)
- **Tailscale Grants & Access Controls:** [https://tailscale.com/kb/1324/grants](https://tailscale.com/kb/1324/grants)
- **Tailscale Open-Source Repository:** [https://github.com/tailscale/tailscale](https://github.com/tailscale/tailscale)
- **Tailscale Engineering Blog:** [https://tailscale.com/blog](https://tailscale.com/blog)
