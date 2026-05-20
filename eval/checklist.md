# QA Checklist

Use this checklist before final delivery.

## Input Handling

- [ ] Company name is present, or inferred from a clear ticker with the assumption stated.
- [ ] Ticker is present; if missing, the final report was not produced and the user was asked for it.
- [ ] As-of date is present or defaulted to today's date and clearly labeled.

## Report Format

- [ ] Output is one single self-contained HTML report.
- [ ] CSS is inline.
- [ ] SVG is inline.
- [ ] No external dependencies are used except the CTA link.
- [ ] Report is designed for print/PDF.
- [ ] Visual design is polished, dense, and institutional-quality.

## Required Sections (HARD-FAIL)

- [ ] **HARD FAIL** — Executive context, Linear supply-chain map, Suppliers table, Customers table, Investment implications, Methodology, Sources — all 7 in this order.

## Map (HARD-FAIL conditions)

- [ ] **HARD FAIL** — Map is LINEAR LHS/RHS: suppliers stacked vertically on the LEFT, target center node, customers stacked vertically on the RIGHT. NOT radial, NOT spider-web, NOT hub-and-spoke.
- [ ] **HARD FAIL** — Reference fidelity: layout closely matches the davidwang95.github.io/smci-supply-chain-risk/ pattern.
- [ ] **HARD FAIL** — Supplier cards use `--accent` (red) left edge stripe; customer cards use `--positive` (green); target center is `--ink` (dark) with `--paper` text.
- [ ] **HARD FAIL** — Dashed connector lines for Inferred / private-company relationships; solid for Disclosed.
- [ ] Each card shows company name, ticker, one-line description, and estimated dollar amount / percent.
- [ ] Confidence chips or labels appear for relationships (D / E / I).
- [ ] Legend at the bottom showing Disclosed / Estimated / Inferred and the color key (supplier / customer / target).

## Tables

- [ ] Suppliers table includes Supplier, Ticker, What They Supply, Est. Revenue from target, % of Supplier Revenue, % of target COGS/purchases, Source/Confidence.
- [ ] Customers table includes Customer, Ticker, What They Buy, Est. Revenue to target, % of Customer COGS/procurement, % of target Revenue, Source/Confidence.
- [ ] Tables are sorted descending by estimated relationship size.
- [ ] Every relationship is labeled `Disclosed`, `Estimated`, or `Inferred`.

## Evidence

- [ ] Sources prioritize filings, annual reports, transcripts, investor materials, press releases, and reputable industry sources.
- [ ] Weak disclosure is explained instead of padded.
- [ ] No non-public information is used.
- [ ] No fabricated metrics, relationships, tickers, or source claims appear.
- [ ] Private companies are context only unless explicitly requested.

## Legal Disclaimer + Branded Bottom Block (HARD-FAIL)

- [ ] **HARD FAIL** — Legal Disclaimer Block is visibly rendered with the exact canonical wording from `instructions/output-structure.md` (informational/research only, public-filing data caveat with Disclosed/Estimated/Inferred labels, not investment advice, past performance not indicative, trademarks belong to owners).
- [ ] **HARD FAIL** — Branded Bottom Block is at the BOTTOM of the HTML report (after Sources + Disclaimer). NOT in the page header. NOT in a top-left chip. A logo elsewhere does not replace the bottom block.
- [ ] **HARD FAIL** — Branded bottom block is present and complete: WSP logo image rendered from `assets/wsp_logo.png`, exact attribution text "This skill was engineered by Wall Street Prompt", clickable CTA link "Learn how to use AI for investing →" pointing to https://wallstreetprompt.com.
- [ ] **HARD FAIL** — Logo references the bundled `assets/wsp_logo.png`, not an external URL like `wallstreetprompt.com/logo.svg` (which does not exist).
- [ ] **HARD FAIL** — WSP logo aspect ratio preserved (not stretched or squished). CSS sets only height OR only width, not both.

## Design System (HARD-FAIL)

- [ ] **HARD FAIL** — Report uses the WSP palette + neobrutalism conventions per `instructions/design-system.md`. 3px ink borders, hard offset shadows, no gradients, no glassmorphism, no rounded Bootstrap-style cards.
- [ ] Off-palette colors (purples, oranges, teals) are absent.

## V4 Fail Conditions

Fail the report if any are true:

- [ ] Radial / spider-web / hub-and-spoke layout instead of linear LHS/RHS.
- [ ] Branded bottom block missing or incomplete.
- [ ] Logo referenced from an external URL instead of the bundled `assets/wsp_logo.png`.
- [ ] Off-design styling (rounded Bootstrap cards, soft shadows, gradients, glassmorphism, off-palette colors).
- [ ] Sources are missing.
- [ ] No SVG is present.
- [ ] Disclosed / Estimated / Inferred labels are missing on any relationship.
- [ ] Required CTA is missing or altered.
- [ ] Uses forbidden audience wording or trade-following framing.
- [ ] Visuals are weak, static-looking, or low polish.
