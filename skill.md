---
name: kash
description: Use when building trading bots or agents on Kash prediction markets,
  integrating markets into applications, scripting market operations, moving
  USDC in and out of a Kash account, or embedding markets in websites. Covers
  Kash's REST API, CLI, TypeScript SDK, Protocol SDK and Public Embed API,
  including creating an agent account with no browser, trading, withdrawals,
  market creation and webhooks.
metadata:
  mintlify-proj: kash
  version: "1.2"
---

# Kash Developer Skill

## Product summary

Kash is a non-custodial prediction market protocol on Solana with a REST API at `api.kash.bot/v1` for programmatic trading, portfolio management, withdrawals and webhooks. Agents use Kash to open an account, build trading bots, integrate markets into apps, script operations via the CLI, or embed read-only markets in websites. Trades settle in USDC on Solana mainnet (production) or devnet (staging). Key entry points: REST API (managed execution), Protocol SDK (you sign and submit), CLI (`kash` binary) and Public Embed API (read-only). Primary docs: https://docs.kash.bot/developer-docs/introduction

## When to use

Reach for this skill when:
- **Building a trading bot or agent** that places trades, monitors positions, and reacts to market events via webhooks
- **Creating an account for an agent** through the API, with no browser
- **Moving money**: reading the balance and deposits, and withdrawing USDC
- **Integrating Kash markets into your own app** as a partner (your server holds one key, creates accounts for users, trades on their behalf)
- **Scripting one-off operations** from a shell or CI job (use the CLI)
- **Embedding live markets** in a website or article (use the Public Embed API)
- **Handling errors** from the API and deciding retry strategy

A person's own account is created in the Kash web app, not through the API.

## Rules that protect money

1. **Trades: one `clientRequestId` for each order.** Choose it, save it before you send, and send the same one every time you retry that order. An `Idempotency-Key` alone does not prevent a second trade.
2. **Withdrawals: one `Idempotency-Key` for each withdrawal.** Save it before you send. After a lost or unclear answer, repeat the same request with the same key.
3. **An unclear answer is not a failure.** After a timeout, a dropped connection or a `5xx`, the write may have gone through. Never repeat it with a new id or key.
4. **Never type or print a secret.** Keep API keys, the account secret and webhook secrets in files only you can read or in a secret store, never in a command, a log or a chat.
5. **Start on staging.** Production moves real USDC.

## Quick reference

### API environments

| Environment | Base URL | Network | Key prefix | Web app |
|---|---|---|---|---|
| Staging | `https://api-staging.kash.bot/v1` | Solana devnet | `kash_test_` | https://staging.kash.bot |
| Production | `https://api.kash.bot/v1` | Solana mainnet | `kash_live_` | https://app.kash.bot |

### Authentication

- **Header:** `X-API-Key: <key>` on every request, except the agent account routes under `/v1/accounts`, which take the account secret in the body
- **Format:** `kash_live_` or `kash_test_`, then 32 base62 characters
- **Scopes:** `markets:read`, `markets:quote`, `markets:write` (preview), `trades:read`, `trades:write`, `portfolio:read`, `withdrawals:write`, `webhooks:manage`, `auth:manage`, `partner:accounts` (partner keys only)
- **`withdrawals:write`** is given only when asked for, on a key issued with an agent account's secret. The web app's key screen does not offer it, so a key created there cannot withdraw
- **Max keys per account:** 5 active
- **Key shown once:** save it at creation; if it is lost, revoke it and issue a new one

### Amount formats

| Context | Format | Example |
|---|---|---|
| Trade `amount` (buy and sell) | Decimal USDC string | `"10"` = 10 USDC |
| REST quote `amount` | Atomic USDC string, 6 decimals (outcome tokens, 18 decimals, for a sell) | `"10000000"` = 10 USDC |
| CLI `--amount` | Decimal USDC | `10` = 10 USDC |
| Outcome tokens | WAD string, 18 decimals | `"1000000000000000000"` = 1 token |
| Balances, deposits, withdrawals, payouts | Atomic USDC string, 6 decimals | `"10000000"` = 10 USDC |

### API version header

```
X-Kash-Api-Version: 2026-08-19    # default; includes Solana markets and chainRef
X-Kash-Api-Version: 2026-04-29    # legacy; no Solana support
```

### CLI

```bash
npm install -g @kashdao/cli
kash setup                              # asks for the key and checks it
kash auth set-key                       # asks for the key; or pipe it in with --from-stdin
kash config show                        # the key is not printed
```

An agent with no account runs `kash signup` instead (0.5.0 or later): see the workflow below.

In CI, set `KASH_API_KEY` from the secret store. Do not put a key in a command.

```bash
kash markets list --status ACTIVE --limit 10
kash quote buy <market-id> --outcome 0 --amount 10
kash trade status <trade-id> --poll
kash portfolio show
kash balance
kash webhooks list --status failed
kash explain <error-code>
```

### TypeScript SDK

```bash
npm install @kashdao/sdk
```

```ts
import { KashClient } from '@kashdao/sdk';
const kash = new KashClient({ apiKey: process.env.KASH_API_KEY! });
// kash_test_* → staging; kash_live_* → production (auto-routed)
```

## Decision guidance

### REST API, Protocol SDK or CLI

| Need | Use |
|---|---|
| A bot with managed execution, webhooks and retries | **REST API**, with the TypeScript SDK or any HTTP client |
| An agent that opens its own account, or withdraws | **CLI** 0.5.0 or later (`kash signup`, `kash withdraw`), **TypeScript SDK** 0.7.0 or later, or the **REST API** with any HTTP client |
| Your own signer and full control of transactions | **Protocol SDK** |
| One-off queries, shell scripts, CI jobs | **CLI** (`kash` binary, stable JSON envelope) |
| Read-only markets in a website | **Public Embed API** (anonymous, no trading) |

### `clientRequestId` or `Idempotency-Key`

| Write | What makes a retry safe | For how long |
|---|---|---|
| Trade | `clientRequestId` in the body | No time limit |
| Withdrawal | `Idempotency-Key` header (required) | No time limit |
| Agent sign-up | The same `Idempotency-Key` and account secret | No time limit, until the secret is rotated or the Terms change |
| Issue or recover a key, rotate the account secret | `Idempotency-Key` header (required) | 24 hours |
| Other writes that take the header | `Idempotency-Key` | 24 hours after a `2xx` |

On a trade the `Idempotency-Key` is optional. It is released on any error answer, even a `503` sent after the trade was recorded, which is why it is not enough on its own.

### Webhooks or polling

Use webhooks in production: they are signed and retried. Delivery is at least once, so deduplicate on the event `id`. For a script or a low volume, poll `GET /v1/trades/{id}`.

## Workflow

### 1. Get an account and a key

**An agent, with no browser:** follow https://docs.kash.bot/developer-docs/rest-api/agent-quickstart. In short: generate an account secret and store it, sign up with `POST /v1/accounts`, then issue a key with `POST /v1/accounts/{signupId}/keys`. `kash signup --accept-terms <version> --base-url <url>` does the same and stores the secret and the key without printing them. Kash cannot recover a lost account secret. If a key stops working, or a new one appears, and you did not cause it, treat the account secret as leaked: rotate it, then recover the account, then contact Kash support. Signing up accepts the Terms of Use on behalf of the person or company that runs the agent, who must read and accept them first. The Terms (https://kash.bot/terms-of-use) say who may use Kash and where: a sign-up or request that succeeds does not mean that they may.

**A person:** create the account in the web app, then a key in **Settings → API Keys** with the scopes you need.

Give each key only the scopes its process uses. Keep `withdrawals:write` on a separate key.

### 2. Fund the account

Read `depositAddress` from `GET /v1/account` and send USDC on Solana to it. `GET /v1/deposits` shows what arrived and `GET /v1/balance` what is available.

### 3. Find and quote a market

```bash
kash markets list --status ACTIVE --limit 5
kash markets get <market-id>
kash quote buy <market-id> --outcome 0 --amount 10
```

Trade only when `tradeable` is `true`. Read `outcomes` for the choices.

### 4. Place a trade

```bash
# One file per order. Running this again reuses the same id.
ORDER_FILE="$HOME/.kash-orders/order-1"   # a new name for each new order
mkdir -p "$HOME/.kash-orders"
[ -s "$ORDER_FILE" ] || uuidgen > "$ORDER_FILE"
kash trade buy <market-id> --outcome 0 --amount 10 --client-request-id "$(cat "$ORDER_FILE")" --json
```

Or with the SDK:

```ts
const trade = await kash.trades.create({
  marketId,
  outcomeIndex: 0,
  side: 'buy',
  amount: '10',
  clientRequestId: orderId, // your own order id, saved before this call
});
```

If you do not know whether the trade went through, send exactly the same order again with the same id: you get the trade already placed, or it is placed now. Keep the order file where it survives a restart.

A trade that ended `failed` or `rejected` is final, and the same id returns that trade again. Read its status first with `kash trade status <trade-id>`. If it is final and you still want the trade, place a new order with a new id.

Pass `--client-request-id` inside `kash with-retry` too: the same one every time you run that order. A new id is a new order.

From CLI 0.5.0, exit code `3` means the outcome is unknown and `4` that the request was accepted but not finished. After either, run the command the error names; never start a new order or withdrawal. In SDK 0.7.0 the same signal is `err.outcomeUnknown`.

### 5. Confirm a high-value trade

A trade at or above the key's high-value threshold answers `202` with `status: pending_confirmation` and a `confirmation` token that expires in 60 seconds:

```ts
if (trade.confirmation) {
  await kash.trades.confirm(trade.id, { token: trade.confirmation.token });
}
```

An unconfirmed trade is not executed.

### 6. Receive outcomes

Set a webhook URL when you create the key: in the web app, or with `webhookUrl` when an agent issues it. Check the signature in the `X-Kash-Signature` header against the raw body, then parse the body yourself:

```ts
const { valid } = await kash.webhooks.verifySignature(rawBody, signature, webhookSecret);
if (!valid) return res.status(401).send('bad signature');
const event = JSON.parse(rawBody);
```

Use `kash.webhooks.constructEvent` with a user key only from SDK 0.7.0: earlier versions throw `KashValidationError` for genuine `withdrawal.*` events.

A user key receives `trade.confirmation-required`, `trade.completed`, `trade.failed` and `trade.rejected` for its own trades, and `position.claimable`, `payout.completed`, `withdrawal.submitted`, `withdrawal.completed`, `withdrawal.failed` and `security.event` for the account. Acknowledge types you do not handle with a `2xx`.

### 7. Redeem winnings

```bash
kash portfolio positions
kash redeem <market-id> --outcome 0
```

Redeeming a position again returns the request already made.

### 8. Withdraw

With the CLI, `kash withdraw <amount> --to <address>` quotes, asks, sends and waits (`--yes` without a terminal). Save a key first and pass it with `--idempotency-key`: without one, every run is a new withdrawal. Over HTTP, follow https://docs.kash.bot/developer-docs/rest-api/move-money: quote with `GET /v1/withdrawals/quote`, save an `Idempotency-Key`, send `POST /v1/withdrawals`, then read `GET /v1/withdrawals/{withdrawalId}` until it is `completed`, `failed` or `cancelled`. `amountAtomic` is what leaves the balance; fees come out of it. A person whose key was created in the web app withdraws in the web app.

## Common gotchas

- **Mixing atomic and decimal amounts.** `"10000000"` in a REST quote is 10 USDC; `"10"` in a trade is 10 USDC.
- **Retrying a trade with a new id.** A new id is a new order. Reuse the order's `clientRequestId`. If the trade was sent without one, wait ten minutes before you treat it as not placed, and look for it with `kash trade list` or `GET /v1/trades`.
- **`409 CLIENT_REQUEST_ID_CONFLICT`.** The id already names a trade with a different body. Use a new id only if this really is a new order.
- **Losing a confirmation token.** `GET /v1/trades/{id}` does not return it. Within the 60 seconds, send the same order again with the same API key, the same `clientRequestId` and no `Idempotency-Key`: the answer has a new token with the original deadline.
- **Treating `202` as done.** The trade is waiting for confirmation.
- **Retrying a `400`.** Fix the request first; it will not succeed unchanged.
- **Sending `Kash-Account` with a user key, or on market and quote routes.** It is for partner keys on routes that act for an account; elsewhere it is refused with `400 ACCOUNT_HEADER_NOT_ALLOWED`.
- **`403 LOCATION_REFUSED`.** The API refuses requests from this location. Retrying from there does not help. The reverse is not permission: a request that is not refused does not mean that the person or company may use Kash. Only the Terms of Use say that.
- **Ignoring rate limits.** Read `X-RateLimit-Remaining`, and wait for `Retry-After` on a `429`.

## Verification checklist

- [ ] The base URL and the key prefix belong to the same environment
- [ ] The key has the scopes it needs and no more
- [ ] Every trade carries a `clientRequestId` that was saved before sending, and retries reuse it
- [ ] Every withdrawal's `Idempotency-Key` was saved before sending, and retries reuse it
- [ ] No key or secret appears in a command, a log or source control
- [ ] Webhook signatures are verified against the raw body, and events are deduplicated on `id`
- [ ] The webhook endpoint answers `2xx` quickly and does slow work afterwards
- [ ] Amounts are decimal for trades and atomic for quotes, balances and withdrawals
- [ ] High-value trades are confirmed within 60 seconds
- [ ] Errors are handled by `code`, not by message
- [ ] The integration was tested on staging first

## Resources

- **Full page navigation:** https://docs.kash.bot/llms.txt
- **REST API overview:** https://docs.kash.bot/developer-docs/rest-api/overview
- **Agent account quick start:** https://docs.kash.bot/developer-docs/rest-api/agent-quickstart
- **Agent accounts reference:** https://docs.kash.bot/developer-docs/rest-api/endpoints/accounts
- **Move money:** https://docs.kash.bot/developer-docs/rest-api/move-money
- **Idempotency:** https://docs.kash.bot/developer-docs/rest-api/idempotency
- **Build a trading bot:** https://docs.kash.bot/developer-docs/rest-api/trading-bot
- **Create a market:** https://docs.kash.bot/developer-docs/rest-api/create-a-market
- **Partner integration:** https://docs.kash.bot/developer-docs/partner-integration/overview
- **Error catalogue:** https://docs.kash.bot/developer-docs/api-errors/overview
- **TypeScript SDK:** https://docs.kash.bot/developer-docs/rest-api/sdks/typescript
- **CLI reference:** https://docs.kash.bot/developer-docs/cli/overview
- **Webhooks and verification:** https://docs.kash.bot/developer-docs/rest-api/webhooks/overview
- **Rate limits:** https://docs.kash.bot/developer-docs/rest-api/rate-limits
