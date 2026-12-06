---
note_id: AD-T-15
title: "LAPSToolkit"
type: tool
impact_tier: tool
canvas_node_id: 56d24bc92284
tags: [active-directory, tool]
---

# LAPSToolkit

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [leoloobeek/LAPSToolkit](https://github.com/leoloobeek/LAPSToolkit)

---

### Overview & Assessment Role
LAPS enumeration/read. `Get-LAPSComputers`, `Find-LAPSDelegatedGroups`.

### Key Commands & Flags
```text
Get-LAPSComputers
Find-LAPSDelegatedGroups
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[LAPS - gMSA readable-password discovery]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[ADRecon]], [[ADSearch]], [[ldapsearch-ad]], [[PowerSploit]], [[SauronEye]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
