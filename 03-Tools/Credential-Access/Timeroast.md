---
note_id: AD-T-38
title: "Timeroast"
type: tool
impact_tier: tool
canvas_node_id: d59b872fd71b
tags: [active-directory, tool]
---

# Timeroast

**Category:** `Credential Access`  |  **Platform:** `Python / C++ (Linux & Windows)`  |  **Repository:** [SecuraBV/Timeroast](https://github.com/SecuraBV/Timeroast)

---

### Overview & Assessment Role
MS-SNTP hash extraction. `timeroast.py 10.0.10.5` → `hashcat -m 31300`. Unauthenticated and quiet.

### Key Commands & Flags
```text
timeroast.py 10.0.10.5
hashcat -m 31300
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Timeroasting]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DonPAPI]], [[dploot]], [[impacket]], [[mimikatz]]
- **Visual Map:** [[AD.canvas]]
