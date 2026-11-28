# Frequently asked questions

### Isn't Docker's `restart: unless-stopped` enough?
It restarts a container that *exits*. It does nothing when an app is running but broken, for example when it
started before its database was ready and never retried. It doesn't restart things in the right order. It doesn't
update images or roll them back. It doesn't tell you anything. Container Watchdog covers those cases.

### How is this different from Watchtower?
Watchtower updates images. Container Watchdog updates images **and checks the result**: it keeps the previous
image, redeploys the whole stack the way Portainer or Compose would, waits until everything is healthy and stable,
and **rolls back automatically** if not. It remembers a bad image so it isn't tried again. It also does everything
that isn't updating: restarts, log checks, ordered repairs, network recovery, alerts and a dashboard.

### Will it ever delete my data?
No. It can start, restart and stop containers, pull and tag images, and redeploy a stack. It never removes
containers, volumes, images or networks, and never runs `prune`. The image you were running is always kept so you
can go back.

### Will it update my database and break it?
Not unless you ask it to. Databases and caches are recognised automatically and set to **Off**: they're never
updated, not even by *Update all images now*. Apps default to **Report only**, so you're told about new images, and
you choose which ones update automatically.

### What happens if an update breaks something?
The watchdog notices within minutes, because the stack doesn't become healthy, errors appear in the logs, or a
container restarts. It puts the previous image back, redeploys, checks again, and alerts you. That image version is
then skipped automatically.

### Can I try it without it changing anything?
Yes, and that's the default. A new install starts in **report-only mode**: it watches, alerts, and logs exactly what
it *would* have done. Switch on fixing and updating when you trust it, separately if you like.

### Does it reboot my PC?
Only if you switch that on, and then under strict rules. The network must have been down for 10+ minutes across
several independent targets, an adapter reset and a Docker restart must already have failed, Windows must have been
up for at least 15 minutes, and there's never more than one reboot per 24 hours.

### Do I need Portainer?
Only to *apply* image updates to stacks that Portainer manages, because the watchdog redeploys them through
Portainer's API so Portainer stays in charge. Plain Docker Compose stacks are redeployed with Compose directly.
Everything else works without Portainer.

### Is the dashboard exposed to my network?
No. It listens on `127.0.0.1`, this PC only, and refuses to bind to all interfaces. If you want remote access, set a
dashboard password and put it behind your own HTTPS reverse proxy.

### Linux or macOS?
Container Watchdog is built for **Windows with Docker Desktop**, including Windows-specific recovery such as resetting
the network adapter, restarting Docker Desktop and WSL, and Windows startup tasks. If you need another platform,
say so in an [early access request](../../../issues/new?template=early-access.yml).

### How do updates of the watchdog itself work?
When a new version is out you see a badge in the dashboard. *Settings → About and updates → Install update*
downloads it over HTTPS, verifies its checksum, and swaps the program files while keeping your settings, keys and
history. The previous version is kept for rollback.
