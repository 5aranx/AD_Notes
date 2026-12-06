---
note_id: AD-T-01
title: "DFSCoerce"
type: tool
impact_tier: tool
canvas_node_id: 03dcd04f26de
tags: [active-directory, tool]
---

# DFSCoerce

**Category:** `Coercion`  |  **Platform:** `Python (Linux)`  |  **Repository:** [Wh0amI123/DFSCoerce](https://github.com/Wh0amI123/DFSCoerce)

---

### Overview & Assessment Role
MS-DFSNM coercion. Alternate when EFSR/RPRN are patched.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Coerced authentication to NTLM relay]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Coercer]], [[PetitPotam]], [[mitm6]], [[ShadowCoerce]]
- **Visual Map:** [[AD.canvas]]
