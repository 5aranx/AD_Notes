---
note_id: AD-T-18
title: "PowerSploit"
type: tool
impact_tier: tool
canvas_node_id: 159b2e3168bb
tags: [active-directory, tool]
---

# PowerSploit

**Category:** `Recon`  |  **Platform:** `C# / PowerShell / Python / Go`  |  **Repository:** [PowerShellMafia/PowerSploit](https://github.com/PowerShellMafia/PowerSploit)

---

### Overview & Assessment Role
PowerShell AD recon/ACL manipulation. `Get-DomainObjectAcl`, `Add-ObjectAcl`, `Set-DomainObject`.

### Key Commands & Flags
```text
Get-DomainObjectAcl
Add-ObjectAcl
Set-DomainObject
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (7 Techniques)
- [[ACL abuse (GenericAll - WriteDACL - ForceChangePassword)]]
- [[AdminSDHolder - SDProp persistence]]
- [[DNSAdmins service control]]
- [[LAPS - gMSA readable-password discovery]]
- [[LDAP - ADSI enumeration]]
- [[AD Sites & Services ACL abuse]]
- [[Domain & forest trust mapping]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[ADCollector]], [[adPEAS]], [[ADRecon]], [[LAPSToolkit]], [[ADSearch]], [[ldapsearch-ad]], [[SauronEye]], [[Snaffler]], [[windapsearch]]
- **Visual Map:** [[AD.canvas]]
