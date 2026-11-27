---
name: stablecoin-gateway-quickstart
description: "Build a stablecoin payment gateway on the dolaramp API (USDT, USDC, PYUSD on Solana, TRON, TON, Base and Arbitrum): authentication, creating a hotwallet, handling the one-time wallet_secret, API key scopes, amounts in micro-units and the overall receive, sweep and pay out flow. Use when: the user wants to accept or send stablecoins (USDT, USDC, PYUSD) through dolaramp, mentions api.dolaramp.com, a dr_live_ key, a ws_ wallet secret, or asks how the dolaramp API works. Also for requests in Portuguese or Spanish such as \"gateway de pagamento em stablecoin\", \"aceitar USDT no meu sistema\", \"pasarela de pagos con stablecoins\"."
---

## Overview

dolaramp is non-custodial stablecoin wallet infrastructure for businesses. One API key covers five networks. The business never holds a gas token: dolaramp sponsors the gas and takes its fee in stablecoin inside the transaction.

| Network (`network`) | Tokens (`token`) |
|---|---|
| `solana` | `USDT`, `USDC`, `PYUSD` |
| `tron` | `USDT` |
| `ton` (branded gram) | `USDT` |
| `base` | `USDC` |
| `arbitrum` | `USDC`, `USDT` (the USDT0 deployment) |

The flow is always the same:

1. Create one **hotwallet** per network. It returns a `wallet_secret` once.
2. Generate **child wallets**: one deposit address per customer or per order.
3. Receive deposits: `deposit.confirmed` webhook, or poll `GET /deposits`.
4. **Sweep** children into the hotwallet.
5. **Withdraw** from the hotwallet to any address.

Reference: https://dolaramp.com/docs/ (OpenAPI: https://dolaramp.com/docs/openapi.yaml). Flows by business type: https://dolaramp.com/docs/fluxos/.

## Basics

- Base URL: `https://api.dolaramp.com/v1`
- Auth: header `X-Api-Key: dr_live_...` on every call.
- Amounts in request bodies are **strings in micro-units**, 6 decimals: `"10000000"` is 10.00.
- Errors are `{ "error": "<code>", "reason"?: "<detail>" }` with a matching HTTP status.
- There is no sandbox. Test on mainnet with small amounts.

## Errors every client should handle

| Status | `error` | What to do |
|---|---|---|
| `400` | `invalid_request` (`reason: malformed_json`), `invalid_network` | Fix the request. `invalid_network` lists the `supported` networks in the body. |
| `401` | `invalid_api_key`, `invalid_wallet_secret` | Check the configured secret; do not retry blindly. |
| `402` | `address_limit_reached` | Plan limit on watched addresses. See `GET /me`. |
| `403` | `ip_allowlist_required`, `ip_not_allowlisted` | The key is not locked to IPs, or the call came from an IP not on its list. Configuration problem: alert your operations team. |
| `403` | `insufficient_scope`, `client_suspended` | Wrong key scope, or the account is suspended. |
| `413` | `payload_too_large` | Body too large. |
| `429` | `rate_limited` | Wait for the `Retry-After` header, then repeat the same call. |
| `429` | `too_many_rejections` | Too many refused calls in a short time. Wait `retry_after_s` and fix the cause before retrying. |
| `429` | `wallet_secret_locked` | Too many wrong wallet secrets. Wait `retry_in_s`. |
| `503` | with `retry: true` | Nothing happened. Repeat the same call. |

## Secrets

Two secrets exist, and neither belongs in source code, logs, a browser or a chat:

- **The API key** (`dr_live_...`). Created only in the panel (https://dolaramp.com/painel/): turn on two-factor sign-in, then create the key under "api keys". Each key is locked to the server IPs you list and is confirmed with your authenticator plus a code sent by email. The plaintext is shown once.
- **The wallet secret** (`ws_...`), returned when a hotwallet is created. It encrypts the hotwallet key and every child key. dolaramp stores only ciphertext and cannot recover it. Sweep, withdraw, bridge, export and child generation all require it in the request body.

Load both from the application's secret manager or server-side configuration at startup, and pass them in as `config.apiKey` and `config.walletSecret` (the examples in these skills assume that `config` object). If the user pastes one into the conversation, tell them to rotate it.

Keys have a scope. Use the smallest one that works:

- `read`: list, quote, poll. Enough for dashboards and reconciliation. Cannot move funds even with the wallet secret.
- `operate`: everything. A write with a `read` key answers `403 insufficient_scope`.

## IP allowlist

Every key must be locked to the IPs of the servers that call the API. A call from anywhere else answers `403 ip_not_allowlisted`, and a key with no list answers `403 ip_allowlist_required` (the body carries `how_to`).

- `GET /me` and `GET /keys` return `caller_ip`: the IP the API sees for your server. Use it to fill the list, and note whether your egress is IPv4 or IPv6.
- `POST /keys/{id}/ip-allowlist` replaces the list (single IPs or CIDR ranges). If the new list would not include the IP making the call, it answers `409 would_lock_out`; repeat with `confirm: true` only if that is intended. Every change is notified to the account.
- `GET /keys` lists keys; `POST /keys/{id}/revoke` revokes one (a key cannot revoke itself: `400 cannot_revoke_current_key`).
- Deploying to a new server or region means adding its IP before the first call.

## A minimal client

```ts
const BASE = "https://api.dolaramp.com/v1";

export async function dolaramp<T>(
  path: string,
  init: RequestInit = {},
): Promise<{ status: number; body: T; retryAfter: string | null }> {
  const res = await fetch(BASE + path, {
    ...init,
    headers: {
      "X-Api-Key": config.apiKey,
      "Content-Type": "application/json",
      ...init.headers,
    },
  });
  const body = (await res.json()) as T;
  return { status: res.status, body, retryAfter: res.headers.get("Retry-After") };
}
```

Return the status alongside the body. Several endpoints use the status to say something the body alone does not (`202` on a withdrawal, `503` with `retry: true`, `429` with a wait time in `Retry-After`, `retry_after_s` or `retry_in_s`).

## Create a hotwallet

```ts
const { status, body } = await dolaramp<{ address: string; deposit_address?: string; wallet_secret?: string }>(
  "/hotwallets",
  { method: "POST", body: JSON.stringify({ network: "solana", label: "main" }) },
);
// status 201. body.wallet_secret is shown ONCE: store it in your secret manager now.
```

- One hotwallet per network: a second call answers `409`.
- **Base and Arbitrum share one address and one secret.** Creating either creates both (`evm_unified: true`). If one already existed, the other is mirrored and no new secret is returned.
- **TRON** can answer `503` with `reason: gasfree_unavailable` and `retry: true`. Nothing was created; repeat the same call. See the `usdt-tron-gasless` skill.

## Check the account

`GET /me` returns:

- the plan (`tier`, `fee_floor_usd`, `fee_multiplier`) and address usage (`addresses_used`, `addresses_limit`, `addresses_watched`). Check `addresses_limit` before generating addresses in bulk: over the cap, child creation answers `402 address_limit_reached`.
- `withdraw_limits`: `per_operation_usd`, `per_operation_ceiling_usd`, `daily_usd`, `used_last_24h_usd` and any `pending` change. Size payout batches from it (see `send-stablecoin-payouts`).
- `caller_ip`, for the IP allowlist.

To tell which network an address belongs to before validating it, use `POST /address/detect`.

## What to build next

- Deposit addresses and crediting users: `accept-stablecoin-payments`
- Webhook endpoint: `verify-payment-webhooks`
- Consolidation: `sweep-stablecoin-deposits`
- Payouts: `send-stablecoin-payouts`
- Accounting: `reconcile-stablecoin-payments`

## Common mistakes

- Sending amounts as numbers or in whole units. They are strings in micro-units.
- Losing the `wallet_secret`. It cannot be recovered. The only way out is to reset the network (`DELETE /hotwallets/{network}`), which destroys that hotwallet and its children: any balance still on those addresses becomes unreachable. Store the secret in a secret manager on day one.
  - With the secret, the reset can answer `409 balance_present` (repeat with `force` only if you accept losing that balance) or, on TRON, `409 fees_outstanding` (accrued fees must be settled first; `force` does not skip it).
  - Without the secret, request a code with `POST /hotwallets/{network}/reset-code`; it is emailed to the account and is short-lived.
- Using an `operate` key in a service that only reads.
- Calling the API from the browser. The key and the secret must stay on the server.
- Treating `403 ip_not_allowlisted` as a payment failure. It is a configuration problem on your side.
