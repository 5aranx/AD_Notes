---
note_id: AD-T-32
title: "PKINITtools"
type: tool
impact_tier: tool
canvas_node_id: e9d96855c710
tags: [active-directory, tool]
---

# PKINITtools

**Category:** `ADCS`  |  **Platform:** `Python / C# (Windows & Linux)`  |  **Repository:** [dirkjanm/PKINITtools](https://github.com/dirkjanm/PKINITtools)

---

### Overview & Assessment Role
PKINIT tooling (certificate → TGT). Use when Certipy auth is unavailable.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Shadow Credentials attack]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Certify]], [[Certipy]], [[certsync]], [[ForgeCert]]
- **Visual Map:** [[AD.canvas]]
