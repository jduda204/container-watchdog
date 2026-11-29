# Container Watchdog: setup and user guide

Container Watchdog looks after **every Docker container on your Windows PC**. You don't list containers or stacks
anywhere: new ones are picked up within a minute. For every container it:

- **checks it every minute** and starts it again if it stops, crash-loops or turns unhealthy
- **reads its new log lines** for errors and alerts you, or repairs the app when it's a start-order problem
- **repairs apps in the right order**: databases and caches first, then the apps, then their workers
- **keeps images up to date**, if you want it to, with a health check and automatic rollback
- **tells you what happened** by email and/or Telegram, and shows it all on a dashboard with its own login, on this PC
  or, if you turn it on, from anywhere over HTTPS
- **asks your AI assistant**, if you connect one, what's wrong and how to fix it, and fixes it with one click

Contents:

1. [Install](#1-install)
2. [The setup wizard](#2-the-setup-wizard)
3. [Going live, step by step](#3-going-live-step-by-step)
4. [Reading the dashboard](#4-reading-the-dashboard)
5. [Error monitoring in every container](#5-error-monitoring-in-every-container)
6. [Automatic repairs](#6-automatic-repairs)
7. [Image updates](#7-image-updates)
8. [Alerts](#8-alerts)
9. [Day-to-day control](#9-day-to-day-control)
10. [Updating the watchdog itself](#10-updating-the-watchdog-itself)
11. [Safety guarantees](#11-safety-guarantees)
12. [Try it safely with the test stack](#12-try-it-safely-with-the-test-stack)
13. [Troubleshooting](#13-troubleshooting)
14. [Advanced: custom error patterns and dependencies](#14-advanced-custom-error-patterns-and-dependencies)
15. [Your login, and access from other computers (HTTPS)](#15-your-login-and-access-from-other-computers-https)
16. [AI assistant](#16-ai-assistant)

---

## 1. Install

**You need:**
- Windows 10 or 11 with **Docker Desktop** running.
- **Portainer** only if you want image updates *applied* to stacks that Portainer manages. Without it, new images are
  still found and reported. Plain Docker Compose stacks are updated without Portainer.
- Optional, for alerts: a [Resend](https://resend.com) account with a verified domain (email), and/or a Telegram bot.

**Steps:**

1. Unzip `ContainerWatchdog-<version>-windows.zip` to a permanent folder, for example `C:\ContainerWatchdog`.
2. Double-click **Install.cmd** and click **Yes** when Windows asks for administrator rights.

The installer:

- registers a Windows startup task that runs at power-on, **whether or not anyone signs in**, using your account
  without storing your password
- runs a short self-test
- adds desktop shortcuts: **Dashboard**, **Pause 30 min**, **Pause**, **Resume**
- opens the dashboard at **http://127.0.0.1:8787**

## 2. The setup wizard

The first time you open the dashboard, you **create your login**: a username and a password (at least 8 characters),
and an email address for password resets. Tick **Also let Portainer administrators sign in** if you'd rather use your
Portainer account. The login can only be created on the watchdog PC itself. See [section 15](#15-your-login-and-access-from-other-computers-https).

Then the wizard starts. You can run it again later from **Settings**.

1. **Your containers.** Everything the watchdog found, grouped by stack, and which apps it recognised. Recognised apps
   get tuned health checks, error patterns and update schedules. Everything else gets safe defaults and is monitored
   just the same.
2. **Alerts.** Fill in email and/or Telegram, and press **Test** after each one.
   - *Email (Resend):* in Resend, verify a domain you own, then create an API key with *Sending access*. "Send alerts
     from" must be an address on that domain, for example `Watchdog <watchdog@yourdomain.com>`.
   - *Telegram:* in Telegram, open **@BotFather**, send `/newbot`, and paste the token it gives you. Send your new bot any
     message, then press **Find my chat id** and pick your chat.
3. **Portainer.** In Portainer go to **My account → Access tokens → Add access token**, paste the token and press
   **Test token**. Skip this if you don't use Portainer.
4. **How careful.** Choose **Watch and report only** and **Tell me about new images** to start. The watchdog then tells
   you exactly what it would do without changing anything.
5. **Done.** A summary of what's set up.

Keys and tokens are saved in `secrets.env` in the install folder. Only you, SYSTEM and Administrators can read that file,
and the dashboard never shows a saved key again.

## 3. Going live, step by step

The watchdog starts careful on purpose. Turn things on in this order, on the **Settings** page:

| When | Turn off | What changes |
|---|---|---|
| After a day of reports that look right | **Dry run (everything)** | Stopped and crashed containers are started again. |
| After the repair alerts look right | **Repair: report only** | Start-order problems found in logs are repaired automatically. |
| After a quiet night of "would update" reports | **Updates: report only** | Containers set to *Automatic* are updated in the nightly window. |

In report-only mode every alert says **DRY RUN**, together with the exact plan. You can see precisely what would happen.

## 4. Reading the dashboard

<img src="screenshots/dashboard.png" alt="The dashboard" width="800">

The menu on the left has:
- **Dashboard:** the overall status, the switches, and the Docker, Portainer, network, log check and update cards.
- **Stacks:** every stack and container with its controls (described below).
- **Events:** the full history, which you can filter by level, type or text.
- **Settings:** a submenu with one page per category: Alerts & connections, General, Image updates, Automatic repair,
  Log checks, Containers, Docker, Portainer & network, and About & updates.
- **Setup wizard** and **Raw log**.

At the bottom of the menu, pick **Light**, **Dark** or **Auto** (Auto follows your Windows light/dark setting). Each
browser remembers its own choice.

**Top row:**
- **Overall status:** everything healthy, or how many containers have problems.
- **Main switch:** pause and resume the watchdog.
- **Reboot on network failure:** off by default; see [section 9](#9-day-to-day-control).

**Cards:**
- **Docker engine**, **Portainer**, **Network**.
- **Log checks:** when logs were last read, and recent findings.
- **Repairs & updates:** running repairs, new images, the next update window, and the update buttons.

**Stacks.** Containers are grouped by their Docker Compose or Portainer stack. Healthy stacks are folded up, and a
stack with a problem opens by itself. A stack row's badges tell you at a glance:

| Badge | Meaning |
|---|---|
| **OK** / **N with problems** | Container health. |
| **N with errors in logs** | Containers that logged errors in the last hour (see [section 5](#5-error-monitoring-in-every-container)). |
| **N updates available** | Containers with a newer image. |

**Container rows.** Each row shows status, health, uptime, restarts, what the watchdog thinks, and its last action. Under
the container's name you may see:

| Badge | Meaning | Click it to |
|---|---|---|
| ⇧ **Update available** | A newer image exists. | Update this container now (with health check and rollback). |
| **Log alert: …** (red) | A known problem was found in its logs in the last hour, such as *Disk full*. | Open its recent logs. |
| **N error lines in the last hour** (yellow) | Error lines were logged, even if no known problem matched. | Open its recent logs. |

On the **Stacks** page, each row has **Start / Restart / Stop** and, under Options, **ignore**, **must run** and **auto** (automatic updates). Stack rows have
**Start / Restart / Stop stack** (databases first, apps after) and **ignore stack**.

When something is wrong, a red **Restart all with problems** button appears in the status box at the top. It restarts
every container that is down or unhealthy, in all stacks, with databases first. A stack with problems also gets its own
**Restart N with problems** button, which touches only the broken containers in that stack. Neither asks for
confirmation. Ignored containers and stacks are skipped.

Actions that are hard to undo (Stop, Pause, the reboot switch, turning dry run off, installing or restarting the
watchdog) ask "Are you sure?" first. To turn all of those pop-ups off, go to **Settings → General** and switch off
**Ask "Are you sure?" before risky actions**, then press **Save**. Switch it back on at any time.

The **Events** page (left menu) is the full history, and you can filter it by level, type or text.

## 5. Error monitoring in every container

Every minute, the watchdog reads the **new** log lines of every running container. That covers every stack, app and
standalone container, with nothing to set up. It never reads a line twice, and it ignores lines from before a container's
latest start, so old errors don't trigger anything.

**Problems it recognises in any app:**

| Problem | Example log text | What happens |
|---|---|---|
| Connection refused | `ECONNREFUSED`, `Connection refused` | **Repair** (3+ lines in one scan) |
| Connection timeout | `ETIMEDOUT`, `connection timed out` | **Repair** (3+ lines) |
| Database not ready | `the database system is starting up`, `Can't reach database server` | **Repair** (3+ lines) |
| Redis unavailable | `Redis connection lost`, `ECONNREFUSED …:6379` | **Repair** (3+ lines) |
| Crash | `Segmentation fault`, `panic:`, `heap out of memory`, `OOMKilled` | Alert |
| Disk full | `No space left on device`, `ENOSPC` | Alert, with what to do |
| Out of memory | `Cannot allocate memory`, `OutOfMemoryError` | Alert |
| Name lookup (DNS) failing | `getaddrinfo ENOTFOUND`, `could not resolve host` | Alert (3+ lines) |
| Certificate problem | `certificate has expired`, `x509: certificate` | Alert (at most once a day) |
| Wrong credentials | `password authentication failed for user`, `WRONGPASS` | Alert (3+ lines) |
| Port already in use | `EADDRINUSE`, `address already in use` | Alert |
| Database migration failed | `migration failed` | Alert |
| Permission denied | `EACCES`, `Permission denied` | Alert (3+ lines) |
| Error burst | 20+ error lines in one scan | Alert, with the 5 most common messages |

**Error lines.** The watchdog also counts error lines in all common log formats: `ERROR`, `FATAL` and `CRITICAL`,
`[error]` (nginx, Apache), `level=error`, JSON logs (`"level":"error"` and numeric levels), Python tracebacks and Java
exceptions. The count shows on the dashboard as **N error lines in the last hour** even when no known problem matched.
That way you can spot an app that's quietly unhappy.

**Recognised apps** add their own checks on top. For example, Postiz gets a check for "orchestrator cannot reach
Temporal" (repaired on the first line) and for "OpenAI credits exhausted" (alert once a day).

**Databases are treated gently.** When a database or cache logs errors, you get an alert, but it's never restarted for
its own log errors. It's usually the victim of something else, and restarting it would break every app that uses it.

**Alerts tell you where and why:**
- They name the container and its stack, for example "Disk full in shop-app-1 (shop stack)".
- They quote an example line, with passwords and tokens removed.
- The same alert isn't repeated within an hour.

**Not interested in a container?** Tick **ignore** on its row (or **ignore stack**), or give it the Docker label
`watchdog.ignore=true`. To change the error-burst threshold, or to switch log reading off completely, go to
**Settings → Log checks**.

## 6. Automatic repairs

When logs show a start-order problem, for example the app started before its database was ready and never retried,
the watchdog repairs the whole chain in order:

1. **Databases and caches the app depends on:** checked first. Only one that isn't ready is restarted; a healthy
   database is left alone.
2. **Wait** until each layer is ready: its Docker healthcheck, or running for 20 seconds.
3. **Restart the app**, then the apps and workers that depend on it.
4. **Watch the logs for 3 minutes.** If the error comes back, the repair failed and you're told.

**Where the order comes from.** Each stack's Docker Compose `depends_on`, so there's nothing to set up.

**Limits:**
- At most 3 repairs per container in 6 hours, at least 30 minutes apart.
- On top of that, a hard ceiling of 1 automatic restart per container per 30 minutes and 3 per day.
- At the limit you get **Repair limit reached**, and it stops instead of looping.

Every step goes to `data\logs\repairs.log`. All of this is adjustable under **Settings → Automatic repair**.

**Repair now.** Every container with a log finding or a problem has a **Repair now** button, on the **Stacks** page and
in the **Needs repair** card on the dashboard. It starts the same ordered repair straight away: no waiting for the next
check, the cooldown or the attempt limits. It also runs when automatic repair is off, in report-only mode or paused,
like the manual Restart button. Manual repairs don't count against the automatic limits. While it runs, progress is
checked every 5 seconds and shows in **Repairs & updates** and **Events**.

**Needs repair and Log checks.** The **Needs repair** card lists what is wrong right now, with the buttons. The **Log
checks** card is the history. When a repair is confirmed (the repair's own check passed, or the check after an AI fix),
the problem leaves **Needs repair**, its history entry is marked **✓ repaired**, and **Repair now** refuses to repair it
again until a new problem is found in its logs.

**Ordinary stops.** A container that simply stops or crash-loops is started again after 3 failed checks, with at most 3
attempts per hour. After that you get **Giving up**, and it waits for you. A port conflict is explained in the alert
instead of retried forever.

## 7. Image updates

<img src="screenshots/settings-updates.png" alt="Automatic updates per container" width="800">

**Per container**, under **Settings → Image updates** (the per-container table), or with the **auto** switch on each row of the **Stacks** page:

| Policy | What happens |
|---|---|
| **Automatic** | Updated in the nightly window on the days you tick (none ticked = every night). |
| **Report only** | You're told about new images; nothing changes. This is the default. |
| **Off** | Never checked or touched, not even by *Update all images now*. Databases and caches are Off by default. |

**Hold major.** On by default. An update that jumps a major version (for example 1.x to 2.x) is held and you're told,
instead of it being applied. This works for images that carry a version label.

**What an update does:**
1. Keeps the current image under a rollback tag. It's never deleted.
2. Pulls the new image and redeploys the stack: through Portainer (needs the access token) or with Docker Compose.
3. Waits until everything is healthy (5 minutes) and stays stable (90 seconds), with no restarts and no errors in its logs.
4. If not, it **rolls back automatically**, redeploys the old image, checks again, alerts you, and remembers that image
   version so it isn't tried again.

**Buttons on the dashboard:**
- **Check for updates:** asks the registries now; read-only.
- **Run updates now:** applies updates by the normal rules.
- **Update all images now:** updates every container whose policy isn't *Off*, right now, ignoring *Report only* and
  days. Health checks, rollback and *Hold major* still apply.
- **⇧ Update available** on a container: updates just that container now.

Besides the nightly run, a read-only check runs daily, and right after the watchdog starts, so the badges stay current.

**Update activity panel.** While an update or check runs, the dashboard shows an **Update activity** panel above the
stacks. It has a progress bar and one row per stack with its status: *Queued*, *Checking*, *Saving previous image*,
*Pulling image*, *Redeploying*, *Health check*, *Stability check* or *Rolling back*. Once the stack is finished, the row
shows the result: *Updated*, *Up to date*, *Update available*, *Held*, *Rolled back* or *Failed*.

The **current step** column says exactly what it's doing or waiting for, for example "waiting: shop-wordpress-1:
starting" or "must stay stable 90 s (52 s left)". Click **N steps** to see the stack's full history with times. The
panel refreshes every 3 seconds during a run and stays visible for a day afterwards: press **Hide** to close it.
Up-to-date stacks are hidden unless you tick **show up-to-date stacks**. Runs started from the command line show
here too.

While a container is being updated, its **⇧ Update available** button changes to **⟳ Updating…**, and its stack row
shows **⟳ Updating N…**.

**Images shared by several stacks.** When two stacks use the same image tag (for example `mariadb:10.11`), updating
one stack moves the tag for both. A container that isn't recreated keeps running the old image, and Docker and Portainer
then show its image as a bare id like `e5fe75b2b9de` instead of its name. So the watchdog updates a shared tag only when
**every** container that uses it may be updated in that run, and then redeploys all of those stacks together. If one of
them is set to *Off* (databases are, by default) or *Report only*, the update is **held** and the alert names the
container in the way. Give every container that uses the image the same policy and run the update again.

**Dangling images.** Updates leave the old image behind without a name (`<none>`). The **Dangling images** card in
**Settings → Image updates** lists them and has a **Prune dangling images now** button. Turn on **Prune dangling images
after updates** to clean up automatically after each update run (not while report only is on). Only images with no
name that no container uses, running or stopped, are deleted (`docker image prune` without `--all`). The
`-wd-rollback` images keep their name, so they are never removed. Pruning never runs while an update or a repair is working.

**Stacks the watchdog can't redeploy:** Portainer Git stacks, and standalone containers started with `docker run`.
New images for these are reported, so you can update them by hand.

## 8. Alerts

You get an alert for:

**Problems and recovery**
- container down, recovered, still down (every 4 hours), and giving up
- Docker engine or Portainer problems
- network down and back

**Logs and repairs**
- log problems and error bursts
- repair started, worked, failed or reached its limit

**Updates**
- new images available
- updated, update rolled back, or major update held

**Watchdog**
- the watchdog started, paused or resumed
- a new watchdog version is available

A **container down** alert includes the container's **last log lines**, with secrets removed, so you can usually see
straight away why it stopped.

The same alert isn't repeated within 30 minutes. If the internet is down, alerts wait in a queue and are sent when it's
back. An optional daily summary can be switched on under **Settings → Alerts & connections**. To check your alert setup, press
**Send test alert to all** on the Settings page.

## 9. Day-to-day control

- **Pause.** Use the main switch, the *Pause for* buttons, or the desktop shortcuts. While paused, the watchdog still
  checks, shows status and alerts, but **changes nothing**. A timed pause resumes by itself.
- **Stop a container on purpose.** Use **Stop** on the dashboard. The watchdog leaves it stopped until you press
  **Start**. (A container stopped some other way is started again; tick **ignore** if you want it left alone.)
- **One-shot containers.** Setup or init containers that exit with code 0 are normal. Names like `*-init` are recognised;
  for others, add the Docker label `watchdog.oneshot=true`.
- **Must run.** Stopped, crashed and unhealthy containers are always caught. **Must run** adds an alert when a container
  **disappears** (removed, or lost in a failed redeploy), and treats "created but never started" as a problem. Tick it
  for your main apps and what they depend on (databases, Redis, Temporal). Leave it off for one-shot/init containers,
  test containers, and anything you're about to delete.
- **Reboot on network failure.** Off by default. When on, Windows is rebooted only if all of these are true:
  - the network has been down for 10+ minutes across several independent targets
  - resetting the network adapter and restarting Docker didn't help
  - Windows has been up for 15+ minutes
  - there was no reboot in the last 24 hours

## 10. Updating the watchdog itself

When a new version is published, a **Watchdog X available** badge appears at the top of the dashboard. Click it, read
what's new, and press **Install update**. The watchdog:

1. downloads the update over HTTPS
2. checks it against its published checksum
3. swaps the program files and restarts within about a minute

Your settings, keys and history are kept, and the previous version is saved in `data\update\previous`. An install is
refused while a repair or image update is running.

**Restart watchdog** (under **Settings → About & updates**) restarts the watchdog in about 20 seconds. Your containers
keep running.

## 11. Safety guarantees

- **Never deletes anything you use.** No removing containers, volumes, tagged images or networks. The previous image is
  always kept. The one exception is pruning *dangling* images (no name, used by no container), and only when you press
  the button or turn that option on.
- **Logs before acting.** Every action is logged with its reason *before* it happens.
- **Limits on every automatic action:** retry caps, cooldowns, and "giving up" alerts instead of loops.
- **Always a login.** Every page needs your login, on this PC too. Passwords are stored only as a salted hash, wrong
  passwords are slowed down, and cross-site requests are blocked.
- **This PC unless you say otherwise.** The plain `http://127.0.0.1` address only works on this PC. Other computers
  can only connect through the HTTPS listener, and only after you turn it on ([section 15](#15-your-login-and-access-from-other-computers-https)).
- **AI never acts on its own.** It only suggests; you press the button. Only restart, start, ordered repair and restart
  stack are possible, never deleting anything.
- **Secrets stay secret.** Passwords and tokens are removed from log lines before they appear in an alert, an event or
  the dashboard's log viewer.

## 12. Try it safely with the test stack

The `tools\test-stack` folder holds a throwaway stack: a Redis database and an app that checks Redis **once** at start
and never retries. That's the classic start-order bug. Use it to watch a repair and a rollback happen, without touching
your real apps.

Open a terminal in the install folder and start the stack:

```powershell
docker pull alpine:3.19; docker pull alpine:3.20; docker pull hello-world
docker tag alpine:3.19 wdtest-app:latest
docker compose -f tools\test-stack\docker-compose.yml up -d
```

**Watch a repair:**
1. Make sure **Dry run (everything)** and **Repair: report only** are off on the Settings page.
2. Break the stack:
   ```powershell
   docker stop wdtest-db; docker restart wdtest-app
   ```
3. Within about two minutes you get **Repair started: wdtest-app**. The watchdog starts `wdtest-db`, waits until it's
   healthy, restarts `wdtest-app`, and three minutes later reports **Repair worked**.

**Watch an update and a rollback:**
1. Simulate a new image, then press **Check for updates** on the dashboard:
   ```powershell
   docker tag alpine:3.20 wdtest-app:latest
   ```
2. `wdtest-app` shows **⇧ Update available**. Click it. Expect **Updated**.
3. Now simulate a broken image, press **Check for updates**, and click **⇧ Update available** again:
   ```powershell
   docker tag hello-world wdtest-app:latest
   ```
4. Expect **Update rolled back**. The app is running on the previous image again.

**Clean up:**

```powershell
docker compose -f tools\test-stack\docker-compose.yml down
```

## 13. Troubleshooting

| Symptom | What to do |
|---|---|
| The dashboard doesn't open | Wait a minute after start-up, then check `data\logs\supervisor.log` and `data\logs\watchdog.log`. |
| Antivirus blocks `ContainerWatchdog.exe` | Allow it in your antivirus. Packaged apps like this one are sometimes flagged by habit. |
| No alerts arrive | **Settings → Alerts & connections → Send test alert to all**. The result says which channel failed and why. |
| "Portainer API key not set" | Add the token under **Settings → Alerts & connections** and press **Test token**. |
| Updates are found but not applied | Check the container is *Automatic* and today is one of its days, and that **Updates: report only** is off. Or use **Update all images now**. |
| A container keeps getting restarted | Tick **ignore**, or stop it from the dashboard. |
| Too many error alerts from one app | Tick **ignore** for it, raise **Error burst** under **Settings → Log checks**, or switch a pattern off ([section 14](#14-advanced-custom-error-patterns-and-dependencies)). |
| Forgot the password | On the sign-in page: **Forgot your password?** emails a code (needs email set up). Or, on the watchdog PC, run `ContainerWatchdog.exe --reset-login` in the install folder and create a new login. |
| Browser warns about the certificate (HTTPS) | Normal with the self-signed certificate. Use your own certificate, or Cloudflare Tunnel / a reverse proxy ([section 15](#15-your-login-and-access-from-other-computers-https)). |
| HTTPS address doesn't open from outside | Check **Settings → Account & access** says *running*, forward the port on your router, and restart the watchdog after changing ports. |
| "Ask AI" times out | Local models on a PC without a graphics card are slow: pick a smaller model, raise **Wait for an answer**, or use a cloud AI. |
| Something odd happened | **Recent events** on the dashboard, `data\logs\watchdog.log` and `data\logs\repairs.log` have the full story. |

## 14. Advanced: custom error patterns and dependencies

Everything above works from the dashboard. Two rarer changes need a few lines in `config.yaml` in the install folder.
The watchdog reloads that file by itself when you save it.

**Switch a built-in check off, or make it less sensitive:**

```yaml
log_patterns:
  permission_denied: {enabled: false}
  connection_timeout: {min_hits: 10}
```

**Add your own check for every container**, with `action: alert` or `action: repair`:

```yaml
log_patterns:
  license_expired:
    regex: "License (key )?expired"
    action: alert
    min_hits: 1
    cooldown_minutes: 1440
    title: "License expired"
```

**For one container only**, and to set its dependencies when its compose file doesn't declare them:

```yaml
services:
  my-app:
    depends_on: [my-db, my-cache]
    health: {http: "http://localhost:8080/health"}
    patterns:
      queue_stuck:
        regex: "job queue is full"
        action: repair
        min_hits: 3
```

Container names can use wildcards, for example `my-stack-*`. Anything set here wins over the built-in app profiles.

## 15. Your login, and access from other computers (HTTPS)

**Your login.** Created the first time you open the dashboard. Change the username, password or reset email under
**Settings → Account & access** (you need your current password). Changing the password signs out every other browser;
**Sign out everywhere** does that for all of them. **Sign out** is at the bottom of the left menu.

**Portainer accounts.** Tick **Also let Portainer administrators sign in** and anyone who is an *administrator* in your
Portainer can sign in with their Portainer username and password. Other Portainer users are refused. Your own login
keeps working too, also when Portainer is down.

**Forgot the password.** On the sign-in page, **Forgot your password?** emails a one-time code to the address saved
with the login. It works for 15 minutes and for 5 tries. This needs email (Resend) set up under **Settings → Alerts &
connections**. Without email, run `ContainerWatchdog.exe --reset-login` on the watchdog PC; the next visit creates a new
login.

**Ports.** Under **Settings → Account & access**:

| Setting | Default | What it is |
|---|---|---|
| **Dashboard port on this PC** | 8787 | `http://127.0.0.1:<port>`, only on this PC. The desktop shortcut still points at 8787. |
| **HTTPS port** | 8443 | Used when access from other computers is on. |

Port changes take effect after **Restart watchdog** (Settings → About & updates).

**Access from other computers and the internet.** Tick **Allow access from other computers and the internet (HTTPS)**,
save, then press **Restart watchdog**. The watchdog then:

- listens with HTTPS on the HTTPS port, on every network interface
- adds a Windows Firewall rule for that port (removed again when you turn it off)
- sends secure cookies only, and tells browsers to keep using HTTPS

It never starts without a login, and the first login can never be created over the network.

**The certificate.** Choose one:

1. **Self-signed** (default). Leave the certificate fields empty. Works straight away, but browsers warn once ("not
   private"). Fine on your own network.
2. **Your own certificate.** Put the full paths of the certificate (PEM, full chain) and its key in **Certificate file**
   and **Certificate key file**.
3. **Cloudflare Tunnel or a reverse proxy** (recommended for the internet). Point Cloudflare Tunnel, Nginx Proxy Manager,
   Caddy or Traefik at `https://<this PC>:<HTTPS port>`, and tell it not to check the certificate. It gives your public
   address a trusted certificate, and with a tunnel you don't need to open a port on your router. Put that address in
   **Public address**.

For the internet without a tunnel: forward the HTTPS port on your router to this PC. Use a strong password: anyone who
finds the address can try to sign in (wrong passwords are slowed down to one try per 15 minutes at most).

## 16. AI assistant

Connect one or more services that speak the **OpenAI API**: OpenAI, OpenRouter, Google Gemini, Anthropic, Groq,
Mistral, DeepSeek, xAI, Together, or a model on your own PC or network with **Ollama**, **LM Studio**, or any other
OpenAI-compatible server (Custom). Under **Settings → AI assistant**:

1. Press **+ Add AI provider**.
2. Pick the **Provider**. Name and Base URL are filled in for you; change them if your server is elsewhere, for example
   `http://192.168.1.100:11434/v1` for Ollama on another PC. For Ollama and LM Studio, `/v1` is added if you leave it off.
3. Paste the **API key** if the service needs one. It's saved in `secrets.env` and never shown again; when editing,
   leave it blank to keep the saved key.
4. Press **Load models** and choose the **Model** from the list the service reports, or type a model name.
5. Press **Save**, then **Test** on the provider's row.

**Several providers.** Ask AI tries the enabled providers from top to bottom. When one doesn't answer (offline, out of
credits, too slow), the next one is the fallback, and the answer says which provider replied. Use the arrows to change
the order, the **Enabled** switch to skip one for a while, and **Disconnect** to remove it and its key. **Log lines sent
per question** and **Wait for an answer** apply to all providers.

Then every container with a problem gets an **Ask AI** button. The AI reads:

- the container's state, health and restarts
- what it depends on and their state
- recent watchdog events about it
- its last log lines (150 by default), with passwords, tokens and keys removed

It answers with the likely cause, up to three fixes and anything you have to do by hand. Each fix is a button:
**Restart**, **Start**, **Repair** (the ordered repair) or **Restart stack**. Nothing happens until you press one, and
nothing else is possible: the AI can never delete or change anything. Use Ollama or LM Studio to keep your logs on this
PC. A local model without a graphics card can take a few minutes to answer; **Wait for an answer** sets how long the
watchdog waits.
