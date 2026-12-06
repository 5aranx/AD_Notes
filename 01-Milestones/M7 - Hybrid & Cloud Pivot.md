---
note_id: AD-M7
title: "M7: Hybrid & Cloud Pivot"
type: milestone
impact_tier: tier-0
canvas_node_id: cbf952579849
tags: [active-directory, milestone, tier-0]
aliases: ["M7: Hybrid & Cloud Pivot"]
---

# M7: Hybrid & Cloud Pivot

**Gained:** Multi-Forest & Entra ID

Inter-forest trust abuse, Entra Connect, PRT & cloud compromise.

### Entry Prerequisites
- Forest dominance ([[M6 - Domain Dominance]]) or access to inter-forest trust keys, Entra Connect server, or hybrid-joined endpoints.

### Verification & Readiness Checks
- Confirm bidirectional/outbound forest trust paths, SID filtering (`quarantined`) status, or Entra Connect sync account privileges.
- Verify PRT or FIDO2/passkey context if cloud/hybrid pivoting is in scope.

### Decision Paths
- **Inter-forest trust abuse:** Forge inter-realm TGTs (`ExtraSids` if SID filtering is disabled) or enumerate foreign ACL edges.
- **Hybrid Entra ID pivot:** Inspect Entra Connect sync credentials or use PRT/ROADtools/AADInternals to audit cloud tenant exposure.

### Exit Criteria
- Complete assessment across on-premises forest boundaries and hybrid cloud identity planes, with unified remediation guidance.

### OPSEC & Telemetry Considerations
Cloud/Entra ID actions generate Unified Audit Log and Entra Sign-in/Audit logs outside on-prem SIEM visibility; coordinate closely with defenders.

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[Entra ID PRT pivoting]] *(Entra Graph/PRT)*, [[Pass-the-passkey]] *(FIDO2 replay)*
- **Visual Map:** [[AD.canvas]]
