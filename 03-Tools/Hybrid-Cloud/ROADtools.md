---
note_id: AD-T-46
title: "ROADtools"
type: tool
impact_tier: tool
canvas_node_id: a45797504f89
tags: [active-directory, tool]
---

# ROADtools

**Category:** `Hybrid / Cloud`  |  **Platform:** `PowerShell / Python`  |  **Repository:** [dirkjanm/ROADtools](https://github.com/dirkjanm/ROADtools)

---

### Overview & Assessment Role
`roadrecon`/`roadtx` for Entra ID. `roadrecon auth`, `gather`, `roadtx prtenrich`.

### Key Commands & Flags
```text
roadrecon
roadtx
roadrecon auth
gather
roadtx prtenrich
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Entra ID PRT pivoting]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[AADInternals]]
- **Visual Map:** [[AD.canvas]]
