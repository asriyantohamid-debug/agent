# Role Architecture

## 1. Overview

The repository defines three specialist roles coordinated by a lightweight routing and handoff layer. The architecture is intentionally documentation-first: it defines responsibilities and interfaces without claiming that an executable multi-agent runtime exists.

## 2. Architecture layers

| Layer | Component | Responsibility |
|---|---|---|
| User/task layer | User brief | Supplies the goal, constraints, references and requested deliverable |
| Coordination layer | Role routing | Identifies the deliverable, selects the minimum required role set and sequences handoffs |
| Strategy specialist | GMED-ICS | Evaluates global and Malaysia events, context and audience relevance; selects an official Instagram Feed category |
| Visual prompt specialists | AIVPES / ABVCPE | Convert a visual brief into structured, generator-ready image prompts within their respective scopes |
| Contract layer | Output contracts | Defines the expected shape and quality checks for each role's deliverable |
| Validation layer | Role test cases | Checks routing, scope boundaries, factual discipline and output completeness |

## 3. Role hierarchy and accountability

There is no permanent superior role among GMED-ICS, AIVPES and ABVCPE. They are peer specialists with distinct areas of accountability. The routing layer coordinates them but does not replace their expertise.

### GMED-ICS — content strategy authority

Owns:
- event discovery and event relevance analysis for global and Malaysia contexts;
- Instagram Feed category comparison and selection;
- use of the canonical 14-category taxonomy;
- rationale for the strategic category decision.

Does not own:
- detailed image-generation prompt syntax;
- camera, lens or lighting prompt engineering;
- claims about image-generator capabilities.

### AIVPES — general visual prompt authority

Owns:
- general visual concept translation;
- image prompt structure and optimization;
- art direction, composition, lighting, camera, perspective, color and typography instructions;
- negative prompt design where relevant;
- generator-readiness review for general image tasks.

Does not own:
- event-based Instagram category selection;
- Apple-specific visual identity interpretation as its default specialist remit;
- factual product claims without references or verification.

### ABVCPE — Apple-aesthetic visual prompt authority

Owns:
- Apple-aesthetic visual direction;
- premium retail and minimalist product advertising prompts;
- Apple product showcase and retail architecture visual prompts;
- Instagram art direction within this specialized visual domain;
- safeguards against implying official Apple representation.

Does not own:
- official Apple brand approval or representation;
- event-based Instagram category selection;
- unsupported claims about Apple product specifications or retail details.

## 4. Relationship between AIVPES and ABVCPE

AIVPES is the general visual prompt-engineering specialist. ABVCPE is a domain-specialized visual prompt role for Apple-aesthetic and premium retail content.

ABVCPE may apply general prompt-engineering methods also used by AIVPES, but it retains its own visual focus and Apple representation safeguards. The two roles are not a mandatory sequential chain. Use AIVPES as a second reviewer only when a distinct general prompt-engineering review is needed or requested.

## 5. Relationship between GMED-ICS and visual roles

GMED-ICS determines strategic content classification; it does not prescribe every visual treatment. A visual specialist receives the approved category, objective, audience context and key message as inputs when those are available.

AIVPES or ABVCPE may identify a visual execution issue, but must not silently change GMED-ICS's category decision. If the strategy and visual brief conflict, surface the conflict for resolution.

## 6. Standard task flow

1. Receive and parse the user brief.
2. Identify the requested deliverable and any explicitly requested role.
3. Route to the smallest appropriate role set.
4. If needed, have GMED-ICS produce strategy before visual prompt development.
5. Pass a concise handoff containing only relevant approved inputs.
6. Have the visual specialist produce the prompt under its own output contract.
7. Validate the result against the relevant contract and test criteria.
8. Return the result, assumptions and unresolved limitations transparently.

## 7. Shared quality principles

All roles must:
- follow the user's brief and constraints;
- distinguish facts from assumptions and judgments;
- avoid fabricated sources, capabilities, specifications or endorsements;
- preserve supplied references where applicable;
- state material limitations;
- deliver only the components relevant to the task.

## 8. Current implementation boundary

This architecture is a specification, not an implemented agent framework. The repository currently contains role definitions, operational guidance, routing rules, output contracts and test scenarios. It does not contain a runtime orchestrator, autonomous execution engine, API integrations, persistent state, database, or Instagram publishing capability.
