---
note_id: AD-T-10
title: "bloodyAD"
type: tool
impact_tier: tool
canvas_node_id: 4868fbbb35e1
tags: [active-directory, tool]
---

# bloodyAD

**Category:** `Privilege Escalation`  |  **Platform:** `Python / C# / PowerShell`  |  **Repository:** [CravateRouge/bloodyAD](https://github.com/CravateRouge/bloodyAD)

---

### Overview & Assessment Role
AD ACL/attribute manipulation CLI. `bloodyAD -d corp.local -u u -p p set owner|set password|add groupMember|add shadowCredentials|add rbcd`. Use for precise ACL exploitation and **cleanup**.

### Key Commands & Flags
```text
bloodyAD -d corp.local -u u -p p set owner|set password|add groupMember|add shadowCredentials|add rbcd
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (2 Techniques)
- [[ACL abuse (GenericAll - WriteDACL - ForceChangePassword)]]
- [[AD Sites & Services ACL abuse]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[GPOddity]], [[Powermad]], [[rbcd-attack]], [[SharpGPOAbuse]], [[pywhisker]], [[Whisker]]
- **Visual Map:** [[AD.canvas]]
