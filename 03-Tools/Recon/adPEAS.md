---
note_id: AD-T-11
title: "adPEAS"
type: tool
impact_tier: tool
canvas_node_id: f4b9fe16ecaa
tags: [active-directory, tool]
---

# adPEAS

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [61106960/adPEAS](https://github.com/61106960/adPEAS)

---

### Overview & Assessment Role
Automated AD privilege-escalation enumeration. `AdPEAS.ps1 -autopwn`. Mirrors BloodHound without a graph DB.

### Key Commands & Flags
```text
AdPEAS.ps1 -autopwn
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[LDAP - ADSI enumeration]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[ADRecon]], [[LAPSToolkit]], [[ADSearch]], [[ldapsearch-ad]], [[PowerSploit]], [[SauronEye]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
