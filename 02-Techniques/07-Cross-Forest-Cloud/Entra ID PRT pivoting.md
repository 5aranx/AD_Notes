---
note_id: AD-7-04
title: "Entra ID PRT pivoting"
type: technique
phase: hybrid
mitre: [T1550]
impact_tier: standard
state_modifying: false
tools: [roadtools, aadinternals]
canvas_node_id: cf882d7a14a5
tags: [active-directory, technique, phase/hybrid, mitre/T1550]
---

# Entra ID PRT pivoting

**MITRE:** `T1550`  |  **Phase:** `hybrid`  |  **Tools:** `roadtools`, `aadinternals`
> **Detection:** Entra ID sign-in log anomalies; unusual PRT token requests.

---

### Affected object / attribute
**Primary Refresh Token (PRT)** on a hybrid device.

### Concept (deep)
The PRT is the Entra ID equivalent of a TGT. Theft from a hybrid device (with the device key + session key) allows token replay to Graph/Exchange and, with device writeback, on-prem pivot.

### Commands
```bash
# ── Enrich and replay the PRT ───────────────────────────────────────
roadtx prtenrich -c prt.json -r refresh_token.json
roadrecon auth --prt prt.json
roadrecon gather
```

### Detection
Token replay from a different IP/device; Entra “anomalous token” detections; require token protection/CA policies.

---

## Connections
- **Parent MOC:** [[07 - Cross-Forest, Hybrid & Cloud Pivot]]
- **Upstream / Prerequisites:** [[Inter-forest trust-ticket abuse]] *(forest pivot)*, [[Entra Connect credential extraction]] *(Entra sync)*
- **Downstream / Next Steps:** [[M7 - Hybrid & Cloud Pivot]] *(Entra Graph/PRT)*
- **Tools Used:** [[ROADtools]], [[AADInternals]]
- **Visual Map:** [[AD.canvas]]
