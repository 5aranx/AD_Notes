---
note_id: AD-T-35
title: "ShadowCoerce"
type: tool
impact_tier: tool
canvas_node_id: f764a2602a6b
tags: [active-directory, tool]
---

# ShadowCoerce

**Category:** `Coercion`  |  **Platform:** `Python (Linux)`  |  **Repository:** [ShutdownRepo/ShadowCoerce](https://github.com/ShutdownRepo/ShadowCoerce)

---

### Overview & Assessment Role
MS-FSRVP coercion. Alternate coercion method.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Coerced authentication to NTLM relay]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DFSCoerce]], [[Coercer]], [[PetitPotam]], [[mitm6]]
- **Visual Map:** [[AD.canvas]]
