---
note_id: AD-T-33
title: "PetitPotam"
type: tool
impact_tier: tool
canvas_node_id: 9eb8edf49667
tags: [active-directory, tool]
---

# PetitPotam

**Category:** `Coercion`  |  **Platform:** `Python (Linux)`  |  **Repository:** [topotam/PetitPotam](https://github.com/topotam/PetitPotam)

---

### Overview & Assessment Role
MS-EFSRPC coercion. Pair with relay; often blocked on patched hosts.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (4 Techniques)
- [[ADCS ESC8 (NTLM relay to CA web enrollment)]]
- [[Coerced authentication to NTLM relay]]
- [[NTLM reflection]]
- [[Unconstrained delegation abuse]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DFSCoerce]], [[Coercer]], [[mitm6]], [[ShadowCoerce]]
- **Visual Map:** [[AD.canvas]]
