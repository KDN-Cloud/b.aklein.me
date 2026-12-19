---
layout: post
#comments: false
promote_deployonfriday: true
toc: true
title: "Two-Layer Uptime Monitoring with Uptime Kuma: Internal Pi4 and External VPS"
date: 2026-06-22
lastmod: 2026-12-19
author: AK
description: "How I run Uptime Kuma on a Raspberry Pi 4 and a VPS for internal monitoring, external service checks, and a heartbeat that can alert me when home internet goes down."
tags:
  - uptime-kuma
  - monitoring
  - homelab
  - self-hosted
  - raspberry-pi
  - raspberry-pi-4
  - pi4
  - vultr
  - vps
  - wireguard
  - split-tunnel
  - uptime
  - observability
  - infrastructure
  - devops
  - sre
  - docker
  - docker-compose
  - nginx-proxy-manager
  - npm
  - proxmox
  - linux
  - sysadmin
  - homelab-monitoring
  - internal-monitoring
  - external-monitoring
  - heartbeat
  - push-monitor
  - cron
  - bash
  - kdn-lab
  - variablenix
  - homelab-infrastructure
  - selfhosted
  - home-network
  - networking
  - cloudflare
  - letsencrypt
  - ssl
  - internet-monitoring
  - uptime-monitoring
  - service-monitoring
  - homelab-observability
  - status-page
---

A single Uptime Kuma instance has a fundamental blind spot: it can not tell you when the thing it's running on is the problem.

If your home internet drops, the monitor might still be running, but its notifications may have nowhere to go. If the host itself goes down, so does your alerting. You get silence when you most need a notification. For a homelab setup where you actually want to know when things are broken, that is not good enough.

The solution is two instances with different vantage points. One lives on the Lab VLAN and knows everything about your internal services. The other lives outside, has its own internet connection, and watches both your external presence and whether your home is reachable at all.

Here is how mine is set up.

---

## The Architecture

**Internal: Raspberry Pi 4 (on the Lab VLAN)**

The Pi4 runs Uptime Kuma in Docker and handles everything internal. It reaches services by private IP or internal hostname, which means it can monitor things that are not exposed to the internet at all. No reverse proxy needed for the checks themselves, low resource footprint, dedicated hardware so it is not competing with anything else on the fleet.

What it monitors:
- Internal services by LAN IP or `.lab.yourdomain.com` hostname
- Local device reachability (ping monitors for network equipment, NAS, etc.)
- Services that are only accessible from inside the VLAN

**External: Vultr VPS**

The VPS runs its own Uptime Kuma instance. It has an independent internet connection, so if your home goes dark, this instance stays up and can alert you. It monitors your public-facing services, DNS, and critically, whether your home network is reachable.

It also monitors internal services over a WireGuard split tunnel, which I will cover below.

---

## Internal Instance Setup

The Pi 4 runs Uptime Kuma v2 in Docker Compose. The example below uses a local data directory and a placeholder for the host's LAN address.

```yaml
services:
  uptimekuma:
    image: louislam/uptime-kuma:2
    container_name: Uptime-Kuma
    hostname: uptimekuma
    mem_limit: 4g
    cpu_shares: 1024
    ports:
      - "${KUMA_LAN_BIND_IP:?Set the host LAN bind address}:3001:3001"
    volumes:
      - ./data:/app/data
    environment:
      TZ: America/Los_Angeles
    restart: unless-stopped
```

My Pi also mounts the Docker socket for container monitors. I left it out of the example because [access to the Docker daemon is privileged](https://docs.docker.com/engine/security/). Skip the socket if you're only using HTTP, TCP, or ping monitors. Keep `/app/data` on [storage that supports SQLite's file locking](https://github.com/louislam/uptime-kuma/wiki/%F0%9F%94%A7-How-to-Install). A network mount is not a safe default.

Set `KUMA_LAN_BIND_IP` to a private IP assigned to your Pi, and restrict access to the LAN or VPN. My reverse proxy uses a Cloudflare DNS challenge for the certificate. These URLs and addresses are examples:

```text
https://grafana.lab.example.com
https://authentik.lab.example.com
http://10.30.0.10:631    # Example CUPS endpoint
```

Ping monitors cover network hardware:

```text
10.30.0.1    # Example router
10.30.0.2    # Example core switch
```

Nothing fancy here. The Pi4 stays on and awake, Docker keeps the container running, Uptime Kuma does its job.

---

## External Instance Setup

The VPS now runs Kuma v2 alongside NPMplus. They share a Docker network. Kuma's direct port binds to a private interface, and the public HTTPS route goes through the proxy.

This is the Kuma part of the stack. It assumes you've set up [NPMplus](https://github.com/ZoeyVid/NPMplus) separately and attached it to the same Docker network. I haven't included my proxy database, admin login setup, or deployment secrets.

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    hostname: uptimekuma
    mem_limit: 4g
    cpu_shares: 1024
    restart: unless-stopped
    ports:
      - "${KUMA_VPN_BIND_IP:?Set the host VPN bind address}:3001:3001"
    volumes:
      - ./data:/app/data
    environment:
      TZ: America/Los_Angeles
    networks:
      - proxy

networks:
  proxy:
    external: true
    name: ${PROXY_NETWORK:-npm-network}
```

NPMplus proxies `status.example.com` to `http://uptime-kuma:3001` on the shared Docker network. Set `KUMA_VPN_BIND_IP` to the VPS's private VPN IP, or omit the `ports` block if the proxy is all you need. Keep the proxy's admin port off the public internet. If you're coming from the old v1 example, back up the existing data and follow [Kuma's v1-to-v2 migration guide](https://github.com/louislam/uptime-kuma/wiki/Migration-From-v1-To-v2) before changing the image tag. Don't switch the bind mount to a new, empty directory during the migration.

What the external instance monitors:
- Public-facing services by their public domain names
- DNS resolution (a DNS monitor that actually queries a name, not just a TCP connection to port 53)
- Reachability over WireGuard (a check against a service behind the tunnel, not a TCP probe of WireGuard's UDP port)
- Internal services via split tunnel (see below)

---

## Monitoring Internal Services From the Outside via Split Tunnel

This is the part that makes the external instance actually useful for internal visibility.

The VPS is a WireGuard peer on the same mesh as the rest of the lab fleet. With a split tunnel configured correctly, traffic destined for the permitted home subnets routes through the tunnel while other traffic uses the VPS's own internet connection. Verify the route and firewall rules from the Kuma container's point of view, not just from a shell on the host.

Why this matters: the external instance can detect failures that originate inside the lab but do not manifest as an internet outage. If a service goes down but your internet is fine, the external monitor catches it. If your internet goes down, the external monitor catches that too. You get coverage in both directions.

I covered this in more detail in [my WireGuard and pfSense write-up]({% post_url 2026/2026-06-12-wireguard-pfsense-site-to-site %}). On the VPS I list the subnets I need instead of asking for a default route through home. The values below are examples:

```ini
[Peer]
PublicKey = <pfSense WireGuard public key>
PresharedKey = <preshared key>
Endpoint = vpn.example.com:51820
AllowedIPs = 10.30.0.0/24, 10.40.0.0/24, 10.90.0.0/24
PersistentKeepalive = 25
```

With this in place, the external Uptime Kuma can monitor internal services by their LAN IPs without sending all VPS internet traffic through your home connection. Your home internet going down means the tunnel drops, but the VPS remains independently operational and can alert you that the tunnel is gone.

---

## Heartbeat Monitor: Is My Home Internet Up?

The most useful monitor on the external instance is a push heartbeat that answers the question: is my home internet working?

The way push monitors work in Uptime Kuma: the external instance creates a monitor of type `Push`, which generates a unique URL. Something on your home network has to ping that URL on a regular schedule. If the pings stop, Uptime Kuma marks it down and alerts you. This inverts the normal check direction and lets you detect outbound internet failures from a home device's perspective.

On the Pi 4 (or any always-on Lab VLAN device), a cron job sends the heartbeat. The HTTPS request is the check, so there's no need to gate it on ICMP. Some hosts drop pings just fine while serving HTTPS.

```bash
#!/usr/bin/env bash
set -euo pipefail

if curl --fail --silent --max-time 5 --url \
    "${KUMA_PUSH_URL:?Set the generated Push URL}" | jq -e '.ok == true' >/dev/null; then
    printf '%s [OK] Heartbeat accepted\n' "$(date '+%Y-%m-%dT%H:%M:%S%z')"
else
    printf '%s [ERROR] Heartbeat failed\n' "$(date '+%Y-%m-%dT%H:%M:%S%z')" >&2
    exit 1
fi
```

Save this as `/usr/local/bin/heartbeat.sh`, make it executable, and install `jq` on the sender. Put the URL generated by Kuma in a file owned by the cron user, such as `$HOME/.config/kuma-heartbeat.env`, with permissions `0600`. The token is part of the URL, so keep it out of Git, screenshots, and any proxy access logs you share:

```bash
export KUMA_PUSH_URL='https://status.example.com/api/push/REPLACE_WITH_GENERATED_TOKEN?status=up'
```

Two cron entries send it roughly every 30 seconds. In Kuma, set the expected heartbeat interval longer than the sending cadence and tune the retry settings for the notification delay you're comfortable with:

```cron
* * * * * . "$HOME/.config/kuma-heartbeat.env" && /usr/local/bin/heartbeat.sh >/dev/null
* * * * * sleep 30 && . "$HOME/.config/kuma-heartbeat.env" && /usr/local/bin/heartbeat.sh >/dev/null
```

Test it as the cron user, then briefly pause the sender to confirm that an alert arrives. A missed heartbeat can also mean the sender, DNS, or the VPS's HTTPS route broke. I use the other monitors to narrow it down.

---

## What Each Instance Owns

To keep this from getting confusing as you add monitors, keep the responsibilities clearly separated:

| Check Type | Internal (Pi4) | External (VPS) |
|---|---|---|
| Internal services by Lab VLAN IP | Yes | Via WireGuard tunnel |
| Public-facing services | No | Yes |
| Network hardware ping | Yes | No |
| Internet connectivity | No | Via push heartbeat |
| Reachability through the tunnel | No | Yes (check a service on the far side) |

The overlap on internal services is intentional. If only the VPS loses a service the Pi can still reach, I check the tunnel and the remote route first. If both lose it, I look at the service and what the two paths share. Neither monitor replaces a check from the same network and URL your users actually use.

---

## Alerting

Both instances send notifications independently. I use Telegram for both so I get a message regardless of which monitor catches something first. Setup is the same on either instance: `Settings > Notifications > Add New > Telegram`, plug in your bot token and chat ID, and assign it to monitors.

The external instance also has a status page. Kuma's built-in status page feature handles this under `Status Pages` in the sidebar. Add only the monitors and names you want publicly visible.

---

## The Result

When my home internet went down during a neighborhood outage last year, I got a Telegram notification from the external VPS within two minutes. The internal instance was obviously unreachable. But the VPS kept running, saw the heartbeat stop, and alerted me immediately.

That is the whole point of the dual-layer setup. One instance cannot do this alone.
