---
note_id: AD-4C-15
title: "AD CS ESC17 (Server Auth + enrollee-supplied SAN)"
type: technique
phase: privesc
mitre: [T1649]
impact_tier: standard
state_modifying: false
tools: [certipy]
canvas_node_id: 70a3adf33f80
tags: [active-directory, technique, phase/privesc, mitre/T1649]
---

# AD CS ESC17 (Server Auth + enrollee-supplied SAN)

**MITRE:** `T1649`  |  **Phase:** `privesc`  |  **Tools:** `certipy`
> **Detection:** Certificate issuance (4886/4887) for a Server Authentication template where the requester supplied the SAN, especially for internal infrastructure hostnames (e.g. WSUS).

---

### Status
Emerging/placeholder entry (added in the open PR). Track SpecterOps/Certipy research. When confirmed, fill the six-part body and update `adcs_esc_matrix.md`. Do **not** fabricate exploitation steps.

---

## Connections
- **Parent MOC:** [[04c - AD CS Exploitation Pipeline]]
- **Tools Used:** [[Certipy]]
- **Visual Map:** [[AD.canvas]]
