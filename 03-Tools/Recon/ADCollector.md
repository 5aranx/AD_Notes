---
note_id: AD-T-09
title: "ADCollector"
type: tool
impact_tier: tool
canvas_node_id: 4b994c3b011e
tags: [active-directory, tool]
---

# ADCollector

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [dev-2null/ADCollector](https://github.com/dev-2null/ADCollector)

---

### Overview & Assessment Role
C# AD recon collector. `ADCollector.exe -h`. Lightweight alternative to SharpHound when only ACLs matter.

### Key Commands & Flags
```text
ADCollector.exe -h
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[LDAP - ADSI enumeration]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[adPEAS]], [[ADRecon]], [[LAPSToolkit]], [[ADSearch]], [[ldapsearch-ad]], [[PowerSploit]], [[SauronEye]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
