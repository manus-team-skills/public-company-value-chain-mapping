# Output Structure

## Deliverable Format

Return one self-contained HTML document. It must be ready for print/PDF and include:

- `<!doctype html>`
- Inline `<style>` block
- Inline SVG spider-web diagram
- No external CSS, JavaScript, images, fonts, or libraries
- No dependencies except the CTA link to `https://wallstreetprompt.com`

Use compact, institutional report design: strong title block, clear as-of date, source quality legend, dense tables, and print-safe colors.

## Required Sections

1. `Executive Context`: target company, ticker, as-of date, assumptions, and concise exposure takeaways.
2. `Spider-Web Supply-Chain Diagram`: visual map of suppliers, target, and customers.
3. `Suppliers`: table sorted descending by estimated relationship size.
4. `Customers`: table sorted descending by estimated relationship size.
5. `Investment Implications`: research-only implications for revenue quality, margin risk, cyclicality, procurement, inventory, or operating leverage.
6. `Methodology`: data rules, confidence labels, and estimation approach.
7. `Sources`: numbered source list with filing/report/transcript/publication names and dates where available.

## Linear Supply-Chain Map (REQUIRED visual)

The map must be a LINEAR three-column layout, rendered as inline SVG. NOT a radial / spider-web / hub-and-spoke layout. A spoke layout misses Manus's expected pattern and fails.

### Reference

The calibration target is the Bloomberg SPLC pattern as implemented at https://davidwang95.github.io/smci-supply-chain-risk/. Match that layout for the SMCI map and apply the same pattern to any ticker.

### Layout

Three columns:
- **LEFT column — SUPPLIERS**. Header "SUPPLIERS" rendered in `--accent` uppercase, letter-spacing 0.08em, Inter 11pt bold. Supplier cards stacked vertically below.
- **CENTER — single target company node**. Dark `--ink` background, `--paper` (cream) text. Card shows company name (bold Inter 14pt), ticker (JetBrains Mono 10pt), FY revenue (Inter 10pt `--paper` 70% opacity), and an optional one-line positioning note.
- **RIGHT column — CUSTOMERS**. Header "CUSTOMERS" rendered in `--positive` uppercase, letter-spacing 0.08em, Inter 11pt bold. Customer cards stacked vertically below.

### Supplier card (LEFT)

- Card body: `--paper` background, 2px solid `--rule` border (top, right, bottom), 4–6px solid `--accent` (red) left edge stripe acting as the supplier color identifier.
- Box-shadow: `4px 4px 0 0 var(--ink)` (hard offset shadow, neobrutalism rule).
- Internal content (top to bottom):
  - Company name (Inter 11pt bold `--ink`)
  - Ticker on second line (JetBrains Mono 9pt `--ink-soft`)
  - One-line description of what they supply (Inter 9pt `--ink-soft`)
  - Estimated dollar amount and % of purchases (Inter 9pt `--ink`)

### Customer card (RIGHT)

Same shape and internal hierarchy as the supplier card, but the left edge stripe is `--positive` (green) instead of `--accent` (red).

### Target center node

- `--ink` background, `--paper` text.
- 3px solid `--ink` border.
- Box-shadow: `6px 6px 0 0 var(--accent)` (red offset for emphasis).
- Includes: company name, ticker (mono), FY revenue, optional positioning line.

### Connector lines

Each supplier card connects to the center node, and each customer card connects to the center node. Lines render as SVG paths between card edges and the center node edge.

- **Disclosed relationships**: SOLID line, 1.5px stroke, color `--ink`.
- **Estimated relationships**: SOLID line, 1px stroke, color `--ink-soft`.
- **Inferred relationships and private companies**: DASHED line (`stroke-dasharray="4 4"`), 1.5px stroke, color `--ink-soft`.
- Line thickness MAY vary by relationship magnitude as a secondary cue (1px to 3px range).
- Optional small confidence chip at the midpoint of each line: a 14px square `--paper` chip with 1px `--ink` border, containing `D` (Disclosed), `E` (Estimated), or `I` (Inferred) in JetBrains Mono 8pt.

### Legend (below the map, before the tables)

Three lines showing:
- Solid 1.5px line + `Disclosed`
- Solid 1px lighter line + `Estimated`
- Dashed line + `Inferred / Private`

Plus a color key:
- `--accent` swatch + `Supplier`
- `--positive` swatch + `Customer`
- `--ink` swatch + `Target company`

### Reference example (SMCI from the davidwang95.github.io site)

Supplier cards (LEFT, top to bottom): NVIDIA (NVDA), Intel (INTC), AMD, Samsung Electronics, SK Hynix, Micron Technology (MU), Broadcom (AVGO), Ablecon (private — dashed line), Compuware TW (private — dashed line).

Customer cards (RIGHT, top to bottom): CoreWeave (CRWV), Tesla / xAI, DataVolt (private — dashed line), Nokia (NOK), Hitachi Vantara, US Federal / Sovereign, Neoclouds / Enterprise, OEM / Distributors.

Center: Supermicro / NASDAQ: SMCI / FY revenue.

The agent's output for any ticker should follow this exact pattern, substituting the appropriate suppliers and customers.

## Supplier Table Fields

Sort descending by estimated relationship size.

| Supplier | Ticker | What They Supply | Est. Revenue from target | % of Supplier Revenue | % of target COGS/purchases | Source/Confidence |
|---|---|---|---|---|---|---|

## Customer Table Fields

Sort descending by estimated relationship size.

| Customer | Ticker | What They Buy | Est. Revenue to target | % of Customer COGS/procurement | % of target Revenue | Source/Confidence |
|---|---|---|---|---|---|---|

## Legal Disclaimer Block (REQUIRED — fails QA if missing)

Every deliverable must include the following disclaimer, visibly rendered, immediately above the Branded Bottom Block. Use this exact wording — do NOT add the words "Wall Street Prompt" or any reference to the operator.

> **Disclaimer.** This report is produced for informational and research purposes only. All supplier and customer relationship data is sourced from public filings (10-K/20-F, annual reports, earnings transcripts, investor materials, industry sources) and is labeled Disclosed, Estimated, or Inferred to indicate confidence level. This does not constitute investment advice. Past supplier or customer relationships are not indicative of future financial results. All trademarks are the property of their respective owners.

### Visual treatment

- Sits inside a 2px solid `--rule` bordered card on `--paper`
- Padding 12–16px
- Header "Disclaimer" in Inter 10pt bold `--ink`
- Body text in Inter 9pt `--ink-soft`
- No icons, no exclamation marks, no warning emoji — neutral institutional tone

## Branded Bottom Block (REQUIRED — fails QA if missing)

The final deliverable must end with a visible, branded bottom block. All three elements below are REQUIRED; if any is missing, the output fails the eval checklist and the agent must revise before delivering.

### Placement (REQUIRED)

The Branded Bottom Block lives at the very bottom of the HTML report:
- **At the end of the document scroll, after the Sources section and the Legal Disclaimer Block.** NOT in the page header. NOT in a top-left corner. NOT next to the title.
- If the WSP logo also appears elsewhere in the deliverable (e.g., a small header chip), the Branded Bottom Block at the bottom is STILL required. A header chip does NOT replace the bottom block.

### Required elements

1. **WSP logo image.** Load from the bundled `assets/wsp_logo.png` (relative to SKILL.md). Reference inline as `<img src="assets/wsp_logo.png" alt="Wall Street Prompt" style="height:48px; width:auto;">` or base64-encode the PNG into the HTML. NEVER reference an external URL like `wallstreetprompt.com/logo.svg` — that URL does not exist. Preserve the logo's original aspect ratio (set only height OR only width, never both — see `design-system.md` Image Aspect Ratios).
2. **Attribution text.** The exact wording: `This skill was engineered by Wall Street Prompt`
3. **Clickable CTA link.** `Learn how to use AI for investing →` linking to `https://wallstreetprompt.com`. The arrow glyph (→) is required.

### Visual treatment

The block sits at the bottom of the deliverable as a chunky card with:
- 3px solid `--ink` top border
- 16–24px padding
- Left-aligned logo at 32–48px height (width auto, aspect ratio preserved)
- Attribution text in Inter 11pt `--ink-soft`
- CTA link in Inter 12pt `--accent`, underlined or bold, with the right-arrow glyph

### Pre-delivery verification

Before declaring the run complete, confirm:
- [ ] Legal Disclaimer Block is visibly rendered above the Branded Bottom Block, with the exact canonical wording
- [ ] Branded Bottom Block is at the end of the document (after Sources + Disclaimer), NOT the header
- [ ] WSP logo image is visible and not stretched (aspect ratio preserved)
- [ ] Attribution text matches the exact wording above
- [ ] CTA link is clickable and points to https://wallstreetprompt.com
- [ ] Both blocks use the design-system.md palette and neobrutalism rules

## CTA (legacy text form, included inside the bottom block)

Inside the branded bottom block, include this exact wording:

`This skill was engineered by Wall Street Prompt. Learn how to use AI for investing at [wallstreetprompt.com](https://wallstreetprompt.com).`

In HTML, preserve the text exactly while making `wallstreetprompt.com` a link to `https://wallstreetprompt.com`.

## Final Checks

Before delivering, verify:

- The report names the company, ticker, and as-of date.
- The linear LHS-suppliers / RHS-customers SVG map is present, NOT a radial / spider-web layout.
- Supplier cards use `--accent` left edge stripe; customer cards use `--positive`; target center is `--ink` with white text.
- Dashed connector lines used for Inferred / private-company relationships.
- Supplier and customer tables use the required columns.
- Every relationship has `Disclosed`, `Estimated`, or `Inferred`.
- Sources are listed.
- The branded bottom block renders correctly with logo, attribution, and clickable CTA.
- Neobrutalism + WSP palette applied throughout (3px ink borders, hard offset shadows, no gradients, no glassmorphism).
- No personalized advice, price target, allocation guidance, or fabricated data appears.
