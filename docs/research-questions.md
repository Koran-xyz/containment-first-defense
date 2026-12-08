# Research questions

The project is intended to be tested rather than treated as a finished answer.

Initial questions:

1. Does containment-first reduce time-to-stop compared with investigate-first response?
2. How many independent signals are needed before automated containment becomes acceptably reliable?
3. How does the number of agents affect false positives and response latency?
4. Which agent combinations contribute the most useful independent evidence?
5. Can bounded outcome-based weighting improve decisions without causing unstable behaviour?
6. How often should a human override the automated recommendation?
7. What is the operational cost of false containment compared with the security cost of delayed containment?
8. When should the system choose WATCH instead of containment?
9. Can containment decisions remain explainable as the number of agents increases?
10. What changes when the prototype moves from synthetic events to real endpoint telemetry?

Suggested metrics:

- time-to-detect
- time-to-containment recommendation
- false-positive rate
- false-negative rate
- recovery time
- human override rate
- service interruption time
- agreement/disagreement between agents
- stability of learned weights
