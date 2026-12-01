# Evidence check

**190 of 190 rows re-verified at height 11,105,641 (1 Dec 2026, 19:54 UTC), as the node reports.** The 14 read-only checks are listed by command below.

`pnpm evidence:check` (`scripts/evidence-check.ts`) read every numbered row of [EVIDENCE.md](https://github.com/Manuel-dev01/Vigil/blob/main/EVIDENCE.md) (sha256 `8af74fa308bd955a…`) back from the chain between 1 Dec 2026, 19:54 UTC and 19:58 UTC: `GET /cosmos/tx/v1beta1/txs/{hash}` on https://api-testnet.qore.host for native transactions and `eth_getTransactionReceipt` on https://evm-testnet.qore.host for EVM ones, one request at a time and at most one a second. No key, no transaction. Full results: [docs/evidence-check.json](https://github.com/Manuel-dev01/Vigil/blob/main/docs/evidence-check.json).

A row counts as re-verified when the node returns its transaction and:
- its height is the row's, and so is its date (UTC) wherever the answer carries a time (an EVM receipt has one only in its logs, so rows 6, 60 and 83 get no date check);
- it succeeded, or failed with the code the row records;
- the events, logs, gas figures and fees listed for the row in `scripts/evidence/expect.ts` are there with the row's values (917 of 917 checks passed). A claim in a row's text that is not listed there is not checked.

It does not re-read chain state that changes over time (balances, bonds, contract records); each row's "How to re-verify" column has the command for that. It trusts the node to report the chain truthfully.

| Result | Rows |
|---|---|
| verified | 1 to 190 |
| mismatch | none |
| not found | none |
| error | none |

Rows with no claims listed in `expect.ts`, so only the height, date and result were checked: 124 to 190.

## Read-only checks (by command)

These rows of EVIDENCE.md have no transaction, and this check does not run them or count them as passed. Re-run them yourself; none needs a key except where noted.

| # | Date (UTC) | Height | Command | Not run here because |
|---|---|---|---|---|
| 1 | 2026-11-19 | ~10,362,910 | `cd packages/qledger-watchtower && npx tsx src/cli.ts --rollup all --once` | it replays batches from chain data, which takes far more reads than this check makes at one a second |
| 2 | 2026-11-16 | ~10,212,550 | `pnpm --filter @vigil/scripts spike:a <rollupId>; pnpm test` | it replays batches from chain data, which takes far more reads than this check makes at one a second; its offline part (`pnpm test`) runs in CI |
| 3 | 2026-11-16 | ~10,212,600 | `pnpm --filter @vigil/scripts exec tsx kit-gap-check.ts` | it replays batches from chain data, which takes far more reads than this check makes at one a second |
| 4 | 2026-11-18 | ~10,320,830 | `spike:a vigil-1; tsx scripts/receipts-snapshot.ts vigil-1` | it replays batches from chain data, which takes far more reads than this check makes at one a second |
| 5 | 2026-11-17 | ~10,241,900 | `pnpm --filter @vigil/scripts exec tsx drill/deploy-vault.ts verify` | it signs a test message, so it needs a key this check does not hold |
| 6 | 2026-11-16 | see vector | `pnpm --filter @vigil/scripts spike:b` | it is a separate probe of the PQC precompiles (calls with crafted inputs and throwaway keys), not a read-back of a transaction; left out to keep this check's requests few |
| 7 | 2026-11-27 | 10,686,369 to 10,686,385 | `GET /cosmos/base/tendermint/v1beta1/blocks/10686369; /10686385; block.header.time; eth_getTransactionReceipt; blockNumber; 0xa30fb1` | not scripted in this check; run the command |
| 8 | 2026-11-27 | ~10,859,700 | `GET /qorechain/rdk/v1/rollup/vigil-pay-1; escrow_balance; deposit_pool` | not scripted in this check; run the command |
| 9 | 2026-11-27 | ~10,859,900 | `cast call 0x3a897802b62b052a102f55e021bc4668539c29b5 "quorum()(address[])" --rpc-url https://evm-testnet.qore.host; "threshold()(uint256)"` | not scripted in this check; run the command |
| 10 | 2026-11-27 | 10,860,020 | `cd scripts && npx tsx receipts-snapshot.ts vigil-pay-1; GET /qorechain/rdk/v1/batches/vigil-pay-1; status; finalized_at; submitted_at` | not scripted in this check; run the command |
| 11 | 2026-11-27 | ≥ 10,840,331 (after batch 25) | `pnpm vitest run apps/web/test/replay.test.ts; pnpm --filter @vigil/web dev` | not scripted in this check; run the command |
| 12 | 2026-11-27 | ~10,859,790 | `GET /qorechain/rdk/v1/rollup/vigil-pay-1; /qorechain/rdk/v1/params; /cosmos/gov/v1/params/voting; /cosmos/circuit/v1/disable_list; /cosmos/circuit/v1/accounts; /cosmos/upgrade/v1beta1/authority; cast call 0x3a897802b62b052a102f55e021bc4668539c29b5 "quorum()(address[])" --rpc-url https://evm-testnet.qore.host` | not scripted in this check; run the command |
| 13 | 2026-11-27 | ~10,860,600 | `pnpm --filter @vigil/keel balance -- --account 6b6c0bea5e3bfbf32e6312de5c4648dd853570ac134ece008bd6d919b88dc70e --to qor1k44vs60vpjqn6rlgy62d8e6v79lsln9a9eyucy` | not scripted in this check; run the command |
| 14 | 2026-11-27 | ~10,861,021 | `pnpm cbom:gate cbom/vigil.cdx.json; pnpm cbom:scan --offline; pnpm cbom:scan` | not scripted in this check; run the command |
