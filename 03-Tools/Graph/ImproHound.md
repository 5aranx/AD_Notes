---
note_id: AD-T-26
title: "ImproHound"
type: tool
impact_tier: tool
canvas_node_id: 30fa8793e6bd
tags: [active-directory, tool]
---

# ImproHound

**Category:** `Graph`  |  **Platform:** `C# / Python / Rust / Web UI`  |  **Repository:** [improsec/ImproHound](https://github.com/improsec/ImproHound)

---

### Overview & Assessment Role
Improved BloodHound collection (extended edges). Use when default collection misses container/site ACLs.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[BloodHound graph collection]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[BloodHound]], [[BloodHound.py]], [[GoodHound]], [[RustHound-CE]], [[SharpHound]]
- **Visual Map:** [[AD.canvas]]
