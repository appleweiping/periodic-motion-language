# Raw Idea Slate — Mechanically Consolidated

**Generated**: 2026-08-21 23:47:28 +08:00

**Direction**: language-queryable human kinematic and periodic-motion understanding from skeleton sequences.

**Generator route**: three independent `gpt-5.6-sol` xhigh shards: task/diagnostic, representation/mechanism, and dataset/benchmark.

**Raw traces**: `.aris/traces/idea-creator/2026-08-21_run01/`.

**Consolidation policy**: exact `dedup_key` equality only. Task and benchmark shards supplied their keys; the mechanism shard omitted keys, so its ten keys were deterministically normalized from the candidate titles without changing payloads. No idea is rejected, ranked, or quality-filtered here. All 32 keys are unique, so all 32 proceed to the fresh jury. Semantic clusters below are navigation aids, not eliminations.

## 1. Prior-art constraints given to every shard

- CountLLM already provides video -> periodicity transformer -> learned periodic queries/tokens -> LLM.
- LiFT already provides 3D skeleton body-part motion patches + language + counting.
- PAMS and JTSPS already provide skeleton multi-scale/joint periodicity and phase.
- SPORT already provides body-part periodic latent representations aligned with text.
- DeepPhase, PhaseMP, and POMP already expose phase/frequency/amplitude/offset.
- WaMo, FDSM, and FS-VAE already cover frequency-aware motion/skeleton-text alignment.
- SINC, PST, PURLS, Motion Patches, and PL-TMR already cover sparse lexical, body-part, segment, and text-token alignment.
- OVR/OVRCounter already provides text-conditioned repetition counting.
- Therefore “assemble these modules” is not a candidate contribution.

## 2. Exact-key inventory

| ID | Origin | Exact dedup key | Candidate | Compute / data note |
|---|---|---|---|---|
| T01 | task | `query_conditional_cycle_granularity` | Language selects whether a half-cycle, full cycle, limb cycle, or compound event counts as one repetition | 25–40 GPU-h; ~1,000 verified query-count pairs |
| T02 | task | `counterfactual_period_attribute_grounding` | Single-factor counterfactual tests for frequency, phase, amplitude, body part, and support | 20–35 GPU-h; controlled NTU/HumanML3D pairs |
| T03 | task | `tempo_equivariance_semantic_invariance` | Semantic invariance with tempo equivariance under unseen nonlinear speed changes | 18–30 GPU-h |
| T04 | task | `aperiodic_abstention_open_set` | Residual/null token and calibrated refusal on nonperiodic or wrong-query motion | 25–40 GPU-h |
| T05 | task | `language_grounded_cycle_phase_localization` | Text localizes within-cycle events and phase angles | 20–32 GPU-h; manual phase verification |
| T06 | task | `body_part_query_conditioned_multi_period` | Query-conditioned count/relation reasoning when limbs have different rhythms | 30–50 GPU-h; controlled and real asynchronous motion |
| T07 | task | `cycle_integrity_anomaly_localization` | Identify and describe the incomplete or anomalous repetition | 25–45 GPU-h; UI-PRMD/KIMORE |
| T08 | task | `ordered_periodic_composition_grounding` | Ordered tokens express “first slow twice, then fast three times” | 35–60 GPU-h |
| T09 | task | `action_rhythm_analogical_retrieval` | Same action/different rhythm and same rhythm/different action analogy retrieval | 22–38 GPU-h |
| T10 | task | `uncertainty_calibrated_period_tokens` | Period-token confidence under missing joints, identity swaps, jitter, and view noise | 25–40 GPU-h plus pose preprocessing |
| T11 | task | `causal_period_token_intervention` | Swap one period field/token and require selective downstream change | 5–35 GPU-h depending on model reuse |
| T12 | task | `heldout_attribute_composition_zero_shot` | Held-out action × part × tempo × phase compositions test whether language adds more than label heads | 20–35 GPU-h |
| M01 | mechanism | `analytic_typed_oscillator_tokens` | Typed oscillator tokens with frequency, unit-circle phase, amplitude, part/time masks, confidence, and residual; analytic velocity decoder | 250–350 GPU-h |
| M02 | mechanism | `monotone_phase_clock_tokens` | Monotone spline phase clocks for nonstationary local tempo | 150–250 GPU-h |
| M03 | mechanism | `kinematic_oscillator_coupling_graph` | Body-chain oscillators connected by sparse phase-lag/harmonic-ratio graph | ~250 GPU-h |
| M04 | mechanism | `residual_pursuit_periodic_tokenization` | Sequential matching-pursuit tokens explain residual motion and variable component count | 300–450 GPU-h |
| M05 | mechanism | `period_field_semantic_prototype_algebra` | Action/part/tempo/phase/count/support text prototype banks with field-restricted routing | 180–280 GPU-h |
| M06 | mechanism | `periodic_episode_support_tokens` | Tokens predict bounded episode support and enforce count as the integral of local frequency | 180–260 GPU-h |
| M07 | mechanism | `calibrated_periodicity_null_residual_tokens` | Distributional periodic attributes plus explicit null and residual likelihoods | 150–220 GPU-h |
| M08 | mechanism | `counterfactual_period_field_intervention_training` | Train explicit do-operations on period fields with re-encode consistency and Jacobian sparsity | 350–500 GPU-h |
| M09 | mechanism | `transformation_equivariant_periodic_tokens` | Known transformation laws for shift, scale, reflection, crop, frequency, and phase | 250–350 GPU-h |
| M10 | mechanism | `relational_phase_language_tokens` | Pairwise relation tokens for synchrony, alternation, rational harmonics, and lead/lag | 250–350 GPU-h |
| B01 | benchmark | `benchmark-query-conditioned-asynchronous-body-part-cycles` | AsyncCycle benchmark for concurrent limb cycles, phase relations, query count/localization | New capture: 1,200 performances; 150–300 GPU-h baseline sweep |
| B02 | benchmark | `benchmark-hierarchical-query-dependent-counting-unit` | GranularityQA event DAG where one clip has multiple valid query-dependent counts | 900 clips; 3,600 pairs; 200–350 GPU-h |
| B03 | benchmark | `benchmark-query-specific-periodicity-abstention` | NullCycle periodic/nonperiodic/ambiguous labels with query-specific reason codes | 2,000 sequences; 120–250 GPU-h |
| B04 | benchmark | `benchmark-language-grounded-within-cycle-phase-localization` | PhaseTalk phase points/intervals, ordinals, and body-part language | 600 clips, 3,000 cycles, 7,500 instances |
| B05 | benchmark | `benchmark-nonstationary-instantaneous-period-change-points` | TempoCurve period curves, ramps, pauses, resumes, and fatigue change points | 1,200 clips; 200–350 GPU-h |
| B06 | benchmark | `benchmark-factor-crossed-action-rhythm-hard-negatives` | RhythmAction-4 factor-crossed quadruplets | 5,000 quadruplets; 200–400 GPU-h |
| B07 | benchmark | `evaluation-periodic-token-identifiability-causal-intervention` | TokenCausal synthetic known-factor and real-motion intervention suite | 50,000 synthetic + 300 real; 20–60 GPU-h/model |
| B08 | benchmark | `benchmark-paired-clean-real-pose-periodic-robustness` | PoseStress paired clean/estimated skeleton robustness | 300 open performances; 50–120 GPU-h/model family |
| B09 | benchmark | `protocol-license-aware-cross-dataset-periodic-language-generalization` | CycleShift leakage-audited cross-corpus generalization | 2 source + ≥3 target datasets; 400–800 GPU-h |
| B10 | benchmark | `benchmark-unseen-action-rhythm-phase-language-compositions` | CycleCompositionality tensor-product holdouts and minimal-pair language tests | 1,000 clips; 10,000 query pairs; 200–400 GPU-h |

## 3. Navigation clusters

### Cluster A — Query defines the cycle unit

- T01: query-conditioned half/full/part/event count.
- B02: event-hierarchy benchmark with multiple valid counts per clip.

Shared prior-work pressure: OVR/OVRCounter already uses language to specify the repeated action. The sharper question is whether language changes the event granularity, not merely the action class.

### Cluster B — Identifiable and intervenable period fields

- T02: counterfactual factor grounding.
- T11: downstream token-swap test.
- M01: analytically decodable typed oscillator tokens.
- M08: do-operation training.
- M09: transformation-equivariant token laws.
- B07: known-factor intervention benchmark.

Shared prior-work pressure: DeepPhase/PhaseMP/POMP expose factor values; CountLLM exposes periodic tokens. The remaining burden is identifiability, selective intervention, cross-seed stability, and language compositionality.

### Cluster C — Nonstationary and bounded periodic episodes

- T03: tempo equivariance.
- T08: ordered tempo/count composition.
- M02: monotone local phase clocks.
- M06: bounded periodic episode support with cycle-integral constraint.
- B05: period-curve and change-point benchmark.

Shared prior-work pressure: existing RAC supports varying periods. A new claim must show unseen tempo-profile generalization and explicit local-tempo queries, not only denser boundary supervision.

### Cluster D — Null, uncertainty, and noisy skeletons

- T04: open-set no-period abstention.
- T10: calibrated noisy-pose tokens.
- M07: null/residual posterior tokens.
- B03: query-specific abstention benchmark.
- B08: paired clean-to-real skeleton stress test.

Shared prior-work pressure: uncertainty is generic. The periodic-language contribution must be visible after same-source negative matching and paired real-pose evaluation.

### Cluster E — Within-cycle phase language

- T05: text-conditioned within-cycle event localization.
- B04: PhaseTalk benchmark with points, intervals, ordinals, and body-part scope.
- M06 contributes explicit bounded support but is not duplicated.

Shared prior-work pressure: phase estimation and generic temporal grounding are each mature. The intersection must demonstrate action-held-out and phrase-swap sensitivity.

### Cluster F — Asynchronous, compound, and relational rhythms

- T06: body-part query-conditioned multiple periods.
- M03: kinematic oscillator coupling graph.
- M04: residual pursuit for variable component count.
- M10: relational synchrony/harmonic tokens.
- B01: AsyncCycle benchmark.

Shared prior-work pressure: JTSPS/CEPMS and SPORT cover part-wise periodicity; classical oscillator analysis covers synchrony. Natural, not only synthetic, compound motion is essential.

### Cluster G — Action/rhythm factorization and language composition

- T09: action-rhythm analogical retrieval.
- T12: held-out attribute combinations.
- M05: semantic prototype algebra.
- B06: factor-crossed rhythm/action hard negatives.
- B10: unseen action-rhythm-phase compositions.

Shared prior-work pressure: SINC/PST/PURLS/Motion Patches and CAR cover lexical, part/segment, and chronology alignment. The remaining question is whether rhythm language yields systematic compositional generalization beyond fixed attribute heads.

### Cluster H — Cycle integrity and anomaly

- T07: identify which repetition is incomplete or abnormal.

Shared prior-work pressure: rehabilitation action-quality estimation is established. This direction is only defensible if cycle-specific integrity transfers from controlled corruptions to real cross-subject errors without clinical overclaiming.

### Cluster I — Cross-dataset generalization and license-aware reproducibility

- B09: CycleShift source/target corpus contract.

This is an evaluation obligation for any selected idea, not necessarily the headline contribution. It may be too expensive as a standalone primary contribution.

## 4. Mechanical feasibility annotations

No candidate is dropped at this stage:

- No proposed pilot must consume more than two GPU-hours; the listed costs are full-study estimates, not approved pilots.
- Restricted datasets are not “provably unavailable,” but every use requires local licensing and non-redistribution. A public core or reconstruction script is mandatory.
- New human capture is possible in principle but materially expands schedule, ethics, and annotation scope.
- Every candidate remains unpiloted and carries `authority=0`.

## 5. Fresh-jury input contract

The jury must:

1. Read all 32 candidates and the complete raw traces.
2. Receive the full prior-art audit.
3. Rank only after identifying the strongest closest-work objection.
4. Prefer a coherent method + falsifiable task + diagnostic bundle rather than combining unrelated headline claims.
5. Select at most five candidates for deep novelty search and at most three for later ≤2-hour pilots.
6. Record any positive same-family verdict as provisional, never accepted.
