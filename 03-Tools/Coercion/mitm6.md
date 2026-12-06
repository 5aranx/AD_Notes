---
note_id: AD-T-34
title: "mitm6"
type: tool
impact_tier: tool
canvas_node_id: b6d91dd0ff8f
tags: [active-directory, tool]
---

# mitm6

**Category:** `Coercion`  |  **Platform:** `Python (Linux)`  |  **Repository:** [dirkjanm/mitm6](https://github.com/dirkjanm/mitm6)

---

### Overview & Assessment Role
DHCPv6/DNS takeover. `mitm6 -d corp.local` + `ntlmrelayx -6`. Use where IPv6 is unmanaged.

### Key Commands & Flags
```text
mitm6 -d corp.local
ntlmrelayx -6
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[Coerced authentication to NTLM relay]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DFSCoerce]], [[Coercer]], [[PetitPotam]], [[ShadowCoerce]]
- **Visual Map:** [[AD.canvas]]
