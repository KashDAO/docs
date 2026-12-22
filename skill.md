---
name: kash
description: Use when building trading bots or agents on Kash prediction markets,
  integrating markets into applications, moving
  USDC in and out of a Kash account, or embedding markets in websites. Covers
  Kash's REST API, Protocol SDK and Public Embed API,
  including creating an agent account with no browser, trading, withdrawals,
  market creation and webhooks.
metadata:
  mintlify-proj: kash
  version: "1.1"
---

# Kash Developer Skill

## Product summary

Kash is a non-custodial prediction market protocol on Solana with a REST API at `api.kash.bot/v1` for programmatic trading, portfolio management, withdrawals and webhooks. Agents use Kash to open an account, build trading bots, integrate markets into apps, or embed read-only markets in websites. Trades settle in USDC on Solana mainnet (production) or devnet (staging). Key entry points: REST API (managed execution), Protocol SDK (you sign and submit) and Public Embed API (read-only). Everything in this skill uses plain HTTPS requests. Primary docs: https://docs.kash.bot/developer-docs/introduction

## When to use

Reach for this skill when:
- **Building a trading bot or agent** that places trades, monitors positions, and reacts to market events via webhooks
- **Creating an account for an agent** through the API, with no browser
- **Moving money**: reading the balance and deposits, and withdrawing USDC
- **Integrating Kash markets into your own app** as a partner (your server holds one key, creates accounts for users, trades on their behalf)
- **Embedding live markets** in a website or article (use the Public Embed API)
- **Handling errors** from the API and deciding retry strategy

A person's own account is created in the Kash web app, not through the API.

## Rules that protect money

1. **Trades: one `clientRequestId` for each order.** Choose it, save it before you send, and send the same one every time you retry that order. An `Idempotency-Key` alone does not prevent a second trade.
2. **Withdrawals: one `Idempotency-Key` for each withdrawal.** Save it before you send. After a lost or unclear answer, repeat the same request with the same key.
3. **An unclear answer is not a failure.** After a timeout, a dropped connection or a `5xx`, the write may have gone through. Never repeat it with a new id or key: a new id is a new order, and a new key is a new withdrawal.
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
| Outcome tokens | WAD string, 18 decimals | `"1000000000000000000"` = 1 token |
| Balances, deposits, withdrawals, payouts | Atomic USDC string, 6 decimals | `"10000000"` = 10 USDC |

### API version header

```
X-Kash-Api-Version: 2026-08-19    # default; includes Solana markets and chainRef
X-Kash-Api-Version: 2026-04-29    # legacy; no Solana support
```

### Set up

```bash
export KASH_API="https://api-staging.kash.bot/v1"   # production: https://api.kash.bot/v1
KASH_API_KEY="$(cat "$HOME/.kash-api-key")"          # a file only you can read, or your secret store
```

## Decision guidance

### REST API, Protocol SDK or Public Embed API

| Need | Use |
|---|---|
| A bot with managed execution, webhooks and retries | **REST API**, with any HTTP client |
| An agent that opens its own account, or withdraws | **REST API** with any HTTP client: follow the agent quick start |
| Your own signer and full control of transactions | **Protocol SDK** |
| One-off queries, shell scripts, CI jobs | **REST API**, with `curl` |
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

**An agent, with no browser:** follow https://docs.kash.bot/developer-docs/rest-api/agent-quickstart. In short: generate an account secret and store it, sign up with `POST /v1/accounts`, then issue a key with `POST /v1/accounts/{signupId}/keys`. Kash cannot recover a lost account secret. If a key stops working, or a new one appears, and you did not cause it, treat the account secret as leaked: rotate it, then recover the account, then contact Kash support. Signing up accepts the Terms of Use on behalf of the person or company that runs the agent, who must read and accept them first.

**A person:** create the account in the web app, then a key in **Settings → API Keys** with the scopes you need.

Give each key only the scopes its process uses. Keep `withdrawals:write` on a separate key.

### 2. Fund the account

Read `depositAddress` from `GET /v1/account` and send USDC on Solana to it. `GET /v1/deposits` shows what arrived and `GET /v1/balance` what is available.

### 3. Find and quote a market

```bash
curl -sS "$KASH_API/markets?status=ACTIVE&limit=5" -H "X-API-Key: $KASH_API_KEY"

MARKET_ID="<a market id>"
curl -sS "$KASH_API/markets/$MARKET_ID/quote?outcomeIndex=0&action=buy&amount=10000000" -H "X-API-Key: $KASH_API_KEY"
```

Trade only when `tradeable` is `true`. Read `outcomes` for the choices.

### 4. Place a trade

```bash
# One file per order. Running this again reuses the same id.
ORDER_FILE="$HOME/.kash-orders/order-1"   # a new name for each new order
mkdir -p "$HOME/.kash-orders"
[ -s "$ORDER_FILE" ] || uuidgen > "$ORDER_FILE"
ORDER_ID="$(cat "$ORDER_FILE")"

curl -sS -X POST "$KASH_API/trades" \
  -H "X-API-Key: $KASH_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "marketId": "'"$MARKET_ID"'",
    "outcomeIndex": 0,
    "side": "buy",
    "amount": "10",
    "clientRequestId": "'"$ORDER_ID"'"
  }'
```

If you do not know whether the trade went through, send exactly the same order again with the same id: you get the trade already placed, or it is placed now. Keep the order file where it survives a restart.

Then read `GET /v1/trades/{id}` until `status` is `completed`, `failed` or `rejected`. A trade that ended `failed` or `rejected` is final, and the same id returns that trade again. If you still want the trade, place a new order with a new id.

### 5. Confirm a high-value trade

A trade at or above the key's high-value threshold answers `202` with `status: pending_confirmation` and a `confirmation` token that expires in 60 seconds:

```bash
curl -sS -X POST "$KASH_API/trades/$TRADE_ID/confirm" \
  -H "X-API-Key: $KASH_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: ${TRADE_ID}:confirm" \
  -d '{ "token": "'"$CONFIRMATION_TOKEN"'" }'
```

An unconfirmed trade is not executed.

### 6. Receive outcomes

Set a webhook URL when you create the key: in the web app, or with `webhookUrl` when an agent issues it. Check the signature in the `X-Kash-Signature` header against the raw body, then parse the body yourself:

1. The header is `t=<Unix milliseconds>,v1=<hex>`. While a secret is being rotated it has two `v1` entries.
2. Refuse it if `t` is more than 5 minutes from now.
3. Compute HMAC-SHA256 of `<t>.<raw body>` with the webhook secret, in hex, and compare it with each `v1` in constant time. Accept if any matches.
4. Answer `401` to a bad signature. A `401` is retried; a `400` is not.

Code in four languages: https://docs.kash.bot/developer-docs/rest-api/webhooks/verifying

A user key receives `trade.confirmation-required`, `trade.completed`, `trade.failed` and `trade.rejected` for its own trades, and `position.claimable`, `payout.completed`, `withdrawal.submitted`, `withdrawal.completed`, `withdrawal.failed` and `security.event` for the account. Acknowledge types you do not handle with a `2xx`.

### 7. Redeem winnings

Find what can be claimed, then claim each outcome:

```bash
curl -sS "$KASH_API/portfolio/claimable" -H "X-API-Key: $KASH_API_KEY"

curl -sS -X POST "$KASH_API/redemptions" \
  -H "X-API-Key: $KASH_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: ${MARKET_ID}:0:redeem" \
  -d '{ "marketId": "'"$MARKET_ID"'", "outcomeIndex": 0 }'
```

Redeeming a position again returns the request already made.

### 8. Withdraw

Follow https://docs.kash.bot/developer-docs/rest-api/move-money. Quote with `GET /v1/withdrawals/quote`, save an `Idempotency-Key`, send `POST /v1/withdrawals`, then read `GET /v1/withdrawals/{withdrawalId}` until it is `completed`, `failed` or `cancelled`. `amountAtomic` is what leaves the balance; fees come out of it. A person whose key was created in the web app withdraws in the web app.

## Common gotchas

- **Mixing atomic and decimal amounts.** `"10000000"` in a REST quote is 10 USDC; `"10"` in a trade is 10 USDC.
- **Retrying a trade with a new id.** A new id is a new order. Reuse the order's `clientRequestId`. If the trade was sent without one, wait ten minutes before you treat it as not placed, and look for it with `GET /v1/trades`.
- **`409 CLIENT_REQUEST_ID_CONFLICT`.** The id already names a trade with a different body. Use a new id only if this really is a new order.
- **Losing a confirmation token.** `GET /v1/trades/{id}` does not return it. Within the 60 seconds, send the same order again with the same API key, the same `clientRequestId` and no `Idempotency-Key`: the answer has a new token with the original deadline.
- **Treating `202` as done.** The trade is waiting for confirmation.
- **Retrying a `400`.** Fix the request first; it will not succeed unchanged.
- **Sending `Kash-Account` with a user key, or on market and quote routes.** It is for partner keys on routes that act for an account; elsewhere it is refused with `400 ACCOUNT_HEADER_NOT_ALLOWED`.
- **`403 LOCATION_REFUSED`.** Kash is not available where the request came from. Retrying from there does not help.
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
- **Webhooks and verification:** https://docs.kash.bot/developer-docs/rest-api/webhooks/overview
- **Rate limits:** https://docs.kash.bot/developer-docs/rest-api/rate-limits
