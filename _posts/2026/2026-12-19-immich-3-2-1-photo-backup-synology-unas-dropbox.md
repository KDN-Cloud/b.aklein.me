---
layout: post
toc: true
promote_deployonfriday: true
title: "How I Back Up Immich: Synology, UniFi UNAS, and Dropbox"
date: 2026-12-19
author: AK
description: "How I back up our Immich photo library from a Synology NAS to UniFi UNAS and Dropbox with restic, rclone, restore checks, and an 8 AM status email."
tags:
  - immich
  - immich-backup
  - photo-backup
  - photo-recovery
  - duplicate-photos
  - 3-2-1-backup
  - self-hosted-photos
  - family-photo-library
  - synology
  - synology-photos
  - unifi-unas
  - dropbox
  - offsite-backup
  - restic
  - postgresql
  - backup-verification
  - disaster-recovery
  - proxmox
  - docker-compose
  - nfs
  - rclone
  - synology-hybrid-raid
  - btrfs-snapshots
  - immich-external-libraries
  - systemd-timers
  - homelab
---

<div style="display:flex;align-items:center;gap:0.9rem;margin:0 0 1.7rem;padding:0.85rem 1rem;border:1px solid rgba(181,232,83,0.18);border-radius:14px;background:linear-gradient(110deg,rgba(66,80,175,0.24),rgba(8,12,8,0.46) 65%);">
  <img src="{{ '/assets/images/immich-logo.png' | relative_url }}" alt="" width="44" height="44" style="display:block;flex:none;box-sizing:content-box;padding:6px;border-radius:11px;background:#fff;" />
  <span><strong>Immich</strong><br /><small>Family photo library and backups</small></span>
</div>

It started in Dropbox. I was looking through the photo backups and kept finding the same photos in different folders. At the time I was using [Synology Cloud Sync](https://kb.synology.com/en-global/DSM/tutorial/How_to_back_up_the_data_on_your_Synology_NAS_with_public_cloud) in both directions between the NAS and Dropbox. It kept the paired folders in sync. It didn't care that two different paths held the same file, and it wasn't keeping a recovery point for Immich.

Seeing those duplicates sent me looking for copies on the NAS. I ran a command-line duplicate finder against my photo storage. I think it was [`jdupes`](https://man.archlinux.org/man/extra/jdupes/jdupes.1.en), but I don't have the original command to confirm it. Later I opened Immich and found blank squares where the photos should have been. I checked the browser, then the desktop app. Same squares. Running another thumbnail job seemed reasonable right up until I found out the thumbnail wasn't the part that was missing.

## The Duplicate Cleanup and the UNAS Restore

The mistake was treating the folders like a loose collection of photos. The problem wasn't asking a tool to find matches. It was letting a file-level cleanup decide what to remove without checking what Immich still referenced. To a file deduper, two byte-for-byte copies are interchangeable. To Immich, the path in the database still matters. Keeping a copy in another folder doesn't update the asset record. You can still see the photo's place in the timeline, but if the expected file is gone, the app has nothing to open. [Immich's integrity guide](https://docs.immich.app/administration/system-integrity/) distinguishes missing originals from missing previews, which is exactly the distinction I needed that night.

The copy that saved most of the library was an older backup on the UNAS, from before I built the workflow below. We checked which originals Immich expected, then looked for matching files in the backups. A filename was a clue, not proof we had the right photo. We put recovered originals back at the paths Immich already knew, then checked the previews and video playback. That let the existing records keep pointing at the right files instead of turning the recovery into a fresh upload of the whole lot.

The recovery log counted **802 missing originals restored**: **793 from UNAS** and **nine from Dropbox**. The follow-up check found no missing original paths among the active assets. That doesn't mean every file was healthy. A few malformed originals still couldn't generate previews, and the copies we checked didn't have healthy replacements. A backup can faithfully return the same broken file, which is a rather unhelpful kind of success.

The old UNAS backup got most of the photos back. It didn't make finding them easy. Once the recovery was done, I retired the photo-related Cloud Sync tasks and split the new setup into two jobs: a versioned archive that can restore Immich itself, and a browsable export for when I just need one photo. The exporter can store identical bytes once without removing any of the working paths Immich expects to find. I stopped treating the live library as the place to save space.

If I saw those blank squares again, I'd stop the cleanup, check the expected paths and mounts, and stage a few backup files before putting anything back. I'd verify the files open before running thumbnail or video jobs. Rebuilding previews is useful after the originals are back. Before that, it's just giving the server something else to do.

## Where the Photos Land

Immich runs in Docker Compose on an Ubuntu VM under Proxmox. PostgreSQL lives on the VM's local storage. The VM mounts a writable Synology share over NFS for Immich's managed media. The VM runs the app and the backup jobs; the Synology holds the working originals. Rebuilding the VM and replacing the NAS are different jobs.

We use Immich from phones and desktops, but automatic camera-roll uploads come from the [Immich mobile app](https://docs.immich.app/features/mobile-backup/). On each phone I sign in to the right account, select the albums to back up, let the first batch upload, and check a photo and a video in the desktop browser before I call it working. Background delivery can lag, so I check again after the phone has had time to reconnect. On a computer I use Immich to browse or upload files directly. I don't count a folder on a laptop as backed up just because that laptop can open the gallery.

I also mount existing Synology photo folders read-only as [Immich external libraries](https://docs.immich.app/features/libraries/). Immich indexes those files where they already sit. It doesn't turn them into managed uploads or make a second copy by scanning them. A few of our older devices still upload through Synology Photos, so I included their folders in the backup scope without making them all switch apps. I wanted to keep the photos, not hold a family meeting about changing apps.

Here's how the two storage paths fit into Compose. This is the relevant fragment from a typical Immich setup, with example paths, not a replacement for the upstream Compose file:

```yaml
services:
  immich-server:
    volumes:
      - ${UPLOAD_LOCATION}:/data
      - /mnt/example-nas/family-archive:/mnt/photos/family-archive:ro
```

I set `UPLOAD_LOCATION` in Immich's `.env` to the mounted working library on the VM, such as `/mnt/example-nas/immich-library`. For the external library's import folder, I use `/mnt/photos/family-archive` in Immich's admin UI because that's the path the container sees. I assign it to the intended account and scan it. The database volume stays on local VM storage. Before starting the stack I check the NAS mounts on the host, not just whether Docker sees the directories.

The Synology is the working copy. I use [Synology Hybrid RAID with one-drive fault tolerance (SHR-1)](https://kb.synology.com/en-us/DSM/tutorial/What_is_Synology_Hybrid_RAID_SHR). That's like RAID 5 in the sense that the pool can lose one drive, but SHR is Synology's own layout. It doesn't let me go back to yesterday if I delete a folder today.

## What the 3-2-1 Copies Actually Contain

The [3-2-1 rule](https://www.cisa.gov/sites/default/files/publications/data_backup_options.pdf) is three copies including the original, two types of storage, and one copy offsite. For our photos and videos, that means the Synology, a separate UniFi UNAS, and Dropbox. I count the two NASes as separate devices, not two media types just because they have different logos. The offsite copy is the one that doesn't share a house with the other two.

| Where | What I can get back |
| --- | --- |
| Synology | Working originals and an encrypted, versioned restic archive of the originals, database dump, and deployment configuration. |
| UniFi UNAS | A copy of the recovery archive, plus an ordinary export I can browse in UniFi Drive without opening restic. |
| Dropbox | Verified, downloadable originals and a limited recovery map. It doesn't have the full Immich database or private configuration. |

That last row matters. If I lose both NASes, I can get the covered photos and videos out of Dropbox. I can't use that copy alone to bring back everyone's albums, accounts, and sharing state. If I want the whole application recoverable offsite, I'd need to put an encrypted copy of the complete archive there too.

<figure class="immich-flow">
  <figcaption id="immich-flow-title">
    <span>IMMICH / BACKUP FLOW</span>
    <strong>Where a family photo goes</strong>
  </figcaption>
  <ol class="immich-flow-steps" aria-labelledby="immich-flow-title" role="list">
    <li>
      <span class="immich-flow-number" aria-hidden="true">01</span>
      <div>
        <strong>Family devices</strong>
        <p>Phones and tablets upload selected albums through the Immich app. Laptops and desktops can upload through the web interface.</p>
      </div>
    </li>
    <li>
      <span class="immich-flow-number" aria-hidden="true">02</span>
      <div>
        <strong>Synology NAS <span class="immich-flow-tag">SHR-1</span></strong>
        <p>Immich writes the working originals here. Existing Synology photo folders are indexed in place. The backup job also captures the originals, database dump, and configuration in an encrypted restic archive.</p>
      </div>
    </li>
    <li>
      <span class="immich-flow-number" aria-hidden="true">03</span>
      <div>
        <strong>UniFi UNAS <span class="immich-flow-tag">RAID 6</span></strong>
        <div class="immich-flow-copies">
          <p><b>Recovery archive</b> The restic replica and its protected checkpoints stay on the UNAS.</p>
          <p><b>Browsable export</b> A separate copy of the originals is what gets sent to Dropbox.</p>
        </div>
      </div>
    </li>
    <li>
      <span class="immich-flow-number" aria-hidden="true">04</span>
      <div>
        <strong>Dropbox <span class="immich-flow-tag">Offsite</span></strong>
        <p>rclone copies and verifies the export under <code>Immich-Media/Originals</code>. The full database and deployment configuration don't go to Dropbox.</p>
      </div>
    </li>
  </ol>
</figure>

## How the Nightly Backup Runs

An Immich database backup tells me what my library looked like. It doesn't contain the photos or videos themselves. If I take a database dump on Monday and grab a random copy of the library on Wednesday, I can end up with a database pointing at files that aren't there. [Immich's restore guide](https://docs.immich.app/administration/backup-and-restore/) is explicit about needing both parts.

1. **Check the mounts before doing anything.** The job verifies the actual NFS mount source, not just whether a path exists. An empty local directory can look remarkably convincing to a script running at night. If the expected share isn't there, I want a failure, not a tidy backup of nothing.
2. **Do the slow work while Immich is online.** Restic reads the same set of paths first and can reuse unchanged chunks. This preparation makes the final capture shorter. I don't treat a seed run as a recovery point.
3. **Take a fresh database dump and capture the matching files.** The job pauses the Immich server, not PostgreSQL. It takes the dump and captures the originals, deployment configuration, and version information into an encrypted restic snapshot. It also checks that active database originals are present before counting the capture as successful. This coordinates Immich's writes. It can't pause separate applications that write to their own NAS folders.
4. **Bring Immich back before copying the snapshot.** The job has a time limit for the paused restic step and a cleanup path to start the server again even if that step fails. A separate job copies committed snapshots to the UNAS and checks the replica. A timeout is a failed backup, even if everyone can still open the gallery the next morning.

I keep the private Compose settings and inventory inside the encrypted NAS archives. I don't need to archive every generated thumbnail and playback encode along with them. With healthy originals, Immich can regenerate those. The recovery still needs the expected directory structure and the files the database refers to.

## Why the UNAS Holds Two Copies in Different Forms

The **restic replica** is what I'd use to rebuild Immich. It has snapshot history with the database, configuration, and original paths together. The **ordinary export** is what I'd use if someone just wants a particular photo or video. I can open it in UniFi Drive without restoring a repository first. I don't point Immich at either backup as an external library. I already know what the photos look like; I don't need a second gallery made out of the backup.

The UNAS also takes read-only Btrfs checkpoints after it has a new verified archive generation. Those checkpoints live outside the backup share the VM can write to. They give me a way back if something damages that share, but they're still on the same UNAS disks. They don't buy me another offsite copy, and the UNAS doesn't take over automatically when the Synology goes offline.

For the restic archives, I keep 30 daily, 12 weekly, 12 monthly, and seven yearly generations, plus snapshots tagged to preserve. Retention waits for replication to succeed. The ordinary media exports have a different purpose and currently have no automatic deletion expiry. Deleting a photo from Immich and deliberately erasing it from retained copies are two different things.

## What Actually Goes to Dropbox

The VM uses rclone to copy the ordinary UNAS export to Dropbox in one direction. Dropbox isn't a working folder anymore. Changes there don't sync back into the NAS or Immich, and a deletion at the source doesn't get mirrored to Dropbox by this job. I can open the files in Dropbox without taking the NAS online or finding a repository password. They're not client-side encrypted, so that's a tradeoff to consider before putting a family library in a cloud account.

The exporter compares file content. If the exact same photo exists under three paths, I only need to publish its bytes once. The archive and the recovery map still retain where the files came from. Two exports of the same picture with different bytes count separately. Looking identical on a screen doesn't make them the same file.

The cloud job checks the file size and compares the [Dropbox content hash](https://docs.dropboxapi.com/dropbox-api/docs/technical-reference/content-hash) with the expected value. An upload that merely appears in the folder isn't necessarily verified. When I moved off Cloud Sync, I kept the old Dropbox folders around until I'd saved the originals that existed only there and verified their replacements. Cleaning up the old copies was a separate job, not part of the hourly upload.

The recovery map is private and helps me put a downloaded original back in the right place. The full database dump and deployment secrets stay in the encrypted NAS archives, not in Dropbox.

## When Everything Runs

The jobs run on the VM and UNAS. They aren't tied to whether my laptop is awake. Here's the schedule. The named times are Pacific:

| Job | When it runs |
| --- | --- |
| Consistent backup on the Synology | Daily around 1:30 AM Pacific |
| Replicate the archive to UNAS | Hourly |
| Publish new ordinary originals on UNAS | Midnight, 6 AM, noon, and 6 PM Pacific |
| Copy and verify ordinary originals in Dropbox | Hourly |
| Check backup health and send alerts when needed | Every 15 minutes |
| Read a rotating portion of each restic repository | Weekly |
| Send the summary | Daily at 8 AM Pacific |

Most of the backup timers add a small delay. The jobs also check mounts, workspace availability, or whether another job is already using the same resources. The timer is when a job can try, not when I promise every copy will be current. For instance, a photo that arrives after the final capture can appear in Immich and reach Dropbox later without yet belonging to a complete database snapshot. I look at the last successful run on each destination rather than assuming they all have the same cutoff.

## The 8 AM Email

A systemd timer on the VM sends me an email at 8:00 AM Pacific. I wanted to see whether yesterday's uploads actually made it beyond the working NAS without opening three dashboards before coffee.

I check the upload totals first, then the NAS archives, then how many originals Dropbox has verified against the published export. Newly indexed external library photos have their own count. The upload total will also pick up older photos that a phone only got around to uploading yesterday. The report can show which clients are signed in under an account, but it can't reliably tell me which particular phone uploaded each photo.

The numbers don't have to match from left to right. The Synology count is newly observed file paths, while the UNAS export and Dropbox count unique content. If a check fails, it says unavailable rather than zero. If Dropbox is still catching up, it tells me what's pending. Silence and good news are different things, which is also why a missing email is worth looking into.

Here's how I read a few combinations in practice:

| What I see | What I check next |
| --- | --- |
| Immich received new uploads, but Dropbox added fewer files | The export may not have run yet, or several files may match content already backed up. I check the export and pending coverage before chasing the difference. |
| Dropbox verified everything published, but the ordinary export is incomplete | Dropbox has caught up with the current export. It says nothing about files the export hasn't published yet. |
| The Synology archive has a newer success time than the UNAS replica | I check the replica job and its mount. The working gallery can look fine while the second recovery copy is stale. |
| The email didn't arrive | I check that the VM and timer are up, then look at the report service's delivery log. I don't use last morning's green badges as evidence about this morning. |

{% assign report_example = '/assets/images/immich-daily-backup-report-example.png' | relative_url %}
[![Example Immich daily backup email showing uploads, NAS archive status, and Dropbox verification, with fictional account names and counts.]({{ report_example }})]({{ report_example }}){:target="_blank" rel="noopener" title="Open full-size image in a new tab"}

*Example generated from the actual report template with fictional accounts and counts. The full-size report opens in a new tab.*

On my VM, these commands are usually enough to tell whether I need to look at the original capture, the cloud copy, or email delivery. These unit names belong to my setup, not to Immich's default Compose stack. I keep the raw logs private because they can include filenames and account information.

```bash
systemctl list-timers --all 'immich-*'
systemctl --failed --no-pager
journalctl -u immich-protected-backup.service -n 40 --no-pager
journalctl -u immich-backup-unas.service -n 40 --no-pager
journalctl -u immich-plain-dropbox.service -n 40 --no-pager
journalctl -u immich-daily-report.service -n 40 --no-pager
```

## How I'd Restore It

**If it's one missing photo:** I find an original in the UNAS export or Dropbox and open it. If it's a video, I play it. If I need to put it back into the existing library rather than simply send someone a copy, I use the recovery map to find the original path and verify the file before replacing anything. A thumbnail isn't a substitute for the original.

**If the VM is gone but the NASes are fine:** I pick a consistent archive on either NAS, check the recorded Immich image and PostgreSQL version, and stage the restore away from the working library. I keep the Immich server stopped during the database replacement and final placement of the media, following the [restore procedure for the installed Immich version](https://docs.immich.app/administration/backup-and-restore/). I don't point a fresh install at an old database and hope it figures out the rest.

**If the Synology is gone:** I restore from the UNAS archive to a staging location with enough space and recreate the working mount layout. Once the app starts, I verify a few accounts, albums, photos and videos before turning the backup jobs back on. The UNAS replica protects the data; it doesn't automatically change Immich's paths or start a replacement service.

**If both NASes are gone:** Dropbox is my way back to the covered originals. I can build a new library from them. I would have to reconstruct what the old database knew, including album membership and shares, unless I had a full encrypted archive somewhere else.

When I'm checking an archive, I use [restic's staging restore](https://restic.readthedocs.io/en/stable/050_restore.html) before I go near the live paths. With the recovery password available and the archive mounted, I list the consistent snapshots, then pick an explicit ID:

```bash
repo=/mnt/example-unas/backup/restic
restic -r "$repo" snapshots --tag consistent
restic -r "$repo" restore SNAPSHOT_ID --target /srv/immich-restore-test
```

I replace `SNAPSHOT_ID` with the ID I checked and use a new staging directory with enough room. This gets the archived files onto disk. It doesn't import PostgreSQL or reconnect anybody's Immich app. I check the restored paths and files first, then work through the application restore.

### What I've Tested

I've restored sample originals from the archives, restored a PostgreSQL dump in isolation, downloaded regular files back from Dropbox, and checked a read-only UNAS checkpoint. Both NAS repositories also passed a full data read during rollout. I haven't rehearsed a full production rebuild onto the UNAS. That's still on the list. Testing one download is useful. It doesn't tell me how long the whole thing takes when the family wants their photos back.

## Where I'd Start With One NAS

You don't need the exact two NASes I have. Start by making a list of the folders you're actually protecting, including any external libraries. Write down the path Immich sees in the container and the disk that path comes from. Then capture the originals and database together and restore them somewhere separate. Use different storage for the recovery copy and put at least one copy offsite. Keep the recovery password somewhere you can reach without your server.

If rebuilding the whole application after a site loss matters, put a complete encrypted recovery copy offsite instead of stopping at a browsable folder of originals. Once the first restore works, add the schedule and the checks. I'd take one tested restore over a pile of unchecked destination folders.

The result I wanted was pretty mundane. If someone asks me for a photo, I want to send it to them. I'd rather not ask them to give me a few hours while I determine which NAS I was feeling optimistic about last October.

<small>Immich logo via <a href="https://dashboardicons.com/icons/immich">Dashboard Icons</a>. <a href="{{ '/assets/images/immich-logo.LICENSE.txt' | relative_url }}">Asset license</a>.</small>
