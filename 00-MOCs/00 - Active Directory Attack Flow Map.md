---
note_id: AD-000
title: "Active Directory Attack Flow Map"
type: hub_moc
tags: [active-directory, moc, index]
---

# Active Directory Attack Flow Map
**Authorized Red-Team & Assessment Flowchart** (GOAD / Lab / Scoped Engagements)

### How to Read This Flowchart (Left -> Right)
- **Gold Gateways (`M0` - `M7`)**: Progression milestones between each kill-chain stage.
- **Purple Headers (`1` - `7`)**: Kill-chain stage objectives, exit criteria, and master commands.
- **Cyan Cards**: Standard attack techniques (concept, Mermaid diagram, step-by-step commands, detection).
- **Red Cards**: High-impact Tier-0 dominance / persistence techniques (`DCSync`, `Golden/Diamond/Silver`, `noPac`, `DCShadow`, `AAD Connect`).
- **Green Cards (Bottom)**: 55 assessment tools grouped by category with `Used by` cross-references.

> **[!] Operational Safety**: `noPac`, `ResetNightmare`, `DCShadow`, `AdminSDHolder`, `ESC4/ESC7`, and `SID History` writes modify AD state. Snapshot before and restore after.

---
## Kill-Chain Phases
1. [[01 - Reconnaissance & Enumeration]] -> [[M1 - Target Attack Map]]
2. [[02 - Initial Access & Foothold]] -> [[M2 - Domain Foothold]]
3. [[03 - Credential Access]] -> [[M3 - Harvested Secrets]]
4. [[04 - Domain Privilege Escalation]] -> [[M4 - Tier-0 - Domain Admin]]
   - [[04a - ACL, GPO, DNS & Sites Abuse]]
   - [[04b - Delegation, Kerberos & Machine Quota]]
   - [[04c - AD CS Exploitation Pipeline]]
5. [[05 - Lateral Movement]] -> [[M5 - Multi-Host - DC Access]]
6. [[06 - Domain Persistence & Dominance]] -> [[M6 - Domain Dominance]]
7. [[07 - Cross-Forest, Hybrid & Cloud Pivot]] -> [[M7 - Hybrid & Cloud Pivot]]

## Progression Milestones
- [[M0 - Start State]]
- [[M1 - Target Attack Map]]
- [[M2 - Domain Foothold]]
- [[M3 - Harvested Secrets]]
- [[M4 - Tier-0 - Domain Admin]]
- [[M5 - Multi-Host - DC Access]]
- [[M6 - Domain Dominance]]
- [[M7 - Hybrid & Cloud Pivot]]

## Toolkit & Visual Canvas
- [[08 - Offensive & Assessment Toolkit]] (55 tools)
- [[AD.canvas]] (Interactive Obsidian Canvas Flowchart)
