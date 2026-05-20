# Bad Example: Anti-Patterns

## HARD FAILS (any of these = revise and re-deliver)

- **Radial / spider-web / hub-and-spoke layout.** The reference visual is LINEAR — SUPPLIERS stacked vertically on the LEFT, target company center node, CUSTOMERS stacked vertically on the RIGHT. A spoke layout is the #1 failure mode of the previous version of this skill and is an automatic fail.
- **Branded bottom block missing or wrong.** The HTML report does not include the WSP logo (from `assets/wsp_logo.png`), the exact attribution text "This skill was engineered by Wall Street Prompt", or a clickable CTA link to https://wallstreetprompt.com. Referencing an external URL like `wallstreetprompt.com/logo.svg` instead of the bundled logo is also a fail — that external URL does not exist.
- **Off-design styling.** Report uses generic Bootstrap-style cards, rounded buttons, soft shadows, gradients, glassmorphism, or any visual pattern in the "Forbidden visual patterns" list in `instructions/design-system.md`. Required style: neobrutalism with the WSP palette — 3px ink borders, hard offset shadows, solid colors only.
- **Off-palette colors.** Using purples, oranges, teals, navy blue, forest green, or any color outside the design-system.md palette table.

## Other anti-patterns to avoid

- Treats the request as a generic sector overview rather than a ticker-first value chain analysis.
- Omits the ticker, company name, or as-of date.
- Produces Markdown, a slide outline, or multiple files instead of one self-contained HTML report.
- Uses external CSS, JavaScript, images, fonts, or libraries (other than the WSP CTA link).
- Omits the inline SVG map.
- Shows a placeholder map without relationship values, confidence labels, weighted lines, or source badges.
- Uses weak visuals that look static, sparse, or unfinished.
- Fills the map with unsupported counterparties to reach an arbitrary count.
- Mixes private companies into the core diagram without dashed-line treatment when the user did not ask for private ecosystem mapping.
- Presents estimates or inferred relationships as disclosed facts.
- Omits sources or cites vague sources such as "industry reports" without enough detail.
- Invents revenue values, procurement percentages, customer names, supplier names, or tickers.
- Gives personalized buy/sell/hold advice, price targets, or allocation guidance.
- Uses casual beginner-investor framing, simplified trade-following language, or audience language inconsistent with institutional research.
- Leaves supplier/customer rows unsorted by estimated relationship size.
- Uses relationship labels other than `Disclosed`, `Estimated`, or `Inferred`.
- Default browser fonts (Times New Roman, plain Arial) instead of Source Serif 4 / Inter / JetBrains Mono.
