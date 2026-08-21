# Provisional Jury Shortlist

**Generated**: 2026-08-21 23:59:40 +08:00

**Reviewer route**: fresh `gpt-5.6-sol` xhigh, same-family.

**Acceptance status**: PROVISIONAL only. No implementation, experiment, or final novelty authority is granted.

## 1. Primary thesis selected for deep novelty-check

### Working title

**Language-Selected Phase-Integral Units for Query-Dependent Skeleton Repetition Counting**

### Method

1. Encode normalized skeleton velocities and joint angles into frame-level motion features.
2. Predict a small set of candidate event units. Each unit contains body-part support, start/end support, and an unwrapped monotone phase trajectory.
3. Use text only to select or compose event units. Derive each selected count from phase accumulation:
   $$
   N_k = \frac{\theta_k(e_k)-\theta_k(s_k)}{2\pi}.
   $$
4. Train on same-clip, different-query pairs whose correct counts and boundaries differ. Enforce query swaps, query shuffling, event-hierarchy consistency, and query-specific boundary evidence.

### Scientific claim

Repetition count is not a unique intrinsic scalar of a skeleton sequence. It is a query-conditioned quantity defined over the event unit selected by language.

### Required outputs

- query-specific count;
- query-specific periodic support;
- query-specific cycle boundaries;
- event-unit hierarchy consistency.

### Claim boundary

Permitted:

- skeleton-based repetitive-motion understanding;
- language-selected event-unit counting and localization;
- composition within a frozen, skeleton-observable ontology.

Prohibited:

- first periodic tokens;
- first phase/frequency skeleton representation;
- first text-conditioned action counter;
- generic video/VLM understanding;
- object, scene, intent, camera, or human-object interaction understanding;
- causal or clinical claims without direct evidence.

## 2. Closest-work delta that must survive

| Work | Existing result | Required non-overlapping delta |
|---|---|---|
| CountLLM | Opaque periodic queries/tokens and fixed counting prompt | Same sequence has multiple legitimate language-dependent count/boundary answers |
| OVRCounter | Text chooses which action to count | Text chooses what constitutes one repetition within the same action |
| LiFT | Skeleton body-part motion patches + language + counting | Explicit full/sub/limb/phase-defined event units with paired answer flips |
| PAMS/JTSPS | Query-independent skeleton phase/tempo/joint periodicity | Language selects which phase evidence defines the unit |
| DeepPhase/PhaseMP/POMP | Explicit phase/frequency/amplitude representations | No first-phase claim; phase is constrained evidence for a language-selected unit |
| SPORT/WaMo | Part/frequency motion representations aligned with text | Query-specific count and boundary flips, not generic retrieval or generation |

## 3. Five exact novelty-search claims

1. Same-motion multiple valid counts: one motion sequence yields different valid repetition counts for full-cycle, submovement, limb-cycle, or phase-event queries.
2. Phase-integral semantics: query-conditioned count is explicitly the phase integral of a language-selected event unit.
3. Event-unit hierarchy: language-conditioned counting uses a hierarchy/DAG with parent-child boundary and count consistency.
4. Paired evidence benchmark: same-clip different-answer pairs measure both count flip and boundary flip.
5. Anti-shortcut proof: held-out action × unit compositions plus target-word swaps, query shuffling, and a multiplier baseline show that language is not merely a label-to-ratio map.

## 4. Mandatory ≤2 GPU-hour pilot

- 160 precomputed skeleton clips;
- four periodic action classes;
- four queries per clip;
- alternating limbs, incomplete tails, and non-integer/unit-specific relations;
- one held-out action × unit combination;
- 0.3–0.5M parameter model;
- frozen small text encoder;
- proposed model plus four matched controls, two seeds;
- total hard budget: 1.9 GPU-hours.

### Equal-parameter controls

1. Global motion token + query concatenation.
2. CountLLM-style opaque multi-query tokens without phase/support structure.
3. LiFT-style part tokens + text attention without event-unit phase integral.
4. PAMS/JTSPS-style phase-aware encoder with query only at the final count head.

### Fatal non-neural control

`base count × query-label multiplier`.

## 5. Preregistered gates

Positive signal requires all of:

- paired answer-flip accuracy ≥70%;
- ≥10 percentage-point gain over the strongest matched control;
- ≥15% relative query nMAE reduction;
- query-specific boundary F1 gain ≥5 points;
- target-unit word swap changes count or boundary as expected on ≥80% of samples;
- query shuffle reduces paired accuracy by ≥15 points;
- event-DAG inconsistency ≤10%.

Negative signal is triggered by any of:

- paired gain ≤2 points;
- multiplier baseline within 2 points of the proposed model;
- query-shuffle reduction <5 points;
- identical output for >70% of different-answer query pairs;
- count improves but boundary evidence does not change with the query.

Anything else is inconclusive.

## 6. Backups

1. Async relational cycles: T06 + M10 + B01; blocked unless real natural asynchronous data is available.
2. PhaseTalk: T05 + B04; blocked unless cross-action phase-role agreement is high.
3. NullCycle: T04 + M07 + B03; requires same-source duration/energy-matched negatives.
4. TokenCausal: T02 + T11 + B07; suitable as a diagnostic, not evidence that natural-motion tokens are inherently causal.

## 7. Current authority

- novelty: not yet verified;
- pilot: not run;
- experiment contract: not frozen;
- method implementation: not authorized;
- figure content: not frozen;
- publication claim: not authorized.

The next gate is deep novelty-check on the five exact claims.
