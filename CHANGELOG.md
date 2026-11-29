# Changelog

## 2.1

**Access and security**
- **Login for the dashboard**, created on first start. Change the username, password and reset email in Settings,
  reset a forgotten password with a code sent by email, or sign in with a Portainer administrator account.
- **HTTPS access from other computers** (opt-in), with your own certificate or a self-signed one, and the dashboard
  and HTTPS **ports selectable** in Settings.

**Repairs**
- **Repair now** and **Ask AI** buttons on every log finding: in the Log checks card, on the container and on the
  Events page. Repair now starts the ordered repair immediately, even in report-only mode.
- **AI assistant** with any OpenAI-compatible provider (OpenAI, OpenRouter, Ollama, LM Studio, Gemini, Anthropic,
  Groq, Mistral, DeepSeek, xAI, Together or a custom address). Add several, pick the model from a list, and they're
  tried in order. The AI suggests a fix, you press the button, and the watchdog checks 45 seconds later whether it
  worked and offers **Ask AI again** if not.
- **Needs repair panel** on the overview: what is wrong right now, each with Repair now / Ask AI. Once a repair is
  confirmed, the problem leaves the panel, the Log checks history marks it **✓ repaired**, and Repair now refuses
  to repair it again until a new problem is found.

**Image updates**
- **Shared image tags stay correct.** A tag used by several stacks is only moved when all of them can be updated,
  so Portainer no longer shows an image as a bare id like `e5fe75b2b9de`.
- **Prune dangling images**: a button in Settings, and an option to do it after each update run. Only images with
  no name that no container uses are removed; rollback images are kept.

**Dashboard**
- The ignore, must run and auto boxes take effect immediately instead of after the next check.
- The login page text stays inside its box.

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
