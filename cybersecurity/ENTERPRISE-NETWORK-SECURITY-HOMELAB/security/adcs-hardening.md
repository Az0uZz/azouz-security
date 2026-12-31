# AD CS hardening (ESC1 - ESC17)

Defensive catalogue of the Active Directory Certificate Services escalation
paths and how to close them. No exploitation steps are included.

## Context (why this matters in 2026)
- The community ESC catalogue has grown to ESC1-ESC17; ESC17 was published in
  January 2026 and had no dedicated Microsoft patch at release.
- Since the February 2025 Windows updates, patched domain controllers move to
  Full Enforcement for certificate mapping (KB5014754): certificates with a weak
  mapping are rejected. Record your DC patch level in any report, because it
  changes which paths are still viable.
- Open-source auditing tools (e.g. Certipy, Locksmith, PSPKIAudit) can find most
  template/CA misconfigurations; a few (such as ESC5 ACL issues) need BloodHound
  or manual ADSI/PowerShell review.

## Root-cause groups and fixes
| Group | ESC | Root cause | Fix (summary) |
|-------|-----|-----------|---------------|
| Template | ESC1 | Enrollee-supplied SAN + auth EKU + broad enroll | Remove enrollee-supplied subject; restrict enrollment |
| Template | ESC2 | Any-Purpose / no EKU | Set specific EKUs; restrict |
| Template | ESC3 | Enrollment Agent EKU exposed | Restrict request-agent templates |
| Template | ESC4 | Writable template ACL | Remove write rights for low-priv principals |
| ACL | ESC5 | Weak ACLs on PKI objects (NTAuth, AIA, CDP) | Tighten ACLs; audit with BloodHound |
| CA | ESC6 | EDITF_ATTRIBUTESUBJECTALTNAME2 | Disable flag; restart CA |
| CA | ESC7 | Dangerous CA rights (ManageCA/Certs) | Restrict CA role assignments |
| Relay | ESC8 | NTLM relay to web enrollment | Disable/limit web enrollment; EPA; SMB signing |
| Mapping | ESC9/10 | No/weak SID mapping | Enforce strong mapping (KB5014754) |
| Relay | ESC11 | NTLM relay to CA RPC | Enforce RPC packet privacy |
| Hardware | ESC12 | CA key on YubiHSM mis-set | Protect HSM access |
| Groups | ESC13/14 | Issuance policy / weak group mapping | Review OID-to-group links & mappings |
| Template | ESC15 | Application Policies abuse (v1 templates) | Upgrade/clone templates to v2 |
| CA | ESC16 | Security extension disabled on CA | Keep SID security extension enabled |
| Template | ESC17 | Enrollee-supplied subject on server-auth template | Remove enrollee-supplied subject |

## Monitoring (minimum)
- CA: Event ID 4886 (request received), 4887 (certificate issued).
- DC: 4768/4769 (Kerberos), 4624/4625 (logon), strong-mapping warning events.
- Alert on certificate requests where the subject/SAN differs from the requester.

## Baseline checklist
- [ ] Inventory every certificate template and its enrollment rights.
- [ ] Remove "enrollee supplies subject" unless strictly required.
- [ ] Set precise EKUs; no Any-Purpose on broadly enrollable templates.
- [ ] Disable EDITF_ATTRIBUTESUBJECTALTNAME2 on the CA.
- [ ] Restrict ManageCA / ManageCertificates roles.
- [ ] Enforce strong certificate mapping (KB5014754 Full Enforcement).
- [ ] Limit or disable web enrollment; enable EPA and SMB signing.
- [ ] Enable CA auditing and forward 4886/4887 to central logging.
