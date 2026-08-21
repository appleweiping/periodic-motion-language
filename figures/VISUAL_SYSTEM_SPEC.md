# Academic Figure Visual-System Specification

**Generated**: 2026-08-21 23:56:38 +08:00

**Target**: ICASSP-ready Introduction, Motivation, and Method Architecture figures for the periodic-motion-language paper.

**Authoring backend**: Codex bundled `@oai/artifact-tool` through editable JavaScript `.mjs` sources and editable PowerPoint `.pptx` output. Raster-only AI generations are prohibited for modules, arrows, text, curves, equations, or partition frames.

**Status**: visual contract frozen; figure content remains gated on the accepted scientific/method contract.

## 1. Evidence from the previous paper

The prior TempoRAC figure sources and final PDF were inspected rather than copied.

Useful patterns to retain:

- a shared input at the left of an Introduction comparison;
- aligned existing-method and proposed-method lanes;
- overview plus a local expansion in the Architecture figure;
- low-saturation academic colors and restrained labels.

Defects that must not recur:

- line-plus-triangle arrowheads instead of native connected arrows;
- effective 5.0–5.7 pt labels after LaTeX scaling;
- excessive roundrect/card vocabulary;
- ambiguous `Model M_i` semantics;
- multiple competing reading directions;
- quality assurance based only on a low-resolution render;
- conceptual figures presented without real experiment plots.

## 2. Figure roles

### 2.1 Introduction / Motivation figure

Purpose: make the scientific contradiction understandable within five seconds.

Permitted content:

- one shared skeleton-motion input;
- one or two controlled motion examples;
- an existing-representation lane;
- the proposed representation lane;
- a compact query/output comparison;
- at most one short equation or typed-token legend.

Prohibited content:

- backbone depth;
- optimizer or training losses;
- full decoder graph;
- detailed fusion blocks;
- more than two levels of nested boxes;
- a miniaturized Architecture figure.

The figure should answer:

1. Why does a global/opaque motion token fail?
2. What ambiguity or compound rhythm requires a language query?
3. What becomes observable with explicit periodic factors?

### 2.2 Method Architecture figure

Purpose: specify data flow, module ownership, training paths, and outputs.

Required zones after method freeze:

1. skeleton preprocessing and kinematic motion encoder;
2. explicit periodic decomposition;
3. ordered typed periodic tokens plus residual/null representation;
4. text encoder and semantic query/prototype representation;
5. cross-modal alignment or query-conditioned selection;
6. task heads and their exact outputs;
7. training-only constraints, visually separated from inference;
8. a local zoom explaining the token schema or phase relation.

The Architecture figure may use overview-plus-detail, but every expansion must have a visible mapping to its parent module.

## 3. Canvas and publication scaling

- Editable source canvas: wide 16:9 PowerPoint coordinate system, normally 13.333 × 7.5 in.
- Final crop follows the actual figure bounding box; unused slide margin is not exported into the paper.
- ICASSP double-column target width: approximately 7.0–7.15 in.
- Single-column target width: approximately 3.4–3.5 in.
- All critical labels must remain at least 7.2 pt after final LaTeX scaling; preferred 7.5–8.5 pt.
- At a 13.333-to-7.1 scale, source labels should normally be at least 14 pt.
- Section titles may use 17–20 pt source size; major module names 14–16 pt; auxiliary annotations 12.5–14 pt only when the final crop is narrower than the full slide.
- Maintain at least 0.28 in source safe margin from the cropped boundary.

## 4. Visual vocabulary

### 4.1 Neutrals

- Text: `#26313B`
- Secondary text: `#66717C`
- Main connector: `#394650`
- Auxiliary connector: `#9AA5AE`
- Outer partition: `#C9D1D8`
- Page background: `#FCFDFE`

### 4.2 Stable semantic colors

Use no more than four accent families.

- Motion / skeleton: border `#5D7FA3`, fill `#EDF3F8`
- Periodic factors / tokens: border `#4F8C7B`, fill `#EAF5F1`
- Language / query: border `#A97955`, fill `#F7EFE8`
- Output / verified relation: border `#8A6AA3`, fill `#F2EDF6`

A color keeps the same meaning throughout all figures. No module receives a unique decorative color.

### 4.3 Shapes

- Major modules: lightly rounded rectangles, radius visually equivalent to 4–6 px at final size.
- Typed tokens: compact rectangles or narrow vertical tiles; never pill badges.
- Partition frames: square or very lightly rounded, 0.75–1.0 pt source stroke.
- Major-module borders: 1.0–1.2 pt source stroke.
- Avoid dashboards, cards, buttons, glass effects, gradients, glow, heavy shadow, and decorative icons.

## 5. Connectors

- Use native PowerPoint connectors or artifact-tool connector primitives.
- Main flow: `#394650`, 1.5–1.8 pt source, uniform arrowhead.
- Auxiliary evidence/attention: `#9AA5AE`, 1.0–1.2 pt.
- Training-only supervision: one stable dashed line, never reused for another meaning.
- Prefer a straight line; permit one orthogonal bend when necessary.
- Shared inputs/outputs use a short bus or explicit fusion node.
- Arrow endpoints terminate at the target boundary; no line crosses text, penetrates a box, or leaves a detached arrowhead.
- Connectors render behind modules.

## 6. Curves and motion evidence

When a curve represents a trajectory, period, phase, or local tempo:

- use a continuous Bézier/polyline with smooth local variation;
- do not use a stock sine wave unless the scientific point is an exact sinusoid;
- show nonstationary local frequency or amplitude when claimed;
- omit chart axes, tick marks, grid, legend, and enclosing plot frame unless they carry required semantics;
- keep consistent scale when two curves are compared;
- use a small shaded temporal support only when it encodes an actual support interval.

Skeleton or motion strips:

- preserve aspect ratio;
- keep actor identity, orientation, attire/style, and viewpoint consistent;
- align frames on a common baseline;
- make periodic versus residual motion visible by trajectory overlays, not by toy icons.

## 7. Mathematical typography

- Use italic variables and upright operators.
- Render true subscripts and superscripts.
- Do not expose underscores.
- Keep (f_i), (phi_i), (a_i), (m_i^{part}), (m_i^{time}), and confidence/residual notation consistent across paper and figures.
- Place equations adjacent to the corresponding data flow.
- Equations must explain a computation, relation, or constraint; never use them as decoration.

## 8. Layout rules

- Choose one dominant reading direction per figure.
- Parallel comparison lanes use equal width, equal height, equal baseline, and equal internal padding.
- Leave enough whitespace for the complete connector body and arrowhead.
- Use a perceptible alignment grid for titles, modules, curves, formulas, and outputs.
- If space is insufficient, enlarge spacing or simplify content; do not shrink text below the publication threshold.
- Train and inference paths must not compete visually.
- Avoid T-shaped page-spanning forks, U-shaped return paths, crossings, and zigzags.

## 9. Source and deliverables

For each accepted figure deliver:

- `figures/src/<figure>.mjs`: editable artifact-tool source;
- `figures/editable/<figure>.pptx`: editable PowerPoint;
- `figures/pdf/<figure>.pdf`: vector PDF;
- `figures/render/<figure>.png`: high-resolution QA render;
- `figures/provenance/<figure>.json`: source-image/license/hash ledger;
- optional `figures/render/<figure>-gray.png`: grayscale legibility check.

Photos, rendered skeleton frames, or textures may be raster assets. Every module, connector, label, curve, partition, and equation remains editable.

## 10. Mandatory render QA

A figure is not complete until actual rendering verifies:

- no overflow or accidental line wrap;
- no clipped or stretched images;
- no overlaps;
- no arrow through a module or label;
- no arrowhead inside or beyond its intended boundary;
- no detached line/arrowhead;
- no ambiguous reading direction;
- consistent color meaning;
- correct mathematical notation;
- no placeholder or empty frame;
- no page-edge collision;
- legibility at actual one- or two-column print size;
- sufficient grayscale contrast.

For a revision, render old and new versions side by side and confirm that protected regions remain unchanged.

## 11. Content-freeze gate

Before Introduction or Architecture authoring begins, the accepted scientific contract must define:

- the primary falsifiable task;
- whether tokens are typed fields, relations, episodes, or another exact object;
- which paths exist at inference;
- which constraints are training-only;
- which baseline failure the Introduction figure demonstrates;
- which outputs have ground truth or direct evaluation.

Until that gate passes, only the visual system—not the scientific diagram—is frozen.

