---
note_id: AD-T-28
title: "RustHound-CE"
type: tool
impact_tier: tool
canvas_node_id: 0b8089f5ee08
tags: [active-directory, tool]
---

# RustHound-CE

**Category:** `Graph`  |  **Platform:** `C# / Python / Rust / Web UI`  |  **Repository:** [OPENCYBER-FR/RustHound-CE](https://github.com/OPENCYBER-FR/RustHound-CE)

---

### Overview & Assessment Role
Rust BloodHound collector (fast/stealth variants). Use when SharpHound is flagged.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Generates significant network, EDR, or directory telemetry. Scope targets tightly and prefer quieter alternatives or off-host parsing when stealth is required.

### Used By (1 Techniques)
- [[BloodHound graph collection]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[BloodHound]], [[BloodHound.py]], [[ImproHound]], [[GoodHound]], [[SharpHound]]
- **Visual Map:** [[AD.canvas]]
