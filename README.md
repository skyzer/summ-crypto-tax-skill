# Summ Crypto Tax Skill for Claude Code

A skill file that teaches [Claude Code](https://docs.anthropic.com/en/docs/claude-code) how to work with [Summ.com](https://summ.com) (formerly Crypto Tax Calculator) through its API. Automates the painful parts of crypto tax preparation: bulk recategorization, transaction analysis, report generation.

Built for crypto holders doing their own taxes and accountants working with DeFi-active clients.

Read my [blog post](https://x.com/skyzer4ever/status/2040935497883595241) on how to use it in your workflow.

<img width="1024" height="412" alt="image" src="https://github.com/user-attachments/assets/a452249f-5ef5-44c3-bd2d-33c2b79fc2c2" />

## What this does

Instead of clicking through thousands of transactions in the Summ UI one by one, Claude Code uses the API to:

- **Query and filter** transactions by date, category, currency, account, warnings
- **Bulk recategorize** hundreds of transactions in a single API call
- **Insert missing transactions** (borrows, trades, deposits) via manual entry or CSV import
- **Analyze reports** using the capital gains report API to detect issues
- **Fix common problems** like split accounts, timezone mismatches, ungrouped trades
- **Handle DeFi edge cases** like perpetual futures, staking, loan repayments, receipt tokens

## Quick start

1. Clone this repo
2. Open Claude Code in the repo directory
3. Log into [app.summ.com](https://app.summ.com) in your browser
4. Ask Claude Code to start reviewing your transactions

Claude Code reads the skill file automatically and knows how to authenticate, query, and modify your Summ data.

## What's in the skill file

The skill file (`summ-crypto-tax-SKILL.md`) covers 17 sections:

| Section | What it covers |
|---|---|
| 1 | Authentication (browser cookies + CSRF tokens) |
| 2 | Transaction queries and filters |
| 3 | Bulk edit and recategorization |
| 4 | Audit trail comments |
| 5 | Settings, accounts, and tags endpoints |
| 6 | Filter options and entity discovery |
| 7 | Full workflow example (Python) |
| 8 | Known limitations and workarounds |
| 9 | Complete API endpoint reference |
| 10 | Manual transaction creation (trades, DeFi ops) |
| 11 | Month-by-month tax review workflow |
| 12 | Common currency identifiers |
| 13 | Blockchain identifiers |
| 14 | Perpetual futures and leveraged trading |
| 15 | Report page and capital gains detail APIs |
| 16 | Linking split accounts across blockchains |
| 17 | Timestamp patching for timezone fixes |

## API endpoints discovered

Several endpoints used by this skill aren't in Summ's public documentation. They were discovered by intercepting network requests from the Summ web app:

- `GET /report/table/capital-gains` - paginated capital gains with cost basis data
- `GET /report/count/capital-gains` - row counts by category
- `POST /v2/actions/bulk/ungroup` - split grouped trades into individual legs
- `POST /v2/actions/bulk` with `changeSourceAccount` / `changeDestinationAccount` - link split accounts
- `POST /v2/actions/bulk` with `patch` - modify timestamps
- `GET /reconciliation-issues/*` - negative balances, missing prices, unmatched transfers

## Common use cases

### Uncategorized transaction cleanup

```
"Scan January 2025 for uncategorized transactions.
Mark zero-value tokens as spam. Show me the rest."
```

### Perpetual futures

Perp trades from Lighter.xyz, Hyperliquid, or similar platforms often import as spot buys/sells. The skill covers how to ungroup them, recategorize as staking deposits/withdrawals (non-taxable), and insert manual realized loss/profit entries.

### Debit card expenses

Card platforms (EtherFi, Bybit, Kem) can create split accounts in Summ where deposits and spending are on different internal wallets. The skill covers detecting and fixing this with the `changeSourceAccount` API.

### Missing DeFi transactions

Some on-chain interactions (especially Fluid borrows) aren't detected by Summ's blockchain scanner. The skill covers creating CSV imports in Summ's custom format with the correct columns.

### Capital gains analysis

Download the capital gains report via API, flag entries with zero cost basis or missing purchase history, and produce clean CSVs separated by IRS form.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI or VS Code)
- A [Summ.com](https://summ.com) account with transactions imported
- Browser access to app.summ.com (for cookie-based authentication)

## Disclaimer

This is a workflow tool, not tax advice. The skill helps automate mechanical tasks in Summ.com. All tax decisions (categorization, cost basis method, what to include or exclude) should be reviewed by a qualified tax professional.

Always verify the output. AI can process thousands of transactions quickly, but you need to understand what it's doing and confirm the results make sense for your situation.

## Contributing

If you discover new API endpoints, find better categorization patterns, or add support for other DeFi protocols, PRs are welcome. The skill file is plain markdown, so it's easy to read and edit.

## License

MIT
