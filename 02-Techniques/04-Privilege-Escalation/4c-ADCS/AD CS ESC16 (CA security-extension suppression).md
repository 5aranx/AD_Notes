---
note_id: AD-4C-04
title: "AD CS ESC16 (CA security-extension suppression)"
type: technique
phase: privesc
mitre: [T1649]
impact_tier: standard
state_modifying: false
tools: [certipy, certify]
canvas_node_id: f7d7034fdabc
tags: [active-directory, technique, phase/privesc, mitre/T1649]
---

# AD CS ESC16 (CA security-extension suppression)

**MITRE:** `T1649`  |  **Phase:** `privesc`  |  **Tools:** `certipy`, `certify`
> **Detection:** Review CA extension-suppression policy and inspect issued certificates for the expected security extension.

---

### Affected object / attribute
**CA-wide `DisableExtensionList`** including the **SID security extension** (`1.3.6.1.4.1.311.25.2`).

### Concept (deep)
The SID is omitted from **all** certificates. Combine with **ESC6 URL-SAN** to bypass enforcement. **CA-level**, not template-level.

### Commands
```bash
# ── Check the disable list ───────────────────────────────────────────
certutil -getreg CA\DisableExtensionList

# ── Fix: remove the SID extension from the disable list ──────────────
certutil -setreg CA\DisableExtensionList -1.3.6.1.4.1.311.25.2
# Restart CertSvc.
```

### Detection
CA registry **`DisableExtensionList`**; **4886** missing SID extension.

---

## Connections
- **Parent MOC:** [[04c - AD CS Exploitation Pipeline]]
- **Upstream / Prerequisites:** [[AD CS ESC9 (missing security extension)]] *(CA SID suppression)*
- **Related Concepts:** [[AD CS ESC6 (CA-wide SAN policy)]], [[AD CS ESC9 (missing security extension)]]
- **Tools Used:** [[Certipy]], [[Certify]]
- **Visual Map:** [[AD.canvas]]
