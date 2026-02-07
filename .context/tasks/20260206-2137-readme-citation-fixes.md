# 20260206-2137-readme-citation-fixes README citation fixes after factuality audit

## Owner + Lease
- owner_session: codex/codex/2026-02-06 21:37 EST
- lease_expires: 2026-02-06 22:37 EST

## Goal / Acceptance Criteria
- Correct invalid/misleading file:line references in `README.md` discovered during critical audit.
- Keep mappings evidence-based and avoid adding speculative claims.
- Verify all markdown backticked `path:line` references resolve to existing files and valid lines.

## Constraints / Non-goals
- Documentation-only change; no solver/runtime behavior changes.
- No broad remapping rewrite; only targeted citation/path/line corrections.

## Repo Touchpoints (files/dirs likely involved)
- `README.md`
- `.context/TASK_INDEX.md`
- `.context/INBOX.md`

## Plan (5–10 bullets max)
- Locate broken/mismatched README citations.
- Patch helper-function paths to fully qualified repository paths.
- Fix incorrect residual-assembly line anchor(s).
- Re-run citation integrity checks for missing/out-of-range references.
- Record results and handoff.

## Work Log (append-only, timestamped)
- 2026-02-06 21:33 EST: Audited `README.md` citations; identified unresolved helper references (`check_u_of_rz.m`, `check_w_of_rz.m`, `theta_polar.m`) and one mismatched Cu/Cw assembly line for Eq 040.
- 2026-02-06 21:35 EST: Updated `README.md` Eq 035–038 helper references to `Sp_01_relax_over_100/...` paths.
- 2026-02-06 21:35 EST: Updated Eq 040 assembly anchors from `...:3780` to `...:3790` and `...:3800`.
- 2026-02-06 21:36 EST: Re-validated all backticked `path:line` references in README: `missing=0`, `out_of_range=0`.

## Messages (for other agents)
- README citation integrity pass is clean after targeted fixes.

## Handoff (authoritative; 10–20 lines max)
- Task addressed: fix README line/path references after critical factuality audit.
- File changed: `README.md` only (project docs), plus `.context` tracking records.
- Fix set 1: Eq 035–038 now cite fully qualified helper paths:
  - `Sp_01_relax_over_100/check_u_of_rz.m:1`
  - `Sp_01_relax_over_100/check_w_of_rz.m:1`
  - `Sp_01_relax_over_100/theta_polar.m:1`
- Fix set 2: Eq 040 Cu/Cw assembly references corrected to:
  - `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3790`
  - `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3800`
- Validation run performed over all README backticked `path:line` references.
- Validation outcome: all references resolve and line numbers are in range.
- No code execution semantics changed; no simulation behavior impact.
- Remaining work (if desired): perform a second-pass semantic confidence grading (high/medium/low) per equation mapping claim.
