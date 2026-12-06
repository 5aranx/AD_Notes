---
note_id: AD-M5
title: "M5: Multi-Host / DC Access"
type: milestone
impact_tier: milestone
canvas_node_id: ab057cef077d
tags: [active-directory, milestone]
aliases: ["M5: Multi-Host / DC Access"]
---

# M5: Multi-Host / DC Access

**Gained:** Remote Execution

Lateral execution across servers and Domain Controllers.

### Entry Prerequisites
- Privileged credentials, NT hashes, AES keys, or Kerberos tickets from [[M3 - Harvested Secrets]] or [[M4 - Tier-0 - Domain Admin]].

### Verification & Readiness Checks
- Verify remote execution capability (SMB, WMI, WinRM, or RDP) on target servers and Domain Controllers.
- Confirm whether Credential Guard, Protected Users, or NTLM restrictions block specific lateral protocols.

### Decision Paths
- **Domain Controller access achieved:** Extract `krbtgt` / CA keys or validate Tier-0 dominance mechanisms in Phase 6.
- **Hybrid / Identity server reached (e.g., Entra Connect, ADFS, trust bridge):** Pivot into Phase 7 cross-forest or cloud paths.

### Exit Criteria
- Verified multi-host and Domain Controller execution paths documented with authentication protocols used (Kerberos vs NTLM).

### OPSEC & Telemetry Considerations
Prefer WMI or WinRM with Kerberos (`-k`) over service-creation tools (`psexec`, Event 7045) to minimize disk and service telemetry.

---

## Connections
- **Parent MOC:** [[00 - Active Directory Attack Flow Map]]
- **Upstream / Prerequisites:** [[WMI - WinRM - SMB remote execution]] *(remote shell)*, [[Fileless WMI event-subscription execution]] *(WMI persistence)*, [[RDP lateral movement & session hijacking]] *(GUI / hijack)*
- **Downstream / Next Steps:** [[DCSync]] *(replication)*, [[AdminSDHolder - SDProp persistence]] *(SDProp)*, [[DCShadow]] *(rogue DC)*, [[Skeleton key]] *(LSASS patch)*, [[SID history injection]] *(SID inject)*
- **Visual Map:** [[AD.canvas]]
