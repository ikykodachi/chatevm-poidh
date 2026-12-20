# Evidence — one real ChatEVM call

Recorded 2026-12-20. A single read-only `eth_call` to the ChatEVM model contract
on Ethereum mainnet. No wallet, no transaction, no gas spent.

- Contract: `0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0`
- Function: `chat(bytes)`, selector `0x5277e753`
- RPC: `https://ethereum-rpc.publicnode.com`
- Prompt: `did they really do it?`
- Round-trip: ~0.6s (a cold call can take up to ~30s)

## Request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_call",
  "params": [
    {
      "to": "0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0",
      "data": "0x5277e753000000000000000000000000000000000000000000000000000000000000002000000000000000000000000000000000000000000000000000000000000000166469642074686579207265616c6c7920646f2069743f00000000000000000000",
      "gas": "0x1000000"
    },
    "latest"
  ]
}
```

## Response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000a0fed51c3c332bdbeb448ce0743218801acfed814f19ae9a9f1e5db0e29aa399d800000000000000000000000000000000000000000000000000000000000000166469642074686579207265616c6c7920646f2069743f00000000000000000000000000000000000000000000000000000000000000000000000000000000003d77726974652074686520746578742c20776169742074656e206d696e757465732c207468656e206465636964652e2069206f6e6c79207768656e206974000000"
}
```

## Decoded `Answer { bytes read, bytes reply, bytes32 seed }`

Decoding: word 0 is the offset to the tuple (`0x20` = 32); the `read`/`reply`
offsets inside the tuple are relative to that base.

| Field | Value |
|---|---|
| read | `did they really do it?` |
| reply | `write the text, wait ten minutes, then decide. i only when it` |
| seed | `0xfed51c3c332bdbeb448ce0743218801acfed814f19ae9a9f1e5db0e29aa399d8` |

## Verdict derivation (app logic)

`FNV-1a(reply_bytes || seed_bytes) = 0x88d47fe2` → even → **CLAIM**, confidence 95%.

Reproduce it yourself: send the exact request above to any Ethereum mainnet RPC.
Same prompt bytes ⇒ same read, reply, and seed. That determinism is what the app's
Replay button demonstrates live.

Credits: [ChatEVM](https://chatevm.abxfs.app) by ryley-o.eth (CC0) ·
[poidh](https://poidh.xyz) · bounty [#1601](https://poidh.xyz/base/bounty/1601).
