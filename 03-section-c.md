# Section C — Advanced Enumeration (Challenges 21 to 30)

[Back to README](README.md)

Target: Metasploitable 2 at `10.0.2.3`

The lab asks for a minimum of 10 challenges. Challenges 24, 25, 27, 28 and 29 were not attempted and are marked below.

---

## Challenge 21 — Windapsearch LDAP

Attacker: Kali terminal

```
git clone https://github.com/ropnop/windapsearch.git
cd windapsearch
sudo apt install -y python3-ldap
python3 windapsearch.py -d test.local --dc-ip 10.0.2.3 --groups
```

![C21 windapsearch](screenshots/section-c/C21_windapsearch.png)

Result: the tool tried an anonymous bind and got `Error retrieving the root DSE` and `Can't contact LDAP server`.

Interpretation: windapsearch is made for Active Directory. Metasploitable 2 has no domain controller or LDAP service, so groups like Domain Admins, Enterprise Admins and Schema Admins could not be listed. On a real AD domain this tool shows which users are in privileged groups.

Risk: none on this target. Mitigation for AD: block anonymous LDAP binds.

---

## Challenge 22 — Correlation Table

No command. This table joins usernames found by different tools.

| Source | Username | Group | Notes |
|---|---|---|---|
| SMB (enum4linux, C12) | root | root (Domain Group) | RID 1000 |
| SMB (enum4linux, C12) | msfadmin | - | RID 0xbb8, main admin account |
| SMB (enum4linux, C12) | user | - | Full name "just a user,111" |
| SMB (enum4linux, C12) | postgres | - | PostgreSQL administrator |
| SMB (enum4linux, C12) | service | - | Normal account |
| SMB RID cycling (C12) | Administrator | Domain Admins | RID 500 |
| SMTP VRFY (C7) | root | - | Reply 252, user exists |
| SMTP VRFY (C7) | msfadmin | - | Reply 252, user exists |
| LDAP practice server (C6) | boyle | - | Anonymous bind, email and phone leaked |
| LDAP practice server (C6) | pasteur | - | Anonymous bind, email and phone leaked |

Three sources were merged: SMB, SMTP and LDAP. The accounts root and msfadmin show up in both SMB and SMTP, so they are confirmed as real users and are the best targets for password attacks.

---

## Challenge 23 — DNS Cache Snooping

Attacker: Kali terminal. DNS server: Metasploitable BIND at `10.0.2.3`.

Step 1, ask without recursion before anyone looked it up:

```
dig google.com @10.0.2.3 +norecurse
```

![C23 before](screenshots/section-c/C23_1_norecurse_google_before.png)

Step 2, a random name for comparison:

```
dig randomname12345.com @10.0.2.3 +norecurse
```

![C23 random](screenshots/section-c/C23_2_norecurse_random.png)

Step 3, a normal lookup (like a user visiting the site):

```
dig google.com @10.0.2.3
```

![C23 recursive](screenshots/section-c/C23_3_recursive_google.png)

Step 4, ask again without recursion:

```
dig google.com @10.0.2.3 +norecurse
```

![C23 after](screenshots/section-c/C23_4_norecurse_google_after.png)

Result:

| Step | Answers | TTL | Query time | Meaning |
|---|---|---|---|---|
| 1. google.com +norecurse | 0 | - | 0 ms | Not cached |
| 2. randomname12345.com +norecurse | 0 | - | 0 ms | Not cached |
| 3. google.com normal | 6 | 300 | 275 ms | Server asked the internet and saved it |
| 4. google.com +norecurse | 6 | 280 | 0 ms | Cached |

Snooping logic: `+norecurse` tells the DNS server to answer only from its own cache and not go to the internet. If it returns an IP, someone on that network looked up the name recently. If it returns no answer, the name was not cached. In step 4 the TTL went down from 300 to 280, which shows the record had been sitting in the cache for 20 seconds, and the answer came back in 0 ms. An attacker can use this to learn which sites (banks, webmail) people on a network visit, without touching their PCs.

Risk: leaks browsing habits. Mitigation: do not allow recursion or cache queries from untrusted clients (`allow-recursion` and `allow-query-cache` in BIND).

---

## Challenge 24 — Wireshark OS Detection

Not attempted.

---

## Challenge 25 — IKE Scan VPN Fingerprinting

Not attempted.

---

## Challenge 26 — Full Enumeration Profile

| No | Section | Finding | Evidence |
|---|---|---|---|
| 1 | Open ports | 18 in top 100, 23 in top 1000 | C2, C16 |
| 2 | OS fingerprint | Linux 2.6.9 - 2.6.33 (97%), TTL 64 | C5, C17 |
| 3 | Service versions | vsftpd 2.3.4, OpenSSH 4.7p1, Apache 2.2.8, Samba 3.0.20, BIND 9.4.2, MySQL 5.0.51a | C9, C11, C16 |
| 4 | SMB users and shares | 35 users by null session, open tmp share | C12 |
| 5 | DNS architecture | BIND 9.4.2 allows zone transfer and cache snooping | C15, C23 |
| 6 | LDAP users and groups | No LDAP on victim, practice server leaked 21 entries | C6, C21 |
| 7 | NFS exports | `/` exported to everyone | C13 |
| 8 | SNMP info | SNMP closed, nothing leaked | C4, C14 |
| 9 | NTP topology | NTP closed, nothing leaked | C8 |
| 10 | RPC services | portmapper, nfs, mountd, nlockmgr, status | C19 |

---

## Challenge 27 — IPv6 Discovery

Not attempted. The victim's IPv6 link-local address `fe80::a00:27ff:fe7d:f8af` was noted during setup (see [00-setup.md](00-setup.md)).

---

## Challenge 28 — NTP Trace

Not attempted. NTP is not running on the victim (see Challenge 8).

---

## Challenge 29 — SMTP Enumeration via Nmap

Not attempted. SMTP users were enumerated manually with VRFY in Challenge 7.

---

## Challenge 30 — Final CTF Enumeration

| No | Category | Result | Evidence |
|---|---|---|---|
| 1 | OS is Linux (Ubuntu/Debian) | Found | C5, C17 |
| 2 | Dozens of open ports | Found (23) | C2, C16 |
| 3 | SMB guest / null login allowed | Found | C12 |
| 4 | SNMP public string works | Not found (closed) | C4, C14 |
| 5 | DNS zone transfer enabled | Found | C15 |
| 6 | LDAP anonymous bind allowed | Found on practice server only | C6 |
| 7 | NFS export | Found (`/` to everyone) | C13 |
| 8 | SMTP VRFY shows valid users | Found | C7 |
| 9 | IKE scan shows PSK | Not attempted | - |
| 10 | IPv6 address responding | Address found, not scanned | Setup |
| 11 | NTP pointing upstream | Not found (closed) | C8 |
| 12 | Anonymous FTP and old FTP version | Found | C9, C10 |
| 13 | RPC services exposed | Found | C19 |

Score: 8 found, 2 partly found (LDAP, IPv6), 2 not found because the service is off (SNMP, NTP) and 1 not attempted (IKE).
