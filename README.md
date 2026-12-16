# x402 facilitator for Shibarium

Pay-per-request payments on **Shibarium (chain 109)** with the [x402 protocol](https://www.x402.org): an app or API answers `402 Payment Required`, the payer signs once, and this facilitator verifies the payment and settles it on chain. It works for people and AI agents paying in USDC, USDT, DAI, SHIB, TREAT or WBONE.

This is the official **[x402-rs](https://github.com/x402-rs/x402-rs) v2.0.2**, unchanged, plus:

- Shibarium registered as a known network (`shibarium` / `eip155:109`), with its bridged USDC (Permit2), so servers built with x402-rs can price routes on Shibarium directly;
- a ready Shibarium config, `docker-compose.yml`, and this guide.

It speaks **x402 v2**, the version in Coinbase's current spec and SDKs, with the `exact` scheme and the **Permit2** transfer method. Upstream's own README is in [`docs/UPSTREAM_README.md`](docs/UPSTREAM_README.md).

Public instance (being set up): `https://scan.shibfun.app/x402` · Status page: [shibwatch.shibfun.app/x402](https://shibwatch.shibfun.app/x402)

> **Replaces the old fork.** The previous code here (commit [`0a19c29`](https://github.com/Testingtester2/x402-facilitator/tree/0a19c2989f42f4c155b60abda5266e54a4047c3a)) spoke only x402 v1 with a custom Permit2 payload, and its extra `native` scheme accepted any earlier BONE transfer to the merchant as payment, with no replay protection. Don't run it. This version has no `native` scheme.

## Run it

You need Docker (or Rust 1.85+) and a fresh wallet with a little BONE for gas.

```bash
git clone https://github.com/Testingtester2/x402-facilitator
cd x402-facilitator
cp shibarium/.env.example shibarium/.env   # put a NEW private key in it, made only for this
docker compose up -d --build
curl -s localhost:8080/supported
```

```json
{"kinds":[{"x402Version":2,"scheme":"exact","network":"eip155:109","extra":{}}],
 "extensions":[],"signers":{"eip155:109":["0xYourGasWallet"]}}
```

From source instead: `cargo run --release -p x402-facilitator -- --config shibarium/config.json` with `FACILITATOR_PRIVATE_KEY` in the environment.

**The gas wallet** (`FACILITATOR_PRIVATE_KEY`) sends every settlement, so it needs BONE. It never holds the tokens being paid; they go straight from payer to recipient. Use a key made for this alone, keep it out of git, and top it up as payments come in. Several keys can be listed under `signers`.

**Exposing it publicly:** put it behind a reverse proxy with TLS, allow `POST /verify` and `POST /settle` with a small body limit (16 KB) and a strict per-IP rate limit, and `GET /supported` and `/health` more loosely. Settle simulates every payment before sending, so invalid ones cost no gas.

## How a payment works

1. **Ask.** The server answers `402` with what it wants:

   ```json
   {
     "x402Version": 2,
     "resource": { "url": "https://your.app/api/report" },
     "accepts": [{
       "scheme": "exact",
       "network": "eip155:109",
       "asset": "0xf010f12dcA0b96D2d6685bf4dB3dbB4Ad500B6Ad",
       "amount": "10000",
       "payTo": "0xYourPayoutAddress",
       "maxTimeoutSeconds": 60,
       "extra": { "assetTransferMethod": "permit2" }
     }]
   }
   ```

2. **Sign.** The payer signs a Permit2 `PermitWitnessTransferFrom` (spender: the x402 proxy, witness: `to` and `validAfter`). No gas.
3. **Verify.** The server sends the signed payload to `POST /verify`. The facilitator checks the recipient, token, amount, network, timing, balance, Permit2 allowance and signature, and simulates the transfer.
4. **Settle.** After serving the request, the server calls `POST /settle`. The facilitator sends `x402ExactPermit2Proxy.settle`, which pays exactly the recipient the payer signed for.

Coinbase's x402 SDKs (`@x402/*`, Python, Go) do steps 1, 2 and the server side for you.

### One-time setup for payers

Permit2 needs one `approve` per token before the first payment:

```
TOKEN.approve(0x000000000022D473030F116dDEE9F6B43aC78BA3, <amount or max>)
```

After that every payment is a signature only. ShibWatch has a button for it: [shibwatch.shibfun.app/x402](https://shibwatch.shibfun.app/x402).

**Native BONE can't be paid directly** (it's the gas token, with no `allowance`); wrap it to WBONE first, as with ETH and WETH.

## Shibarium contracts

All at their canonical cross-chain addresses:

| Contract | Address |
|---|---|
| Permit2 (Uniswap) | `0x000000000022D473030F116dDEE9F6B43aC78BA3` |
| x402ExactPermit2Proxy | `0x402085c248EeA27D92E8b30b2C58ed07f9E20001` |
| EIP-6492 signature validator | `0xdAcD51A54883eb67D95FAEb2BBfdC4a9a6BD2a3B` |
| Multicall3 | `0xcA11bde05977b3631167028862bE2a173976CA11` |

The proxy's bytecode is identical to Coinbase's on Base. Permit2 differs only by its chain ID and cached domain separator, as on every chain.

## Payment tokens

Any standard ERC-20 works through Permit2. Known good on Shibarium:

| Token | Address | Decimals |
|---|---|---|
| USDC | `0xf010f12dcA0b96D2d6685bf4dB3dbB4Ad500B6Ad` | 6 |
| USDT | `0xaB082b8ad96c7f47ED70ED971Ce2116469954cFB` | 6 |
| DAI | `0x0726959d22361B79e4D50A5D157b044A83eC870d` | 18 |
| SHIB | `0x495eea66B0f8b636D441dC6a98d8F5C3D455C4c0` | 18 |
| TREAT | `0x506d8d2d9c715Eb34F514cc3EF48C7aBD19e2bc7` | 18 |
| WBONE | `0xC76F4c819D820369Fb2d7C1531aB3Bb18e6fE8d8` | 18 |

## Tested on Shibarium

With real Coinbase-format Permit2 signatures, `/verify` rejects a swapped token, a changed recipient (in the signature or after signing), an underpayment and a wrong network, each with its own reason, and returns `insufficient_funds` / `permit2_allowance_required` for a payer who hasn't funded or approved. Unit tests: `cargo test -p x402-types -p x402-chain-eip155`.

## Staying current

This tree is upstream `x402-rs` at commit `e75adda` (v2.0.2). The Shibarium additions are small (`crates/x402-types/src/networks.rs`, `crates/chains/x402-chain-eip155/src/networks.rs`, `shibarium/`, `docker-compose.yml`, this README), so moving to a newer upstream release is a copy plus those files.

## License

Apache-2.0, as upstream. See [LICENSE](LICENSE).
