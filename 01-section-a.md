# Section A — Basic Enumeration (Challenges 1 to 10)

[Back to README](README.md)

Target: Metasploitable 2 at `10.0.2.3`

---

## Challenge 1 — NetBIOS Enumeration

Attacker: Windows 10 CMD

```
nbtstat -a 10.0.2.3
```

![C1 nbtstat](screenshots/section-a/C1_nbtstat.png)

Result: the remote NetBIOS name table was returned.

| Name | Code | Type | Meaning |
|---|---|---|---|
| METASPLOITABLE | <00> | UNIQUE | Hostname (workstation service) |
| METASPLOITABLE | <03> | UNIQUE | Messenger service |
| METASPLOITABLE | <20> | UNIQUE | File server service, so SMB sharing is on |
| WORKGROUP | <00> | GROUP | Workgroup name |
| WORKGROUP | <1D> | UNIQUE | Master browser for the workgroup |
| WORKGROUP | <1E> | GROUP | Browser service elections |
| __MSBROWSE__ | <01> | GROUP | Master browser |

Interpretation: without any login, the attacker learns the hostname, the workgroup and that file sharing is running. The MAC shows `00-00-00-00-00-00`, which is normal for Samba on Linux.

Risk: NetBIOS leaks host and service names to anyone on the network. Mitigation: block ports 137 to 139 at the firewall or turn off NetBIOS over TCP/IP if not needed.

---

## Challenge 2 — Fast Nmap Scan

Attacker: Kali terminal and Windows 10 Zenmap

```
nmap -F 10.0.2.3
```

Kali:

![C2 Kali nmap -F](screenshots/section-a/C2_kali_nmap_fast.png)

Zenmap:

![C2 Zenmap nmap -F](screenshots/section-a/C2_zenmap_fast.png)

Result: `-F` scans the top 100 ports. 18 ports are open and 82 are closed.

| Port | Service | Port | Service |
|---|---|---|---|
| 21 | ftp | 513 | login |
| 22 | ssh | 514 | shell |
| 23 | telnet | 2049 | nfs |
| 25 | smtp | 2121 | ftp (ProFTPD) |
| 53 | domain | 3306 | mysql |
| 80 | http | 5432 | postgresql |
| 111 | rpcbind | 5900 | vnc |
| 139 | netbios-ssn | 6000 | X11 |
| 445 | microsoft-ds | 8009 | ajp13 |

Interpretation: the victim runs many old and plain-text services (telnet, rsh, ftp). Each open port is a possible way in.

Risk: a large attack surface. Mitigation: turn off services that are not needed and filter the rest with a firewall.

---

## Challenge 3 — DNS Records

Attacker: Windows 10 CMD and Kali terminal. Target domain: `unikl.edu.my` (public domain).

### nslookup (Windows)

```
nslookup unikl.edu.my
```

![C3 nslookup](screenshots/section-a/C3_nslookup.png)

### dig ANY and dig MX (Kali)

```
dig ANY unikl.edu.my
dig MX unikl.edu.my
```

![C3 dig ANY and MX](screenshots/section-a/C3_dig_any_mx.png)

The home router DNS (192.168.0.1) refused the ANY query, but MX worked.

### dig NS (Kali)

```
dig NS unikl.edu.my
```

![C3 dig NS](screenshots/section-a/C3_dig_ns.png)

### dig A (Kali)

AAA was typed by mistake here. dig still returned the A record for the domain.

![C3 dig A](screenshots/section-a/C3_dig_a.png)

### dig AAAA (Kali)

```
dig AAAA unikl.edu.my
```

![C3 dig AAAA](screenshots/section-a/C3_dig_aaaa.png)

### dig ANY using Google DNS (Kali)

```
dig ANY unikl.edu.my @8.8.8.8
```

![C3 dig ANY via 8.8.8.8](screenshots/section-a/C3_dig_any_google_dns.png)

Result:

| Record | Value | Meaning |
|---|---|---|
| A | 103.148.105.96 | IPv4 address of the domain |
| AAAA | none (only SOA returned) | No IPv6 address |
| MX | unikl-edu-my.mail.protection.outlook.com | Email is hosted on Microsoft 365 |
| NS | dns1.unikl.edu.my, dns2.unikl.edu.my | Primary and secondary DNS servers |
| TXT | Google, Facebook and Microsoft verification codes, SPF record | Third party services in use |
| SOA | dns1.unikl.edu.my, administrator.unikl.edu.my | Main DNS server and admin contact |

Interpretation: public DNS shows the mail provider, the name servers and which cloud services the organisation uses. ANY queries are often blocked now, but Google DNS still returned 12 records.

Risk: TXT and MX records help attackers plan phishing. Mitigation: keep only needed TXT records and block ANY queries on own DNS servers.

---

## Challenge 4 — SNMPwalk

Attacker: Kali terminal

```
snmpwalk -v1 -c public 10.0.2.3
sudo nmap -sU -p161 10.0.2.3
```

![C4 snmpwalk](screenshots/section-a/C4_snmpwalk.png)

![C4 nmap UDP 161](screenshots/section-a/C4_nmap_udp161.png)

Result: `Timeout: No Response`. Nmap confirms `161/udp closed`.

Interpretation: SNMP is not running on this victim, so the community string `public` could not be used and no sysName, sysDescr or process list leaked. This is the secure result.

Risk: none found here. If SNMP was on with `public`, it would leak system details. Mitigation: disable SNMP or use SNMPv3 with a strong password.

---

## Challenge 5 — TTL OS Fingerprinting

Attacker: Windows 10 CMD

```
ping 10.0.2.3
```

![C5 ping TTL](screenshots/section-a/C5_ping_ttl.png)

Result: all 4 replies show `TTL=64`.

| TTL | OS guess |
|---|---|
| 64 | Linux / Unix |
| 128 | Windows |
| 255 | Cisco / BSD |

Interpretation: TTL 64 means the victim is Linux. The attacker and victim are on the same network, so the TTL did not go down on the way.

Risk: a simple ping reveals the OS family. Mitigation: block ICMP echo from untrusted networks.

---

## Challenge 6 — Anonymous LDAP Query

Attacker: Kali terminal

### Against the victim

```
ldapsearch -x -H ldap://10.0.2.3 -b "dc=example,dc=com"
```

![C6 ldapsearch victim](screenshots/section-a/C6_ldapsearch_victim.png)

Result: `Can't contact LDAP server (-1)`. Metasploitable 2 has no LDAP on port 389.

### Against a public practice LDAP server

```
ldapsearch -x -H ldap://ldap.forumsys.com -b "dc=example,dc=com"
```

![C6 ldapsearch forumsys](screenshots/section-a/C6_ldapsearch_forumsys.png)

Result: anonymous bind worked and returned 21 entries, for example boyle, pasteur, nobel and nogroup, with full names, emails and phone numbers.

Interpretation: when anonymous bind is allowed, anyone can read user objects without a password.

Risk: user lists help password guessing and phishing. Mitigation: disable anonymous bind and require authentication for LDAP reads.

---

## Challenge 7 — SMTP VRFY / EXPN

Attacker: Kali terminal

```
nc 10.0.2.3 25
HELO test
VRFY root
VRFY msfadmin
VRFY fakeuser123
EXPN admin
QUIT
```

![C7 SMTP VRFY EXPN](screenshots/section-a/C7_smtp_vrfy_expn.png)

Result:

| Command | Response | Meaning |
|---|---|---|
| Banner | 220 metasploitable.localdomain ESMTP Postfix (Ubuntu) | Mail server and OS |
| VRFY root | 252 2.0.0 root | User exists |
| VRFY msfadmin | 252 2.0.0 msfadmin | User exists |
| VRFY fakeuser123 | 550 5.1.1 User unknown | User does not exist |
| EXPN admin | 502 5.5.2 command not recognized | EXPN is disabled |

Interpretation: the server answers differently for real and fake users, so an attacker can confirm valid usernames one by one.

Risk: username enumeration. Mitigation: set `disable_vrfy_command = yes` in Postfix.

---

## Challenge 8 — NTP Enumeration

Attacker: Kali terminal

```
ntpq -p 10.0.2.3
sudo nmap -sU -p123 10.0.2.3
```

![C8 ntpq](screenshots/section-a/C8_ntpq.png)

![C8 nmap UDP 123](screenshots/section-a/C8_nmap_udp123.png)

Result: `Socket error; probably ntpd is not running` and `123/udp closed`.

Interpretation: no NTP service on the victim, so no peer list or stratum could be read. If it was running, `*` would mark the selected peer and `st` the stratum level.

Risk: none found here. Mitigation for NTP servers: use `restrict default noquery` so outsiders cannot read peers.

---

## Challenge 9 — FTP Banner

Attacker: Kali terminal

```
nc 10.0.2.3 21
```

![C9 FTP banner](screenshots/section-a/C9_ftp_banner.png)

Result: `220 (vsFTPd 2.3.4)`

Interpretation: the version is vsFTPd 2.3.4. This exact version had a backdoor added to its source code (CVE-2011-2523) that opens a root shell on port 6200.

Risk: high, remote root access. Mitigation: upgrade vsftpd and hide the version in the banner.

---

## Challenge 10 — Anonymous FTP Login

Attacker: Windows 10 CMD

```
ftp 10.0.2.3
User: anonymous
Password: (blank)
ls
bye
```

![C10 FTP anonymous](screenshots/section-a/C10_ftp_anonymous.png)

Result: `230 Login successful`. The directory listing worked but the folder is empty.

Interpretation: anyone can log in to FTP without an account. No files were readable this time, but anything put in that folder later would be public.

Risk: data leak and possible upload abuse. Mitigation: set `anonymous_enable=NO` in vsftpd.conf.
