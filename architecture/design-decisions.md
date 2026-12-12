# Architecture Decision Records

## ADR 001: Canvas Blueprint Structure

**Status:** Proposed

### Context

Educational institutions may deliver the same academic unit across multiple teaching periods and delivery durations. Although learning outcomes may remain consistent, differences in module sequencing, assessment scheduling and learning activities can introduce additional operational complexity.

The architecture must balance content consistency, delivery flexibility, administrative efficiency and scalability.

### Decision Drivers

* Content consistency
* Support for multiple delivery durations
* Administrative overhead
* Content governance
* Operational scalability
* Synchronisation risk
* Impact on active teaching periods

### Options Considered

**Option A: Single Blueprint per academic unit**

Provides a central source of learning content but may introduce limitations when delivery models require different content structures or assessment sequencing.
```mermaid
flowchart TD
    A["Accounting 101 (ACC101)"]
    A --> B["ACC101 Master Blueprint"]
    B --> C["6 Week Courses"]
    B --> D["10 Week Courses"]
    B --> E["12 Week Courses"]

    classDef unit fill:#ede9fe,stroke:#8b5cf6,color:#333
    classDef blueprint fill:#dbeafe,stroke:#3b82f6,color:#333
    classDef course fill:#f0fdf4,stroke:#22c55e,color:#333

    class A unit
    class B blueprint
    class C,D,E course
```

**Option B: Blueprint per delivery duration**

Maintains separate Blueprint variants for each required delivery duration while allowing reuse across multiple teaching periods.

```mermaid
flowchart TD
    A["Accounting 101 (ACC101)"]
    A --> B["6W Blueprint"]
    A --> C["10W Blueprint"]
    A --> D["12W Blueprint"]

    B --> E["6 Live Courses"]
    C --> F["4 Live Courses"]
    D --> G["3 Live Courses"]

    classDef unit fill:#ede9fe,stroke:#8b5cf6,color:#333
    classDef blueprint fill:#dbeafe,stroke:#3b82f6,color:#333
    classDef course fill:#f0fdf4,stroke:#22c55e,color:#333

    class A unit
    class B,C,D blueprint
    class E,F,G course
```

**Option C: Blueprint per teaching period**

Provides greater isolation between course deliveries but increases content duplication, maintenance requirements and the risk of inconsistencies.

```mermaid
flowchart TD
    A["Accounting 101 (ACC101)"]
    A --> B["6W TP1 Blueprint"]
    A --> C["6W TP2 Blueprint"]
    A --> D["10W TP1 Blueprint"]

    B --> E["6W TP1 Course"]
    C --> F["6W TP2 Course"]
    D --> G["10W TP1 Course"]

    classDef unit fill:#ede9fe,stroke:#8b5cf6,color:#333
    classDef blueprint fill:#dbeafe,stroke:#3b82f6,color:#333
    classDef course fill:#f0fdf4,stroke:#22c55e,color:#333

    class A unit
    class B,C,D blueprint
    class E,F,G course
```
### Blueprint Maintenance at Enterprise Scale

The following comparison assumes an institution manages
500 academic units, each supporting the same delivery
pattern as ACC101.

```mermaid
xychart-beta horizontal
    title "Blueprint Maintenance at Enterprise Scale"
    x-axis ["Option A", "Option B", "Option C"]
    y-axis "Number of Blueprints" 0 --> 7000
    bar [500, 1500, 6500]
```


### Decision

Adopt Option B, with separate Blueprint variants for each delivery duration where meaningful differences in course structure exist.

Each Blueprint will serve as the controlled source of approved learning content for its associated course shells.

Where delivery models share identical content and structure, a single Blueprint should be considered to avoid unnecessary duplication.

### Expected Benefits

* Reduced duplication compared with maintaining a Blueprint for every teaching period.
* Greater flexibility when supporting different delivery models.
* Standardised course structures and naming conventions.
* Improved content governance and operational visibility.
* Reusable course architecture across academic years.

### Risks and Mitigation

| Risk | Proposed mitigation |
| :--- | :--- |
| Incorrect Blueprint association | Validate unit code, delivery duration and Blueprint identifier before association |
| Unintended changes to active courses | Conduct an impact assessment before synchronisation |
| Content inconsistencies between Blueprint variants | Establish periodic content reviews and coordinated change management |
| Uncontrolled Blueprint proliferation | Require justification and approval for new variants |
| Incorrect version selection | Maintain a central Blueprint register with version and approval information |

### Consequences

The selected architecture introduces additional maintenance compared with a single Blueprint model but provides greater flexibility for different delivery durations.

A formal governance process is required to coordinate content updates, manage Blueprint versions and control synchronisation across associated courses.

### Validation Requirements

The following areas require technical investigation before production adoption:

* Blueprint association and disassociation behaviour.
* Locked and unlocked content synchronisation.
* Impact of synchronisation on active courses.
* Recovery from incorrect Blueprint associations.
* Assessment and rubric update behaviour.
* API based validation of Blueprint associations.

### Review Conditions

Revisit this decision when new delivery models are introduced, maintenance overhead becomes excessive or technical investigations identify limitations in the proposed architecture.