---
note_id: AD-T-49
title: "krbrelayx"
type: tool
impact_tier: tool
canvas_node_id: 85d30b7d11d5
tags: [active-directory, tool]
---

# krbrelayx

**Category:** `Kerberos`  |  **Platform:** `C# / Python / C++`  |  **Repository:** [dirkjanm/krbrelayx](https://github.com/dirkjanm/krbrelayx)

---

### Overview & Assessment Role
Kerberos/relay helper (`addspn.py`, `dnstool.py`, `printerbug.py`). SPN/DNS manipulation and RPRN coercion.

### Key Commands & Flags
```text
addspn.py
dnstool.py
printerbug.py
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Unconstrained delegation abuse]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[kekeo]], [[minikerberos]], [[Rubeus]]
- **Visual Map:** [[AD.canvas]]
