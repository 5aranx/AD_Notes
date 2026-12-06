---
note_id: AD-P4B
title: "4b. Delegation, Kerberos & Machine Quota"
type: phase_moc
phase: privesc
tags: [active-directory, phase-moc, phase/privesc]
---

# 4b. Delegation, Kerberos & Machine Quota

Privilege escalation via MachineAccountQuota, Unconstrained/Constrained/Resource-Based Constrained Delegation, noPac, and Shadow Credentials.

## Techniques
- [[MachineAccountQuota abuse]] (`AD-4B-01`)
- [[Resource-Based Constrained Delegation (RBCD)]] (`AD-4B-02`)
- [[Unconstrained delegation abuse]] (`AD-4B-03`)
- [[noPac (sAMAccountName spoofing)]] (`AD-4B-04`) `(Tier-0)`
- [[Constrained delegation abuse (S4U2Self - S4U2Proxy)]] (`AD-4B-05`)
- [[Shadow Credentials attack]] (`AD-4B-06`)

---
## Connections
- **Parent MOC:** [[04 - Domain Privilege Escalation]]
- **Downstream Milestone:** [[M4 - Tier-0 - Domain Admin]]
- **Visual Map:** [[AD.canvas]]
