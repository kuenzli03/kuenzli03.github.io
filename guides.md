# Home Lab Setup Guides

How I set up the systems running in my home lab, on Linux and Windows. No internal addresses, hostnames, or credentials are published here — use your own addressing plan.

## pfSense firewall (VMware on Windows)
Open source: https://www.pfsense.org
1. Create a FreeBSD VM in VMware Workstation with two network adapters: WAN bridged to the home network, LAN bridged to a dedicated lab adapter/switch.
2. Install pfSense CE, assign WAN/LAN interfaces in the console, set the LAN address and enable DHCP for lab VMs.
3. In the web console, add firewall rules so the lab LAN can reach the internet but cannot initiate connections into the home network.
4. Install Suricata from Package Manager, enable it on LAN in alert-only mode (blocking off) with ET Open rules while tuning.
5. Back up the configuration (Diagnostics → Backup & Restore) and snapshot the VM.
6. Autostart after reboot: Windows Task Scheduler task at logon running `vmrun.exe -T ws start "<path to .vmx>" nogui` (vmrun is in the VMware Workstation program folder). It runs headless, so no window appears — verify with `vmrun list`.

## TrueNAS SCALE NAS (Linux)
Open source: https://www.truenas.com
1. Build: donor mini-PC motherboard in a 3U rack chassis, separate boot SSD, data drives on motherboard SATA (avoid SATA DOM ports for normal drives).
2. Install TrueNAS SCALE to the boot SSD only. Inventory every disk file-by-file before wiping or pooling anything.
3. Create pools, then a dataset and an SMB share with a dedicated SMB-only user. From Windows, connect as `truenas\<user>` if plain username fails.
4. Add a daily periodic snapshot task and a local replication task from the main pool to a backup pool; if replication complains about the destination dataset, set the destination dataset readonly policy to SET.
5. Reserve the NAS address in the router/gateway DHCP reservations so it never moves.
6. Download a configuration backup (System → General → Manage Configuration, include secret seed) and keep a copy off the NAS.

## Proxmox VE (Linux)
Open source: https://www.proxmox.com
1. Install Proxmox VE on a mini PC, use the no-subscription repository for a home lab (disable the enterprise repo).
2. Create VMs: Kali Linux (https://www.kali.org), Ubuntu (https://ubuntu.com), Metasploitable 2 as the vulnerable target, all on the isolated lab LAN behind pfSense.
3. Use the noVNC console in the web UI if SPICE prompts for a download.
4. Snapshot each VM once verified booting. Check temperatures from the shell: `for z in /sys/class/thermal/thermal_zone*/temp; do cat $z; done` (divide by 1000 for °C). Quiet 40mm fans made a big noise difference.

## Active Directory lab (Windows Server + Windows 11)
1. In VMware, put both VMs on an isolated LAN segment. Server: Windows Server 2025, static IP, DNS pointing to itself.
2. Install AD DS, DNS, and DHCP roles; set a local Administrator password first (promotion fails with a blank one), then promote to a new forest. Keep the DSRM password separate and recorded safely.
3. Create and authorize a DHCP scope for the lab network, handing out the domain controller as DNS.
4. Windows 11 Enterprise VM: rename, static IP, DNS = domain controller, then join the domain with `DOMAIN\Administrator` credentials (not the DSRM password).
5. Verify with a domain login and `whoami`, snapshot both VMs, and copy the VM folders to the NAS — snapshots on the same drive do not survive losing that drive.
6. Next steps I am working through: OUs, users/groups, delegation, GPOs, file shares, Event Viewer checks, then syslog/Wazuh agents.

## More open-source software in the lab
- Wazuh SIEM: https://wazuh.com
- Docker: https://www.docker.com
- AdGuard Home, Open WebUI, Ollama, n8n, Uptime Kuma, Portainer — local, free, no cloud cost.

## Connect
- Portfolio: https://kuenzli03.github.io/
- LinkedIn: https://www.linkedin.com/in/johnathan-kuenzli/
- CompTIA Network+ earned Oct 2026, Security+ in progress

## Future projects (planned)
- Cisco switching/routing lab: Catalyst switches in the rack plus a Cisco router, VLANs/trunking/inter-VLAN routing, pfSense on Proxmox with dual NICs — CCNA practice.
- NAS expansion: two drive cages / eight positions plus M.2, then media, photo, backup, and alert services.
- SIEM pipeline: pfSense/Suricata and AD logs into Wazuh via a syslog collector.
- Certifications: Security+ in progress, then CySA+, CCNA before April 2028.
- iPod Classic remod: 4th gen, black housings, Bluetooth, USB-C, flash storage. Part ordered; next print 3D parts and redo Bluetooth/USB-C soldering.

- NAS front USB adapter ordered from eBay Dec 26, 2026; install/test pending.
