---
note_id: AD-T-25
title: "Whisker"
type: tool
impact_tier: tool
canvas_node_id: 7617ca704766
tags: [active-directory, tool]
---

# Whisker

**Category:** `Privilege Escalation`  |  **Platform:** `Python / C# / PowerShell`  |  **Repository:** [eladshamir/Whisker](https://github.com/eladshamir/Whisker)

---

### Overview & Assessment Role
Windows Shadow Credentials. `Whisker.exe add /target:VICTIM$`. Pair with `Rubeus asktgt /certificate`.

### Key Commands & Flags
```text
Whisker.exe add /target:VICTIM$
Rubeus asktgt /certificate
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Shadow Credentials attack]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[bloodyAD]], [[GPOddity]], [[Powermad]], [[rbcd-attack]], [[SharpGPOAbuse]], [[pywhisker]]
- **Visual Map:** [[AD.canvas]]
