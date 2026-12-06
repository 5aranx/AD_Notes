---
note_id: AD-T-41
title: "Responder"
type: tool
impact_tier: tool
canvas_node_id: 4f1f9104efc5
tags: [active-directory, tool]
---

# Responder

**Category:** `Initial Access`  |  **Platform:** `Python / C# / Go`  |  **Repository:** [lgandx/Responder](https://github.com/lgandx/Responder)

---

### Overview & Assessment Role
LLMNR/NBT-NS/mDNS poisoner + capture. `-A` analyse only. Pair with relay (disable SMB in Responder when relaying).

### Key Commands & Flags
```text
-A
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Coerced authentication to NTLM relay]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Inveigh]], [[kerbrute]]
- **Visual Map:** [[AD.canvas]]
