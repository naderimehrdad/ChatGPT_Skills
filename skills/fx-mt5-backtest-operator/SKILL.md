---
name: fx-mt5-backtest-operator
description: Submit and audit shared Windows MT5 backtests via the Fx_MT5_Operator V3 GitHub batch queue, retrieve compact verified results and Drive archives.
---
# Fx MT5 Backtest Operator — v3.0.0 (candidate)

Use the shared V3 operator for all EA-development projects. Do not construct per-experiment remote scripts or use GitHub Actions for execution. Remote Desktop Commander is reserved for infrastructure diagnostics and repair.

## Protocol
Repository `naderimehrdad/Fx_MT5_Operator`, branch `operator-v2-local`.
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
This revision is a candidate until native multi-case audit, archive and local cleanup have been verified. Do not assume the personal installed Skill has been updated merely because this repository changed.
