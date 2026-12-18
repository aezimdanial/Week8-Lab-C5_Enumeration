# Setup — Attacker and Victim Machines

[Back to README](README.md)

## Architecture

| Machine | Role | IP Address | OS |
|---|---|---|---|
| Metasploitable 2 | Victim | `10.0.2.3` | Linux 2.6.24 (Ubuntu 8.04) |
| Windows 10 | Windows attacker | `10.0.2.4` | Windows 10 (build 18363) |
| Kali Linux | Linux attacker | `10.0.2.5` | Kali Rolling |

Two attacker machines are used because some tools work better on Windows (nbtstat, ftp, Zenmap) and others are only on Linux (dig, enum4linux, snmpwalk, showmount, rpcinfo).

## Networking

All three VMs use one adapter set to VirtualBox NAT Network (`NatNetwork`, `10.0.2.0/24`) with DHCP on. Plain NAT was not used because it puts each VM alone, so the attackers could not reach the victim. NAT Network lets the VMs see each other and still gives Kali internet for installing tools and the public DNS tests.

## IP Verification

### Metasploitable 2 — `ifconfig`

eth0 got `10.0.2.3`. The IPv6 link-local address `fe80::a00:27ff:fe7d:f8af` is also noted here.

![Metasploitable IP](screenshots/setup/metasploitable_ip.png)

### Kali Linux — `ip a`

eth0 got `10.0.2.5`.

![Kali IP](screenshots/setup/kali_ip.png)

### Windows 10 — `ipconfig`

Ethernet adapter got `10.0.2.4`.

![Windows IP](screenshots/setup/win10_ip.png)

### Connection test from Kali

Ping to the victim works and a quick Nmap scan shows the MAC `08:00:27:7D:F8:AF`, which matches Metasploitable eth0. This confirms `10.0.2.3` is the victim.

![Kali ping and nmap](screenshots/setup/kali_ping_nmap.png)

## Tools installed

On Kali:

```bash
sudo apt update
sudo apt install -y snmp ldap-utils ntpsec finger enum4linux nfs-common rpcbind dnsrecon ike-scan
```

On Windows 10, Nmap and Zenmap were installed using the official Nmap installer (with Npcap). Zenmap was run as Administrator so that OS detection and UDP scans work.
