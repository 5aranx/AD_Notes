---
note_id: AD-5-03
title: "Fileless WMI event-subscription execution"
type: technique
phase: lateral
mitre: [T1546.003]
impact_tier: standard
state_modifying: false
canvas_node_id: c55875d4270d
tags: [active-directory, technique, phase/lateral, mitre/T1546.003]
---

# Fileless WMI event-subscription execution

**MITRE:** `T1546.003`  |  **Phase:** `lateral`
> **Detection:** WMI permanent-subscription creation events.

---

### Affected object / attribute
**WMI + PowerShell in-memory execution** (no disk artifact).

### Concept (deep)
Execute entirely in memory via WMI + PowerShell (`Invoke-WmiMethod`, `[wmiclass]`), avoiding disk artifacts.

### Commands
```powershell
Invoke-WmiMethod -Class Win32_Process -Name Create \
  -ArgumentList "powershell -enc <b64>"
```

### Detection
**4104 script block logging**; AMSI; WMI persistence (`__EventFilter`/`CommandLineEventConsumer`) creation (**5861**).

---

## Connections
- **Parent MOC:** [[05 - Lateral Movement]]
- **Upstream / Prerequisites:** [[Pass-the-ticket]] *(injected TGT)*
- **Downstream / Next Steps:** [[M5 - Multi-Host - DC Access]] *(WMI persistence)*
- **Visual Map:** [[AD.canvas]]
