---
layout: post
toc: true
promote_deployonfriday: true
title: "The Only Address That Always Resolves"
date: 2026-12-01
author: AK
description: "What still works in my homelab when the internet drops or a server goes down, and how I check local access, public links, and alerts."
tags:
  - homelab
  - home-network
  - self-hosted
  - dns
  - pfsense
  - cloudflare-tunnel
  - immich
  - monitoring
  - uptime-kuma
  - raspberry-pi
  - backups
  - sre
---

> Home. The only address that always resolves. The only server that never goes down. The only place you can always ping.

Someone sent me that after looking at the blog. I liked the idea of home being the address you can always find your way back to. I laughed at the part about the server never going down. I've got one ISP, and my servers still need maintenance.

When something in my lab goes down, I want to know what actually broke, what I can still use from home, and whether the alert will reach me if I'm out.

By "from home," I mean from a device on my own Wi-Fi or wired network. My phone on cellular is coming in from the outside, even when I'm sitting on the couch. That difference matters when a public link stops working.

---

## When the Public Link Fails {#the-address-that-always-resolves}

I started with a public Immich share that had stopped responding. pfSense had logged the WAN gateway going offline shortly before DNS lookups from the tunnel container started timing out. The connector relied on the host's resolver to find Cloudflare's edge. While those lookups were failing, it restarted six times.

By the time I checked, the local proxy was answering its health check and the public share was responding again. I could see the order of events in the logs. What knocked the gateway offline in the first place was still unclear.

I kept pfSense as the primary resolver and added fallback resolvers for that one tunnel connector. I tested that the connector could resolve names with the primary unavailable and checked that the public share still worked. That gives the tunnel another resolver to try as long as it still has a working internet connection.

If my ISP goes down, a public share that relies on Cloudflare Tunnel can stop working even when I'm on home Wi-Fi. The share still uses the public route. Immich can remain available through a local address if the app and its storage are still up.

Next time, I'd try the public link from cellular and open a photo in Immich through its local address on Wi-Fi. If the photo loads locally and the public link is down, I know to start with the public route. If both fail, I also need to check what's happening on the home network and on the server itself.

## When the Dashboard Says Offline {#the-only-place-you-can-always-ping}

My Minecraft server once showed **Offline** in Homepage, my lab dashboard, while the server was running. The card relied on a UDP probe that was giving me the wrong answer. I switched it to use Minecraft's own status response and verified that Homepage could read it.

I still use ping for basic reachability. If I'm checking a game server, though, I want a response from the game server itself. For a photo share, I'd rather check the URL somebody is actually going to open. The more closely a check resembles what someone is trying to do, the easier it is to decide what to look at when it fails.

I run one Uptime Kuma instance on a Raspberry Pi at home and another on a virtual private server (VPS) elsewhere. The Pi checks services on the local network. The VPS checks what it can reach from outside and expects a regular check-in from home. A missed check-in tells me it has lost contact with the house. I still need to work out why. [How I set up the two monitors]({{ '/2026/06/22/uptime-kuma-dual-layer-monitoring.html' | relative_url }})

Both of my Uptime Kuma instances and Grafana send alerts to ntfy, which I host at home. I tested a notification from the VPS and saw it come through on my phone. The VPS reaches ntfy over WireGuard, so if my home internet goes down, that path goes with it. I keep Telegram configured on the VPS so it can still tell me when it stops hearing from home. [ntfy documentation](https://docs.ntfy.sh/)

## When I Reboot a Server {#the-server-that-never-goes-down}

Say I reboot a Proxmox host for maintenance and shut down a virtual machine that runs one of my apps. That app is down for me on Wi-Fi too, until the VM and app come back. My Pi is on separate hardware, so it can keep running Uptime Kuma and Vikunja while that host reboots, as long as the network and any services they depend on stay up.

I put the monitor on a separate machine so I could keep checking the rest of the lab during maintenance. Then I gave the Pi a nightly backup job that stopped Docker while it ran. I had managed to take my own monitor offline every night.

I changed the backup to run with SSH, Docker, and cron online. During the live test I kept checking SSH, Uptime Kuma, and Vikunja, my task app, while it wrote the archive to my NAS. All three stayed reachable and no containers restarted. The archive passed checksum verification, and I opened the saved Kuma and Vikunja databases in isolated containers. I still haven't tested a full boot from a spare drive.

That was a much more satisfying result than seeing a backup job finish. I could use the Pi while the job was running, and I could read some of the data I'd need to get it back. Both mattered.

## What I Want to Keep Working

If the internet drops, I care about whether I can still open my photos, see what's on the task list, or find out whether the game server is running. Those are the things I'd actually try from home Wi-Fi. I'd use the same bookmarks I'd normally use, because that's exactly what someone else in the house is going to do.

I still like the line about home always answering a ping. Around here, I'd settle for someone being able to get to their stuff while I'm asleep.
