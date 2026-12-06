---
note_id: AD-7-03
title: "Pass-the-passkey"
type: technique
phase: hybrid
mitre: [T1550]
impact_tier: standard
state_modifying: false
canvas_node_id: b8d079f217b0
tags: [active-directory, technique, phase/hybrid, mitre/T1550]
---

# Pass-the-passkey

**MITRE:** `T1550`  |  **Phase:** `hybrid`
> **Detection:** FIDO2 authentication anomalies.

---

### Affected object / attribute
**Entra ID passkey (FIDO2)** authentication.

### Concept (deep)
Hybrid Entra ID passkey authentication can be **replayed** where the private key is device-bound and the attacker has code execution on that device, or where WebAuthn assertions are captured and the RP lacks origin/challenge binding. **Emerging — validate the exact RP configuration.**

### Detection
Sign-ins with passkey from atypical device/ASN; replay of the same assertion `signCount`; require attested, phishing-resistant authenticators.

---

## Connections
- **Parent MOC:** [[07 - Cross-Forest, Hybrid & Cloud Pivot]]
- **Upstream / Prerequisites:** [[Entra Connect credential extraction]] *(hybrid auth)*
- **Downstream / Next Steps:** [[M7 - Hybrid & Cloud Pivot]] *(FIDO2 replay)*
- **Visual Map:** [[AD.canvas]]
