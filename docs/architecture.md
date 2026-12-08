# Architecture

## v0.1

v0.1 is a simulation-only multi-agent decision model.

```text
Synthetic Event
      |
      +--> Process Agent
      +--> Network Agent
      +--> Auth Agent
      +--> File Agent
                |
                v
              Judge
                |
        +-------+-------+
        |       |       |
      ALLOW    WATCH   CONTAIN_SIMULATED
```

Each agent observes a different class of signal.

The Judge does not treat one alert as sufficient evidence for containment. In v0.1, containment is proposed only when at least three independent agents flag the event and the combined risk score reaches the configured threshold.

## Learning boundary

Learning changes only small reliability weights.

It does not:

- rewrite source code,
- create new permissions,
- change containment capabilities,
- bypass human review.

The current weight range is bounded to 0.80–1.20.

## Future boundary

A future real containment executor should remain separate from detection and judgment.

That separation makes it possible to require explicit human approval for actions that could interrupt real systems.
