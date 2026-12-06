---
note_id: AD-T-05
title: "BloodHound.py"
type: tool
impact_tier: tool
canvas_node_id: 090f36558a30
tags: [active-directory, tool]
---

# BloodHound.py

**Category:** `Graph`  |  **Platform:** `C# / Python / Rust / Web UI`  |  **Repository:** [dirkjanm/BloodHound.py](https://github.com/dirkjanm/BloodHound.py)

---

### Overview & Assessment Role
Python collector. `bloodhound-python -d corp.local -u u -p p -c All -dc dc01 -ns 10.10.10.5`.

### Key Commands & Flags
```text
bloodhound-python -d corp.local -u u -p p -c All -dc dc01 -ns 10.10.10.5
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[BloodHound graph collection]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[BloodHound]], [[ImproHound]], [[GoodHound]], [[RustHound-CE]], [[SharpHound]]
- **Visual Map:** [[AD.canvas]]
