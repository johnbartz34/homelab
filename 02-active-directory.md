# Active Directory Domain

## Goal

I wanted to build a domain from scratch myself, with a domain controller handling logins, DNS and DHCP, and a Windows 11 PC joined to it like an office computer.

## How it's set up

The domain is lab.local. DC01 does the main jobs, and OPNsense is still the gateway out to the internet.

| Setting | Value |
| --- | --- |
| Domain | lab.local (NetBIOS name LAB) |
| Domain controller | DC01, Windows Server 2025, 10.10.10.10 |
| DHCP scope | 10.10.10.100 to 10.10.10.200 |
| Gateway (DHCP option 003) | 10.10.10.1 (OPNsense) |
| DNS server (DHCP option 006) | 10.10.10.10 (DC01) |
| Client | CLIENT01, Windows 11 Pro |

OUs: Lab Users, Lab Computers, Lab Groups, Lab Servers.

## What I did

- Built DC01 with UEFI, TPM and VirtIO disk and network drivers
- Gave it a static IP and installed Windows updates
- Installed AD DS and promoted it to a new forest, lab.local, with DNS
- Pointed DC01's DNS at itself and added a forwarder to OPNsense for internet names
- Added a reverse lookup zone and set DC01 as the domain's time source
- Turned off DHCP on OPNsense and moved it to DC01 with the right scope options
- Created OUs and a test user
- Built CLIENT01 and joined it to the domain
- Made a test GPO that blocks Control Panel for users and confirmed it applied

## What broke and how I fixed it

**Windows Setup couldn't see the disk**

The VM uses a VirtIO SCSI disk, and Windows doesn't ship a driver for it. I loaded the driver from the virtio-win ISO during setup (vioscsi), and the disk showed up.

**Promotion failed on the DSRM password**

The prerequisite check rejected my Directory Services Restore Mode password because it didn't meet the complexity rules. I picked a stronger one and it went through.

**A new user's password kept getting rejected**

I couldn't figure out why it wouldn't take the password I was trying to set. Eventually I realized part of the password had the username in it, and the default domain password policy doesn't allow that.

**Group Policy stopped applying on the client**

`gpupdate` said it couldn't resolve the computer or user name. `ipconfig /all` showed CLIENT01 using 10.10.10.1 for DNS instead of DC01. The DHCP scope was already correct, so the client was holding an old lease. A release and renew gave it the right DNS server, and Group Policy worked again.

## Screenshots

![Active Directory Users and Computers showing the OU structure](homelab%20screenshots/aduc-structure.png)

*OUs, groups, users, the client and the file server.*

![DHCP scope options](homelab%20screenshots/dhcp-scope.png)

*Scope options: gateway 10.10.10.1, DNS 10.10.10.10, domain lab.local.*

![gpresult output on CLIENT01](homelab%20screenshots/gpresult.png)

*gpresult on the client showing my GPOs applied.*
