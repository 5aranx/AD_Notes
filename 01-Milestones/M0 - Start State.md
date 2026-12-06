---
note_id: AD-M0
title: "M0: Start State"
type: milestone
impact_tier: milestone
canvas_node_id: 672e95753c15
tags: [active-directory, milestone]
aliases: ["M0: Start State"]
---

# M0: Start State

**Position:** External / Internal Network

No valid domain credentials yet, or basic domain foothold.

### Entry Prerequisites
- Authorized assessment scope, target subnet/domain list, and rules of engagement confirmed.
- Network reachability to target Domain Controllers (TCP 53, 88, 135, 389, 445, 636) or internal segment access.
- Baseline DNS resolution configured to query the target domain's internal DNS servers.

### Verification & Readiness Checks
- Confirm DC IP resolution (`nslookup -type=SRV _ldap._tcp.dc._msdcs.corp.local`).
- Check anonymous/null-session exposure on SMB and LDAP.
- Verify whether SMB signing is required or disabled across discovered hosts.

### Decision Paths
- **Zero credentials:** Start with unauthenticated SMB/LDAP sweeps, DNS/trust discovery, and Kerberos user enumeration.
- **Low-privilege credential provided (assumed breach):** Validate account status and proceed immediately to full BloodHound, ADCS, and LAPS/gMSA mapping.

### Exit Criteria
- Confirmed list of reachable Domain Controllers, SMB signing posture, and valid domain naming context.
- Initial principal/user list or unauthenticated attack surface mapped.

### OPSEC & Telemetry Considerations
Avoid aggressive password guessing before checking domain lockout policy (`net accounts /domain` or LDAP `lockoutThreshold`). Prefer Kerberos pre-auth enumeration over NTLM failed logons (4625).

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[00 - Active Directory Attack Flow Map]] *(Begin Assessment)*
- **Downstream / Next Steps:** [[LDAP - ADSI enumeration]] *(LDAP/ADSI)*, [[Session & share reconnaissance]] *(SMB/RPC)*
- **Visual Map:** [[AD.canvas]]
