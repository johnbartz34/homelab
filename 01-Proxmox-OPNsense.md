# Proxmox and OPNsense

## Goal

I wanted one machine that could run a whole small-business network. I had a laptop with a Xeon and 32 GB of RAM, so I wiped it and turned it into a Proxmox server. Then I put an OPNsense firewall in front of everything so the lab has its own private network.

## How it's set up

Proxmox has two virtual switches (bridges). vmbr0 is plugged into the laptop's Ethernet port, so anything on it is on my home network. vmbr1 isn't plugged into anything physical. The only thing connected to both is OPNsense, so it's the only way in or out of the lab.

| Device | Network | Address |
| --- | --- | --- |
| Home router | Home | 192.168.42.1 |
| Proxmox host | Home (vmbr0) | 192.168.42.50 |
| OPNsense WAN | Home (vmbr0) | 192.168.42.199 (DHCP from my router) |
| OPNsense LAN | Lab (vmbr1) | 10.10.10.1 |
| Lab VMs | Lab (vmbr1) | 10.10.10.0/24 |

## What I did

- Turned on VT-x and VT-d in the BIOS and made sure the SSD was in AHCI mode
- Installed Proxmox VE 9 on the laptop with ext4 and a static IP on my home network
- Switched updates to the free no-subscription repository and updated everything
- Set the laptop to keep running with the lid closed and turn the screen off after a couple of minutes
- Created vmbr1 with no physical port and no IP, so it's isolated
- Built an OPNsense VM with one virtual NIC on each bridge
- Set the OPNsense LAN to 10.10.10.1/24 and checked the lab could reach the internet
- Set start order so OPNsense boots first after a power cut

## What broke and how I fixed it

**Updates failed with 401 Unauthorized**

Right after installing, `apt update` failed. A fresh Proxmox install points at the paid enterprise repository, and without a subscription you get turned away. I disabled the enterprise repos in Updates > Repositories and added the no-subscription one.

**OPNsense installer complained about RAM**

The installer warned that it only saw 2048 MB and wanted at least 3000 MB to copy the live system to disk. I stopped the VM and gave it 4 GB for the install.

**Lab VMs could ping the internet but couldn't look up names**

Pinging 1.1.1.1 worked, but every DNS lookup came back as "DNS server failure". The routing was fine and OPNsense's DNS resolver was the problem. I turned on query forwarding in Unbound so it sends lookups to my home router instead of resolving everything itself, and DNS started working.

## Screenshots

![Proxmox summary page showing CPU and RAM use](homelab%20screenshots/proxmox-summary.png)

*The host: 16 threads, about 21 of 32 GB in use with everything running.*

![Proxmox list of four running VMs](homelab%20screenshots/proxmox-vms.png)

*All four VMs running.*

![Proxmox network page showing vmbr0 and vmbr1](homelab%20screenshots/proxmox-network.png)

*vmbr0 is on the physical NIC. vmbr1 has no port, which keeps the lab isolated.*

![OPNsense dashboard with WAN and LAN interfaces](homelab%20screenshots/opnsense-dashboard.png)

*OPNsense with WAN on my home network and LAN as the lab gateway.*
