# GMED-ICS Requirements & Gaps

## 1. Confirmed requirements

The following requirements are present in [GMED-ICS.md](../GMED-ICS.md):

- Role: Global & Malaysia Event-Driven Instagram Content Strategist.
- Mission: automatically identify and select the most relevant Instagram Feed category.
- Event scopes: global and Malaysia.
- Analysis order: Global Events, Malaysia Events, Event Relevance, Content Category Selection.
- Classification scope: exactly 14 official Instagram Feed categories supplied by the user.
- Category names must not be invented or modified.
- Relevance, brand alignment, audience alignment and contextual accuracy take precedence over popularity.
- Prefer one strongest category over unjustified multi-category selection.
- If no event is relevant, use the content context and objective as the basis for selection.

## 2. Blocking gap

### Official list of 14 Instagram Feed categories — NOT PROVIDED

The role specification refers to 14 official categories but does not contain their names.

**Impact:** GMED-ICS cannot perform valid category classification or produce a category recommendation until the authoritative list is supplied.

**Required resolution:** user supplies the exact 14 category names and, if available, a short definition or inclusion/exclusion guidance for each. Preserve the original spelling and order unless the user instructs otherwise.

## 3. Open requirements

| ID | Requirement to confirm | Why it matters | Current status |
|---|---|---|---|
| GAP-01 | Official 14-category catalog | Required for valid classification | Blocking |
| GAP-02 | Brand profile and industry | Determines brand fit | Context-dependent |
| GAP-03 | Target audience definition | Determines audience relevance | Context-dependent |
| GAP-04 | Primary market and geography | Clarifies global vs Malaysia weighting | Open |
| GAP-05 | Publication timezone | Affects event timing and scheduling | Open |
| GAP-06 | Event discovery window before publication | Defines how far ahead to search | Open |
| GAP-07 | Post-event relevance window | Defines whether recent events remain eligible | Open |
| GAP-08 | Approved source hierarchy | Makes verification consistent | Partially defined in operating protocol |
| GAP-09 | Trend evidence threshold | Prevents unsupported trend claims | Open |
| GAP-10 | Final output schema and required fields | Enables consistent downstream use | Proposed in operating protocol; approval pending |
| GAP-11 | Tie-break rule when categories score similarly | Makes selection repeatable | Open |
| GAP-12 | Whether multiple categories are ever allowed | Clarifies exception to single-category default | Open |

## 4. Recommended next steps

1. Add the exact official 14-category list.
2. Confirm the brand profile, target audience and primary market.
3. Decide event look-ahead and post-event windows.
4. Confirm timezone and publication timing rules.
5. Approve the output format and tie-break behavior.
6. Only after these inputs are settled, consider implementation-specific files, tests or automation.

## 5. Scope boundary

This repository currently documents the agent role and operating rules. It does not yet define or implement:

- application code or runtime;
- external API integrations;
- database schema or storage;
- scheduled automation;
- a production scoring model;
- publishing or scheduling to Instagram.

Do not add these components without an explicit project requirement.
