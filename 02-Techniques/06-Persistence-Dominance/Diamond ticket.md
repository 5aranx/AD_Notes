---
note_id: AD-6-01
title: "Diamond ticket"
type: technique
phase: persist
mitre: [T1558.001]
impact_tier: tier-0
state_modifying: false
tools: [rubeus]
canvas_node_id: d10b524d0c7d
tags: [active-directory, technique, phase/persist, mitre/T1558.001, tier-0]
---

# Diamond ticket

**MITRE:** `T1558.001`  |  **Phase:** `persist`  |  **Tools:** `rubeus`
> **Detection:** Subtle, hard-to-spot field inconsistencies on an otherwise valid TGT.

---

### Affected object / attribute
**A legitimate TGT** whose **PAC is modified and re-signed** with the `krbtgt` key.

### Concept (deep)
Request a **real TGT**, modify its PAC (groups, user), and **re-sign**. Because the TGT request is real, a **4768 is logged**, making it harder to distinguish from normal traffic than a from-scratch Golden Ticket.

### Commands
```bash
Rubeus.exe diamond /tgtdeleg /ticketuser:administrator \
  /ticketuserid:500 /groups:512
```

### Detection
**4768 followed by 4769** for a user whose **PAC group membership exceeds AD truth**; PAC validation anomalies.

---

## Connections
- **Parent MOC:** [[06 - Domain Persistence & Dominance]]
- **Upstream / Prerequisites:** [[DCSync]] *(krbtgt AES)*
- **Downstream / Next Steps:** [[M6 - Domain Dominance]] *(PAC-clean TGT)*
- **Related Concepts:** [[Golden ticket]], [[Silver ticket]], [[DCSync]]
- **Tools Used:** [[Rubeus]]
- **Visual Map:** [[AD.canvas]]
