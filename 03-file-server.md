# File Server

## Goal

I wanted to set up shared drives the way a real office would. Everyone gets their department's drive automatically when they log in, and they can't open anyone else's. Shared drive problems seem to be common in help desk work, so I figured I should understand how they're put together.

## How it's set up

| Folder | Drive | Gets access through | Who's in it |
| --- | --- | --- | --- |
| Sales | S: | DL_Sales_Modify | GG_Sales, GG_IT |
| HR | R: | DL_HR_Modify | GG_HR, GG_IT |
| IT | I: | DL_IT_Modify | GG_IT |
| Public | P: | DL_Public_Modify | Domain Users |

IT gets into every department folder because they support everyone. The shares are on their own server, FS01 (10.10.10.20), on a separate 50 GB data disk, so file sharing isn't running on the domain controller.

## What I did

- Made three test users (Sales, HR and IT) and seven groups following AGDLP
- Built FS01, gave it a static IP and joined it to lab.local
- Added a second disk for data and formatted it NTFS
- Shared each folder with access-based enumeration on, so people only see folders they can open
- Turned off inheritance on each folder and gave only the matching DL group Modify
- Used one GPO with Group Policy Preferences to map all four drives, with item-level targeting so each person only gets their own
- Logged in as each user to check they got the right drives and couldn't open the wrong ones

## What broke and how I fixed it

**The Public drive never showed up**

Sales mapped fine, but P: never did. Event Viewer on the client had Group Policy Drive Maps event 4117 saying the network name `\\FS01\Public` was invalid. The folder existed, but I forgot to share it. Once I set it up for sharing, the drive showed up. That also showed me the folder still had its default permissions, which I fixed at the same time.

**A user kept a drive after changing departments**

To test AGDLP I moved a user from HR to Sales. He got S:, but R: stayed there and just said Access denied. My drive maps used the Update action, which adds drives but never takes them away. Turning on "Remove this item when it is no longer applied" for the department drives fixed it.

## Screenshots

![DL_Sales_Modify group members](homelab%20screenshots/dl-group-members.png)

*AGDLP: the domain local group only has global groups in it, no individual users.*

![NTFS permissions on the Sales folder](homelab%20screenshots/ntfs-permissions.png)

*Sales folder permissions: SYSTEM, Administrators, and DL_Sales_Modify with Modify.*

![Effective Access for a Sales user on the HR folder](homelab%20screenshots/effective-access.png)

*Checking that the Sales user has no access to HR.*

![Drive Maps in the Group Policy editor](homelab%20screenshots/gpo-drive-maps.png)

*The four drive maps in one GPO.*

![Targeting editor for the Sales drive](homelab%20screenshots/item-level-targeting.png)

*S: goes to GG_Sales OR GG_IT.*

![File Explorer for the Sales user](homelab%20screenshots/sara-drives.png)

*Sales user: only S: and P:.*

![File Explorer for the IT user](homelab%20screenshots/alopez-drives.png)

*IT user: all four drives.*
