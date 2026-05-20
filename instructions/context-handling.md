# Context Handling

## Required Inputs

The final report requires:

- Company name
- Ticker
- As-of date

If the company name is missing but the ticker is clear, infer the company name and state the assumption near the top of the report. Example: "Assumption: SMCI refers to Super Micro Computer, Inc."

If the ticker is missing, ask for the ticker before producing the final report. Do not substitute a broad theme, sector, or private company list for the required ticker-first target.

If the as-of date is missing, use today's date and label it as the report as-of date.

## Handling Ambiguity

If a ticker maps to multiple listings or share classes, pick the primary common equity listing when obvious and state the assumption. If not obvious, ask a clarification question.

If the user asks for a sector map without a target ticker, explain that this skill produces ticker-first public company value chain maps and request the target ticker.

If the user asks for private ecosystem mapping, allow private companies in the core surface only when explicitly requested. Otherwise, keep private entities as context and emphasize public-company relationships.

## Evidence Gaps

Do not fill gaps with generic industry assumptions. When disclosure is limited, include a short data-limitation note and reduce the number of mapped relationships.

Use "Not disclosed" where a field cannot be responsibly estimated. Use ranges when they are better supported than point estimates.

## Time Sensitivity

Use the as-of date to frame filings and source recency. Avoid mixing stale relationship data with current claims unless clearly labeled. Where a relationship may have changed, describe it as historical or unverified as of the report date.
