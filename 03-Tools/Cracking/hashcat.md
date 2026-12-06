---
note_id: AD-T-47
title: "hashcat"
type: tool
impact_tier: tool
canvas_node_id: 1727fd0feb77
tags: [active-directory, tool]
---

# hashcat

**Category:** `Cracking`  |  **Platform:** `C / OpenCL / CUDA (Linux & Windows)`  |  **Repository:** [hashcat/hashcat](https://github.com/hashcat/hashcat)

---

### Overview & Assessment Role
Offline cracking. Modes: **13100** Kerberoast, **18200** AS-REP, **31300** Timeroast, **1000** NTLM, **5500** NetNTLMv2.

### Key Commands & Flags
Refer to the upstream repository documentation and linked technique notes for syntax and flags.

### Operational & Detection Notes
Monitor LDAP/SMB/Kerberos query volume and host process telemetry when executing across broad target ranges.

### Used By (3 Techniques)
- [[AS-REP roasting]]
- [[Kerberoasting]]
- [[Timeroasting]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Visual Map:** [[AD.canvas]]
