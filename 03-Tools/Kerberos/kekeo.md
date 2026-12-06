---
note_id: AD-T-48
title: "kekeo"
type: tool
impact_tier: tool
canvas_node_id: 32d1e08d2678
tags: [active-directory, tool]
---

# kekeo

**Category:** `Kerberos`  |  **Platform:** `C# / Python / C++`  |  **Repository:** [gentilkiwi/kekeo](https://github.com/gentilkiwi/kekeo)

---

### Overview & Assessment Role
Kerberos tooling (TGT/TGS, S4U, trust tickets). Legacy; Rubeus/Impacket preferred.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Kerberos ticket extraction]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[krbrelayx]], [[minikerberos]], [[Rubeus]]
- **Visual Map:** [[AD.canvas]]
