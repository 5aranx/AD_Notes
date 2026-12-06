---
note_id: AD-T-13
title: "GPOddity"
type: tool
impact_tier: tool
canvas_node_id: c45327f86ead
tags: [active-directory, tool]
---

# GPOddity

**Category:** `Privilege Escalation`  |  **Platform:** `Python / C# / PowerShell`  |  **Repository:** [Mr-Un1k0d3r/GPOddity](https://github.com/Mr-Un1k0d3r/GPOddity)

---

### Overview & Assessment Role
GPO misconfiguration discovery. Use during recon to find exploitable GPO links.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[GPO abuse (writable linked policy)]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[bloodyAD]], [[Powermad]], [[rbcd-attack]], [[SharpGPOAbuse]], [[pywhisker]], [[Whisker]]
- **Visual Map:** [[AD.canvas]]
