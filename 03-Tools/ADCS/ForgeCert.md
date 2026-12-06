---
note_id: AD-T-31
title: "ForgeCert"
type: tool
impact_tier: tool
canvas_node_id: 208763ea8baa
tags: [active-directory, tool]
---

# ForgeCert

**Category:** `ADCS`  |  **Platform:** `Python / C# (Windows & Linux)`  |  **Repository:** [GhostPack/ForgeCert](https://github.com/GhostPack/ForgeCert)

---

### Overview & Assessment Role
Forge certificates from a stolen CA key. Golden Certificate step.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (2 Techniques)
- [[AD CS ESC12 (CA signing-key exposure)]]
- [[Golden certificate (CA key theft)]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Certify]], [[Certipy]], [[certsync]], [[PKINITtools]]
- **Visual Map:** [[AD.canvas]]
