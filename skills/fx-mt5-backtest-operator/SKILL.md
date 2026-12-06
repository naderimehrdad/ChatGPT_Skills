---
name: fx-mt5-backtest-operator
description: Submit and audit shared Windows MT5 backtests via the Fx_MT5_Operator V3 GitHub batch queue, retrieve compact verified results and Drive archives.
---
# Fx MT5 Backtest Operator — v3.1.1

Use the shared V3 operator for all EA-development projects. Do not construct per-experiment remote scripts or use GitHub Actions for execution. Remote Desktop Commander is reserved for infrastructure diagnostics and repair.

## Protocol
Repository `naderimehrdad/Fx_MT5_Operator`, branch `operator-v3-new-server`.
- Submit one unique JSON file to `operator-v3/requests/<id>.json`.
- Read `operator-v3/results/<id>.json`. A missing result means not yet published, not necessarily running.
- Use `mode: batch` and `cases` with 1–32 backtest objects; use immutable commit hashes, exact expert and SET names, symbol, period and dates.
- Read [operator contract](references/OPERATOR_CONTRACT.md) before submission.
- Current adapter resolves strategy sources inside the central repository; do not assume arbitrary external repositories or EA layouts are supported.
- Verify requested effective inputs and full real-tick coverage. Never downgrade tick model or report an unverified result as successful.
- Distinguish MT5 execution, audit, archive verification, publication and cleanup. Read compact JSON first, retrieve only necessary evidence.
- No credentials in chat, requests or reports. Do not rerun a completed test solely to recover an archive.
- Preserve version provenance, existing project governance, and user constraints. Do not change trading logic for infrastructure work.

## Deployment gate
V3.1 passed native cold/warm strategy acceptance, identical audited metrics, 100% real ticks, grouped Drive transfer and local cleanup on 2026-12-04. Do not assume the personal installed Skill has been updated merely because this repository changed.

## V3.1 performance protocol
- Queue and request schema unchanged. Group cases sharing source commit in one batch where practical. Source/SET/tree cache keyed by immutable commit; EX5 cache keyed by source/dependency/compiler fingerprints, with digest verification and bounded eviction. Cache misses and monthly instrumentation may require compilation.
- Results include telemetry.source_hits, source_misses, tree_hits, prepare_sec, ex5_hit, build_sec, total_sec. Adapter total excludes final batch upload/publication. Never extrapolate short-window speedup to annual tests without measurement.
- Drive archives grouped by retention class (90 days, 7 days, permanent); cases may share drive_id, with archive_member identifying the case folder. Fetch archive once only when detailed evidence needed. Confirm audit and upload before cleanup.
- Single execution slot on the active server. Parallel execution is not enabled. Interrupted jobs require new unique ID and review of prior evidence, not blind retry. Startup after reboot not yet validated.
- Acceptance evidence: https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v2-local/operator-v3/results/v31-cache-acceptance-retry-20261204.json

## New-server cutover — 2026-12-06
- Active host: `WIN-P7MA35DRF6Q`; submit new work only to `operator-v3-new-server`. The former `operator-v2-local` branch is historical; this branch includes its completed requests/results at cutover. No pending requests existed in the inspected cutover snapshot. Do not send jobs to both branches or alter the previous server.
- Dedicated terminal: `C:\\FxMT5Tester\\Terminal\\terminal64.exe`; worker: `C:\\FxMT5Tester\\OperatorV3`; task: `FxMT5-OperatorV3`, interactive Administrator logon. Start through `Start-Worker.ps1`, which selects the new queue and decrypts the local credential. Keep the unrelated terminal and signal gateway untouched.
- Acceptance `new-server-acceptance-20261206a`: two native MomentumProfit reference cases, cold/warm EX5 cache, 100% real ticks, all 106 effective inputs matched; both reproduced the earlier reference metrics exactly. Drive transfer, GitHub readback and local cleanup verified. The case is infrastructure validation of the pinned v2.1 reference, not promotion of a newer EA or proof of annual coverage.
- Original result UTC was generated while the new host clock was approximately eight hours fast. Preserve the immutable result; use the migration record for chronology. Do not interpret that timestamp as an actual next-day execution.
- Migration record: https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v3-new-server/docs/new-server-migration-20261206.md
