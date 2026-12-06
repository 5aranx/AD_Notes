---
note_id: AD-T-30
title: "certsync"
type: tool
impact_tier: tool
canvas_node_id: d0ef0b5f83b3
tags: [active-directory, tool]
---

# certsync

**Category:** `ADCS`  |  **Platform:** `Python / C# (Windows & Linux)`  |  **Repository:** [zer1t0/certsync](https://github.com/zer1t0/certsync)

---

### Overview & Assessment Role
CA backup/extraction (CA key, certificates, templates) — **Golden Certificate** enabler. Requires Tier-0 CA access.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
This tool can modify directory/host state or produce high-severity Tier-0 telemetry. Snapshot target state before execution and clean up artifacts immediately after validation.

### Used By (1 Techniques)
- [[NTDS.dit extraction]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Certify]], [[Certipy]], [[ForgeCert]], [[PKINITtools]]
- **Visual Map:** [[AD.canvas]]
