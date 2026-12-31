# Attack -> Detect -> Harden matrix

Defensive reference. No exploit code or payloads are included. For each
technique: where it is detected in this lab, and how it is mitigated.

> All testing is done only inside the isolated lab. During attack runs the
> `REDTEAM-LAB` firewall policy is enabled, then disabled again afterwards.
> The WAN/NAT uplink is disconnected so nothing leaves the lab.

## 1. Reconnaissance
| Technique | Lab target | Detection | Hardening |
|-----------|-----------|-----------|-----------|
| Host discovery / ping sweep | all zones | FortiGate traffic log: many flows from one source | Deny inter-zone by default; log |
| Port / service / version scan | SERVERS, DMZ | IDS signature; log spike | Minimal exposed services; firewall default-deny |

## 2. Layer 2
| Technique | Lab target | Detection | Hardening |
|-----------|-----------|-----------|-----------|
| ARP spoofing / MITM | USERS VLAN | Dynamic ARP Inspection drops + logs | DAI + DHCP snooping (see switch config) |
| MAC flooding | access switch | Port-security violation counter | `switchport port-security` |
| VLAN hopping | trunk | Unexpected tagged frames | Dedicated unused native VLAN; no DTP; prune trunk |
| DHCP starvation / rogue DHCP | USERS VLAN | DHCP snooping events | DHCP snooping, trust only uplink |

## 3. Denial of Service (lab only)
| Technique | Lab target | Detection | Hardening |
|-----------|-----------|-----------|-----------|
| SYN flood | DMZ web | Session table spike in FortiGate | DoS policy (anomaly) thresholds |
| UDP / ICMP flood | DMZ / FGT | Interface throughput anomaly | Rate limiting / DoS policy |
| Slow-HTTP | web app | Many half-open HTTP sessions | Reverse-proxy timeouts, WAF |

## 4. Web application (OWASP)
| Technique | Lab target | Detection | Hardening |
|-----------|-----------|-----------|-----------|
| SQL injection | DVWA / Juice Shop | WAF/IDS alert; app logs | Parameterized queries; WAF |
| Cross-site scripting (XSS) | Juice Shop | WAF alert; CSP violations | Output encoding; CSP |
| Command injection | DVWA | IDS; outbound anomaly | Input validation; least privilege |
| Broken auth / brute force | both | Repeated 401/403 in logs | Lockout, MFA, rate limiting |

## 5. Active Directory
| Technique | Lab target | Detection | Hardening |
|-----------|-----------|-----------|-----------|
| Kerberoasting | AD DS | Event 4769 (RC4 ticket requests) | Strong SPN account passwords; AES; gMSA |
| AS-REP roasting | AD DS | Event 4768 (no pre-auth) | Require Kerberos pre-authentication |
| NTLM relay | DC / CA | SMB signing failures; relay patterns | SMB signing, EPA, disable NTLM where possible |
| AD CS escalation (ESC) | AD CS | Events 4886/4887 | See `adcs-hardening.md` |

## Detection sources used in this lab
- FortiGate traffic + event logs (and implicit-deny logging).
- Windows Security event log on DC and CA.
- Optional network IDS (Suricata) and central logging (Wazuh) as a later phase.
