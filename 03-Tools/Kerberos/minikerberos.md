---
note_id: AD-T-50
title: "minikerberos"
type: tool
impact_tier: tool
canvas_node_id: e503bc7281b8
tags: [active-directory, tool]
---

# minikerberos

**Category:** `Kerberos`  |  **Platform:** `C# / Python / C++`  |  **Repository:** [skelsec/minikerberos](https://github.com/skelsec/minikerberos)

---

### Overview & Assessment Role
Python Kerberos library/CLI (AS-REQ/TGS, S4U). Custom scripting.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By
- General reference and validation across assessment phases.

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[kekeo]], [[krbrelayx]], [[Rubeus]]
- **Visual Map:** [[AD.canvas]]
