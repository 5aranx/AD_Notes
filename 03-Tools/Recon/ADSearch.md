---
note_id: AD-T-16
title: "ADSearch"
type: tool
impact_tier: tool
canvas_node_id: 33d5837edd4b
tags: [active-directory, tool]
---

# ADSearch

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [AlmondOffSec/ADSearch](https://github.com/AlmondOffSec/ADSearch)

---

### Overview & Assessment Role
C# LDAP search tool. `ADSearch.exe --search "(objectClass=user)"`. Low-volume targeted LDAP queries.

### Key Commands & Flags
```text
ADSearch.exe --search "(objectClass=user)"
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[LDAP - ADSI enumeration]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[ADRecon]], [[LAPSToolkit]], [[ldapsearch-ad]], [[PowerSploit]], [[SauronEye]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
