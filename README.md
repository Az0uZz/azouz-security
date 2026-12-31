# Azouz: IT & Security Notes

I write down what I break, what I repair and what I learn. Two parts: **cybersecurity labs**, and **real PC troubleshooting** documented step by step, dead ends included.

## 🛡️ [Cybersecurity](./cybersecurity/)

| Writeup | Topic | Focus |
|---------|-------|-------|
| [ADCS-ESC1-ESC8-LAB](./cybersecurity/ADCS-ESC1-ESC8-LAB/) | Active Directory Certificate Services | ESC1 & ESC8 exploitation, detection & hardening |
| [DVWA-REDTEAM-BLUETEAM](./cybersecurity/DVWA-REDTEAM-BLUETEAM/) | Web pentest + forensics (DVWA) | Red Team (SQLi, RCE, SUID→root) → Blue Team (pcap forensics, hardening) |
| [ENTERPRISE-NETWORK-SECURITY-HOMELAB](./cybersecurity/ENTERPRISE-NETWORK-SECURITY-HOMELAB/) | GNS3 network + FortiGate + AD / AD CS | Segmented enterprise lab: VLANs, NGFW policy matrix, real AD bridged behind the firewall, attack→detect→harden |

## 🔧 [Troubleshooting](./troubleshooting/)

| Case | Error | Fix |
|------|-------|-----|
| [Windows stuck on Automatic Repair](./troubleshooting/windows-boot-acpi-sys-missing/) | `ACPI.sys` missing, `0xc000000f` | Driver restored from `WinSxS`, no reinstall |

## Structure

```
.
├── cybersecurity/          # one folder per lab
│   ├── ADCS-ESC1-ESC8-LAB/
│   ├── DVWA-REDTEAM-BLUETEAM/
│   └── ENTERPRISE-NETWORK-SECURITY-HOMELAB/
└── troubleshooting/        # one folder per case
    ├── TEMPLATE.md
    └── windows-boot-acpi-sys-missing/
```

Each folder has its own `README.md`, with its screenshots in `images/`.

## Disclaimer

All content is for **educational and defensive purposes**. The security labs run in **isolated environments** or on platforms that explicitly authorize testing, and no real credentials or private infrastructure appear in these pages. Do not use any of this against systems you do not own or are not explicitly authorized to test.
