---
title: Block TikTok with pfSense + pfBlockerNG
toc: true
date: 2023-08-27
lastmod: 2026-12-19
description: "Block TikTok on your network using pfSense and pfBlockerNG: DNSBL, IP blocklists, ASN blocking, DoH blocking, and kill states for complete coverage."
promote_deployonfriday: true
tags:
- tiktok
- bytedance
- pfsense
- pfsense-plus
- pfblockerng
- dnsbl
- dns-blocking
- doh
- dns-over-https
- dot
- dns-over-tls
- firewall
- network-security
- homelab
- self-hosted
- blocklist
- unbound
- ip-blocking
- privacy
- parental-controls
- asn-blocking
- asn
- bytedance-asn
- wireguard
- vpn-blocking
- kill-states
- pfsense-states
- network-filtering
- tiktok-block
- block-tiktok
- block-tiktok-pfsense
- pfblockerng-dnsbl
- pfblockerng-ip
- dns-resolver
- firewall-rules
- network-segmentation
- homelab-networking
- netgate
- netgate-6100
- M4jx
---

The old coygeek post that everyone referenced for this is long gone. Since I run pfBlockerNG on my Netgate 6100 and have a `Block_Tik_Tok` DNSBL group already in production, figured it was time to write this up properly, including the parts the original post skipped, like IP and ASN blocking.

## Why bother blocking it at the firewall?

App-level blocking is a joke. Browser extensions don't help on mobile. If you want TikTok off your network, whether for your kids, a corporate policy, or because you'd prefer ByteDance not hoover up everything on your LAN, you need to do it at the DNS and IP layer. This post covers both.

## Prerequisites

- pfSense (Plus or CE) with pfBlockerNG-devel installed
- Unbound configured as your DNS resolver (pfBlockerNG DNSBL hooks into Unbound)
- pfBlockerNG enabled and the DNSBL feature turned on

---

## Part 1: DNSBL / Block TikTok Domains

### Create a new DNSBL Group

Navigate to:

```
Firewall → pfBlockerNG → DNSBL → DNSBL Groups → + Add
```

Or directly: `https://pfsense.lan/pfblockerng/pfblockerng_category.php?type=dnsbl`

**Group settings:**

| Field | Value |
|---|---|
| Name | `Block_Tik_Tok` |
| Description | `Block TikTok and ByteDance infrastructure` |
| Action | `Unbound` |
| Update Frequency | `Once a day` |
| Logging/Blocking Mode | `DNSBL WebServer/VIP` |

### Option A: Use an auto-updating feed (recommended)

The community feed I used is [M4jx's TikTokBlockList](https://github.com/M4jx/TikTokBlockList). Check its recent updates and test the feed on your network before relying on it; a successful download doesn't tell you how fresh the entries are.

Under **DNSBL Source Definitions**, add:

| Field | Value |
|---|---|
| Format | `Auto` |
| State | `ON` |
| Source | `https://raw.githubusercontent.com/M4jx/TikTokBlockList/main/hosts` |
| Header/Label | `TikTok` |

This refreshes the copy pfBlockerNG has when the publisher changes the list. It doesn't discover new domains on its own.

### Option B: Manual DNSBL Custom_List

If you'd rather maintain a static list (or supplement the feed), paste the following into the **DNSBL Custom_List** section at the bottom of the group edit page:

```
abtest-va-tiktok.byteoversea.com
isnssdk.com
lf1-ttcdn-tos.pstatp.com
muscdn.com
musemuse.cn
musical.ly
p1-tt-ipv6.byteimg.com
p1-tt.byteimg.com
p16-ad-sg.ibyteimg.com
p16-tiktok-sg.ibyteimg.com
p16-tiktok-sign-va-h2.ibyteimg.com
p16-tiktok-va-h2.ibyteimg.com
p16-tiktok-va.ibyteimg.com
p16-va-tiktok.ibyteimg.com
p26-tt.byteimg.com
p3-tt-ipv6.byteimg.com
p9-tt.byteimg.com
sf1-ttcdn-tos.pstatp.com
sf16-ttcdn-tos.ipstatp.com
sf6-ttcdn-tos.pstatp.com
sgsnssdk.com
tiktok.com
tiktokcdn-in.com
tiktokcdn.com
tiktokcdn.com.c.bytetcdn.com
tiktokcdn.com.c.worldfcdn.com
tiktokcdn.com.wsdvs.com
tiktokcdn.liveplay.myqcloud.com
tiktokv.com
ttlivecdn.com
ttlivecdn.com.c.worldfcdn.com
ttlivecdn.com.wsdvs.com
ttoversea.net
```

> **Note:** pfBlockerNG DNSBL does **not** support regex or wildcard entries in the Custom_List. One domain per line, no patterns.

---

## Part 2: IP Blocking (Because DNS Isn't Enough)

DNSBL only applies to queries handled by your resolver. Clients using an external encrypted resolver won't necessarily see those DNSBL answers. IP rules can add coverage for known destinations, but shared CDN ranges can hit unrelated services too.

### IPv4

Navigate to `Firewall → pfBlockerNG → IP → IPv4 → + Add`

| Field | Value |
|---|---|
| Name | `TikTok_IPv4` |
| Description | `TikTok IPv4 ranges` |
| State | `ON` |
| Source | `https://raw.githubusercontent.com/M4jx/TikTokBlockList/main/ipv4s` |
| Header/Label | `TikTok` |
| Action | `Deny Both` |
| Update Frequency | `Once a day` |

### IPv6

Navigate to `Firewall → pfBlockerNG → IP → IPv6 → + Add` with the same settings, different source:

```
https://raw.githubusercontent.com/M4jx/TikTokBlockList/main/ipv6s
```

---

## Part 3: Block DoH (DNS over HTTPS)

An application or browser configured to use a different resolver may not consult pfSense for its DNS answers. Firefox's behavior varies by settings and policy, so check the client instead of assuming a particular default.

Block known DoH providers via DNSBL. I have a dedicated `DoH` group for this. pfBlockerNG ships with a DoH feed, or you can reference the Netgate forum thread that covers it:

[https://forum.netgate.com/topic/154408/firefox-users-and-doh/](https://forum.netgate.com/topic/154408/firefox-users-and-doh/)

See [Netgate's external DNS blocking recipe](https://docs.netgate.com/pfsense/en/latest/recipes/dns-block-external.html). Restrict external TCP/UDP 53 on the intended segments; TCP 853 is commonly used for DNS over TLS and UDP 853 for DNS over QUIC. DoH uses the same port as ordinary HTTPS, so blocking all port 443 traffic is not a useful DNS control. Managed browser or device policy is more predictable than keeping a list of public DoH addresses.

---

## Part 3.5: Decide Whether This Applies to the Whole Network or Just One Segment

This is the part people usually skip until someone in the house asks why *everything* got weird.

If you apply these blocks globally, every device using your pfSense resolver and traversing your firewall gets the same treatment. That might be exactly what you want. It might also be overkill.

If your network is already segmented, and it probably should be, this gets a lot cleaner. Apply stricter blocking to a kids VLAN, guest VLAN, or school-device segment first. Leave your admin or lab VLAN alone until you've confirmed the lists are not causing collateral damage. TikTok's CDN footprint can overlap with services you do not immediately associate with TikTok, especially once you start blocking aggressively at the IP and ASN layers.

The practical way to think about it:

- **DNSBL** usually makes sense network-wide.
- **IP and ASN blocking** are where you should be more deliberate if you run segmented networks.
- **DoH and DoT blocking** should be tested per segment before you call it done.

If you are running separate firewall rules per VLAN, make sure the deny logic actually applies to the interfaces you care about. A perfect block list attached to the wrong place is still a no-op.

---

## Part 4: Force Update + Verify

After saving everything:

```
Firewall → pfBlockerNG → Update → Run (Force) → All
```

Then from a client on your LAN:

```bash
nslookup tiktok.com
```

Check that the response matches your DNSBL mode: it may be a sinkhole/VIP address or a blocked response such as NXDOMAIN. An HTTPS client may show an error instead of a block page. Check both IPv4 and IPv6 if both are enabled, and correlate the result with the DNSBL or firewall logs.

### Quick verification checklist

If you want to be sure the block is actually doing what you think it is doing, this is the shortest useful test path:

1. Force update pfBlockerNG.
2. Clear active states for any device that already had TikTok open.
3. Confirm `nslookup tiktok.com` returns the block response expected for your DNSBL mode, not a routable service address.
4. Try opening `tiktok.com` in a browser on Wi-Fi.
5. Open the TikTok app on Wi-Fi and verify the feed does not load.
6. Check pfBlockerNG logs to confirm domains or IPs are actually being matched.

That last one matters. Do not stop at "the app looks broken." Make sure pfSense is the reason it is broken.

---

## Part 5: ASN Blocking

DNS blocking catches matching names. IP blocking catches matching addresses. ASN-based blocking covers prefixes associated with the selected networks when the list is refreshed. It's broader, not automatically better: traffic on other networks may still work, and an ASN can carry unrelated services.

The M4jx repo includes an ASN list alongside the domain and IP feeds. Before adding it, confirm your pfBlockerNG version can expand ASN identifiers to prefixes in that source field. If it expects addresses or CIDRs there, use its ASN lookup or an independently validated prefix feed instead. Don't assume a successful import means there are usable prefixes in the firewall table.

Navigate to `Firewall → pfBlockerNG → IP → IPv4 → + Add`

| Field | Value |
|---|---|
| Name | `TikTok_ASN` |
| Description | `TikTok and ByteDance ASN ranges` |
| State | `ON` |
| Source | `https://raw.githubusercontent.com/M4jx/TikTokBlockList/main/asns` |
| Header/Label | `TikTok_ASN` |
| Action | `Deny Both` |
| Update Frequency | `Once a day` |

Use this only if the narrower rules are insufficient. Check the actual prefixes and relevant interfaces after an update, and have a rollback if a shared service stops working.

---

## A note on Unbound

pfBlockerNG DNSBL only works if pfSense is using Unbound as its DNS resolver. This catches people who have the DNS Forwarder enabled instead. Go to Services, DNS Resolver, and confirm it is enabled and running. While you're there, check that pfBlockerNG is configured to hook into Unbound under the pfBlockerNG DNSBL settings. If DNSBL is enabled but Unbound is not the active resolver, domain blocking will silently do nothing and you'll wonder why TikTok still loads.

## Kill States After Updating

After you force-update pfBlockerNG rules, existing network connections that were established before the new blocks went into effect are not automatically terminated. A phone that was already talking to TikTok's servers will stay connected until the session drops on its own, which could be a while.

To close those connections immediately, go to Diagnostics, States, and clear or filter states for TikTok IP ranges. You can filter by destination IP to find active TikTok connections and reset them specifically rather than flushing everything. This is worth doing right after a force update if you want the blocking to take effect immediately rather than waiting for sessions to expire naturally.

If you are testing from one phone and want to keep it surgical, clear states just for that client IP. That is usually faster and a lot less annoying than punting every active state on the firewall because one app refuses to let go.

## If TikTok Still Works, Check These First

If the app is still loading normally after all of this, the failure is usually one of a handful of boring things:

- **The phone is on cellular, not Wi-Fi.**
- **Unbound is not the active resolver.**
- **The device is using a hardcoded external DNS server.**
- **DoH or DoT is still open.**
- **Existing states were never cleared.**
- **The pfBlockerNG feeds updated, but the matching rule did not land where you expected.**

The fastest troubleshooting flow is:

1. Confirm the client is actually on your Wi-Fi.
2. Run `nslookup tiktok.com` from that same network.
3. Check pfBlockerNG DNSBL reports for `tiktok.com`, `tiktokv.com`, or ByteDance-related hits.
4. Check firewall logs for blocked destination IPs from the client.
5. Temporarily disable cellular and any VPN client on the phone while testing.

If none of that shows hits, you are not blocking the traffic path the device is actually using.

## Honest Limitations Worth Knowing

A few things this setup does not cover that are worth being upfront about.

If a device is on cellular data rather than your Wi-Fi, none of this applies. The phone bypasses your network entirely and pfBlockerNG has no visibility into it. This matters a lot if the goal is parental control, because a phone that leaves the house or switches to mobile data is outside your reach.

A VPN app on the device routes around everything here. If someone installs a VPN client on their phone and connects to an external server, their TikTok traffic leaves your network encrypted and exits somewhere else entirely. pfBlockerNG can block known commercial VPN provider IP ranges if you want to address this, but it's an arms race and determined users will find workarounds. The honest answer is that network-level blocking works well for passive enforcement and convenience but is not a substitute for device-level controls when the goal is strict restriction.

These layers are useful for ordinary use on a network you manage, but I don't treat them as a guarantee. If the restriction must travel with the device, enforce it on the device as well.

---

## A note on domain list staleness

TikTok's infrastructure isn't static. I've seen subdomains change, and a static list drifts. Check the feed's commit history and pfBlockerNG's match reports from time to time. If the feed goes stale, use the reports to decide what to maintain instead of making the list broader and hoping for the best.

For reference on what TikTok's full network footprint looks like, [netify.ai's TikTok page](https://www.netify.ai/resources/applications/tiktok) has good detail on domains, IPs, and ASNs.

## Final Advice

If you only do one thing here, use the maintained M4jx feeds and let them update automatically. If you do two things, add IP blocking on top of DNSBL. If you do the whole job properly, include DoH, DoT, ASN blocking, and a state reset after rollout.

That is the difference between "TikTok seems flaky on my network" and "TikTok is actually blocked."

---

## Result

For example, this is what I look for in the DNSBL report (synthetic client address):

| Client | Query | Matched group | Result |
|---|---|---|---|
| `10.50.0.25` | `tiktok.com` | `Block_Tik_Tok` | Blocked |

[![DNSBL report with a fictional client and a blocked TikTok query]({{ '/assets/images/audit-pfblockerng-dnsbl-example.png' | relative_url }})]({{ '/assets/images/audit-pfblockerng-dnsbl-example.png' | relative_url }}){:target="_blank" rel="noopener" title="Open full-size image in a new tab"}

*Recreated example with a fictional client address.*

In my test, the app did not load its feed on the blocked segment. The DNSBL and firewall logs were the useful part: they showed which rules were responsible.
