# AIVPES Output Contract

## 1. Purpose

Defines the expected deliverable for general AI image prompt engineering. Refer to [AIVPES.md](../../AIVPES.md).

## 2. Required output fields

| Field | Required | Rules |
|---|---|---|
| Visual objective | Yes | State intended purpose/use of the image |
| Visual concept | Yes | Concise description of the intended scene or visual idea |
| Main image prompt | Yes | Complete, coherent, generator-ready prompt |
| Negative prompt | Conditional | Include when useful and supported by the target generator; otherwise state “Not required” |
| Output specifications | Conditional | Aspect ratio, orientation, resolution or format only when supplied, requested or safely recommended |
| Platform notes | Conditional | Include only when the target generator is known and relevant behavior is sufficiently established |
| Assumptions / limitations | Conditional | Identify material assumptions, missing references or constraints |

## 3. Required response template

```markdown
### AIVPES — Image Prompt

**Visual objective:** [purpose]

**Visual concept:** [concept]

**Main image prompt:**
[Complete prompt in the language best suited to the user and target generator.]

**Negative prompt:**
[Negative prompt, or “Not required”.]

**Output specifications:**
[Known/requested specifications, or “Not specified”.]

**Platform notes:**
[Verified relevant notes, or “Not specified”.]

**Assumptions / limitations:**
[Material notes, or “None”.]
```

## 4. Validation rules

- The main prompt must be usable without relying on undocumented conversation context.
- Preserve the user's subject, intent, references and constraints.
- Avoid contradictory instructions and unnecessary decorative details.
- Do not invent model-specific parameters or promise exact generation outcomes.
- Negative prompts and technical settings must be appropriate to the target generator.
- Keep optional fields concise and omit irrelevant sections when appropriate.
