# Home Lab

A virtualized small-business network I built to practise Windows Server
administration, networking, and security. Everything runs on a single
laptop using Proxmox VE, on an isolated lab network behind its own firewall.

## How it's set up

![Home lab network diagram](homelab%20screenshots/lab-diagram.png)

## Hardware

- Laptop with an Intel Xeon E-2286M (8 cores, 16 threads)
- 32 GB RAM
- Proxmox VE 9

## VMs

| VM | OS | What it does | IP |
| --- | --- | --- | --- |
| OPNsense | OPNsense | Firewall and router for the lab | 10.10.10.1 |
| DC01 | Windows Server 2025 | Domain controller for lab.local (AD, DNS, DHCP) | 10.10.10.10 |
| FS01 | Windows Server 2025 | File server with department shares | 10.10.10.20 |
| CLIENT01 | Windows 11 Pro | Domain-joined PC I log into for testing | DHCP |

## Projects

Each of these covers what I built and the problems I hit along the way.

1. [Proxmox and OPNsense](01-proxmox-opnsense.md) - getting the hypervisor and the isolated network running
2. [Active Directory](02-active-directory.md) - the domain, DNS, DHCP, OUs and Group Policy
3. [File server](03-file-server.md) - department shares using AGDLP groups, NTFS permissions, and drives mapped by GPO


## Skills shown

Windows Server · Active Directory · Group Policy · DNS · DHCP · NTFS and SMB
permissions · Proxmox VE · OPNsense · firewalling and NAT · troubleshooting
with gpresult and Event Viewer
