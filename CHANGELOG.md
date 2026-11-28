# Changelog

## 2.0

**Error monitoring and repairs**
- **Log checks for every container and stack**, with no setup. Connection refused, timeouts, database not ready,
  Redis unavailable and crashes, plus disk full, out of memory, DNS failures, certificate problems, wrong credentials,
  port conflicts, failed migrations and permission errors.
- **Error lines in any log format** (plain, nginx/Apache, logfmt, JSON, Python and Java traces) are counted per container,
  with dashboard badges per container and stack and a one-click log viewer, secrets removed.
- **"Container down" alerts include the last log lines**, so you see why it stopped.
- **Ordered repair.** Databases and caches first, then apps, then workers, with a wait until healthy at each step and
  a log check afterwards. Retry caps and cooldowns, with an alert when a cap is reached.
- **Automatic dependency map** from Docker Compose files.
- **Built-in app profiles** for databases, n8n, WordPress, Postiz, Temporal, ChatbotX, Portainer and admin tools.

**Image updates**
- **Image updates with rollback.** Per container: Automatic / Report only / Off, allowed days, and hold-major-version.
  Each update keeps the previous image, redeploys through Portainer or Compose, runs a health and stability check,
  and rolls back automatically. Bad images are remembered.
- **Update available** badges on containers and stacks, and one-click update of a single container.
- **Update all images now** button.

**Setup and settings**
- **Setup wizard**, and all settings, keys and tokens on the Settings page, with test buttons.
- **One-click installer.** No Python needed.

**The watchdog itself**
- **Self-update** with checksum verification and a header badge when a new version is available.
- **Restart watchdog** button.

## 1.0

- Container, Docker engine, Portainer and network monitoring, with restarts and safety limits.
- Network recovery ladder: adapter reset, Docker restart, optional strict reboot.
- Email and Telegram alerts with cooldowns and an offline queue.
- Local dashboard with pause switch, stacks view, ignore and must-run controls.
