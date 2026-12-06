---
note_id: AD-T-27
title: "GoodHound"
type: tool
impact_tier: tool
canvas_node_id: a136785bc785
tags: [active-directory, tool]
---

# GoodHound

**Category:** `Graph`  |  **Platform:** `C# / Python / Rust / Web UI`  |  **Repository:** [idnahacks/GoodHound](https://github.com/idnahacks/GoodHound)

---

### Overview & Assessment Role
BloodHound alternative front end/collector (community). Secondary graph viewer.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[BloodHound graph collection]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[BloodHound]], [[BloodHound.py]], [[ImproHound]], [[RustHound-CE]], [[SharpHound]]
- **Visual Map:** [[AD.canvas]]
