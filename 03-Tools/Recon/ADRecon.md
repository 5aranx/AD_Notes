---
note_id: AD-T-12
title: "ADRecon"
type: tool
impact_tier: tool
canvas_node_id: 08a791d0b3f5
tags: [active-directory, tool]
---

# ADRecon

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [adrecon/ADRecon](https://github.com/adrecon/ADRecon)

---

### Overview & Assessment Role
Report generation (HTML/Excel). Use for client-facing evidence.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[LDAP - ADSI enumeration]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[LAPSToolkit]], [[ADSearch]], [[ldapsearch-ad]], [[PowerSploit]], [[SauronEye]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
