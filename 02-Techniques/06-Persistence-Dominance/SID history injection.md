---
note_id: AD-6-10
title: "SID history injection"
type: technique
phase: persist
mitre: [T1134.005]
impact_tier: tier-0
state_modifying: true
tools: [mimikatz]
canvas_node_id: c3ad2b91dfd8
tags: [active-directory, technique, phase/persist, mitre/T1134.005, tier-0, state-modifying]
---

# SID history injection

> [!warning] Operational Safety (State-Modifying)
> This technique modifies Active Directory state (ACLs, attributes, objects, or templates). Snapshot or record the original state before execution and restore it immediately after verification.

**MITRE:** `T1134.005`  |  **Phase:** `persist`  |  **Tools:** `mimikatz`
> **Detection:** 4765/4766 SID-history change events.

---

### Affected object / attribute
**`sIDHistory`** on a user or computer.

### Concept (deep)
`sIDHistory` is honoured in token creation. Writing a **DA SID** into a controlled user’s `sIDHistory` gives that user DA rights in the token. Requires write on the user (or **DCShadow**).

### Commands
```bash
# ── PowerView ────────────────────────────────────────────────────────
Set-DomainObject -Identity lowpriv -Set @{sidHistory='S-1-5-21-X-500'}
```

### Detection
**5136** on `sIDHistory`; **4765/4766**; alert on any `sIDHistory` write.

---

## Connections
- **Parent MOC:** [[06 - Domain Persistence & Dominance]]
- **Upstream / Prerequisites:** [[M5 - Multi-Host - DC Access]] *(SID inject)*
- **Tools Used:** [[mimikatz]]
- **Visual Map:** [[AD.canvas]]
