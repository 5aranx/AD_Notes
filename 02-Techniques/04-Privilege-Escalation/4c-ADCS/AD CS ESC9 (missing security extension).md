---
note_id: AD-4C-06
title: "AD CS ESC9 (missing security extension)"
type: technique
phase: privesc
mitre: [T1649]
impact_tier: standard
state_modifying: false
tools: [certipy, certify]
canvas_node_id: 96eb47e44f1c
tags: [active-directory, technique, phase/privesc, mitre/T1649]
---

# AD CS ESC9 (missing security extension)

**MITRE:** `T1649`  |  **Phase:** `privesc`  |  **Tools:** `certipy`, `certify`
> **Detection:** Review template security-extension flags, certificate contents and domain-controller certificate mapping policy.

---

### Affected object / attribute
**Template flag `CT_FLAG_NO_SECURITY_EXTENSION`** and **weak `szOID_NTDS_CA_SECURITY_EXT` mapping**.

### Concept (deep)
The certificate lacks the **SID security extension**. With weak UPN mapping, the attacker **renames a controlled user’s UPN** to `administrator@corp.local`, requests a certificate, then reverts. **Mitigated by KB5014754 full enforcement** (September 2025) — verify the DC registry `StrongCertificateBindingEnforcement`.

### Commands
```bash
# ── Check enforcement ────────────────────────────────────────────────
reg query "HKLM\SYSTEM\CurrentControlSet\Services\Kdc" /v StrongCertificateBindingEnforcement

# ── If weak, the ESC9/ESC10 UPN-spoof chain may apply ────────────────
# Rename a controlled user's UPN, request a cert, revert.
```

### Detection
**UPN changes** followed by cert enrolment (**5136 + 4886**); enforce SID binding.

---

## Connections
- **Parent MOC:** [[04c - AD CS Exploitation Pipeline]]
- **Upstream / Prerequisites:** [[AD CS ESC3 (enrollment-agent policy)]] *(agent / no SID ext)*
- **Downstream / Next Steps:** [[AD CS ESC16 (CA security-extension suppression)]] *(CA SID suppression)*
- **Related Concepts:** [[AD CS ESC10 (weak certificate mapping)]], [[AD CS ESC16 (CA security-extension suppression)]]
- **Tools Used:** [[Certipy]], [[Certify]]
- **Visual Map:** [[AD.canvas]]
