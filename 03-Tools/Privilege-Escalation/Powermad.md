---
note_id: AD-T-14
title: "Powermad"
type: tool
impact_tier: tool
canvas_node_id: c7ff8267d252
tags: [active-directory, tool]
---

# Powermad

**Category:** `Privilege Escalation`  |  **Platform:** `Python / C# / PowerShell`  |  **Repository:** [Kevin-Robertson/Powermad](https://github.com/Kevin-Robertson/Powermad)

---

### Overview & Assessment Role
Machine account creation, ADIDNS, Kerberos tickets. `New-MachineAccount`, `Invoke-DNSUpdate`.

### Key Commands & Flags
```text
New-MachineAccount
Invoke-DNSUpdate
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (3 Techniques)
- [[MachineAccountQuota abuse]]
- [[noPac (sAMAccountName spoofing)]]
- [[Resource-Based Constrained Delegation (RBCD)]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[bloodyAD]], [[GPOddity]], [[rbcd-attack]], [[SharpGPOAbuse]], [[pywhisker]], [[Whisker]]
- **Visual Map:** [[AD.canvas]]
