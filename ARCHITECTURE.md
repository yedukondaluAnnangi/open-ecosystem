# Architecture

## Architectural rule

The architecture separates **evidence**, **models**, **optimization** and **AI reasoning**.

AI may orchestrate or explain these components, but should not silently replace them.

## Conceptual architecture

```text
Land Boundary / Location
          |
          v
+-----------------------+
|   Land Intelligence   |
+-----------------------+
          |
          v
+-----------------------+       +-----------------------+
| Species Suitability   |<----->| Evidence Knowledge    |
+-----------------------+       | Graph                 |
          |                     +-----------------------+
          +-----------+------------------+
                      |
                      v
             +------------------+
             | Ecosystem        |
             | Generator        |
             +------------------+
                      |
                      v
             +------------------+
             | Simulation       |
             +------------------+
                      |
                      v
             Spatial + Temporal
                  Blueprint
                      |
                      v
                  Real Farm
                      |
                      v
             +------------------+
             | Guardian         |
             +------------------+
                      |
                      v
            Observations/Outcomes
                      |
                      +------> Evidence / Models
```

## Data layers

### Land
Geometry, area, elevation, slope, soil, climate, water, land cover and uncertainty.

### Organisms
Species traits, environmental envelopes, lifecycle, spatial requirements, ecological functions and economic properties.

### Interactions
Contextual relationships between organisms, environment and management.

### Evidence
Source, evidence type, geography, conditions, effect, uncertainty, limitations and provenance.

### Observations
What actually happened at a place and time.

### Models
Scientific or statistical models with explicit inputs, outputs, assumptions and validation status.

## Spatial-temporal representation

A future design should support:

- land polygons;
- zones;
- point locations;
- rows/strips;
- canopy and root dimensions;
- seasons;
- establishment dates;
- harvest windows;
- succession stages;
- replacement events.

## Decision safety

Outputs should distinguish:

1. observed;
2. sourced evidence;
3. modeled estimate;
4. inferred recommendation;
5. hypothesis.

The UI and APIs should never collapse these categories into one confident answer.

## Initial technical posture

For v0.0.1:
- Markdown for specifications;
- YAML/JSON examples for schemas;
- Git for provenance and review;
- no mandatory cloud;
- no mandatory graph database;
- no mandatory LLM framework.

Technology should follow validated information requirements, not precede them.
