# TxExplain

**Solana transactions, explained in plain language — English & Indonesian.**
Built for the Superteam Vietnam **Build Station: Winter Challenge** (Race Updates bounty, deadline 19 Jan 2027).

**▶️ Live demo: https://0xcourt.github.io/txexplain/**

Paste a transaction signature and TxExplain tells you, in human words:

- ✅/❌ Did it succeed or fail — and if it failed, **why**, in plain language
- 💸 Who paid, who received, how much SOL / which tokens moved
- 🧩 Which programs were involved (Jupiter, Raydium, Orca, SPL Token, …)
- 🛠️ What you can do about a failure (slippage, insufficient funds, expired blockhash, …)

You can also paste a **wallet address** (lists its latest transactions, click to explain)
or a bare **error code** like `0x1771` / `6001` (decodes it).

## Run it

It's a single static file. No build, no dependencies, no API key.

```bash
# just open it
open index.html            # macOS
xdg-open index.html        # Linux
# or serve it
python3 -m http.server 8000
```

Data comes live from public Solana RPC endpoints
(`api.mainnet-beta.solana.com`, with `solana-rpc.publicnode.com` as fallback)
using read-only `getTransaction` (jsonParsed) and `getSignaturesForAddress`.

**Read-only by design:** TxExplain never connects a wallet, never asks for a
signature, and never sends a transaction. Budget: $0.

## Try the built-in examples

| Example | Signature | What it shows |
|---|---|---|
| ✅ Successful swap | `45HrZBF7cALUNXPxAWusfiJLrTTqtFfFmT7kp2nBByqwcLSH4T3FehqaQAU8urKgq5hjUHnRBFE9ReRG3zi6CcUK` | Jupiter swap: signer paid 1,932 USDC, received 1,932.867 USDT, fee 0.000006232 SOL |
| ❌ Failed swap | `5zrx3QYq9TBPTmKUDtspwUaTv5QA3HinPjCytrTQNMFrWvVLo6XHMrnnsR1nsGmBoXA9CJvJzHosKSWLmjtafX2u` | Jupiter `Custom 6001 (0x1771)` = SlippageToleranceExceeded; only the 0.000009401 SOL fee was paid |
| 💸 Simple transfer | `2YDpj8EPKf5WXMi2t29Pp2NGae58nYEKimgx57c8HAsoDertjNK7tG5AnQuvk6DNpDUjTUeZKai3DjDZC532Bwgt` | 0.154598 USDC transfer (+0.001886 SOL rent for the recipient's token account) |

## How the explanation works

1. Fetch the transaction as `jsonParsed` (maxSupportedTransactionVersion 1).
2. Balance diffs (`pre/postBalances`, `pre/postTokenBalances`) are the ground
   truth for "who paid / who received" — especially the signer's net effect.
3. Parsed instructions give human transfer lines; inner SPL `transfer`
   instructions (no mint/decimals in the payload) are resolved against the
   token-balance table.
4. Errors: `InstructionError` index → failing program; `Custom` code → error
   dictionary (Anchor framework codes, SPL Token codes, known program codes
   like Jupiter 6001, plus `AnchorError` lines parsed from logs); runtime
   error names (BlockhashNotFound, InsufficientFundsForFee, …) → plain meaning
   + a concrete suggestion.
5. Everything is rendered bilingually (EN/ID toggle, persisted).

The core logic (`explainTx`, `decodeCustomError`, `classifyInput`) is pure and
unit-testable in Node — it was verified live against the three examples above
in both languages.

## Honest limitations

- **Unknown programs/tokens stay unknown.** The dictionary covers popular
  programs (Jupiter, Raydium, Orca, Meteora, Pump.fun, Metaplex, …) and mints
  (USDC, USDT, BONK, JUP, …); anything else shows as "Unknown program/token"
  with its address instead of a guessed name.
- **Custom error codes ≥6000 are program-specific.** Without each program's
  IDL we can only name codes we know (e.g. Jupiter 6001) or codes the logs
  spell out via `AnchorError`. The UI says so instead of inventing a cause.
- **Public RPC rate limits.** Heavy use can hit HTTP 429; the app falls back
  to a second public endpoint and shows an honest error if both refuse.
- **History depth.** Public RPCs may not return very old transactions
  (no archive guarantee). Devnet signatures won't be found (mainnet only).
- Explanations are best-effort. Always verify on an explorer (Solscan link
  included) before acting on them.

## Roadmap (Winter Challenge)

- [x] Deploy publicly (GitHub Pages — https://0xcourt.github.io/txexplain/)
- [ ] More program/mint dictionary entries from real failed transactions
- [ ] Paste-a-log mode: decode a full simulation error log
- [ ] Devnet toggle for builders testing their own programs
- [ ] Shareable links (`?tx=<signature>&lang=id`)

## License

MIT — do what you want, no warranty.
