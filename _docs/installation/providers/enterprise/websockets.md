---
layout: single
type: docs
permalink: /docs/installation/providers/enterprise/websockets/
redirect_from:
  - /theme-setup/
last_modified_at: 2026-12-18
last_modified_by: Sivakumar
toc: true
title: Enabling WebSockets in Faveo Helpdesk (Laravel Reverb)
meta_title: "Enable WebSockets in Faveo | Faveo Docs"
description: "Configure WebSockets and Laravel Reverb for Faveo Helpdesk to support real-time communication in your self-hosted installation."
---

<img alt="WebSocket" src="https://upload.wikimedia.org/wikipedia/commons/c/cd/WebSocket_colored_logo.svg" width="150" height="150" />


## Introduction

This guide walks you through enabling WebSocket (realtime) support in Faveo Helpdesk using **Laravel Reverb**, **Redis**, **Supervisor** and **Apache** (Nginx is also covered).

Reverb replaces the earlier **Socket.IO + Node.js** setup, so **Node.js is no longer required** on the server.

The following features depend on WebSockets:

- Live Chat
- Live ticket updates in the agent panel
- RMM live terminal and device status

---

## Before You Start

Make sure the following are true:

- Faveo is installed at `/var/www/faveo`.
- Faveo is served over **HTTPS at the domain root**, for example `https://support.example.com`.
- You have `sudo` access to the server.

> **Good to know:** Reverb is already bundled with Faveo. There is nothing extra to download or install for it.

> **Sub-folder installs are not supported.** If Faveo is installed in a sub-folder (for example `https://example.com/helpdesk/public`), realtime features will not work out of the box. Browsers, the Live Chat widget and RMM agents always connect to `/app` at the **domain root**. In this case realtime works only if your web server forwards `/app` at the domain root to Reverb. The **System Health** page will show a warning for such installs.

### Quick overview of the steps

| Step | What you do |
|------|-------------|
| 1 | Install `msitools` (needed by the RMM plugin) |
| 2 | Enable the PHP Redis extension |
| 3 | Install and start Redis |
| 4 | Add the Reverb settings to `.env` |
| 5 | Configure Apache (or Nginx) to forward WebSocket traffic |
| 6 | Run Reverb with Supervisor |
| 7 | Restart the queue worker |
| 8 | Verify everything works |
| 9 | Remove the old Socket.IO setup (only if upgrading) |

### Choose your operating system

Follow **only one** of the two sections below, from Step 1 to Step 9:

- [**Debian Based Systems**](#debian-based-systems) – Ubuntu, Debian
- [**RedHat Based Systems**](#redhat-based-systems) – RHEL, Alma Linux, Rocky Linux

> **How the web server connects to Reverb:** Browsers connect to `wss://your-domain/app` on port **443**. The web server forwards those connections internally to Reverb on port **8080**. Because of this, **you do not need to open port 8080 in the firewall**.

---

## Debian Based Systems

**For Ubuntu and Debian.** Run every command in this section on your server, in order.

### Step 1: Install msitools (for the RMM Plugin) {#deb-step-1}

The Faveo **RMM plugin** uses `msitools` to prepare the Windows agent installer (`.msi` file).

```
sudo apt update
sudo apt install -y msitools
```

**Verify:**

```
msiinfo --version
```

You should see a line like `msiinfo (msitools) version 0.10x`. If you see `command not found`, the installation did not complete. Run the install commands again and check the output for errors.

### Step 2: Enable the PHP Redis Extension {#deb-step-2}

Check whether the Redis extension is already enabled:

```
php -m | grep redis
```

If you see `redis` in the output, go to Step 3. If nothing is shown, continue below.

First check which PHP version Faveo runs on:

```
php -v
```

Install the Redis extension **for that exact version**. The example below is for PHP 8.4, the version used in the Faveo installation guides. Replace `8.4` if your version is different.

```
sudo apt install php8.4-redis
sudo systemctl restart php8.4-fpm
sudo systemctl restart apache2
```

> If you use Nginx, restart `nginx` instead of `apache2`.

> **Warning:** Do **not** run `sudo apt install php-redis` (without a version number). With the PHP repositories used by Faveo (`ppa:ondrej/php` and `packages.sury.org`), it installs the newest PHP release (for example PHP 8.5) and switches the server's `php` command to it. Faveo commands then fail with errors such as `Call to undefined function mb_split()`.
>
> If this has already happened, switch back to the correct version:
>
> ```
> sudo apt install php8.4-redis
> sudo update-alternatives --set php /usr/bin/php8.4
> ```

**Verify:** run `php -m | grep redis` again. It should now show `redis`.

### Step 3: Install and Start Redis Server {#deb-step-3}

```
sudo apt update
sudo apt install redis-server
sudo systemctl enable --now redis-server
sudo systemctl status redis-server
```

**Verify:** the status should show **active (running)**. You can also run `redis-cli ping`, which should reply with `PONG`.

### Step 4: Configure Reverb in the `.env` File {#deb-step-4}

**1. Generate the key and secret.** Run the command below **twice**. The first value is your app **key**, and the second is your app **secret**. Save both somewhere safe.

```
openssl rand -hex 16
```

**2. Open the Faveo `.env` file:**

```
sudo nano /var/www/faveo/.env
```

**3. Add the following block at the end of the file.** Replace `<generated key>` and `<generated secret>` with the two values from point 1. `REVERB_APP_ID` can be any number.

```
REVERB_APP_ID=202627
REVERB_APP_KEY=<generated key>
REVERB_APP_SECRET=<generated secret>
REVERB_HOST=127.0.0.1
REVERB_PORT=8080
REVERB_SCHEME=http
REVERB_SERVER_HOST=0.0.0.0
REVERB_SERVER_PORT=8080
```

See [What the Reverb settings mean](#what-the-reverb-settings-mean) for an explanation of each line.

> **Important:** Do **not** change `BROADCAST_DRIVER`. Faveo automatically selects Reverb for its realtime features.

**4. Clear the cached configuration** so that Faveo reads the new values:

```
cd /var/www/faveo
sudo -u www-data php artisan config:clear
```

### Step 5: Configure the Web Server for WebSockets {#deb-step-5}

Follow **Option A** if you use Apache, or **Option B** if you use Nginx.

#### Option A: Apache (Debian / Ubuntu)

**1. Enable the required modules and restart Apache:**

```
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod proxy_wstunnel
sudo a2enmod rewrite
sudo systemctl restart apache2
```

**2. Edit the SSL virtual host file:**

```
sudo nano /etc/apache2/sites-available/faveo-ssl.conf
```

> If you set up SSL with Certbot, the file may be named `/etc/apache2/sites-available/faveo-le-ssl.conf`. Use the file that contains your `<VirtualHost *:443>` section.

**3. Add this block inside the `<VirtualHost *:443>` section:**

```
# Reverb WebSocket proxy
# Only WebSocket upgrade requests to /app/ are sent to Reverb.
# Normal HTTP requests continue to Faveo untouched.
RewriteEngine On
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteCond %{HTTP:Connection} upgrade [NC]
RewriteRule ^/app/(.*) ws://127.0.0.1:8080/app/$1 [P,L]
```

**4. Test the configuration and reload Apache:**

```
sudo apachectl configtest
sudo systemctl reload apache2
```

`configtest` should return **Syntax OK** before you reload.

#### Option B: Nginx (Debian / Ubuntu)

**1. Open your Faveo site configuration**, usually:

```
sudo nano /etc/nginx/sites-available/faveo.conf
```

**2. Add this block inside the HTTPS `server { }` block:**

```
location /app {
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 60m;
    proxy_pass http://127.0.0.1:8080;
}
```

**3. Test the configuration and reload Nginx:**

```
sudo nginx -t
sudo systemctl reload nginx
```

### Step 6: Run Reverb with Supervisor {#deb-step-6}

Supervisor keeps the Reverb server running in the background and restarts it automatically if it stops.

**1. Make sure Supervisor is installed:**

```
sudo apt install supervisor
```

**2. Create the Reverb configuration file:**

```
sudo nano /etc/supervisor/conf.d/faveo-reverb.conf
```

**3. Paste the following content:**

```
[program:faveo-reverb]
process_name=%(program_name)s
command=php /var/www/faveo/artisan reverb:start --host=0.0.0.0 --port=8080
directory=/var/www/faveo
autostart=true
autorestart=true
startretries=10
startsecs=3
stopwaitsecs=10
user=www-data
redirect_stderr=true
stdout_logfile=/var/www/faveo/storage/logs/reverb.log
stdout_logfile_maxbytes=10MB
```

**4. Load the new configuration and start Reverb:**

```
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start faveo-reverb
```

**Verify:**

```
sudo supervisorctl status faveo-reverb
```

The status should show **RUNNING**.

### Step 7: Restart the Queue Worker {#deb-step-7}

Queue workers read the `.env` file only when they start. Restart Horizon so it picks up the new Reverb credentials:

```
sudo supervisorctl restart faveo-Horizon
```

> **Note:** Supervisor program names are case-sensitive. The Faveo Redis guides name the Horizon program `faveo-Horizon`. If yours has a different name, run `sudo supervisorctl status` to see the exact name and use that.

### Step 8: Verify the Setup {#deb-step-8}

Complete the checks in [Verify the Setup (all OS)](#verify-the-setup-all-os).

### Step 9: Remove the Old Socket.IO Setup (Upgrades Only) {#deb-step-9}

Skip this step on a fresh installation. If your server was previously set up with the older Socket.IO guide:

**1. Remove the old Supervisor programs.** Delete the `faveo-websockets-subscribe` and `faveo-websockets-node` programs from the files in `/etc/supervisor/conf.d/`.

**2. Remove the old proxy rules.** Delete the `/fc/` `ProxyPass`, `ProxyPassReverse` and `RewriteRule` lines from your Apache configuration file. (On Nginx, remove the `location /fc/ { ... }` block.)

**3. Apply the changes:**

```
sudo supervisorctl reread
sudo supervisorctl update
sudo systemctl reload apache2
```

> On Nginx, run `sudo systemctl reload nginx` instead of reloading Apache.

🎉 WebSockets are now enabled on your Debian / Ubuntu server.

---

## RedHat Based Systems

**For RHEL, Alma Linux and Rocky Linux.** Run every command in this section on your server, in order.

### Step 1: Install msitools (for the RMM Plugin) {#rhel-step-1}

The Faveo **RMM plugin** uses `msitools` to prepare the Windows agent installer (`.msi` file).

**RHEL / Alma 8 and 9:** `msitools` comes from the **EPEL** repository. The first command adds EPEL (if it is already installed, it simply says so).

```
sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-$(rpm -E %rhel).noarch.rpm
sudo dnf install -y msitools
```

> **RHEL / Alma 10:** `msitools` is not yet available in EPEL 10, so this step cannot be completed on version 10 for now.

**Verify:**

```
msiinfo --version
```

You should see a line like `msiinfo (msitools) version 0.10x`. If you see `command not found`, the installation did not complete. Run the install commands again and check the output for errors.

### Step 2: Enable the PHP Redis Extension {#rhel-step-2}

Check whether the Redis extension is already enabled:

```
php -m | grep redis
```

If you see `redis` in the output, go to Step 3. If nothing is shown, install it:

```
sudo dnf install -y php-redis
sudo systemctl restart php-fpm
sudo systemctl restart httpd
```

> If you use Nginx, restart `nginx` instead of `httpd`.

**Verify:** run `php -m | grep redis` again. It should now show `redis`.

### Step 3: Install and Start Redis Server {#rhel-step-3}

**Version 8 and 9:**

```
sudo dnf install -y redis
sudo systemctl enable --now redis
sudo systemctl status redis
```

> **RHEL 8 / 9 only:** if `dnf install -y redis` fails with `Unable to find a match: redis`, the RHEL AppStream repository is not available on the server (for example, the system is not registered with Red Hat). Use the version 10 method below instead, replacing `remi-release-10.rpm` with `remi-release-8.rpm` or `remi-release-9.rpm`.

**Version 10:**

Version 10 no longer ships Redis in its own repositories, so a plain `dnf install redis` fails with `Unable to find a match: redis`. Install Redis from the **Remi modular repository** instead (the same method the Faveo installation script uses):

```
sudo dnf install -y epel-release
sudo dnf install -y https://rpms.remirepo.net/enterprise/remi-release-10.rpm
sudo dnf config-manager --set-enabled remi-modular
sudo dnf module reset redis -y
sudo dnf module enable -y redis:remi-8.0
sudo dnf install -y redis
sudo systemctl enable --now redis
sudo systemctl status redis
```

> On RHEL 10, if `dnf install -y epel-release` is not found, use: `sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm`. If the Remi repository is already installed (it is on servers set up with the Faveo installation guide), the `remi-release-10.rpm` line simply reports it as already installed.

**Verify:** the status should show **active (running)**. You can also run `redis-cli ping`, which should reply with `PONG`.

### Step 4: Configure Reverb in the `.env` File {#rhel-step-4}

**1. Generate the key and secret.** Run the command below **twice**. The first value is your app **key**, and the second is your app **secret**. Save both somewhere safe.

```
openssl rand -hex 16
```

**2. Open the Faveo `.env` file:**

```
sudo nano /var/www/faveo/.env
```

**3. Add the following block at the end of the file.** Replace `<generated key>` and `<generated secret>` with the two values from point 1. `REVERB_APP_ID` can be any number.

```
REVERB_APP_ID=202627
REVERB_APP_KEY=<generated key>
REVERB_APP_SECRET=<generated secret>
REVERB_HOST=127.0.0.1
REVERB_PORT=8080
REVERB_SCHEME=http
REVERB_SERVER_HOST=0.0.0.0
REVERB_SERVER_PORT=8080
```

See [What the Reverb settings mean](#what-the-reverb-settings-mean) for an explanation of each line.

> **Important:** Do **not** change `BROADCAST_DRIVER`. Faveo automatically selects Reverb for its realtime features.

**4. Clear the cached configuration** so that Faveo reads the new values. If you run Nginx, use `nginx` instead of `apache`:

```
cd /var/www/faveo
sudo -u apache php artisan config:clear
```

### Step 5: Configure the Web Server for WebSockets {#rhel-step-5}

Follow **Option A** if you use Apache, or **Option B** if you use Nginx.

#### Option A: Apache (RHEL / Alma / Rocky)

**1. Check the required modules are loaded.** On RedHat based systems the proxy and rewrite modules come with the `httpd` package and are usually loaded by default:

```
httpd -M | grep -E 'proxy_module|proxy_http_module|proxy_wstunnel_module|rewrite_module'
```

You should see all four modules. If any are missing, open `/etc/httpd/conf.modules.d/00-proxy.conf` (proxy modules) or `/etc/httpd/conf.modules.d/00-base.conf` (rewrite module), remove the `#` in front of the matching `LoadModule` line, and restart Apache:

```
sudo systemctl restart httpd
```

**2. Allow Apache to connect to Reverb (SELinux).** Check the SELinux mode:

```
getenforce
```

If it shows `Enforcing`, run:

```
sudo setsebool -P httpd_can_network_connect 1
```

**3. Edit the SSL virtual host file:**

```
sudo nano /etc/httpd/conf.d/faveo-ssl.conf
```

> If you set up SSL with Certbot, the file may be named `/etc/httpd/conf.d/faveo-le-ssl.conf`. Use the file that contains your `<VirtualHost *:443>` section.

**4. Add this block inside the `<VirtualHost *:443>` section:**

```
# Reverb WebSocket proxy
# Only WebSocket upgrade requests to /app/ are sent to Reverb.
# Normal HTTP requests continue to Faveo untouched.
RewriteEngine On
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteCond %{HTTP:Connection} upgrade [NC]
RewriteRule ^/app/(.*) ws://127.0.0.1:8080/app/$1 [P,L]
```

**5. Test the configuration and reload Apache:**

```
sudo apachectl configtest
sudo systemctl reload httpd
```

`configtest` should return **Syntax OK** before you reload.

#### Option B: Nginx (RHEL / Alma / Rocky)

**1. Open your Faveo site configuration**, usually `/etc/nginx/nginx.conf` or a file in `/etc/nginx/conf.d/`:

```
sudo nano /etc/nginx/nginx.conf
```

**2. Add this block inside the HTTPS `server { }` block:**

```
location /app {
    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 60m;
    proxy_pass http://127.0.0.1:8080;
}
```

**3. Allow Nginx to connect to Reverb (SELinux).** If `getenforce` shows `Enforcing`, run:

```
sudo setsebool -P httpd_can_network_connect 1
```

**4. Test the configuration and reload Nginx:**

```
sudo nginx -t
sudo systemctl reload nginx
```

### Step 6: Run Reverb with Supervisor {#rhel-step-6}

Supervisor keeps the Reverb server running in the background and restarts it automatically if it stops.

**1. Make sure Supervisor is installed and running:**

```
sudo dnf install -y epel-release
sudo dnf install -y supervisor
sudo systemctl enable --now supervisord
```

> On RHEL, if `epel-release` is not found, use: `sudo dnf install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-$(rpm -E %rhel).noarch.rpm`

**2. Create the Reverb configuration file:**

```
sudo nano /etc/supervisord.d/faveo-reverb.ini
```

**3. Paste the following content.** If you run Nginx, change `user=apache` to `user=nginx`.

```
[program:faveo-reverb]
process_name=%(program_name)s
command=php /var/www/faveo/artisan reverb:start --host=0.0.0.0 --port=8080
directory=/var/www/faveo
autostart=true
autorestart=true
startretries=10
startsecs=3
stopwaitsecs=10
user=apache
redirect_stderr=true
stdout_logfile=/var/www/faveo/storage/logs/reverb.log
stdout_logfile_maxbytes=10MB
```

**4. Load the new configuration and start Reverb:**

```
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start faveo-reverb
```

**Verify:**

```
sudo supervisorctl status faveo-reverb
```

The status should show **RUNNING**.

### Step 7: Restart the Queue Worker {#rhel-step-7}

Queue workers read the `.env` file only when they start. Restart Horizon so it picks up the new Reverb credentials:

```
sudo supervisorctl restart faveo-Horizon
```

> **Note:** Supervisor program names are case-sensitive. The Faveo Redis guides name the Horizon program `faveo-Horizon`. If yours has a different name, run `sudo supervisorctl status` to see the exact name and use that.

### Step 8: Verify the Setup {#rhel-step-8}

Complete the checks in [Verify the Setup (all OS)](#verify-the-setup-all-os).

### Step 9: Remove the Old Socket.IO Setup (Upgrades Only) {#rhel-step-9}

Skip this step on a fresh installation. If your server was previously set up with the older Socket.IO guide:

**1. Remove the old Supervisor programs.** Delete the `faveo-websockets-subscribe` and `faveo-websockets-node` programs from the files in `/etc/supervisord.d/`.

**2. Remove the old proxy rules.** Delete the `/fc/` `ProxyPass`, `ProxyPassReverse` and `RewriteRule` lines from your Apache configuration file. (On Nginx, remove the `location /fc/ { ... }` block.)

**3. Apply the changes:**

```
sudo supervisorctl reread
sudo supervisorctl update
sudo systemctl reload httpd
```

> On Nginx, run `sudo systemctl reload nginx` instead of reloading Apache.

🎉 WebSockets are now enabled on your RedHat / Alma / Rocky server.

---

## Verify the Setup (all OS)

Run through these three checks:

**1. Reverb is listening on port 8080:**

```
sudo ss -ltnp | grep 8080
```

You should see a line showing a process listening on port `8080`.

**2. Faveo System Health check:**

In Faveo, go to **Admin Panel > System Health** and find **WebSocket (Reverb) status**. It should read:

> The WebSocket (Reverb) connection is stable

**3. Browser connection:**

1. Open the agent panel in your browser.
2. Open **Developer Tools** (press `F12`) and go to the **Network** tab.
3. Filter by **Socket** (older browsers call this filter **WS**).
4. Refresh the page. A request to `/app/<key>` with status **101** means the browser is connected successfully.

> **Remember:** Every time you change any `REVERB_` value in `.env`, restart **both** `faveo-reverb` and `faveo-Horizon`. A worker that still holds the old credentials silently drops every realtime event, and **no error is shown in the panel**.
>
> ```
> sudo supervisorctl restart faveo-reverb faveo-Horizon
> ```

---

## What the Reverb settings mean

| Setting | Purpose |
|---------|---------|
| `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET` | Credentials shared by Faveo and the Reverb server. The **key** is public (it is sent to browsers). The **secret** must stay on the server. |
| `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME` | Where Faveo publishes events. Faveo talks to Reverb locally over plain HTTP, so keep these as `127.0.0.1`, `8080` and `http`. |
| `REVERB_SERVER_HOST`, `REVERB_SERVER_PORT` | The address and port the Reverb server listens on. |

---

## Troubleshooting

| Problem | Cause and fix |
|---------|---------------|
| **`msiinfo: command not found`** | `msitools` is not installed. Repeat Step 1 for [Debian / Ubuntu](#deb-step-1) or [RedHat / Alma](#rhel-step-1). |
| **Health check says Reverb is not configured** | `REVERB_APP_KEY`, `REVERB_HOST` or `REVERB_PORT` is missing from `.env`, or the configuration is cached. Repeat Step 4 for [Debian / Ubuntu](#deb-step-4) or [RedHat](#rhel-step-4) and run `php artisan config:clear`. |
| **Health check says Reverb is configured but not running** | The `faveo-reverb` program is stopped or has failed. Run `sudo supervisorctl status faveo-reverb` and check `storage/logs/reverb.log`. |
| **Health check warns about a sub-folder** | Faveo is installed under a path such as `/helpdesk/public`. Forward `/app` at the domain root to Reverb, or install Faveo at the domain root. |
| **`faveo-reverb` shows `FATAL "Exited too quickly"`** | Another process is using port 8080, or the Supervisor user cannot read the Faveo folder. Free the port, or change `REVERB_SERVER_PORT`, `REVERB_PORT`, the Supervisor command and the proxy rule to the **same** new port. |
| **The `/app/` request fails in the browser with 404 or 400** | The proxy rule is missing, is outside the HTTPS virtual host, or `proxy_wstunnel` is not enabled. Repeat Step 5 for [Debian / Ubuntu](#deb-step-5) or [RedHat](#rhel-step-5). |
| **The `/app/` request fails with 503 (RedHat / Alma / Rocky)** | SELinux is blocking the web server from connecting to port 8080. Run `sudo setsebool -P httpd_can_network_connect 1`. |
| **`artisan` fails with `Call to undefined function mb_split()` (Debian / Ubuntu)** | `php-redis` was installed without a version number and switched the `php` command to a newer PHP release. Run `sudo apt install php8.4-redis` and `sudo update-alternatives --set php /usr/bin/php8.4`. See [Step 2](#deb-step-2). |
| **`dnf install redis` says `Unable to find a match` (RedHat / Alma / Rocky 10)** | Version 10 does not ship Redis in its own repositories. Enable the Remi `redis:remi-8.0` module first, as shown in [Step 3](#rhel-step-3). |
| **`supervisorctl` says `no such process`** | The program name is wrong. Names are case-sensitive. Run `sudo supervisorctl status` to see the exact names. |
| **Realtime stopped after editing `.env`** | Reverb or the queue worker is still running with the old credentials, and the log shows `No matching application for ID`. Restart both: `sudo supervisorctl restart faveo-reverb faveo-Horizon`. |

### Useful commands

```
# Check Reverb status
sudo supervisorctl status faveo-reverb

# View the latest Reverb log entries
tail -n 50 /var/www/faveo/storage/logs/reverb.log

# Restart Reverb and the queue worker
sudo supervisorctl restart faveo-reverb faveo-Horizon
```
