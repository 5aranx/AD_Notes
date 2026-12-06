---
note_id: AD-T-08
title: "Certipy"
type: tool
impact_tier: tool
canvas_node_id: 8f437bdc8f4e
tags: [active-directory, tool]
---

# Certipy

**Category:** `ADCS`  |  **Platform:** `Python / C# (Windows & Linux)`  |  **Repository:** [ly4k/Certipy](https://github.com/ly4k/Certipy)

---

### Overview & Assessment Role
ADCS toolkit. `certipy find|req|auth|ca|template|forge`. Primary ESC tool. Caveat: `template`/`ca` actions are **state-changing**.

### Key Commands & Flags
```text
certipy find|req|auth|ca|template|forge
template
ca
```

### Operational & Detection Notes
This tool can modify directory/host state or produce high-severity Tier-0 telemetry. Snapshot target state before execution and clean up artifacts immediately after validation.

### Used By (22 Techniques)
- [[ADCS template & CA enumeration]]
- [[ADCS ESC1]]
- [[AD CS ESC10 (weak certificate mapping)]]
- [[AD CS ESC11 (RPC enrollment relay exposure)]]
- [[AD CS ESC12 (CA signing-key exposure)]]
- [[AD CS ESC13 (issuance-policy group mapping)]]
- [[AD CS ESC14 (explicit certificate mapping)]]
- [[AD CS ESC15 (legacy template application policy)]]
- [[AD CS ESC16 (CA security-extension suppression)]]
- [[AD CS ESC17 (Server Auth + enrollee-supplied SAN)]]
- [[AD CS ESC2 (broad certificate purpose)]]
- [[AD CS ESC3 (enrollment-agent policy)]]
- [[AD CS ESC4 (template ACL control)]]
- [[AD CS ESC5 (PKI object permissions)]]
- [[AD CS ESC6 (CA-wide SAN policy)]]
- [[AD CS ESC7 (CA management rights)]]
- [[ADCS ESC8 (NTLM relay to CA web enrollment)]]
- [[AD CS ESC9 (missing security extension)]]
- [[AD CS ESC taxonomy overview]]
- [[Certighost]]
- [[Golden certificate (CA key theft)]]
- [[Shadow Credentials attack]]

---

## Connections
- **Parent MOC:** [[08 - Offensive & Assessment Toolkit]]
- **Related Tools:** [[Certify]], [[certsync]], [[ForgeCert]], [[PKINITtools]]
- **Visual Map:** [[AD.canvas]]
