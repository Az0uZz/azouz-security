# Cybersecurity Writeups

Personal writeups, lab notes and hands-on security projects — offensive techniques explained alongside the detection and hardening that stop them.

Everything here is produced in **isolated lab environments** or on platforms that explicitly authorize testing (CTFs, training labs). Nothing targets real systems, and no real credentials, hashes or private infrastructure appear in these pages.

## Index

| Writeup | Topic | Focus |
|---------|-------|-------|
| [ADCS-ESC1-ESC8-LAB](./ADCS-ESC1-ESC8-LAB/) | Active Directory Certificate Services | ESC1 & ESC8 exploitation, detection & hardening |
| [DVWA-REDTEAM-BLUETEAM](./DVWA-REDTEAM-BLUETEAM/) | Web pentest + forensics (DVWA) | Red Team (SQLi, RCE, SUID→root) → Blue Team (pcap forensics, hardening) |

## Structure

```
.
├── README.md
├── .gitignore
├── ADCS-ESC1-ESC8-LAB/      # one folder per writeup / lab
│   ├── README.md
│   └── images/
└── DVWA-REDTEAM-BLUETEAM/
    ├── README.md
    └── images/
```

Each writeup lives in its own folder with a `README.md`. Images and supporting files, when present, sit next to it.

## Disclaimer

All content is for **educational and defensive purposes**. The techniques are publicly documented and are shown here to help blue teams understand, detect and remediate them. Do not use any of this against systems you do not own or are not explicitly authorized to test.
