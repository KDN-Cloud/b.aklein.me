---
layout: post
toc: true
promote_deployonfriday: true
title: "The Only Address That Always Resolves"
date: 2026-12-01
author: AK
description: "What a broken Immich share, a false Minecraft alert, and a live Raspberry Pi backup taught me about keeping my homelab available."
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

Someone sent me that after looking at the blog. I laughed at the second line. I only have one ISP at home, so I run Uptime Kuma in two places. If that connection drops, the Pi can keep checking the local network and the VPS can alert me when it stops hearing from home.

Then I thought about a public photo share that briefly stopped responding. Was the app down, or had people outside the house lost their way in?

That's the part of the quote I keep coming back to. When something goes down, what can I still use?

---

## The Address That Always Resolves

I started with a public Immich share that had stopped responding. pfSense had logged the WAN gateway going offline shortly before DNS lookups from the tunnel container started timing out. The connector relied on the host's resolver to find Cloudflare's edge. While those lookups were failing, it restarted six times.

By the time I checked, the local proxy was answering its health check and the public share was responding again. I could see the order of events in the logs. What knocked the gateway offline in the first place was still unclear.

I kept pfSense as the primary resolver and added fallback resolvers for that one tunnel connector. I tested that the connector could resolve names with the primary unavailable and checked that the public share still worked. That gives the tunnel another resolver to try as long as it still has a working internet connection. A complete loss of internet access still takes the public route away.

If this happens again, the first two things I want to try are the public link from outside and the local app from inside. If the usual local name fails too, I can check whether the app responds directly on the LAN. That tells me where to look before I spend time restarting containers. An app can be healthy and still be unreachable by the name someone has bookmarked.

## The Only Place You Can Always Ping

My Minecraft server once showed **Offline** in Homepage, my lab dashboard, while the server was running. The card relied on a UDP probe that was giving me the wrong answer. I switched it to use Minecraft's own status response and verified that Homepage could read it.

I still use ping for basic reachability. If I'm checking a game server, though, I want a response from the game server itself. For a photo share, I'd rather check the URL somebody is actually going to open. The more closely a check resembles what someone is trying to do, the easier it is to decide what to look at when it fails.

That's also why I run an internal Uptime Kuma instance on a Raspberry Pi and an external one on a VPS. From the Pi, I can check services on the LAN. From the VPS, I can see what is reachable from outside while the Pi is sitting on the wrong side of a WAN outage. Having both views gives me somewhere to start. [How I set up the two monitors]({{ '/2026/06/22/uptime-kuma-dual-layer-monitoring.html' | relative_url }})

Both of my Uptime Kuma instances and Grafana send alerts to ntfy, which I host at home. I tested a notification from the VPS and saw it come through on my phone. The VPS reaches ntfy over WireGuard, so if my home internet goes down, that path goes with it. I keep Telegram configured on the VPS so it can still tell me when it stops hearing from home. [ntfy documentation](https://docs.ntfy.sh/)

## The Server That Never Goes Down

My first approach to backing up that Pi stopped Docker while the backup ran. I had put the monitor on a separate machine so it could keep checking the rest of the lab during maintenance. Then I'd given that machine a maintenance job that took the monitor down every night.

I changed the backup to run with SSH, Docker, and cron online. During the live test I kept checking SSH, Uptime Kuma, and Vikunja, my task app, while it wrote the archive to my NAS. All three stayed reachable and no containers restarted. The archive passed checksum verification, and I opened the saved Kuma and Vikunja databases in isolated containers. I still haven't tested a full boot from a spare drive.

That was a much more satisfying result than seeing a backup job finish. I could use the Pi while the job was running, and I could read some of the data I'd need to get it back. Both mattered.

## What I Want to Keep Working

There are still plenty of things in my lab that need the internet. A public photo link is one of them. If the connection drops, I'd like to be able to look at those same photos from home, see what's on the task list, or find out whether the game server is running. Ideally anyone in the house can do that from the bookmark they already use.

I still like the line about home always answering a ping. Around here, I'd settle for someone being able to get to their stuff while I'm asleep.
