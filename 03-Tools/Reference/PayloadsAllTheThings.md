---
note_id: AD-T-54
title: "PayloadsAllTheThings"
type: tool
impact_tier: tool
canvas_node_id: 9ea5ea714834
tags: [active-directory, tool]
---

# PayloadsAllTheThings

**Category:** `Reference`  |  **Platform:** `Documentation / PowerShell / Assessment Suite`  |  **Repository:** [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)

---

### Overview & Assessment Role
Password/credential pattern tooling. Generate targeted candidate lists from recon.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By
- General reference and validation across assessment phases.

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Active-Directory-Exploitation-Cheat-Sheet]], [[AD-Attack-Defense]], [[PurpleKnight]]
- **Visual Map:** [[AD.canvas]]
