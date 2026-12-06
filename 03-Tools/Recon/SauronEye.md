---
note_id: AD-T-19
title: "SauronEye"
type: tool
impact_tier: tool
canvas_node_id: eb1f5a7691a5
tags: [active-directory, tool]
---

# SauronEye

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [vivami/SauronEye](https://github.com/vivami/SauronEye)

---

### Overview & Assessment Role
AD/Entra security review tool. Defensive validation and reporting.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Session & share reconnaissance]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[ADRecon]], [[LAPSToolkit]], [[ADSearch]], [[ldapsearch-ad]], [[PowerSploit]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
