# Evidence Policy — Draft v0.1

This document is intentionally provisional and requires review by domain scientists.

## Objective

The project must be able to answer:

- What is the claim?
- What evidence supports it?
- Where and under what conditions was it observed?
- How strong is the evidence?
- What are the limitations?
- Is there contradictory evidence?
- How applicable is it to the target land?

## Evidence is contextual

A relationship observed in one climate, soil, variety, management regime or region must not automatically be treated as universally valid.

## Proposed evidence categories

These are categories, not an unquestionable ranking.

### A — Evidence synthesis
Systematic reviews and meta-analyses with appropriate methodology.

### B — Replicated experimental evidence
Peer-reviewed, replicated field experiments or comparable controlled research.

### C — Observational scientific evidence
Peer-reviewed observational or long-term field studies.

### D — Institutional/extension evidence
Government, university or recognized research/extension publications with documented methodology or expert review.

### E — Documented field trial
Well-documented local trials that may not be peer reviewed.

### F — Farmer/local ecological observation
Documented experiential knowledge with location, conditions and outcome.

### G — Hypothesis
Plausible but insufficiently verified relationship.

The project should not automatically convert these categories into a single confidence score without methodological review.

## Minimum provenance fields

```yaml
claim_id:
subject:
predicate:
object:

source:
source_type:
citation:
publication_year:

geography:
climate_context:
soil_context:
management_context:
species_or_variety_context:

study_design:
sample_size:
effect_measure:
effect_value:
uncertainty_measure:

limitations:
contradictory_evidence:
applicability_notes:

review_status:
reviewed_by:
date_added:
```

Fields may be unknown. Unknown is preferable to fabricated precision.

## Contradictory evidence

Contradictory results must be stored, not discarded.

The knowledge system should eventually represent:
- supporting evidence;
- neutral/no-effect evidence;
- contradictory evidence;
- contextual explanations for disagreement.

## AI-derived claims

AI-generated statements are not evidence.

AI may help locate candidate sources or extract structured information, but extracted claims require source verification before being promoted to trusted evidence.

## Traditional and local knowledge

Traditional and farmer knowledge can be highly valuable, especially where formal research is sparse.

It should be:
- attributed with consent;
- contextualized;
- protected where knowledge sovereignty or cultural sensitivity applies;
- clearly distinguished from controlled experimental evidence without dismissing its value.

## Field validation

Recommendations affecting real farms should have explicit validation status such as:

- untested;
- literature-supported;
- locally reviewed;
- pilot-tested;
- replicated locally;
- operationally validated.

## Safety-critical interventions

Pesticide, fertilizer, veterinary, biosecurity and other safety-sensitive interventions require additional safeguards, regulatory context and qualified review.
