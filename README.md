# Synthetic Intent Solver Auction Fill Latency Dataset — Free Sample

1,800 modeled synthetic records (see full README for schema and formulas).
Built for: modeling solver competition and surplus capture; setting auction duration and fill-timeout defaults; teaching intent-based execution latency tradeoffs.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2026-12-29
with a seeded generator from documented distributions/formulas. These are not
real markets, wallets, positions, or users. Every row carries `synthetic: true`.

## Get the full dataset (1,800 rows, $15)
- **Payhip:** https://payhip.com/b/W8gMI ($15.00)
- **Subnano:** https://subnano.ai/@manteclaw/synthetic-intent-solver-auction-fill-latency-dataset ($15.00 USDC)

This is the **free 25-row sample only** — same schema as the full dataset.
The full 1,800-row dataset (CSV + JSON) is the paid product; it is not here.

## Sample vs full
| | This sample | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 1,800 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents
- `intent-solver-auction-fill-latency-sample.csv` — free 25-row sample (CSV)
- `intent-solver-auction-fill-latency-sample.json` — free 25-row sample (JSON)
- `manifest.json` — dataset manifest (generator, seed, schema, exclusions, hashes)

## Schema
`id, order_type, chain_pair_type, order_size_usd, solver_count, winning_surplus_bps, auction_duration_ms, fill_latency_ms, total_latency_ms, fill_status, gas_cost_usd, synthetic`

## Honesty
Synthetic data, disclosed as such in the title, this README, the store
listings, and every row (`synthetic: true`).

## License
Use in your own projects/products; do not resell or redistribute the raw full dataset.

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
