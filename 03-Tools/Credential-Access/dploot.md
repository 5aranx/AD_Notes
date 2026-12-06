---
note_id: AD-T-03
title: "dploot"
type: tool
impact_tier: tool
canvas_node_id: 59560208f84d
tags: [active-directory, tool]
---

# dploot

**Category:** `Credential Access`  |  **Platform:** `Python / C++ (Linux & Windows)`  |  **Repository:** [zblurx/dploot](https://github.com/zblurx/dploot)

---

### Overview & Assessment Role
DPAPI looting. `dploot backupkeys|masterkeys|credentials`. Use with or without domain backup keys.

### Key Commands & Flags
```text
dploot backupkeys|masterkeys|credentials
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (1 Techniques)
- [[DPAPI - credential-vault decryption]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DonPAPI]], [[impacket]], [[mimikatz]], [[Timeroast]]
- **Visual Map:** [[AD.canvas]]
