---
note_id: AD-1-05
title: "LDAP / ADSI enumeration"
type: technique
phase: recon
mitre: [T1087.002]
impact_tier: standard
state_modifying: false
tools: [powerview, adrecon, adpeas, adcollector, ldapsearch-ad, windapsearch, adsearch]
canvas_node_id: 89192f5360b3
tags: [active-directory, technique, phase/recon, mitre/T1087.002]
aliases: ["LDAP / ADSI enumeration"]
---

# LDAP / ADSI enumeration

**MITRE:** `T1087.002`  |  **Phase:** `recon`  |  **Tools:** `powerview`, `adrecon`, `adpeas`, `adcollector`, `ldapsearch-ad`, `windapsearch`, `adsearch`
> **Detection:** Directory Service Access (4662); elevated LDAP query volume.

---

### Affected object / attribute
**LDAP directory** — users, groups, computers, SPNs, trusts, GPOs, ACLs.

### Concept (deep)
LDAP is the AD API. Unauthenticated (if allowed) or low-priv enumeration feeds every other attack.

### Exhaustive commands
```bash
# ── NetExec LDAP ─────────────────────────────────────────────────────
nxc ldap 10.10.10.5 -u lowpriv -p 'Password123!' \
  --users --groups --computers --trusted-for-delegation

# ── ldapsearch ───────────────────────────────────────────────────────
ldapsearch -H ldap://10.10.10.5 -x -D 'lowpriv@corp.local' -w 'Password123!' \
  -b 'DC=corp,DC=local' '(objectClass=user)' sAMAccountName

# ── windapsearch ─────────────────────────────────────────────────────
windapsearch -d corp.local -u lowpriv -p 'Password123!' \
  --da --unconstrained-users --privileged-users
```

### Detection
LDAP query volume/SAMR enumeration; enable **LDAP signing + channel binding**; restrict anonymous binds.

---

## Connections
- **Parent MOC:** [[01 - Reconnaissance & Enumeration]]
- **Upstream / Prerequisites:** [[M0 - Start State]] *(LDAP/ADSI)*
- **Downstream / Next Steps:** [[BloodHound graph collection]] *(AD objects)*, [[LAPS - gMSA readable-password discovery]] *(readable attrs)*, [[ADCS template & CA enumeration]] *(PKI templates)*, [[Domain & forest trust mapping]] *(domain trusts)*
- **Tools Used:** [[PowerSploit]], [[ADRecon]], [[adPEAS]], [[ADCollector]], [[ldapsearch-ad]], [[windapsearch]], [[ADSearch]]
- **Visual Map:** [[AD.canvas]]
