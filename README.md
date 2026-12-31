# Multi-Role AI Agent Specification

A documentation-first repository defining three specialist AI roles for Instagram content strategy and AI image-prompt engineering, together with their routing rules, architecture, output contracts and acceptance tests.

> **Implementation status:** Specification and documentation only. The repository does not currently contain an executable orchestrator, autonomous agent runtime, image-generation service, database, API integration or Instagram publishing integration.

## 1. Role system

| Role | Responsibility | Definition |
|---|---|---|
| **GMED-ICS** | Global and Malaysia event-driven Instagram content strategy and selection from the official 14 Feed categories | [GMED-ICS.md](GMED-ICS.md) |
| **AIVPES** | General AI image prompt engineering and generator optimization | [AIVPES.md](AIVPES.md) |
| **ABVCPE** | Apple-aesthetic visual prompts, premium retail photography and minimalist product advertising | [ABVCPE.md](ABVCPE.md) |

The three roles are peer specialists. A lightweight routing specification selects one role or a minimal sequence of roles according to the requested deliverable.

## 2. Architecture and routing

- [ROLE-ARCHITECTURE.md](ROLE-ARCHITECTURE.md) — layers, responsibilities, role boundaries and handoff model.
- [ROLE-ROUTING.md](ROLE-ROUTING.md) — task identification, role selection, multi-role sequencing and fallback behavior.
- [AGENTS.md](AGENTS.md) — global repository instructions and role-specific mandatory rules.

## 3. Output contracts

Each specialist has a defined response structure and validation rules:

- [GMED-ICS Output Contract](docs/contracts/GMED-ICS-OUTPUT-CONTRACT.md)
- [AIVPES Output Contract](docs/contracts/AIVPES-OUTPUT-CONTRACT.md)
- [ABVCPE Output Contract](docs/contracts/ABVCPE-OUTPUT-CONTRACT.md)

## 4. Operational references

- [Official Instagram Feed Categories](docs/INSTAGRAM-FEED-CATEGORIES.md) — canonical user-provided list of exactly 14 categories. This taxonomy applies to GMED-ICS only.
- [GMED-ICS Operating Protocol](docs/GMED-ICS-OPERATING-PROTOCOL.md) — event discovery, verification, relevance assessment and category selection.
- [GMED-ICS Requirements & Gaps](docs/REQUIREMENTS-GAPS.md) — confirmed requirements and unresolved GMED-ICS inputs.
- [Role Test Cases](docs/ROLE-TEST-CASES.md) — routing, specialist, handoff and release acceptance criteria.

## 5. Standard task flow

1. Identify the requested deliverable and explicit role instruction.
2. Consult [ROLE-ROUTING.md](ROLE-ROUTING.md) to select the smallest appropriate role set.
3. Use GMED-ICS first when an event-driven category decision is required.
4. Hand off only the relevant approved context to AIVPES or ABVCPE for visual prompt development.
5. Validate the result against the relevant output contract and [role test cases](docs/ROLE-TEST-CASES.md).

## 6. Key boundaries

- GMED-ICS must use only the exact 14 categories in the official catalog.
- AIVPES owns general image-prompt engineering.
- ABVCPE owns Apple-aesthetic visual prompt work and must not imply official Apple affiliation, approval or endorsement.
- AIVPES and ABVCPE are not a mandatory sequential chain.
- Do not fabricate event facts, product specifications, platform capabilities or sources.
- Do not claim image generation, publishing or runtime execution unless actually performed.

## 7. Repository structure

```text
agent/
├── AGENTS.md
├── README.md
├── GMED-ICS.md
├── AIVPES.md
├── ABVCPE.md
├── ROLE-ROUTING.md
├── ROLE-ARCHITECTURE.md
└── docs/
    ├── GMED-ICS-OPERATING-PROTOCOL.md
    ├── INSTAGRAM-FEED-CATEGORIES.md
    ├── REQUIREMENTS-GAPS.md
    ├── ROLE-TEST-CASES.md
    └── contracts/
        ├── GMED-ICS-OUTPUT-CONTRACT.md
        ├── AIVPES-OUTPUT-CONTRACT.md
        └── ABVCPE-OUTPUT-CONTRACT.md
```

## 8. Change management

When a role's scope or behavior changes, update its role definition, output contract, relevant routing/architecture guidance and test cases together. Keep this README as the documentation entry point and do not add runtime infrastructure without an explicit requirement.
