# Active Directory Domain Services (AD DS) Basics

**Course:** COMP2150 — Network Administration  
**School:** Wentworth Institute of Technology  
**Tools:** Windows Server 2022, Windows 11 Enterprise, VMware Workstation Pro

---

## Overview

Deployed and configured a full Active Directory Domain Services environment on
Windows Server 2022, including domain controller promotion, user and group
management, client domain-joining, Group Policy Object (GPO) configuration,
and remote system management — all building on the DHCP and DNS infrastructure
from previous labs.

---

## What I Did

**Domain Controller Setup**
- Removed manually managed DNS zones from Lab 3, handing DNS control over to
  AD DS, which automatically creates and manages its own zones upon promotion
- Installed the Active Directory Domain Services role and promoted the server
  to a Domain Controller for a new forest with root domain `comp2150.private`
- Configured forest and domain functional levels at Windows Server 2016,
  appropriate for a uniform modern server environment

**DNS Integration with AD DS**
- Verified that AD DS automatically recreated the forward lookup zone
  `comp2150.private` with its own structure — including subdomains (`_msdcs`),
  service folders (`_tcp`, `_udp`, `_sites`), and application partitions
  (`DomainDnsZones`, `ForestDnsZones`) used for replication and service discovery
- Re-authorized the DHCP server within the AD DS domain, as AD DS requires
  explicit DHCP authorization to prevent rogue DHCP servers on the network

**User, Group, and OU Management**
- Created an Organizational Unit (OU) named `comp2150` to logically group domain
  objects, mirroring how real organizations structure AD by department or role
- Created a domain user account (`optimus` / Optimus Prime) within the OU
- Created a security group (`autobots`) and added `optimus` as a member,
  demonstrating role-based access control through group membership

**Client Domain Join**
- Joined the Windows 11 client VM to the `comp2150.private` domain
- Logged into the client as the domain user `optimus`, confirming authentication
  was handled by the Domain Controller — verified with `whoami` returning
  `comp2150\optimus`
- Confirmed the client appeared in the AD DS Computers container on the server

**Dynamic DNS**
- Re-enabled DNS dynamic updates in DHCP, now secured by AD DS authentication
  so only domain-joined computers can update DNS records
- Verified the client VM automatically registered its A record in the
  `comp2150.private` forward zone upon joining the domain

**Group Policy Objects (GPOs)**
- Edited the Default Domain Policy to add an inbound firewall rule (TCP port
  445) allowing remote management across all domain-joined machines
- Verified the GPO applied to the client after reboot, confirming the
  "Remote Management and Shutdown" rule appeared in the client's firewall
  inbound rules, marked as applied by the system administrator
- Demonstrated remote shutdown from the server using PowerShell:
  `shutdown /s /m \\client /t 60 /c "Shutting down in one minute!"`
  — confirming end-to-end remote management capability over the domain

---

## Key Concepts Demonstrated

- **Active Directory Domain Services** — centralized identity and access
  management for users, computers, and resources across a network
- **Domain Controller promotion** — transforming a standalone server into an
  authoritative authentication and directory server for the domain
- **Organizational Units (OUs)** — logical containers for grouping AD objects,
  enabling granular administration and policy application
- **Users and security groups** — creating domain accounts and using group
  membership to manage permissions at scale rather than per-user
- **Domain authentication** — understanding how a domain-joined client contacts
  the DC to validate credentials and receive a security token at login
- **AD DS + DNS integration** — how AD DS takes ownership of DNS zones and uses
  them for service discovery, replication, and Kerberos authentication
- **AD DS + DHCP authorization** — how AD DS prevents rogue DHCP servers by
  requiring explicit authorization within the domain
- **Dynamic DNS with AD DS security** — allowing only authenticated,
  domain-joined computers to update DNS records automatically
- **Group Policy Objects (GPOs)** — deploying configuration and security
  settings domain-wide from a single point, without touching each machine
- **Remote administration** — using PowerShell and GPO-enabled firewall rules
  to manage and shut down client machines from the domain controller

---

## Screenshots

| # | Description |
|---|-------------|
| [Screenshot 1](screenshots/screenshot1-dns-forward-zone-ad.png) | AD DS-managed `comp2150.private` forward zone showing all 10 records |
| [Screenshot 2](screenshots/screenshot2-domain-controllers-ou.png) | Domain Controllers OU showing server as the sole DC |
| [Screenshot 3](screenshots/screenshot3-comp2150-ou-user-group.png) | `comp2150` OU with Optimus Prime user and autobots group |
| [Screenshot 4](screenshots/screenshot4-whoami-domain-user.png) | Client PowerShell showing `whoami` returning `comp2150\optimus` |
| [Screenshot 5](screenshots/screenshot5-client-computers-list.png) | AD DS Computers container showing CLIENT joined to the domain |
| [Screenshot 6](screenshots/screenshot6-client-dynamic-dns-record.png) | Client A record automatically registered in DNS via dynamic update |
| [Screenshot 7](screenshots/screenshot7-gpo-firewall-rule.png) | GPO-applied firewall rule on client showing "applied by system administrator" |
| [Screenshot 8](screenshots/screenshot8-remote-shutdown-message.png) | Remote shutdown message received on client from PowerShell command on server |
