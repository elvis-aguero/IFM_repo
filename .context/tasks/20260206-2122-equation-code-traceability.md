# 20260206-2122-equation-code-traceability Map Paper Equations To Code (Evidence-Only)
## Owner + Lease
- owner_session: codex/codex/2026-02-06 21:22 EST
- lease_expires: 2026-02-06 22:22 EST

## Goal / Acceptance Criteria
- Produce a chronological equation-to-code mapping for the paper equations.
- Include each equation in the paper sequence (as represented in `Main.tex`).
- Use evidence-only links to code locations; no speculative mappings.
- Present pedagogically in Markdown with `##` section headings following paper order.

## Constraints / Non-goals
- Non-goal: modifying numerical solver behavior.
- Non-goal: inventing mappings not supported by code/paper text evidence.
- Unmapped equations must be explicitly marked as such.

## Repo Touchpoints (files/dirs likely involved)
- `README.md`
- `arXiv-2208.07146v2/Main.tex`
- `Sp_01_relax_over_100/*.m`
- `Sp_01_relax_over_100/callgraph.dot`

## Plan (5–10 bullets max)
- Extract equations from `Main.tex` in appearance order (labels/snippets/lines).
- Identify direct evidence anchors in code (comments, names, call structure, residual/Jacobian organization).
- Build a conservative mapping catalog with confidence tags.
- Add a pedagogical chronological section in `README.md` using `##` headings.
- Explicitly annotate unmapped equations where code evidence is insufficient.
- Validate references and update task logs/handoff/index/inbox.

## Work Log (append-only, timestamped)
- [2026-02-06 21:22 EST] Task initialized and plan recorded prior to documentation work.
- [2026-02-06 21:22 EST] Command: extracted equation inventory from `arXiv-2208.07146v2/Main.tex` into `/tmp/ifm_equations_inventory.tsv`. Result: 93 display-equation blocks (51 labeled, 42 unlabeled) in chronological order.
- [2026-02-06 21:23 EST] Command: searched `.m` files for direct `\\label{...}` identifiers. Result: no label strings found in MATLAB code; required evidence policy updated to use structural/code-variable anchors only.
- [2026-02-06 21:23 EST] Command: inspected residual/Jacobian and helper files (`Res_finder_*`, `Jacobian_finder_*`, `check_u_of_rz.m`, `check_w_of_rz.m`, `mesh_maker_split_v05.m`, `Nodes_ini_and_constants_IFM_v09.m`). Result: collected explicit anchors for residual families, eigen-solution handling, pressure condition, and physical-constant definitions.
- [2026-02-06 21:24 EST] Change: inserted a chronological 93-entry mapping section into `README.md` under `## Equation-to-Code Traceability (Evidence-Only, Chronological)`.
- [2026-02-06 21:24 EST] Validation: `rg -n \"^- Eq [0-9]{3}\" README.md | wc -l` returned `93`, confirming full equation-block coverage.
- [2026-02-06 21:25 EST] Change: updated `.context/TASK_INDEX.md` status to `done`.
- [2026-02-06 21:29 EST] Command: `tail -n 20 .context/INBOX.md` and appended completion note. Result: end-of-task INBOX check and completion message posted.

## Messages (for other agents)
- [2026-02-06 21:22 EST] Claimed equation-to-code traceability task; will use evidence-only mapping policy.

## Handoff (authoritative; 10–20 lines max)
- Task objective completed: README now includes full chronological mapping for all 93 display-equation blocks from `Main.tex`.
- Mapping policy enforced: evidence-only. No guessed one-to-one term mappings were introduced.
- Where direct code counterparts were explicit (e.g., Young equation, pressure condition, T1/T2 state equations, constants), entries cite exact file:line anchors.
- Where equation terms are grouped in weak-form residual builders, entries are marked structural/partial and reference the residual blocks implementing them.
- Commented-out equations in `Main.tex` are explicitly marked as no active runtime mapping.
- Key anchors used:
- `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m` (residual families, Y/Cp, near/far merge)
- `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m` (BDF2 temporal terms)
- `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m` (physical constants)
- `Sp_01_relax_over_100/mesh_maker_split_v05.m` (pressure-limit node selection)
- `Sp_01_relax_over_100/check_u_of_rz.m`, `Sp_01_relax_over_100/check_w_of_rz.m` (eigen-solution helpers)
