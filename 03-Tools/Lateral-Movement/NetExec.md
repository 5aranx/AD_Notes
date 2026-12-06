---
note_id: AD-T-44
title: "NetExec"
type: tool
impact_tier: tool
canvas_node_id: d2a19555d9ce
tags: [active-directory, tool]
---

# NetExec

**Category:** `Lateral Movement`  |  **Platform:** `Python / Ruby`  |  **Repository:** [Pennyw0rth/NetExec](https://github.com/Pennyw0rth/NetExec)

---

### Overview & Assessment Role
Swiss-army SMB/LDAP/WinRM/MSSQL tool. Modules: `-M lsassy|zerologon|laps|maq|gpp_password|timeroast`; flags `--kerberoasting`, `--asreproast`, `--gmsa`, `--sessions`. Primary recon/validation tool.

### Key Commands & Flags
```text
-M lsassy|zerologon|laps|maq|gpp_password|timeroast
--kerberoasting
--asreproast
--gmsa
--sessions
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (6 Techniques)
- [[BloodHound graph collection]]
- [[Pass-the-hash]]
- [[Password spraying]]
- [[Session & share reconnaissance]]
- [[Domain & forest trust mapping]]
- [[WMI - WinRM - SMB remote execution]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[CrackMapExec]], [[evil-winrm]]
- **Visual Map:** [[AD.canvas]]
