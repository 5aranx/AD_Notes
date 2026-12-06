---
note_id: AD-T-40
title: "kerbrute"
type: tool
impact_tier: tool
canvas_node_id: 6b623780be67
tags: [active-directory, tool]
---

# kerbrute

**Category:** `Initial Access`  |  **Platform:** `Python / C# / Go`  |  **Repository:** [ropnop/kerbrute](https://github.com/ropnop/kerbrute)

---

### Overview & Assessment Role
Kerberos-based user enumeration/spraying without 4625.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Password spraying]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Inveigh]], [[Responder]]
- **Visual Map:** [[AD.canvas]]
