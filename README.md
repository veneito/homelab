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
  subgraph RYZEN["Proxmox: Ryzen 5 5600G (main)"]
    S["CT services<br/>web apps, bots, dashboard"]
    J["CT jellyfin<br/>GPU transcoding"]
    G["VM games<br/>Pelican + Wings"]
    M["CT media<br/>Caddy, media apps"]
  end
  R230["Proxmox: Dell PowerEdge R230<br/>backup node, iDRAC"]
  NET --> CF & TS
  CF & TS --> GW
  GW --- PC
  GW --> SW
  SW --> RYZEN & R230
  RYZEN -. restic nightly .-> B2
  RYZEN -. restic nightly .-> R230
```

## Stack

| Area | What |
|---|---|
| Virtualization | Proxmox VE on a Ryzen 5 5600G (main) and a Dell PowerEdge R230 with iDRAC (backup node). Unprivileged Debian LXC containers and KVM VMs. GPU passthrough (VAAPI) for Jellyfin transcoding. |
| Network | AT&T BGW320 gateway with DHCP reservations and static server IPs. NETGEAR GS108PEv3 managed switch. Samba share mapped as a network drive on Windows. |
| Access & security | Tailscale with an ACL policy, tags, a subnet route and split DNS. Cloudflare Tunnel plus Cloudflare Access (one-time PIN) on admin pages. Caddy with Let's Encrypt certificates via DNS challenge. Services bound to localhost or the LAN unless they need to be public. Secrets kept in permission-restricted env files, never in git. |
| Backups & monitoring | restic to Backblaze B2 and the R230 on nightly systemd timers. Game saves are paused and flushed before each copy; restores are checksum-tested. Discord alerts for crashes and out-of-memory kills. |
| Services | Docker Compose stacks and systemd units: Jellyfin, Navidrome, Sonarr/Radarr/Prowlarr, Pelican game panel, my Discord bot and server dashboard. |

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

## Next up
- Windows Server Active Directory lab: AD DS, DNS, DHCP, OUs, Group Policy, and a PowerShell bulk user-onboarding script.
- GLPI ticketing system for Tier 1 practice: triage, priorities and SLAs, resolution notes.
