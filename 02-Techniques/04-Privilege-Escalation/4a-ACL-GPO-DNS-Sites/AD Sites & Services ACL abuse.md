---
note_id: AD-4A-03
title: "AD Sites & Services ACL abuse"
type: technique
phase: privesc
mitre: [T1484.001]
impact_tier: standard
state_modifying: true
tools: [bloodhound, powerview, bloodyad]
canvas_node_id: fab36423b0b2
tags: [active-directory, technique, phase/privesc, mitre/T1484.001, state-modifying]
---

# AD Sites & Services ACL abuse

> [!warning] Operational Safety (State-Modifying)
> This technique modifies Active Directory state (ACLs, attributes, objects, or templates). Snapshot or record the original state before execution and restore it immediately after verification.

**MITRE:** `T1484.001`  |  **Phase:** `privesc`  |  **Tools:** `bloodhound`, `powerview`, `bloodyad`
> **Detection:** 5136 — directory object modified, on a Sites/Subnets/Site-Link container object.

---

### Affected object / attribute
**Sites container / site-link / subnet objects** in the Configuration partition.

### Concept (deep)
Write access lets an attacker **remap client subnets** to a site or alter **site links**, steering **DC locator** and replication behaviour — enabling auth redirection to an attacker-preferred DC or disrupting replication. **Emerging in the PR — document the exact edge once confirmed.**

### Detection
**5136** on `CN=Sites,CN=Configuration,DC=...`; baseline Site/subnet ACLs; restrict Sites write to Tier-0.

---

## Connections
- **Parent MOC:** [[04a - ACL, GPO, DNS & Sites Abuse]]
- **Tools Used:** [[BloodHound]], [[PowerSploit]], [[bloodyAD]]
- **Visual Map:** [[AD.canvas]]
