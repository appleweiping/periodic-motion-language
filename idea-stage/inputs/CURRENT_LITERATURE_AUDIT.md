# Current Literature and Novelty-Threat Audit

**Generated**: 2026-08-21 23:31:37 +08:00

**Cutoff**: 2026-08-21

**Scope**: current repetitive-action counting, skeleton periodicity, motion-language retrieval/understanding, explicit phase/frequency representations, and body-part periodic modeling.

**Evidence policy**: primary paper pages, official proceedings, OpenReview, arXiv, publisher pages, and author project pages. Publication status is stated conservatively. This audit identifies prior-art pressure; it is not the final novelty verdict.

## 1. Seed idea under audit

```text
Skeleton sequence
  -> kinematic motion encoder
  -> explicit periodic decomposition
  -> n periodic tokens

Text
  -> text encoder
  -> semantic prototypes / query

period tokens <-> text semantics
  -> language-queryable human motion understanding
```

The generic chain is already occupied component by component. A defensible paper must define a narrower scientific object and prove it with interventions, hard negatives, and task contracts.

## 2. Direct architectural threats

| Work | Status | Occupied contribution | Key evidence | Consequence for this project |
|---|---|---|---|---|
| [CountLLM](https://openaccess.thecvf.com/content/CVPR2025/html/Yao_CountLLM_Towards_Generalizable_Repetitive_Action_Counting_via_Large_Language_Model_CVPR_2025_paper.html) | CVPR 2025 | RGB video encoder -> 12-layer periodicity transformer -> 64 learned periodicity queries -> periodic representations/tokens -> Vicuna-7B + text prompt | VideoMAE: RepCount 0.162 MAE / 0.639 OBO; UCFRep 0.116 / 0.839; Countix 0.215 / 0.801; LoRA rank 16; 8 A100 | “encoder -> n periodic tokens -> language model” is not new. Replacing RGB with skeleton is insufficient. |
| [Efficient Action Counting with Dynamic Queries](https://arxiv.org/html/2403.01543v4) | arXiv preprint | DETR-style set prediction where each dynamic query corresponds to a cycle instance | Q=40, T=512, 42.38M params; RepCountA 0.2622 / 0.5430 | Cycle-instance query tokens are occupied. |
| [OVRCounter](https://arxiv.org/abs/2407.17085) | 2024 preprint/project | Free-form text specifies which repeated action to count and localize | 72K+ clips; ViViT + cross-attention; text-conditioned and video-conditioned performance are nearly identical | Open-vocabulary/query-conditioned counting is occupied, and the small text gain is an explicit baseline challenge. |
| LiFT | Smart Health 2025 | MotionBERT-derived 3D skeleton, five kinematic-chain motion patches, text questions, shared ViLT-style transformer, joint action recognition and counting | Olympia: 7,618 videos and 152,360 QA; 76.5% recognition; 85.3% OBO | Skeleton + body-part tokens/patches + language + repetition counting is occupied. |
| [Count What Repeats / PAMS](https://openaccess.thecvf.com/content/CVPR2026F/html/Gao_Count_What_Repeats_Period-Adaptive_Multi-Scale_Consistency_for_Self-Supervised_Repetitive_Action_CVPRF_2026_paper.html) | CVPR 2026 Findings | Unlabeled skeleton RAC with period-adaptive multi-scale temporal cycle consistency and phase alignment | ~12M encoder; single A100; RepCount 0.129 / 0.842; Countix 0.098 / 0.879; UCFRep 0.208 / 0.686 | Skeleton periodicity, phase, tempo, and multi-scale consistency are occupied. |
| JTSPS-Net | IEEE TCSVT 2024 | Joint-wise temporal self-similarity and coarse-to-fine local periodic selection | FitnessRep 2,110 videos; reported RepCount 0.302 / 0.476 and UCFRep 0.357 / 0.575 in later comparison | Joint/body-part periodic selection is occupied. |
| SSTRAC | IEEE Access 2025 | 2D skeleton -> MotionBERT/DSTFormer-style motion encoder -> multi-scale temporal representation -> density map | 256 input frames; 8 heads; depth 3/5; single 3080Ti | Skeleton -> motion encoder -> multi-scale periodic representation is occupied. |
| CEPMS-Net | EAAI 2026 | 33-joint pose, part decomposition, local/global multi-scale convolution and bidirectional cross-attention | 1.73M params; 68.5M FLOPs; 28.6 FPS | Part-level periodic modeling and local/global fusion are occupied. |
| [D²-STX](https://openaccess.thecvf.com/content/CVPR2026F/html/Wang_D2-STX_Decoupling_Spatial-Temporal_Cross-Attention_for_Dual-branch_Repetitive_Action_Counting_CVPRF_2026_paper.html) | CVPR 2026 Findings | RGB + pose branches with decoupled spatial-temporal cross-attention | Official abstract reports gains on RepCount-A, UCFRep, Countix | Structured RGB/pose fusion is occupied, though not explicit semantic periodic tokens. |
| [Unsupervised Discovery of Long-Term Spatiotemporal Periodic Workflows](https://openaccess.thecvf.com/content/WACV2026/papers/Yang_Unsupervised_Discovery_of_Long-Term_Spatiotemporal_Periodic_Workflows_in_Human_Activities_WACV_2026_paper.pdf) | WACV 2026 | Pose/trajectory tokenization -> symbolic transcript -> periodic workflow graph for count, boundaries, completion, anomaly | 580 sequences, each 5-8 periods | “periodic decomposition -> tokens -> activity/workflow understanding” is occupied in symbolic form. |

## 3. Frequency, phase, and body-part semantic threats

| Work | Status | Occupied contribution | Consequence |
|---|---|---|---|
| DeepPhase | ACM TOG / SIGGRAPH 2022 | Multi-dimensional phase manifold with interpretable phase, frequency, amplitude, and offset; asynchronous body-region channels | The factor tuple and asynchronous part-wise phase representation are not new. |
| [PhaseMP](https://openaccess.thecvf.com/content/ICCV2023/html/Shi_PhaseMP_Robust_3D_Pose_Estimation_via_Phase-conditioned_Human_Motion_Prior_ICCV_2023_paper.html) | ICCV 2023 | Periodic autoencoder predicts amplitude, offset, frequency, and phase shift from joint velocities | Explicit A/F/S/B phase variables are occupied. |
| [POMP](https://openaccess.thecvf.com/content/CVPR2025/papers/Ji_POMP_Physics-consistent_Motion_Generative_Model_through_Phase_Manifolds_CVPR_2025_paper.pdf) | CVPR 2025 | Five-channel aligned phase manifold for motion type, speed, range, and timing | Strengthens the prior-art burden for phase-factor claims. |
| SPORT | IEEE TVCG 2025 | Body-Part Periodic Autoencoder plus GPT-3/CLIP body-part text content encoder | Body-part periodic latent + text semantics is highly occupied, albeit for generation. |
| Part-Wise Phase Representation | arXiv 2025 | Per-body-part periodic autoencoder and local style | Part-wise phase latent is occupied. |
| Modular Body-Part Phase Control | arXiv 2026 | Per-body-part sinusoidal latent with amplitude/frequency/phase shift/offset controlled by text | The exact factorized representation is a direct preprint threat. |
| [FS-VAE](https://openaccess.thecvf.com/content/ICCV2025/html/Wu_Frequency-Semantic_Enhanced_Variational_Autoencoder_for_Zero-Shot_Skeleton-based_Action_Recognition_ICCV_2025_paper.html) | ICCV 2025 | Skeleton DCT frequency modulation plus GPT-generated action/local-part/global descriptions and CLIP semantics | Skeleton frequency + body-part language alignment is occupied. |
| PoseFormerV2 | CVPR 2023 | DCT low-frequency coefficients as compact skeleton temporal tokens fused with time-domain tokens | Frequency-domain skeleton tokens are mature. |
| Decompose More and Aggregate Better | CVPR 2023 | Motion frequency features decomposed into multiple spaces, then aggregated | Generic multi-frequency decomposition is occupied. |
| [WaMo](https://openreview.net/forum?id=iutupTjoZo) | OpenReview/arXiv status; do not overstate acceptance | Joint-specific time-varying wavelet decomposition, low/high/multi-frequency tokens, intra/inter-frequency attention, inverse reconstruction, text retrieval alignment | “wavelet/multi-frequency motion tokens + text retrieval” is directly occupied. |
| [FDSM](https://arxiv.org/abs/2604.09063) | 2026 arXiv / publisher status must be cited conservatively | Semantic-guided spectral residual and adaptive spectral loss for skeleton-text matching | Frequency-enhanced skeleton-text alignment is occupied. |

## 4. Motion-language and interpretable-token threats

| Work | Status | Occupied contribution | Consequence |
|---|---|---|---|
| LangPose | WACV 2026 | 2D skeleton -> MotionBERT-style encoder -> global POSE token aligned with BERT text | A skeleton-text baseline with a single global token is mandatory. |
| SINC | ICLR 2025 | Shared sparse lexicalized motion-language representation where dimensions have word meaning | “interpretable semantic motion embedding” is occupied. |
| PST | ICML 2026 Spotlight | Joint, temporal-segment, and holistic motion-to-text-token alignment | Multi-scale part/segment token alignment is occupied. |
| PURLS | CVPR 2024 | GPT body-part and temporal-interval descriptions for zero-shot skeleton action recognition | Part and interval language supervision is occupied. |
| Motion Patches | CVPR 2024 | Body-part motion patches and ViT representation | Body-part motion patches are occupied. |
| PL-TMR / ReMoGPT | AAAI 2025 | Independent part encoders, contrastive retrieval, retrieval-augmented LLM context | Part tokens + retrieval + LLM is occupied. |
| TMR-MIML / MGSI | ACM MM 2024 | Atomic motion instances, phrase bags, event/action/entity hierarchy, graph interaction | Fine-grained multi-instance semantics is occupied. |
| CAR | ECCV 2024 | Chronology-aware retrieval with event-order hard negatives | Event-order negatives are mandatory, not an optional add-on. |
| KinMo | ICCV 2025 | Global action, kinematic groups, and group-interaction text hierarchy | Hierarchical body-group semantics is occupied. |
| MoCHA | 2026 preprint | Caption canonicalization to motion-recoverable action/body-part/direction information | A skeleton-only project must remove object, scene, intent, and camera semantics that skeleton cannot recover. |
| MotionGPT / LaMP / LLaMo / MG-MotionLLM / HMVLM | 2023-2026 | Motion tokenization, query tokens, continuous motion instruction tuning, and multi-granularity motion-language models | “motion tokens sent to an LLM/VLM” is not a contribution by itself. |

## 5. What remains plausibly open

The literature search did not identify one formal paper that simultaneously requires all of the following:

1. A small ordered set of explicit periodic factors bound to frequency/period, phase, amplitude/range, local tempo drift, body-part support, temporal support, confidence, and non-periodic residual.
2. A language query that changes which cycle/component is selected or which event granularity counts as one repetition.
3. Compound, asynchronous, and nonstationary motion where multiple body parts or temporal segments have different rhythms.
4. Direct token-level falsification through probes, swaps, interventions, missing-token tests, and anti-collapse metrics.
5. A unified evaluation spanning query-conditioned count/localization, motion-text retrieval/QA, open-set no-period abstention, and cross-dataset robustness.

This is a narrow combination gap, not a novelty conclusion. A method paper must show why the structure is identifiable and necessary, rather than merely concatenating known components.

## 6. Defensible claim boundary

Permissible working scope:

> language-queryable human kinematic and periodic-motion understanding from skeleton sequences.

Do not claim generic video content understanding from skeleton alone. Skeletons omit object identity, scene context, appearance, camera behavior, and many human-object interactions.

## 7. Experiment-quality floor

### 7.1 Counting and localization

- Datasets: RepCount, UCFRep, Countix; optionally a legal text-conditioned/pose-accessible set.
- Metrics: MAE, OBO, density-map error, cycle-boundary F1/tIoU, circular phase error, local-tempo MAE.
- Required baselines: RepNet, TransRAC, CountLLM, OVRCounter, PAMS, JTSPS/CEPMS, SSTRAC, and equal-parameter controls.
- Required protocols: in-domain, cross-dataset, unseen-action or held-out-action, real pose-extraction noise.

### 7.2 Motion-language

- Datasets: HumanML3D and KIT-ML official splits; BABEL for intervals/dense semantics; NTU60/120 or Kinetics-Skeleton for zero-shot action semantics.
- Retrieval metrics: all-gallery bidirectional T2M/M2T R@1/2/3/5/10, MedR, not only batch-of-32 R-precision.
- Required baselines: TMR, LangPose, Motion Patches, PL-TMR, SINC, WaMo, PST, and equal-parameter global/multi-token controls.
- Required hard negatives:
  - same action, different speed or period;
  - same frequency, different action or body part;
  - phase shift;
  - cycle/event order permutation;
  - same duration, different count;
  - periodic versus residual swap;
  - compound motions with competing rhythms.

### 7.3 Token semantics

For every claimed token attribute:

- linear and nonlinear probes;
- direct intervention and swap tests;
- expected equivariance/invariance tests;
- token permutation, drop, merge, duplicate, and replacement;
- effective rank, pairwise cosine, coverage, redundancy, and collapse diagnostics;
- off-target drift under single-factor intervention.

A high retrieval score does not establish token semantics.

### 7.4 Statistical and efficiency standards

- At least three seeds for the selected model and all central equal-parameter controls.
- Mean, standard deviation, bootstrap confidence intervals, and paired significance where legal.
- Parameter count, training GPU-hours, inference latency, FLOPs, peak memory, and preprocessing cost.
- Hyperparameter-selection data must be separated from final test data.
- Report failure cases and negative results that falsify broad claims.

## 8. Immediate novelty red lines

The following titles/claims are already indefensible:

- first periodic tokens for video or motion understanding;
- first skeleton periodic representation;
- first frequency/phase-aware skeleton model;
- first body-part periodic representation;
- first text-conditioned repetition counter;
- first motion tokens aligned with language;
- first interpretable motion-language embedding.

The next ARIS stage must select a falsifiable scientific contract, not a module list.

