---
note_id: AD-T-21
title: "windapsearch"
type: tool
impact_tier: tool
canvas_node_id: 462b0442ced8
tags: [active-directory, tool]
---

# windapsearch

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [ropnop/windapsearch](https://github.com/ropnop/windapsearch)

---

### Overview & Assessment Role
LDAP enumeration CLI. `windapsearch -d corp.local -u u -p p --da --unconstrained-users --privileged-users`.

### Key Commands & Flags
```text
windapsearch -d corp.local -u u -p p --da --unconstrained-users --privileged-users
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[LDAP - ADSI enumeration]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[ADRecon]], [[LAPSToolkit]], [[ADSearch]], [[ldapsearch-ad]], [[PowerSploit]], [[SauronEye]], [[Snaffler]]
- **Visual Map:** [[AD.canvas]]
