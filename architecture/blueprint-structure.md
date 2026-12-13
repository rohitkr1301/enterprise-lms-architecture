# Canvas Blueprint Architecture

## Overview

The proposed architecture uses reusable Canvas Blueprint courses
to maintain consistent learning content and assessments across
multiple teaching periods and delivery durations.

## Architecture Structure

The architecture consists of three layers:

1. Academic unit
2. Delivery specific Blueprint courses
3. Live course shells for individual teaching periods

A unit can have up to three Blueprint variants, depending on
whether it is delivered over 6, 10 or 12 weeks.

Each Blueprint contains approved learning content and assessments
appropriate for its delivery duration.

Existing Blueprints are reused where appropriate to reduce
content duplication and administrative overhead.

## Architecture Diagram
![Blueprint Structure Diagram](blueprint-structure-diagram.png)

*Figure 1: Proposed Canvas Blueprint architecture for ACC101,
supporting three delivery durations and thirteen live course shells.*

## Naming Convention

### Blueprint Courses

Format: `UnitCode-DeliveryWeeks-Blueprint-Version`

Examples:

* ACC101-6W-Blueprint-V1
* ACC101-10W-Blueprint-V1
* ACC101-12W-Blueprint-V1

### Live Course Shells

Format: `UnitCode-DeliveryWeeks-TeachingPeriod-Year`

Examples:

* ACC101-6W-TP1-2027
* ACC101-10W-TP2-2027
* ACC101-12W-TP3-2027

## Expected Benefits

* Consistent learning materials across repeated deliveries.
* Flexibility for different course durations.
* Reduced duplication of learning content.
* Easier content maintenance and version management.
* Clearer Blueprint associations across the course portfolio.

## Implementation Status

Proposed reference architecture.

The course names and teaching periods are illustrative.
Technical validation, synchronisation testing and recovery
procedures will be documented in subsequent project phases.
