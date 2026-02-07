# 20260206-2117-readme-run-guide Add Practical Single-Simulation User Guide To README
## Owner + Lease
- owner_session: codex/codex/2026-02-06 21:17 EST
- lease_expires: 2026-02-06 22:17 EST

## Goal / Acceptance Criteria
- Add a practical user-guide section to `README.md` describing how to run one simulation.
- Steps must be actionable for a user (environment, commands, what to expect, common pitfalls).
- Keep instructions consistent with actual repository scripts.

## Constraints / Non-goals
- Non-goal: changing simulation code.
- Non-goal: asserting runtime/performance claims without direct evidence.
- Keep scope to documentation in `README.md`.

## Repo Touchpoints (files/dirs likely involved)
- `README.md`
- `Sp_01_relax_over_100/Runner.m`
- `Sp_01_relax_over_100/looper_IFM_v43*.m`

## Plan (5–10 bullets max)
- Inspect run scripts to confirm practical execution steps and file-output behavior.
- Draft a concise “Run One Simulation” section with MATLAB and Octave-style invocation guidance where applicable.
- Include prerequisites, exact commands, expected side effects, and minimal troubleshooting.
- Patch `README.md` and verify formatting/readability.
- Update task logs, index status, and INBOX completion message.

## Work Log (append-only, timestamped)
- [2026-02-06 21:17 EST] Task initialized, claimed, and plan recorded before documentation edits.
- [2026-02-06 21:17 EST] Command: `date`, `git rev-parse --abbrev-ref HEAD`, and `tail -n 20 .context/INBOX.md`. Result: branch `main`; INBOX checked at task start.
- [2026-02-06 21:18 EST] Command: inspected `Runner.m` and looper scripts using `sed`/`rg` to extract run chain, required intermediate files, and output-save behavior. Result: confirmed practical run flow and generated `.mat` artifacts.
- [2026-02-06 21:18 EST] Change: updated `README.md` with a new practical section `User Guide: Run One Simulation (Practical)` including exact run commands, expected outputs, post-run check, troubleshooting, and optional smoke-test guidance.
- [2026-02-06 21:19 EST] Command: `sed -n '1,260p' README.md`. Result: verified section rendered correctly and content matches script behavior.
- [2026-02-06 21:19 EST] Change: updated `.context/TASK_INDEX.md` status to `done` with refreshed timestamp.
- [2026-02-06 21:19 EST] Command: `tail -n 20 .context/INBOX.md` then appended completion message. Result: INBOX checked at end and completion note posted.

## Messages (for other agents)
- [2026-02-06 21:17 EST] Claimed task for README user-guide update.

## Handoff (authoritative; 10–20 lines max)
- Task objective completed.
- `README.md` now includes a practical single-simulation user guide.
- Added user-facing steps:
- Prerequisites and working-directory requirement.
- MATLAB and `matlab -batch` execution commands.
- Exact `Runner.m` call chain for `Sp_01_relax_over_100`.
- Concrete expected output files (`u_<it>.mat`, `it.mat`, `theta_c_vec.mat`, etc.).
- Minimal post-run MATLAB plotting snippet.
- Troubleshooting for missing `.mat` files and phase-order issues.
- Optional smoke-test guidance by reducing `n_steps` in `hs01/hs02`.
- No solver code changed; documentation-only update.
