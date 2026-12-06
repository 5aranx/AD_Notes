---
note_id: AD-T-39
title: "Inveigh"
type: tool
impact_tier: tool
canvas_node_id: e08d06a857be
tags: [active-directory, tool]
---

# Inveigh

**Category:** `Initial Access`  |  **Platform:** `Python / C# / Go`  |  **Repository:** [Kevin-Robertson/Inveigh](https://github.com/Kevin-Robertson/Inveigh)

---

### Overview & Assessment Role
Windows LLMNR/NBNS/mDNS/DHCPv6 poisoner. `Inveigh.exe -LLMNR -NBNS -HTTP`.

### Key Commands & Flags
```text
Inveigh.exe -LLMNR -NBNS -HTTP
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By
- General reference and validation across assessment phases.

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[kerbrute]], [[Responder]]
- **Visual Map:** [[AD.canvas]]
