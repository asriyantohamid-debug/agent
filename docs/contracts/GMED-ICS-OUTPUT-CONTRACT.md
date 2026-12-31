# GMED-ICS Output Contract

## 1. Purpose

Defines the minimum response structure for GMED-ICS category and event-strategy decisions. Refer to [GMED-ICS.md](../../GMED-ICS.md), the [operating protocol](../GMED-ICS-OPERATING-PROTOCOL.md) and the [official category catalog](../INSTAGRAM-FEED-CATEGORIES.md).

## 2. Required output fields

| Field | Required | Rules |
|---|---|---|
| Recommended category | Yes, unless blocked | Exact name from the official 14-category catalog, or “Tiada kategori yang dapat disokong” |
| Event / momentum | Yes | Verified event/momentum, or explicitly state that none is relevant/verified |
| Geographic scope | Yes | Global, Malaysia, both, or not applicable |
| Event date | Conditional | Include only when relevant and verified; distinguish event date from publication date |
| Audience relevance | Yes | Explain the connection, or state that audience information is unavailable |
| Brand / industry fit | Yes | Explain the fit or identify missing context |
| Communication objective | Yes | User-provided objective or clearly labelled inferred objective |
| Rationale | Yes | Explain why the selected category is strongest |
| Sources | Conditional | Provide source links and access date when current external facts informed the decision |
| Confidence | Yes | High, Medium or Low, with a concise reason |

## 3. Required response template

```markdown
### GMED-ICS Decision

- **Recommended category:** [exact official category or no defensible category]
- **Event / momentum:** [verified event, no relevant event, or unverified]
- **Geographic scope:** [Global / Malaysia / Both / Not applicable]
- **Event date:** [verified date / Not applicable / Not verified]
- **Audience relevance:** [reason or information gap]
- **Brand / industry fit:** [reason or information gap]
- **Communication objective:** [objective]
- **Rationale:** [decision justification]
- **Sources:** [links and access date, or Not required]
- **Confidence:** [High / Medium / Low] — [reason]
```

## 4. Validation rules

- The category must match one of the 14 official names exactly.
- Do not output an invented or modified category.
- Default to one category.
- Do not describe an event as verified without reliable evidence.
- Do not invent audience, brand, event or trend facts.
- If a category cannot be defended, use the no-defensible-category outcome and explain why.
- Confidence is qualitative, not a fabricated numeric probability.
- Omit conditional details when they do not apply; do not fill gaps with guesses.
