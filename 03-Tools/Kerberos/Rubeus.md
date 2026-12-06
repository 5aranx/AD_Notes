---
note_id: AD-T-51
title: "Rubeus"
type: tool
impact_tier: tool
canvas_node_id: 1fc4fb200eec
tags: [active-directory, tool]
---

# Rubeus

**Category:** `Kerberos`  |  **Platform:** `C# / Python / C++`  |  **Repository:** [GhostPack/Rubeus](https://github.com/GhostPack/Rubeus)

---

### Overview & Assessment Role
Windows Kerberos toolkit: `kerberoast`, `asreproast`, `asktgt` (OPTH), `ptt`, `golden`, `silver`, `diamond`, `s4u`, `triage`, `dump`, `monitor`. Best for Kerberos-heavy ops.

### Key Commands & Flags
```text
kerberoast
asreproast
asktgt
ptt
golden
silver
diamond
s4u
triage
dump
monitor
```

### Operational & Detection Notes
Generates significant network, EDR, or directory telemetry. Scope targets tightly and prefer quieter alternatives or off-host parsing when stealth is required.

### Used By (11 Techniques)
- [[AS-REP roasting]]
- [[Constrained delegation abuse (S4U2Self - S4U2Proxy)]]
- [[Diamond ticket]]
- [[Golden ticket]]
- [[Kerberoasting]]
- [[noPac (sAMAccountName spoofing)]]
- [[Overpass-the-hash]]
- [[Pass-the-ticket]]
- [[Resource-Based Constrained Delegation (RBCD)]]
- [[Kerberos ticket extraction]]
- [[Unconstrained delegation abuse]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[kekeo]], [[krbrelayx]], [[minikerberos]]
- **Visual Map:** [[AD.canvas]]
