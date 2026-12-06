---
note_id: AD-T-43
title: "evil-winrm"
type: tool
impact_tier: tool
canvas_node_id: f2742d997a29
tags: [active-directory, tool]
---

# evil-winrm

**Category:** `Lateral Movement`  |  **Platform:** `Python / Ruby`  |  **Repository:** [Hackplayers/evil-winrm](https://github.com/Hackplayers/evil-winrm)

---

### Overview & Assessment Role
WinRM shell. `evil-winrm -i target -u admin -p p` / `-H <nt>`. Use where WinRM (5985/5986) is open.

### Key Commands & Flags
```text
evil-winrm -i target -u admin -p p
-H <nt>
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[WMI - WinRM - SMB remote execution]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[CrackMapExec]], [[NetExec]]
- **Visual Map:** [[AD.canvas]]
