# AD_Notes

Active Directory Red-Team & Security Assessment knowledge base built around [AD.canvas](AD.canvas) and organized as an interconnected Obsidian vault.

## Kill-Chain Overview

```mermaid
flowchart LR
    M0["M0: Start State"] --> P1["1. Recon & Enum"] --> M1["M1: Attack Map"]
    M1 --> P2["2. Initial Access"] --> M2["M2: Foothold"]
    M2 --> P3["3. Credential Access"] --> M3["M3: Secrets"]
    M3 --> P4["4. Privilege Escalation"] --> M4["M4: Tier-0 / DA"]
    M4 --> P5["5. Lateral Movement"] --> M5["M5: DC Access"]
    M5 --> P6["6. Persistence & Dominance"] --> M6["M6: Forest Control"]
    M6 --> P7["7. Cross-Forest & Cloud"] --> M7["M7: Hybrid Pivot"]
```

## Vault Structure

| Path | Contents | Count |
|---|---|---|
| `AD.canvas` | Full interactive attack flowchart (phases, milestones, techniques, tools, and flow edges) | 1 |
| `00-MOCs/` | Maps of Content for the master flow, Phases 1-7, sub-pipelines 4a-4c, and the toolkit | 12 |
| `01-Milestones/` | Progression checkpoints (`M0` through `M7`) with prerequisites, checks, decisions, and exit criteria | 8 |
| `02-Techniques/` | Atomic technique notes covering affected attributes, mechanics, commands, impact, and detection | 69 |
| `03-Tools/` | Tool notes grouped by category with capabilities, syntax, OPSEC notes, and technique backlinks | 55 |

## Note Structure & Conventions

- **Start Point:** Open [`AD.canvas`](AD.canvas) for the visual graph or [`00-MOCs/00 - Active Directory Attack Flow Map.md`](00-MOCs/00%20-%20Active%20Directory%20Attack%20Flow%20Map.md) for linear navigation.
- **Metadata:** Every note includes YAML frontmatter (`note_id`, `type`, `phase`, `mitre`, `impact_tier`, `state_modifying`, `tools`, `canvas_node_id`, `tags`).
- **Connections:** Every note ends with a `## Connections` section linking upstream prerequisites, downstream next steps, related concepts, tools, and `AD.canvas`.
- **Impact Tiers:** `tier-0` (forest/domain dominance), `standard` (core techniques), `moc` (phase index), `milestone` (gateways), `tool` (assessment utilities).

## Operational Safety

Techniques marked `state_modifying: true` (`noPac`, `ResetNightmare`, `DCShadow`, `AdminSDHolder`, `ESC4`, `ESC7`, `ESC14`, `SID History`, `RBCD`, `Shadow Credentials`, `GPO abuse`, `DNSAdmins`, `ACL abuse`) alter Active Directory objects, ACLs, or templates. Snapshot original values before testing and restore state immediately afterward.

> Intended strictly for authorized security assessments, lab environments (e.g., GOAD), and defensive engineering.
