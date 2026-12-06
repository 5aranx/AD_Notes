---
note_id: AD-T-04
title: "BloodHound"
type: tool
impact_tier: tool
canvas_node_id: a480efc4a4c4
tags: [active-directory, tool]
---

# BloodHound

**Category:** `Graph`  |  **Platform:** `C# / Python / Rust / Web UI`  |  **Repository:** [SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound)

---

### Overview & Assessment Role
Graph analysis UI/back end. Import SharpHound/`bloodhound-python` zips. Key queries: **Shortest Paths to DA**, **Principals with DCSync**, **Shortest Paths to High Value**. Caveat: the **collector**, not the UI, generates detection.

### Key Commands & Flags
```text
bloodhound-python
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (4 Techniques)
- [[AdminSDHolder - SDProp persistence]]
- [[BloodHound graph collection]]
- [[DNSAdmins service control]]
- [[AD Sites & Services ACL abuse]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[BloodHound.py]], [[ImproHound]], [[GoodHound]], [[RustHound-CE]], [[SharpHound]]
- **Visual Map:** [[AD.canvas]]
