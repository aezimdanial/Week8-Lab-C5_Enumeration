# Week 8 Lab — C5 Enumeration

| | |
|---|---|
| Course | IKB21403 Vulnerability Analysis |
| Lab | Chapter 5 Enumeration |
| Name | Muhammad Aidil Danial Bin Nor Halim |
| Student ID | (your student ID) |

## Overview

This lab collects information from a vulnerable machine before any attack: hostnames, users, shares, service versions, DNS records and the OS. Two attacker machines (Windows 10 and Kali Linux) were used against Metasploitable 2. 25 of the 30 challenges were completed, which is more than the minimum of 10.

## Lab Environment

| Machine | Role | IP Address |
|---|---|---|
| Metasploitable 2 | Victim | `10.0.2.3` |
| Windows 10 | Attacker (CMD, Zenmap) | `10.0.2.4` |
| Kali Linux | Attacker (terminal) | `10.0.2.5` |

All machines are on a VirtualBox NAT Network (`10.0.2.0/24`). Details are in [00-setup.md](00-setup.md).

## Report Index

| Section | Challenges | File |
|---|---|---|
| Setup | VM build, network, IPs | [00-setup.md](00-setup.md) |
| Section A — Basic | 1 to 10 | [01-section-a.md](01-section-a.md) |
| Section B — Intermediate | 11 to 20 | [02-section-b.md](02-section-b.md) |
| Section C — Advanced | 21 to 30 | [03-section-c.md](03-section-c.md) |

## Challenge Status

| Challenge | Title | Status |
|---|---|---|
| 1 | NetBIOS Enumeration | Done |
| 2 | Fast Nmap Scan | Done |
| 3 | DNS Records | Done |
| 4 | SNMPwalk | Done (SNMP closed) |
| 5 | TTL OS Fingerprinting | Done |
| 6 | Anonymous LDAP Query | Done |
| 7 | SMTP VRFY / EXPN | Done |
| 8 | NTP Enumeration | Done (NTP closed) |
| 9 | FTP Banner | Done |
| 10 | Anonymous FTP Login | Done |
| 11 | SMB NSE Enumeration | Done |
| 12 | Enum4linux | Done |
| 13 | NFS Exports | Done |
| 14 | SNMP NSE | Done (SNMP closed) |
| 15 | DNS Zone Transfer | Done |
| 16 | Version Detection | Done |
| 17 | OS Detection | Done |
| 18 | Finger Enumeration | Done (service off) |
| 19 | RPC Info | Done |
| 20 | DNSSEC Enumeration | Done |
| 21 | Windapsearch LDAP | Done (no AD on target) |
| 22 | Correlation Table | Done |
| 23 | DNS Cache Snooping | Done |
| 24 | Wireshark OS Detection | Not attempted |
| 25 | IKE Scan | Not attempted |
| 26 | Full Enumeration Profile | Done |
| 27 | IPv6 Discovery | Not attempted |
| 28 | NTP Trace | Not attempted |
| 29 | SMTP Enumeration via Nmap | Not attempted |
| 30 | Final CTF Enumeration | Done |

## Risk Highlights

| Finding | Evidence | Risk |
|---|---|---|
| vsftpd 2.3.4 backdoor version | C9, C16 | Critical |
| Open root bindshell on port 1524 | C16 | Critical |
| Whole disk `/` shared over NFS to everyone | C13, C19 | Critical |
| Samba 3.0.20 with null session, 35 users leaked | C11, C12 | High |
| DNS zone transfer allowed | C15 | High |
| SMTP VRFY confirms usernames | C7 | Medium |
| Anonymous FTP login | C10 | Medium |
| DNS cache snooping possible | C23 | Medium |
| Weak password policy, no lockout | C12 | Medium |

## Conclusion

Enumeration showed that Metasploitable 2 gives away a lot without any password. NetBIOS, SMB null sessions, SMTP VRFY and DNS all leaked names, users and services. The most serious problems are the backdoored vsftpd, the open root shell on port 1524 and the NFS export of the whole disk. Some services such as SNMP, NTP, finger and LDAP were not running, which reduced what could be found in those areas. To secure a system like this, old services should be updated or turned off, anonymous access (FTP, SMB, NFS, DNS transfer) should be blocked and a firewall should limit which ports are reachable.
