# Jindal NMS — Public Portal

**Live site (Cloudflare Pages):** https://jindalnms.pages.dev/
**GitHub Pages mirror:** https://ranjitasahuranjita077-ai.github.io/jindalnms/

This is the lightweight static portal for the **Jindal NMS** network monitoring server.
Static hosting (Cloudflare Pages / GitHub Pages) cannot run LibreNMS itself, so the portal automatically redirects visitors to the live **LibreNMS** dashboard over HTTPS.

## How it works

- `index.html` — branded landing page with an automatic redirect (3 seconds) and a manual button.
- `live-url.js` — holds the current URL of the LibreNMS instance (`window.NMS_LIVE_URL`).
- The Cloudflare Pages site (`jindalnms.pages.dev`) loads `live-url.js` from the GitHub Pages mirror, so it always follows the current tunnel URL.

## Automatic updates

The NMS server (`NMSSERVER`) runs a systemd timer (`nms-portal-sync.timer`) that detects the current
Cloudflare tunnel URL, updates `live-url.js`, commits, and pushes to this repository using a
repository-scoped SSH deploy key. This keeps both portals working even after a reboot changes the
tunnel hostname.

## Backend

The actual LibreNMS dashboard (polling, alerting, syslog, SNMP traps) runs on the NMS server, not on Pages.
