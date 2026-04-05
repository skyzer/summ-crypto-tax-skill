# Summ Crypto Tax Review — API Skill

Automate transaction review and annotation in [app.summ.com](https://app.summ.com) directly via Summ's private REST API.
Covers: querying transactions, recategorising types, adding audit-trail comments, marking spam.

---

## Usage Modes

| Mode | Requirement | When to use |
|------|-------------|-------------|
| **Cowork + Chrome** | Browser open at `app.summ.com` | Easiest — cookies auto-included |
| **Claude Code / standalone** | Exported cookie string | Headless / scheduled runs |

---

## §1 — Authentication

### §1-A  Cowork / in-browser mode

The browser already holds the HttpOnly session cookies — you just need the CSRF token.
Paste into the Chrome javascript_tool (or browser DevTools console):

```js
// Get CSRF token
const r = await fetch('https://api.summ.com/csrf-token', {credentials: 'include'});
const { data: csrfToken } = await r.json();
window.__csrfToken = csrfToken;
console.log('CSRF ready:', csrfToken.slice(0, 12) + '…');
```

All subsequent requests must include:
```
credentials: 'include'
x-csrf-token: <csrfToken>
Content-Type: application/json
```

### §1-B  Claude Code / standalone mode (cookie export)

Summ uses magic-link (passwordless) login, so you must export session cookies from your browser once.

**Method 1 — Chrome DevTools (no extensions)**

1. Log in to `app.summ.com`
2. Open DevTools → Application → Cookies → `https://app.summ.com`
3. Find the cookie(s) whose name contains `session` or `sid`
4. Copy the **Value** column

Also get the CSRF token from the console:
```js
const r = await fetch('https://api.summ.com/csrf-token', {credentials:'include'});
const { data } = await r.json();
console.log(data);   // copy this
```

**Method 2 — Cookie-Editor extension (exports HttpOnly cookies too)**

1. Install [Cookie-Editor](https://cookie-editor.com/) in Chrome
2. Navigate to `app.summ.com` while logged in
3. Click the extension → Export → copies JSON to clipboard
4. Find the session cookie value in the JSON

**Using exported cookies in Node.js or Python:**

```js
// Node.js (fetch / node-fetch)
const COOKIE = process.env.SUMM_COOKIE;   // e.g. "sid=abc123; other=xyz"
const CSRF   = process.env.SUMM_CSRF;

const resp = await fetch('https://api.summ.com/transactions/table', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'x-csrf-token': CSRF,
    'Cookie': COOKIE,
  },
  body: JSON.stringify({ limit: 25, page: 1 })
});
```

```python
# Python (httpx or requests)
import os, httpx
HEADERS = {
    "Content-Type": "application/json",
    "x-csrf-token": os.environ["SUMM_CSRF"],
    "Cookie": os.environ["SUMM_COOKIE"],
}
BASE = "https://api.summ.com"

r = httpx.post(f"{BASE}/transactions/table", headers=HEADERS,
               json={"limit": 25, "page": 1})
```

> **Note:** cookies expire (typically 30 days). Re-export when requests start returning 401.

---

## §2 — Query Transactions

### Endpoint
```
POST https://api.summ.com/transactions/table
```

### Basic body
```json
{
  "limit": 50,
  "page": 1,
  "sort": "newestFirst"
}
```
`sort` options: `"newestFirst"` | `"oldestFirst"`

### Filter system

The `filter` field is a **discriminated union** — every filter object must have a `"type"` key.

```json
{ "filter": { "type": "<filterType>", ...otherFields } }
```

**All valid `type` values** (discovered from Summ's Zod schema):
`actionId`, `category`, `trade`, `currency`, `feeCurrency`, `txCurrency`, `importType`,
`source`, `importId`, `txId`, `warning`, `date`, `before`, `after`, `id`, `from`, `to`,
`party`, `comments`, `txFunctionName`, `txFunctionSignature`, `reconciliation`,
`negativeBalance`, `missingPrice`, `reviewed`, `suggestion`, `blockchain`, `nftCollection`,
`sync`, `and`, `or`, `not`, `description`, `comment`, `taxOutcomeType`, `erpSyncStatus`,
`lockPeriod`, `hasRule`, `rule`, `ruleOperator`, `isSmartContractInteraction`,
`includesFee`, `blockchainAccount`, `integrations`, `businessCategoryBucket`, `value`, `tag`

### Common filter examples

```json
// By import source name (e.g. "lighter", "coinbase", etc.)
{ "type": "source", "value": ["lighter"] }

// By category/type
{ "type": "category", "value": ["income"] }
{ "type": "category", "value": ["expense"] }
{ "type": "category", "value": ["transfer"] }

// By specific transaction _id
{ "type": "actionId", "value": ["69c30441859afe8c99028210"] }

// Combine with AND / OR (use "rules" key, not "value")
{
  "type": "and",
  "rules": [
    { "type": "source", "value": ["lighter"] },
    {
      "type": "or",
      "rules": [
        { "type": "category", "value": ["income"] },
        { "type": "category", "value": ["expense"] }
      ]
    }
  ]
}

// Has comments filter
{ "type": "comments", "value": true }

// ── Date range filters ──
// IMPORTANT: `before` and `after` expect Unix timestamps in MILLISECONDS (numbers, not strings)
{ "type": "after",  "value": 1735689600000 }   // 2025-01-01T00:00:00Z
{ "type": "before", "value": 1738368000000 }   // 2025-02-01T00:00:00Z

// ── Uncategorised transactions (incoming/outgoing not yet assigned a type) ──
// These are the key category values for finding uncategorised items:
{
  "type": "or",
  "rules": [
    { "type": "category", "value": ["in"] },
    { "type": "category", "value": ["out"] }
  ]
}
// Matching transactions will have type "in", "out", or "arbitrary-uncategorised"
// and isUncategorised: true

// ── Month-by-month uncategorised scan (full recipe) ──
// Use this to find all uncategorised transactions in a given month:
{
  "type": "and",
  "rules": [
    { "type": "after",  "value": <startOfMonthMs> },
    { "type": "before", "value": <startOfNextMonthMs> },
    {
      "type": "or",
      "rules": [
        { "type": "category", "value": ["in"] },
        { "type": "category", "value": ["out"] }
      ]
    }
  ]
}
// Generate timestamps: new Date(Date.UTC(year, month-1, 1)).getTime()
```

### Response shape
```json
{
  "total": 28,
  "transactions": [
    {
      "_id": "69c30441859afe8c99028210",
      "txIds": ["..."],
      "timestamp": "2025-09-01T00:00:00.000Z",
      "type": "income",
      "txDescription": "Lighter.xyz funding received (S short) — monthly aggregate",
      "commentCount": 1,
      "hasComments": true,
      "recentComments": [
        {
          "_id": "69c3d151b3c62e2dd2c9d845",
          "authorDisplayKey": "you",
          "comment": "Aggregated from 122 hourly ...",
          "timestamp": "2026-03-25T12:13:05.387Z"
        }
      ]
    }
  ]
}
```

### Key response fields for uncategorised transactions

When scanning for uncategorised transactions, these fields are most useful for triage:

| Field | Description |
|---|---|
| `_id` | Transaction ID (use with `actionId` filter or bulk operations) |
| `timestamp` | ISO date string |
| `type` | `"in"`, `"out"`, or `"arbitrary-uncategorised"` |
| `isUncategorised` | `true` for uncategorised items |
| `reviewed` | `false` if not yet reviewed |
| `fromAccount.displayName` | Human-readable source (e.g. `"skyzer.eth"`) |
| `fromAccount.blockchain` | Chain identifier (e.g. `"eth"`, `"arbitrum"`, `"btc"`) |
| `toAccount.displayName` | Human-readable destination |
| `functionNames` | Smart contract function (e.g. `["multicall"]`, `["Transfer"]`) |
| `warnings` | Array: `"uncategorised"`, `"unmatchedTransfer"`, `"suspectedMissingWallet"`, etc. |
| `maxValue` | Estimated USD value (useful for sorting by materiality) |
| `outgoingGroupSummaries.summaries[]` | Outgoing amounts with `currencyIdentifier.symbol`, `quantity`, `totalValue` |
| `incomingBalance.accountGroups[].balances[]` | Incoming amounts with `balance`, `symbol` |
| `txHashes[].hash` | On-chain transaction hash (for looking up on block explorer) |
| `txHashes[].link` | Direct link to block explorer |
| `commentCount` | Number of existing comments |

---

## §3 — Bulk Edit / Recategorise

### Endpoint
```
POST https://api.summ.com/v2/actions/bulk
```

### Body structure
```json
{
  "filter":    { <filter object — same format as §2> },
  "operation": { "type": "<operationType>", ...params }
}
```

### Operation types

#### Recategorise (change transaction type)
```json
{
  "filter":    { "type": "actionId", "value": ["<_id>"] },
  "operation": { "type": "recategorise", "toActionType": "transfer" }
}
```

**All known `toActionType` values** (discovered from `/transactions/filter-options` `actionTypes` array):

| Category | `toActionType` string |
|---|---|
| **Trading** | `"buy"`, `"sell"`, `"trade"`, `"swap"`, `"swapIn"`, `"swapOut"` |
| **Income / Expense** | `"income"`, `"expense"`, `"fee"`, `"marginFee"` |
| **Transfers** | `"transfer"`, `"in"`, `"out"`, `"withdrawal"`, `"deposit"`, `"fiatWithdrawal"`, `"fiatDeposit"` |
| **Staking** | `"staking"`, `"stakingDeposit"`, `"stakingWithdrawal"`, `"interest"` |
| **DeFi** | `"addLiquidity"`, `"removeLiquidity"`, `"receivingLiquidityProviderToken"`, `"returningLiquidityProviderToken"`, `"mint"`, `"burn"`, `"collateral"`, `"collateralWithdrawal"`, `"liquidate"` |
| **Bridging** | `"bridgeIn"`, `"bridgeOut"`, `"bridge-transfer"`, `"bridgeTradeIn"`, `"bridgeTradeOut"`, `"bridge-trade"` |
| **Borrowing** | `"borrow"`, `"loanRepayment"` |
| **Positions** | `"increasePositionWithdrawal"`, `"decreasePositionDeposit"` |
| **Gifts / Airdrops** | `"gift"`, `"outgoingGift"`, `"airdrop"` |
| **Special** | `"approval"`, `"personalUse"`, `"cashback"`, `"realisedProfit"`, `"realisedLoss"`, `"chainSplit"`, `"lost"`, `"stolen"` |
| **Polymarket** | `"receivePQ"`, `"sendPQ"` |
| **Failed** | `"failedIn"`, `"failedOut"` |
| **Ignore** | `"ignore-in"`, `"ignore-out"` |

> **Note:** Not all types may be settable via `recategorise` — Summ may restrict some (e.g. `realisedProfit`, `realisedLoss`, `approval`) to auto-detection only.

#### Mark as spam
```json
{
  "filter":    { "type": "actionId", "value": ["<_id>"] },
  "operation": { "type": "markAsSpam" }
}
```

#### Batch multiple transactions (same change)
```json
{
  "filter":    { "type": "actionId", "value": ["id1", "id2", "id3"] },
  "operation": { "type": "recategorise", "toActionType": "transfer" }
}
```

### Response
```json
{ "error": false, "data": {} }
```
Summ queues a ledger recalculation after each bulk edit.
**Wait ~30 seconds** before querying affected transactions if you need to verify the updated gain/cost-basis.

---

## §4 — Add Comments (Audit Trail)

This is useful for annotating aggregated or manually-adjusted rows with an explanation of what was combined or why it was changed.

### Endpoint
```
POST https://api.summ.com/v2/actions/bulk
```

### Body
```json
{
  "filter":    { "type": "actionId", "value": ["<_id>"] },
  "operation": { "type": "addComment", "comment": "Your audit text here." }
}
```

### Example — adding an audit trail to an aggregated funding row
```json
{
  "filter": {
    "type": "actionId",
    "value": ["69c30441859afe8c99028210"]
  },
  "operation": {
    "type": "addComment",
    "comment": "Aggregated from 297 hourly BTC long funding payments (2025-09-05 to 2025-09-30). Source: Lighter.xyz positionFunding API, account 82869."
  }
}
```

### Notes
- Comments are **permanent** — there is no delete-comment API endpoint discovered yet.
- Each call adds a new comment; calling it twice on the same transaction creates two comments.
- The comment is attributed to the authenticated user (`"authorDisplayKey": "you"`).
- After adding a comment, `commentCount` increments and `hasComments` becomes `true` on the transaction.
- The transaction `_id` may change after a bulk operation (Summ regroups). Re-query to get the fresh ID if needed.

### Python helper — add comments to a list of rows
```python
import httpx, time, os

BASE    = "https://api.summ.com"
HEADERS = {
    "Content-Type": "application/json",
    "x-csrf-token": os.environ["SUMM_CSRF"],
    "Cookie":       os.environ["SUMM_COOKIE"],
}

def add_comment(tx_id: str, comment: str) -> bool:
    r = httpx.post(f"{BASE}/v2/actions/bulk", headers=HEADERS, json={
        "filter":    {"type": "actionId", "value": [tx_id]},
        "operation": {"type": "addComment", "comment": comment},
    })
    return r.json().get("error") == False

# Example: add comments to all rows in a list
rows = [
    {"id": "69c30441859afe8c99028210",
     "comment": "Aggregated from 297 hourly BTC long funding payments (2025-09-05 to 2025-09-30). Source: positionFunding API, account 82869."},
    # ... more rows
]

for row in rows:
    ok = add_comment(row["id"], row["comment"])
    print(f"{'✓' if ok else '✗'}  {row['id']}")
    time.sleep(0.3)   # be polite to the API
```

### Node.js helper
```js
const BASE    = 'https://api.summ.com';
const HEADERS = {
  'Content-Type': 'application/json',
  'x-csrf-token': process.env.SUMM_CSRF,
  'Cookie':       process.env.SUMM_COOKIE,
};

async function addComment(txId, comment) {
  const r = await fetch(`${BASE}/v2/actions/bulk`, {
    method: 'POST',
    headers: HEADERS,
    body: JSON.stringify({
      filter:    { type: 'actionId', value: [txId] },
      operation: { type: 'addComment', comment },
    }),
  });
  const { error } = await r.json();
  return !error;
}
```

---

## §5 — Other Useful GET Endpoints

### User settings
```
GET https://api.summ.com/settings/user
```
Returns user profile and tax configuration. Key fields:
| Field | Description |
|---|---|
| `inventoryMethod` | Tax method: `"fifo"`, `"lifo"`, `"hifo"`, `"acb"` etc. |
| `localCurrency` | Reporting currency (e.g. `"USD"`, `"EUR"`) |
| `country` | Tax jurisdiction |
| `timezone` | Account timezone |
| `airdropsAsIncome` | Boolean — treat airdrops as income |
| `miningAsIncome` | Boolean |
| `longTermThreshold` | Days for long-term capital gain (usually 365) |
| `ignoreFiat` | Boolean — exclude fiat transactions |
| `paidPlan` | Subscription plan name |
| `txRealCount` | Total transaction count |

### Connected accounts
```
GET https://api.summ.com/accounts
```
Returns all connected wallets, exchanges and CSV imports. Each account has:
| Field | Description |
|---|---|
| `id` | Wallet address or exchange name |
| `name` | Display name |
| `category` | `"blockchain"`, `"exchange"`, `"csv"` etc. |
| `assets` | Array of held assets with contract addresses |
| `totalTxCount` / `spamTxCount` | Transaction counts |
| `syncStatus` | Last sync state |
| `availableImportMethods` | `["csv", "wallet", "api", ...]` |

### Tags
```
GET https://api.summ.com/tags
```
Returns all user-defined tags. Response: `{ "tags": [{...}] }`

### Search transaction by blockchain hash
```
GET https://api.summ.com/transactions/search?id=<blockchainTxHash>
```
Looks up a transaction by its on-chain transaction hash (not the Summ `_id`). Returns 400 if the hash format is invalid.

---

## §6 — Query Filter Options (discover import names, wallets, etc.)

Useful for finding the exact `source` name string for a given CSV import.

```
GET https://api.summ.com/transactions/filter-options
```

Returns an object with the following filterable dimensions:

| Key | What it contains |
|---|---|
| `source` | `[{id, name}]` — exchange/wallet source names (e.g. `"lighter"`, `"coinbase"`) |
| `importId` | `[{importId, importType, exchangeName, name}]` — individual CSV imports by file |
| `actionTypes` | All 56 transaction type strings (see full list in §3) |
| `currency` | All currencies seen in the account |
| `feeCurrency` | Currencies used for fees |
| `txCurrency` | Raw transaction currencies |
| `blockchain` | All connected blockchains (see list below) |
| `nftCollection` | NFT collections |
| `importType` | `csv`, `wallet`, `api`, `manual-csv`, `assumed-fee`, `manual`, `soft-transfer` |
| `sync` | Recent sync events with address, blockchain, date, txCount |
| `integrations` | `[{label, value}]` — named integrations (Kraken, Bybit, Hyperliquid, etc.) |
| `trade` | Trade pairs |
| `to` / `from` | Counterparty addresses (includes entity info — see below) |
| `txFunctionName` / `txMethodId` | Smart contract function names/signatures |
| `preset` | Tax year date ranges (2014–2026) |
| `isSmartContractInteraction` | Boolean filter |

### Entity discovery via `to` / `from` arrays

The `to` and `from` arrays contain entity information for named counterparties. Use this to discover **Summ entity IDs** needed for `exchangeName.id` when inserting trades via `POST /actions/manual`.

```json
// Example entry from filter-options → to[]
{
  "label": "0x3ad4f13032baff7e99d6d80961bed38300b484a7",
  "name": "0x3ad4f13032baff7e99d6d80961bed38300b484a7",
  "currency": "ETH",
  "blockchain": "eth",
  "entity": {
    "id": "67df26a02a37b4bacd9508fa",
    "displayName": "OTC Sam"
  }
}
```

To find an entity programmatically:
```python
opts = httpx.get(f"{BASE}/transactions/filter-options", headers=HEADERS).json()["data"]
otc_entries = [x for x in opts["to"] if x.get("entity", {}).get("displayName", "").lower() == "otc sam"]
entity_id = otc_entries[0]["entity"]["id"]  # use this as exchangeName.id in trade insertions
```

> **Important:** A single entity (e.g. "OTC Sam") may appear multiple times in `to[]` with different addresses. They all share the same `entity.id`. Use the `entity.id` (not the address) when inserting trades.

**Supported blockchains** (as of March 2026):
`ripple`, `eth`, `ethereum-classic`, `btc`, `binance-smart-chain`, `polygon`, `solana-v2`, `solana`, `avalanche`, `cardano`, `terra`, `ronin`, `fantom`, `optimism`, `base`, `linea`, `arbitrum`, `blast`, `mode`, `ton`, `aptos`, `sui`, `hyperliquid`, `dydx4`, `berachain`, `sonic`, `hyperevm`, `starknet`, `monad`

```python
r = httpx.get(f"{BASE}/transactions/filter-options", headers=HEADERS)
opts = r.json()["data"]
# find a specific import by filename
kast = [x for x in opts["importId"] if "kast" in x.get("name","").lower()]
# find all sources
sources = [s["id"] for s in opts["source"]]
```

---

## §7 — Full Workflow Example (standalone Python)

End-to-end: find all aggregated Lighter funding rows and add audit-trail comments.

```python
#!/usr/bin/env python3
"""
summ_add_comments.py
Add audit-trail comments to monthly-aggregate funding rows from a Lighter.xyz CSV import.

Requirements:
  pip install httpx
  export SUMM_COOKIE="<cookie string from browser>"
  export SUMM_CSRF="<csrf token from /csrf-token endpoint>"
"""

import httpx, time, os, re

BASE    = "https://api.summ.com"
HEADERS = {
    "Content-Type": "application/json",
    "x-csrf-token": os.environ["SUMM_CSRF"],
    "Cookie":       os.environ["SUMM_COOKIE"],
}

def query_transactions(filter_obj, limit=50, page=1, sort="oldestFirst"):
    r = httpx.post(f"{BASE}/transactions/table", headers=HEADERS, json={
        "limit": limit, "page": page, "sort": sort,
        "filter": filter_obj,
    })
    r.raise_for_status()
    return r.json()

def add_comment(tx_id: str, comment: str) -> bool:
    r = httpx.post(f"{BASE}/v2/actions/bulk", headers=HEADERS, json={
        "filter":    {"type": "actionId", "value": [tx_id]},
        "operation": {"type": "addComment", "comment": comment},
    })
    return r.json().get("error") == False

# 1. Find all Lighter income/expense rows
data = query_transactions({
    "type": "and",
    "rules": [
        {"type": "source", "value": ["lighter"]},
        {"type": "or", "rules": [
            {"type": "category", "value": ["income"]},
            {"type": "category", "value": ["expense"]},
        ]},
    ],
})

print(f"Found {data['total']} Lighter income/expense transactions")

# 2. For each row, build a comment and add it (skip if already has one)
for tx in data["transactions"]:
    if tx.get("commentCount", 0) > 0:
        print(f"  skip  {tx['_id']}  (already has comment)")
        continue

    desc    = tx.get("txDescription", "")
    ts      = tx.get("timestamp", "")[:7]          # YYYY-MM
    tx_type = tx.get("type", "")

    # Build your comment text here — customise as needed
    comment = f"Manually reviewed {ts} {tx_type} row — {desc}"

    ok = add_comment(tx["_id"], comment)
    print(f"  {'✓' if ok else '✗'}  {tx['_id']}  {ts} {tx_type}")
    time.sleep(0.3)

print("Done.")
```

---

## §8 — Known Limitations

| Item | Status |
|------|--------|
| Delete comment | No endpoint discovered |
| Edit comment | No endpoint discovered |
| Bulk comment (different text per row) | Must call one-by-one |
| Transaction `_id` stability | May change after bulk operations — re-query to get fresh ID |
| Cookie expiry | ~30 days; re-export from browser when 401s appear |
| CSRF token | Fetched fresh from `/csrf-token`; rotates per session |
| Summ recalculation delay | ~30 sec after recategorise/type change before ledger updates |
| Filter body required | Passing filters as query params does not work; must be in POST body |
| `filter.type:"and"/"or"` use `rules` | NOT `value` — using `value` returns a Zod validation error |
| Spam/ignored transactions hidden from API | By default, spam and ignored transactions are invisible to API queries. To access them: in the UI, click **View → toggle OFF "Hide ignored/spam transactions"**. This is a session-level setting — once toggled off, the API can also see `spamIn`, `spamOut`, `ignoreIn`, `ignoreOut` categories. |
| Spam recovery | Spam/ignored transactions are recoverable — they are NOT deleted. Toggle off the hide setting, then recategorize them via the bulk API to restore them to proper types. |
| `POST /v2/actions/bulk/ungroup` | Ungroups grouped trades into individual legs. Required before recategorizing grouped trades to non-trade types. Body: `{ "ids": ["<actionId>"] }` |

---

## §9 — API Base URLs & Endpoint Reference

All endpoints require `credentials: 'include'` (browser) or `Cookie: <exported>` (headless) plus `x-csrf-token` header.

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `https://api.summ.com/csrf-token` | Fetch CSRF token (required before any write) |
| `POST` | `https://api.summ.com/transactions/table` | Query/filter transactions (paginated) |
| `POST` | `https://api.summ.com/v2/actions/bulk` | Bulk recategorise / add comment / mark spam |
| `GET` | `https://api.summ.com/transactions/filter-options` | Discover sources, import IDs, blockchains, types |
| `GET` | `https://api.summ.com/transactions/search?id=<txHash>` | Look up by on-chain transaction hash |
| `GET` | `https://api.summ.com/settings/user` | User profile, tax settings, plan info |
| `GET` | `https://api.summ.com/accounts` | All connected wallets/exchanges with assets |
| `GET` | `https://api.summ.com/tags` | User-defined tags |
| `POST` | `https://api.summ.com/actions/manual` | Create manual transaction (see §10) |
| `POST` | `https://api.summ.com/v2/actions/bulk/ungroup` | Ungroup grouped trades into individual legs (see §14) |
| `POST` | `https://api.summ.com/v2/actions/bulk` (changeSourceAccount) | Change source account on transactions (see §16) |
| `POST` | `https://api.summ.com/v2/actions/bulk` (changeDestinationAccount) | Change destination account on transactions (see §16) |

**Endpoints the app uses but not directly probeable** (may need internal org context):
`/tax`, `/v2/tax` — visible in browser performance entries but return 404 when called directly without the app's session context.

### Report & Capital Gains API Endpoints

#### Count capital gains rows
```
GET https://api.summ.com/report/count/capital-gains?categoryFilter=<filter>&fromDate=<iso>&toDate=<iso>&tradeFilter=<type>
```

#### Get capital gains table (paginated)
```
GET https://api.summ.com/report/table/capital-gains?categoryFilter=<filter>&count=<10|25|50|100>&fromDate=<iso>&toDate=<iso>&page=<n>&sortBy=<field>&sortDirection=<asc|desc>&tradeFilter=<type>
```

**Parameters:**
| Param | Values |
|---|---|
| `categoryFilter` | `shortTermCapitalGains`, `longTermCapitalGains`, `losses` |
| `tradeFilter` | `sell`, `loanRepayment`, `expense`, `personalUse`, `fee`, `approval`, `marginFee`, `sendReceiptToken`, `crossChainSell`, `dustOut`, `realizedLoss` |
| `count` | `10`, `25`, `50`, `100` (must be one of these exact values) |
| `sortBy` | `gain`, `currencyIdentifier.id`, `quantity`, `buyTime`, `sellTime`, `cost`, `proceeds` |
| `sortDirection` | `asc`, `desc` |
| `fromDate` / `toDate` | ISO 8601 timestamps (e.g. `2024-12-31T22:00:00.000Z`) |

**Response row fields:**
```json
{
  "_id": "...",
  "currencyIdentifier": { "id": "tether", "symbol": "USDT", "source": "coingecko", "name": "Tether" },
  "quantity": 105000,
  "buyTime": "1970-01-01T00:00:00.000Z",  // "1970-01-01" = Missing Purchase (no cost basis)
  "sellTime": "2025-01-14T00:00:00.000Z",
  "buyPrice": 0,       // $0 = missing purchase price
  "sellPrice": 0.994,
  "cost": 0,           // $0 cost basis = phantom gain
  "fee": 0,
  "proceeds": 104370,
  "gain": 104370,      // Full proceeds = phantom gain when cost=0
  "error": "zeroCostBuyType2MissingHistory",  // or "zeroCostBuyType1Uncategorised"
  "isLongTerm": false,
  "outTradeType": "sell"
}
```

**Identifying phantom gains via API:**
- `buyTime === "1970-01-01T00:00:00.000Z"` → Missing Purchase (no acquisition record)
- `buyPrice === 0` and `cost === 0` → Zero cost basis
- `error` contains `"zeroCost"` or `"negativeBalance"` → Confirmed phantom
- For stablecoins (USDT, USDC, DAI): any `gain > quantity * 0.1` is phantom (cost should be ~$1)

#### Reconciliation issue endpoints
```
GET https://api.summ.com/reconciliation-issues/negativeBalance
GET https://api.summ.com/reconciliation-issues/missingPrice
GET https://api.summ.com/reconciliation-issues/uncategorisedTransactions
GET https://api.summ.com/reconciliation-issues/unmatchedTransfer
GET https://api.summ.com/reconciliation-issues/unknownAddress
GET https://api.summ.com/reconciliation-issues/suspectedMissingImport
GET https://api.summ.com/reconciliation-issues/suspectedMissingWallet
```

---

## §15 — Report Page & Capital Gains Detail View

### Accessing the Report
```
https://app.summ.com/report
```
The report page shows Total Gains for a tax year, broken down into:
- **Net Capital Gains** → Long-term gains, Short-term gains, Losses
- **Net Income** → Ordinary Income, Derivative Trading Income
- **Net Expenses** → Expenses

### Expanding Category Breakdowns
Click the expand arrow (▶) on "Short term capital gains" or "Long term capital gains" to see per-category rows:
`Approval`, `Fee`, `Expense`, `Loan Repayment`, `Sell`, `Personal Use`, `Send Receipt Token`, `Margin Fee`, `Realized Loss`, `Cross Chain Sell`, `Dust Out`

### Accessing the Capital Gains Detail View
Each expanded category row shows a **"View" button** on hover. Click it to open the **Capital Gains Report** panel with columns:
- `Currency` — asset name and contract address
- `Bought` — purchase date (or **"Missing Purchase ⚠"** if no cost basis found)
- `Sold` — sale date
- `Quantity` — amount disposed
- `Cost Base` — original cost ($0.00 if missing purchase)
- `Proceeds` — sale proceeds
- `Gain (Loss)` — calculated gain

The panel has tabs: `All`, `Short term gains`, `Long term gains`, `Losses`, and a category filter dropdown (e.g., `Sell`).

### Exporting Capital Gains Data
The detail panel has **PDF** and **CSV** export buttons in the top-right corner. The CSV export includes all matched buy/sell pairs with cost basis data.

### Identifying Phantom Gains
Look for rows with:
- **"Missing Purchase ⚠"** in the Bought column — $0 cost basis, full proceeds = phantom gain
- **Cost Base = $0.00** — same issue, no acquisition record found
- **Stablecoins (USDC, USDT, DAI) with large gains** — stablecoins should have ~$1 cost basis; any significant gain is phantom

### Common Phantom Gain Sources (per-wallet tracking issue)
1. **Loan Repayment** — repaying borrowed crypto treated as disposal; cost basis missing because tokens transferred between own wallets
2. **Sell (stablecoins)** — stablecoins arriving at exchanges via transfers that don't carry cost basis → $0 cost → full value = phantom gain
3. **Expense (debit card)** — spending stablecoins where cost basis wasn't tracked from deposit
4. **Send Receipt Token** — DeFi receipt tokens returned with wrong/zero cost basis

### Using the API to Find Phantom Sells
To find all sell transactions with missing purchase history via the API:
```js
// Get all sells with warnings
const allSells = []; // paginate through all pages
// Filter for missing purchase:
const phantomSells = allSells.filter(tx =>
  tx.warnings?.some(w =>
    w.includes('zeroCost') ||
    w.includes('negativeBalance') ||
    w.includes('missingPrice')
  )
);
const totalPhantomGain = phantomSells.reduce((s, tx) => s + (tx.overallGain || 0), 0);
```

### Tax Settings Page
```
https://app.summ.com/report?settings=general
```
Key toggles under "Capital gains category options":
- `Treat staking deposits and withdrawals as non-taxable` — useful for perp futures
- `Treat collateral deposits and withdrawals as non-taxable` — useful for DeFi lending
- `Ignore gains on foreign exchange conversions` — EUR/USD conversions
- `Treat bridges as non-taxable disposal` — cross-chain bridges

### Review Page — Missing Purchase History
```
https://app.summ.com/reconciliation/negative-balance
```
Shows all assets with negative balances (missing purchase history) and their tax impact. This is the root cause dashboard for phantom gains.

---

## §10 — Manual Transaction Creation

### Endpoint
```
POST https://api.summ.com/actions/manual
```

### Body — discriminated union on `txnCategory`

The body is a **discriminated union** on `txnCategory`: `"trade"`, `"transfer"`, or `"other"`.

#### `txnCategory: "other"` (DeFi operations — collateral, borrow, staking, etc.)
```json
{
  "txnCategory": "other",
  "trade": "<actionType>",
  "timestamp": "2025-09-24T21:46:47.000Z",
  "baseCurrencyIdentifier": {
    "id": "wrapped-steth",
    "symbol": "WSTETH",
    "name": "Wrapped stETH",
    "source": "coingecko"
  },
  "baseQuantity": "29.3230925975225256",
  "basePrice": "5039.61",
  "pricePerUnit": "5039.61",
  "from": {
    "id": "0xd711193c2068575bcfadf3d51b98a0f573cc6492",
    "name": "skyzer.eth",
    "label": "skyzer.eth",
    "blockchain": "eth"
  },
  "to": {
    "id": "0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb",
    "name": "Morpho",
    "label": "Morpho",
    "blockchain": "eth"
  }
}
```

**Known `trade` values for "other":** `collateral`, `collateralWithdrawal`, `borrow`, `loanRepayment`, `staking`, `stakingDeposit`, `stakingWithdrawal`, `addLiquidity`, `removeLiquidity`, `mint`, `burn`, `income`, `expense`, `gift`, `airdrop`, `interest`, `lost`, `stolen`, `personalUse`, `cashback`, `fee`, `approval`, `ignore-in`, `ignore-out`, `failedIn`, `failedOut`

#### `txnCategory: "trade"` (Buy/sell — including OTC off-ramps)

Use this for selling one currency for another at a named exchange or entity.

```json
{
  "txnCategory": "trade",
  "trade": "sell",
  "timestamp": "2025-08-18T12:00:00.000Z",
  "baseCurrencyIdentifier": {
    "id": "tether",
    "symbol": "USDT",
    "name": "Tether",
    "source": "coingecko"
  },
  "baseQuantity": "10000",
  "basePrice": "1",
  "quoteCurrencyIdentifier": {
    "id": "usd-dollar",
    "symbol": "USD",
    "name": "US Dollar",
    "source": "fiat"
  },
  "quoteQuantity": "9865",
  "exchangeName": {
    "id": "67df26a02a37b4bacd9508fa",
    "name": "OTC Sam",
    "label": "OTC Sam"
  }
}
```

**Key differences from `txnCategory: "other"`:**
- Uses `baseCurrencyIdentifier` (sell side) + `quoteCurrencyIdentifier` (buy side) instead of a single `baseCurrencyIdentifier`
- Uses a single `exchangeName` object (not separate `from`/`to`)
- `exchangeName.id` must be the **Summ entity ID** (discovered via `/transactions/filter-options` → `to[].entity.id`), **not** the wallet address
- For fiat buy side, use `"source": "fiat"` (not `"coingecko"`)
- `trade` values: `"sell"` or `"buy"`

### Response
```json
{ "error": false, "data": ["<new_transaction_id>"] }
```

### Notes
- For `txnCategory: "other"`: `from` and `to` use `id` (address), `name`, `label`, and `blockchain` fields; `blockchain` must match between `from` and `to` (cannot mix chains)
- For `txnCategory: "trade"`: `exchangeName` uses `id` (Summ entity ID), `name`, and `label`; no `blockchain` field needed
- `baseCurrencyIdentifier.source` is `"coingecko"` for crypto, `"fiat"` for fiat currencies
- `baseQuantity`, `basePrice`, `pricePerUnit`, and `quoteQuantity` are strings
- The `data` array in the response contains the new transaction ID(s)

---

## §11 — Tax Review Workflow (Month-by-Month)

Recommended workflow for reviewing and categorising transactions for a tax year:

### Step 1 — Authenticate
Get a CSRF token (see §1). In browser mode, run the JS snippet. In standalone mode, export cookies.

### Step 2 — Scan for uncategorised, month by month
Loop through each month of the tax year:
```js
for (let month = 1; month <= 12; month++) {
  const after  = new Date(Date.UTC(year, month - 1, 1)).getTime();
  const before = new Date(Date.UTC(year, month, 1)).getTime();
  // POST /transactions/table with filter:
  // { type: "and", rules: [
  //   { type: "after", value: after },
  //   { type: "before", value: before },
  //   { type: "or", rules: [
  //     { type: "category", value: ["in"] },
  //     { type: "category", value: ["out"] }
  //   ]}
  // ]}
}
```

### Step 3 — Triage each uncategorised transaction
For each transaction, check:
1. **`maxValue`** — prioritise high-value items; tiny amounts ($0.01) are often dust/spam
2. **`functionNames`** — `"Transfer"` = simple send, `"multicall"` = DeFi interaction, `"Token Transfer"` = ERC-20
3. **`fromAccount` / `toAccount`** — known protocols (GMX, Morpho, Aave, Uniswap) suggest DeFi ops
4. **`warnings`** — `"suspectedMissingWallet"` means Summ thinks the counterparty is your own wallet
5. **`maxValue === 0`** — zero-value token transfers are almost always spam/scam tokens

### Step 4 — Categorise
- **Simple recategorise:** `POST /v2/actions/bulk` with `{ type: "recategorise", toActionType: "<type>" }`
- **Mark spam:** `POST /v2/actions/bulk` with `{ type: "markAsSpam" }`
- **Batch same-type:** Pass multiple IDs in one `actionId` filter to recategorise in bulk
- **Manual insert:** `POST /actions/manual` for missing transactions (e.g. DeFi positions not auto-detected)
- **Add comment:** `POST /v2/actions/bulk` with `{ type: "addComment", comment: "..." }` for audit trail

### Step 5 — Common categorisation patterns

| Pattern | Likely category |
|---|---|
| Small ETH out + DeFi function (`multicall`, `execute`) | Fee on a DeFi operation — look at what else happened in same tx hash |
| Token transfer to/from known protocol (Aave, Morpho, GMX, Compound) | `collateral`, `collateralWithdrawal`, `borrow`, `loanRepayment`, `stakingDeposit`, `stakingWithdrawal` |
| Zero-value incoming tokens from unknown address | Spam — `markAsSpam` |
| Transfer between your own wallets | `transfer` (also consider connecting the missing wallet in Summ) |
| Dust amounts ($0.001 - $0.01) from random addresses | `gift` or `airdrop` or `ignore-in` |
| Large BTC/ETH incoming from exchange | `deposit` (if from own exchange) or `income` / `buy` (if from external source) |
| Bundled DeFi migration (e.g. Aave→Morpho) | Split into component parts: `collateralWithdrawal` + `collateral` + `borrow` + `loanRepayment` using manual transactions |

### Step 6 — Verify
After categorising, wait ~30 seconds for Summ to recalculate, then re-query to confirm the month shows 0 uncategorised.

---

## §12 — Common Currency Identifiers

Reference for `baseCurrencyIdentifier` in manual transactions:

```json
// Bitcoin
{ "id": "bitcoin", "symbol": "BTC", "name": "Bitcoin", "source": "coingecko" }

// Ethereum
{ "id": "ethereum", "symbol": "ETH", "name": "Ethereum", "source": "coingecko" }

// Wrapped stETH (Lido)
{ "id": "wrapped-steth", "symbol": "WSTETH", "name": "Wrapped stETH", "source": "coingecko" }

// USDC
{ "id": "usd-coin", "symbol": "USDC", "name": "USD Coin", "source": "coingecko" }

// USDT
{ "id": "tether", "symbol": "USDT", "name": "Tether", "source": "coingecko" }

// WETH
{ "id": "weth", "symbol": "WETH", "name": "WETH", "source": "coingecko" }

// DAI
{ "id": "dai", "symbol": "DAI", "name": "Dai", "source": "coingecko" }
```

For other crypto tokens, `id` is the CoinGecko slug and `source` is always `"coingecko"`.

**Fiat currencies** (used as `quoteCurrencyIdentifier` in trade insertions):
```json
// US Dollar
{ "id": "usd-dollar", "symbol": "USD", "name": "US Dollar", "source": "fiat" }

// Euro
{ "id": "eur", "symbol": "EUR", "name": "Euro", "source": "fiat" }
```

For fiat, `source` is `"fiat"` (not `"coingecko"`).

---

## §13 — Common Blockchain Identifiers

Reference for `blockchain` field in `from`/`to` objects:

| Chain | `blockchain` value |
|---|---|
| Ethereum mainnet | `"eth"` |
| Arbitrum | `"arbitrum"` |
| Optimism | `"optimism"` |
| Base | `"base"` |
| Polygon | `"polygon"` |
| BSC | `"binance-smart-chain"` |
| Avalanche | `"avalanche"` |
| Bitcoin | `"btc"` |
| Solana | `"solana-v2"` |
| Linea | `"linea"` |
| Blast | `"blast"` |
| Fantom | `"fantom"` |
| Hyperliquid | `"hyperliquid"` |

| HyperEVM | `"hyperevm"` |

Full list available via `GET /transactions/filter-options` → `blockchain` field.

---

## §14 — Perpetual Futures / Leveraged Trading (e.g. Lighter.xyz, Extended.exchange on HyperEVM)

### The Problem

Perpetual futures exchanges (Lighter.xyz, Hyperliquid, dYdX, GMX Perps, etc.) often export trade data as buy/sell pairs. When imported into Summ, these appear as **spot trades** — e.g., "bought 2.67 BTC for 302,301 USDC". This is wrong because:

- The trader never actually purchased/sold the underlying asset (BTC)
- The USDC amounts are **notional** (leveraged), not actual capital deployed
- Summ calculates BTC cost basis on phantom purchases, creating incorrect capital gains/losses
- A 10x leveraged $10K position shows as a $100K BTC purchase

### Correct Transaction Types for Derivatives

Per [Summ documentation](https://help.summ.com/en/articles/5279619-review-categorize-transactions):

| Summ Type | API `toActionType` | Use for |
|---|---|---|
| **Increase Position** | `increasePositionWithdrawal` | Opening/adding to a leveraged position (collateral/margin out) |
| **Decrease Position** | `decreasePositionDeposit` | Closing/reducing a position (collateral/margin returns) |
| **Realized Profit** | `realisedProfit` | Net profit from closed derivative positions |
| **Realized Loss** | `realisedLoss` | Net loss from closed derivative positions |
| **Margin Fee** | `marginFee` | Funding payments, interest on leveraged positions |
| **Liquidation** | `liquidate` | Margin called / liquidated positions (triggers capital loss) |

### How to Classify Perp Trades in Summ

#### Step 1 — Identify the perp source

Check `GET /transactions/filter-options` for the exchange source name (e.g. `"lighter"`) and any on-chain entities (e.g. `"Extended.exchange"`, `"Lighter Deposit"`).

#### Step 2 — If trades are grouped (isGroupedTrade: true), ungroup first

```json
POST https://api.summ.com/v2/actions/bulk/ungroup
{ "ids": ["<actionId1>", "<actionId2>", ...] }
```

This splits each grouped trade into individual buy/sell legs that can be categorized separately.

#### Step 3 — Recategorize each leg

After ungrouping, each leg will be typed as `sell` (outgoing) or `buy` (incoming):

- **Sell legs** (crypto/USDC going out to open position) → `increasePositionWithdrawal`
- **Buy legs** (crypto/USDC coming back from closed position) → `decreasePositionDeposit`

```json
// Sell legs → Increase Position
{
  "filter": { "type": "actionId", "value": ["<sell_leg_ids>"] },
  "operation": { "type": "recategorise", "toActionType": "increasePositionWithdrawal" }
}

// Buy legs → Decrease Position
{
  "filter": { "type": "actionId", "value": ["<buy_leg_ids>"] },
  "operation": { "type": "recategorise", "toActionType": "decreasePositionDeposit" }
}
```

#### Step 4 — On-chain USDC deposits/withdrawals to the exchange → `transfer`

These are collateral movements, not purchases:
```json
{
  "filter": { "type": "actionId", "value": ["<deposit_withdrawal_ids>"] },
  "operation": { "type": "recategorise", "toActionType": "transfer" }
}
```

#### Step 5 — Insert realized P&L

Calculate total realized loss/profit:
- **Realized P&L** = Total USDC withdrawn from exchange − Total USDC deposited
- Add net funding payments (income − expense)

Insert a manual transaction:
```json
{
  "txnCategory": "other",
  "trade": "realisedLoss",
  "timestamp": "<last_trade_date>",
  "baseCurrencyIdentifier": { "id": "usd-coin", "symbol": "USDC", "name": "USDC", "source": "coingecko" },
  "baseQuantity": "<loss_amount>",
  "basePrice": "1",
  "pricePerUnit": "1",
  "from": { "id": "<exchange_entity_id>", "name": "Lighter", "label": "Lighter", "blockchain": "eth" },
  "to": { "id": "<your_wallet>", "name": "skyzer.eth", "label": "skyzer.eth", "blockchain": "eth" }
}
```

#### Step 6 — Funding payments → `marginFee` (expense) or `income`

Funding payments that are already categorized as `expense` should be recategorized to `marginFee` for proper derivative classification.

### Example: Lighter.xyz on HyperEVM

**Sources in Summ:**
- CSV import: source `"lighter"` — contains trade-level data (buy/sell BTC for USDC)
- On-chain: entity `"Extended.exchange"` — HyperEVM wallet sync picks up the same trades
- On-chain: entity `"Lighter Deposit"` / `"Lighter"` — USDC deposit/withdrawal flows

**Real-world scenario:**
- User deposited $421K USDC as margin across Sep 2025 – Jan 2026
- Traded BTC perps with leverage (notional values up to $26M)
- Withdrew $0 (all margin lost)
- Net funding: -$21K
- **Actual realized loss: ~$442K**
- Summ incorrectly showed +$2M gain from phantom BTC spot trading

### Critical Warnings

> **Prefer `increasePositionWithdrawal` / `decreasePositionDeposit` over spam/ignore for perp trades.** These are the correct derivative types and keep transactions visible. If you accidentally mark them as spam/ignored, they can be recovered: in the Summ UI, go to **View → toggle OFF "Hide ignored/spam transactions"**. This makes `spamIn`, `spamOut`, `ignoreIn`, `ignoreOut` categories visible to both the UI and API, allowing you to recategorize them back to proper types.

> **Always ungroup before recategorizing.** Grouped trades (`isGroupedTrade: true`) cannot be directly recategorized to position types. Use `POST /v2/actions/bulk/ungroup` first.

---

## §16 — Linking Split Accounts (changeSourceAccount / changeDestinationAccount)

### The Problem

Card platforms (EtherFi, Kem, Bybit card) often create **two separate accounts** in Summ:
1. **Deposit address** — on-chain address where crypto is sent (blockchain: `"eth"`)
2. **Card account** — internal platform account for spending (blockchain: `null`)

Same raw address but different `blockchain` field → Summ treats them as separate wallets → cost basis doesn't flow from deposits to spending → phantom gains on every card purchase.

### How to Detect

Check for accounts with matching raw addresses but different blockchain values:
```js
// Find accounts where EtherFi has both eth and null blockchain
transactions.forEach(tx => {
  if (tx.fromAccount?.displayName?.includes('Etherfi') && tx.fromAccount?.blockchain === null) {
    // This is the unlinked card account — needs fixing
  }
});
```

### How to Fix — changeSourceAccount / changeDestinationAccount

Change the account on transactions so all use the same blockchain, linking them into one ledger.

#### Change source account (for expenses/outgoing)
```json
POST https://api.summ.com/v2/actions/bulk
{
  "filter": { "type": "actionId", "value": ["<tx_ids>"] },
  "operation": {
    "type": "changeSourceAccount",
    "fromParty": {
      "exchangeId": "etherfi card",
      "name": "Etherfi card"
    },
    "toParty": {
      "exchangeId": "etherfi card",
      "name": "EtherFi",
      "blockchain": "eth"
    }
  }
}
```

#### Change destination account (for deposits/incoming)
```json
POST https://api.summ.com/v2/actions/bulk
{
  "filter": { "type": "actionId", "value": ["<tx_ids>"] },
  "operation": {
    "type": "changeDestinationAccount",
    "fromParty": {
      "exchangeId": "etherfi card",
      "name": "Etherfi card"
    },
    "toParty": {
      "exchangeId": "etherfi card",
      "name": "EtherFi",
      "blockchain": "eth"
    }
  }
}
```

### Key Fields

| Field | Description |
|---|---|
| `fromParty.exchangeId` | The raw address/ID of the current (wrong) account |
| `fromParty.name` | Display name of the current account |
| `toParty.exchangeId` | The raw address/ID of the target (correct) account |
| `toParty.name` | Display name of the target account |
| `toParty.blockchain` | The blockchain to assign (e.g., `"eth"`) |

### Example: EtherFi Card Fix

EtherFi had two accounts:
- `"EtherFi"` (blockchain: `eth`) — received on-chain USDT deposits
- `"Etherfi card"` (blockchain: `null`) — card spending expenses

Fix: Change all expenses from `Etherfi card (null)` → `EtherFi (eth)` so spending uses the same ledger as deposits.

### Notes
- Run across ALL years/pages — card transactions may span multiple tax years (2025 + 2026)
- After fixing, Summ needs to recalculate to pick up the new cost basis linkage
- The same pattern applies to **Kem wallet**, **Bybit card**, and any other card platform with split accounts
- Use `type: 'party'` filter with the account names to find all affected transactions

---

## §17 — Timestamp Patching (Timezone Fixes)

### The Problem

CSV-imported transactions (e.g., debit card expenses from EtherFi, Kem wallet) may have timestamps in **local time** (e.g., Europe/Tallinn UTC+3) stored as if they were **UTC**. This causes expenses to appear **before** the corresponding deposits in the ledger, breaking cost basis flow.

### How to Detect

Compare deposit and expense timestamps around the same date. If expenses appear before deposits that should have funded them, there's a timezone offset:

```
DEPOSIT  2025-10-04 06:53 UTC  +$8,000   ← arrives here
EXPENSE  2025-10-03 18:01 UTC  -$13,000  ← spent before deposit?!
```

If the expense CSV is in Tallinn time (UTC+3), the real UTC time is 15:01, not 18:01. Shifting -3h fixes the ordering.

### How to Fix — Patch Operation

Use the `patch` operation in the bulk API to change timestamps:

```json
POST https://api.summ.com/v2/actions/bulk
{
  "filter": { "type": "actionId", "value": ["<tx_id>"] },
  "operation": {
    "type": "patch",
    "patch": { "timestamp": "2025-10-03T15:01:02.000Z" }
  }
}
```

### Batch Processing

Each transaction needs an individual API call (unique timestamp). Process in batches of ~40 to avoid browser timeouts:

```js
// Collect all IDs first
const allExpenses = []; // paginate through all pages
allExpenses.forEach(tx => {
  allExpenses.push({ id: tx._id, ts: tx.timestamp });
});

// Process in batches, tracking progress
for (const tx of allExpenses.slice(startIdx, startIdx + 40)) {
  const adjusted = new Date(new Date(tx.ts).getTime() - 3 * 3600000); // -3h
  await fetch('/v2/actions/bulk', {
    method: 'POST', body: JSON.stringify({
      filter: { type: 'actionId', value: [tx.id] },
      operation: { type: 'patch', patch: { timestamp: adjusted.toISOString() } }
    })
  });
}
```

### Important Notes

- **Only shift the CSV-imported side** (expenses), NOT on-chain transactions (deposits). On-chain timestamps are already in correct UTC.
- **Check for cascading issues**: if you borrowed USDT from Fluid and immediately sent it to the card, shifting the expense backward might place it before the borrow. In that case, shift the expenses forward (+3h to correct local→UTC) instead of shifting deposits backward.
- **Shift direction**: If CSV is in local time stored as UTC, subtract the offset (e.g., -3h for UTC+3). The UI displays in the user's timezone, so after fixing, the UI will show the correct local time.
- **Summ timezone setting**: Check `Settings → Tax → Timezone` to know the offset. Common: Europe/Tallinn = UTC+3.
