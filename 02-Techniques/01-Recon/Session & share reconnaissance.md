---
note_id: AD-1-06
title: "Session & share reconnaissance"
type: technique
phase: recon
mitre: [T1135, T1049]
impact_tier: standard
state_modifying: false
tools: [sauroneye, snaffler, netexec]
canvas_node_id: 111449125822
tags: [active-directory, technique, phase/recon, mitre/T1135, mitre/T1049]
---

# Session & share reconnaissance

**MITRE:** `T1135 / T1049`  |  **Phase:** `recon`  |  **Tools:** `sauroneye`, `snaffler`, `netexec`
> **Detection:** NetSessionEnum calls; 5140/5145 share-access events.

---

### Affected object / attribute
**Logon sessions** on hosts.

### Concept (deep)
Who is logged on where → where privileged credentials live. NetExec sessions/users, `qwinsta`, `net session`.

### Commands
```bash
# ── NetExec sessions ────────────────────────────────────────────────
nxc smb 10.10.10.0/24 -u lowpriv -p 'Password123!' --sessions
nxc smb 10.10.10.0/24 -u lowpriv -p 'Password123!' --loggedon-users

# ── On host ──────────────────────────────────────────────────────────
qwinsta
net session
```

### Detection
**4624 type 3** enumeration; SAMR/LSA queries; restrict local admin footprint.

---

## Connections
- **Parent MOC:** [[01 - Reconnaissance & Enumeration]]
- **Upstream / Prerequisites:** [[M0 - Start State]] *(SMB/RPC)*
- **Downstream / Next Steps:** [[BloodHound graph collection]] *(sessions)*
- **Tools Used:** [[SauronEye]], [[Snaffler]], [[NetExec]]
- **Visual Map:** [[AD.canvas]]
