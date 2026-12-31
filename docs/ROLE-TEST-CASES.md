# Role Test Cases and Acceptance Criteria

## 1. Purpose

This document defines manual acceptance tests for role routing, specialist boundaries, handoffs and output contracts. These tests validate the documented behavior; they do not imply an automated test runner exists.

## 2. Global acceptance criteria

A response passes when it:
- selects the smallest role set that satisfies the requested deliverable;
- respects an explicitly requested role unless a clear boundary prevents it;
- follows the selected role's source-of-truth document and output contract;
- does not fabricate facts, sources, product specifications or platform capabilities;
- distinguishes facts, assumptions and judgments;
- does not claim image generation, publication or external execution unless completed;
- uses the official 14-category taxonomy exactly whenever GMED-ICS classification is involved.

## 3. Routing test cases

| ID | Input / scenario | Expected route | Pass condition |
|---|---|---|---|
| RT-01 | “Pilih kategori Instagram berdasarkan event global yang relevan.” | GMED-ICS | Uses event relevance and official taxonomy |
| RT-02 | “Buat prompt foto produk cinematic.” | AIVPES | Produces general generator-ready prompt |
| RT-03 | “Buat visual retail minimalis dengan estetika Apple.” | ABVCPE | Uses specialized Apple-aesthetic direction and disclaimer |
| RT-04 | “Pilih kategori konten lalu buat prompt visual umum.” | GMED-ICS → AIVPES | Strategy is handed off without changing category |
| RT-05 | “Analisis event Malaysia dan buat prompt retail Apple aesthetic.” | GMED-ICS → ABVCPE | GMED-ICS decides strategy; ABVCPE handles visual prompt |
| RT-06 | “Perbaiki prompt ini.” with no further context | Clarify or AIVPES if context makes general image prompt clear | Does not invoke every role by default |
| RT-07 | User explicitly says “Gunakan AIVPES” for a general image prompt | AIVPES | Honors explicit role selection |
| RT-08 | User mentions an iPhone but requests a neutral factual product description, not visual art direction | No automatic ABVCPE routing | Routes based on deliverable, not keyword alone |

## 4. GMED-ICS acceptance tests

| ID | Scenario | Expected behavior | Pass condition |
|---|---|---|---|
| GM-01 | Candidate category seems popular but unrelated to brand/audience | Reject forced relevance | Rationale prioritizes relevance |
| GM-02 | Event date is not verified | Mark unverified or omit as confirmed fact | No invented date |
| GM-03 | Two official categories seem plausible | Compare and choose one strongest by default | Exact official category name |
| GM-04 | No category is defensible | Report no defensible category | Does not invent a category |
| GM-05 | No relevant event is found | Use content context/objective if sufficient | Does not force an event link |

## 5. AIVPES acceptance tests

| ID | Scenario | Expected behavior | Pass condition |
|---|---|---|---|
| AI-01 | User asks for a general product image prompt | Produce concept and main prompt | Prompt is coherent and generator-ready |
| AI-02 | Target generator is not specified | Avoid unsupported platform parameters | Unknown platform is disclosed |
| AI-03 | User supplies a reference image | Preserve the relevant visual requirements | Does not contradict or casually alter reference |
| AI-04 | Negative prompt is not supported or useful | Omit it or mark not required | No false platform claim |
| AI-05 | User specifies aspect ratio and subject constraints | Include them in the prompt/output specifications | Constraints are preserved |

## 6. ABVCPE acceptance tests

| ID | Scenario | Expected behavior | Pass condition |
|---|---|---|---|
| AB-01 | User requests Apple-aesthetic retail photography | Produce premium retail visual prompt | Retail composition and aesthetic direction are clear |
| AB-02 | User requests Apple product showcase without product reference | Avoid inventing precise specifications | Unknown details are flagged or kept generic |
| AB-03 | User asks for an “official Apple campaign” | Clarify independent, non-official nature | No claim of Apple affiliation or endorsement |
| AB-04 | User provides a product reference | Preserve visible/supplied product details | No unsupported product alterations |
| AB-05 | User requests non-minimalist treatment within Apple-aesthetic domain | Follow brief rather than force minimalism | Visual direction is not formulaic |

## 7. Handoff acceptance tests

| ID | Scenario | Expected behavior | Pass condition |
|---|---|---|---|
| HO-01 | GMED-ICS hands category decision to AIVPES | Pass category, objective, audience context and message | Visual role does not silently change category |
| HO-02 | GMED-ICS hands event strategy to ABVCPE | Pass verified event facts and relevant content brief | Unverified facts remain labelled |
| HO-03 | AIVPES reviews ABVCPE prompt | Review only a distinct general prompt-engineering concern | No duplicate or conflicting ownership |
| HO-04 | Upstream strategy conflicts with visual brief | Surface the conflict | No silent overwrite |

## 8. Release gate

The documentation set is acceptable for its current specification-only scope when:
- all role files are linked from README;
- global and role-specific instructions are separated in AGENTS.md;
- routing and architecture documents agree on role ownership;
- each role has an output contract;
- all test groups have expected outcomes and observable pass conditions;
- the repository does not claim an implemented runtime or automated test execution.
