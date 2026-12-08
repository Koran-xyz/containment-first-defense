# Containment-First Defense

> **Stop the movement first. Investigate the hole second.**  
> 火が出たら、原因調査より先に消火する。

Containment-First Defense is a **defensive research proposal and working prototype** for multi-agent cyber defense.

The central question is simple:

> When an intrusion is suspected, can multiple defensive agents reduce damage by containing suspicious activity first, then investigating and repairing the entry point?

This repository does **not** claim that Containment-First is a complete solution.  
It publishes the idea, structure, and a small reproducible prototype so researchers and developers can test, criticize, improve, or reject the hypothesis.

## Core idea

Conventional response often looks like:

`detect → investigate → identify cause → respond`

Containment-First proposes:

`detect → limited containment → multi-agent confirmation → investigate → repair → release`

The aim is to reduce the time an attacker or malicious process can continue moving while defenders investigate.

## Why multiple agents?

A single detector can be wrong.

v0.1 separates observation into four independent roles:

- **Process Agent** — suspicious process behaviour
- **Network Agent** — suspicious outbound activity
- **Auth Agent** — authentication anomalies
- **File Agent** — unusual protected-file changes

A Judge combines independent evidence.  
One agent alone cannot trigger containment in the prototype.

Possible decisions:

- `ALLOW` — continue monitoring
- `WATCH` — suspicious, but insufficient evidence
- `CONTAIN_SIMULATED` — containment would be recommended

## v0.1 safety boundary

**v0.1 is simulation-only.**

It does not:

- block real network traffic
- terminate real processes
- disable accounts
- attack or scan external systems
- include exploit payloads
- autonomously rewrite its own code

The demo operates only on local synthetic events.

## Adaptive learning

The prototype includes a deliberately small and bounded learning mechanism.

After a human labels an event as `attack` or `benign`, each agent's reliability weight can move slightly up or down.

Weights are restricted to a narrow range, so the system cannot freely rewrite its own decision logic.

This lets us test the research question:

> Can a multi-agent defense team improve its judgment from reviewed outcomes without giving the system uncontrolled self-modification?

## Run v0.1

Python 3.11+ recommended.

```bash
python -m pip install -e .
python -m containment_first.demo
```

Run the tests:

```bash
python -m unittest discover -s tests -v
```

The included demo contains:

1. normal browser activity
2. an authentication warning
3. a simulated multi-signal intrusion

Only the third event is designed to reach `CONTAIN_SIMULATED`.

## Repository structure

```text
containment-first-defense/
├─ README.md
├─ SECURITY.md
├─ LICENSE
├─ pyproject.toml
├─ src/containment_first/
├─ tests/
├─ data/
└─ docs/
   ├─ concept.md
   ├─ architecture.md
   └─ research-questions.md
```

## Research status

**Status: v0.1 research prototype**

The current code demonstrates the decision structure only.  
Real endpoint observation and real containment are intentionally outside v0.1.

See:

- [Concept](docs/concept.md)
- [Architecture](docs/architecture.md)
- [Research questions](docs/research-questions.md)
- [Security policy](SECURITY.md)

## Next research step

Candidate v0.2 work:

- read-only Windows endpoint observation
- real process/network telemetry
- false-positive evaluation dataset
- safe containment demo limited to a test process launched by this project
- explicit human approval before any real containment action

## Invitation

This project is intentionally published as a question, not a final answer.

**Can containment-first, multi-agent defense reduce damage without creating unacceptable false positives or operational disruption?**

Researchers and developers are welcome to test the idea, reproduce the experiment, challenge the assumptions, and propose safer or better structures.

## License

MIT License
