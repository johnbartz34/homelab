# homelab
Virtualized enterprise lab: Proxmox, OPNsense, Active Directory, Group Policy, Windows file server
# Home Lab

A virtualized small-business network I built to practise Windows Server
administration, networking, and security. Everything runs on a single
laptop using Proxmox VE, on an isolated lab network behind its own firewall.

## Network diagram

```mermaid
flowchart TB
  Internet --> Router["Home router<br/>192.168.42.1"]
  Router --> vmbr0
  subgraph PVE["Proxmox VE host - 192.168.42.50"]
    vmbr0["vmbr0: home-side bridge"] --> OPN["OPNsense firewall<br/>LAN 10.10.10.1"]
    OPN --> vmbr1["vmbr1: isolated lab network 10.10.10.0/24"]
    vmbr1 --> DC01["DC01<br/>AD DS, DNS, DHCP<br/>10.10.10.10"]
    vmbr1 --> FS01["FS01<br/>File server<br/>10.10.10.20"]
    vmbr1 --> CLIENT01["CLIENT01<br/>Windows 11, domain-joined"]
  end
```

## Hardware

Host: Laptop, Intel Xeon E-2286M (8 cores / 16 threads)
RAM: 32 GB
Hypervisor: Proxmox VE 9

## What's running

| OPNsense | OPNsense | Firewall, NAT, gateway for the lab | 10.10.10.1
| DC01 | Windows Server 2025 | Domain controller for lab.local: AD DS, DNS, DHCP | 10.10.10.10
| FS01 | Windows Server 2025 | Departmental file server | 10.10.10.20
| CLIENT01 | Windows 11 Pro | Domain-joined workstation for testing

## Projects

1. [Proxmox and OPNsense setup](01-proxmox-opnsense.md): hypervisor, virtual bridges, isolated lab network
2. [Active Directory domain](02-active-directory.md): AD DS, DNS, DHCP, OUs, Group Policy
3. [File server](03-file-server.md): AGDLP groups, NTFS permissions, GPO drive mappings

## Skills shown

Windows Server · Active Directory · Group Policy · DNS · DHCP · NTFS and SMB
permissions · Proxmox VE · OPNsense · firewalling and NAT · troubleshooting
with gpresult and Event Viewer
