# Personal Homelab

A self-hosted lab for hands-on practice in **security operations, Linux administration and networking**. Every component is built, configured and troubleshot from the command line, and documented here.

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
| Storage | ~1 TB across multiple drives (SSD for VM storage) |
| GPU | NVIDIA RTX 2060 6 GB, Intel UHD 630 |

## Phase 1: Hypervisor (Complete)

**Platform:** Proxmox VE 9 (Debian 13 "trixie"), installed bare metal on a repurposed workstation, replacing Windows 11.

**What I did**
- Enabled Intel VT-x and VT-d in UEFI firmware and troubleshot USB boot detection (UEFI boot override)
- Installed Proxmox VE on ext4 with LVM-thin for VM storage
- Configured static management networking and verified the subnet (/12) so the host, gateway and DNS share one network
- Reconfigured APT to the free `pve-no-subscription` repository using the deb822 `.sources` format, and disabled the enterprise PVE and Ceph repos
- Diagnosed an `HTTP 401 Unauthorized` error during `apt update` and traced it to a remaining enterprise repo
- Patched the host with `apt full-upgrade`, reviewed `/var/log/apt/history.log`, and rebooted into the new kernel (verified with `uname -r`)

**Skills shown:** Linux CLI, APT package management, log review with `grep`/`tail`, CIDR subnetting, UEFI/firmware configuration, HTTP status codes

## Phase 2: Isolated Lab Network (Firewall, DHCP, DNS, First Client)

**Goal:** Build an internal lab network that is fully separated from my home network, with all traffic routed and filtered through a virtual firewall.

### Topology
```
Internet
   │
Upstream network (managed, DHCP)
   │
[vmbr0] ── Proxmox host management
   │
OPNsense firewall (VM 100)
   WAN: vtnet0 on vmbr0 (DHCP from upstream)
   LAN: vtnet1 on vmbr1 (10.10.10.1/24)
   │
[vmbr1] ── internal-only bridge (no physical ports)
   │
lab-ws (VM 110, Ubuntu 26.04.1 LTS Desktop) ── DHCP 10.10.10.114
```

### What I built
| Component | Details |
|---|---|
| Internal bridge | `vmbr1` with no physical uplink, so lab traffic can only leave through the firewall |
| Firewall / router | OPNsense 26.7 (VM 100). NAT from LAN to WAN, DHCP server for 10.10.10.100–200 |
| DNS | Unbound on OPNsense, set to forward to the upstream resolver |
| Workstation | Ubuntu 26.04.1 Desktop (VM 110 `lab-ws`), 2 vCPU, 6 GB RAM, 32 GB disk on LVM-thin, VirtIO NIC on `vmbr1` |
| Guest integration | `qemu-guest-agent` for clean shutdowns, IP reporting, and filesystem freeze during snapshots |
| Recovery point | `clean-install` snapshot of VM 110 |

### How I built it (CLI-first)
- Downloaded the Ubuntu ISO directly to Proxmox storage with `wget`, then verified it with `sha256sum -c` against Ubuntu's published SHA256SUMS.
- Created the VM from the Proxmox shell instead of the GUI:
  ```bash
  qm create 110 --name lab-ws --ostype l26 \
    --memory 6144 --cores 2 --cpu host \
    --scsihw virtio-scsi-single --scsi0 local-lvm:32 \
    --net0 virtio,bridge=vmbr1 \
    --ide2 local:iso/ubuntu-26.04.1-desktop-amd64.iso,media=cdrom \
    --boot order='ide2;scsi0' --agent enabled=1
  ```
- Verified networking from the client with `ip a`, `ip route`, `ping`, `resolvectl`, and `nslookup`.
- Installed and verified the guest agent (`systemctl status`, `qm agent 110 ping`), then took a consistent snapshot with `qm snapshot 110 clean-install`.

### Troubleshooting log
**1. Client could reach the internet by IP but not by name (DNS SERVFAIL)**
- *Symptom:* `ping 8.8.8.8` worked; `resolvectl query google.com` returned SERVFAIL from 10.10.10.1.
- *Isolation:* Gateway ping proved local connectivity, and the 8.8.8.8 ping proved routing and NAT. `nslookup` against outside resolvers worked, so upstream DNS wasn't blocked. The firewall clock was correct (in UTC), which ruled out DNSSEC time failures.
- *Root cause:* Unbound's default **recursive** mode was failing on the managed upstream network.
- *Fix:* Switched Unbound to **forwarding** (Query Forwarding → Use System Nameservers), so it relays queries to the upstream resolver learned over WAN DHCP.
- *Lesson:* Test one layer at a time (link → IP → routing → DNS) and change one variable at a time.

**2. "No bootable device" after the first install**
- *Cause:* I had been in the Ubuntu live session, so nothing was written to the disk. Reading the SeaBIOS boot messages showed the CD failed (ejected) and the disk had no bootloader.
- *Fix:* Re-attached the ISO and completed the real install.

**3. SquashFS I/O errors (`-5` / EIO) on restart**
- *Cause:* Ejected the ISO while the installer, which runs from the ISO, was still shutting down.
- *Fix:* Hard stop and start (`qm stop` / `qm start`). The install was already on disk. Next time, eject only after the VM powers off.

**4. `qm reboot` timed out on `guest-ping`**
- *Cause:* The VM had the agent enabled, but the live session had no agent running.
- *Fix:* Used `qm stop`, then installed `qemu-guest-agent`. Note: it's a **static** systemd unit started by udev when the virtio-serial device appears, so `systemctl enable` warning about it is expected.

### Skills demonstrated
Proxmox CLI (`qm`), Linux networking and DNS troubleshooting, file integrity verification, firewall/NAT/DHCP configuration, systemd and journald, reading boot and kernel logs, snapshot vs. backup strategy.

### Next
VLAN segmentation, then Wazuh SIEM, a Windows/Active Directory lab, and Kali for attack simulation.


## Roadmap
- [x] Phase 1: Proxmox VE hypervisor
- [ ] Phase 2: Virtual firewall (pfSense/OPNsense) and segmented lab network
- [ ] Phase 3: SOC stack (SIEM, Sysmon, attack and detection exercises)
- [ ] Phase 4: Active Directory lab
- [ ] Phase 5: Automation with Ansible / Terraform
