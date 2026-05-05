# Design Principles & Constraints

## Core Design Principles

### 1. Scope Discipline

The project sponsor signaled early that full cockpit redesign is out of scope. The bounded, actionable framing is a **software-layer message translation and prioritization bridge** — not hardware modification.

Any proposed solution must work within the existing AH-64E cockpit hardware and display infrastructure (TSD, MPD, HDU, KU, bezel keys).

### 2. The "$50M Trap"

Hardware-level solutions (new helmet visors, redesigned MPDs, cockpit-wide AR systems) are aspirational but outside the resource envelope and acquisition timeline that can be influenced by this project. The viable approach targets software and logic-layer changes:

- Tactical message prioritization
- Mission-phase adaptive display profiles  
- Format translation between existing message standards

If a proposed element requires new hardware in the aircraft, it's almost certainly out of scope.

### 3. Role-Tailored, Proximity-Filtered Information

CW5 Dan Layman articulated this principle clearly: pilots need **filtered, role-relevant data**, not raw feeds.

- **Role-tailored:** Front seat (CPG/gunner) and back seat (pilot) have fundamentally different primary tasks. Information delivery must respect this division.
- **Proximity-filtered:** If data can't influence the helicopter's current tactical situation, it shouldn't compete for pilot attention. Only surface what matters in the current sphere of influence.
- **Mission-phase-aware:** Different phases (ingress, engagement, egress, FARP) demand different information densities and priorities.

### 4. Classification Boundary is the Hard Constraint

TRAX handles the format translation problem (CoT → J-series/VMF). But the NIPR-to-SIPR network boundary is a fundamentally different challenge requiring a separate NSA-approved Cross-Domain Solution. These two problems must be addressed independently:

| Problem | Solution Layer | Tool |
|---------|---------------|------|
| Format incompatibility | Translation | TRAX |
| Network isolation | Cross-domain bridge | CDS (e.g., TACDS) |
| Information overload | Prioritization/filtering | ITPL logic |

### 5. ATNE Framing

ATNE (Aerial Tiered Network Extension) must be described as a **physical airborne mesh relay**, not a software component. Misframing ATNE as software creates confusion about what it actually provides (transport layer) versus what the ITPL provides (logic layer).

### 6. Preserve Physical Affordances

Bernd Knox emphasized that physical controls (hard bezel keys, dedicated knobs) are essential for night operations, vibration environments, and gloved hands. Any interface concept must respect the muscle-memory paradigm of the existing cockpit — no touch-screen-only proposals for primary flight functions.

### 7. Don't Eliminate Layers — Prioritize Them

CW5 Layman's workaround (zooming in to manage data density) reveals the real risk: turning layers off to reduce clutter means potentially missing critical updates. The ITPL approach keeps all data flowing but **prioritizes what surfaces first** based on urgency, role, and proximity.

## Constraints

### Technical Constraints

- Apache OFP (Operational Flight Program) updates follow slow acquisition timelines
- ITAR restrictions limit information sharing with non-cleared personnel
- Airworthiness certification required for any change that affects flight systems
- BATS-D Link 16 bandwidth is finite — message volume must be managed
- MMCS hardware is thermally limited and prone to overheating in current configuration

### Organizational Constraints

- Aviation mission planning systems are frequently kept off-network due to cybersecurity policy
- COMSEC loading is a manual, bureaucratic process that delays missions
- Standardization and training must keep pace with any technology changes
- Combined-arms collaborative planning tools (Maven) don't integrate with aviation-specific planning systems

### Research Constraints

- No Apache-specific TRAX testing has been found
- No confirmed airborne CDS deployment identified
- The team cannot access classified systems or government-only software (e.g., PDT)
- Boeing/Lockheed engineering contacts are ITAR-restricted in what they can share
