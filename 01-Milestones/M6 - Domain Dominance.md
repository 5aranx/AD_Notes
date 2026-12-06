---
note_id: AD-M6
title: "M6: Domain Dominance"
type: milestone
impact_tier: tier-0
canvas_node_id: 471f2dad89ae
tags: [active-directory, milestone, tier-0]
aliases: ["M6: Domain Dominance"]
---

# M6: Domain Dominance

**Gained:** Persistent Forest Control

`krbtgt` / CA keys extracted; Golden/Diamond tickets & backdoors active.

### Entry Prerequisites
- Domain Controller execution or replication privileges achieved in [[M4 - Tier-0 - Domain Admin]] / [[M5 - Multi-Host - DC Access]].

### Verification & Readiness Checks
- Verify `krbtgt` NT + AES-256 keys, CA private key custody, or replication/SDProp persistence proof (strictly within authorized scope).
- Confirm integrity of domain state and ensure all temporary test objects/backdoors are cleaned up.

### Decision Paths
- **Single-forest scope complete:** Conclude assessment and transition to remediation/detection verification.
- **Multi-forest or hybrid Entra ID in scope:** Pivot to Phase 7 using extracted trust keys or Entra Connect / PRT material.

### Exit Criteria
- Full forest dominance verified and documented with concrete defensive recommendations (double `krbtgt` rotation, CA key protection, Tier-0 isolation).

### OPSEC & Telemetry Considerations
High-risk persistence techniques (Skeleton Key, DCShadow, AdminSDHolder, SID History) alter critical DC memory or directory ACLs. Only demonstrate with explicit authorization and remove/restore immediately.

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[Golden ticket]] *(forged TGT)*, [[Diamond ticket]] *(PAC-clean TGT)*, [[Silver ticket]] *(forged TGS)*, [[Golden certificate (CA key theft)]] *(CA key theft)*, [[AD CS ESC12 (CA signing-key exposure)]] *(YubiHSM/CA)*
- **Downstream / Next Steps:** [[Inter-forest trust-ticket abuse]] *(trust key)*, [[Entra Connect credential extraction]] *(MSOL_ acct)*
- **Visual Map:** [[AD.canvas]]
