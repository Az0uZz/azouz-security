# Detection & logging design

## FortiGate
- `logtraffic all` on every policy + implicit-deny logging.
- Review: denied inter-zone flows, scan patterns, DoS anomalies.
- Optional: forward logs to a syslog collector.

## Windows (AD DS / AD CS)
| Event ID | Meaning |
|----------|---------|
| 4624 / 4625 | Logon success / failure |
| 4768 / 4769 | Kerberos TGT / service ticket (AS-REP / Kerberoasting signals) |
| 4886 / 4887 | AD CS certificate request / issuance |
| 4720 / 4728 | Account created / added to group |

## Optional later phases
- **Suricata** IDS sensor (ET Open rules) on a span/mirror or inline.
- **Wazuh** single-node for Windows + FortiGate log correlation
  (needs ~4 vCPU / 8 GB RAM; run it in its own session).

## Attack -> Detect -> Harden workflow
1. Snapshot all VMs.
2. Enable the `REDTEAM-LAB` policy; disconnect WAN.
3. Run one technique; capture firewall + Windows logs (the "before").
4. Apply the matching hardening.
5. Re-run; capture the "after". Document the difference.
6. Disable `REDTEAM-LAB`; revert snapshots as needed.
