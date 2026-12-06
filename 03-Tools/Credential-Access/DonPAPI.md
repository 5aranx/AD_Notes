---
note_id: AD-T-02
title: "DonPAPI"
type: tool
impact_tier: tool
canvas_node_id: 0e0df992fba3
tags: [active-directory, tool]
---

# DonPAPI

**Category:** `Credential Access`  |  **Platform:** `Python / C++ (Linux & Windows)`  |  **Repository:** [login-securite/DonPAPI](https://github.com/login-securite/DonPAPI)

---

### Overview & Assessment Role
Remote DPAPI looting. `DonPAPI.py corp.local/admin:p@target`. Harvests browser/credential blobs.

### Key Commands & Flags
```text
DonPAPI.py corp.local/admin:p@target
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[DPAPI - credential-vault decryption]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[dploot]], [[impacket]], [[mimikatz]], [[Timeroast]]
- **Visual Map:** [[AD.canvas]]
