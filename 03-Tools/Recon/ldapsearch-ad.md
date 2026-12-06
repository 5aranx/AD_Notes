---
note_id: AD-T-17
title: "ldapsearch-ad"
type: tool
impact_tier: tool
canvas_node_id: a6887a65913f
tags: [active-directory, tool]
---

# ldapsearch-ad

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [yaap7/ldapsearch-ad](https://github.com/yaap7/ldapsearch-ad)

---

### Overview & Assessment Role
Python LDAP query wrapper. Scripted enumeration.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[LDAP - ADSI enumeration]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[ADRecon]], [[LAPSToolkit]], [[ADSearch]], [[PowerSploit]], [[SauronEye]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
