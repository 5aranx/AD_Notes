---
note_id: AD-3-02
title: "dMSA Ouroboros credential extraction"
type: technique
phase: cred
mitre: [T1003 (variant)]
impact_tier: standard
state_modifying: false
canvas_node_id: e9fdf1332dd1
tags: [active-directory, technique, phase/cred, mitre/T1003 (variant)]
---

# dMSA Ouroboros credential extraction

**MITRE:** `T1003 (variant)`  |  **Phase:** `cred`
> **Detection:** Directory-service access to dMSA attributes.

---

### Affected object / attribute
**dMSA object** (`msDS-ManagedPassword`, key material) — Server 2025.

### Concept (deep)
A dMSA with **write rights on its own object** allows an attacker who controls it to **rewrite its key material** and extract credentials, or escalate via the dMSA’s privileges — a self-referential (“Ouroboros”) loop. **Emerging — verify against current research.**

### Detection
**5136** on dMSA objects modifying key material; dMSA created by non-tier-0 principals.

---

## Connections
- **Parent MOC:** [[03 - Credential Access]]
- **Upstream / Prerequisites:** [[Kerberos ticket extraction]] *(delegation)*
- **Downstream / Next Steps:** [[M3 - Harvested Secrets]] *(dMSA keys)*
- **Visual Map:** [[AD.canvas]]
