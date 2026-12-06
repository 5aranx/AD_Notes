---
note_id: AD-M1
title: "M1: Target Attack Map"
type: milestone
impact_tier: milestone
canvas_node_id: 5f4ad221b71d
tags: [active-directory, milestone]
aliases: ["M1: Target Attack Map"]
---

# M1: Target Attack Map

**Gained:** Full AD Topology

Enumerated users, ACLs, ADCS templates, LAPS/gMSA, sessions, and trusts.

### Entry Prerequisites
- Completed initial network and directory discovery from [[M0 - Start State]].
- Collected directory graph data (BloodHound JSON/zip), AD CS templates, trust topology, and readable attribute/share listings.

### Verification & Readiness Checks
- Verify BloodHound graph import completeness (users, computers, groups, ACLs, sessions, trusts).
- Cross-check `ms-DS-MachineAccountQuota`, password policy (`minPwdLength`, `lockoutThreshold`), and AD CS enrollment endpoints.
- Confirm which hosts have SMB signing disabled (relay candidates) or open WinRM/RDP.

### Decision Paths
- **No credentials yet:** Pivot to coercion/relay paths, password spraying, or AS-REP roasting against enumerated users.
- **Valid low-privilege user available:** Prioritize Kerberoasting, readable LAPS/gMSA/GPP secrets, or direct ACL/ADCS escalation paths.

### Exit Criteria
- Ranked list of high-value attack paths (shortest path to Tier-0, vulnerable AD CS templates, delegation targets, or readable secrets).
- Owned-principal inventory updated.

### OPSEC & Telemetry Considerations
High-volume LDAP queries and BloodHound `All` collection generate directory read telemetry (Event 4662 / SAMR queries). Prefer `DCOnly` or targeted queries where stealth is required.

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[BloodHound graph collection]] *(attack graph)*, [[LAPS - gMSA readable-password discovery]] *(cleartext creds)*, [[ADCS template & CA enumeration]] *(vuln templates)*, [[Domain & forest trust mapping]] *(trust map)*
- **Downstream / Next Steps:** [[Coerced authentication to NTLM relay]] *(unauth coerce)*, [[Password spraying]] *(user list)*, [[AS-REP roasting]] *(no pre-auth)*, [[Kerberoasting]] *(SPN users)*
- **Visual Map:** [[AD.canvas]]
