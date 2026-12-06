---
note_id: AD-T-07
title: "Certify"
type: tool
impact_tier: tool
canvas_node_id: e31634ce207e
tags: [active-directory, tool]
---

# Certify

**Category:** `ADCS`  |  **Platform:** `Python / C# (Windows & Linux)`  |  **Repository:** [GhostPack/Certify](https://github.com/GhostPack/Certify)

---

### Overview & Assessment Role
Windows C# ADCS enumeration/exploitation. `Certify.exe find /vulnerable`, `Certify.exe request`.

### Key Commands & Flags
```text
Certify.exe find /vulnerable
Certify.exe request
```

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (15 Techniques)
- [[ADCS template & CA enumeration]]
- [[ADCS ESC1]]
- [[AD CS ESC10 (weak certificate mapping)]]
- [[AD CS ESC13 (issuance-policy group mapping)]]
- [[AD CS ESC14 (explicit certificate mapping)]]
- [[AD CS ESC15 (legacy template application policy)]]
- [[AD CS ESC16 (CA security-extension suppression)]]
- [[AD CS ESC2 (broad certificate purpose)]]
- [[AD CS ESC3 (enrollment-agent policy)]]
- [[AD CS ESC4 (template ACL control)]]
- [[AD CS ESC5 (PKI object permissions)]]
- [[AD CS ESC6 (CA-wide SAN policy)]]
- [[AD CS ESC7 (CA management rights)]]
- [[AD CS ESC9 (missing security extension)]]
- [[AD CS ESC taxonomy overview]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Certipy]], [[certsync]], [[ForgeCert]], [[PKINITtools]]
- **Visual Map:** [[AD.canvas]]
