# Enterprise Network & Security HomeLab

A segmented enterprise network built in **GNS3**, combining **network engineering**
(VLANs, routing, next-generation firewall) with a **hands-on security lab**
(Active Directory, AD CS / PKI, attack → detect → harden). The project crosses the
three domains a modern infrastructure engineer works in: **networking, systems and
cybersecurity**.

> Built and documented as a personal learning lab. Everything runs in an **isolated**
> environment on a single workstation — not connected to any production network.
> All offensive techniques are for education and defensive research only, and **no
> exploit code or payloads are published** in this repository.

---

## 1. What makes this lab different

Most HomeLabs are either *pure GNS3* (routers/switches only) or *pure virtual-machine*
(a few Windows VMs on a flat network). This one is a **hybrid**: an emulated,
VLAN-segmented network in GNS3 is **bridged to real Windows Server virtual machines**
(Active Directory + Certificate Authority) through a **firewalled zone**, so that
AD traffic is actually forced across a next-gen firewall — exactly like a real
corporate design.

```
        Internet
           │
   ┌───────────────┐
   │   NAT / PAT    │   edge: Cisco IOSv (R1)  —  10.99.99.0/30
   └───────────────┘
           │
   ┌───────────────┐
   │   FortiGate    │   FGT-EDGE — inter-zone firewall (default deny + log)
   └───────────────┘
      │        │
  (trunk 802.1Q)│ port3 (SERVERS)
      │        │
 ┌─────────┐   │   ┌──────────────────── VMware (real VMs) ──────────────────┐
 │ Core L2 │   └──▶│  GNS3 Cloud ─ host-only vSwitch ─ AD DS (DC) + AD CS (CA) │
 │  switch │       └──────────────────────────────────────────────────────────┘
 └─────────┘
   │  │  │
 VLAN10 VLAN20 VLAN30
 USERS  ADMIN  RED-TEAM
```

## 2. Objectives

- Design a realistic, **segmented** corporate network (defense in depth).
- Force every inter-zone flow through a **next-gen firewall** (east-west + north-south).
- Integrate a real **Windows Active Directory + AD CS (PKI)** environment behind the firewall.
- Run a structured **attack → detect → harden** cycle on each security domain.
- Produce clean, reusable **device configurations** and documentation.

## 3. Lab platform

| Component | Role | Notes |
|-----------|------|-------|
| Host workstation | Intel i7, 16 GB RAM | Windows 11 |
| VMware Workstation | Hypervisor | runs the GNS3 VM + Windows/Kali VMs |
| GNS3 2.2.61 (+ GNS3 VM) | Network emulation | KVM/QEMU acceleration |
| FortiGate 7.0 (VM) | Perimeter / inter-zone firewall | VDOM mode |
| Cisco IOSv 15.6(2)T | Edge / WAN router — PAT to Internet | R1 — Cisco CLI practice |
| GNS3 Ethernet switch | VLAN access + 802.1Q trunk | pure L2 core |
| Windows Server (AD DS) | Domain Controller + DNS | real VM, bridged into the lab |
| Windows Server (AD CS) | Enterprise CA (PKI) | real VM, bridged into the lab |
| Kali Linux | Red-team workstation | isolated VLAN |

## 4. IP addressing plan

| Zone | VLAN | Subnet | Gateway | Key hosts |
|------|------|--------|---------|-----------|
| USERS | 10 | 192.168.10.0/24 | 192.168.10.1 | PC1 .11, PC2 .12 |
| ADMIN | 20 | 192.168.20.0/24 | 192.168.20.1 | Admin WS .11 |
| RED-TEAM | 30 | 192.168.30.0/24 | 192.168.30.1 | Kali .10 |
| SERVERS | — | 10.10.50.0/24 | 10.10.50.1 (FortiGate port3) | AD DS .10, AD CS .11 |
| WAN (R1 ↔ FGT) | — | 10.99.99.0/30 | R1 .1 / FGT .2 | Cisco edge, PAT to Internet |
| Lab management | — | 10.10.10.0/24 | 10.10.10.254 | GNS3 VM (out-of-band) |

The VLAN gateways live on the **FortiGate** (router-on-a-stick via 802.1Q
sub-interfaces on `port1`). The core switch stays pure L2, so **all inter-VLAN
traffic is firewalled**. The SERVERS zone is a dedicated host-only vSwitch bridged
into the topology with a GNS3 **Cloud** node on FortiGate `port3`.

## 5. Firewall policy model

Default action between zones is **deny all + log**. Only the flows a real enterprise
needs are opened explicitly:

| From \ To | SERVERS | INTERNET | other VLANs |
|-----------|---------|----------|-------------|
| USERS | allow (AD: DNS/Kerberos/LDAP/SMB/HTTP) — no NAT | allow (HTTP/HTTPS/DNS, NAT) | deny |
| ADMIN | allow (mgmt: RDP/WinRM/ICMP) | allow (NAT) | deny |
| SERVERS | — | allow (updates, NAT) | deny |
| RED-TEAM | deny (opened per exercise) | deny | deny |

`USERS → SERVERS` runs with **NAT disabled** on purpose, so the Domain Controller
sees the real client IP (required for Kerberos / AD). Full CLI in
[`configs/fortigate.conf`](configs/fortigate.conf).

## 6. Device configurations

| File | Device |
|------|--------|
| [`configs/fortigate.conf`](configs/fortigate.conf) | FortiGate 7.0 — interfaces, VLANs, SERVERS zone, policies, NAT |
| [`configs/r1_edge_router.cfg`](configs/r1_edge_router.cfg) | Cisco IOSv edge router R1 (PAT to Internet) |
| [`configs/msl1_core_switch.cfg`](configs/msl1_core_switch.cfg) | L2 switch reference (VLAN/trunk) |
| [`configs/endpoints.md`](configs/endpoints.md) | Endpoint addressing (hosts, servers) |

## 7. Security lab (attack → detect → harden)

Each domain is tested in three steps: run the technique, find where it is **detected**
(firewall logs, Windows events, IDS), then **harden** and re-test.

| Domain | Focus | Reference |
|--------|-------|-----------|
| Reconnaissance | host / port / service discovery | [security/attack-matrix.md](security/attack-matrix.md) |
| Layer 2 | ARP spoofing, MAC flooding, VLAN hopping | same |
| DoS (lab only) | SYN / UDP / slow-HTTP | same |
| Web (OWASP) | SQLi, XSS, command injection, auth bypass | same |
| Active Directory | Kerberoasting, AS-REP roasting, NTLM relay | same |
| AD CS (PKI) | certificate-template escalation (ESC paths) | [security/adcs-hardening.md](security/adcs-hardening.md) |

Detection & logging design: [security/detection-logging.md](security/detection-logging.md).
This repo documents **defensive** outcomes (what to log, what to harden); it does not
ship attack payloads.

## 8. Status / roadmap

- [x] Segmented VLAN network + Cisco edge router (PAT to Internet)
- [x] FortiGate router-on-a-stick, default-deny policy model
- [x] Dedicated SERVERS zone bridged to real Windows VMs (GNS3 Cloud + host-only vSwitch)
- [x] FortiGate `USERS → SERVERS` (no-NAT) and `SERVERS → Internet` policies
- [x] Connectivity + segmentation verified (same-VLAN OK, Internet OK, inter-VLAN blocked)
- [ ] AD DS / AD CS final addressing + domain services on the SERVERS subnet
- [ ] Attack → detect → harden runs with evidence (logs + screenshots)
- [ ] DMZ web server (DVWA / Juice Shop) as an OWASP target
- [ ] Central logging (syslog / Wazuh) and dashboards

## 9. Skills demonstrated

- **Networking:** VLANs, 802.1Q trunking, inter-VLAN routing, router-on-a-stick, PAT/NAT, Cisco IOS CLI.
- **Firewalling:** FortiGate zones, policy matrix, default-deny, east-west segmentation, logging.
- **Systems:** Windows Server, Active Directory, DNS, AD CS / PKI, VMware virtualization.
- **Security:** segmentation design, attack-surface reduction, detection engineering, hardening.
- **Tooling:** GNS3, QEMU/KVM, VMware Workstation, Kali Linux.

## 10. Disclaimer

This lab runs in an **isolated** environment on a personal machine, not connected to
any production or corporate network. All offensive techniques are executed only against
lab systems the author owns, for learning and defensive research. No exploit code or
payloads are published in this repository.
