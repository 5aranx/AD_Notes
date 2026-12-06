---
note_id: AD-T-22
title: "rbcd-attack"
type: tool
impact_tier: tool
canvas_node_id: bc0c5d135e95
tags: [active-directory, tool]
---

# rbcd-attack

**Category:** `Privilege Escalation`  |  **Platform:** `Python / C# / PowerShell`  |  **Repository:** [tothi/rbcd-attack](https://github.com/tothi/rbcd-attack)

---

### Overview & Assessment Role
RBCD write/read/remove. Always remove after testing.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
This tool can modify directory/host state or produce high-severity Tier-0 telemetry. Snapshot target state before execution and clean up artifacts immediately after validation.

### Used By (1 Techniques)
- [[Resource-Based Constrained Delegation (RBCD)]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[bloodyAD]], [[GPOddity]], [[Powermad]], [[SharpGPOAbuse]], [[pywhisker]], [[Whisker]]
- **Visual Map:** [[AD.canvas]]
