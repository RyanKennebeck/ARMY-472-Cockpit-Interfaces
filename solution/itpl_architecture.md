# ITPL: Integrated Tactical Prioritization Layer — Architecture Detail

## Overview

The ITPL is a software-layer architecture that bridges the gap between ATAK's rich tactical data and the Apache's native cockpit displays. It does not require hardware modification to the aircraft. Instead, it operates at the message-translation and prioritization layer, leveraging existing Army-licensed tools (TRAX), existing relay infrastructure (ATNE, BATS-D), and NSA-approved cross-domain solutions.

## Problem the ITPL Solves

Apache pilots currently carry ATAK tablets that display ground force positions, threat data, and tactical updates sourced from NIPR networks. This data cannot reach the cockpit's native displays (TSD, MPD, HDU) because:

1. **Format incompatibility** — ATAK uses Cursor on Target (CoT) XML; the cockpit accepts J-series/VMF messages
2. **Network isolation** — ATAK operates on NIPR; cockpit displays operate on SIPR
3. **No filtering/prioritization** — even if data could reach the cockpit, raw feeds would overwhelm pilots

The result: pilots must look down at a tablet, manually read data, then re-enter it via the keyboard unit (KU) — a slow, error-prone process that creates dangerous heads-down time.

## Architecture Components

### 1. TRAX Translation Engine

**What it does:** Converts ATAK CoT messages into Apache-native message formats (J-series, VMF).

**Key facts:**
- Army-wide license exists
- Confirmed CoT-to-J-series and CoT-to-VMF translation capability
- No known Apache-specific or rotary-wing testing as of current research
- Cannot bridge the NIPR-to-SIPR classification boundary

**Role in ITPL:** Ingests CoT data from ATAK network, outputs formatted tactical messages compatible with Apache display systems.

### 2. ITPL Prioritization Logic

**What it does:** Applies urgency tagging, role-based filtering, and mission-phase-aware display profiles to translated messages before they reach the cockpit.

**Design principles (derived from SME interviews):**

- **Urgency tagging:** Categorize incoming data as Critical (immediate threat, friendly fire risk), Important (relevant PLI update, target refinement), or Routine (sit-rep requests, administrative traffic)
- **Role filtering:** CPG (front seat) receives targeting and weapons-relevant data; Pilot (back seat) receives navigation, communications, and airspace data
- **Mission-phase profiles:** Analogous to iPhone Focus modes. Configurable profiles for mission phases:
  - **Ingress** — navigation-heavy, reduced tactical clutter
  - **Engagement** — full threat/target/friendly PLI, all alerts active
  - **Egress** — threat awareness maintained, target data reduced
  - **FARP/Hold** — full data access for re-planning

- **Proximity filtering:** Only surface data relevant to the helicopter's current sphere of influence (adjustable radius based on mission phase and threat environment)

### 3. Cross-Domain Solution (CDS)

**What it does:** Bridges the NIPR-to-SIPR classification boundary.

**Candidate:** GD Mission Systems TACDS (Tactical Cross-Domain Solution) — an NSA-approved CDS.

**Key considerations:**
- This is the hardest architectural constraint
- TRAX alone cannot cross the classification boundary
- No confirmed aviation-specific CDS deployment found in current research
- Certification requirements for airborne CDS use are an open question

### 4. ATNE Mesh Relay

**What it is:** Aerial Tiered Network Extension — a **physical airborne mesh relay**, not a software component.

**Role in ITPL:** Provides the physical transport layer for relaying translated, prioritized, and cross-domain-approved messages from ground-based ATAK networks to airborne Apache platforms.

### 5. BATS-D / Link 16 Terminal

**What it does:** Delivers J-series messages directly to cockpit displays.

**Role in ITPL:** The final delivery mechanism. Once messages have been translated (TRAX), prioritized (ITPL logic), and crossed the classification boundary (CDS), they enter the cockpit through the existing BATS-D Link 16 pathway and render on TSD, MPD, and/or HDU.

## Data Flow

```
Ground Forces (ATAK/NIPR)
         │
         ▼
    ┌─────────┐
    │  TRAX   │  CoT → J-series / VMF
    └────┬────┘
         │
         ▼
    ┌─────────────┐
    │  ITPL Logic  │  Urgency tag
    │              │  Role filter (CPG/Pilot)
    │              │  Mission-phase profile
    │              │  Proximity filter
    └────┬────────┘
         │
         ▼
    ┌─────────────┐
    │    CDS      │  NIPR → SIPR
    │  (TACDS)    │  NSA-approved boundary crossing
    └────┬────────┘
         │
         ▼
    ┌─────────────┐
    │   ATNE      │  Physical mesh relay
    │ + BATS-D    │  Link 16 delivery
    └────┬────────┘
         │
         ▼
    ┌─────────────┐
    │  Cockpit    │  TSD: tactical map overlay
    │  Displays   │  MPD: detailed data pages
    │             │  HDU: heads-up notification banners
    └─────────────┘
```

## HDU Notification Concept

Based on SME feedback (LTC Britten, CW5 Layman), the ITPL includes a notification model for the HDU:

- **Critical alerts** — always display (entering weapon engagement zone, friendly fire risk, immediate threat)
- **Important updates** — display as notification banners (like phone notifications) that the pilot can acknowledge or defer
- **Routine messages** — queued in an inbox, accessible when workload permits
- **Toggle control** — pilots can switch between Focus-mode profiles (engagement, ingress, FARP) to adjust notification thresholds

## Open Questions

1. Has TRAX been validated for rotary-wing / Apache message ingestion?
2. Is there a fielded CDS that operates in an airborne tactical environment?
3. What OFP changes (if any) would be needed to render ITPL-filtered data on existing TSD layers?
4. What is the latency budget from CoT origination to cockpit display render?
5. How does ATNE mesh relay availability affect data continuity during high-tempo operations?
