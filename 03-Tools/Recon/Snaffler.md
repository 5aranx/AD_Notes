---
note_id: AD-T-20
title: "Snaffler"
type: tool
impact_tier: tool
canvas_node_id: 1ccf603afcaf
tags: [active-directory, tool]
---

# Snaffler

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [SnaffCon/Snaffler](https://github.com/SnaffCon/Snaffler)

---

### Overview & Assessment Role
Share spidering for secrets. `Snaffler.exe -s -d corp.local`. Credential exposure evidence.

### Key Commands & Flags
```text
Snaffler.exe -s -d corp.local
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (2 Techniques)
- [[Group Policy Preferences credential exposure]]
- [[Session & share reconnaissance]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[ADRecon]], [[LAPSToolkit]], [[ADSearch]], [[ldapsearch-ad]], [[PowerSploit]], [[SauronEye]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
