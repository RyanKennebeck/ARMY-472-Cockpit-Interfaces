# ARMY-472: Integrated Cockpit Interfaces

**Hacking for Defense (H4D) — Indiana University Bloomington, Spring 2025**

## Problem Statement

Apache helicopter pilots must consult external ATAK tablets mid-flight because position and threat data cannot reach native cockpit displays (TSD, MPD, HDU/monocle), creating dangerous heads-down time during high-tempo operations. Root causes include incompatible data formats across Link 16, JBCP, and ATAK, compounded by SIPR/NIPR network isolation, ITAR constraints, and slow Army acquisition cycles.

## Team

| Role | Name | Contact |
|------|------|---------|
| Student POC / Team Captain | Ryan Kennebeck (Los) | rkennebe@iu.edu |
| Team Member | Rocco Micciche | — |
| Team Member | Nikhil Patel | — |
| Sponsor | LTC Benjamin McDaniel | benjamen.a.mcdaniel.mil@army.mil |
| Instructor | David Wild | — |

## Proposed Solution: ITPL (Integrated Tactical Prioritization Layer)

The ITPL is a filtering and prioritization architecture designed to bridge the gap between ATAK and Apache-native cockpit displays. It operates on three core principles:

1. **Format Translation** — Converts ATAK's Cursor on Target (CoT) data into Apache-native J-series messages via TRAX format conversion
2. **Urgency Tagging & Role Filtering** — Tags incoming data by urgency and filters based on mission phase and crew role (CPG vs. pilot)
3. **Cross-Domain Routing** — Routes translated messages across the NIPR-to-SIPR boundary via airborne ATNE mesh relays and BATS-D Link 16 directly into cockpit displays

### Architecture Overview

```
ATAK (NIPR)
    │
    ▼
┌─────────────────────┐
│  TRAX Translation   │  CoT → J-series / VMF
│  Engine             │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  ITPL Prioritization │  Urgency tagging
│  Layer               │  Role-based filtering
│                      │  Mission-phase profiles
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Cross-Domain        │  NSA-approved CDS
│  Solution (TACDS)    │  NIPR → SIPR bridge
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  ATNE Mesh Relay     │  Airborne physical relay
│  + BATS-D Link 16   │
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Apache Cockpit      │  TSD, MPD, HDU/Monocle
│  Displays            │
└─────────────────────┘
```

## Key Technical Findings

- **TRAX** confirms CoT-to-J-series and CoT-to-VMF translation capability with an Army-wide license, but cannot bridge the NIPR-to-SIPR classification boundary alone — that requires a separate NSA-approved Cross-Domain Solution (e.g., GD Mission Systems TACDS).
- **ATNE** is a physical airborne mesh relay, not a software component. This distinction matters for accurate solution framing.
- No Apache-specific or rotary-wing TRAX testing has been found as of the current research phase.
- The classification boundary (NIPR-to-SIPR) is the hardest constraint in the architecture.

## Repository Structure

```
army-472-cockpit-interfaces/
├── README.md                          # This file
├── docs/
│   ├── interviews/                    # SME interview transcripts
│   │   ├── LTC_Britten_20260218.md    # LTC Wyatt Britten interview
│   │   ├── Dan_Layman_20260218.md     # CW5 Dan Layman interview
│   │   └── Bernd_Knox_20260217.md     # Bernd Knox interview
│   ├── contacts/
│   │   └── sponsor_contacts.md        # 15 initial sponsor-provided contacts
│   └── technical/
│       └── link16_bft_questions.md    # Link 16 / BFT integration discussion questions
├── solution/
│   ├── itpl_architecture.md           # ITPL solution architecture detail
│   └── design_principles.md          # Core design principles and constraints
├── references/
│   └── glossary.md                    # Acronyms and terminology
└── assets/                            # Original source files (PDF/DOCX)
```

## Design Principles

1. **Scope Discipline** — Full cockpit redesign is out of scope. The bounded, actionable framing is a software-layer message translation and prioritization bridge — not hardware modification.
2. **The "$50M Trap"** — Hardware-level solutions should be avoided; the viable approach targets software and logic-layer tactical message prioritization and mission-phase adaptive display profiles.
3. **Role-Tailored, Proximity-Filtered Information** — Pilots need filtered, role-relevant data, not raw feeds. This is the core design principle driving the solution (per CW5 Dan Layman).
4. **Classification Boundary is the Hard Constraint** — TRAX handles format translation; the NIPR-to-SIPR gap requires a separate approved CDS.

## Key SMEs and Contacts

- **LTC Wyatt Britten** — Commander, 1-227 Attack Battalion
- **CW5 Dan Layman** — Standardization Pilot, 1st Air Cavalry BDE
- **Bernd Knox** — Retired CW5, historical Apache cockpit design experience
- **CW4 Drew Schloderer** — Senior WO, 1-227 AB
- **CW2 Joe Chapa** — Instructor Pilot, C Troop/7-17 ACS
- **CW3 Adam Starkey** — Aviation Mission Survivability Officer, 7-17 ACS
- **CPT Genevieve Martin** — Contact from Fort Cavazos visit
- **CW2 Paul D. Henry** — SME (async response)

## Adjacent Projects

- **ARMY-474: Dynamic Airspace Deconfliction** — Peer H4D team working on related airspace management challenges

## Key Activities Completed

- Site visit to Fort Cavazos (March 25–27, 2026): hangar tours, AH-64E simulator time, FARP visit, gunnery range observation
- 15+ SME interviews across pilots, commanders, engineers, and retirees
- TRAX capability assessment and cross-domain solution research
- Multiple weekly presentations and sponsor briefings
- Innovation Fund reimbursement documentation

## Technologies in Scope

| Technology | Description |
|-----------|-------------|
| ATAK / WinTAK | Android/Windows Tactical Assault Kit |
| CoT | Cursor on Target message format |
| TRAX | CoT-to-J-series/VMF translation engine |
| BATS-D | Battlefield Airborne Targeting System – Data (Link 16) |
| ATNE | Aerial Tiered Network Extension (physical mesh relay) |
| Link 16 | Tactical data exchange network |
| JBCP | Joint Battlefield Coordination Protocol |
| KMessage | Messaging format for BFT systems |
| TSD | Tactical Situation Display |
| MPD | Multi-Purpose Display |
| HDU | Helmet Display Unit (monocle) |
| TACDS | Tactical Cross-Domain Solution (GD Mission Systems) |

## License

This repository contains academic research conducted under the Hacking for Defense program at Indiana University Bloomington. Content is intended for educational and government research purposes.
