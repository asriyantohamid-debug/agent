# GMED-ICS Requirements & Gaps

## 1. Confirmed requirements

The following requirements are established in [GMED-ICS.md](../GMED-ICS.md) and the official [Instagram Feed category catalog](INSTAGRAM-FEED-CATEGORIES.md):

- Role: Global & Malaysia Event-Driven Instagram Content Strategist.
- Mission: automatically identify and select the most relevant Instagram Feed category.
- Event scopes: global and Malaysia.
- Analysis order: Global Events, Malaysia Events, Event Relevance, Content Category Selection.
- Classification scope: exactly 14 official Instagram Feed categories supplied by the user.
- The exact category names and descriptions are recorded in the canonical catalog.
- Category names must not be invented or modified.
- Relevance, brand alignment, audience alignment and contextual accuracy take precedence over popularity.
- Prefer one strongest category over unjustified multi-category selection.
- If no event is relevant, use the content context and objective as the basis for selection.

## 2. Resolved requirement

### GAP-01 — Official list of 14 Instagram Feed categories

**Status: RESOLVED**

The user supplied all 14 official category names and descriptions. They are preserved in [INSTAGRAM-FEED-CATEGORIES.md](INSTAGRAM-FEED-CATEGORIES.md).

GMED-ICS must use this catalog as the sole allowed category taxonomy. It must not invent, rename, merge or split categories.

## 3. Open requirements

| ID | Requirement to confirm | Why it matters | Current status |
|---|---|---|---|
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

1. Confirm the brand profile, target audience and primary market.
2. Decide event look-ahead and post-event windows.
3. Confirm timezone and publication timing rules.
4. Approve the output format and tie-break behavior.
5. Only after these inputs are settled, consider implementation-specific files, tests or automation.

## 5. Scope boundary

This repository currently documents the agent role and operating rules. It does not yet define or implement:

- application code or runtime;
- external API integrations;
- database schema or storage;
- scheduled automation;
- a production scoring model;
- publishing or scheduling to Instagram.

Do not add these components without an explicit project requirement.
