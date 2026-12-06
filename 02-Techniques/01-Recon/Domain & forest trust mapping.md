---
note_id: AD-1-02
title: "Domain & forest trust mapping"
type: technique
phase: recon
mitre: [T1482]
impact_tier: standard
state_modifying: false
tools: [powerview, netexec]
canvas_node_id: 04da5c9d7b7f
tags: [active-directory, technique, phase/recon, mitre/T1482]
---

# Domain & forest trust mapping

**MITRE:** `T1482`  |  **Phase:** `recon`  |  **Tools:** `powerview`, `netexec`
> **Detection:** Trust-object LDAP queries.

---

### Affected object / attribute
**Trust objects** (`trustedDomain`) in the System container.

### Concept (deep)
Enumerate inter-forest/inter-domain trusts, direction, transitivity, and **SID filtering**. Trusts are pivot paths (SID History, trust keys).

### Commands
```bash
# ── Native / PowerView ──────────────────────────────────────────────
nltest /domain_trusts /all_trusts /v
Get-DomainTrust -Domain corp.local

# ── NetExec ──────────────────────────────────────────────────────────
nxc ldap 10.10.10.5 -u lowpriv -p 'Password123!' --trusted-for-delegation
```

### Detection
**5136** on `trustedDomain`; baseline trusts.

---

## Connections
- **Parent MOC:** [[01 - Reconnaissance & Enumeration]]
- **Upstream / Prerequisites:** [[LDAP - ADSI enumeration]] *(domain trusts)*
- **Downstream / Next Steps:** [[M1 - Target Attack Map]] *(trust map)*
- **Tools Used:** [[PowerSploit]], [[NetExec]]
- **Visual Map:** [[AD.canvas]]
