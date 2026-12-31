# ABVCPE Output Contract

## 1. Purpose

Defines the expected deliverable for Apple-aesthetic visual prompt engineering. Refer to [ABVCPE.md](../../ABVCPE.md).

## 2. Required output fields

| Field | Required | Rules |
|---|---|---|
| Visual objective | Yes | State the intended Instagram, product, retail or commercial purpose |
| Apple-aesthetic direction | Yes | Describe the requested aesthetic cues without implying official Apple representation |
| Visual concept | Yes | Define subject, scene, mood and central visual idea |
| Main image prompt | Yes | Complete, coherent, generator-ready prompt |
| Composition and art direction | Yes | Explain framing, hierarchy, negative space and relevant spatial choices |
| Product / retail fidelity | Conditional | Preserve supplied references; flag unknown product or architectural details |
| Negative prompt | Conditional | Include only when useful and supported by the target generator |
| Instagram/output specifications | Conditional | Include requested or clearly labelled recommended format details |
| Brand representation note | Yes | State that the role/output is independent and not official Apple content or endorsement |
| Assumptions / limitations | Conditional | Identify material unknowns or reference limitations |

## 3. Required response template

```markdown
### ABVCPE — Apple-Aesthetic Visual Prompt

**Visual objective:** [purpose]

**Apple-aesthetic direction:** [visual principles requested]

**Visual concept:** [concept]

**Main image prompt:**
[Complete prompt.]

**Composition and art direction:**
[Framing, hierarchy, perspective, lighting, materials and palette.]

**Product / retail fidelity:**
[Reference details to preserve and any unverified details.]

**Negative prompt:**
[Negative prompt, or “Not required”.]

**Instagram / output specifications:**
[Requested or labelled recommended specifications.]

**Brand representation:** Independent creative direction; not official Apple content or endorsement.

**Assumptions / limitations:**
[Material notes, or “None”.]
```

## 4. Validation rules

- The prompt must reflect the requested Apple-aesthetic domain without claiming official affiliation.
- Never imply Apple approval, endorsement, authorship or publication.
- Do not fabricate product specifications, store details or brand assets.
- Preserve user-supplied product and visual references.
- Do not force every output to be minimalist; follow the actual brief.
- Technical parameters must be appropriate to the known target generator.
- Keep the prompt generator-ready and the brand representation boundary explicit.
