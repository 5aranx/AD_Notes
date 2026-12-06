---
note_id: AD-T-23
title: "SharpGPOAbuse"
type: tool
impact_tier: tool
canvas_node_id: 4c4efb8820a9
tags: [active-directory, tool]
---

# SharpGPOAbuse

**Category:** `Privilege Escalation`  |  **Platform:** `Python / C# / PowerShell`  |  **Repository:** [FSecureLABS/SharpGPOAbuse](https://github.com/FSecureLABS/SharpGPOAbuse)

---

### Overview & Assessment Role
GPO abuse. `--AddLocalAdmin|--AddUserRights|--AddComputerTask`. **State-changing**.

### Key Commands & Flags
```text
--AddLocalAdmin|--AddUserRights|--AddComputerTask
```

### Operational & Detection Notes
This tool can modify directory/host state or produce high-severity Tier-0 telemetry. Snapshot target state before execution and clean up artifacts immediately after validation.

### Used By (1 Techniques)
- [[GPO abuse (writable linked policy)]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[bloodyAD]], [[GPOddity]], [[Powermad]], [[rbcd-attack]], [[pywhisker]], [[Whisker]]
- **Visual Map:** [[AD.canvas]]
