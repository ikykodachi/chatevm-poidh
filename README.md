# Claim or Cap? — ChatEVM fact-checks poidh

Pick a real [poidh](https://poidh.xyz) claim. A tiny chat model that lives entirely
inside an Ethereum contract reads it, mumbles something, and stamps it **CLAIM** or **CAP**.

Built for **poidh bounty [#1601 — “Build the coolest thing using ChatEVM x poidh”](https://poidh.xyz/base/bounty/1601)**
(Base, in progress at time of building).

> ⚠️ **Not a real fact-check.** The model has ~200k parameters, reads only the first
> ~7 words of the prompt, and knows nothing about the claim. The stamp is a deterministic
> hash of its reply — entertainment only. Always verify proof yourself on poidh.

![Claim or Cap?](screenshot.png)

## How it integrates both projects

**poidh** — claims are loaded live from poidh's public machine-readable endpoint,
`https://poidh.xyz/{chain}/bounty/{id}/data` (chain: `base` / `arbitrum` / `mainnet`,
default bounty **1601** on Base). Each claim's title, issuer, and description are shown;
clicking a claim puts it "under review". If the live fetch is blocked, the app falls back
to a clearly-labeled bundled snapshot of bounty #1601 (captured 2026-12-20), a paste-JSON
box, or manual claim entry.

**ChatEVM** — clicking *Fact-check it* builds a short prompt from the claim title
(e.g. `did they really do poidh bureau l1 jury bounty forge?`, with 4 prompt styles)
and sends it as a free, read-only `eth_call` to the actual ChatEVM model on Ethereum mainnet:

- Contract: [`0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0`](https://etherscan.io/address/0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0)
- Call: `chat(bytes)` — selector `0x5277e753`, gas `0x1000000`, prompt ≤ 160 bytes
- Returns `Answer { bytes read, bytes reply, bytes32 seed }`
- RPCs tried in order: `ethereum-rpc.publicnode.com` → `eth.drpc.org` → `rpc.mevblocker.io`
  (graceful error + retry if all fail; a call can take up to ~30s)

**The stamp** — `FNV-1a(reply ‖ seed)`: even → **CLAIM**, odd → **CAP**, plus a
deterministic "confidence". Because ChatEVM is deterministic, the **Replay** button
re-sends the exact same prompt bytes and proves the same reply + seed come back.
Anyone can verify a verdict with any Ethereum RPC — no trust in this page required.
There's also a free-prompt box for asking the onchain model anything (short!).

No wallet, no signing, no transactions, no backend, no CDN, no tracking.
One static HTML file that can run indefinitely on any static host.

## Recorded evidence

One real call, made 2026-12-20 via `https://ethereum-rpc.publicnode.com`
(full request/response in [EVIDENCE.md](EVIDENCE.md)):

| | |
|---|---|
| Prompt | `did they really do it?` |
| Model read | `did they really do it?` |
| Model reply | `write the text, wait ten minutes, then decide. i only when it` |
| Seed | `0xfed51c3c332bdbeb448ce0743218801acfed814f19ae9a9f1e5db0e29aa399d8` |
| Verdict hash | `0x88d47fe2` (even) → **CLAIM**, 95% |

## Run it

It's a single static file — any static host works (GitHub Pages, Netlify, IPFS, …):

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Or just open `index.html` in a browser (live poidh/RPC fetches need network + CORS;
both endpoints send `access-control-allow-origin: *` as of 2026-12-20).

## Files

- `index.html` — the whole app (inline CSS/JS, no dependencies)
- `og.png` — 1200×630 social sharing image referencing bounty #1601
- `screenshot.png` — screenshot of the working app
- `EVIDENCE.md` — recorded ChatEVM request/response + decode
- `LICENSE` — MIT

## Credits

- [ChatEVM](https://chatevm.abxfs.app) by ryley-o.eth (CC0) — an entire chat model,
  weights and all, inside an Ethereum contract.
- [poidh](https://poidh.xyz) ([docs](https://docs.poidh.xyz)) — pics or it didn't happen,
  the permissionless bounty protocol.
- Bounty: [poidh.xyz/base/bounty/1601](https://poidh.xyz/base/bounty/1601)

MIT licensed. The stamp means nothing. The determinism means everything.
