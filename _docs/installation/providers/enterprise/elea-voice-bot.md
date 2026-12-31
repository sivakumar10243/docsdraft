---
layout: single
type: docs
permalink: /docs/installation/providers/enterprise/elea-voice-bot/
last_modified_at: 2026-12-18
last_modified_by: Sivakumar
toc: true
title: Setting Up the Elea Voice Bot Service for Twilio (Server Admin)
meta_title: "Set Up Elea Voice Bot with Twilio | Faveo Docs"
description: "Configure the Faveo Elea Voice Bot service with Twilio using this step-by-step server administration and setup guide."
---

<img alt="Elea voice bot with Twilio" src="https://raw.githubusercontent.com/ladybirdweb/faveo-server-images/master/_docs/installation/providers/enterprise/GUI-images/elea-voice-bot.svg" width="520" height="337" />


## Introduction

This guide is for the **server administrator**. It switches on the **Elea voice service**, the small program that lets Elea answer phone calls that come in through **Twilio**.

It is a **one-time job** and takes about 15 minutes. Once it is done, a Faveo admin can finish the rest of the Twilio setup (Twilio account, voice agent, phone numbers and agent dialer) from the browser, without server access.

**What the voice service does:**

- Twilio sends the live audio of each call to the voice service.
- The voice service talks to the caller in a natural voice using OpenAI, answers from your Faveo knowledge base, and asks Faveo whether the caller should be handed to a human agent.
- When the call ends, Faveo saves the conversation and lists the call under **Call Logs**.

---

## Before You Start

Make sure the following are true:

- Faveo is installed at `/var/www/faveo`.
- Faveo is served over **HTTPS at the domain root**, for example `https://support.example.com`.
- You have `sudo` access to the server.
- In Faveo, **Admin > Plugins** shows **Telephony** and **Elea Assistant** as **Active**.

> **Replace the example domain:** This guide uses `support.example.com` as the Faveo domain. Replace it with your own Faveo domain everywhere it appears.

> **Recommended:** Set up MongoDB first using the [MongoDB guide](/docs/installation/providers/enterprise/mongodb/). The voice bot answers questions from your knowledge base, which Elea stores in MongoDB. Without it, the bot can still talk but will not know your products.

### Quick overview of the steps

| Step | What you do |
|------|-------------|
| 1 | Install Node.js 22 |
| 2 | Install the voice service |
| 3 | Keep it running with Supervisor |
| 4 | Let Twilio reach it through Apache (or Nginx) |
| 5 | Allow the browser to use the microphone |
| 6 | Verify everything works |
| 7 | Give the stream address to the Faveo admin |

### Choose your operating system

Follow **only one** of the two sections below, from Step 1 to Step 7:

- [**Debian Based Systems**](#debian-based-systems) – Ubuntu, Debian
- [**RedHat Based Systems**](#redhat-based-systems) – RHEL, Alma Linux, Rocky Linux

> **How Twilio reaches the voice service:** Twilio connects to `wss://support.example.com/ws/twilio` on port **443**. The web server forwards that connection to the voice service on port **3000**. Do **not** open port 3000 in the firewall.

---

## Debian Based Systems

**For Ubuntu and Debian.** Run every command in this section on your server, in order.

### Step 1: Install Node.js 22 {#deb-step-1}

The voice service runs on Node.js and needs **Node.js 22**.

Check whether Node.js is already installed:

```
node -v
```

If it shows `v22.x`, go to Step 2. If Node.js is not installed, or shows a different version, install Node.js 22:

```
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

**Verify:**

```
node -v
npm -v
```

`node -v` must show `v22.x`.

### Step 2: Install the Voice Service {#deb-step-2}

The voice service is already included with Faveo. You only need to download its libraries.

**1. Go to the voice service folder and install its libraries:**

```
cd /var/www/faveo/app/Plugins/EleaAssistant/Elea-voice-node
sudo npm install --omit=dev
```

**2. Give the web server user ownership of the folder.** The service updates a file inside `node_modules` when it starts, so this is required.

```
sudo chown -R www-data:www-data /var/www/faveo/app/Plugins/EleaAssistant/Elea-voice-node
```

### Step 3: Keep It Running with Supervisor {#deb-step-3}

Supervisor starts the voice service in the background and restarts it automatically if it stops.

**1. Create the configuration file:**

```
sudo nano /etc/supervisor/conf.d/faveo-voicebot.conf
```

**2. Paste the following content:**

```
[program:faveo-voicebot]
directory=/var/www/faveo/app/Plugins/EleaAssistant/Elea-voice-node
command=/usr/bin/node start.js
user=www-data
autostart=true
autorestart=true
environment=TRANSFER_CHECK_URL="https://support.example.com/twilio/should-transfer",MONGO_URL="mongodb://faveo-elea:<password>@127.0.0.1:27017/faveo-elea?authSource=faveo-elea",MONGO_DB="faveo-elea",NODE_ENV="production"
stdout_logfile=/var/www/faveo/storage/logs/voicebot.log
stderr_logfile=/var/www/faveo/storage/logs/voicebot.log
```

**3. Change the `environment=` line** for your server: your domain and the MongoDB password. See [What to change in the `environment=` line](#what-to-change-in-the-environment-line).

**4. Protect the file.** It contains the MongoDB password, so make it readable by `root` only:

```
sudo chmod 600 /etc/supervisor/conf.d/faveo-voicebot.conf
```

**5. Start the service:**

```
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status faveo-voicebot
```

**Verify:** the status must show **RUNNING**. Check the log:

```
tail -n 20 /var/www/faveo/storage/logs/voicebot.log
```

It should contain the line `Twilio WS running at ws://localhost:3000/ws/twilio`.

### Step 4: Let Twilio Reach the Voice Service {#deb-step-4}

Follow **Option A** if you use Apache, or **Option B** if you use Nginx.

#### Option A: Apache (Debian / Ubuntu)

**1. Enable the required modules:**

```
sudo a2enmod proxy proxy_http proxy_wstunnel rewrite
```

**2. Open the SSL site file** (the file that contains `SSLCertificateFile`):

```
sudo nano /etc/apache2/sites-available/faveo-ssl.conf
```

> If you set up SSL with Certbot, the file may be named `faveo-le-ssl.conf`. Use the file that contains your `<VirtualHost *:443>` section.

**3. Add this block inside the `<VirtualHost *:443>` section:**

```
# Elea voice bot (Twilio media stream)
ProxyPass /ws/twilio ws://localhost:3000/ws/twilio retry=0
ProxyPassReverse /ws/twilio ws://localhost:3000/ws/twilio
RewriteEngine On
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteCond %{HTTP:Connection} upgrade [NC]
RewriteRule ^/ws/twilio(.*) ws://localhost:3000/ws/twilio$1 [P,L]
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
location /ws/twilio {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_read_timeout 60m;
}
```

**3. Test the configuration and reload Nginx:**

```
sudo nginx -t
sudo systemctl reload nginx
```

### Step 5: Allow the Browser to Use the Microphone {#deb-step-5}

Agents use a **phone dialer inside Faveo** to talk to callers. It needs the browser's microphone. Some servers send a `Permissions-Policy` header that switches the microphone off (`microphone=()`), so the dialer can never hear the agent.

**1. Check what your server sends:**

```
curl -sI https://support.example.com/ | grep -i permissions-policy
```

- **Nothing shown**, or the line contains `microphone=(self)`: nothing to do. Go to Step 6.
- The line contains `microphone=()`: continue below.

**2. Find the setting.** For Apache:

```
sudo grep -rn "microphone=()" /etc/apache2/
```

For Nginx:

```
sudo grep -rn "microphone=()" /etc/nginx/
```

**3. Edit the file shown and change `microphone=()` to `microphone=(self)`.** Leave the rest of the line as it is. For example:

```
Header always set Permissions-Policy "geolocation=(), microphone=(self), camera=()"
```

**4. Test and reload the web server:**

```
sudo apachectl configtest
sudo systemctl reload apache2
```

> On Nginx: `sudo nginx -t` and `sudo systemctl reload nginx`.

**Verify:** run the `curl` command from point 1 again. It must now show `microphone=(self)`.

### Step 6: Verify the Setup {#deb-step-6}

Complete the checks in [Verify the Setup (all OS)](#verify-the-setup-all-os).

### Step 7: Give the Stream Address to the Faveo Admin {#deb-step-7}

Follow [Give the Stream Address to the Faveo Admin (all OS)](#give-the-stream-address-to-the-faveo-admin-all-os).

---

## RedHat Based Systems

**For RHEL, Alma Linux and Rocky Linux.** Run every command in this section on your server, in order.

### Step 1: Install Node.js 22 {#rhel-step-1}

The voice service runs on Node.js and needs **Node.js 22**.

Check whether Node.js is already installed:

```
node -v
```

If it shows `v22.x`, go to Step 2. If Node.js is not installed, or shows a different version, install Node.js 22:

```
curl -fsSL https://rpm.nodesource.com/setup_22.x | sudo bash -
sudo dnf install -y nodejs
```

**Verify:**

```
node -v
npm -v
```

`node -v` must show `v22.x`.

### Step 2: Install the Voice Service {#rhel-step-2}

The voice service is already included with Faveo. You only need to download its libraries.

**1. Go to the voice service folder and install its libraries:**

```
cd /var/www/faveo/app/Plugins/EleaAssistant/Elea-voice-node
sudo npm install --omit=dev
```

**2. Give the web server user ownership of the folder.** The service updates a file inside `node_modules` when it starts, so this is required. If you run Nginx, use `nginx:nginx` instead of `apache:apache`.

```
sudo chown -R apache:apache /var/www/faveo/app/Plugins/EleaAssistant/Elea-voice-node
```

### Step 3: Keep It Running with Supervisor {#rhel-step-3}

Supervisor starts the voice service in the background and restarts it automatically if it stops.

**1. Create the configuration file:**

```
sudo nano /etc/supervisord.d/faveo-voicebot.ini
```

**2. Paste the following content.** If you run Nginx, change `user=apache` to `user=nginx`.

```
[program:faveo-voicebot]
directory=/var/www/faveo/app/Plugins/EleaAssistant/Elea-voice-node
command=/usr/bin/node start.js
user=apache
autostart=true
autorestart=true
environment=TRANSFER_CHECK_URL="https://support.example.com/twilio/should-transfer",MONGO_URL="mongodb://faveo-elea:<password>@127.0.0.1:27017/faveo-elea?authSource=faveo-elea",MONGO_DB="faveo-elea",NODE_ENV="production"
stdout_logfile=/var/www/faveo/storage/logs/voicebot.log
stderr_logfile=/var/www/faveo/storage/logs/voicebot.log
```

**3. Change the `environment=` line** for your server: your domain and the MongoDB password. See [What to change in the `environment=` line](#what-to-change-in-the-environment-line).

**4. Protect the file.** It contains the MongoDB password, so make it readable by `root` only:

```
sudo chmod 600 /etc/supervisord.d/faveo-voicebot.ini
```

**5. Start the service:**

```
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status faveo-voicebot
```

**Verify:** the status must show **RUNNING**. Check the log:

```
tail -n 20 /var/www/faveo/storage/logs/voicebot.log
```

It should contain the line `Twilio WS running at ws://localhost:3000/ws/twilio`.

### Step 4: Let Twilio Reach the Voice Service {#rhel-step-4}

Follow **Option A** if you use Apache, or **Option B** if you use Nginx.

#### Option A: Apache (RHEL / Alma / Rocky)

**1. Check the required modules are loaded.** They come with Apache and are loaded by default:

```
httpd -M | grep -E 'proxy_module|proxy_http_module|proxy_wstunnel_module|rewrite_module'
```

You should see all four modules.

**2. Open the SSL site file** (the file that contains `SSLCertificateFile`):

```
sudo nano /etc/httpd/conf.d/faveo-ssl.conf
```

> If you set up SSL with Certbot, the file may be named `faveo-le-ssl.conf`. Use the file that contains your `<VirtualHost *:443>` section.

**3. Add this block inside the `<VirtualHost *:443>` section:**

```
# Elea voice bot (Twilio media stream)
ProxyPass /ws/twilio ws://localhost:3000/ws/twilio retry=0
ProxyPassReverse /ws/twilio ws://localhost:3000/ws/twilio
RewriteEngine On
RewriteCond %{HTTP:Upgrade} websocket [NC]
RewriteCond %{HTTP:Connection} upgrade [NC]
RewriteRule ^/ws/twilio(.*) ws://localhost:3000/ws/twilio$1 [P,L]
```

**4. Allow Apache to connect to the voice service (SELinux).** Check the mode:

```
getenforce
```

If it shows `Enforcing`, run:

```
sudo setsebool -P httpd_can_network_connect 1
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
location /ws/twilio {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_read_timeout 60m;
}
```

**3. Allow Nginx to connect to the voice service (SELinux).** If `getenforce` shows `Enforcing`, run:

```
sudo setsebool -P httpd_can_network_connect 1
```

**4. Test the configuration and reload Nginx:**

```
sudo nginx -t
sudo systemctl reload nginx
```

### Step 5: Allow the Browser to Use the Microphone {#rhel-step-5}

Agents use a **phone dialer inside Faveo** to talk to callers. It needs the browser's microphone. Some servers send a `Permissions-Policy` header that switches the microphone off (`microphone=()`), so the dialer can never hear the agent.

**1. Check what your server sends:**

```
curl -sI https://support.example.com/ | grep -i permissions-policy
```

- **Nothing shown**, or the line contains `microphone=(self)`: nothing to do. Go to Step 6.
- The line contains `microphone=()`: continue below.

**2. Find the setting.** For Apache:

```
sudo grep -rn "microphone=()" /etc/httpd/
```

For Nginx:

```
sudo grep -rn "microphone=()" /etc/nginx/
```

**3. Edit the file shown and change `microphone=()` to `microphone=(self)`.** Leave the rest of the line as it is. For example:

```
Header always set Permissions-Policy "geolocation=(), microphone=(self), camera=()"
```

**4. Test and reload the web server:**

```
sudo apachectl configtest
sudo systemctl reload httpd
```

> On Nginx: `sudo nginx -t` and `sudo systemctl reload nginx`.

**Verify:** run the `curl` command from point 1 again. It must now show `microphone=(self)`.

### Step 6: Verify the Setup {#rhel-step-6}

Complete the checks in [Verify the Setup (all OS)](#verify-the-setup-all-os).

### Step 7: Give the Stream Address to the Faveo Admin {#rhel-step-7}

Follow [Give the Stream Address to the Faveo Admin (all OS)](#give-the-stream-address-to-the-faveo-admin-all-os).

---

## What to change in the `environment=` line

| Setting | What to enter |
|---------|---------------|
| `TRANSFER_CHECK_URL` | Your Faveo address followed by `/twilio/should-transfer`. Replace `support.example.com` with your own domain. |
| `MONGO_URL` | The same MongoDB connection string used in the [MongoDB guide](/docs/installation/providers/enterprise/mongodb/#step-10-connect-faveo-to-mongodb). Replace `<password>` with the password of the `faveo-elea` MongoDB user. If MongoDB runs on a separate server, replace `127.0.0.1` with its IP address. |
| `MONGO_DB` | `faveo-elea`, the database created in the MongoDB guide. |
| `NODE_ENV` | Leave as `production`. |

> **Password with special characters?** In the connection string, `@`, `:`, `/`, `?`, `#` and `%` must be URL-encoded (for example, `@` becomes `%40`). In the Supervisor file, every `%` must then be written twice (`%%`), so `@` becomes `%%40`. Supervisor treats a single `%` as a special character: the service still starts, but the password is silently changed and the MongoDB login fails.
>
> This command does both for you. Run it, type or paste the `faveo-elea` password at `Password:` (it is shown as you type) and press **Enter**. Copy the output in place of `<password>` in the `environment=` line:
>
> ```
> python3 -c 'import urllib.parse; print(urllib.parse.quote(input("Password: "), safe="").replace("%", "%%"))'
> ```
>
> Example: `p@ss:w/rd#1` becomes `p%%40ss%%3Aw%%2Frd%%231`. To encode and decode a password for the **MongoDB Settings** page (single `%`), see the [MongoDB guide](/docs/installation/providers/enterprise/mongodb/#step-10-connect-faveo-to-mongodb).

> **Good to know:** Faveo also sends the MongoDB details from the **MongoDB Settings** page at the start of every call. The values in the Supervisor file are used when Faveo does not send them, so keep both the same.

---

## Verify the Setup (all OS)

Run through these checks:

**1. The voice service is running:**

```
sudo supervisorctl status faveo-voicebot
```

The status should show **RUNNING**.

**2. It is listening on port 3000:**

```
sudo ss -ltnp | grep 3000
```

You should see a line showing `node` listening on port `3000`.

**3. Twilio can reach it through the web server.** Run this from the server (replace the domain):

```
curl -s -i -N --max-time 5 \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  https://support.example.com/ws/twilio | head -1
```

It must show:

```
HTTP/1.1 101 Switching Protocols
```

**4. The microphone is allowed** (see Step 5): the `Permissions-Policy` header is missing or contains `microphone=(self)`.

---

## Give the Stream Address to the Faveo Admin (all OS)

The **Voice Stream URL** is your Faveo domain with `/ws/twilio` at the end, starting with `wss://`:

```
wss://support.example.com/ws/twilio
```

Send this address to the Faveo admin. They will paste it into **Voice Stream URL** under **Admin > Receive requests > Phone and text > Twilio > Settings**.

🎉 The server part is done. The Faveo admin can now continue with the Twilio account, voice agent and phone number setup in the browser.

---

## Troubleshooting

| Problem | Cause and fix |
|---------|---------------|
| **`faveo-voicebot` is not `RUNNING`** | Check the log with `tail -n 50 /var/www/faveo/storage/logs/voicebot.log`. Common causes: Node.js is not version 22 (Step 1: [Debian](#deb-step-1) / [RedHat](#rhel-step-1)), `npm install` was not run (Step 2: [Debian](#deb-step-2) / [RedHat](#rhel-step-2)), or another program is already using port 3000 (`sudo ss -ltnp \| grep 3000`). |
| **Log shows `Could not patch ws package.json` or `EACCES`** | The service user cannot write to its own folder. Repeat the `chown` command in Step 2 ([Debian](#deb-step-2) / [RedHat](#rhel-step-2)), then run `sudo supervisorctl restart faveo-voicebot`. |
| **`/usr/bin/node: not found` in the log** | Node.js is installed in a different place. Run `which node` and use that path in the `command=` line of the Supervisor file, then run `sudo supervisorctl reread` and `sudo supervisorctl update`. |
| **The `curl` check returns `404`, `400` or `503` instead of `101`** | The proxy block is missing, is outside the HTTPS virtual host, or `proxy_wstunnel` is not enabled. Repeat Step 4 ([Debian](#deb-step-4) / [RedHat](#rhel-step-4)). On RedHat / Alma / Rocky, a `503` usually means SELinux is blocking the connection: run `sudo setsebool -P httpd_can_network_connect 1`. |
| **Calls connect, but nobody speaks** | The voice service is not running or Twilio cannot reach it. Run the checks in [Verify the Setup](#verify-the-setup-all-os), and confirm the Faveo admin entered the [Voice Stream URL](#give-the-stream-address-to-the-faveo-admin-all-os). |
| **The dialer says "The browser blocked access to the microphone"** | The server still sends `microphone=()`. Repeat Step 5 ([Debian](#deb-step-5) / [RedHat](#rhel-step-5)), then reload the Faveo page and allow the microphone when the browser asks. |
| **Elea talks but does not know your products** | MongoDB is not set up, or no data source was trained. Follow the [MongoDB guide](/docs/installation/providers/enterprise/mongodb/), then train the bot's data sources in Faveo. |

### Useful commands

```
# Check the voice service status
sudo supervisorctl status faveo-voicebot

# Restart the voice service
sudo supervisorctl restart faveo-voicebot

# View the latest voice service log entries
tail -n 50 /var/www/faveo/storage/logs/voicebot.log

# Check the voice service is listening on port 3000
sudo ss -ltnp | grep 3000

# Check the microphone permission header
curl -sI https://support.example.com/ | grep -i permissions-policy
```
