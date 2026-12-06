---
note_id: AD-4C-01
title: "AD CS ESC10 (weak certificate mapping)"
type: technique
phase: privesc
mitre: [T1649]
impact_tier: standard
state_modifying: false
tools: [certipy, certify]
canvas_node_id: b53630668d4b
tags: [active-directory, technique, phase/privesc, mitre/T1649]
---

# AD CS ESC10 (weak certificate mapping)

**MITRE:** `T1649`  |  **Phase:** `privesc`  |  **Tools:** `certipy`, `certify`
> **Detection:** Review domain-controller certificate-mapping policy, compatibility exceptions and authentication events involving certificates.

---

### Affected object / attribute
**DC registry `StrongCertificateBindingEnforcement = 0`**.

### Concept (deep)
**Weak certificate mapping** on the DC. Same UPN-spoof chain as ESC9, **template-independent**. The root cause is the registry value, not the template.

### Commands
```bash
# ── Check the registry value ─────────────────────────────────────────
reg query "HKLM\SYSTEM\CurrentControlSet\Services\Kdc" /v StrongCertificateBindingEnforcement

# ── Fix: set to 2 (full enforcement) ─────────────────────────────────
reg add "HKLM\SYSTEM\CurrentControlSet\Services\Kdc" \
  /v StrongCertificateBindingEnforcement /t REG_DWORD /d 2 /f
```

### Detection
DC registry **4657**; **4768** with mismatched certificate mapping.

---

## Connections
- **Parent MOC:** [[04c - AD CS Exploitation Pipeline]]
- **Upstream / Prerequisites:** [[ADCS ESC8 (NTLM relay to CA web enrollment)]] *(weak cert mapping)*
- **Related Concepts:** [[AD CS ESC9 (missing security extension)]], [[AD CS ESC16 (CA security-extension suppression)]]
- **Tools Used:** [[Certipy]], [[Certify]]
- **Visual Map:** [[AD.canvas]]
