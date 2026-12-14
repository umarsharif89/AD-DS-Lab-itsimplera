# Active Directory Domain Services (AD DS) Lab: itsimplera.local

Hands-on lab from the **System Administration & IT Infrastructure Services** track at **IT Simplera Solution** (Phase 02, Module 04, Task 04).

**Author:** Umar Sharif | **Reg. No.:** ITSSA-B02-1066
**Date:** December 2026

## Overview

This lab builds a small enterprise identity infrastructure with Active Directory Domain Services:

- Install the AD DS role on Windows Server 2019 and promote it to a Domain Controller
- Create a new forest and domain (`itsimplera.local`) with integrated DNS and Global Catalog
- Create an OU, domain users and a security group, and run account lifecycle actions
- Join a Windows 10 client to the domain and verify authentication
- Troubleshoot common AD and DNS issues

## Lab Environment

| Item | Server | Client |
|---|---|---|
| Hostname | SRV-01 | WIN10-CLIENT |
| OS | Windows Server 2019 | Windows 10 |
| IPv4 (static) | 192.168.175.10 | 192.168.175.20 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Gateway | 192.168.175.2 | 192.168.175.2 |
| Preferred DNS | 192.168.175.10 | 192.168.175.10 |
| Role | Domain Controller, DNS, Global Catalog | Domain member |

Hypervisor: VMware Workstation. Both VMs are on the same virtual network.

## Domain Configuration

| Setting | Value |
|---|---|
| Forest / domain | itsimplera.local |
| NetBIOS name | ITSIMPLERA |
| Forest and domain functional level | Windows Server 2016 |
| DNS Server / Global Catalog | Yes / Yes |
| OU | IT-Department |
| Security group | IT-Staff |
| Users | Ali Khan (renamed Hassan Ijaz), Bilal Ahmed, Usman Tariq |

## What Was Done

1. **Prepare the server:** static IP, DNS, hostname `SRV-01`, ping test between server and client
2. **Install AD DS:** Server Manager > Add Roles and Features
3. **Promote to DC:** new forest `itsimplera.local`, DSRM password, prerequisites check, automatic restart
4. **Explore tools:** `dsa.msc`, `dsac.exe`, `dnsmgmt.msc`, Server Manager
5. **Manage objects:** OU, 3 users, security group, password reset, disable/enable, rename
6. **Join the client:** DNS set to the DC, `sysdm.cpl`, sign in with a domain account
7. **Verify:** `whoami`, `echo %logonserver%`, `systeminfo`, computer account in AD
8. **Troubleshoot:** DNS timeout analysis (missing reverse lookup zone) and disabled-account sign-in

## Repository Structure

```
AD-DS-Lab-itsimplera/
├── README.md
├── commands.md
├── screenshots/
└── Umar_Sharif_Phase02_Module04_Task04_Report.pdf
```

## Key Learnings

- DNS is the foundation of AD DS: clients find the DC through SRV records.
- `net share` should show `SYSVOL` and `NETLOGON` after promotion.
- OUs and security groups make administration and permissions manageable.
- `nslookup` showing `Server: UnKnown` with a timeout can come from a missing reverse lookup zone, while forward resolution still works.
- `dcdiag` events should be read in context: here the warnings came from an unclean VM shutdown and an IP conflict during setup.

## Tools

Windows Server 2019, Windows 10, VMware Workstation, Active Directory Users and Computers, Active Directory Administrative Center, DNS Manager, `dcdiag`, `nslookup`

## Note

This is a training lab on isolated virtual machines. No real credentials or production data are included.
