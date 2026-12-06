---
note_id: AD-T-36
title: "impacket"
type: tool
impact_tier: tool
canvas_node_id: 7f2cba29a49f
tags: [active-directory, tool]
---

# impacket

**Category:** `Credential Access`  |  **Platform:** `Python / C++ (Linux & Windows)`  |  **Repository:** [fortra/impacket](https://github.com/fortra/impacket)

---

### Overview & Assessment Role
Python protocol suite: `secretsdump`, `psexec`, `wmiexec`, `smbexec`, `GetUserSPNs`, `GetNPUsers`, `ticketer`, `getST`, `ntlmrelayx`, `addcomputer`, `findDelegation`. The core toolkit.

### Key Commands & Flags
```text
secretsdump
psexec
wmiexec
smbexec
GetUserSPNs
GetNPUsers
ticketer
getST
ntlmrelayx
addcomputer
findDelegation
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (17 Techniques)
- [[ACL abuse (GenericAll - WriteDACL - ForceChangePassword)]]
- [[ADCS ESC8 (NTLM relay to CA web enrollment)]]
- [[AS-REP roasting]]
- [[Kerberos CNAME-abuse relay to ADCS (ESC8)]]
- [[Coerced authentication to NTLM relay]]
- [[Constrained delegation abuse (S4U2Self - S4U2Proxy)]]
- [[DCSync]]
- [[Kerberoasting]]
- [[MachineAccountQuota abuse]]
- [[noPac (sAMAccountName spoofing)]]
- [[NTDS.dit extraction]]
- [[NTLM reflection]]
- [[Pass-the-hash]]
- [[Resource-Based Constrained Delegation (RBCD)]]
- [[SAM - LSA secrets dump]]
- [[Inter-forest trust-ticket abuse]]
- [[WMI - WinRM - SMB remote execution]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[DonPAPI]], [[dploot]], [[mimikatz]], [[Timeroast]]
- **Visual Map:** [[AD.canvas]]
