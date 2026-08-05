# Ontology

**Status: Draft / discussion only**

The ontology defines the shared concepts and relationships used by the project.

Do not optimize this for a particular graph database yet.

## Initial entities

```text
LandParcel
SpatialZone
Environment
Climate
Soil
Water
Terrain

Organism
  Plant
  Animal
  Fungus
  Microorganism

Species
VarietyOrCultivar

Interaction
EcosystemService
Threat
Intervention
Observation
Evidence
EconomicOutput
TimePeriod
ManagementOperation
```

## Candidate relationships

```text
located_in
part_of
requires
tolerates
consumes
produces
supports
supported_by
competes_with
pollinates
predates
hosts
suppresses
attracts
repels
fixes_nitrogen
provides_habitat
provides_shade
reduces_erosion
decomposes
susceptible_to
threatened_by
managed_by
supported_by_evidence
contradicted_by_evidence
observed_at
occurs_during
```

## Critical rule

An edge such as:

```text
SpeciesA --supports--> SpeciesB
```

is insufficient.

The system must eventually represent context:

```text
Interaction:
  subject: SpeciesA
  predicate: supports
  object: SpeciesB

  mechanism: ...
  environmental_conditions: ...
  management_conditions: ...
  temporal_conditions: ...
  spatial_conditions: ...

  evidence: [...]
  uncertainty: ...
  limitations: ...
```

## First ontology milestone

Represent one real ecological/agricultural relationship completely enough that:
- a scientist can review it;
- a developer can serialize it;
- a model can query it;
- uncertainty is not lost;
- evidence provenance remains attached.

Only then expand the ontology.
