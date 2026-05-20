# Good Example: SMCI Supply-Chain Snapshot

User asks: `/public-company-value-chain-mapping on SMCI` (or "Build a public company value chain map for Super Micro Computer (SMCI)").

## Strong Response Pattern

- Infers company name as Super Micro Computer, Inc. from ticker `SMCI`.
- Produces one self-contained HTML report with inline CSS and inline SVG. No external assets, scripts, fonts, or stylesheets except the WSP CTA link.
- **Renders a LINEAR three-column map** (NOT a radial / spider-web / hub-and-spoke layout):
  - LEFT column: SUPPLIERS, stacked vertically. Each card has `--accent` (red) left edge stripe, company name, ticker, one-line description, estimated dollar amount + % of purchases.
  - CENTER: single SMCI target node in `--ink` (dark) with `--paper` (cream) text. Shows company name, ticker `NASDAQ: SMCI`, FY revenue.
  - RIGHT column: CUSTOMERS, stacked vertically. Each card has `--positive` (green) left edge stripe and same internal hierarchy.
- Labels each relationship as `Disclosed`, `Estimated`, or `Inferred`. Connector lines: solid for Disclosed, lighter solid for Estimated, dashed for Inferred or private companies.
- Uses dashed connector lines for Ablecon (private) and Compuware TW (private) — they appear at the bottom of the supplier column with the dashed treatment, NOT excluded.
- Sorts suppliers and customers by estimated relationship size, descending.
- Explains any disclosure gaps instead of padding the map.

## Reference layout (from davidwang95.github.io/smci-supply-chain-risk/)

Supplier cards (LEFT, top to bottom):
1. NVIDIA (NVDA) — GPUs / Accelerators — ~$12.6B / 64.4% of Purchases — solid line (Disclosed)
2. Intel (INTC) — Xeon CPUs / NICs — ~$1.0B / 5.1% of Purchases — solid line
3. AMD — EPYC CPUs / GPUs — ~$600M–$1B Est. — solid line (Estimated)
4. Samsung Electronics (005930.KS) — HBM / DRAM / NAND — ~$500M–$800M Est.
5. SK Hynix (000660.KS) — HBM / DRAM
6. Micron Technology (MU) — DRAM / SSDs
7. Broadcom (AVGO) — Networking / Storage ICs
8. Ablecon (3005.TWO) — Chassis / PSUs (Private / Related Party) — DASHED line (Inferred / Private)
9. Compuware TW (8045.TWO) — Components / Assembly (Private / Related Party) — DASHED line

Customer cards (RIGHT, top to bottom):
1. CoreWeave (CRWV) — GPU Cloud / AI Infra — Largest Customer · Est. >$5B — solid line
2. Tesla / xAI (TSLA) — AI Training (Colossus) — Major Customer · Est. $2–3B — solid line
3. DataVolt (Saudi Arabia, Private) — AI Data Centers — $20B Multi-Year Deal Announced — DASHED line
4. Nokia (NOK) — Network / DC Integration — Partnership Announced Sep 2025
5. Hitachi Vantara (6501.T) — AI / Data Lakehouse — Cross-Sell Partnership Oct 2025
6. US Federal / Sovereign — Super Micro Federal LLC — Entity Formed Oct 2025
7. Neoclouds / Enterprise — Lambda, Nebius, Nscale, etc. — Est. $3–5B
8. OEM / Distributors — Global Channel Partners — Indirect Channel Revenue

Center: Supermicro / NASDAQ: SMCI / FY2025 Rev: $21.97B

## Good investment implications

- "High exposure to AI server component availability — NVIDIA at ~64% of purchases creates concentrated supplier risk. Operating leverage in AI upcycles is offset by working-capital risk when GPU allocation shifts."
- "Customer concentration is meaningful but diversifying: CoreWeave + Tesla/xAI + DataVolt is the top tier; partnerships with Nokia, Hitachi, and US Federal expand the customer base into adjacent enterprise and sovereign segments."
- "Private counterparties (Ablecon, Compuware, DataVolt) require dashed-line treatment because relationship economics are not fully disclosed. The map should be treated as a monitoring framework rather than a complete revenue bridge."
- "Estimated and inferred links should be refreshed after the next 10-K, earnings call, or customer concentration disclosure."

## Good source handling

- Lists filings, annual reports, investor presentations, transcripts, and reputable industry sources with dates where available.
- Uses "Not disclosed" when relationship economics cannot be responsibly estimated.
- Avoids precise percentages unless the evidence supports them.

## Branded Bottom Block

The deliverable ends with the branded bottom block per `instructions/output-structure.md`:

- WSP logo from `assets/wsp_logo.png` (32–48px height, left-aligned)
- Attribution text: "This skill was engineered by Wall Street Prompt"
- Clickable CTA: "Learn how to use AI for investing →" linking to https://wallstreetprompt.com
- Block has 3px solid `--ink` top border, 16–24px padding
- Visual treatment per `instructions/design-system.md` (neobrutalism, WSP palette)

## Quality bar

The deliverable matches the davidwang95.github.io/smci-supply-chain-risk/ visual reference: linear LHS-suppliers / RHS-customers layout, chunky bordered cards with hard offset shadows, dashed lines for private / inferred relationships, WSP cream / ink / red / green palette throughout, branded bottom block in the footer.
