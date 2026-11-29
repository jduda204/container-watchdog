# Installing Container Watchdog

About five minutes. Nothing to edit in Notepad. For everything after installing, see the full
[user guide](SETUP.md).

## Before you start

- Windows 10 or 11 with **Docker Desktop** running.
- If your stacks are managed in **Portainer**, have Portainer open: the wizard asks you for an access token so the
  watchdog can redeploy stacks when it updates images. Without a token, updates are still found and reported, just
  not applied.
- Optional, for alerts: a [Resend](https://resend.com) account with a verified domain (email), and/or a Telegram bot
  made with [@BotFather](https://t.me/BotFather) (chat).

## 1. Install

1. Unzip `ContainerWatchdog-<version>-windows.zip` to a permanent folder, for example `C:\ContainerWatchdog`.
2. Double-click **Install.cmd** and click **Yes** when Windows asks for administrator rights.

The installer:

- registers the **Container Watchdog** startup task, which runs at power-on whether or not anyone signs in, using
  your account, with no password stored
- creates `config.yaml` and `secrets.env` (readable only by you, SYSTEM and Administrators)
- runs a one-cycle self-test
- adds desktop shortcuts: **Dashboard**, **Pause 30 min**, **Pause**, **Resume**
- opens the dashboard at **http://127.0.0.1:8787**, where you create your login before the setup wizard

## 2. The setup wizard

The dashboard opens the wizard on first visit:

1. **Your containers.** What the watchdog found, and which apps it recognised. Recognised apps get tuned health checks,
   error patterns and update schedules automatically.
2. **Alerts.** Enter your Resend key and addresses and/or your Telegram bot token, and press **Test** for each.
   For Telegram, send your bot a message and press **Find my chat id**.
3. **Portainer.** Paste an access token (Portainer → *My account* → *Access tokens* → *Add access token*) and
   press **Test token**.
4. **How careful.** Start with **Watch and report only** (recommended for the first day): the watchdog tells you
   what it would do without doing it. Switch to fixing and updating on the Settings page when the reports look right.
5. **Done.**

You can run the wizard again any time from **Settings**.

## 3. Day to day

- **Dashboard.** Every stack and container, their health, what the watchdog did, and update badges.
- **Pause.** The main switch, or the desktop shortcuts. While paused it watches and reports but changes nothing.
- **Settings.** Alerts and keys, repair and update options, the per-container update table, and **About and updates**
  for new versions of the watchdog itself.
- **Restart watchdog.** Under *Settings → About and updates*. Your containers keep running.

## Uninstall

Double-click **Uninstall.cmd**. It removes the startup task and shortcuts, and keeps your `config.yaml`,
`secrets.env` and history in case you reinstall. Delete the folder to remove everything.

## Troubleshooting

| Symptom | What to do |
|---|---|
| Dashboard doesn't open | Wait a minute after boot. Check `data\logs\supervisor.log` in the install folder. |
| Antivirus blocks the exe | Allow `ContainerWatchdog.exe` in your antivirus. It's a packaged Python app, which some scanners flag by habit. |
| "Portainer API key not set" | Add the token in **Settings → Alerts and connections**, then press **Test token**. |
| Updates are found but not applied | Check that the container's policy is *Automatic* and today is one of its days, or use **Update all images now**. Also check that **Updates: report only** is switched off in Settings. |
| A container keeps getting restarted | Tick **ignore** on its row, or stop it from the dashboard: stopped containers are left alone until you press Start. |
