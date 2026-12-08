---
name: fx-mt5-backtest-operator
description: Submit and audit shared Windows MT5 backtests via the Fx_MT5_Operator V3 GitHub batch queue, retrieve compact verified results and Drive archives.
---
# Fx MT5 Backtest Operator — v3.3.0

Use the shared V3 operator for all EA-development projects. Do not construct per-experiment remote scripts or use GitHub Actions for execution. Remote Desktop Commander is reserved for infrastructure diagnostics and repair.

## Active V3.3 dedicated project routing — 2026-12-08
- Slot1 is exclusively MomentumProfit (`XAUUSD_MomentumProfit*`); slot2 exclusively Hedge (`FxHedge_*`). The optional `project` must match the inferred role. Unknown experts or conflicting project/profile fields are blocked. Existing batch/source/SET/result schemas remain compatible.
- Keep both role lanes eligible even when resources permit only one native run. Never reduce eligibility to the first slot or move Hedge into slot1. Each lane is FIFO and serial; separate batches can progress through independent lanes.
- A fair shared admission gate allows up to two native runs only with two CPUs and at least 3000 MiB idle available physical RAM and commit headroom. It rechecks headroom before the second run (1600 MiB floor); a single launch needs at least 1536 MiB. Low memory serializes the projects on their own terminals; configured slots do not prove concurrency.
- Preserve separate Windows identities, ports, native OS locks, per-role digest-verified caches, Model 4 and all existing native history/profile/replay audits. No EA or SET trading changes. Never access the real terminal or MPSignalGateway.
- Runtime source is `operator-v3.3/`, immutable release `b377e5889432f4fd7c7feae1ef46e833a80dc877`. The existing logon task, production queue/data root and durable ledger remain authoritative.
- Persist completed case receipts before archiving/publication. Never replay a native claim after a generic restart. Unstarted queued cases may continue; interrupted claims require review.
- Exception for this repair only: the owner explicitly authorized stopping the queue/current work and resuming it after repair. The interrupted attempt of `mp-v231-rc1-acceptance-20261208` is retained in quarantine and `case_attempts_v33`; a digest-pinned one-shot `owner_resumes_v33` token authorizes its single replacement attempt. Preserve all completed cases. This is not permission for blind retries of older failed Hedge experiments.
- See `operator-v3.3/docs/routing-acceptance-20261208.md` and native control `routing-v33-native-20261208`. Current native acceptance was resource-serialized; do not claim a new 50% speedup or a full-year completed Hedge sample from a broker stop-out control.

## Protocol
Repository `naderimehrdad/Fx_MT5_Operator`, branch `operator-v3-new-server`.
- Submit one unique JSON file to `operator-v3/requests/<id>.json`.
- Read `operator-v3/results/<id>.json`. A missing result means not yet published, not necessarily running.
- Use `mode: batch` and `cases` with 1–32 backtest objects; use immutable commit hashes, exact expert and SET names, symbol, period and dates.
- Read [operator contract](references/OPERATOR_CONTRACT.md) before submission.
- Current adapter resolves strategy sources inside the central repository; do not assume arbitrary external repositories or EA layouts are supported.
- Verify requested effective inputs and the approved native real-tick policy, including only its explicitly qualified research exceptions. Never downgrade tick model or report an unverified result as successful.
- Distinguish MT5 execution, audit, archive verification, publication and cleanup. Read compact JSON first, retrieve only necessary evidence.
- No credentials in chat, requests or reports. Do not rerun a completed test solely to recover an archive.
- Preserve version provenance, existing project governance, and user constraints. Do not change trading logic for infrastructure work.

## Historical V3.2 deployment — 2026-12-06
- Keep the same host, queue branch and request/result schemas. The single `FxMT5-OperatorV3` task starts the immutable V3.2 release through the preserved `C:\\FxMT5Tester\\OperatorV3\\Start-Worker.ps1`. The data root and existing ledger remain there; V3.1 code is retained for idle rollback.
- Use up to two native portable slots: `C:\\FxMT5Tester\\Slots\\slot1\\Terminal` and `slot2\\Terminal`, local agent ports 3200/3210, under distinct non-administrator Windows identities/profiles. Separate profiles are mandatory: unchanged RC2 uses FILE_COMMON ownership locks, so directories/ports alone do not isolate concurrent tests.
- Admit two slots only with at least two logical CPUs, 3000 MiB available RAM and 3000 MiB commit headroom. Otherwise dispatch one. Never promise two concurrent annual tests under arbitrary server load; do not increase beyond two on this host.
- Preserve Model 4, original strategy source/SET, 500 ms execution where required, and current main execution-policy.json. Strict coverage remains the default. Exactly qualified annual research windows retain their existing minimum 98% native quality and explicit generated-minute caps; disclose native quality and fallback together.
- Treat case claims as at most once: SQLite BEGIN IMMEDIATE/conditional claims, controller/slot OS locks, durable case receipts. Restart must not repeat claimed native cases. Recover computed/partial receipts through archive/publication only; review interruptions before assigning a new ID.
- Read per-case native_run_sec, post_native_sec, runner_total_sec and slot/agent_port alongside cache telemetry; batch compute/archive/execute wall telemetry excludes some controller startup/publication costs. Preserve immutable engine and policy commits.
- Annual validation: two warm-cache identical 2026 cases completed in 268.523 s including supervised invocation/publication versus an old case-time lower bound of 548.860 s, at least 51.08% reduction. All 634 complete trade rows, all report metrics and 112 effective inputs matched; native quality was 100%. This is batch throughput, not a twofold single-test speedup or a cold-cache guarantee.
- 2025 history acceptance passed at 99% native quality with 580/351995 fallback minutes under the pre-existing exception. Cached TKC files alone are not coverage proof; audit every future native run independently.
- Read [performance evidence](https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v3-new-server/operator-v3.2/docs/PERFORMANCE_EVIDENCE.md) and result `v32-production-acceptance-20261206a` for current deployment verification. Keep the real terminal and MPSignalGateway outside all test operations. Reboot/logoff recovery remains unverified.

## Slot2 data acceptance and present capacity — 2026-12-08
- Current observed runtime is V3.2.1, manifest commit `ad48642e614fc04c2b45cfefe501c601149744c6`, local variant `-skip-unexec`. Confirm the actual startup pointer and manifest before maintenance; the older V3.2.0 deployment remains historical evidence.
- Slot2's 2025 history repair passed four native serial controls: 2025 twice, 2026, then a return to 2025. All 127 inputs matched; 2025 quality was 99% with the existing 580/351995 fallback allowance and every metric matched the Slot1 reference. The 2026 control had 100% native quality and no fallback.
- Repair used a complete consistent demo-broker terminal/tester store snapshot, with hashes and rollback copies. Preserve native audits; a successful TKC-only copy or guard READY status is insufficient evidence.
- Distinguish slot data readiness, configured slots and observed parallel execution. This repair was serialized by resource admission and is not a new parallel acceptance. Both slots are configured; at final measurement only about 2309 MiB was available, below the unchanged 3000 MiB threshold, so admissible concurrency was one.
- Read [accepted repair](https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v3-new-server/operator-v3.2/docs/slot2-repair-accepted-20261208.md) and current `C:\\FxMT5Tester\\OperatorV3\\slot-health.json` for maintenance evidence. Accepted control IDs are `slot2-repair-2025-a-20261207`, `slot2-repair-2026-single-20261208`, and `slot2-repair-2025-return-20261208` on the separate repair branch.
- An empty claim queue does not prove all owned terminal/agent processes have exited. Preserve the idle-process preflight before cache repair. Keep superseded failure records intact and recover archives/publication without repeating native cases.

## Deployment gate
V3.1 passed native cold/warm strategy acceptance, identical audited metrics, 100% real ticks, grouped Drive transfer and local cleanup on 2026-12-04. Do not assume the personal installed Skill has been updated merely because this repository changed.

## V3.1 performance protocol (historical)
- Queue and request schema unchanged. Group cases sharing source commit in one batch where practical. Source/SET/tree cache keyed by immutable commit; EX5 cache keyed by source/dependency/compiler fingerprints, with digest verification and bounded eviction. Cache misses and monthly instrumentation may require compilation.
- Results include telemetry.source_hits, source_misses, tree_hits, prepare_sec, ex5_hit, build_sec, total_sec. Adapter total excludes final batch upload/publication. Never extrapolate short-window speedup to annual tests without measurement.
- Drive archives grouped by retention class (90 days, 7 days, permanent); cases may share drive_id, with archive_member identifying the case folder. Fetch archive once only when detailed evidence needed. Confirm audit and upload before cleanup.
- V3.1 used one execution slot. Use the V3.2 capacity rules above for the active deployment. Interrupted jobs require new unique ID and review of prior evidence, not blind retry. Startup after reboot not yet validated.
- Acceptance evidence: https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v2-local/operator-v3/results/v31-cache-acceptance-retry-20261204.json

## Initial new-server cutover (historical) — 2026-12-06
- Active host: `WIN-P7MA35DRF6Q`; submit new work only to `operator-v3-new-server`. The former `operator-v2-local` branch is historical; this branch includes its completed requests/results at cutover. No pending requests existed in the inspected cutover snapshot. Do not send jobs to both branches or alter the previous server.
- Initial V3.1 dedicated terminal, superseded by the V3.2 slots: `C:\\FxMT5Tester\\Terminal\\terminal64.exe`; worker: `C:\\FxMT5Tester\\OperatorV3`; task: `FxMT5-OperatorV3`, interactive Administrator logon. Start through `Start-Worker.ps1`, which selects the new queue and decrypts the local credential. Keep the unrelated terminal and signal gateway untouched.
- Acceptance `new-server-acceptance-20261206a`: two native MomentumProfit reference cases, cold/warm EX5 cache, 100% real ticks, all 106 effective inputs matched; both reproduced the earlier reference metrics exactly. Drive transfer, GitHub readback and local cleanup verified. The case is infrastructure validation of the pinned v2.1 reference, not promotion of a newer EA or proof of annual coverage.
- Original result UTC was generated while the new host clock was approximately eight hours fast. Preserve the immutable result; use the migration record for chronology. Do not interpret that timestamp as an actual next-day execution.
- Migration record: https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v3-new-server/docs/new-server-migration-20261206.md
