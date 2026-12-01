# Vigil in numbers

Read from `qorechain-diana` at block 11,105,564 (1 Dec 2026, 19:52 UTC) by [`scripts/metrics.ts`](../scripts/metrics.ts), with 76 read-only requests, about one a second. It reads the chain over its public REST and EVM endpoints and the committed inbox archive, [`data/inbox/vigil-pay-1.jsonl`](../data/inbox/vigil-pay-1.jsonl). The numbers are what the node reports; nothing here is signed by us. Re-run it with:

```bash
pnpm --filter @vigil/scripts metrics           # rewrites this file, docs/metrics.json and the README's numbers
pnpm --filter @vigil/scripts metrics --dry-run # prints the numbers and writes nothing
```

## The rollup

| | |
|---|---|
| Live | 12 days: `vigil-pay-1` was created at block 10,351,825, 19 Nov 2026, 02:53 UTC (EVIDENCE 13) |
| Batches the chain lists | 62 (indices 0 to 61): 62 final, 0 inside their challenge window, 0 rejected and still listed |
| Batches carrying their own ML-DSA-87 anchor | 61 of 62 |
| Final batches with no anchor | batch 11: anchoring needs the creator's key, so a batch from the bonded standby has no anchor (EVIDENCE 69) |
| Inbox entries in the committed archive | 74 (to entry 74); its last accumulator matches the chain's commitment for that entry |

## Settlement receipts

| | |
|---|---|
| Anchors on chain | 61 |
| Anchors whose ML-DSA-87 signature verifies | 61 of 61. Checked here with the RDK's `verifySettlementReceipt` (signature-only mode), against the creator's key as the node reports it |
| Final batches whose own anchor verifies and carries the batch's state root | 61 |
| Anchors verified and recorded in Solidity | 61, through layer height 61, 0 conflicts (`SettlementReceiptVerifier`, `pqcVerify`; EVIDENCE 62, 63, 80, 112, 125, 189). Anyone can record newer ones with `attest` |

## Fraud caught

| Forged batch | Challenge upheld | Blocks after the batch | Challenger | Evidence |
|---|---|---|---|---|
| 6 ([`E3E71FB6…`](https://explore.qore.network/tx/E3E71FB6BFE0A2102C9490A11F18205913926513DA524E225B59CB931DF7D11E), block 10,370,239) | [`1BF5B717…`](https://explore.qore.network/tx/1BF5B717F658DCD923D9860322DA21C901C608C2F6E7FA359A6439BBA114EBC4), block 10,370,243 | 4 | another team's watcher `qor1ua2dl0nuf3qxr5yfhr3x9ah5cdh9vw7qczvdj5` | 43, 44 |
| 8 ([`6802887D…`](https://explore.qore.network/tx/6802887DBC277445377D70C1D2474AEC30ED3C00059F08943DF16DFB8E1D1A9A), block 10,382,606) | [`4963FCFD…`](https://explore.qore.network/tx/4963FCFD2D33188456572D27C16D96DD2CB03604767DCBEEF0EDFB54E0F5B915), block 10,382,607 | 1 | our watchtower-2 `qor1y6z2767n0uhann4q9dvdzujad8euj2x2z6z6yd` | 54, 55 |

In fraud drill 2 (batch 8), watchtower-2's logs show it saw the forged batch about 1.6 s after the block's timestamp, judged it in 10 ms and broadcast its challenge 254 ms later (EVIDENCE 55). Those times come from our logs, not from the chain; the block heights above do.

## Standby takeover

| Batch | Entry it starts with | Posted at block | Batched at block | Blocks after the post |
|---|---|---|---|---|
| 11 | 13 | 10,433,589 | 10,433,596 | 7 |

The standby waits 30 blocks before it batches (EVIDENCE 65 to 72).
Batch 11 came sooner because of an off-by-one in that wait, fixed in PR #29 (EVIDENCE 69), so its number is not the designed margin.

## Instant exits

14 exits so far, **a small sample**. Found by searching each withdrawal batch's challenge window for the vault's `Fronted` events (batches 15, 18, 29, 32, 34, 37, 41, 43, 46, 50, 52, 55, 57, 60); times are block timestamps.

| Batch | Paid | Payment | Blocks after the batch | Posted to paid | Before the batch could be final |
|---|---|---|---|---|---|
| 15 (withdrawal 3) | 0.0995 QOR (fee 0.0005 QOR) | `0x9705770b52cdb3448277915a778f1e0e6ba4c8ffddcb2ae4ae6d574416637933`, block 10,629,908 | 68 | 186 s (entry 17, block 10,629,836) | 3,425 s |
| 18 (withdrawal 4) | 0.0995 QOR (fee 0.0005 QOR) | `0x6542b5f393cd4b37f349ef3b2e9edfe103d81b2f675d4ee48c0bd2f2de627c8f`, block 10,686,385 | 11 | 23 s (entry 20, block 10,686,369) | 3,585 s |
| 29 (withdrawal 5) | 0.4975 QOR (fee 0.0025 QOR) | `0x7c275a65efc75a68da17902a976d591c2d37fcad66de4460620e4bb82fcb13c1`, block 10,861,586 | 17 | 33 s (entry 33, block 10,861,563) | 3,575 s |
| 32 (withdrawal 6) | 0.04975 QOR (fee 0.00025 QOR) | `0x6ed87d50c8cff0a3e7b9a37411d17749761786b4dc1a71fcd54f516628175455`, block 10,862,205 | 12 | 25 s (entry 36, block 10,862,187) | 3,583 s |
| 34 (withdrawal 7) | 0.0995 QOR (fee 0.0005 QOR) | `0xf338dd5b922379e924d1f027f7869bb94455283a0f15c03cc4c2e2dc82697653`, block 10,862,349 | 15 | 29 s (entry 39, block 10,862,328) | 3,579 s |
| 37 (withdrawal 8) | 0.14925 QOR (fee 0.00075 QOR) | `0x2fe907ee15ee54fbad86df865430bffb2efed0586d3ff1de24b426c4e55b2aca`, block 10,862,408 | 15 | 29 s (entry 42, block 10,862,388) | 3,578 s |
| 41 (withdrawal 9) | 0.199 QOR (fee 0.001 QOR) | `0xace9292d84c0b23f054000bb3078fa27fb8e9de4b7fd958f0c1806e127117dca`, block 10,913,741 | 11 | 22 s (entry 46, block 10,913,726) | 3,584 s |
| 43 (withdrawal 10) | 0.24875 QOR (fee 0.00125 QOR) | `0xf4bf07fb8f901c18183ac8e9e29c8ab27b5c613a7a80e9fc43094705928d76cc`, block 10,913,810 | 14 | 29 s (entry 49, block 10,913,790) | 3,580 s |
| 46 (withdrawal 11) | 0.2985 QOR (fee 0.0015 QOR) | `0xebf8f604a10ca0fb1bc9aa77db112fb819f860d70b1e7e89c077b7554a7ae5e6`, block 10,913,864 | 10 | 22 s (entry 52, block 10,913,849) | 3,585 s |
| 50 (withdrawal 12) | 0.0199 QOR (fee 0.0001 QOR) | `0x4fa1a7303b229956ae8f7b5fdf02721188c3e50be19e980617e14f4f25d2dca6`, block 10,966,437 | 17 | 34 s (entry 57, block 10,966,414) | 3,575 s |
| 52 (withdrawal 13) | 0.34825 QOR (fee 0.00175 QOR) | `0x42c6c3b32622b8b23f9f7859c9f4600cec129b1178ac32b4191f335597a42c6f`, block 10,973,293 | 11 | 25 s (entry 60, block 10,973,276) | 3,584 s |
| 55 (withdrawal 14) | 0.398 QOR (fee 0.002 QOR) | `0xfed4b304fdc7b1ada8e4905a35789232e0380ce147428641ddff2b5f725767fb`, block 10,973,375 | 12 | 24 s (entry 63, block 10,973,359) | 3,582 s |
| 57 (withdrawal 15) | 0.0199 QOR (fee 0.0001 QOR) | `0xbd696fe2a0f257a3ceb79ff739499cd2aef4b90c85eb0fdf809e964e5d16150c`, block 11,025,544 | 12 | 26 s (entry 67, block 11,025,526) | 3,582 s |
| 60 (withdrawal 16) | 0.0199 QOR (fee 0.0001 QOR) | `0xd62970577a9c55310fc8eeddc8874df0860adb48ef10993185bf83e6d2c37b1d`, block 11,084,711 | 12 | 25 s (entry 72, block 11,084,694) | 3,583 s |

Fronted 2.56 QOR in all; the vault is still owed 0 QOR (`totalOwed`), so the vault is fully repaid. The vault is repaid from the withdrawal once its batch is final (EVIDENCE 95, 108). Seconds here come from block timestamps, so they can differ by a second or two from times in EVIDENCE.md.

## Sealed payslips

4 QoreSeal envelopes (ML-KEM-1024 with X25519) posted by employer-1 (`qor1r74gzxy9u495j0jz9xl2gf69uy2gwxfa7l5pws`) in the archive: inbox entries 6, 24, 27, 32. The rollup is based, so anyone can post to its inbox; envelopes from other posters are not counted.

| Period (from EVIDENCE) | Payment entry | Payslip entry | Payslip size | QOR spent by the posters | Evidence |
|---|---|---|---|---|---|
| 2026-11 | 5 ([`73287A6B…`](https://explore.qore.network/tx/73287A6BDDF3363C0D4BD8FEF9A428B7DC1D7A14386DB72ECAE5152432C58C22)) | 6 ([`0B70265B…`](https://explore.qore.network/tx/0B70265B742B431607B01A423E1AF1CE5AA915C948373F5AFAED780753B18B9B)) | 5,822 bytes | 0.255732 QOR | 35, 37 |
| 2026-12 | 23 ([`4C279045…`](https://explore.qore.network/tx/4C279045078423757280BFE453B112413AE2698E7E972FB6D18855B65051FD66)) | 24 ([`8ADA7C5E…`](https://explore.qore.network/tx/8ADA7C5E04F5A1CB66C3372A4DA3C8A81CD7B3094DFF0BED6D7A17F0068A1739)) | 5,905 bytes | 0.257181 QOR | 114, 115 |
| 2027-01 | 26 ([`F82CF360…`](https://explore.qore.network/tx/F82CF360FB8294E00872E0605EB7C3C3586A1F26CD0FF9A1760E50F6ABED6814)) | 27 ([`013F7B58…`](https://explore.qore.network/tx/013F7B58409CF2FF39099F9CA301E4EEA82BC941EC8FA3DB89C8CF37B7F7B982)) | 5,901 bytes | 0.257143 QOR | 121, 122 |

The period is sealed inside each payslip, so that column comes from EVIDENCE, not from the chain. QOR spent is what each transaction's poster paid, from its `coin_spent` events: the gas fee and the chain's fee per posted byte.

## What this does not show

- Most posts in the committed archive are ours. These are testnet numbers from a small team, not usage.
- 14 instant exits and two fraud drills are small samples.
- The node is trusted to report chain state truthfully; signatures are checked here, the rest is read.
