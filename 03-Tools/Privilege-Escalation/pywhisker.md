---
note_id: AD-T-24
title: "pywhisker"
type: tool
impact_tier: tool
canvas_node_id: 1e0c05d4d6f6
tags: [active-directory, tool]
---

# pywhisker

**Category:** `Privilege Escalation`  |  **Platform:** `Python / C# / PowerShell`  |  **Repository:** [ShutdownRepo/pywhisker](https://github.com/ShutdownRepo/pywhisker)

---

### Overview & Assessment Role
Shadow Credentials (Linux). `--action add|list|remove`. Use with `certipy auth`.

### Key Commands & Flags
```text
--action add|list|remove
certipy auth
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Shadow Credentials attack]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[bloodyAD]], [[GPOddity]], [[Powermad]], [[rbcd-attack]], [[SharpGPOAbuse]], [[Whisker]]
- **Visual Map:** [[AD.canvas]]
