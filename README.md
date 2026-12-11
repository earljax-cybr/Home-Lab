# Personal Homelab

A self-hosted lab for hands-on practice in **security operations, Linux administration and networking**. Every component is built, configured and troubleshot from the command line, and documented here so that anyone can replicate it.

> **Current state:** Proxmox hypervisor → OPNsense firewall routing four isolated networks (802.1Q VLANs) → Wazuh SIEM monitoring a lab endpoint, with a verified, MITRE ATT&CK-mapped detection.

## Contents
- [Goals](#goals)
- [Hardware](#hardware)
- [Architecture at a glance](#architecture-at-a-glance)
- [Phase 1: Hypervisor](#phase-1-hypervisor-complete)
- [Phase 2: Isolated lab network](#phase-2-isolated-lab-network-firewall-dhcp-dns-first-client-complete)
- [Phase 2b: VLAN segmentation and firewall policy](#phase-2b-vlan-segmentation-and-firewall-policy-complete)
- [Phase 3: Wazuh SIEM and first detection](#phase-3-wazuh-siem-and-first-detection-in-progress)
- [Troubleshooting log](#troubleshooting-log)
- [Where the logs live](#where-the-logs-live)
- [Replicate this lab](#replicate-this-lab)
- [Roadmap](#roadmap)

## Goals
- Build a segmented lab network with a virtual firewall
- Deploy a SIEM and practice detecting simulated attacks
- Automate builds with infrastructure-as-code (Ansible / Terraform)
- Document each service: purpose, key commands, log locations, lessons learned

## Hardware
| Component | Spec |
|---|---|
| CPU | Intel Core i7-8700K (6 cores / 12 threads) |
| RAM | 64 GB |
| Storage | ~1 TB across multiple drives (SSD for VM storage; LVM-thin pool ~349 GiB) |
| GPU | NVIDIA RTX 2060 6 GB, Intel UHD 630 |

## Architecture at a glance

```
Internet
   │
Upstream network (managed, DHCP)
   │
[vmbr0] ── Proxmox VE host (management)
   │
OPNsense 26.7 firewall (VM 100)
   WAN: vtnet0 on vmbr0 (DHCP from upstream)
   LAN trunk: vtnet1 on vmbr1  ── "router on a stick"
   │
[vmbr1] ── VLAN-aware internal bridge (no physical ports)
   │
   ├── untagged  LAN/MGMT  10.10.10.0/24  gw 10.10.10.1  ── lab-ws (VM 110), 10.10.10.114
   ├── VLAN 20   SERVERS   10.10.20.0/24  gw 10.10.20.1  ── wazuh (VM 120), 10.10.20.10 (static)
   ├── VLAN 30   CLIENTS   10.10.30.0/24  gw 10.10.30.1  ── (planned: Windows workstations)
   └── VLAN 66   ATTACK    10.10.66.0/24  gw 10.10.66.1  ── (planned: Kali), internet-only
```

| VM ID | Name | OS | vCPU / RAM / Disk | Network |
|---|---|---|---|---|
| 100 | opnsense | OPNsense 26.7 (FreeBSD) | 2 / 4 GB / 32 GB | WAN vmbr0, LAN trunk vmbr1 |
| 110 | lab-ws | Ubuntu 26.04.1 Desktop | 2 / 6 GB / 32 GB | vmbr1 untagged (MGMT) |
| 120 | wazuh | Ubuntu Server 24.04.5 LTS | 4 / 8 GB / 60 GB | vmbr1 tag 20 (SERVERS) |

<!-- Screenshot: docs/images/proxmox-summary.png - Proxmox node Summary (CPU/RAM/storage headroom) -->

---

## Phase 1: Hypervisor (Complete)
**Platform:** Proxmox VE 9 (Debian 13 "trixie"), installed bare metal on a repurposed workstation, replacing Windows 11.

**What I did**
- Enabled Intel VT-x and VT-d in UEFI firmware and troubleshot USB boot detection (UEFI boot override)
- Installed Proxmox VE on ext4 with LVM-thin for VM storage
- Configured static management networking and verified the subnet (/12) so the host, gateway and DNS share one network
- Reconfigured APT to the free `pve-no-subscription` repository using the deb822 `.sources` format, and disabled the enterprise PVE and Ceph repos
- Diagnosed an HTTP 401 Unauthorized error during `apt update` and traced it to a remaining enterprise repo
- Patched the host with `apt full-upgrade`, reviewed `/var/log/apt/history.log`, and rebooted into the new kernel (verified with `uname -r`)

**Skills shown:** Linux CLI, APT package management, log review with grep/tail, CIDR subnetting, UEFI/firmware configuration, HTTP status codes

---

## Phase 2: Isolated Lab Network (Firewall, DHCP, DNS, First Client) (Complete)
**Goal:** Build an internal lab network that is fully separated from my home network, with all traffic routed and filtered through a virtual firewall.

### What I built
| Component | Details |
|---|---|
| Internal bridge | `vmbr1` with no physical uplink, so lab traffic can only leave through the firewall |
| Firewall / router | OPNsense 26.7 (VM 100). NAT from LAN to WAN, DHCP for 10.10.10.100–200 |
| DNS | Unbound on OPNsense, set to forward to the upstream resolver |
| Workstation | Ubuntu 26.04.1 Desktop (VM 110 `lab-ws`), 2 vCPU, 6 GB RAM, 32 GB disk on LVM-thin, VirtIO NIC on vmbr1 |
| Guest integration | `qemu-guest-agent` for clean shutdowns, IP reporting, and filesystem freeze during snapshots |
| Recovery point | `clean-install` snapshot of VM 110 |

### How I built it (CLI-first)
1. Downloaded the Ubuntu ISO directly to Proxmox storage with `wget`, then verified it with `sha256sum -c` against Ubuntu's published `SHA256SUMS`.
2. Created the VM from the Proxmox shell instead of the GUI:
   ```bash
   qm create 110 --name lab-ws --ostype l26 \
     --memory 6144 --cores 2 --cpu host \
     --scsihw virtio-scsi-single --scsi0 local-lvm:32 \
     --net0 virtio,bridge=vmbr1 \
     --ide2 local:iso/ubuntu-26.04.1-desktop-amd64.iso,media=cdrom \
     --boot order='ide2;scsi0' --agent enabled=1
   ```
3. Verified networking from the client with `ip a`, `ip route`, `ping`, `resolvectl`, and `nslookup`.
4. Installed and verified the guest agent (`systemctl status`, `qm agent 110 ping`), then took a consistent snapshot with `qm snapshot 110 clean-install`.

**Skills shown:** Proxmox CLI (`qm`), Linux networking and DNS troubleshooting, file integrity verification, firewall/NAT/DHCP configuration, systemd and journald, reading boot and kernel logs, snapshot vs. backup strategy.

---

## Phase 2b: VLAN Segmentation and Firewall Policy (Complete)
**Goal:** Split the flat lab network into role-based segments so that a compromised or hostile machine (e.g. an attack box) cannot reach anything else, and every cross-segment connection passes through, and is logged by, the firewall.

### Design
| VLAN | Name | Subnet | Gateway | DHCP pool | Purpose |
|---|---|---|---|---|---|
| untagged | LAN/MGMT | 10.10.10.0/24 | 10.10.10.1 | .100–.200 | Admin workstation, firewall management |
| 20 | SERVERS | 10.10.20.0/24 | 10.10.20.1 | .100–.200 | SIEM, future domain controller (static IPs in .2–.99) |
| 30 | CLIENTS | 10.10.30.0/24 | 10.10.30.1 | .100–.200 | Future Windows endpoints |
| 66 | ATTACK | 10.10.66.0/24 | 10.10.66.1 | .100–.200 | Kali / attack simulation, internet-only |

Design choices:
- **Third octet = VLAN ID** (10.10.**20**.x is VLAN **20**), so any IP in a log immediately tells you its segment.
- **Router on a stick:** one OPNsense NIC (`vtnet1`) is a trunk carrying all VLANs; each VLAN is a sub-interface that acts as that subnet's gateway.
- **Static IPs outside the DHCP pool** for servers, to prevent address conflicts.

### Step 1: Make the Proxmox bridge VLAN-aware
Added two lines to the `vmbr1` stanza in `/etc/network/interfaces` (after backing up the file), leaving `vmbr0`, the management path, untouched:
```
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 2-4094
```
Applied live with `ifreload -a` (ifupdown2), then verified with `bridge -c vlan show`.

> **Gotcha:** a running VM's tap port (`tap100i1`) only receives the new VLAN list when the VM starts. A reboot *inside* the guest is not enough, because the QEMU process and tap device survive it. I ran `qm shutdown 100 && qm start 100`, after which `tap100i1` showed `2-4094`.

### Step 2: VLAN interfaces on OPNsense
- **Interfaces → Devices → VLAN:** parent `vtnet1`, tags 20, 30, 66 (auto-named `vlan01`–`vlan03`)
- **Interfaces → Assignments:** assigned as SERVERS (`opt1`), CLIENTS (`opt2`), ATTACK (`opt3`), each with a static `.1/24` address and no upstream gateway
- Verified from the OPNsense shell:
  ```
  ifconfig -g vlan          # lists vlan01 vlan02 vlan03
  ifconfig vlan01           # inet 10.10.20.1 netmask 0xffffff00 / vlan: 20 ... parent interface: vtnet1
  ```

<!-- Screenshot: docs/images/opnsense-assignments.png - all five interfaces assigned -->
<!-- Screenshot: docs/images/ifconfig-vlan.png - ifconfig vlan01/02/03 output -->

### Step 3: DHCP per VLAN (Dnsmasq)
OPNsense 26.7 uses **Dnsmasq** for DHCP. I added SERVERS, CLIENTS and ATTACK to its listening interfaces (only where needed, not WAN) and created a `.100–.200` range for each. Verified:
```
sockstat -4l | grep dnsmasq
# nobody dnsmasq ... udp4 *:67     <- DHCP server
# nobody dnsmasq ... udp4 *:53053  <- dnsmasq DNS, on a non-standard port so Unbound keeps 53
```
Dnsmasq runs as `nobody` after binding its privileged port (privilege dropping).

### Step 4: Firewall policy
An alias **`PRIVATE_NETS`** holds the three RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), which also covers the upstream home network.

**ATTACK (VLAN 66):** internet only. Rules are evaluated top-down, first match wins:
| # | Action | Source | Destination | Port | Why |
|---|---|---|---|---|---|
| 1 | Pass | ATTACK net | ATTACK address | 53 TCP/UDP | DNS from the firewall |
| 2 | Block (logged) | ATTACK net | PRIVATE_NETS | any | No access to other VLANs, the firewall GUI, or the home network |
| 3 | Pass | ATTACK net | any | any | Internet |

**SERVERS / CLIENTS:** allow-all for now, to be tightened to least-privilege once Active Directory and Wazuh traffic flows are mapped.

<!-- Screenshot: docs/images/attack-rules.png - Firewall > Rules > ATTACK -->

### Step 5: Prove it works
I temporarily moved `lab-ws` onto the ATTACK VLAN by retagging its NIC, keeping the same MAC:
```bash
qm set 110 --net0 virtio=BC:24:11:7D:36:BC,bridge=vmbr1,tag=66
bridge vlan show dev tap110i0     # 66 PVID Egress Untagged = access port in VLAN 66
```
On lab-ws, after renewing DHCP:
| Test | Expected | Result |
|---|---|---|
| `ip a` / `ip route` | 10.10.66.x, default via 10.10.66.1 | ✅ 10.10.66.114, via 10.10.66.1 (same MAC, new IP) |
| `ping 1.1.1.1` | pass | ✅ |
| `resolvectl query google.com` | pass | ✅ |
| `ping 10.10.10.1` (firewall / MGMT) | blocked | ✅ 100% loss |
| `ping 10.10.20.1` (SERVERS) | blocked | ✅ 100% loss |

Blocks were visible live on the firewall with `tcpdump -n -e -ttt -i pflog0`. Then I moved lab-ws back to the untagged MGMT network.

<!-- Screenshot: docs/images/segmentation-test.png - successful internet ping next to blocked internal pings -->

**Skills shown:** 802.1Q VLANs, trunk vs. access ports, Linux bridge VLAN filtering, inter-VLAN routing, stateful firewall rule design, RFC 1918, DHCP (DORA), `pfctl`/`tcpdump`, test-driven verification.

---

## Phase 3: Wazuh SIEM and First Detection (In progress)
**Goal:** Centralize endpoint logs, detect suspicious activity, and map detections to MITRE ATT&CK.

### Build
| Item | Value |
|---|---|
| Wazuh version | 4.14, all-in-one (indexer + server/manager + dashboard) |
| VM | 120 `wazuh`, Ubuntu Server 24.04.5 LTS (a Wazuh-supported OS) |
| Sizing | 4 vCPU, 8 GB RAM, 60 GB disk (Wazuh's minimum for up to 25 agents) |
| Network | VLAN 20 (SERVERS), static `10.10.20.10/24`, gateway and DNS `10.10.20.1` |

1. **Verified the ISO** before use: `sha256sum` output matched Ubuntu's published `SHA256SUMS`.
2. **Created the VM from the CLI:**
   ```bash
   qm create 120 --name wazuh --ostype l26 --cpu host --cores 4 --memory 8192 \
     --scsihw virtio-scsi-single --scsi0 local-lvm:60,discard=on,iothread=1 \
     --ide2 local:iso/ubuntu-24.04.5-live-server-amd64.iso,media=cdrom \
     --net0 virtio,bridge=vmbr1,tag=20 \
     --boot 'order=scsi0;ide2' --agent enabled=1 --onboot 1
   ```
   - `tag=20` places the VM on an access port in the SERVERS VLAN.
   - `discard=on` returns freed blocks to the thin pool.
   - Boot order `scsi0;ide2` falls through to the ISO while the disk is empty, so no ejecting is needed after install.
3. **Installed Ubuntu Server:** the installer first received **10.10.20.192 via DHCP**, a free end-to-end test of VLAN 20, and was then switched to static `10.10.20.10`. Guided LVM was disabled, because by default it only allocates about half the disk to `/`. OpenSSH server was enabled.
4. **Pre-flight checks:** `ip route`, `ping 1.1.1.1`, `resolvectl query packages.wazuh.com`, `apt full-upgrade`, `qemu-guest-agent`.
5. **Installed Wazuh:**
   ```bash
   curl -fsO https://packages.wazuh.com/4.14/wazuh-install.sh
   sudo bash ./wazuh-install.sh -a
   ```
6. **Rotated the generated admin password** with the bundled tool, then restarted dependent services:
   ```bash
   sudo bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p '<new password>'
   sudo systemctl restart wazuh-dashboard filebeat
   ```
7. **Verified services:** `systemctl status wazuh-indexer wazuh-manager wazuh-dashboard filebeat`, all `active (running)`. Dashboard at `https://10.10.20.10`.

<!-- Screenshot: docs/images/wazuh-dashboard.png - dashboard home -->

### First agent
Enrolled `lab-ws` (MGMT network) using the dashboard's **Deploy new agent** wizard (DEB amd64, manager `10.10.20.10`). The agent reaches the manager across VLANs on TCP **1514** (events) and **1515** (enrollment).
```bash
sudo /var/ossec/bin/agent_control -l
#   ID: 000, Name: wazuh (server), IP: 127.0.0.1, Active/Local
#   ID: 001, Name: lab-ws, IP: any, Active
```
The agent log (`/var/ossec/logs/ossec.log`) confirmed the logcollector (systemd journal), syscheck (FIM), rootcheck, syscollector and SCA modules started.

<!-- Screenshot: docs/images/agent-control.png - agent 001 Active -->

### First detection: password guessing (MITRE ATT&CK T1110.001)
**Simulation:** on lab-ws, `sudo -k` then three `sudo` attempts with a wrong password.

| Field | Value |
|---|---|
| Rule ID | 5557: `unix_chkpwd` password check failed |
| MITRE ATT&CK | Credential Access → T1110 Brute Force → **T1110.001 Password Guessing** |
| Source | Agent 001 `lab-ws`, via systemd journal / PAM |

**Analyst follow-up (what I'd do in a SOC):** check whether a successful login followed the failures, identify the user and source, look for the same pattern on other hosts, then escalate or close with notes.

<!-- Screenshot: docs/images/alert-5557.png - expanded alert with rule, level, MITRE fields -->

**Skills shown:** SIEM architecture, agent deployment, log pipelines, alert triage, MITRE ATT&CK mapping, Linux service management, secure credential handling.

---

## Troubleshooting log
Each entry: **symptom → isolation → root cause → fix → lesson.**

**1. DNS SERVFAIL on the lab client (Phase 2)**
- Symptom: `ping 8.8.8.8` worked; `resolvectl query google.com` returned SERVFAIL from 10.10.10.1.
- Isolation: the gateway ping proved local connectivity, and the 8.8.8.8 ping proved routing and NAT. `nslookup` against outside resolvers worked, so upstream DNS wasn't blocked. The firewall clock was correct, which ruled out DNSSEC time failures.
- Likely cause (not fully confirmed): Unbound's default recursive mode was failing on the managed upstream network.
- Fix / workaround: Query Forwarding → Use System Nameservers.
- Lesson: test one layer at a time (link → IP → routing → DNS), and change one variable at a time.

**2. "No bootable device" after the first install:** I had only been in the Ubuntu live session, so nothing was written to disk. Reading the SeaBIOS messages showed it. Fix: completed the real install.

**3. SquashFS I/O errors (-5 / EIO) on restart:** I ejected the ISO while the installer was still running from it. Fix: `qm stop` / `qm start`. Lesson: eject only after power-off.

**4. `qm reboot` timed out on guest-ping:** the agent was enabled in Proxmox but not running in the guest. Fix: `qm stop`, install `qemu-guest-agent`. It's a static systemd unit started by udev, so `systemctl enable` warnings are expected.

**5. "OPNsense is using all its RAM"**
- Symptom: Proxmox showed the 4 GB firewall VM at maximum memory.
- Isolation: inside the guest, `top -o res` showed Active 12 MB, Wired 636 MB, Inactive 1.9 GB, Free 1.5 GB, **swap 0 used**, load 0.23, and no ZFS ARC (UFS install).
- Root cause: none. About 650 MB was in real use and the rest was reclaimable cache. Proxmox measures host memory the QEMU process has touched, and the FreeBSD guest doesn't report free memory back.
- Fix: no change. Kept 4 GB.
- Lesson: "high RAM usage" isn't a problem by itself. Swap activity and memory pressure are the real signals, and the guest's own view is the one to trust.

**6. VLAN interface assigned but missing from `ifconfig`**
- Symptom: the console showed `SERVERS (vlan01)` with no IP, and `ifconfig vlan01` said "does not exist."
- Isolation: `ifconfig -l` and `ifconfig -g vlan` showed no VLAN devices.
- Root cause: the configuration was saved but **never applied**.
- Fix: Apply on the Devices and interface pages.
- Lesson: config ≠ running state (like startup-config vs. running-config on Cisco).

**7. ATTACK VLAN could still reach internal networks**
- Symptom: during the segmentation test, pings from VLAN 66 to 10.10.10.1 and 10.10.20.1 **succeeded**.
- Isolation: `pfctl -sr | grep vlan03` showed the loaded rules in the correct order. `pfctl -t PRIVATE_NETS -T show` returned **nothing**.
- Root cause: the alias was saved but never applied, so pf's table was empty and the block rule matched nothing.
- Fix: Apply on Firewall → Aliases. Re-test: internal pings 100% loss, internet and DNS still working.
- Lesson: verify the *running* ruleset, not the GUI. Testing caught a policy that looked right but wasn't enforced.

**8. Wazuh install script errors**
- `curl` without `-O` printed the script to the terminal instead of saving it.
- A typo in the filename saved a 111-byte S3 XML error page, which bash then tried to execute (`syntax error near unexpected token`).
- Lesson: check file size and type before running downloads, use `curl -f` so HTTP errors fail loudly, and use Tab completion to avoid typos.

**9. Wazuh rejected a "complex" password:** the policy allows only `. * + ? -` as symbols, so `!` and `#` failed. Also, quote passwords with `'...'` so bash doesn't treat `*` or `?` as glob characters.

**10. No CIS hardening score for lab-ws (open finding):** Wazuh SCA skipped `cis_ubuntu22-04.yml` ("Check Ubuntu version") because no CIS benchmark exists yet for Ubuntu 26.04. It's a tradeoff of running the newest OS: security tooling lags behind.

---

## Where the logs live
| Service | Location / command |
|---|---|
| Proxmox VM config | `/etc/pve/qemu-server/<vmid>.conf`, `qm config <vmid>` |
| Proxmox host networking | `/etc/network/interfaces`, `bridge vlan show` |
| APT history | `/var/log/apt/history.log` |
| OPNsense config | `/conf/config.xml` |
| OPNsense firewall (live) | `tcpdump -n -e -ttt -i pflog0`, or console option 10 |
| OPNsense loaded rules / tables | `pfctl -sr`, `pfctl -t <alias> -T show` |
| Dnsmasq (DHCP) | `/var/log/dnsmasq/`, GUI: Services → Dnsmasq → Log File |
| Ubuntu network config | `/etc/netplan/*.yaml` |
| systemd services | `journalctl -u <service>` |
| Wazuh manager | `/var/ossec/logs/ossec.log` |
| Wazuh alerts (JSON) | `/var/ossec/logs/alerts/alerts.json` |
| Wazuh indexer | `/var/log/wazuh-indexer/wazuh-cluster.log` |
| Wazuh installer | `/var/log/wazuh-install.log` |
| Wazuh agent (endpoint) | `/var/ossec/logs/ossec.log` on the agent |

---

## Replicate this lab
Condensed order of operations. See each phase above for the full commands and verification.

1. **Hypervisor:** install Proxmox VE bare metal. Switch APT to `pve-no-subscription`, then `apt full-upgrade`.
2. **Internal bridge:** create `vmbr1` with `bridge-ports none`, plus `bridge-vlan-aware yes` and `bridge-vids 2-4094`, then `ifreload -a`.
3. **Firewall VM:** OPNsense with net0 on `vmbr0` (WAN) and net1 on `vmbr1` (LAN trunk, untagged).
4. **VLANs:** on OPNsense, create VLAN devices on the LAN NIC (20/30/66), assign them, set a `.1/24` on each, and **click Apply**. Verify with `ifconfig -g vlan`.
5. **DHCP:** add the VLAN interfaces to Dnsmasq and create one range per VLAN. Verify with `sockstat -4l`.
6. **Firewall rules:** create the `PRIVATE_NETS` alias and **Apply**, then add the ATTACK rules in order. Verify with `pfctl -sr` and `pfctl -t PRIVATE_NETS -T show`.
7. **Test segmentation:** put a VM on `tag=66` and confirm internet works while internal addresses are blocked.
8. **SIEM VM:** Ubuntu Server 24.04 LTS, 4 vCPU / 8 GB / 50+ GB, on `tag=20` with a static IP outside the DHCP pool.
9. **Wazuh:** `curl -fsO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`, then rotate the admin password.
10. **Agent + detection:** deploy an agent from the dashboard, generate failed `sudo` attempts, and find the alert in Threat Hunting.

> Tip: snapshot each VM before major changes (`qm snapshot <vmid> <name>`), and roll back with `qm rollback`.

---

## Roadmap
- [x] Phase 1: Proxmox VE hypervisor
- [x] Phase 2: Virtual firewall (OPNsense) and isolated lab network
- [x] Phase 2b: VLAN segmentation (SERVERS / CLIENTS / ATTACK) with tested firewall policy
- [ ] Phase 3: SOC stack
  - [x] Wazuh SIEM (all-in-one), first Linux agent, first ATT&CK-mapped detection
  - [ ] Windows endpoint with Sysmon, more detection exercises, custom rules
  - [ ] Kali on the ATTACK VLAN for attack simulation
- [ ] Phase 4: Active Directory lab (domain controller on SERVERS, clients on CLIENTS)
- [ ] Phase 5: Automation with Ansible / Terraform

**Next hardening tasks:** least-privilege rules for SERVERS/CLIENTS, SSH key-only auth, the OPNsense guest-agent plugin, DHCP reservations upstream for the hypervisor and firewall WAN, and scheduled `vzdump` backups to a NAS.

