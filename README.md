# Homelab & IT Infrastructure

Two Proxmox nodes on a managed switch running everything I host: web apps, bots, media, game servers and backups. Remote admin goes over Tailscale, public sites go out through a Cloudflare Tunnel, and no ports are forwarded on my router.

Portfolio: https://veneito.dev/#homelab

## Topology

![Homelab network diagram](diagram.png)

Same layout as a Mermaid chart:

```mermaid
flowchart TB
  NET[Internet]
  CF["Cloudflare<br/>Tunnel + Access (public sites)"]
  TS["Tailscale<br/>ACLs, split DNS (remote admin)"]
  GW["AT&T BGW320 gateway<br/>DHCP reservations"]
  PC["Windows PC<br/>Samba share as a drive"]
  SW["NETGEAR GS108PEv3<br/>managed switch"]
  B2[("Backblaze B2<br/>offsite backups")]
  SONO["Sonosphere<br/>scrobble mirror"]
  subgraph RYZEN["Proxmox: Ryzen 5 5600G (main)"]
    S["CT services<br/>web apps, bots, dashboard,<br/>Maloja + multi-scrobbler"]
    J["CT jellyfin<br/>GPU transcoding"]
    G["VM games<br/>Pelican + Wings"]
    M["CT media<br/>Caddy, Pocket ID, media apps"]
    R["CT romm<br/>retro game library"]
    CI["CT CI controller +<br/>on-demand KVM build runner"]
    subgraph LAB["Isolated lab bridge (no LAN access)"]
      DC["VM Windows Server 2022<br/>AD DS, DNS, DHCP"]
      WC["VM Windows 11 client<br/>domain-joined"]
    end
  end
  R230["Proxmox: Dell PowerEdge R230<br/>backup node, iDRAC"]
  NET --> CF & TS
  CF & TS --> GW
  GW --- PC
  GW --> SW
  SW --> RYZEN & R230
  DC --- WC
  RYZEN -. restic nightly .-> B2
  RYZEN -. restic nightly .-> R230
  S -. scrobbles .-> SONO
```

## Stack

| Area | What |
|---|---|
| Virtualization | Proxmox VE on a Ryzen 5 5600G (main) and a Dell PowerEdge R230 with iDRAC (backup node). Unprivileged Debian LXC containers and KVM VMs. GPU passthrough (VAAPI) for Jellyfin transcoding. |
| Network | AT&T BGW320 gateway with DHCP reservations and static server IPs. NETGEAR GS108PEv3 managed switch. Samba share mapped as a network drive on Windows. |
| Access & security | Tailscale with an ACL policy, tags, a subnet route and split DNS. Pocket ID for passkey-only OIDC single sign-on across Proxmox, Jellyfin and the game panel. Cloudflare Tunnel plus Cloudflare Access (one-time PIN) on public admin pages. Caddy with Let's Encrypt certificates via DNS challenge. Services bound to localhost or the LAN unless they need to be public. Secrets kept in permission-restricted env files, never in git. |
| Backups & monitoring | restic to Backblaze B2 (per-host keys without delete permissions) and an append-only REST server on the R230 on nightly systemd timers, pruned weekly from the backup node. Game saves are paused and flushed before each copy; restores are checksum-tested. Discord alerts for SMART disk warnings, game crashes, out-of-memory kills, finished CI builds, and when YouTube Music scrobbling goes quiet for 3 days (its login cookie expires silently). |
| Windows / Active Directory | Windows Server 2022 domain controller (AD DS, DNS, DHCP) and a domain-joined Windows 11 client on an isolated Proxmox bridge with no physical port, so lab DHCP can never reach the home LAN. OUs, security groups and GPOs (password and lockout policy, a drive mapped by group, a locked-down student desktop), plus a PowerShell script that bulk-creates users from a CSV. Both VMs are started only when needed. |
| CI & build runners | Lightweight controller container polling the GitLab API to wake an isolated, on-demand KVM Docker build VM via a least-privilege Proxmox API token (scoped strictly to the build pool's power management), power it back off after 15 idle minutes, and post finished job results to Discord. |
| Services | Docker Compose stacks and systemd units: Pocket ID, Jellyfin, Navidrome, Sonarr/Radarr/Prowlarr/Seerr, RomM retro game library, Pelican game panel, my Discord bot and server dashboard, and a self-hosted Discord presence card for my GitHub profile (public, locked to my own account), and a hub with static project sites for my Engage and Nintendogs + Cats recomps (one Caddy container, shared themeable stylesheet, releases and docs pulled live from the GitLab API in the browser). Maloja for self-hosted scrobbling, mirrored to Sonosphere: multi-scrobbler handles YouTube Music, and a 5-minute forwarder sends everything else from Maloja (full history moved over by a one-off import), and a portable music player running my fork of its open-source launcher: hands-free Wi-Fi sync from the server (a 15-minute timer finds the player on the LAN), scrobbles with album info straight to Maloja, offline plays queued until Wi-Fi returns. |

## Troubleshooting log

### 1. Minecraft server killed for running out of memory
- **Symptom:** the server died mid-session with no error in its own log.
- **Cause:** the Java heap limit (`-Xmx`) was set to the container's full memory limit, so Java's off-heap memory pushed the container over and it was killed for running out of memory.
- **Fix:** set the heap about 15% under the limit (8.5 GB in a 10 GB container). Added a watcher on `docker events` that posts out-of-memory kills and crashes to Discord.

### 2. Game panel lost its node after a reboot
- **Symptom:** the node hung at "fetching list of servers" and the panel returned a 500 on start/stop.
- **Cause:** cloud-init regenerated `/etc/hosts` at boot and dropped the entries the node used to reach the panel.
- **Fix:** added the entries to cloud-init's hosts template (`/etc/cloud/templates/hosts.debian.tmpl`) so they survive every reboot.

### 3. DNS broke after moving a container to a static IP
- **Symptom:** every name lookup in the container failed and a service went down.
- **Cause:** without DHCP, the container inherited the Proxmox host's Tailscale resolver (100.100.100.100), which the container couldn't reach.
- **Fix:** set an explicit nameserver (the gateway) in the container config.

### 4. A local domain name wouldn't resolve at home
- **Symptom:** a subdomain pointing at a LAN IP resolved everywhere except on the home network.
- **Cause:** the ISP gateway drops DNS answers that point to private IPs (DNS rebind protection) and has no setting to turn it off.
- **Fix:** Tailscale split DNS sends that domain to 1.1.1.1, so it resolves on every device on the tailnet.

### 5. Nightly backup silently skipped a VM
- **Symptom:** the backup log said the VM was off when it was running.
- **Cause:** the host had a stale SSH host key for the VM, so the job couldn't connect.
- **Fix:** checked the VM's real key through the Proxmox guest agent before trusting it, replaced the stale entry, and confirmed the next run.

### 6. Domain join failed even though DNS resolved the domain
- **Symptom:** the Windows 11 client got a DHCP lease, resolved the domain name, and could reach the domain controller's ports, but joining failed with "the specified domain either does not exist or could not be contacted".
- **Cause:** the domain controller never registered its own host (A) record. The SRV records the client uses to locate a DC pointed at a name that didn't resolve.
- **Fix:** added the A record and re-registered DNS (`ipconfig /registerdns`); the setup script now checks for it.

### 7. Drive-map GPO applied but the drive never appeared
- **Symptom:** `gpresult` listed the policy as applied, yet no drive showed up. The Application log had Group Policy error 8194, "the system cannot find the path specified".
- **Cause:** I pushed the script through the hypervisor's guest-agent API, which collapsed every doubled backslash (the UNC prefix) into a single one, so the preference file was written to a stray local folder instead of SYSVOL and the share path inside it was wrong.
- **Fix:** write to the local SYSVOL path, build the UNC path from character codes, and copy scripts base64-encoded. After a fresh logon the drive appeared.

### 8. New OU rejected: "name already in use"
- **Symptom:** creating an OU called Computers failed.
- **Cause:** it collides with the built-in Computers container.
- **Fix:** named it Workstations and redirected new computer accounts there with `redircmp`.

### 9. Unattended Windows install rejected its answer file
- **Symptom:** setup stopped with "a component or setting specified in the answer file does not exist", after an earlier "cannot find the license terms" error.
- **Cause:** an empty product-key element, then OOBE settings that Windows Server doesn't accept.
- **Fix:** removed the product key and trimmed the OOBE block to settings the schema accepts; the Windows 11 client's first-run screens are skipped with a registry flag.

### 10. Music player's storage kept corrupting, then went read-only
- **Symptom:** an Android-based music player lost files and long file names after reboots (short names like `SARAUN~4.OGG`, cross-linked clusters), folders started aliasing each other, and finally every upload to it failed.
- **Cause:** the player's custom launcher has a storage "self-healing" watchdog. It checked the SD slot for a FUSE service that this Android 4.2 build doesn't have, so it never saw the slot as ready and, every 30 seconds, ran `fsck -y` on the block device it assumed was the SD card. On this hardware that device is the internal music storage, so it was repairing a mounted, in-use FAT filesystem until the kernel remounted it read-only.
- **Fix:** found it from the launcher's own log line, then read the watchdog code in my fork. Without the FUSE service a normal mount now counts as ready, and the repair only runs on a device that isn't in `/proc/mounts` (checked by both device path and major:minor). Repaired the disk offline with `chkdsk /f` and re-synced the music. No repair attempts since, where there used to be one every 30 seconds.

### 11. New plays from the music player never reached Sonosphere
- **Symptom:** after adding Sonosphere as a second target in multi-scrobbler and importing the full history, YouTube Music plays showed up there but plays from the portable player and the phone's music app didn't.
- **Cause:** those players scrobble straight to Maloja. Multi-scrobbler only watches YouTube Music, so it never sees them and has nothing to relay.
- **Fix:** turned the import script into a forwarder on a 5-minute cron. It sends Maloja plays to Sonosphere's ListenBrainz-compatible API, skips the ones multi-scrobbler already sent (to avoid doubles), and remembers a week of sent plays so offline-queued plays that sync late still go through. Checked one play from each source on both services.

### 12. Scrobble server silently swelled to 4.2 GB of RAM
- **Symptom:** host memory climbed to 42%, and a process check showed the self-hosted scrobble container alone holding 4.2 GB of RAM even though its entire database and artwork folder on disk was 100 MB.
- **Cause:** my dashboard's 10-second health check (plus a 1-minute alert script) probed `/`, which renders the full Jinja stats homepage. Every incoming scrobble invalidated 360+ database cache entries, so the very next health probe forced a 1.5-second full homepage rebuild; over a month (~250,000 renders on Alpine Linux `musl` Python with no container memory cap), heap fragmentation and in-memory caches ballooned without returning pages to the kernel.
- **Fix:** switched the health probe to the lightweight `/apis/mlj_1/test` JSON endpoint (`<1 ms`, no template or cache work) and added a `512m` container memory limit. The container settled at ~105 MB and host RAM dropped immediately from 42% to 29%.

## Next up
- GLPI ticketing system for Tier 1 practice: triage, priorities and SLAs, resolution notes.
