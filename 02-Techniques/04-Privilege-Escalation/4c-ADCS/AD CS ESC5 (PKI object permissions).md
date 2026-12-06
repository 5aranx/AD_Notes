---
note_id: AD-4C-10
title: "AD CS ESC5 (PKI object permissions)"
type: technique
phase: privesc
mitre: [T1649]
impact_tier: standard
state_modifying: false
tools: [certipy, certify]
canvas_node_id: f0217200cd29
tags: [active-directory, technique, phase/privesc, mitre/T1649]
---

# AD CS ESC5 (PKI object permissions)

**MITRE:** `T1649`  |  **Phase:** `privesc`  |  **Tools:** `certipy`, `certify`
> **Detection:** Audit security descriptors and writes on enterprise PKI configuration objects, CA objects, OIDs and trust stores.

---

### Affected object / attribute
**PKI objects**: CA object, OID containers, **`NTAuthCertificates`**, and the `CN=Public Key Services` subtree.

### Concept (deep)
Weak ACLs on PKI objects allow the attacker to **alter trust** or enrol as anyone. The discipline is the same as ESC4: **modify → exploit → restore**.

### Commands
```bash
# Enumerate ACLs on the PKI container
Get-DomainObjectAcl -SearchBase "CN=Public Key Services,CN=Services,CN=Configuration,DC=corp,DC=local" -ResolveGUIDs
```

### Detection
**5136** on `CN=Public Key Services` subtree; restrict write rights to Tier-0.

---

## Connections
- **Parent MOC:** [[04c - AD CS Exploitation Pipeline]]
- **Downstream / Next Steps:** [[AD CS ESC11 (RPC enrollment relay exposure)]] *(PKI / RPC relay)*
- **Related Concepts:** [[AD CS ESC4 (template ACL control)]], [[AD CS ESC7 (CA management rights)]]
- **Tools Used:** [[Certipy]], [[Certify]]
- **Visual Map:** [[AD.canvas]]
