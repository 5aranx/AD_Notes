---
note_id: AD-M2
title: "M2: Domain Foothold"
type: milestone
impact_tier: milestone
canvas_node_id: 7a094dd42416
tags: [active-directory, milestone]
aliases: ["M2: Domain Foothold"]
---

# M2: Domain Foothold

**Gained:** Valid Domain User

Low-privilege credentials or relay access to target hosts.

### Entry Prerequisites
- Target attack map established in [[M1 - Target Attack Map]].
- At least one viable initial access vector identified (roastable hash, weak password, unauthenticated relay target, or coercion path).

### Verification & Readiness Checks
- Confirm credential validity without triggering lockouts (`nxc smb <dc> -u <user> -p <pass>`).
- Confirm group memberships, local admin access on member hosts, and whether the principal is subject to Protected Users or MFA.

### Decision Paths
- **Valid user credentials obtained:** Expand authenticated enumeration (AD CS, ACLs, delegation, BloodHound) and hunt host-level secrets in Phase 3.
- **Relay / machine foothold obtained:** Check local SAM/LSA/DPAPI/LSASS secrets or pivot into delegation/ADCS paths.

### Exit Criteria
- Authenticated domain context (valid user/machine credentials, Kerberos TGT, or host shell) verified against a DC or member server.

### OPSEC & Telemetry Considerations
Authenticate via Kerberos where possible to blend with normal traffic; avoid repeated failed logons (Event 4625) and keep relay listeners scoped strictly to authorized targets.

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[NTLM reflection]] *(host shell)*, [[Kerberos CNAME-abuse relay to ADCS (ESC8)]] *(cert / auth)*, [[Password spraying]] *(valid creds)*, [[AS-REP roasting]] *(cracked TGT)*, [[Kerberoasting]] *(cracked TGS)*
- **Downstream / Next Steps:** [[LSASS memory dumping]] *(local admin)*, [[SAM - LSA secrets dump]] *(SYSTEM)*, [[Kerberos ticket extraction]] *(Kerberos cache)*, [[DPAPI - credential-vault decryption]] *(user vaults)*
- **Visual Map:** [[AD.canvas]]
