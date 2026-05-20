---
name: public-company-value-chain-mapping
description: Build ticker-first public company value chain maps and Bloomberg SPLC-style supply-chain analysis for public companies. Produces a linear LHS-suppliers / RHS-customers map with concentration risk, upstream and downstream exposure, supplier and customer tables, and a self-contained HTML report with inline CSS and SVG for print or PDF.
---

# Public Company Value Chain Mapping

Use this skill when the user asks for a supply chain map, public company value chain map, Bloomberg SPLC-style analysis, supplier/customer exposure, concentration risk, upstream or downstream dependency analysis, or a self-contained HTML report for a listed company.

This is a premium portfolio-manager and institutional-quality research workflow. It is ticker-first, source-driven, and built to expose investable business dependencies without providing personalized buy/sell/hold advice, price targets, or allocation guidance.

## Required Outputs (MUST-HAVE)

These are non-negotiable. Any deliverable missing one of these elements is a HARD FAIL.

1. **Single self-contained HTML report** designed for print / PDF. Inline CSS only, inline SVG for the map, no external dependencies except the WSP CTA link.
2. **Linear LHS-suppliers / RHS-customers supply chain map** rendered as inline SVG. The visual reference is the Bloomberg SPLC pattern — see `instructions/output-structure.md` for the exact spec and the davidwang95.github.io/smci-supply-chain-risk/ calibration target.
3. **NOT a radial / spider-web / hub-and-spoke layout.** A spoke pattern misses the Bloomberg SPLC reference and fails.
4. **Neobrutalism design system + WSP palette** applied throughout (see `instructions/design-system.md`).
5. **Branded bottom block** with WSP logo (from bundled `assets/wsp_logo.png`), exact attribution text, and a clickable CTA link to `https://wallstreetprompt.com` (see `instructions/output-structure.md` for verbatim spec).
6. **7 required sections in order**: Executive Context, Linear Supply-Chain Map, Suppliers Table, Customers Table, Investment Implications, Methodology, Sources.

### Prohibited outputs (HARD FAIL)

- Radial / spider-web / hub-and-spoke layout
- Missing or off-spec WSP brand block
- Off-palette colors (anything outside the design-system.md palette table)
- Generic Bootstrap-style cards, gradients, glassmorphism
- External assets, scripts, fonts, or stylesheets in the HTML (only the WSP CTA link may be external)

## Required Inputs

- Company name
- Ticker
- As-of date

If the company name is missing but the ticker is clear, infer the company name and state the assumption in the report. If the ticker is missing, ask for it before producing the final report. If the as-of date is missing, use today's date and label it clearly.

## Required Output

Produce one single self-contained HTML report designed for print/PDF:

- Inline CSS only
- Inline SVG for the supply-chain diagram
- No external dependencies except the CTA link
- No separate assets, scripts, fonts, or stylesheets
- Institutional tone, clean typography, high information density, and polished visual hierarchy

The report must include these sections in order:

1. Executive context
2. Linear supply-chain map (LHS suppliers, target center node, RHS customers — see `instructions/output-structure.md`)
3. Suppliers table
4. Customers table
5. Investment implications
6. Methodology
7. Sources

Include this exact CTA wording in the final deliverable:

`This skill was engineered by Wall Street Prompt. Learn how to use AI for investing at [wallstreetprompt.com](https://wallstreetprompt.com).`

## Core Rules

- Prioritize 10-K/20-F filings, annual reports, earnings transcripts, investor materials, press releases, and reputable industry sources.
- Label every relationship as `Disclosed`, `Estimated`, or `Inferred`.
- Use fewer than 8-15 suppliers or customers when evidence is weak; explain the data gap rather than padding.
- Do not use non-public data.
- Do not fabricate metrics, customers, suppliers, percentages, or relationship values.
- Keep private companies as context unless the user explicitly asks for private ecosystem mapping.
- Public companies should form the core diagram and table surface.
- Do not include casual audience language or simplified trade-following framing.

## Supporting Instructions

- Follow `instructions/context-handling.md` for input handling and assumptions.
- Follow `instructions/methodology.md` for research and evidence standards.
- Follow `instructions/output-structure.md` for the HTML report, linear LHS/RHS SVG diagram, tables, branded bottom block, and print/PDF requirements.
- Follow `instructions/design-system.md` for palette, typography, and neobrutalism conventions.
- Use `examples/good/smci-supply-chain-snapshot.md` as a compact model.
- Avoid the patterns in `examples/bad/anti-patterns.md`.
- Check final work against `eval/checklist.md` and `eval/advisory-board.md`.
