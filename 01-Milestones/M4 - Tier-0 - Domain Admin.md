---
note_id: AD-M4
title: "M4: Tier-0 / Domain Admin"
type: milestone
impact_tier: milestone
canvas_node_id: 3c1510106b6f
tags: [active-directory, milestone]
aliases: ["M4: Tier-0 / Domain Admin"]
---

# M4: Tier-0 / Domain Admin

**Gained:** Elevated Privileges

Privileged control via ACL/GPO, Delegation, or AD CS ESCs.

### Entry Prerequisites
- Exploitable escalation path executed via Phase 4a (ACL/GPO/DNS/Sites), Phase 4b (Delegation/Kerberos/MAQ), or Phase 4c (AD CS ESC1–ESC17).

### Verification & Readiness Checks
- Verify Domain Admins / Enterprise Admins membership, DCSync replication rights, or valid Tier-0 Kerberos TGT/certificate.
- Confirm administrative reachability to primary Domain Controllers.

### Decision Paths
- **Need to reach additional servers or DCs:** Proceed to Phase 5 lateral movement using Pass-the-Hash, Overpass-the-Hash, or Pass-the-Ticket.
- **Direct DC access / DCSync capability achieved:** Proceed to Phase 6 persistence/dominance validation or Phase 7 cross-forest/cloud pivots.

### Exit Criteria
- Demonstrable Tier-0 equivalence (DA/EA or DCSync rights) with exact escalation edge and cleanup status documented.

### OPSEC & Telemetry Considerations
If state-modifying techniques (ESC4, ESC7, RBCD, Shadow Credentials, GPO, ACL edits) were used to reach M4, revert temporary changes immediately after proof-of-concept verification.

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[04 - Domain Privilege Escalation]] *(Tier-0 / DA)*
- **Downstream / Next Steps:** [[Pass-the-hash]] *(NT hash)*, [[Overpass-the-hash]] *(AES key)*, [[Pass-the-ticket]] *(TGT/TGS)*
- **Visual Map:** [[AD.canvas]]
