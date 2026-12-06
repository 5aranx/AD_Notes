---
note_id: AD-T-42
title: "CrackMapExec"
type: tool
impact_tier: tool
canvas_node_id: 9e0b5c98f89f
tags: [active-directory, tool]
---

# CrackMapExec

**Category:** `Lateral Movement`  |  **Platform:** `Python / Ruby`  |  **Repository:** [byt3bl33d3r/CrackMapExec](https://github.com/byt3bl33d3r/CrackMapExec)

---

### Overview & Assessment Role
Legacy NetExec predecessor. Superseded by `netexec`; retain for older playbooks.

### Key Commands & Flags
```text
netexec
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Pass-the-hash]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[evil-winrm]], [[NetExec]]
- **Visual Map:** [[AD.canvas]]
