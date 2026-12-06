---
note_id: AD-1-03
title: "BloodHound graph collection"
type: technique
phase: recon
mitre: [T1087, T1482]
impact_tier: standard
state_modifying: false
tools: [bloodhound, sharphound, bloodhoundpy, rusthound, netexec, goodhound, improhound]
canvas_node_id: 2955f2dfe345
tags: [active-directory, technique, phase/recon, mitre/T1087, mitre/T1482]
---

# BloodHound graph collection

**MITRE:** `T1087 / T1482`  |  **Phase:** `recon`  |  **Tools:** `bloodhound`, `sharphound`, `bloodhoundpy`, `rusthound`, `netexec`, `goodhound`, `improhound`
> **Detection:** Collector execution; large LDAP/SMB session bursts; ZIP creation.

---

### Affected object / attribute
**Graph of users, computers, groups, GPOs, trusts, ACLs, ADCS, sessions, containers**.

### Concept (deep)
Collection method matters for OPSEC. `-c All` is comprehensive but noisy; `-c DCOnly,ACL,Trusts,ObjectProps` is stealthier.

### Commands
```bash
# ── SharpHound (Windows) ─────────────────────────────────────────────
SharpHound.exe -c All --zipfilename bh.zip
SharpHound.exe -c DCOnly,ACL,Trusts,ObjectProps --zipfilename bh_stealth.zip

# ── bloodhound-python (Linux) ────────────────────────────────────────
bloodhound-python -d corp.local -u lowpriv -p 'Password123!' \
  -c All -dc dc01.corp.local -ns 10.10.10.5

# ── Key queries in the BloodHound UI ─────────────────────────────────
# "Shortest Paths to Domain Admins"
# "Find Principals with DCSync Rights"
# "Shortest Paths to High Value Targets"
```

### Impact
**Ranked attack paths** to DA/DCSync/ADCS.

### Detection
LDAP query bursts, SAMR enumeration, SharpHound/bloodhound-python user agents.

---

## Connections
- **Parent MOC:** [[01 - Reconnaissance & Enumeration]]
- **Upstream / Prerequisites:** [[LDAP - ADSI enumeration]] *(AD objects)*, [[Session & share reconnaissance]] *(sessions)*
- **Downstream / Next Steps:** [[M1 - Target Attack Map]] *(attack graph)*
- **Tools Used:** [[BloodHound]], [[SharpHound]], `bloodhoundpy`, [[RustHound-CE]], [[NetExec]], [[GoodHound]], [[ImproHound]]
- **Visual Map:** [[AD.canvas]]
