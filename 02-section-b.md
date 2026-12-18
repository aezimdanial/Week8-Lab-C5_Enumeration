# Section B — Intermediate Enumeration (Challenges 11 to 20)

[Back to README](README.md)

Target: Metasploitable 2 at `10.0.2.3`

---

## Challenge 11 — SMB NSE Enumeration

Attacker: Windows 10 Zenmap

```
nmap -p 445 --script smb-os-discovery 10.0.2.3
nmap -p 445 --script smb-enum-users 10.0.2.3
nmap -p 139,445 --script smb-enum-users 10.0.2.3
```

![C11 smb-os-discovery](screenshots/section-b/C11_smb_os_discovery.png)

![C11 smb-enum-users 445](screenshots/section-b/C11_smb_enum_users_445.png)

![C11 smb-enum-users 139 445](screenshots/section-b/C11_smb_enum_users_139_445.png)

Result:

| Item | Value |
|---|---|
| OS | Unix (Samba 3.0.20-Debian) |
| Computer name | metasploitable |
| Domain name | localdomain |
| FQDN | metasploitable.localdomain |
| Users (NSE) | No output from smb-enum-users |

Interpretation: smb-os-discovery gave the exact Samba version. The smb-enum-users script returned nothing on both tries, but the user list was still found with enum4linux in Challenge 12.

Risk: Samba 3.0.20 is vulnerable to the username map script command injection (CVE-2007-2447). Mitigation: upgrade Samba.

---

## Challenge 12 — Enum4linux

Attacker: Kali terminal

```
enum4linux -a 10.0.2.3
```

Start and target information:

![C12 start](screenshots/section-b/C12_1_start.png)

NetBIOS names, null session and OS info:

![C12 nbtstat and OS](screenshots/section-b/C12_2_nbtstat_os.png)

User details:

![C12 user details](screenshots/section-b/C12_3_user_details.png)

User list:

![C12 user list](screenshots/section-b/C12_4_user_list.png)

Shares:

![C12 shares](screenshots/section-b/C12_5_shares.png)

Password policy:

![C12 password policy](screenshots/section-b/C12_6_password_policy.png)

Groups:

![C12 groups](screenshots/section-b/C12_7_groups.png)

Users by RID cycling:

![C12 RID cycling](screenshots/section-b/C12_8_rid_cycling.png)

Result:

| Area | Finding |
|---|---|
| Workgroup | WORKGROUP |
| Null session | Allowed with username '' and password '' |
| OS | Samba 3.0.20-Debian, os version 4.9 |
| Users | 35 accounts, for example root, msfadmin, user, postgres, service, mysql, ftp, tomcat55 |
| Shares | print$, tmp ("oh noes!"), opt, IPC$, ADMIN$ |
| Share access | tmp mapping OK and listing OK without login |
| Password policy | Minimum length 5, complexity disabled, no lockout threshold |
| Groups | No builtin or local groups returned |
| RID cycling | Found Administrator, nobody, Domain Admins, Domain Users, Domain Guests and the local users |

Interpretation: a null session gives the full user list and share list with no password. Weak password policy and no lockout means those users can be brute forced.

Risk: high. Mitigation: set `restrict anonymous = 2`, remove the open tmp share, enforce password complexity and account lockout.

---

## Challenge 13 — NFS Exports

Attacker: Kali terminal

```
showmount -e 10.0.2.3
```

![C13 showmount](screenshots/section-b/C13_showmount.png)

Result: `/ *`

Interpretation: the whole root file system `/` is exported to every host (`*`). Any machine can mount the full disk of the victim.

Risk: critical, an attacker can read files like /etc/shadow or add SSH keys. Mitigation: export only needed folders, limit to trusted IPs and use `root_squash`.

---

## Challenge 14 — SNMP NSE

Attacker: Windows 10 Zenmap

```
nmap -sU -p 161 --script snmp-sysdescr 10.0.2.3
nmap -sU -p 161 --script snmp-processes 10.0.2.3
```

![C14 snmp-sysdescr](screenshots/section-b/C14_snmp_sysdescr.png)

![C14 snmp-processes](screenshots/section-b/C14_snmp_processes.png)

Result: `161/udp closed snmp` for both scripts, no script output.

Interpretation: same as Challenge 4. SNMP is not running, so no OS description or process list leaked.

Risk: none found here. Mitigation: keep SNMP off or use SNMPv3.

---

## Challenge 15 — DNS Zone Transfer

Attacker: Kali terminal

### zonetransfer.me (public practice domain)

```
dig axfr zonetransfer.me @nsztm1.digi.ninja
dnsrecon -d zonetransfer.me -t axfr
```

![C15 axfr nsztm1](screenshots/section-b/C15_axfr_nsztm1.png)

![C15 dnsrecon](screenshots/section-b/C15_dnsrecon.png)

Result: both failed. dig timed out and dnsrecon reported `Zone Transfer Failed` and `Port 53 TCP is being filtered`.

```
dig axfr zonetransfer.me @nsztm2.digi.ninja
```

![C15 axfr nsztm2 part 1](screenshots/section-b/C15_axfr_nsztm2_part1.png)

![C15 axfr nsztm2 part 2](screenshots/section-b/C15_axfr_nsztm2_part2.png)

Result: the transfer worked from the second name server. `XFR size: 53 records`. It leaked internal names and IPs (dc-office, canberra-office, owa, vpn, intns1, intns2), a contact phone number and email in a TXT record, and test records like sqli and xss.

### Metasploitable DNS server

The first try was run on Metasploitable itself. It was repeated from Kali to show a remote attack.

```
dig axfr localhost @10.0.2.3
```

![C15 axfr on victim](screenshots/section-b/C15_axfr_localhost_on_victim.png)

![C15 axfr from Kali](screenshots/section-b/C15_axfr_localhost_from_kali.png)

Result: Kali received 5 records (SOA, NS, A 127.0.0.1, AAAA ::1, SOA) from the victim over TCP.

Interpretation: a secure server says transfer failed (nsztm1). A misconfigured server gives the full zone to anyone (nsztm2 and Metasploitable BIND 9.4.2).

Risk: full map of hosts and internal IPs. Mitigation: use `allow-transfer` to only allow the secondary DNS server.

---

## Challenge 16 — Version Detection

Attacker: Windows 10 Zenmap

```
nmap -sV 10.0.2.3
```

![C16 nmap -sV](screenshots/section-b/C16_nmap_sV.png)

Result: 23 open ports with versions.

| Port | Service | Version |
|---|---|---|
| 21 | ftp | vsftpd 2.3.4 |
| 22 | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23 | telnet | Linux telnetd |
| 25 | smtp | Postfix smtpd |
| 53 | domain | ISC BIND 9.4.2 |
| 80 | http | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 111 | rpcbind | 2 (RPC #100000) |
| 139, 445 | netbios-ssn | Samba smbd 3.X - 4.X |
| 512 | exec | netkit-rsh rexecd |
| 513 | login | |
| 514 | tcpwrapped | |
| 1099 | java-rmi | GNU Classpath grmiregistry |
| 1524 | bindshell | Metasploitable root shell |
| 2049 | nfs | 2-4 (RPC #100003) |
| 2121 | ftp | ProFTPD 1.3.1 |
| 3306 | mysql | MySQL 5.0.51a-3ubuntu5 |
| 5432 | postgresql | PostgreSQL DB 8.3.0 - 8.3.7 |
| 5900 | vnc | VNC (protocol 3.3) |
| 6000 | X11 | (access denied) |
| 6667 | irc | UnrealIRCd |
| 8009 | ajp13 | Apache Jserv (Protocol v1.3) |
| 8180 | http | Apache Tomcat/Coyote JSP engine 1.1 |

Interpretation: every service is an old version. Port 1524 is an open root shell. vsftpd 2.3.4 and UnrealIRCd both have known backdoors.

Risk: critical. Mitigation: update all services and close the bindshell.

---

## Challenge 17 — OS Detection

Attacker: Windows 10 Zenmap (as Administrator)

```
nmap -O 10.0.2.3
nmap -O --fuzzy --osscan-guess 10.0.2.3
```

![C17 nmap -O](screenshots/section-b/C17_nmap_O.png)

![C17 nmap osscan guess](screenshots/section-b/C17_nmap_osscan_guess.png)

Result: the normal scan gave "No exact OS matches". With `--osscan-guess` the top guess is Linux 2.6.9 - 2.6.33 (97%). Network Distance is 1 hop.

Interpretation: the guess matches the real kernel of Metasploitable 2 (2.6.24) and also matches TTL 64 from Challenge 5. Zenmap shows a penguin icon for the host.

Risk: knowing the exact kernel helps pick kernel exploits. Mitigation: firewall to limit which ports answer probes.

---

## Challenge 18 — Finger Enumeration

Attacker: Kali terminal

```
finger @10.0.2.3
```

![C18 finger](screenshots/section-b/C18_finger.png)

Result: `finger: connect: Connection refused`

Interpretation: the finger service (port 79) is disabled, so no logged-in users were shown. This is the secure result.

Risk: none found here. Mitigation: keep fingerd turned off.

---

## Challenge 19 — RPC Info

Attacker: Kali terminal

```
rpcinfo -p 10.0.2.3
```

![C19 rpcinfo](screenshots/section-b/C19_rpcinfo.png)

Result:

| Program | Service | Port |
|---|---|---|
| 100000 | portmapper | 111 tcp/udp |
| 100024 | status | 41864 udp, 44665 tcp |
| 100003 | nfs (v2, v3, v4) | 2049 tcp/udp |
| 100021 | nlockmgr | 41120 udp, 52544 tcp |
| 100005 | mountd | 54840 udp, 37172 tcp |

Interpretation: portmapper tells the attacker where every RPC service is. nfs and mountd confirm the open NFS share from Challenge 13.

Risk: helps attackers find and mount NFS. Mitigation: block port 111 from untrusted hosts and turn off unused RPC services.

---

## Challenge 20 — DNSSEC Enumeration

Attacker: Kali terminal

```
sudo nmap -sU -p53 --script dns-nsec-enum --script-args dns-nsec-enum.domains=zonetransfer.me nsztm2.digi.ninja
dig doesnotexist.zonetransfer.me +dnssec @nsztm2.digi.ninja
```

![C20 dns-nsec-enum](screenshots/section-b/C20_dns_nsec_enum.png)

![C20 dig dnssec](screenshots/section-b/C20_dig_dnssec.png)

Result: `No NSEC records found`. The dig query over UDP timed out.

Interpretation: NSEC records link each DNS name to the next one, so if a zone uses plain NSEC an attacker can walk the chain and list hidden names. Here no NSEC chain was found, so no extra names leaked by this method (zone transfer in Challenge 15 already leaked them).

Risk: none found by this method. Mitigation: use NSEC3 with hashing instead of NSEC.
