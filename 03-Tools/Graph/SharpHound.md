---
note_id: AD-T-29
title: "SharpHound"
type: tool
impact_tier: tool
canvas_node_id: 911b619b5f36
tags: [active-directory, tool]
---

# SharpHound

**Category:** `Graph`  |  **Platform:** `C# / Python / Rust / Web UI`  |  **Repository:** [SpecterOps/SharpHound](https://github.com/SpecterOps/SharpHound)

---

### Overview & Assessment Role
Primary BloodHound collector. `-c All|DCOnly|ACL|Trusts`, `--stealth`. Use `-c DCOnly` for quiet collection.

### Key Commands & Flags
```text
-c All|DCOnly|ACL|Trusts
--stealth
-c DCOnly
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[BloodHound graph collection]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[BloodHound]], [[BloodHound.py]], [[ImproHound]], [[GoodHound]], [[RustHound-CE]]
- **Visual Map:** [[AD.canvas]]
