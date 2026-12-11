# PitLane 🏁

A plain-English health check for any Solana wallet. Paste an address, get a
readable report card: SOL balance in human terms, token holdings, recent
activity, a simple "pit crew score", and concrete tips — every technical
term explained in a plain sentence.

Built for the Superteam Vietnam **Build Station Winter Challenge | Race
Updates** bounty. Read-only public data only: no wallet connect, no signing,
no transactions, no tracking, no API keys, no paid services.

## Run it

It's a single static file. Serve the folder with any static server:

```bash
cd pitlane
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser. Shareable links work too:
`index.html?a=<solana-address>` runs the check on load.

Three demo wallets are built in (busy exchange wallet, small quiet wallet,
fresh empty wallet) so the demo works with no funds of your own.

## How it works

- Data comes from free public Solana JSON-RPC endpoints
  (`api.mainnet-beta.solana.com`, falling back to
  `solana-rpc.publicnode.com`): `getBalance`,
  `getTokenAccountsByOwner`, `getSignaturesForAddress` (latest 50).
- The score (0–100) is a transparent heuristic: SOL present + fee buffer,
  token diversity, empty token accounts locking rent, recent activity,
  failed-transaction ratio. Every point is explained in the UI.
- A handful of well-known token mints are named (USDC, USDT, wrapped SOL,
  mSOL, JitoSOL, BONK, JUP). Everything else is honestly labeled
  "Unknown token" — v0 does not guess.

## Screenshots

_Placeholder — add before the final video: landing, busy-wallet report,
empty-wallet report, invalid-address error._

## Honest limitations (v0)

- **Public RPC rate limits.** Free endpoints throttle; busy wallets with
  thousands of token accounts can be slow or fail the token section (the
  UI degrades gracefully and says so). Some public endpoints block
  `getTokenAccountsByOwner` entirely — hence the two-endpoint fallback.
- **Activity window is the latest 50 signatures**, not full history. No
  account-age, no per-transaction explanations yet (transfer/swap/stake
  sentences are the v1 goal after the 21 Dec Solscan API session).
- **Token-2022 accounts are not read yet** (only the classic SPL Token
  program), so some newer tokens won't appear.
- **No prices.** Balances are shown in token units, not dollars — pricing
  needs an oracle/API and v0 stays key-free.
- **Score is a heuristic, not financial advice.** It grades wallet hygiene
  (fees, rent waste, failures), never whether holdings are "good".
- NFT holdings show up as unknown tokens with amount 1; no images/metadata.
