<div align="center">

# AD_Notes

### Active Directory Attack Flow & Assessment Knowledge Base

**An interconnected Active Directory red-team and defensive assessment knowledge base built alongside [`AD.canvas`](AD.canvas).**

Maps the complete enterprise AD kill chain from initial unauthenticated reconnaissance (`M0`) through domain dominance (`M6`) and hybrid/cloud pivoting (`M7`), combining 69 atomic technique playbooks, 8 progression milestones, 12 phase maps, and 55 assessment tools into a single navigable Obsidian vault.

[Live Canvas](https://5aranx.github.io/AD_Notes/) ·
[Executive Summary](#executive-summary) ·
[Architecture](#architecture) ·
[Kill-Chain Taxonomy](#kill-chain-taxonomy) ·
[Repository Structure](#repository-structure) ·
[Note Anatomy](#note-anatomy) ·
[Quick Start](#quick-start) ·
[Operational Safety](#operational-safety)

</div>

---

## Executive Summary

Active Directory assessments rarely fail from a lack of tools—they fail when operators lose track of prerequisites, state changes, detection surfaces, and pivot options across complex trust and privilege graphs.

`AD_Notes` pairs a visual attack flowchart ([`AD.canvas`](AD.canvas)) with **144 structured Markdown notes** designed for fast lookup during authorized engagements, lab practice (such as GOAD), and purple-team detection engineering. Every technique is documented with its affected AD object or attribute, underlying protocol mechanics, execution commands, defensive telemetry (Windows Event IDs / Sysmon), and bidirectional `[[Connections]]` to upstream prerequisites, downstream targets, and required tooling.

---

## Architecture

The vault mirrors the left-to-right progression of [`AD.canvas`](AD.canvas), connecting high-level phase maps (`00-MOCs/`) through state gateways (`01-Milestones/`) into atomic execution notes (`02-Techniques/`) and tool references (`03-Tools/`).

```text
                        ┌────────────────────────────────────┐
                        │   00 - Active Directory Flow Map   │
                        │          & AD.canvas (Visual)      │
                        └─────────────────┬──────────────────┘
                                          │
  M0 ──> [1. Recon] ──> M1 ──> [2. Initial Access] ──> M2 ──> [3. Credential Access] ──> M3
                                                                                        │
  ┌─────────────────────────────────────────────────────────────────────────────────────┘
  ▼
[4. Domain Privilege Escalation]
  ├── 4a. ACL, GPO, DNS & Sites Abuse
  ├── 4b. Delegation, Kerberos & Machine Quota
  └── 4c. AD CS Exploitation Pipeline (ESC1–ESC17 & Certighost)
  │
  ▼
  M4 ──> [5. Lateral Movement] ──> M5 ──> [6. Persistence & Dominance] ──> M6 ──> [7. Hybrid / Cloud Pivot] ──> M7
```

---

## Kill-Chain Taxonomy

| Phase | Milestone Gateway | Focus & Scope | Notes | Entry Point |
|---|---|---|---|---|
| **1. Recon & Enumeration** | `M0` → `M1` | Unauthenticated sweeps, LDAP/ADSI, BloodHound, ADCS, LAPS/gMSA, sessions, trusts | 6 | [01 - Reconnaissance & Enumeration](00-MOCs/01%20-%20Reconnaissance%20&%20Enumeration.md) |
| **2. Initial Access & Foothold** | `M1` → `M2` | Coercion & NTLM relay, NTLM reflection, CNAME relay, password spraying, AS-REP, Kerberoasting | 6 | [02 - Initial Access & Foothold](00-MOCs/02%20-%20Initial%20Access%20&%20Foothold.md) |
| **3. Credential Access** | `M2` → `M3` | LSASS, SAM/LSA, NTDS.dit, DPAPI, Kerberos tickets, GPP, Timeroasting, dMSA Ouroboros | 8 | [03 - Credential Access](00-MOCs/03%20-%20Credential%20Access.md) |
| **4. Privilege Escalation** | `M3` → `M4` | Unified escalation hub covering 4a, 4b, and 4c pipelines | 29 | [04 - Domain Privilege Escalation](00-MOCs/04%20-%20Domain%20Privilege%20Escalation.md) |
| — **4a. ACL, GPO, DNS & Sites** | — | GenericAll/WriteDACL, GPO abuse, DNSAdmins, Sites & Services ACLs, ResetNightmare | 5 | [04a - ACL, GPO, DNS & Sites Abuse](00-MOCs/04a%20-%20ACL,%20GPO,%20DNS%20&%20Sites%20Abuse.md) |
| — **4b. Delegation & Kerberos** | — | MAQ, Unconstrained, Constrained (S4U), RBCD, noPac, Shadow Credentials | 6 | [04b - Delegation, Kerberos & Machine Quota](00-MOCs/04b%20-%20Delegation,%20Kerberos%20&%20Machine%20Quota.md) |
| — **4c. AD CS Pipeline** | — | Complete ESC1–ESC17 taxonomy overview, attack chains, and Certighost | 18 | [04c - AD CS Exploitation Pipeline](00-MOCs/04c%20-%20AD%20CS%20Exploitation%20Pipeline.md) |
| **5. Lateral Movement** | `M4` → `M5` | Pass-the-Hash, Overpass-the-Hash, Pass-the-Ticket, WMI/WinRM/SMB, Fileless WMI, RDP | 6 | [05 - Lateral Movement](00-MOCs/05%20-%20Lateral%20Movement.md) |
| **6. Persistence & Dominance** | `M5` → `M6` | DCSync, Golden/Diamond/Silver tickets, Golden Cert, ESC12, DCShadow, Skeleton Key, AdminSDHolder, SID History | 10 | [06 - Domain Persistence & Dominance](00-MOCs/06%20-%20Domain%20Persistence%20&%20Dominance.md) |
| **7. Cross-Forest & Cloud** | `M6` → `M7` | Inter-forest trust tickets, Entra Connect extraction, PRT pivoting, Pass-the-Passkey | 4 | [07 - Cross-Forest, Hybrid & Cloud Pivot](00-MOCs/07%20-%20Cross-Forest,%20Hybrid%20&%20Cloud%20Pivot.md) |
| **Toolkit** | All Phases | Categorized reference for 55 assessment tools with technique backlinks | 55 | [08 - Offensive & Assessment Toolkit](00-MOCs/08%20-%20Offensive%20&%20Assessment%20Toolkit.md) |

---

## Repository Structure

```text
AD_Notes/
├── AD.canvas                           # Full interactive Obsidian Canvas flowchart (164 nodes, 97 edges)
├── README.md                           # Repository documentation
├── 00-MOCs/                            # 12 Maps of Content (master index, phases 1–7, 4a–4c, toolkit)
├── 01-Milestones/                      # 8 gateway checkpoints (M0–M7) with validation & exit criteria
├── 02-Techniques/                      # 69 atomic technique playbooks
│   ├── 01-Recon/                       #   6 enumeration notes
│   ├── 02-Initial-Access/              #   6 foothold notes
│   ├── 03-Credential-Access/           #   8 credential harvesting notes
│   ├── 04-Privilege-Escalation/
│   │   ├── 4a-ACL-GPO-DNS-Sites/       #   5 directory/service abuse notes
│   │   ├── 4b-Delegation-Kerberos-MAQ/ #   6 Kerberos & delegation notes
│   │   └── 4c-ADCS/                    #   18 AD CS notes (ESC1–ESC17 & Certighost)
│   ├── 05-Lateral-Movement/            #   6 lateral execution notes
│   ├── 06-Persistence-Dominance/       #   10 forest dominance & persistence notes
│   └── 07-Cross-Forest-Cloud/          #   4 trust & hybrid/cloud pivot notes
└── 03-Tools/                           # 55 tool notes organized across 12 categories
    ├── ADCS/                           #   Certipy, Certify, certsync, ForgeCert, PKINITtools
    ├── Coercion/                       #   Coercer, DFSCoerce, PetitPotam, ShadowCoerce, mitm6
    ├── Cracking/                       #   hashcat
    ├── Credential-Access/              #   DonPAPI, dploot, impacket, mimikatz, Timeroast
    ├── Graph/                          #   BloodHound, BloodHound.py, SharpHound, RustHound-CE, GoodHound, ImproHound
    ├── Hybrid-Cloud/                   #   AADInternals, ROADtools
    ├── Initial-Access/                 #   Inveigh, kerbrute, Responder
    ├── Kerberos/                       #   Rubeus, kekeo, krbrelayx, minikerberos
    ├── Lateral-Movement/               #   NetExec, CrackMapExec, evil-winrm
    ├── Privilege-Escalation/           #   bloodyAD, GPOddity, Powermad, pywhisker, rbcd-attack, SharpGPOAbuse, Whisker
    ├── Recon/                          #   ADCollector, adPEAS, ADRecon, ADSearch, LAPSToolkit, PowerSploit, etc.
    └── Reference/                      #   AD-Attack-Defense, Active-Directory-Exploitation-Cheat-Sheet, PayloadsAllTheThings, PurpleKnight
```

---

## Note Anatomy

Every note uses consistent YAML frontmatter and section structure for both human reading and Obsidian Dataview/Graph queries:

- **Frontmatter:** `note_id`, `title`, `type` (`hub_moc` | `phase_moc` | `milestone` | `technique` | `tool`), `phase`, `mitre`, `impact_tier` (`tier-0` | `standard` | `milestone` | `moc` | `tool`), `state_modifying`, `tools`, `canvas_node_id`, and `tags`.
- **Techniques (`02-Techniques/`):** Affected object/attribute, deep mechanics, Mermaid sequence/flow diagrams, command references, impact summary, detection telemetry (Event IDs / Sysmon / hardening), and `## Connections`.
- **Milestones (`01-Milestones/`):** Current state gained, entry prerequisites, readiness checks, decision branches, exit criteria, OPSEC notes, and `## Connections`.
- **Tools (`03-Tools/`):** Category, platform, upstream repository link, operational & detection caveats, command patterns, explicit `[[Technique]]` backlinks under `Used By`, and `## Connections`.

---

## Quick Start

```bash
git clone https://github.com/5aranx/AD_Notes.git
```

1. Open **Obsidian** → **Open folder as vault** → select `AD_Notes/`.
2. Start visually with [`AD.canvas`](AD.canvas), or linearly via [`00-MOCs/00 - Active Directory Attack Flow Map.md`](00-MOCs/00%20-%20Active%20Directory%20Attack%20Flow%20Map.md).
3. Use Obsidian's **Graph View** or **Backlinks** pane to trace prerequisites, tool usage, and pivot paths across phases.

---

## Operational Safety

> [!WARNING]
> **State-Modifying Techniques:** Playbooks flagged with `state_modifying: true` (`noPac`, `ResetNightmare`, `DCShadow`, `AdminSDHolder`, `ESC4`, `ESC7`, `ESC14`, `SID History`, `RBCD`, `Shadow Credentials`, `GPO abuse`, `DNSAdmins`, and `ACL abuse`) modify Active Directory objects, ACLs, or certificate templates. Snapshot or record original descriptors and attributes before execution and restore them immediately after verification.

> [!NOTE]
> Intended strictly for authorized security assessments, isolated lab environments (e.g., GOAD), and defensive detection engineering.
