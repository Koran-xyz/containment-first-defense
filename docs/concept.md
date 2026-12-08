# Concept

## Research proposal

Containment-First Defense starts from one simple analogy:

> When a fire starts, the first priority is to stop the fire from spreading. Root-cause investigation comes after immediate containment.

Applied to cyber defense, the proposal is:

1. detect suspicious behaviour,
2. restrict its ability to keep moving,
3. confirm the situation using independent defensive agents,
4. investigate the intrusion path,
5. repair the weakness,
6. restore normal operation.

This is a **research hypothesis**, not a claim that containment should always happen before investigation.

The central trade-off is clear:

- faster containment may reduce attacker dwell time,
- but false containment can disrupt legitimate work.

The project therefore focuses as much on **false-positive control and bounded authority** as on response speed.
