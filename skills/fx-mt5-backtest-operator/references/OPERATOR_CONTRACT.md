# Operator contract — v3.4.0

## Token-Efficient Execution Protocol (TEEP-01) — mandatory, 2026-12-12

- Normal client path: GitHub only. Reuse the current session's verified contract/version and source metadata; do not reread historical sections, readiness evidence, adapter code or directory trees for each batch. Refresh only on version change, missing required evidence or a specific diagnosed inconsistency.
- Check owner pause before dispatch. Current production is OWNER_PAUSED. Return BLOCKED_OWNER_PAUSED for ordinary execution until explicit owner resume. Authorization to run one strategy batch is NOT authorization to remove the pause, use RDC, create ad hoc remote scripts or use the isolated infrastructure acceptance path. That path is only for separately owner-authorized infrastructure acceptance.
- When execution is permitted, validate exact supported source/SET/profile and broker/window once; submit one unique batch JSON (1–32 cases) to the canonical queue. The server owns preparation, cache, compilation, dispatch, native testing, audit, archive, publication and cleanup. No client-side per-case execution or alternate queue.
- Read compact result JSON once on a later user request or explicit scheduled check; no tight polling or repeated status queries. Missing result = NOT_PUBLISHED, not running. Report submitted versus completed accurately. Retrieve only targeted evidence on audit failure or explicit analysis need, and never rerun native cases for archive recovery.
- RDC calls in ordinary strategy work: ZERO. If GitHub-only execution is blocked, stop and report batch ID, stage, compact error/evidence and the required infrastructure change to GPT Infrastructure. RDC requires separate explicit owner authorization for a named infrastructure repair; do not automatically fall back to it. Never touch live MT5 or release production pause as a side effect.
- Target client budget for a supported, already-verified batch: one submission and one result retrieval, excluding necessary source authoring and explicit follow-up checks. Record actual client tool calls and RDC calls where observable; report payload bytes where measurable, never claim actual ChatGPT token or quota savings without usage evidence. Preserve all strict native audit, at-most-once, broker/profile and archive gates.
- Acceptance: ordinary paused submission is blocked without RDC; permitted standard batch uses GitHub only; no repeated polling; blocked or absent results are not mislabeled; native audit and pause safeguards remain intact. Missing GitHub-visible status or authorized isolated execution capability is an infrastructure gap, not permission for client workaround.

## Current V3.4 broker routing — 2026-12-11

This section supersedes all historical project-slot, demo-feed, RAM-floor and resume instructions below. Read the current [runtime contract](https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v3.4-broker-routing-20261210/operator-v3.4/docs/OPERATOR_CONTRACT.md) and [readiness evidence](https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v3.4-broker-routing-20261210/operator-v3.4/docs/readiness-20261211/README.md) before maintenance or submission.

- Keep production OWNER_PAUSED: task FxMT5-OperatorV3 disabled, owner marker retained, five old queued cases frozen and no interrupted claim replay. Do not start the main queue without new owner direction. Owner-authorized isolated infrastructure acceptance uses a separate ledger and an exact batch-ID filter; it does not resume production.
- Require explicit case broker litefinance or alpari. Route slot1 to LiteFinance-MT5-Live, native gold XAUUSD_l; slot2 to Alpari-MT5, native gold XAUUSD_i. Both supported expert families may use either broker. Retain family validation; a new arbitrary expert/layout or financial/resource profile needs central-repository support and validation, not just a queue entry.
- Keep the installed engine cd2015e3dec575deedda4cd7b5737d9a1b16dcc0, distinct native users, ports3200/3210, OS locks, at-most-once ledger and broker/slot/family caches. The owner's selected real accounts are authorized only as tester data sources; automated live trading stays off. Never use the unrelated Program Files terminal or Signal Gateway, send orders, or read/transmit passwords.
- Admit up to two broker lanes only under the actual window-budget gate:512 MiB reserve,640 MiB budget for windows up to35 days,1536 MiB long/unknown budget, physical AND commit headroom, and pending launch reservations. Do not reinstate the historical idle3000 MiB concurrency floor or confuse configured slots with observed overlap.
- Bind every input proof to exact broker/server/symbol/window. Existing Alpari-MT5-Demo proofs and qualified exceptions do not transfer. Keep Model4, exact original source/SET, required execution delay, native server identity and zero-fallback strict audit. New servers have100% native acceptance only for the explicitly tested windows, not full annual coverage.
- Use broker-bound Hedge attestations only within their approved dates. Native January datasets cover2026.01.02–2026.02.01: LiteFinance XAUUSD_FH_LF_LIVE26J / litefinance_fh_live26_jan_v1; Alpari XAUUSD_FH_AP_LIVE26 / alpari_fh_live26_jan_v1. Sixteen exact profile-source-digest bindings are installed. Retain USD30000, leverage100, approved zero swaps, entry resource hashes, presets and replay rules. Missing or out-of-range binding/attestation blocks.
- Keep source discrepancy days blocked: LiteFinance2026.04.27 and Alpari2026.02.11, confirmed again after quarantining affected native TKC/HCC and fresh reads. Do not fabricate ticks, edit broker candles, copy another feed, extend old exceptions or declare a complete annual dataset.
- Native queue/audit/archive/GitHub-readback acceptance passed for unchanged MomentumProfit on both brokers (2026.11.25–28,100% real ticks,112 inputs) and unchanged Hedge replay on both (2026.01.06–09,100% real ticks,93 inputs,USD30000,80 entries without skips each). These are infrastructure controls, not strategy rankings or full input-schedule completion. Full reboot/logoff recovery remains unverified.

## Historical V3.3 project routing — superseded by current V3.4
- Slot1 is exclusively MomentumProfit (`XAUUSD_MomentumProfit*`); slot2 exclusively Hedge (`FxHedge_*`). The optional `project` must match the inferred role. Unknown experts or conflicting project/profile fields are blocked. Existing batch/source/SET/result schemas remain compatible.
- Keep both role lanes eligible even when resources permit only one native run. Never reduce eligibility to the first slot or move Hedge into slot1. Each lane is FIFO and serial; separate batches can progress through independent lanes.
- A fair shared admission gate allows up to two native runs only with two CPUs and at least 3000 MiB idle available physical RAM and commit headroom. It rechecks headroom before the second run (1600 MiB floor); a single launch needs at least 1536 MiB. Low memory serializes the projects on their own terminals; configured slots do not prove concurrency.
- Preserve separate Windows identities, ports, native OS locks, per-role digest-verified caches, Model 4 and all existing native history/profile/replay audits. No EA or SET trading changes. Never access the real terminal or MPSignalGateway.
- Runtime source is `operator-v3.3/`, immutable release `b377e5889432f4fd7c7feae1ef46e833a80dc877`. The existing logon task, production queue/data root and durable ledger remain authoritative.
- Persist completed case receipts before archiving/publication. Never replay a native claim after a generic restart. Unstarted queued cases may continue; interrupted claims require review.
- Exception for this repair only: the owner explicitly authorized stopping the queue/current work and resuming it after repair. The interrupted attempt of `mp-v231-rc1-acceptance-20261208` is retained in quarantine and `case_attempts_v33`; a digest-pinned one-shot `owner_resumes_v33` token authorizes its single replacement attempt. Preserve all completed cases. This is not permission for blind retries of older failed Hedge experiments.
- See `operator-v3.3/docs/routing-acceptance-20261208.md` and native control `routing-v33-native-20261208`. Current native acceptance was resource-serialized; do not claim a new 50% speedup or a full-year completed Hedge sample from a broker stop-out control.

## Submission
Repository naderimehrdad/Fx_MT5_Operator, branch operator-v3-new-server.
Create operator-v3/requests/<unique-id>.json; read operator-v3/results/<unique-id>.json. Never overwrite an existing job.
Example:
```json
{"mode":"batch","cases":[{"mode":"backtest","broker":"alpari","expert":"XAUUSD_MomentumProfit_v2_30_RC2","set_file":"MP230_RC2_LOT003.set","commit":"de1c16ea6a1afd664e7e6148be16d1ac57e8558e","symbol":"XAUUSD_i","period":"M15","from_date":"2026.11.25","to_date":"2026.11.28"}]}
```
One to 32 cases; retain_permanent=true on a case requests permanent archive. Commit must exist in central repository; dates YYYY.MM.DD, end is MT5 end boundary. Ordinary unprofiled cases use USD 2000 and leverage 100; reject unsupported requested overrides rather than silently substitute. Explicitly approved immutable project profiles may define their own supported settings, which must be audited against that profile. Verify actual source layout, SET and policy before submitting. Only run Model 4 under current main execution-policy.json. Strict full real ticks and no fallback remain the default. Its exactly qualified annual research windows retain the approved minimum 98% native quality and explicit generated-minute caps; report both observed native quality and fallback. Never broaden those windows or bypass the native audit.

## Lifecycle
Request committed -> SQLite running -> native MT5 result -> audit -> Drive checksum/size verification -> GitHub result readback -> local cleanup. Distinguish each stage. Missing result is not proof of running. Results include per-case status, audit, metrics and drive_id; state completed alone does not establish archive success. Check archive_error separately. Do not report unverified performance. Failed runs are not successful even if archived. Do not retry native execution solely to recover an archive.

## Storage
Successful selected reports/CSV retained 90 days; failed diagnostics 7 days; permanent cases exempt. Expiry moves only tagged V3 files in the dedicated archive folder to trash. Local cleanup follows confirmed GitHub result and Drive upload; preserve failed transfers. Raw failed logs currently withheld pending redaction. No secrets in artifacts.

## Operations
Windows interactive Administrator session, isolated portable MT5, scheduled task FxMT5-OperatorV3 at logon. No assumption of operation before login or after reboot until tested. No GitHub Actions runner in execution path. Dedicated terminal busy check is mandatory; never touch live MT5. Remote Desktop Commander only for maintenance. No ad hoc alternative execution without explicit owner approval.

## Evidence
Report job ID, immutable strategy and engine commits, exact parameters, audit, history status, metrics and archive ID. Preserve project documentation governance and strict real-tick requirements. V3.1 multi-case acceptance is proven; updating repository does not install personal skill automatically.

## Historical V3.2 operations
Use the unchanged queue on WIN-P7MA35DRF6Q. Runtime source is `operator-v3.2/v32`; the initial V3.2.0 acceptance used `a5cb15be1e4bb67375893c7b155b39852bdcb02f`. The runtime observed on 2026-12-08 is V3.2.1, manifest commit `ad48642e614fc04c2b45cfefe501c601149744c6`, local variant suffix `-skip-unexec`. The existing logon task/controller/data root and jobs ledger are preserved. Start-Worker.ps1 selects the release and data root, decrypting only the existing local credential. Release file hashes must pass its manifest check before polling.

Two native terminals run under FxMT5TestA and FxMT5TestB, distinct Windows profiles, portable roots `C:\\FxMT5Tester\\Slots\\slot1\\Terminal` / `slot2\\Terminal`, and local agent ports 3200/3210. Profile separation prevents unchanged FILE_COMMON ownership collisions. Native users are not administrators; test-slot ACLs and administrator-bound DPAPI credential files protect their scope. No GitHub token is inherited by native terminals. Internal MCP is disabled only in test copies. Do not access or modify the real-account terminal or MPSignalGateway.

Choose a maximum of two slots only when CPU count is at least two and both available physical RAM and commit headroom are at least 3000 MiB. Otherwise choose one. The measured annual pair reached approximately 374 MiB minimum available RAM; resource-dependent admission is mandatory. A batch of 32 cases does not imply 32 parallel agents.

Use one controller per queue and active host. It holds worker.lock; SQLite immediate transactions and conditional case claims plus per-terminal OS locks prevent local duplicate dispatch. Finished/computed cases are durably recorded before external archive I/O. Restart archives/publishes computed or partially finished receipts without replaying native execution. A claimed interrupted case needs evidence review and a fresh ID for a deliberate rerun. Keep original results and ledger rows. Recover upload/publication instead of rerunning successful native cases.

Results retain prior fields, with additive operator_version, slot, policy_commit, agent_port and phase/batch telemetry. Source/SET/dependency/compiler hashes control caches; absolute compile paths keep binary caches safe between profiles. Read compact JSON first and only retrieve needed detailed archives.

Accepted warm annual pair `perf-v32-profile-pair-20261206a` on staging operator-v3.2-perf reproduced all 634 trade records, all metrics, 112 inputs and 100% native quality. Complete supervised wall 268.523 s versus old adapter sum 548.860 s establishes at least 51.08% full-batch reduction; old full publication wall was not separately instrumented. `perf-v32-history2025-20261206a` passed at 99% with 580/351995 fallback minutes, exactly the pre-existing annual research limit. This neither relaxes strict unqualified windows nor establishes 100% pure real-tick coverage for 2025.

Native production verification is `v32-production-acceptance-20261206a` on the active branch. Inspect its audit, archive, engine_commit and publication before claiming the cutover complete. Preserve history and failed concurrency evidence. See operator-v3.2/docs/PERFORMANCE_EVIDENCE.md and validation-evidence.json. Startup before login / after reboot or logoff remains unproven.

## Slot2 data repair acceptance — 2026-12-08
Slot2 2025 is native-validated after rebuilding complete matching demo-broker terminal and tester stores. Four fresh serial cases passed: two initial 2025 controls, one 2026 control, one 2025 return control. All 127 inputs matched. Each 2025 result matched every metric of the accepted Slot1 reference, with 99% native quality and the pre-existing 580/351995 fallback allowance. 2026 had 100% native quality and no fallback. The return control restored no monthly files, confirming retention through this year switch.

Both slots are configured and the production task resumed. This repair did not establish current parallel execution: resource admission selected one slot. Final available memory was about 2309 MiB, below the unchanged 3000 MiB physical/commit threshold. Configured capacity, data health and actual concurrent execution must be reported separately. Do not reinterpret a resource-serialized control as a native history failure or claim a new twofold speedup.

Accepted receipts are on branch operator-slot2-repair-20261207: slot2-repair-2025-a-20261207, slot2-repair-2026-single-20261208, slot2-repair-2025-return-20261208. The two older planned dual-case year-switch IDs remained unexecuted; do not dispatch them as blind retries. See operator-v3.2/docs/slot2-repair-accepted-20261208.md and slot2-repair-evidence-20261208.json on the active branch. Current maintenance health is C:\\FxMT5Tester\\OperatorV3\\slot-health.json. Preserve older failed-attempt records; they are historical and superseded by this serial data-health acceptance.

## Legacy contract (historical only; not an active execution path)
# Operator contract — v1.2.0

## Queue submission
Repository `naderimehrdad/Fx_MT5_Operator`, file `test-plans/queue.json`, `schema_version: 1`, `plans` array. Each plan requires a unique `id`, `enabled`, `mode: backtest`, `expert`, `set_file`, `symbol`, `period`, `from_date`, `to_date`. Dates use `YYYY.MM.DD`. Confirm fields against the live workflow before submitting; workflow capabilities may change.

The queue scheduler is a dispatch mechanism; success only means the request was submitted. Backtest success requires the downstream MT5 Operator run and its verified audit. A completed plan is not automatically evidence of successful Google Drive delivery.

## Lifecycle
`REQUESTED -> QUEUED -> DISPATCHED -> MT5_EXECUTED -> AUDIT_VERIFIED -> ARCHIVED_LOCAL -> UPLOAD_CONFIRMED`.
If Drive is unreachable, retain `ARCHIVED_LOCAL / UPLOAD_PENDING`. Do not confuse it with `MT5_FAILED`. A run may have multiple upload attempts but only one backtest execution.

## Recovery
Workflow `mt5-upload-recovery.yml` accepts optional `run_id`. Supplying the original run ID targets that archive; omitting it may retry a limited number of pending ZIPs. Verify actual log markers `RECOVERY_ARCHIVE`, `DRIVE_UPLOAD_SUCCESS`, `RECOVERY_UPLOAD_CONFIRMED`, `UPLOAD_QUEUE_EMPTY`. Never infer upload success from green workflow status alone. Keep credentials, token files and account IDs out of logs and shared artifacts.

## Evidence / report
Record exact GitHub run URL, archive filename and Drive file ID. Read `audit.json`, `metrics.json`, and tester outputs. Verify requested lot size against effective inputs, not filename. Report only observed values; do not infer risk or P&L from recovery logs. Treat audit as evidence of matching settings, not proof of live-trading suitability.

## Permissions
GitHub and Drive connector availability differs across chats. If dispatch cannot be invoked directly, committing an enabled plan to the event-driven queue is the supported path when confirmed by the current workflow. Do not invent a workflow dispatch action. Never change or rerun a test solely to recover its ZIP.

## History preflight / real ticks
For real-tick requests (`tick_model: 4`), preserve the requested model. The runner writes `history-preflight.json` with symbol, range, effective model and MT5 tester journal classification. `TESTER_REQUIRED` is not proof of historical coverage; `HISTORY_UNAVAILABLE` is a hard failure. Inspect `tester-history.json` and the original tester journal. Classify missing broker history vs network/synchronization failure only if the log proves which. The isolated terminal must be used for any remediation; never manipulate a live MT5 instance. Do not claim an automatic tick-history download was completed without a verified journal record.

If the MT5 execution fails due to history, keep its ZIP as failure evidence. Do not mark the queue plan completed or report trading performance. A successful Google Drive upload of diagnostic artifacts is not an audited backtest.

## Interactive runner and queue chaining (v1.2)
- Operator runs on the Windows Server 2012 R2 self-hosted runner with an interactive Administrator session. MT5 tester failed in service Session 0 (exit 10053) and passed in interactive Session 2; inspect the actual job session and logs when diagnosing regressions. The runner must remain active; reboot/logoff recovery is not yet proven.
- `mt5-operator.yml` currently has an end-of-job step `Immediately dispatch next queue plan` which requests `workflow_dispatch` on `mt5-queue.yml`; the queue workflow also retains a 15-minute cron fallback. This replaces reliance on nested `workflow_run` chains. A run started before the relevant workflow commit may not contain the new step; verify run revision and `QUEUE_NEXT_TRIGGERED_IMMEDIATELY` in the original log.
- Queue dispatch and backtest completion are separate GitHub Actions runs. Check `QUEUE_DISPATCHED=<plan-id>` in the scheduler and `QUEUE_COMPLETED=<plan-id>` plus `audit.verified=true` in the backtest before claiming success. Archive upload needs separate `DRIVE_UPLOAD_SUCCESS` evidence.
- Dispatch may be triggered by push, cron, manual request and direct chaining. The current queue uses a local completed ledger, blocked IDs and attempt counts, plus GitHub concurrency for the scheduler; these are not an atomic per-plan lock. Detect duplicate plan IDs/runs, avoid simultaneous dispatch and propose a durable claim/lock before describing the queue as race-free.
- A plan with three attempts is `FAILED_MAX_RETRIES`; blocked real-tick plans are `HISTORY_BLOCKED`. Diagnose using the original logs and audit before retry/reset. Never turn a green GitHub workflow into an inferred MT5 success.
- Before adding a new EA version from another development chat, inspect the live workflow's supported expert layout, module paths and SET file. Adding a plan alone does not guarantee the EA compiles.


## V3.1 performance protocol (historical)
- Queue and request schema unchanged. Group cases sharing source commit in one batch where practical. Source/SET/tree cache keyed by immutable commit; EX5 cache keyed by source/dependency/compiler fingerprints, with digest verification and bounded eviction. Cache misses and monthly instrumentation may require compilation.
- Results include telemetry.source_hits, source_misses, tree_hits, prepare_sec, ex5_hit, build_sec, total_sec. Adapter total excludes final batch upload/publication. Never extrapolate short-window speedup to annual tests without measurement.
- Drive archives grouped by retention class (90 days, 7 days, permanent); cases may share drive_id, with archive_member identifying the case folder. Fetch archive once only when detailed evidence needed. Confirm audit and upload before cleanup.
- V3.1 used one execution slot; V3.2 active capacity is governed by the section above. Interrupted jobs require new unique ID and review of prior evidence, not blind retry. Startup after reboot not yet validated.
- Acceptance evidence: https://github.com/naderimehrdad/Fx_MT5_Operator/blob/operator-v3-new-server/operator-v3/results/v31-cache-acceptance-retry-20261204.json

## Initial server and queue cutover (historical V3.1) — 2026-12-06
The active execution host is WIN-P7MA35DRF6Q. New requests and results use branch operator-v3-new-server, with unchanged operator-v3/requests and operator-v3/results paths and schemas. operator-v2-local is historical. The new branch retains completed historical requests/results from the cutover snapshot; no pending request was observed. Never submit the same experiment to both branches. Do not change the previous host as part of normal operation.

The local worker is C:\\FxMT5Tester\\OperatorV3\\worker.py; terminal is C:\\FxMT5Tester\\Terminal\\terminal64.exe. Start-Worker.ps1 selects FX_OPERATOR_QUEUE_BRANCH=operator-v3-new-server and decrypts the local GitHub credential. Scheduled task FxMT5-OperatorV3 runs at interactive Administrator logon, with one execution slot. Full reboot/logoff recovery remains unverified; no automatic login is configured. The separate Program Files terminal and MPSignalGateway are outside the tester's scope.

Native acceptance new-server-acceptance-20261206a executed the pinned v2.1 reference twice (cold and warm cache), with 100% real ticks, 106/106 input matches, identical prior reference metrics, verified grouped Drive upload, GitHub result readback and local cleanup. This does not establish annual history coverage or validate a later strategy version. Original result UTC is eight hours fast because of the host's unsynchronized clock at execution; keep that original immutable and consult docs/new-server-migration-20261206.md for chronology.
