<div align="center">

# 🐕 Container Watchdog

**Your Docker containers, kept running. Even at 3 a.m., even when nobody is watching.**

Container Watchdog runs quietly on your Windows PC or home server. It restarts containers that stop,
repairs apps in the right order when a database hiccups, keeps your images up to date with automatic
rollback, and tells you what happened by email or Telegram.

![Windows 10 / 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows&logoColor=white)
![Docker Desktop](https://img.shields.io/badge/Docker-Desktop-2496ED?logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-stacks-13BEF9?logo=portainer&logoColor=white)
![No Python needed](https://img.shields.io/badge/install-one%20click-2ea44f)
![Version 2.1](https://img.shields.io/badge/version-2.1-blue)

[**Request early access**](../../issues/new?template=early-access.yml) · [See it in action](#see-it-in-action) · [How it works](#how-it-works) · [User guide](docs/SETUP.md) · [FAQ](docs/FAQ.md)

<img src="docs/screenshots/dashboard.png" alt="Container Watchdog dashboard: all healthy, 12 of 13 containers running, two image updates available" width="900">

</div>

---

## The problem

You self-host the tools your business or home runs on: a shop, n8n automations, a social-media scheduler, a
chatbot, Grafana, a local AI. Then one night:

- Docker Desktop updates and a container doesn't come back.
- The database restarts a few seconds late, and the app that needs it gives up and sits there "running" but broken.
- An image update breaks an app, and you only notice when a customer does.
- The internet drops for ten minutes and half your stack is wedged.

Restart policies don't fix any of these. A person usually has to log in, read the logs, restart things in the
right order and hope. **Container Watchdog does those steps for you, safely, and tells you what it did.**

## What it does

| | |
|---|---|
| 🔁 **Restarts what stops** | Every container is checked every minute: stopped, crash-looping or unhealthy. It's started again, with sensible limits so it never fights you in a loop. |
| 🧠 **Watches every container's logs** | Some apps break while still "running". Every container and stack is checked for errors, with zero setup: connection and database failures, crashes, disk full, out of memory, DNS, expired certificates, wrong passwords, port conflicts, failed migrations and more. Error lines in any log format are counted on the dashboard. |
| 🧩 **Repairs in the right order** | Databases and caches first, wait until healthy, then the apps that use them, then their workers. The order comes from your Compose files, with no setup. |
| ⬆️ **Updates images with a safety net** | Finds newer images and keeps the old one. Pulls, redeploys, and health-checks the stack. **Rolls back automatically** if anything isn't healthy. |
| 🎛️ **You decide what updates** | One switch per container: *Automatic*, *Report only* or *Off*. Pick the days, and hold major versions until you're ready. Databases are never touched unless you say so. |
| 🔔 **Tells you what happened** | Email and Telegram alerts for problems, repairs, updates and rollbacks, with no repeats and a reminder while something stays down. Alerts are queued if the internet is down. |
| 🌐 **Survives network outages** | Detects a real outage across several targets, resets the network adapter, then restarts Docker. Optionally it reboots, under strict rules, and only if you switch that on. |
| 🛠️ **Repair now, or ask the AI** | A **Repair now** button on every container with a problem runs the ordered repair straight away. Connect an OpenAI-compatible AI (OpenAI, Ollama, LM Studio) and **Ask AI** explains what's wrong and suggests a one-click fix. |
| 🔐 **Your login, from anywhere** | Every page needs your login (or your Portainer administrator account). Reset a forgotten password by email. Turn on HTTPS to reach the dashboard from your phone or another PC, on ports you choose. |
| 🖥️ **A dashboard, not a config file** | A clean local dashboard shows every stack at a glance. Settings, keys, update rules and a setup wizard all work from the browser. No YAML editing required. |

## See it in action

**Every stack at a glance.** Badges show which containers logged errors in the last hour, with one click to their
logs, and which have a newer image, with one click to update it, health check and rollback included.

<img src="docs/screenshots/stacks-updates.png" alt="Stacks list with log error and Update available badges" width="900">

**Choose per container what updates automatically, on which days, and whether to hold major versions.**
Recognised apps get sensible defaults out of the box.

<img src="docs/screenshots/settings-updates.png" alt="Automatic updates per container: policy, days and hold-major settings" width="900">

**A five-minute setup wizard.** It finds your containers, recognises the apps, and walks you through alerts with
test buttons. The *Find my chat id* button means no copying JSON from Telegram.

<img src="docs/screenshots/setup-wizard.png" alt="Setup wizard step 1: what the watchdog found" width="900">

<img src="docs/screenshots/settings-connections.png" alt="Alerts and connections: email, Telegram and Portainer token with Save and Test buttons" width="900">

## How it works

```
 every minute                     when logs show trouble                  every night (your schedule)
 ────────────                     ──────────────────────                  ───────────────────────────
 Docker engine OK?                1. database & cache ready?              1. newer image for this container?
 Portainer OK?                       (restart only if not)                2. keep the current image as rollback
 each container running/healthy?  2. restart the app                      3. pull, redeploy the stack
 network reachable?               3. restart its workers                  4. healthy within 5 min, stable 90 s?
        │                         4. watch the logs for 3 min                 yes → done, alert "Updated"
        ▼                            error back? → stop, alert you            no  → roll back, alert, remember
 fix it, or alert you                                                              the bad image
```

**Recognised out of the box:** databases and caches (Postgres, MySQL/MariaDB, Redis, Mongo, Elasticsearch and
more), n8n, WordPress, Postiz, Temporal, ChatbotX, Portainer and common admin tools (Adminer, pgAdmin, phpMyAdmin,
MailHog). Everything else gets safe defaults, and its dependencies are read from your Docker Compose files.

## Built to be trusted

Container Watchdog acts on your production containers, so it's careful by design:

- **Never deletes anything you use.** No containers, volumes, tagged images or networks removed. The previous image
  is always kept for rollback. The only cleanup is pruning *dangling* images (no name, used by no container), and only
  when you press the button or turn that option on.
- **Starts in report-only mode.** For the first day it tells you what it *would* do, and you switch it on when the
  reports look right. Repairs and updates each have their own switch.
- **Hard limits.** Retry caps per container, cooldowns, and a "giving up" alert instead of endless restart loops.
  Reboots are off by default, and even when on: at most one per 24 hours, only after gentler steps failed.
- **One pause switch.** Pause for 15 minutes, an hour, or until you resume. While paused it watches and reports
  but changes nothing. Pause from the dashboard or a desktop shortcut.
- **Private by default.** The dashboard needs your login and listens on your PC only (`127.0.0.1`) until you switch on
  HTTPS access. Keys live in a file readable only by
  you and Administrators, and they're never shown again after saving. Secrets are stripped from log lines before
  any alert.
- **Every action logged first, with the reason.** The full history is on the dashboard and in plain log files.

## Requirements

- Windows 10 or 11 with **Docker Desktop**
- **Portainer** to apply image updates to Portainer stacks (free Community Edition is fine). Plain Docker Compose
  stacks work without it.
- Optional: a [Resend](https://resend.com) account for email alerts and/or a Telegram bot for chat alerts

No Python, no Node, no extra services. A single installer sets everything up as a Windows startup task that runs
whether or not anyone is signed in.

## Install

1. Unzip `ContainerWatchdog-<version>-windows.zip`, for example to `C:\ContainerWatchdog`.
2. Double-click **Install.cmd** and allow administrator rights.
3. The dashboard opens at `http://127.0.0.1:8787`: create your login, then the setup wizard starts.

Updates of the watchdog itself show up as a badge in the dashboard, and you install them with one click from
**Settings → About and updates**. Your settings, keys and history are always kept. Quick start:
[docs/INSTALL.md](docs/INSTALL.md). Full user guide: [docs/SETUP.md](docs/SETUP.md).

## Get Container Watchdog

Container Watchdog is commercial software, in early access now.
**[Request early access →](../../issues/new?template=early-access.yml)**

Questions first? Read the [FAQ](docs/FAQ.md) or [open a question](../../issues/new?template=question.yml).

---

<sub>Container Watchdog is an independent product and is not affiliated with Docker, Inc., Portainer.io or any of the
applications it recognises. All product names are trademarks of their respective owners.</sub>
