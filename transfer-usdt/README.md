# Example: Gasless USDT Transfer

Move USDT (an SPL token) between wallets where **the user pays no SOL** — the Obliq
paymaster pays the transaction fee **and** the rent for the recipient's token
account. The user only signs the transfer authority.

Builds on [`../transfer-sol`](../transfer-sol); read that first.

## What's different from the SOL example

| Concern | SOL example | USDT example |
|---------|-------------|--------------|
| Instruction | `SystemProgram.transfer` | `createTransferInstruction` (SPL) |
| Programs touched | System only (allowed by base config) | **Token + Associated-Token** — must be allowed |
| Recipient onboarding | n/a | idempotent **ATA create**, rent paid by Obliq |
| Tenant config | default | widened via `POST /v1/tenants/{id}/config` |

Because the platform `base.kora.toml` only sponsors the **System** program, a USDT
transfer is rejected (`Kora` error) until the tenant's policy is widened to allow
the Token and Associated-Token programs. `npm run setup` does exactly that.

## Prerequisites

Same running Obliq paymaster (`--features production`) as the SOL example, plus
Node 18+.

## What this costs you

Runs on **Solana mainnet and moves real funds**: you send `AMOUNT_USDT` and need **no SOL
at all** — that is the point. If the recipient has never held this token, OBLIQ also pays
the rent to open their account: about **0.0019 SOL**, which it does not get back.

## Setup & run

You need an OBLIQ API key. There is no self-service signup — tenants are provisioned by a
human, and yours arrives already configured for this example. See
[Request access](https://xyra-labs.mintlify.site/guides/onboarding/request-access); we
reply with a tenant id, an API key and your fee-payer address. Fund that fee payer with a
little SOL (the dashboard's Gas screen) before running anything.

Then fill in two values in `.env`:

| | |
|---|---|
| `OBLIQ_API_KEY` | the key we issued you |
| `USER_WALLET_SECRET_KEY` | **your own** wallet's base58 secret key — a throwaway |

Easy to confuse, and they are opposites: the API key authenticates you to OBLIQ; the
wallet key signs the transfer, never leaves your machine, and we never see it.

Set `USDT_MINT=Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` for mainnet USDT. To send a different token, set `USDT_MINT` to its mint and change `DECIMALS` in `index.ts`. The example uses the classic Token program.

```bash
cp .env.example .env
npm install

> **One file for all three.** Copy `.env.example` from the directory *above* this one to
> `../.env`, fill it in once, and every example here reads it. A `.env` in this directory
> still wins if you want to override something for this example alone. Both start with a
> dot, so most editors hide them — `ls -a` will show them.
npm start          # the gasless USDT transfer — moves real funds
```

<details>
<summary>Running against a local paymaster instead</summary>

`npm run register` and `npm run setup` mint and configure a tenant against a **local**
OBLIQ, and mint a test USDT. They call operator-only endpoints, so they cannot work
against production — use the access flow above for that.
</details>

### `.env`

| Variable | Local default | Notes |
|----------|---------------|-------|
| `USDT_MINT` | _(blank → test mint)_ | On devnet or local, leave it blank: the example creates a test mint. On mainnet, use `Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB` |
| `AMOUNT_USDT` | `1.0` | Human units (6 decimals internally). Shared with the `swap` example — the same value drives both |
| `USER_WALLET_SECRET_KEY` | _(auto)_ | Persisted across `setup`/`transfer` so they share a wallet |
| `OBLIQ_TENANT_ID` | _(auto)_ | Captured at register; used to push config |

### Expected output

```
Obliq fee payer: Fee1xq...9aV
User: Usr7bd...k2P (1 SOL, 1000 USDT)

✔ Sponsored signature: 5mP...8wK
✔ Co-signed by (fee payer): Fee1xq...9aV
✔ User SOL delta:  0   (expected 0 — gasless)
✔ User USDT delta: -1   (expected -1.0)
→ Explorer: https://explorer.solana.com/tx/5mP...8wK

✅ GASLESS CONFIRMED: USDT moved, the user spent 0 SOL.
```

The proof here is `User SOL delta == 0`: USDT moved and a token account may have
been created, yet the user's SOL balance is unchanged.

## The tenant policy it pushes

`npm run setup` sends this partial config (the real `ConfigOverrides` wire shape —
flat, not nested):

```json
{
  "allowed_programs": [
    "11111111111111111111111111111111",
    "TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA",
    "ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL"
  ],
  "allowed_tokens": ["<your USDT mint>"],
  "allow_fee_payer_account_funding": true,
  "allow_spl_transfer": true
}
```

> **`allow_fee_payer_account_funding`, not `allow_system_transfer`.** Sponsoring a
> recipient ATA's rent is account *creation*; the narrow grant covers exactly that
> and the lamports can land nowhere but the account being created. The broader
> `allow_system_transfer` would additionally let the fee payer send SOL to any
> address — authority this flow never uses.

> **List program ids explicitly.** Setting `allowed_programs` to `["*"]` maps to
> "inherit the platform base" (System only), **not** "allow everything". Always
> enumerate the exact programs you intend to sponsor — it is both correct and
> least-privilege. See [Errors](https://xyra-labs.mintlify.site/guides/integrate/errors).

## Devnet / mainnet

Set `USDT_MINT` to the real mint, give the user real USDT, and (on mainnet) fund
the Obliq fee payer with real SOL. The code is unchanged. See
[Go live](https://xyra-labs.mintlify.site/guides/operate/go-live).
