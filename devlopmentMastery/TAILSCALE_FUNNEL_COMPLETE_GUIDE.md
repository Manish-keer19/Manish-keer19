# Tailscale Funnel Complete Setup and Deployment Guide (Windows & Linux)

A comprehensive, beginner-to-production technical reference for understanding, installing, configuring, securing, and troubleshooting **Tailscale Funnel** on **Windows 10/11** and **Ubuntu/Debian Linux**.

> [!NOTE]
> **Version & Feature Status:** Tailscale Funnel is currently a **beta** feature requiring **Tailscale v1.38.3 or later** (with the unified `tailscale funnel` CLI syntax standardized in **v1.52+**). All CLI commands in this guide follow the current official Tailscale v1.52+ syntax.

---

## Table of Contents

1. [Introduction: Understand Tailscale Funnel](#1-introduction-understand-tailscale-funnel)
2. [Understand the Internal Architecture](#2-understand-the-internal-architecture)
3. [Public IP Address Changes](#3-public-ip-address-changes)
4. [Windows Installation and Setup](#4-windows-installation-and-setup)
5. [Linux / Ubuntu Installation and Setup](#5-linux--ubuntu-installation-and-setup)
6. [Real-World Node.js Deployment](#6-real-world-nodejs-deployment)
7. [Multiple Applications and Ports](#7-multiple-applications-and-ports)
8. [Security and Best Practices](#8-security-and-best-practices)
9. [Funnel vs Serve](#9-funnel-vs-serve)
10. [Common Errors and Troubleshooting](#10-common-errors-and-troubleshooting)
11. [Daily Administration Command Reference](#11-daily-administration-command-reference)
12. [Practical Real-World Scenarios](#12-practical-real-world-scenarios)
13. [Performance, Reliability and Limitations](#13-performance-reliability-and-limitations)
14. [Final Deployment Checklist](#14-final-deployment-checklist)
15. [Official Documentation References](#15-official-documentation-references)

---

## 1. Introduction: Understand Tailscale Funnel

### Key Concepts Explained for Beginners

* **What is Tailscale?**
  **Tailscale** is a mesh **VPN** (Virtual Private Network) built on top of **WireGuard** (a modern, fast, cryptographic VPN protocol). Instead of routing all your internet traffic through a central office server, Tailscale creates direct, encrypted peer-to-peer connections between your own devices—whether they are at home, in the cloud, or on mobile data.
* **What is a Tailnet?**
  A **Tailnet** (Tailscale network) is your private network managed by Tailscale. Every device you sign into with your account (laptop, phone, Linux **VPS** — Virtual Private Server) joins your Tailnet and receives a private IP address in the `100.64.0.0/10` range (known as **CGNAT** — Carrier-Grade Network Address Translation space) plus a readable domain name ending in `.ts.net`.
* **What is Tailscale Funnel?**
  **Tailscale Funnel** is a feature that lets you securely expose a local web server or **TCP** (Transmission Control Protocol) service running on one of your Tailnet devices to the **public internet** over **HTTPS** (Hypertext Transfer Protocol Secure). It gives your local machine a publicly accessible `https://<device>.<tailnet>.ts.net` URL—even if your computer sits behind a home router, corporate firewall, or ISP CGNAT.
* **Why does Funnel exist and what problems does it solve?**
  Normally, your home computer or laptop cannot receive incoming connections from the public internet because routers block inbound traffic via **NAT** (Network Address Translation), ISPs change your public IP address, or your ISP uses CGNAT (sharing one public IP among many customers). Funnel solves this without router configuration, dynamic DNS scripts, or renting an external reverse-proxy server just to forward traffic.

### How Tailscale Funnel Compares to Alternatives

| Feature / Tool | What It Does | Requires Public Router Config? | Automatic Public HTTPS? | Visitor Needs Client Installed? | Custom Domain Needed? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tailscale Funnel** | Exposes a local port publicly via Tailscale ingress nodes | No | Yes (`.ts.net` via Let's Encrypt) | No | No |
| **Traditional VPN** (e.g., OpenVPN) | Connects remote clients into a private network | Usually yes (on VPN server) | No | Yes | Often yes |
| **Cloudflare Tunnel** (`cloudflared`) | Outbound tunnel from local host to Cloudflare edge | No | Yes | No | **Yes** (requires a domain on Cloudflare) |
| **ngrok** | Public tunnel URLs to local ports | No | Yes | No | No (random or paid static subdomains) |
| **Router Port Forwarding** | Opens a port on your home router to a LAN IP | **Yes** (and fails behind CGNAT) | No (you must manage TLS) | No | Usually yes (plus DDNS) |

* **How is it different from a traditional VPN?** A traditional VPN only lets authenticated VPN users reach private resources. Funnel explicitly bridges *unauthenticated public internet users* to a specific local port on your machine.
* **How is it different from Cloudflare Tunnel?** Cloudflare Tunnel requires you to own and manage a domain name through Cloudflare DNS, and Cloudflare terminates TLS at its edge. Tailscale Funnel gives you an automatic `.ts.net` hostname with no domain purchase and preserves end-to-end TLS encryption all the way to your device.
* **How is it different from ngrok?** ngrok is a dedicated tunneling SaaS where free tiers often rotate random URLs on restart. Tailscale Funnel is built directly into the Tailscale client you may already use for private networking, and your `*.ts.net` hostname remains consistent as long as the device stays in your Tailnet.
* **How is it different from port forwarding?** Port forwarding exposes your home router's real public IP address, breaks when your ISP uses CGNAT or changes your IP, requires manual router setup, and does not provide automatic HTTPS certificates.

### Common Questions

* **Can someone access a Funnel URL without installing Tailscale?**
  **Yes.** Anyone with a standard web browser, `curl`, mobile app, or webhook service (like GitHub or Stripe) can access your Funnel URL without installing Tailscale or having a Tailscale account.
* **Does Funnel require purchasing a domain?**
  **No.** Tailscale provides a free subdomain under `.ts.net` (for example, `https://my-server.example-tailnet.ts.net`).
* **Is Funnel free?**
  **Yes.** Tailscale Funnel is available on **all Tailscale plans at no extra cost**, including the free **Personal** plan.
* **What are its bandwidth and usage limitations?**
  Funnel traffic is subject to **non-configurable bandwidth limits** enforced by Tailscale to keep the shared public ingress infrastructure sustainable. Tailscale does not publish a fixed numerical gigabyte cap, and Funnel is offered as a beta feature without a production **SLA** (Service Level Agreement).
* **Is it suitable for development, demos, webhooks, and production?**
  * **Development, client demos, webhooks (GitHub, Stripe, Slack), and personal/low-traffic tools:** **Excellent fit.**
  * **High-traffic, mission-critical production:** **Not recommended** as a replacement for managed cloud hosting or a dedicated VPS reverse proxy, due to bandwidth limits, beta status, and reliance on your local machine staying powered on and online.

---

## 2. Understand the Internal Architecture

When an external visitor opens your Funnel URL—for example, `https://my-server.example-tailnet.ts.net` (illustrative example)—and your Node.js app is listening locally on `http://127.0.0.1:4000`, the traffic flows through a multi-step encrypted pipeline.

> [!IMPORTANT]
> **Illustrative vs. Real Hostnames:** `my-server.example-tailnet.ts.net` is an illustrative example. Your actual hostname is generated automatically from your device's Tailscale machine name and your Tailnet's unique DNS name (found via `tailscale funnel status`).

### Architecture & Request Flow Diagram

```mermaid
flowchart LR
    Visitor["1. Visitor's Browser<br/>(No Tailscale Installed)"] -->|"HTTPS Request<br/>SNI: my-server.example-tailnet.ts.net"| DNS["2. Public DNS<br/>Resolves *.ts.net to Ingress IP"]
    Visitor -->|"TLS ClientHello + Encrypted Stream"| Ingress["3. Tailscale Funnel Ingress Relay<br/>Reads SNI only (Cannot Decrypt)"]
    Ingress -->|"4. Encrypted Tailnet Tunnel<br/>(WireGuard / DERP if needed)"| Node["5. Your Windows/Linux Machine<br/>tailscaled Daemon"]
    Node -->|"6. Local TLS Termination<br/>(Let's Encrypt Cert) + Reverse Proxy"| App["7. Local Node.js App<br/>http://127.0.0.1:4000"]
    App -->|"HTTP Response"| Node
    Node -->|"Encrypted TLS Stream"| Ingress
    Ingress -->|"HTTPS Response"| Visitor
```

### Step-by-Step Internal Mechanics

1. **How DNS Resolves the Funnel Hostname:**
   When you enable Funnel, Tailscale publishes a public **A/AAAA DNS record** for your `*.ts.net` hostname pointing to Tailscale's nearest public **Funnel ingress node**—*not* to your home or office IP address.
2. **How the Funnel Ingress Relay Works (and Why It Cannot Read Your Data):**
   When a visitor's browser connects on port `443`, it sends a **TLS** (Transport Layer Security) `ClientHello` packet containing **SNI** (Server Name Indication)—the hostname `my-server.example-tailnet.ts.net`.
   * The Funnel ingress node reads **only the SNI hostname** to know which Tailnet device should receive the connection.
   * **Crucial security property:** Tailscale Funnel **does not terminate TLS at the ingress node**. The ingress server acts as an encrypted TCP proxy and **cannot decrypt** your HTTP headers, cookies, or request bodies.
3. **How the Tailscale Daemon (`tailscaled`) Maintains Connectivity & NAT Traversal:**
   Your Windows or Linux machine runs the `tailscaled` background service, which maintains an outbound connection to Tailscale's coordination servers and **WireGuard** peers. Using **NAT traversal** techniques (like **STUN** — Session Traversal Utilities for NAT and UDP hole punching), `tailscaled` establishes encrypted tunnels without requiring open inbound firewall ports on your router.
4. **What Happens When a Direct Connection Is Unavailable (DERP Relays):**
   If a strict firewall, symmetric NAT, or corporate network blocks direct UDP peer-to-peer connections, Tailscale automatically falls back to **DERP** (Designated Encrypted Relay for Packets) servers. DERP servers relay WireGuard-encrypted packets over HTTPS (port `443`) so connectivity still works reliably. Even over DERP, traffic remains end-to-end encrypted.
5. **Local TLS Termination and Reverse Proxying:**
   Once the encrypted stream reaches `tailscaled` on your machine, your local `tailscaled` daemon terminates TLS using a valid **Let's Encrypt** certificate that Tailscale automatically provisions and renews for your `*.ts.net` hostname. `tailscaled` then forwards the decrypted HTTP request to `http://127.0.0.1:4000` (your Node.js app).
6. **Outgoing Responses:**
   Your Node.js app sends an HTTP response back to `tailscaled`, which encrypts it with your TLS certificate, sends it back through the Tailnet tunnel to the Funnel ingress node, and out to the visitor's browser.

### Privacy & Isolation Guarantees

* **Why visitors do not need Tailscale:** Visitors talk to Tailscale's public Funnel ingress servers over standard HTTPS; the ingress node bridges the connection into your node's Funnel listener.
* **Does the visitor see your home public IP address?** **No.** Public DNS resolves to Tailscale's Funnel ingress IP, hiding your home/office IP address from visitors.
* **Can the Funnel relay directly access your local computer or other Tailnet devices?** **No.** Funnel ingress nodes are assigned a restricted "funnel peer" permission bit. They can *only* forward traffic to the specific local port you explicitly exposed via `tailscale funnel` and have no packet-level access to your LAN, filesystem, or other devices on your Tailnet.

---

## 3. Public IP Address Changes

One of the biggest advantages of Tailscale Funnel is resilience to IP address changes.

### Understanding the Four IP / Hostname Layers

| Identifier Type | Example | Who Assigns It? | Changes When ISP/Network Changes? | Visible to Public Internet Visitors? |
| :--- | :--- | :--- | :--- | :--- |
| **Public ISP IP** | `203.0.113.45` (illustrative) | Your **ISP** (Internet Service Provider) | **Yes** | **No** (hidden behind Funnel ingress) |
| **Private LAN IP** | `192.168.1.25` | Your local Wi-Fi router (**DHCP**) | **Yes** (if you switch networks) | **No** |
| **Tailscale `100.x` IP** | `100.84.12.9` (within `100.64.0.0/10`) | Tailscale coordination server | **No** (tied to your node identity) | **No** (private to your Tailnet) |
| **Funnel Public HTTPS Hostname** | `https://my-server.example-tailnet.ts.net` | Tailscale MagicDNS + Funnel | **No** (stays stable) | **Yes** (resolves to Funnel ingress IP) |

### Before-and-After IP Comparison (Home Wi-Fi → Mobile Hotspot)

| Network Layer | Before (Home Wi-Fi) | After (Phone Mobile Hotspot) | Impact on Funnel URL |
| :--- | :--- | :--- | :--- |
| **Public ISP IP** | `198.51.100.10` | `192.0.2.77` (CGNAT) | None after brief reconnect |
| **Private LAN IP** | `192.168.1.50` | `172.20.10.4` | None |
| **Tailscale `100.x` IP** | `100.84.12.9` | `100.84.12.9` | Unchanged |
| **Funnel Public URL** | `https://my-server.example-tailnet.ts.net` | `https://my-server.example-tailnet.ts.net` | **Unchanged** |

### What Happens in Real-World Network Events?

1. **ISP changes your public IP address:** `tailscaled` detects the network change, re-registers its new endpoint with Tailscale's coordination server, and re-establishes the tunnel. Your Funnel URL **does not change**.
2. **You restart your Wi-Fi router:** Funnel is unreachable while the internet is down. Once the router reconnects, `tailscaled` automatically reconnects and Funnel resumes at the exact same URL.
3. **You switch from Wi-Fi to a mobile hotspot / move your laptop to another network:** Within a few seconds of getting internet access on the new network, `tailscaled` updates its path and Funnel continues working at the same URL.
4. **You use a dynamic IP address or CGNAT:** Tailscale is built specifically to traverse dynamic IPs and CGNAT using outbound connections and DERP relays. Funnel works normally even behind strict CGNAT.
5. **Your internet connection disconnects temporarily:** Active HTTP requests fail during the outage. Once connectivity returns, `tailscaled` reconnects automatically without needing to re-run `tailscale funnel`.
6. **Your Windows or Linux machine restarts:** If the Tailscale service (`Tailscale` on Windows, `tailscaled` on Linux) is enabled at boot and Funnel was configured with `--bg` (background mode), the Funnel configuration persists. However, **your Node.js app must also be configured to auto-start** (e.g., via PM2 or Task Scheduler), otherwise Funnel will return `502 Bad Gateway` until Node.js starts.
7. **Your Tailscale service restarts:** Persistent `--bg` Funnel configurations are reloaded automatically when the Tailscale daemon starts.
8. **Your Node.js server restarts:** Funnel stays active. While Node.js is down, visitors see `502 Bad Gateway`; as soon as Node.js listens on port `4000` again, Funnel immediately resumes forwarding traffic.

### When DOES the Funnel URL Change?

Your Funnel URL stays the same across network changes, **except** if:
* You **rename the machine** in the Tailscale admin console.
* You **delete the device** from the Tailnet and re-register it (if the old name is still cached or you register as a new device, it may get a `-1` suffix like `my-server-1.example-tailnet.ts.net`).
* You **wipe Tailscale state** (e.g., deleting `/var/lib/tailscale/tailscaled.state` on Linux or reinstalling without preserving node identity) and re-authenticate as a brand-new node.

---

## 4. Windows Installation and Setup

This section walks through setting up Tailscale and Tailscale Funnel on **Windows 10** or **Windows 11** using **Windows PowerShell**.

### 4.1 Installation

1. **Download and Install Tailscale:**
   * **Option A (Installer):** Download the official Windows `.exe` installer from [https://tailscale.com/download/windows](https://tailscale.com/download/windows) and run it.
   * **Option B (PowerShell `winget`):**
     ```powershell
     winget install -e --id tailscale.tailscale
     ```
2. **Sign In and Authenticate:**
   * Look for the Tailscale icon in the **Windows System Tray** (bottom-right taskbar).
   * Right-click the icon → **Log in** → Sign in via your browser (Google, Microsoft, GitHub, etc.) to connect this PC to your Tailnet.
3. **Open PowerShell as Administrator:**
   * Press `Win + X` and select **Terminal (Admin)** or **Windows PowerShell (Admin)** (required for managing Windows services).
4. **Inspect and Manage the Tailscale Windows Service:**

   ```powershell
   # Check whether the Tailscale background service is Running or Stopped (Admin recommended)
   Get-Service Tailscale
   ```
   Expected output:
   ```text
   Status   Name               DisplayName
   ------   ----               -----------
   Running  Tailscale          Tailscale
   ```

   ```powershell
   # Start the Tailscale service if it is stopped (Requires Administrator)
   Start-Service Tailscale

   # Stop the Tailscale service completely (Requires Administrator)
   Stop-Service Tailscale

   # Restart the Tailscale service (Requires Administrator)
   Restart-Service Tailscale
   ```

5. **Verify CLI Installation and Tailnet Connection:**

   ```powershell
   # List your device and other devices in your Tailnet
   tailscale status

   # Show this machine's private Tailscale IPv4 address (100.x.y.z)
   tailscale ip -4
   ```

### 4.2 Enable Funnel Prerequisites (Admin Console)

Before running `tailscale funnel`, ensure three Tailnet-wide settings are enabled in the **Tailscale Admin Console** ([https://login.tailscale.com/admin](https://login.tailscale.com/admin)):

1. **Enable MagicDNS:** Go to **DNS** → click **Enable MagicDNS**.
2. **Enable HTTPS Certificates:** On the same **DNS** page, scroll to **HTTPS Certificates** → click **Enable HTTPS**.
3. **Enable Funnel Permission in Tailnet Policy (ACLs):**
   * Go to **Access Controls** → either use the visual editor under **Funnel** (*Add Funnel to policy*) or ensure your policy JSON includes `"attr": ["funnel"]` in `nodeAttrs`:
     ```json
     {
       "nodeAttrs": [
         {
           "target": ["autogroup:member"],
           "attr": ["funnel"]
         }
       ]
     }
     ```
   * **Browser Approval:** The very first time you run `tailscale funnel` on a device, if Funnel isn't yet enabled in your policy, the CLI may print a one-time approval URL—open it in your browser and click **Enable**.

### 4.3 First Practical Example (Port 4000)

Assume your Node.js app is running locally on port `4000`.

1. **Test Locally First:**
   ```powershell
   curl.exe http://127.0.0.1:4000
   ```
   *(Make sure your local app responds before exposing it.)*

2. **Expose Port 4000 in Background Mode:**
   ```powershell
   tailscale funnel --bg 4000
   ```
   * `tailscale funnel` tells Tailscale to accept public internet traffic.
   * `--bg` saves the rule persistently in the Tailscale daemon so it keeps running in the background.
   * `4000` is shorthand for forwarding to `http://127.0.0.1:4000`.

3. **Discover Your Generated Public URL:**
   Do not guess your URL—inspect it directly with:
   ```powershell
   tailscale funnel status
   ```
   Example output:
   ```text
   https://<your-device-name>.<your-tailnet-name>.ts.net (Funnel on)
   |-- / proxy http://127.0.0.1:4000
   ```

4. **Test the Public HTTPS URL:**
   Replace `YOUR-FUNNEL-URL` with the exact `.ts.net` URL shown by `tailscale funnel status`:
   ```powershell
   curl.exe https://YOUR-FUNNEL-URL
   ```

> [!TIP]
> **Why External Port `443` and Local Port `4000` Can Be Different:**
> Visitors connect to `https://YOUR-FUNNEL-URL` on standard HTTPS port **`443`**. Your local `tailscaled` daemon terminates TLS on port `443` and proxies the request internally to `http://127.0.0.1:4000`. Your Node.js app never needs to bind to port `443` or manage SSL certificates.

### 4.4 Background Mode, Persistence, Disabling vs. Resetting

* **Foreground Mode (`tailscale funnel 4000` without `--bg`):** Runs only while that PowerShell window stays open. Pressing `Ctrl+C` or closing PowerShell stops Funnel immediately.
* **Background Mode (`tailscale funnel --bg 4000`):** Saves the Funnel rule inside `tailscaled`'s persistent configuration.

**What Does `--bg` Funnel Survive on Windows?**

| Event | Does Funnel Config Survive? | Notes |
| :--- | :--- | :--- |
| Closing PowerShell | **Yes** | Runs inside the `Tailscale` Windows service |
| Logging out of Windows | **Yes** | The `Tailscale` service runs as `LocalSystem` |
| Restarting Windows | **Yes** | As long as the `Tailscale` service starts (`Automatic`) and your Node.js app also auto-starts |
| Restarting `Tailscale` service | **Yes** | Configuration is persisted by the daemon |
| Restarting Node.js | **Yes** | Funnel returns `502` briefly until Node.js is back on port `4000` |

**Disabling vs. Resetting Funnel (Do Not Confuse with Stopping the Windows Service):**

* **Disable a specific Funnel listener (keeps Serve/other rules):**
  ```powershell
  tailscale funnel --https=443 off
  ```
* **Completely reset all Funnel and Serve rules:**
  ```powershell
  tailscale funnel reset
  ```
  *`tailscale funnel reset` clears all configured Funnel/Serve routes, while leaving the `Tailscale` Windows service running so your private Tailnet connection stays intact. By contrast, `Stop-Service Tailscale` shuts down your entire Tailscale VPN connection.*

---

## 5. Linux / Ubuntu Installation and Setup

This section covers **Ubuntu 22.04**, **Ubuntu 24.04**, and **Debian-based VPS** systems.

### 5.1 Installation and Service Setup

1. **Install Tailscale using the official script:**
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   ```
   *(Downloads and runs Tailscale's official repository setup and package installation.)*

2. **Start and Enable the `tailscaled` Systemd Service:**
   ```bash
   sudo systemctl enable --now tailscaled
   ```
   * `enable --now` both starts `tailscaled` immediately and ensures it starts automatically on every reboot.

3. **Check Service Status:**
   ```bash
   sudo systemctl status tailscaled
   ```

4. **Authenticate and Join Your Tailnet:**
   ```bash
   sudo tailscale up
   ```
   Open the printed `https://login.tailscale.com/...` URL in a browser and sign in.

5. **Verify Connection and Tailscale IP:**
   ```bash
   # Check connected peers and node status (no sudo needed)
   tailscale status

   # Print this server's Tailscale IPv4 address (no sudo needed)
   tailscale ip -4
   ```

### 5.2 Enabling, Managing, and Resetting Funnel on Linux

> [!NOTE]
> **Which commands require `sudo`?**
> Read-only commands like `tailscale status`, `tailscale ip -4`, and `tailscale funnel status` usually work without `sudo`. Commands that modify system state, service lifecycle, or Funnel/Serve listeners (`tailscale up`, `tailscale funnel --bg ...`, `tailscale funnel reset`, `systemctl ...`) require `sudo` (unless you have explicitly granted operator permissions via `sudo tailscale set --operator=$USER`).

```bash
# 1. Expose local port 4000 publicly in background mode
sudo tailscale funnel --bg 4000

# 2. Check active Funnel URL and routing
sudo tailscale funnel status

# 3. Stop/disable only the HTTPS 443 Funnel listener
sudo tailscale funnel --https=443 off

# 4. Completely clear all Funnel/Serve configurations
sudo tailscale funnel reset

# 5. Restart the Tailscale daemon
sudo systemctl restart tailscaled
```

### 5.3 Reboot Testing and Linux Troubleshooting Commands

1. **Test Reboot Persistence:**
   ```bash
   sudo reboot
   ```
   After reconnecting via SSH, verify both `tailscaled` and Funnel came back up:
   ```bash
   sudo systemctl status tailscaled
   sudo tailscale funnel status
   ```

2. **Inspect Tailscale Daemon Logs:**
   ```bash
   # View the last 100 log lines from tailscaled
   journalctl -u tailscaled -n 100 --no-pager

   # Follow logs in real time
   journalctl -u tailscaled -f
   ```

3. **Useful Linux Network & Firewall Diagnostic Commands:**
   ```bash
   # Verify your local app (e.g., port 4000) is actually listening
   ss -tulpn | grep 4000

   # Test the local app directly on the server
   curl -i http://127.0.0.1:4000/health

   # Check UFW firewall status (note: Funnel uses outbound tailscaled tunnels, not inbound UFW rules)
   sudo ufw status
   ```

---

## 6. Real-World Node.js Deployment

> [!IMPORTANT]
> **Tailscale does NOT run your Node.js application.** Tailscale only forwards network traffic to `http://127.0.0.1:4000`. You are responsible for running and keeping your Node.js process alive (using PM2 on Linux, or PM2 / NSSM / Task Scheduler on Windows).

### Deployment Architecture

```text
Internet (HTTPS :443) ──▶ Tailscale Funnel Ingress ──▶ tailscaled Daemon ──▶ http://127.0.0.1:4000 ──▶ Express.js API
```

### 6.1 Sample Express.js Application (`server.js`)

Create a project folder and initialize it:

```bash
mkdir my-funnel-api && cd my-funnel-api
npm init -y
npm install express
```

Create `server.js`:

```javascript
const express = require('express');
const app = express();

const PORT = process.env.PORT || 4000;
const HOST = '127.0.0.1'; // Bind to localhost so only local processes/Tailscale reach it directly

app.use(express.json());

// Health check endpoint (used by uptime monitors and quick verification)
app.get('/health', (req, res) => {
  res.status(200).json({
    status: 'ok',
    uptimeSeconds: Math.floor(process.uptime()),
    timestamp: new Date().toISOString(),
  });
});

// Sample API status endpoint
app.get('/api/status', (req, res) => {
  res.status(200).json({
    service: 'my-funnel-api',
    environment: process.env.NODE_ENV || 'development',
    message: 'Express API is reachable via Tailscale Funnel',
  });
});

app.listen(PORT, HOST, () => {
  console.log(`Server listening on http://${HOST}:${PORT}`);
});
```

### 6.2 Local Testing & Public Exposure

1. **Start the app locally:**
   ```bash
   node server.js
   ```
2. **Test locally:**
   * **Windows PowerShell:** `curl.exe http://127.0.0.1:4000/health`
   * **Linux Bash:** `curl http://127.0.0.1:4000/health`
3. **Expose via Tailscale Funnel:**
   * **Windows PowerShell:** `tailscale funnel --bg 4000`
   * **Linux Bash:** `sudo tailscale funnel --bg 4000`
4. **Test from an external device (e.g., phone on mobile data, or another computer not on your Tailnet):**
   * Find your URL using `tailscale funnel status`.
   * Open `https://YOUR-FUNNEL-URL/health` in your phone's browser (with Wi-Fi turned off so you test true external cellular access) or run:
     ```bash
     curl https://YOUR-FUNNEL-URL/api/status
     ```

### 6.3 Process Management, Logs, Crashes, and Auto-Restart

If you run `node server.js` manually in a terminal, closing the terminal or an unhandled exception will kill the server.

#### Option A: Linux Production-Style Management with PM2

```bash
# Install PM2 globally
sudo npm install -g pm2

# Start your Express app with PM2
pm2 start server.js --name my-funnel-api

# Check status and logs
pm2 status
pm2 logs my-funnel-api

# Restart manually if needed
pm2 restart my-funnel-api

# Configure PM2 to auto-start on server reboot
pm2 startup
# (Run the exact `sudo env PATH=...` command that `pm2 startup` prints!)

# Save the current PM2 process list
pm2 save
```

#### Option B: Windows Process Management Options

On Windows, you have three common choices:
1. **PM2 on Windows:** Works great for development and restarting on crash (`npm install -g pm2; pm2 start server.js --name my-funnel-api; pm2 logs my-funnel-api`). To survive Windows reboots without logging in, pair it with **NSSM** or **Windows Task Scheduler**.
2. **NSSM (Non-Sucking Service Manager):** Wraps `node.exe C:\path\to\server.js` as a native Windows Service that starts automatically at boot even before any user logs in.
3. **Windows Task Scheduler:** Create a task triggered **At startup** (running under a local account, "Run whether user is logged on or not") that executes `node.exe` with `server.js` as the argument and your project folder as **Start in**.

---

## 7. Multiple Applications and Ports

Suppose you are running four local applications on the same machine:

| Application | Local Port |
| :--- | :---: |
| Express backend | `4000` |
| React frontend (Vite) | `5173` |
| Admin dashboard | `3000` |
| Python FastAPI | `8000` |

### 7.1 Funnel Public Port Restrictions

Tailscale Funnel **only** allows public HTTPS listeners on **three external ports**:
* **`443`** (default HTTPS port)
* **`8443`**
* **`10000`**

> [!WARNING]
> You **cannot** expose arbitrary public ports like `https://YOUR-FUNNEL-URL:5173` or `https://YOUR-FUNNEL-URL:8000` directly via Funnel. However, Funnel *can* listen on `443`, `8443`, or `10000` externally and forward to *any* local port (`3000`, `4000`, `5173`, `8000`, etc.).

### 7.2 Supported Patterns for Multiple Applications

#### Pattern 1: Map Different Public Funnel Ports (`443`, `8443`, `10000`)

If you have up to three independent apps, you can map each to one of the three allowed Funnel ports:

```bash
# Public https://YOUR-FUNNEL-URL (port 443) -> React frontend (5173)
sudo tailscale funnel --bg --https=443 http://127.0.0.1:5173

# Public https://YOUR-FUNNEL-URL:8443 -> Express backend (4000)
sudo tailscale funnel --bg --https=8443 http://127.0.0.1:4000

# Public https://YOUR-FUNNEL-URL:10000 -> Python FastAPI (8000)
sudo tailscale funnel --bg --https=10000 http://127.0.0.1:8000
```

*(Note: Keep the **Admin dashboard** on port `3000` private using `tailscale serve`—see Section 9—rather than exposing it to the public internet.)*

#### Pattern 2: Path-Based Routing on Port 443 (`--set-path`)

You can share port `443` across multiple local apps by mounting them on different URL paths:

```bash
# Route root "/" to React frontend (5173)
sudo tailscale funnel --bg --set-path=/ http://127.0.0.1:5173

# Route "/api" to Express backend (4000)
sudo tailscale funnel --bg --set-path=/api http://127.0.0.1:4000

# Route "/py" to Python FastAPI (8000)
sudo tailscale funnel --bg --set-path=/py http://127.0.0.1:8000
```

#### Pattern 3: Local Reverse Proxy (Nginx or Caddy) Behind a Single Funnel Listener

If you need more than 3 separate ports, custom path rewriting (e.g., stripping `/api` before forwarding), WebSocket fine-tuning, or custom security headers, run **Nginx** or **Caddy** locally on port `8080` and point a single Funnel listener to `http://127.0.0.1:8080`:

```bash
sudo tailscale funnel --bg --https=443 http://127.0.0.1:8080
```

Example **Nginx** configuration (`/etc/nginx/sites-available/funnel-router`):

```nginx
server {
    listen 127.0.0.1:8080;

    location / {
        proxy_pass http://127.0.0.1:5173;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:4000/;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /py/ {
        proxy_pass http://127.0.0.1:8000/;
        proxy_set_header Host $host;
    }
}
```

---

## 8. Security and Best Practices

> [!CAUTION]
> **A public Funnel URL is NOT an authentication mechanism.** Even if you don't share the URL, automated scanners, Certificate Transparency logs (every Let's Encrypt certificate for `*.ts.net` is logged publicly!), and bots can discover and probe your URL within minutes.

### Responsibility Split: Tailscale vs. Your Application

| Security Layer | Handled by Tailscale Funnel? | Must Be Implemented by Your App? |
| :--- | :---: | :---: |
| Public HTTPS / TLS encryption & cert renewal | **Yes** | No (keep local app on `127.0.0.1` HTTP) |
| Hiding your home/office public IP | **Yes** | No |
| User authentication (JWT, sessions, API keys) | **No** | **Yes** |
| Rate limiting & brute-force protection | **No** | **Yes** |
| Input validation, CORS, security headers | **No** | **Yes** |
| Protecting `/admin` or database endpoints | **No** (unless kept on `tailscale serve`) | **Yes** |

### Essential Hardening Checklist

* **Never expose databases or caches publicly:** Never run `tailscale funnel` on MySQL (`3306`), PostgreSQL (`5432`), MongoDB (`27017`), or Redis (`6379`).
* **Keep admin dashboards off Funnel:** Use `tailscale serve` (private to your Tailnet) for admin UIs, or enforce strong MFA/JWT authentication.
* **Use Environment Variables:** Store API keys, JWT secrets, and database credentials in `.env` files (never hardcode them in `server.js` or commit them to Git).
* **Limit Request Body Size:** Prevent memory exhaustion attacks with `express.json({ limit: '10kb' })`.
* **Use `helmet`, `cors`, and `express-rate-limit`:** Set secure HTTP headers, restrict allowed origins, and throttle abusive clients.
* **Disable Debug Endpoints:** Never expose `/debug`, `/env`, stack traces, or Swagger/OpenAPI docs in production without authentication.

### Secure Express.js Example (`secure-server.js`)

```bash
npm install express helmet cors express-rate-limit
```

```javascript
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');
const rateLimit = require('express-rate-limit');

const app = express();
const PORT = process.env.PORT || 4000;
const API_KEY = process.env.API_KEY; // Set via environment variable!

// 1. Trust Tailscale's local reverse proxy so req.ip reflects forwarded headers accurately
app.set('trust proxy', 1);

// 2. Security headers
app.use(helmet());

// 3. Strict CORS (replace with your actual allowed frontend origin)
app.use(cors({
  origin: process.env.ALLOWED_ORIGIN || false,
  methods: ['GET', 'POST'],
}));

// 4. Limit JSON payload size
app.use(express.json({ limit: '10kb' }));

// 5. Rate limiting (100 requests per 15 minutes per IP)
const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 100,
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: 'Too many requests, please try again later.' },
});
app.use('/api/', apiLimiter);

// 6. API Key Authentication Middleware (or use JWT verification for user sessions)
function requireApiKey(req, res, next) {
  const providedKey = req.header('x-api-key');
  if (!API_KEY || providedKey !== API_KEY) {
    return res.status(401).json({ error: 'Unauthorized' });
  }
  next();
}

// Public health check (minimal info, no secrets)
app.get('/health', (req, res) => {
  res.status(200).json({ status: 'ok' });
});

// Protected route
app.get('/api/protected-data', requireApiKey, (req, res) => {
  res.status(200).json({ secret: 'Authenticated data access granted' });
});

// 7. Generic error handler (never leak stack traces to public visitors)
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: 'Internal server error' });
});

app.listen(PORT, '127.0.0.1', () => {
  console.log(`Secure API listening on http://127.0.0.1:${PORT}`);
});
```

---

## 9. Funnel vs Serve

Tailscale provides two related commands for exposing local services: `tailscale serve` and `tailscale funnel`.

| Feature | Normal Tailscale Networking | Tailscale Serve | Tailscale Funnel |
| :--- | :--- | :--- | :--- |
| **Who can access it?** | Only devices in your Tailnet | Only devices in your Tailnet | **Anyone on the public internet** |
| **Visitor needs Tailscale?** | Yes | Yes | **No** |
| **URL / Address** | `100.x.y.z:PORT` or `http://device:PORT` | `https://<device>.<tailnet>.ts.net` | `https://<device>.<tailnet>.ts.net` |
| **Automatic HTTPS?** | No (raw WireGuard traffic) | **Yes** | **Yes** |
| **Allowed Ports** | Any port | Any port | **Only `443`, `8443`, `10000`** |
| **Requires `funnel` ACL?** | No | No | **Yes** (`nodeAttrs`) |

* **Why Serve is private while Funnel is public:** `tailscale serve` binds your HTTPS reverse proxy *only* to your Tailnet's private `100.x` interface—external internet traffic never reaches it. `tailscale funnel` additionally registers public DNS and routes traffic from Tailscale's public ingress relays.
* **When to use Serve:** Exposing an internal **Admin Dashboard** (`http://127.0.0.1:3000`), Grafana, Portainer, or a staging database UI that only you or your team should reach over HTTPS.
* **When to use Funnel:** Receiving **GitHub/Stripe webhooks**, sharing a live **client demo**, or letting external mobile testers hit your API without installing Tailscale.

---

## 10. Common Errors and Troubleshooting

### 1. Funnel is not enabled
* **What it means:** Funnel has not been turned on for your node or Tailnet.
* **Common causes:** First-time setup without approving Funnel in the admin console or ACL.
* **Diagnostic:** `tailscale funnel status`
* **Fix:** Run `tailscale funnel --bg 4000` (or `sudo tailscale funnel --bg 4000` on Linux) and follow any approval link printed in the terminal.
* **Verify:** `tailscale funnel status` shows `(Funnel on)`.

### 2. MagicDNS is disabled
* **What it means:** Your Tailnet does not have MagicDNS active, so `.ts.net` hostnames cannot be generated.
* **Common causes:** MagicDNS was turned off in the Tailscale Admin Console.
* **Diagnostic:** `tailscale status` (check if a `.ts.net` DNS name appears) or check **Admin Console → DNS**.
* **Fix:** Go to [https://login.tailscale.com/admin/dns](https://login.tailscale.com/admin/dns) and click **Enable MagicDNS**.
* **Verify:** `tailscale status --json | grep MagicDNSSuffix` (Linux) or `tailscale funnel status`.

### 3. HTTPS certificates are unavailable
* **What it means:** Tailscale cannot provision a TLS certificate for your `*.ts.net` domain.
* **Common causes:** HTTPS Certificates are disabled in Admin Console, or Let's Encrypt rate limit was hit.
* **Diagnostic:** `tailscale funnel --bg 4000` prints `HTTPS is not enabled on your tailnet`.
* **Fix:** Go to **Admin Console → DNS → HTTPS Certificates** and click **Enable HTTPS**.
* **Verify:** `tailscale funnel status` succeeds without certificate warnings.

### 4. Funnel permission is missing
* **What it means:** Your Tailnet's **ACL** (Access Control List) policy does not grant your user or device the `funnel` node attribute.
* **Common causes:** Missing `nodeAttrs` block in Access Controls, or restricted to a tag/group your device doesn't have.
* **Diagnostic:** CLI reports `Funnel not available: node is not allowed to use Funnel`.
* **Fix:** In **Admin Console → Access Controls**, add `"attr": ["funnel"]` under `nodeAttrs` for `autogroup:member` (or your device's tag).
* **Verify:** Re-run `tailscale funnel --bg 4000`.

### 5. DNS has not propagated
* **What it means:** The `*.ts.net` public DNS record is newly created and hasn't updated on your external resolver yet.
* **Common causes:** Enabling Funnel for the very first time (can take up to **10 minutes**).
* **Diagnostic:** `nslookup YOUR-FUNNEL-URL 8.8.8.8` (Windows/Linux) returns `NXDOMAIN`.
* **Fix:** Wait 5–10 minutes and flush local DNS cache (`ipconfig /flushdns` on Windows).
* **Verify:** `nslookup YOUR-FUNNEL-URL 8.8.8.8` returns an IP address.

### 6. Port is already in use
* **What it means:** Another process is already bound to local port `4000` (when starting Node.js), or another Funnel/Serve rule is already bound to public port `443`.
* **Common causes:** An old Node.js instance is still running, or another app occupies port `4000`.
* **Diagnostic:**
  * Windows: `netstat -ano | findstr :4000`
  * Linux: `ss -tulpn | grep 4000`
* **Fix:** Stop the conflicting process or change your app's port, or run `tailscale funnel reset` if resetting Funnel listeners.
* **Verify:** `curl http://127.0.0.1:4000/health` responds from your intended app.

### 7. Node.js application is not running
* **What it means:** Tailscale Funnel is active, but nothing is listening on `127.0.0.1:4000`.
* **Common causes:** Node.js crashed, terminal was closed, or server didn't auto-start after reboot.
* **Diagnostic:** `curl.exe http://127.0.0.1:4000/health` fails locally.
* **Fix:** Start your app (`pm2 start server.js` or `node server.js`).
* **Verify:** `curl.exe http://127.0.0.1:4000/health` returns `200 OK`.

### 8. Connection refused
* **What it means:** The target port is not accepting TCP connections.
* **Common causes:** Node.js is stopped, or Node.js is listening on a different port or IPv6-only (`::1`) while Funnel targets `127.0.0.1`.
* **Diagnostic:** `curl -v http://127.0.0.1:4000` returns `Connection refused`.
* **Fix:** Ensure Express explicitly listens on `127.0.0.1` and port `4000`: `app.listen(4000, '127.0.0.1')`.
* **Verify:** `curl http://127.0.0.1:4000/health` succeeds.

### 9. `502 Bad Gateway` or `503 Service Unavailable` errors
* **What it means:** Funnel reached your machine, but your local backend (`127.0.0.1:4000`) failed to respond (`502`) or the Funnel ingress could not reach your node (`503`).
* **Common causes:** `502`: Node.js is down or crashed. `503`: Your machine is offline, asleep, or `tailscaled` is stopped.
* **Diagnostic:** Check `tailscale status` and `curl http://127.0.0.1:4000/health`.
* **Fix:** For `502`, restart Node.js. For `503`, wake the machine, check internet connectivity, and restart `Tailscale` / `tailscaled`.
* **Verify:** `curl https://YOUR-FUNNEL-URL/health` returns `200 OK`.

### 10. Tailscale is disconnected
* **What it means:** Your node is logged out, stopped, or has lost its Tailnet session.
* **Common causes:** Service stopped, key expired, or `tailscale down` was run.
* **Diagnostic:** `tailscale status` prints `Tailscale is stopped.` or `Logged out.`.
* **Fix:**
  * Windows: `Start-Service Tailscale; tailscale up`
  * Linux: `sudo systemctl start tailscaled && sudo tailscale up`
* **Verify:** `tailscale status` shows your node online.

### 11. Funnel URL does not open
* **What it means:** Browser times out or shows a connection/TLS error.
* **Common causes:** DNS still propagating, wrong port in URL (only `443`, `8443`, `10000` work), or Funnel not started.
* **Diagnostic:** `tailscale funnel status` and `curl.exe -v https://YOUR-FUNNEL-URL`.
* **Fix:** Confirm Funnel is active on `--https=443` and wait up to 10 minutes for initial DNS propagation.
* **Verify:** `curl.exe -I https://YOUR-FUNNEL-URL` returns HTTP headers.

### 12. Funnel works locally (`127.0.0.1`) but not from mobile data
* **What it means:** Your app runs locally, but public traffic isn't reaching it.
* **Common causes:** You ran `tailscale serve` (private) instead of `tailscale funnel` (public), or DNS hasn't propagated to your mobile carrier yet.
* **Diagnostic:** `tailscale funnel status` (verify it says `(Funnel on)`, not just Serve).
* **Fix:** Run `tailscale funnel --bg 4000` (or `sudo tailscale funnel --bg 4000` on Linux).
* **Verify:** Test `https://YOUR-FUNNEL-URL/health` on your phone with Wi-Fi disabled.

### 13. Funnel stops after restarting Windows
* **What it means:** Either `Tailscale` service didn't start, Funnel wasn't run with `--bg`, or Node.js didn't auto-start.
* **Common causes:** Used foreground `tailscale funnel 4000` instead of `--bg`, or Node.js isn't managed as a startup task/service.
* **Diagnostic:** `Get-Service Tailscale`, `tailscale funnel status`, and `curl.exe http://127.0.0.1:4000/health`.
* **Fix:** Set Tailscale service to Automatic, run `tailscale funnel --bg 4000`, and configure Task Scheduler/NSSM for Node.js.
* **Verify:** Reboot Windows and test `https://YOUR-FUNNEL-URL/health` without opening a terminal.

### 14. Linux daemon (`tailscaled`) is inactive
* **What it means:** The `tailscaled` background service is stopped or failed.
* **Common causes:** Service not enabled for boot (`systemctl enable`) or crashed.
* **Diagnostic:** `sudo systemctl status tailscaled` and `journalctl -u tailscaled -n 50 --no-pager`.
* **Fix:** `sudo systemctl enable --now tailscaled`.
* **Verify:** `sudo systemctl is-active tailscaled` outputs `active`.

### 15. Firewall problems
* **What it means:** Outbound WireGuard/HTTPS traffic from `tailscaled` is blocked by a strict host or corporate firewall.
* **Common causes:** Windows Defender Firewall or corporate network blocking outbound UDP/41641 and HTTPS/443.
* **Diagnostic:** `tailscale netcheck` (tests UDP, NAT, and DERP relay reachability).
* **Fix:** Allow `tailscaled` / `Tailscale` outbound access on HTTPS port `443` (TCP) and UDP `41641` in your firewall.
* **Verify:** `tailscale netcheck` reports successful DERP latency.

### 16. CGNAT and NAT traversal issues
* **What it means:** Direct peer-to-peer UDP hole punching failed due to strict ISP CGNAT.
* **Common causes:** Mobile hotspots, cellular routers, or restrictive ISP NATs.
* **Diagnostic:** `tailscale status` shows `relay "..."` instead of `direct ...`.
* **Fix:** No action usually required—Tailscale automatically falls back to DERP relays over HTTPS `443`.
* **Verify:** `curl https://YOUR-FUNNEL-URL/health` still responds normally.

### 17. Authentication and access-control problems
* **What it means:** Node key expired, or ACL policy blocks Funnel.
* **Common causes:** Default node key expiry (180 days) or missing `nodeAttrs` Funnel rule.
* **Diagnostic:** `tailscale status` shows `Key expired` or `NeedsLogin`.
* **Fix:** Re-authenticate with `tailscale up` (or disable key expiry for servers in Admin Console), and verify `nodeAttrs` in Access Controls.
* **Verify:** `tailscale status` shows your device online and `tailscale funnel status` shows `(Funnel on)`.

---

## 11. Daily Administration Command Reference

| Task | Windows PowerShell | Ubuntu / Debian Linux Bash | Purpose |
| :--- | :--- | :--- | :--- |
| **Verify Install** | `tailscale version` | `tailscale version` | Prints installed Tailscale client & daemon version |
| **Login / Auth** | `tailscale up` | `sudo tailscale up` | Connects device and opens browser login |
| **Device Status** | `tailscale status` | `tailscale status` | Shows Tailnet devices and connection state |
| **Tailscale IP** | `tailscale ip -4` | `tailscale ip -4` | Prints this machine's `100.x` IPv4 address |
| **Enable Funnel** | `tailscale funnel --bg 4000` | `sudo tailscale funnel --bg 4000` | Exposes local port `4000` publicly in background |
| **Funnel Status** | `tailscale funnel status` | `sudo tailscale funnel status` | Displays active public Funnel URLs and targets |
| **Disable Funnel** | `tailscale funnel --https=443 off` | `sudo tailscale funnel --https=443 off` | Turns off public Funnel on port `443` |
| **Reset Funnel** | `tailscale funnel reset` | `sudo tailscale funnel reset` | Clears all Funnel and Serve configurations |
| **Restart Service** | `Restart-Service Tailscale` *(Admin)* | `sudo systemctl restart tailscaled` | Restarts the Tailscale background daemon |
| **Stop Service** | `Stop-Service Tailscale` *(Admin)* | `sudo systemctl stop tailscaled` | Stops Tailscale VPN & Funnel completely |
| **Start Service** | `Start-Service Tailscale` *(Admin)* | `sudo systemctl start tailscaled` | Starts the Tailscale background daemon |
| **View Logs** | `Get-WinEvent -LogName Application -MaxEvents 20 \| Where-Object {$_.ProviderName -like "*Tailscale*"}` | `journalctl -u tailscaled -n 50 --no-pager` | Inspects Tailscale service logs |
| **Reboot Check** | `Get-Service Tailscale; tailscale funnel status` | `sudo systemctl status tailscaled && sudo tailscale funnel status` | Verifies service and Funnel survived reboot |

---

## 12. Practical Real-World Scenarios

1. **Hosting a Node.js API from a Windows laptop:**
   Start Express on `127.0.0.1:4000`, run `tailscale funnel --bg 4000` in PowerShell, get your URL with `tailscale funnel status`, and verify with `curl.exe https://YOUR-FUNNEL-URL/health`.
2. **Hosting a Node.js API from an Ubuntu VPS:**
   Install Tailscale (`curl -fsSL https://tailscale.com/install.sh | sh`), run `sudo tailscale up`, start Express with `pm2 start server.js && pm2 startup && pm2 save`, then run `sudo tailscale funnel --bg 4000`. Verify with `curl https://YOUR-FUNNEL-URL/health`.
3. **Sharing a development server with a client:**
   Run your local app on port `3000`, execute `tailscale funnel --bg 3000`, share the `https://YOUR-FUNNEL-URL` link, and when the demo ends, run `tailscale funnel reset` to close public access immediately.
4. **Receiving GitHub webhooks:**
   Start your webhook receiver on port `4000`, expose it with `tailscale funnel --bg 4000`, paste `https://YOUR-FUNNEL-URL/webhook` into GitHub Repository → **Settings → Webhooks**, and verify deliveries show `200 OK` in GitHub's **Recent Deliveries** tab.
5. **Testing an API from an Android phone:**
   Expose port `4000` via `tailscale funnel --bg 4000`. Turn **off** Wi-Fi on your Android phone (using cellular data), open Chrome, and visit `https://YOUR-FUNNEL-URL/api/status`.
6. **Exposing a local React application (Vite on port `5173`):**
   Start Vite (`npm run dev -- --host 127.0.0.1 --port 5173`), run `tailscale funnel --bg 5173`, and open `https://YOUR-FUNNEL-URL` externally. *(Note: If Vite blocks unknown hosts, configure `server.allowedHosts` in `vite.config.js`.)*
7. **Exposing a Python FastAPI backend (port `8000`):**
   Run `uvicorn main:app --host 127.0.0.1 --port 8000`, then run `tailscale funnel --bg 8000` (or `sudo tailscale funnel --bg 8000` on Linux). Verify with `curl https://YOUR-FUNNEL-URL/docs`.
8. **Moving a laptop from home Wi-Fi to office Wi-Fi:**
   No command changes needed. Once connected to office Wi-Fi, wait ~5 seconds for `tailscaled` to reconnect, then verify with `tailscale status` and `curl https://YOUR-FUNNEL-URL/health`.
9. **Changing an ISP or public IP:**
   No Funnel reconfiguration needed. Verify `tailscale status` shows your node online and test `curl https://YOUR-FUNNEL-URL/health` externally.
10. **Restarting the computer while preserving Funnel configuration:**
    Ensure Funnel was started with `--bg`, Tailscale service is set to auto-start, and Node.js is managed by PM2/NSSM/Task Scheduler. After reboot, verify `tailscale funnel status` and `curl https://YOUR-FUNNEL-URL/health`.

---

## 13. Performance, Reliability and Limitations

* **Direct Connectivity vs. DERP Relays:** Tailscale prefers direct WireGuard UDP connections for low latency. When behind strict NAT/CGNAT, traffic routes through Tailscale's **DERP** relays (and public Funnel traffic always enters via Tailscale's **Funnel ingress nodes**), which adds extra network hops and latency compared to a direct cloud server.
* **Bandwidth Limitations:** Tailscale enforces **non-configurable bandwidth limits** on Funnel traffic. Do not use Funnel for streaming large video files, hosting public file mirrors, or high-volume media downloads.
* **Availability Dependencies:** Your public URL depends on *all* of the following being online simultaneously: (1) your computer's power and OS, (2) your local internet connection, (3) `tailscaled`, (4) your Node.js process, and (5) Tailscale's Funnel ingress infrastructure.
* **What happens when the host computer shuts down or sleeps?** Visitors immediately receive `503 Service Unavailable` or connection timeouts until the computer wakes up and reconnects.
* **Not a Managed Production Hosting Service:** Funnel is a **beta** feature with **no uptime SLA** and **no guaranteed bandwidth**.
* **Uptime Monitoring:** You can monitor `/health` externally using tools like UptimeRobot, Better Stack, or Healthchecks.io to get alerts if your home/VPS node goes offline.
* **When to Move to a VPS or Cloud Hosting:** Migrate to a dedicated VPS (with Nginx/Caddy) or managed cloud platform (Render, Railway, Fly.io, AWS, etc.) when you need **99.9%+ uptime SLA**, **custom domain names**, **high bandwidth**, **horizontal scaling**, or **zero dependence on your personal hardware**.

---

## 14. Final Deployment Checklist

Use this checklist before sharing your Funnel URL externally:

- [ ] Tailscale installed (`tailscale version`)
- [ ] Correct Tailnet authenticated (`tailscale status`)
- [ ] Device registered and online (`tailscale ip -4`)
- [ ] MagicDNS enabled in Tailscale Admin Console
- [ ] HTTPS Certificates enabled in Tailscale Admin Console
- [ ] Funnel permissions (`nodeAttrs` with `"funnel"`) enabled in Access Controls
- [ ] Node.js application running and bound to `127.0.0.1:4000`
- [ ] Local health endpoint working (`http://127.0.0.1:4000/health`)
- [ ] Funnel running in background mode (`tailscale funnel --bg 4000`)
- [ ] Public HTTPS URL tested externally (e.g., phone on mobile data)
- [ ] Authentication, rate limiting, Helmet, and CORS enabled on public API routes
- [ ] Application and Tailscale logs working (`pm2 logs` / `journalctl -u tailscaled`)
- [ ] Restart and full system reboot tested

---

## 15. Official Documentation References

* **Tailscale Funnel Overview & Requirements:** [https://tailscale.com/docs/features/tailscale-funnel](https://tailscale.com/docs/features/tailscale-funnel)
* **Tailscale Funnel CLI Reference:** [https://tailscale.com/docs/reference/tailscale-cli/funnel](https://tailscale.com/docs/reference/tailscale-cli/funnel)
* **Tailscale Funnel Examples:** [https://tailscale.com/docs/reference/examples/funnel](https://tailscale.com/docs/reference/examples/funnel)
* **Tailscale Serve Overview:** [https://tailscale.com/docs/features/tailscale-serve](https://tailscale.com/docs/features/tailscale-serve)
* **Tailscale Firewall Ports & NAT Traversal FAQ:** [https://tailscale.com/docs/reference/faq/firewall-ports](https://tailscale.com/docs/reference/faq/firewall-ports)
