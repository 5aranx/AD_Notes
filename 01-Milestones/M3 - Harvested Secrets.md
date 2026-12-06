---
note_id: AD-M3
title: "M3: Harvested Secrets"
type: milestone
impact_tier: milestone
canvas_node_id: 75abf669383c
tags: [active-directory, milestone]
aliases: ["M3: Harvested Secrets"]
---

# M3: Harvested Secrets

**Gained:** NTLM / Kerberos / Creds

Extracted local credentials, tickets, DPAPI, or directory secrets.

### Entry Prerequisites
- Valid domain foothold or local administrative access on one or more endpoints from [[M2 - Domain Foothold]].

### Verification & Readiness Checks
- Catalogue all recovered material: NT hashes, AES-128/256 keys, Kerberos `.ccache`/`.kirbi` tickets, DPAPI blobs, and cleartext passwords.
- Check privilege level of each recovered credential (member server admin, service account, Tier-1/Tier-0 admin, or machine account).

### Decision Paths
- **Standard / Tier-1 credentials harvested:** Feed back into lateral movement or privilege escalation (ACLs, GPOs, delegation, AD CS).
- **Tier-0 credentials or sensitive tickets harvested:** Proceed directly to Domain Controller access and dominance verification.

### Exit Criteria
- Verified credential inventory mapped to target hosts and directory privileges, unlocking Phase 4 privilege escalation or Phase 5 lateral movement.

### OPSEC & Telemetry Considerations
LSASS dumps and credential vault reads trigger EDR/Sysmon alerts (Event 10 process access, Credential Guard blocks). Prefer ticket/DPAPI extraction or offline parsing of authorized backups where applicable.

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[Group Policy Preferences credential exposure]] *(SYSVOL pass)*, [[Timeroasting]] *(machine hash)*, [[dMSA Ouroboros credential extraction]] *(dMSA keys)*, [[NTDS.dit extraction]] *(all domain hashes)*
- **Downstream / Next Steps:** [[04 - Domain Privilege Escalation]] *(escalate privileges)*
- **Visual Map:** [[AD.canvas]]
