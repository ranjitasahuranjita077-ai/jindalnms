# Jindal NMS — Public Portal

**Live site:** https://ranjitasahuranjita077-ai.github.io/jindalnms/

This is a lightweight static portal page for the **Jindal NMS** network monitoring server.
GitHub Pages can only host static content, so this page automatically redirects visitors to the live **LibreNMS** instance over HTTPS.

## How it works

- `index.html` — branded landing page with an automatic redirect (3 seconds) and a manual button.
- `live-url.js` — holds the current URL of the LibreNMS instance (`window.NMS_LIVE_URL`).
  The NMS server updates this file automatically whenever its secure tunnel hostname changes.

## Automatic updates

The NMS server (`NMSSERVER`) runs a systemd timer (`nms-portal-sync.timer`) that detects the current
Cloudflare tunnel URL, updates `live-url.js`, commits, and pushes to this repository using a
repository-scoped SSH deploy key. This keeps the portal working even after a reboot changes the
tunnel hostname.

## Backend

The actual LibreNMS dashboard (polling, alerting, syslog, SNMP traps) runs on the NMS server, not on GitHub Pages.
