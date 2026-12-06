---
note_id: AD-T-45
title: "AADInternals"
type: tool
impact_tier: tool
canvas_node_id: 599228079323
tags: [active-directory, tool]
---

# AADInternals

**Category:** `Hybrid / Cloud`  |  **Platform:** `PowerShell / Python`  |  **Repository:** [Gerenios/AADInternals](https://github.com/Gerenios/AADInternals)

---

### Overview & Assessment Role
Hybrid/Entra ID offensive PowerShell module. `Install-Module AADInternals`. `Get-AADIntSyncCredentials`, `New-AADIntUserPRTToken`. Use for AAD Connect and PRT work. Caveat: heavy tenant logging.

### Key Commands & Flags
```text
Install-Module AADInternals
Get-AADIntSyncCredentials
New-AADIntUserPRTToken
```

### Operational & Detection Notes
Generates significant network, EDR, or directory telemetry. Scope targets tightly and prefer quieter alternatives or off-host parsing when stealth is required.

### Used By (2 Techniques)
- [[Entra Connect credential extraction]]
- [[Entra ID PRT pivoting]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ROADtools]]
- **Visual Map:** [[AD.canvas]]
