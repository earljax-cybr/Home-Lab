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

## Roadmap
- [x] Phase 1: Proxmox VE hypervisor
- [ ] Phase 2: Virtual firewall (pfSense/OPNsense) and segmented lab network
- [ ] Phase 3: SOC stack (SIEM, Sysmon, attack and detection exercises)
- [ ] Phase 4: Active Directory lab
- [ ] Phase 5: Automation with Ansible / Terraform
