# Zano Direct Swap

Serverless, single-file P2P Ionic Swap desk for [Zano](https://zano.org) and Confidential Assets (`fUSD`, `BTCX`, `ETHX`, etc.) powered by the `window.zano` provider in Zano Companion.

**Live Demo:** `https://cryptorecluse.github.io/zano-direct-swap/`

## Why this exists

Zano supports native trustless atomic swaps ([Ionic Swaps](https://docs.zano.org)) directly at the protocol level. This tool provides a minimal, client-side web interface for direct OTC trades without orderbooks, intermediaries, or backend servers — and serves as a clean reference implementation for developers integrating `window.zano` Ionic Swap methods.

## Features

- **100% client-side, single HTML file** — zero external scripts, zero CDN requests, zero build step. Easy to audit or run locally.
- **Private `#hash` sharing links** — generate a direct link (`#proposal=...`) instead of pasting raw hex blocks. URL fragments stay in the browser and are never sent to any server.
- **Confidential Asset verification** — cross-checks every `asset_id` against the official `api.zano.org/assets_whitelist.json` (plus Companion's `GET_WHITELIST`) and flags unverified or spoofed tickers before signing.
- **Built-in Dev Mode** — expandable JSON-RPC log showing exact `window.zano.request()` payloads and responses in real time.
- **Demo preview mode** — inspect how asset verification and unverified-token warnings look without connecting a wallet.

## How it works

1. **Party A** opens **1. Create Swap Offer**, selects the assets and amounts, enters Party B's Zano address, and signs the proposal in Zano Companion (`IONIC_SWAP`).
2. **Party A** shares the generated `hex_raw_proposal` or private `#hash` link via any messenger.
3. **Party B** opens **2. Inspect & Accept**, pastes the hex (or opens the link), and clicks **Inspect Proposal** (`GET_IONIC_SWAP_PROPOSAL_INFO`).
4. **Party B** verifies the amounts and `VERIFIED` asset badges, then clicks **Accept & Sign in Zano Companion** (`IONIC_SWAP_ACCEPT`) to broadcast the atomic swap.

## Security & Privacy

- **Non-custodial:** Private keys never leave Zano Desktop / Zano Companion. Every sensitive action requires explicit approval inside the extension popup.
- **Self-verifiable:** The entire app lives in `index.html` with no minified bundles or third-party dependencies.
- **Always check Asset IDs:** Anyone can issue a Confidential Asset with a ticker resembling `FUSD`. Never sign an unverified swap without confirming the full 64-character `asset_id`.

## Running Locally

Browser extensions do not inject `window.zano` into `file://` URLs. Serve the folder over `http://localhost`:

```bash
# Python
python -m http.server 8080

# or Node.js
npx serve .