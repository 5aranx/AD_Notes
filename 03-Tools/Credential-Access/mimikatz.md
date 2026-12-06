---
note_id: AD-T-37
title: "mimikatz"
type: tool
impact_tier: tool
canvas_node_id: 8209b042392a
tags: [active-directory, tool]
---

# mimikatz

**Category:** `Credential Access`  |  **Platform:** `Python / C++ (Linux & Windows)`  |  **Repository:** [gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz)

---

### Overview & Assessment Role
Credential/ticket/DC toolkit: `sekurlsa::logonpasswords`, `lsadump::dcsync`, `kerberos::golden|ptt`, `lsadump::dcshadow`, `misc::skeleton`. Tier-0 noise; heavily signatured.

### Key Commands & Flags
```text
sekurlsa::logonpasswords
lsadump::dcsync
kerberos::golden|ptt
lsadump::dcshadow
misc::skeleton
```

### Operational & Detection Notes
This tool can modify directory/host state or produce high-severity Tier-0 telemetry. Snapshot target state before execution and clean up artifacts immediately after validation.

### Used By (12 Techniques)
- [[DCShadow]]
- [[DCSync]]
- [[DPAPI - credential-vault decryption]]
- [[Golden ticket]]
- [[LSASS memory dumping]]
- [[Overpass-the-hash]]
- [[Pass-the-ticket]]
- [[SID history injection]]
- [[Silver ticket]]
- [[Skeleton key]]
- [[Kerberos ticket extraction]]
- [[Inter-forest trust-ticket abuse]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DonPAPI]], [[dploot]], [[impacket]], [[Timeroast]]
- **Visual Map:** [[AD.canvas]]
