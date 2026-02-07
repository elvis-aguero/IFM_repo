# IFM Repository (MATLAB FEM for Interface Formation Model)

This repository contains MATLAB code and manuscript sources for finite-element simulations of dynamic wetting/spreading using an interface-formation model (IFM).

## Confirmed Repository Contents

- `arXiv-2208.07146v2/`: paper sources. The main manuscript file is `arXiv-2208.07146v2/Main.tex`.
- `Sp_01_relax_over_100/`: simulation case directory (152 MATLAB `.m` files) including `Sp_01_relax_over_100/callgraph.dot`.
- `Sp_02_relax_0/`: simulation case directory (153 MATLAB `.m` files).

## Confirmed Run Entrypoints

Both case folders use `Runner.m` as an orchestration script:

- `Sp_01_relax_over_100/Runner.m:5` to `Sp_01_relax_over_100/Runner.m:9` runs:
  - `Nodes_ini_and_constants_IFM_v09`
  - `mesh_maker_split_v05`
  - `looper_IFM_v43`
  - `looper_IFM_v43_hs01`
  - `looper_IFM_v43_hs02`
- `Sp_02_relax_0/Runner.m:5` to `Sp_02_relax_0/Runner.m:11` runs the same sequence plus `looper_IFM_v43_hs03` and `looper_IFM_v43_hs04`.

For normal usage: enter the case folder and run `Runner`.

## User Guide: Run One Simulation (Practical)

This is the most direct way to run one full simulation in the `Sp_01_relax_over_100` case.

### 1) Prerequisites

- MATLAB installed (the repository provides MATLAB `.m` scripts).
- Write access to the case folder (the run writes many `.mat` files).
- Run from inside the case directory (scripts use relative `load('...')` and `save('...')` calls).

### 2) Run the simulation

From MATLAB:

```matlab
cd('/path/to/IFM_repo/Sp_01_relax_over_100');
Runner
```

From shell (non-interactive MATLAB run):

```bash
matlab -batch "cd('/path/to/IFM_repo/Sp_01_relax_over_100'); Runner"
```

### 3) What `Runner` does

`Runner.m` calls five scripts with distinct roles. For `Sp_01_relax_over_100`, this is what each one does in practice:

1. `Nodes_ini_and_constants_IFM_v09`: builds the simulation setup state and writes it to many `.mat` files. It defines dimensional constants and initial configuration (`Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:5`, `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:25`), IFM coefficients (`Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:68`), dimensionless groups (`Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:140`), and initial spine/node geometry seeds (`Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:215`, `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:447`).
2. `mesh_maker_split_v05`: converts those setup quantities into FEM-ready indexing and integration data. It computes near/far sizes (`Sp_01_relax_over_100/mesh_maker_split_v05.m:30`, `Sp_01_relax_over_100/mesh_maker_split_v05.m:33`), constructs element-to-node/connectivity maps (`Sp_01_relax_over_100/mesh_maker_split_v05.m:72`, `Sp_01_relax_over_100/mesh_maker_split_v05.m:265`), creates boundary and residual index sets (`Sp_01_relax_over_100/mesh_maker_split_v05.m:617`, `Sp_01_relax_over_100/mesh_maker_split_v05.m:1352`), and stores pressure-limit/contact-line node identifiers (`Sp_01_relax_over_100/mesh_maker_split_v05.m:1552`, `Sp_01_relax_over_100/mesh_maker_split_v05.m:1554`).
3. `looper_IFM_v43`: performs the startup phase (one implicit-Euler step) and initializes history/state files. It sets startup time-step controls (`Sp_01_relax_over_100/looper_IFM_v43.m:8`, `Sp_01_relax_over_100/looper_IFM_v43.m:23`), initializes unknown fields (`Sp_01_relax_over_100/looper_IFM_v43.m:304`, `Sp_01_relax_over_100/looper_IFM_v43.m:367`), solves nonlinear systems via residual/Jacobian assembly (`Sp_01_relax_over_100/looper_IFM_v43.m:578`, `Sp_01_relax_over_100/looper_IFM_v43.m:772`), writes per-step outputs (`Sp_01_relax_over_100/looper_IFM_v43.m:1559`, `Sp_01_relax_over_100/looper_IFM_v43.m:1576`), and finalizes a startup `delta_t` check (`Sp_01_relax_over_100/looper_IFM_v43.m:1701`, `Sp_01_relax_over_100/looper_IFM_v43.m:1705`).
4. `looper_IFM_v43_hs01`: continues the run with variable-step BDF2 and moderate angle-change limits (max/min set at `1°` and `0.1°` in radians; `Sp_01_relax_over_100/looper_IFM_v43_hs01.m:14`, `Sp_01_relax_over_100/looper_IFM_v43_hs01.m:16`). It reloads restart history (`Sp_01_relax_over_100/looper_IFM_v43_hs01.m:10`, `Sp_01_relax_over_100/looper_IFM_v43_hs01.m:11`), adapts `delta_t` and BDF2 coefficients (`Sp_01_relax_over_100/looper_IFM_v43_hs01.m:542`, `Sp_01_relax_over_100/looper_IFM_v43_hs01.m:553`), solves with BDF2 residual/Jacobian (`Sp_01_relax_over_100/looper_IFM_v43_hs01.m:605`, `Sp_01_relax_over_100/looper_IFM_v43_hs01.m:805`), and saves updated histories (`Sp_01_relax_over_100/looper_IFM_v43_hs01.m:1588`, `Sp_01_relax_over_100/looper_IFM_v43_hs01.m:1617`).
5. `looper_IFM_v43_hs02`: same solver structure as `hs01`, but with tighter angle-change limits for a stricter phase (max/min set at `0.2°` and `0.02°`; `Sp_01_relax_over_100/looper_IFM_v43_hs02.m:14`, `Sp_01_relax_over_100/looper_IFM_v43_hs02.m:16`). It uses the same BDF2 residual/Jacobian path (`Sp_01_relax_over_100/looper_IFM_v43_hs02.m:605`, `Sp_01_relax_over_100/looper_IFM_v43_hs02.m:805`) and writes the same core output vectors/files (`Sp_01_relax_over_100/looper_IFM_v43_hs02.m:1588`, `Sp_01_relax_over_100/looper_IFM_v43_hs02.m:1617`).

### 4) What files you should expect after a run

The loopers save time-step data in the case folder, including:

- State snapshots: `u_<it>.mat`, `w_<it>.mat`, `p_<it>.mat`, `lambda2_<it>.mat`, surface variables, `theta_c_<it>.mat`, `A_<it>.mat`
- Progress/index files: `it.mat`, `time_vec.mat`
- Summary vectors: `theta_c_vec.mat`, `theta_m_vec.mat`, `U_cl_vec.mat`

### 5) Quick post-run check (MATLAB)

```matlab
load('time_vec.mat');
load('theta_c_vec.mat');
load('U_cl_vec.mat');
figure; plot(time_vec(1:numel(theta_c_vec)), theta_c_vec); title('theta_c vs time');
figure; plot(time_vec(1:numel(U_cl_vec)), U_cl_vec); title('U_cl vs time');
```

### 6) Practical troubleshooting

- Error like `Unable to find file 'it.mat'` when running `looper_IFM_v43_hs01`/`hs02`:
  - Cause: those phases expect files created by earlier phases.
  - Fix: run `Runner` (full chain), not `hs01`/`hs02` directly.
- Error like `Unable to find file '<name>.mat'` at startup:
  - Cause: wrong working directory.
  - Fix: `cd` into the selected case folder first, then run `Runner`.
- Mixed old/new results:
  - Cause: outputs are written in-place.
  - Fix: run in a clean copy of the case folder, or archive/delete prior output files before rerunning.

### 7) Optional: shorter smoke-test run

If you only want a quick pipeline check, reduce time-step counts in:

- `looper_IFM_v43_hs01.m` (`n_steps = 499` by default)
- `looper_IFM_v43_hs02.m` (`n_steps = 499` by default)

Keep this as a local temporary change if your goal is only to validate execution.

## Confirmed Architecture Signals (from `Sp_01_relax_over_100/callgraph.dot`)

- Graph size:
  - 152 nodes (matches the 152 `.m` files in `Sp_01_relax_over_100`)
  - 402 call edges
- High fan-out functions include:
  - `Jacobian_finder_BDF2_A_v43.m`
  - `Jacobian_finder_Euler_A_v43.m`
  - `Jacobian_finder_Euler_A_v42.m`
  - `Jacobian_finder_BDF2_A_v42.m`
- Most reused callee utilities include:
  - `check_u_of_rz.m`
  - `check_w_of_rz.m`
  - `theta_polar.m`
  - `nodes_relocator_split_v02.m`
- Some files are isolated in this graph (no incoming/outgoing edges in the `.dot`), including plotting/animation scripts and `Runner.m`. This likely means the graph does not fully model script-level orchestration.

## Confirmed Modeling/Method Intent (from `arXiv-2208.07146v2/Main.tex`)

The manuscript describes:

- 2D droplet spreading with dynamic contact angle solved as part of the solution.
- ALE formulation.
- Near-field/far-field split-domain strategy.
- Eigensolution handling for obtuse contact angles (with amplitude `A`, switched off with `A \equiv 0` for acute angles).
- FEM weak formulation with spine-based meshing and V6P3 Taylor-Hood triangular elements.
- Time stepping with implicit Euler for initialization and variable-step BDF2 thereafter.

## What Is Understood (Evidence-Based)

- The repository is centered on MATLAB FEM simulations plus manuscript artifacts.
- The two case folders are close siblings with different scenario setup/loop coverage.
- Core numerics appear organized around:
  - residual builders (`Res_finder_*`)
  - Jacobian builders (`Jacobian_finder_*`)
  - geometry/mesh relocation utilities (`nodes_relocator_split_v02.m`, coordinate helpers)
- The paper and code naming are consistent around split-domain/eigensolution/BDF2 themes.

## What Is Not Yet Understood (No Guessing)

- Exact semantic meaning of all version suffixes (`v42`, `v43`) and loop phases (`hs01`...`hs04`).
- Which case folder corresponds exactly to each published figure/result set.
- Full one-to-one mapping between every residual/Jacobian term in the paper appendix and each MATLAB function/variable block.
- Whether `callgraph.dot` is manually maintained or auto-generated and from which tool settings.

## Equation-to-Code Traceability (Evidence-Only, Chronological)

Policy used here: if an equation is not explicitly traceable to a unique code line, it is marked as partial/structural mapping rather than guessed.

## 1) Problem Formulation Equations (Eq 001–029)

- Eq 001 `eqn:momentum` (Main.tex:89): mapped to bulk momentum/continuity residual blocks `Mr*`, `Mz*`, `C*` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:535`; solved in Newton loops at `Sp_01_relax_over_100/looper_IFM_v43.m:578` and `Sp_01_relax_over_100/looper_IFM_v43.m:772` (structural mapping).
- Eq 002 `(unlabeled)` (Main.tex:112): mapped to bulk momentum/continuity residual blocks `Mr*`, `Mz*`, `C*` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:535`; solved in Newton loops at `Sp_01_relax_over_100/looper_IFM_v43.m:578` and `Sp_01_relax_over_100/looper_IFM_v43.m:772` (structural mapping).
- Eq 003 `eqn:stress_tensor` (Main.tex:116): mapped to bulk momentum/continuity residual blocks `Mr*`, `Mz*`, `C*` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:535`; solved in Newton loops at `Sp_01_relax_over_100/looper_IFM_v43.m:578` and `Sp_01_relax_over_100/looper_IFM_v43.m:772` (structural mapping).
- Eq 004 `(unlabeled)` (Main.tex:126): free-surface dynamic BC terms contribute through free-surface residual/momentum boundary assembly (`S1_near`, `Mr_near`, `Mz_near`) at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1120`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1104` (structural mapping).
- Eq 005 `(unlabeled)` (Main.tex:152): free-surface dynamic BC terms contribute through free-surface residual/momentum boundary assembly (`S1_near`, `Mr_near`, `Mz_near`) at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1120`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1104` (structural mapping).
- Eq 006 `eqn:KBC_first` (Main.tex:156): mapped to kinematic free-surface residual `K_near` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:85` and updates around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1320`.
- Eq 007 `eqn:DBC1_1` (Main.tex:168): vector DBC form mapped through free-surface stress residual `S1_near` and coupled momentum boundary terms at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1120` and `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1104` (structural mapping).
- Eq 008 `eqn:SC1` (Main.tex:197): mapped to free-surface slip residual family `S1_*` (same code block as free-surface stress/slip assembly) at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1120` and far-field merge at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3729` (partial: terms combined in residual form).
- Eq 009 `eqn:MEC1` (Main.tex:215): mapped to free-surface mass-exchange residual `E1_*` (`E1_near`, `E1_far`) at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1126`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3746`; BDF2 time history uses `rhos1_minus1/2` at `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m:1368`.
- Eq 010 `eqn:TDC1` (Main.tex:231): mapped directly to equation-of-state residual `T1`: `T1_near(ii) = sigma1(ii) + Cg*(rhos1(ii)-1)` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1525`.
- Eq 011 `eqn:DTC1` (Main.tex:241): mapped to free-surface transport residual `D1_*` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1138`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1371`, and vector assembly `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3763`; BDF2 uses `rhos1_minus1/2` at `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m:1368`.
- Eq 012 `eqn:initial_rhos1` (Main.tex:263): initial free-surface density mapped to startup initialization `rhos1 = Dg*ones(...)` in `Sp_01_relax_over_100/looper_IFM_v43.m:367` after constants setup in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:160`.
- Eq 013 `eqn:IC2` (Main.tex:275): mapped to liquid-solid impermeability residual `I_*` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:80`, updates near `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1970`, assembled at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3665`.
- Eq 014 `eqn:GNSC` (Main.tex:279): generalized Navier-slip on S2 is implemented within `S2_*` residual assembly at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:79`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1723` (partial: combined weak-form terms).
- Eq 015 `eqn:SC2` (Main.tex:313): mapped to liquid-solid slip/stress residual family `S2_*` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1723` and far-field assembly at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3652` (partial: grouped implementation).
- Eq 016 `eqn:MEC2` (Main.tex:336): mapped to liquid-solid mass-exchange residual `E2_*` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1730`, assembly at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3678`; BDF2 history in `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m:2025`.
- Eq 017 `eqn:TDC2` (Main.tex:352): mapped directly to liquid-solid equation-of-state residual `T2`: `T2_near(ii) = sigma2(ii) + Cs*(rhos2(ii)-1)` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2150`.
- Eq 018 `eqn:DTC2` (Main.tex:362): mapped to liquid-solid transport residual `D2_*` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1742`, assembled at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3691`; BDF2 history in `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m:2025`.
- Eq 019 `eqn:initial_rhos2` (Main.tex:384): initial liquid-solid density mapped at startup: `sigma2(c2)=So-sigma1(c1)*cos(theta_c_ini)` then `rhos2 = ones - sigma2/Cs` in `Sp_01_relax_over_100/looper_IFM_v43.m:382` and `Sp_01_relax_over_100/looper_IFM_v43.m:385`.
- Eq 020 `eqn:IC3` (Main.tex:391): symmetry-axis conditions are handled in boundary-3 integration block (`for ee = 1:n3_el`) in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373` with `theta_a` usage at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2940` (partial structural mapping).
- Eq 021 `eqn:NTS3` (Main.tex:395): symmetry-axis conditions are handled in boundary-3 integration block (`for ee = 1:n3_el`) in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373` with `theta_a` usage at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2940` (partial structural mapping).
- Eq 022 `eqn:Young` (Main.tex:413): mapped directly to Young residual scalar `Y = sigma2(c2) + sigma1(c1)*cos(theta_c) - So` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3599`.
- Eq 023 `eqn:MBC` (Main.tex:425): contact-line mass-balance contributions appear in contact-line updates for S1/S2/E1/E2/D1/D2 at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1455`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1470`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2097` (partial grouped mapping).
- Eq 024 `(unlabeled)` (Main.tex:449): equation is commented out in `Main.tex`; no active runtime mapping used.
- Eq 025 `eqn:theta_a` (Main.tex:459): mapped to apex-angle variable `theta_a` initialization in `Sp_01_relax_over_100/looper_IFM_v43.m:359` and usage in residual boundary terms `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2940`.
- Eq 026 `eqn:ICS1` (Main.tex:463): apex free-surface side condition participates in boundary-3 terms through `theta_a`/boundary-3 integration (`n3_el`) at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373` (partial structural mapping).
- Eq 027 `(unlabeled)` (Main.tex:467): no single explicit standalone code statement found; these are absorbed into boundary residual forms in `Res_finder_*` for S1/S2 and boundary-3 integrals (partial, combined weak form).
- Eq 028 `(unlabeled)` (Main.tex:473): no single explicit standalone code statement found; these are absorbed into boundary residual forms in `Res_finder_*` for S1/S2 and boundary-3 integrals (partial, combined weak form).
- Eq 029 `eqn:sigma2_origin` (Main.tex:477): mapped to origin-side liquid-solid stress handling in boundary residual assembly; no standalone explicit scalar assignment found (implemented implicitly in `S2_*`/boundary blocks at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1723`).

## 2) ALE, Split-Domain, Weak-Form Equations (Eq 030–049)

- Eq 030 `eqn:momentum_ALE` (Main.tex:487): ALE momentum is implemented via time-discrete residual terms using `delta_t` in Euler/BDF2 residual builders: `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1` (signature includes `delta_t`) and BDF2 coefficients `a_n,a_n_minus1,a_n_minus2` in `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m:409`/`446` (structural mapping).
- Eq 031 `eqn:DTC1_ALE` (Main.tex:515): ALE free-surface density evolution is implemented in `E1`/`D1` residual blocks and BDF2 history terms `rhos1_minus1/2` at `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m:1368`.
- Eq 032 `eqn:DTC2_ALE` (Main.tex:546): ALE liquid-solid density evolution is implemented in `E2`/`D2` residual blocks with BDF2 history `rhos2_minus1/2` at `Sp_01_relax_over_100/Res_finder_BDF2_A_v43.m:2025`.
- Eq 033 `eqn:MBC_ALE` (Main.tex:579): ALE-form contact-line mass-balance is represented in contact-line residual updates using contact-line node terms (`contact_line`, `c1`, `c2`) at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1455` and `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2097` (partial grouped mapping).
- Eq 034 `eqn:u_plus_ucheck` (Main.tex:607): mapped directly by split velocity representation in A-enabled residuals using `u_bar`, `w_bar`, eigen components (`u_check`, `w_check`) and amplitude `A` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258`.
- Eq 035 `(unlabeled)` (Main.tex:611): eigensolution subsystem/wedge representation is implemented by helper functions `Sp_01_relax_over_100/check_u_of_rz.m:1`, `Sp_01_relax_over_100/check_w_of_rz.m:1`, angular handling `Sp_01_relax_over_100/theta_polar.m:1`, and `lambda_eig = pi/theta_m` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:120` (structural mapping).
- Eq 036 `(unlabeled)` (Main.tex:614): eigensolution subsystem/wedge representation is implemented by helper functions `Sp_01_relax_over_100/check_u_of_rz.m:1`, `Sp_01_relax_over_100/check_w_of_rz.m:1`, angular handling `Sp_01_relax_over_100/theta_polar.m:1`, and `lambda_eig = pi/theta_m` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:120` (structural mapping).
- Eq 037 `(unlabeled)` (Main.tex:618): eigensolution subsystem/wedge representation is implemented by helper functions `Sp_01_relax_over_100/check_u_of_rz.m:1`, `Sp_01_relax_over_100/check_w_of_rz.m:1`, angular handling `Sp_01_relax_over_100/theta_polar.m:1`, and `lambda_eig = pi/theta_m` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:120` (structural mapping).
- Eq 038 `(unlabeled)` (Main.tex:635): eigensolution subsystem/wedge representation is implemented by helper functions `Sp_01_relax_over_100/check_u_of_rz.m:1`, `Sp_01_relax_over_100/check_w_of_rz.m:1`, angular handling `Sp_01_relax_over_100/theta_polar.m:1`, and `lambda_eig = pi/theta_m` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:120` (structural mapping).
- Eq 039 `eqn:p_limit` (Main.tex:646): pressure-limit condition mapped to scalar residual `Cp = p(press_lim_node_solid)-p(press_lim_node_gas)` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3602`, with nodes defined in `Sp_01_relax_over_100/mesh_maker_split_v05.m:1552`.
- Eq 040 `(unlabeled)` (Main.tex:660): velocity compatibility across separatrix is implemented via `Cu`/`Cw` residuals in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:89`, updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2285`, and assembly at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3790` and `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3800`.
- Eq 041 `(unlabeled)` (Main.tex:664): equation is commented out in `Main.tex`; no active runtime mapping used.
- Eq 042 `(unlabeled)` (Main.tex:667): stress compatibility is enforced through near/far residual coupling at separatrix, visible in additive merge comments around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3617` and subsequent near/far merge blocks.
- Eq 043 `(unlabeled)` (Main.tex:679): equations are commented out in `Main.tex`; no active runtime mapping used.
- Eq 044 `(unlabeled)` (Main.tex:684): equations are commented out in `Main.tex`; no active runtime mapping used.
- Eq 045 `(unlabeled)` (Main.tex:690): equations are commented out in `Main.tex`; no active runtime mapping used.
- Eq 046 `(unlabeled)` (Main.tex:701): weak split form is implemented by separate near/far residual vectors (`*_near`, `*_far`) initialized at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76` and merged into one conditioned vector at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3604` onward.
- Eq 047 `eqn:Weak_Split` (Main.tex:732): weak split form is implemented by separate near/far residual vectors (`*_near`, `*_far`) initialized at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76` and merged into one conditioned vector at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3604` onward.
- Eq 048 `(unlabeled)` (Main.tex:754): weak split form is implemented by separate near/far residual vectors (`*_near`, `*_far`) initialized at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76` and merged into one conditioned vector at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3604` onward.
- Eq 049 `eqn:Weak_Split_bound` (Main.tex:779): weak split form is implemented by separate near/far residual vectors (`*_near`, `*_far`) initialized at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76` and merged into one conditioned vector at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3604` onward.

## 3) Physical-Constants Equations (Eq 050–062)

- Eq 050 `(unlabeled)` (Main.tex:856): mapped directly to `rho_dim = 1000` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:8`.
- Eq 051 `(unlabeled)` (Main.tex:859): mapped directly to `nu_dim = 1E-6` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:10`.
- Eq 052 `eqn:sigma1_e_dim` (Main.tex:863): mapped directly to `sigma_1e_dim = 72.86E-3` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:12`.
- Eq 053 `(unlabeled)` (Main.tex:871): mapped directly to `width_dim = 1E-9` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:22`.
- Eq 054 `(unlabeled)` (Main.tex:875): mapped to relaxation-time assignments `tau_s_dim = ...` and `tau_g_dim = 1E-2*...` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:120` and `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:93`.
- Eq 055 `eqn:rhos0` (Main.tex:885): mapped directly to `rhos_0_dim = rho_dim*width_dim` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:81`.
- Eq 056 `(unlabeled)` (Main.tex:892): mapped to `alpha_g_dim = width_dim/(rho_dim*nu_dim)` and `alpha_s_dim = alpha_g_dim` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:76` and `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:118`.
- Eq 057 `(unlabeled)` (Main.tex:901): mapped to `beta_g_dim = rho_dim*nu_dim/width_dim` and `beta_ns_dim = rho_dim*nu_dim/width_dim` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:71` and `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:114`.
- Eq 058 `(unlabeled)` (Main.tex:911): mapped directly to `rhos1_e_dim = 0.6*rhos_0_dim` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:85`.
- Eq 059 `(unlabeled)` (Main.tex:918): mapped to `gamma_g_dim = sigma_1e_dim/(rhos_0_dim-rhos1_e_dim)` and `gamma_s_dim = gamma_g_dim` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:90` and `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:103`.
- Eq 060 `(unlabeled)` (Main.tex:928): mapped directly to `theta_c_eq = 60*pi/180` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:17`.
- Eq 061 `(unlabeled)` (Main.tex:933): mapped directly to `sigma_2e_dim = -sigma_1e_dim*cos(theta_c_eq)+sigma_gs` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:107`.
- Eq 062 `(unlabeled)` (Main.tex:937): mapped directly to `rhos2_e_dim = rhos_0_dim - sigma_2e_dim/gamma_s_dim` in `Sp_01_relax_over_100/Nodes_ini_and_constants_IFM_v09.m:111`.

## 4) Residual-Appendix Equations (Eq 063–093)

- Eq 063 `(unlabeled)` (Main.tex:1062): mapped to split momentum residual composition through near/far vectors (`Mr_*`, `Mz_*`) and their merge into `R` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76` and `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3617`.
- Eq 064 `eqn:Mri_sum` (Main.tex:1068): mapped to far-field momentum decomposition implemented inside `Mr_far`/`Mz_far` construction loops; assembled into `R` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3839` onward (term-level one-to-one markers are not explicitly named).
- Eq 065 `eqn:Mr0_i` (Main.tex:1083): mapped to far-field momentum term assembly within `Mr_far`/`Mz_far` loop blocks and boundary contributions (e.g., `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2510`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3487`) (partial term-level mapping).
- Eq 066 `eqn:Mz0_i` (Main.tex:1163): mapped to far-field momentum term assembly within `Mr_far`/`Mz_far` loop blocks and boundary contributions (e.g., `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2510`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3487`) (partial term-level mapping).
- Eq 067 `eqn:Mr1_i` (Main.tex:1244): mapped to far-field momentum term assembly within `Mr_far`/`Mz_far` loop blocks and boundary contributions (e.g., `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2510`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3487`) (partial term-level mapping).
- Eq 068 `eqn:Mr2_i` (Main.tex:1301): mapped to far-field momentum term assembly within `Mr_far`/`Mz_far` loop blocks and boundary contributions (e.g., `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2510`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3487`) (partial term-level mapping).
- Eq 069 `eqn:Mr3_i` (Main.tex:1384): mapped to far-field momentum term assembly within `Mr_far`/`Mz_far` loop blocks and boundary contributions (e.g., `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2510`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3487`) (partial term-level mapping).
- Eq 070 `eqn:Mr4_i` (Main.tex:1416): mapped to far-field momentum term assembly within `Mr_far`/`Mz_far` loop blocks and boundary contributions (e.g., `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2510`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3373`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3487`) (partial term-level mapping).
- Eq 071 `eqn:barMx_sum` (Main.tex:1454): mapped to near-field momentum decomposition (`Mr_near`, `Mz_near`) initialized at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:76` and assembled at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3617`.
- Eq 072 `eqn:barMr0_i` (Main.tex:1466): mapped to near-field/eigensolution-enhanced momentum terms using `A`, `u_check`, `w_check`, and derivatives in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258` and nearby blocks (partial term-level mapping).
- Eq 073 `eqn:barMz0_i` (Main.tex:1618): mapped to near-field/eigensolution-enhanced momentum terms using `A`, `u_check`, `w_check`, and derivatives in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258` and nearby blocks (partial term-level mapping).
- Eq 074 `eqn:barMr1_i` (Main.tex:1775): mapped to near-field/eigensolution-enhanced momentum terms using `A`, `u_check`, `w_check`, and derivatives in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258` and nearby blocks (partial term-level mapping).
- Eq 075 `eqn:barMr2_i` (Main.tex:1850): mapped to near-field/eigensolution-enhanced momentum terms using `A`, `u_check`, `w_check`, and derivatives in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258` and nearby blocks (partial term-level mapping).
- Eq 076 `eqn:barMr4_i` (Main.tex:1977): mapped to near-field/eigensolution-enhanced momentum terms using `A`, `u_check`, `w_check`, and derivatives in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:258` and nearby blocks (partial term-level mapping).
- Eq 077 `(unlabeled)` (Main.tex:2036): mapped to continuity residual `C_near`/`C_far` initialization and updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:78`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:535`, assembled at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3639`.
- Eq 078 `eqn:KBC` (Main.tex:2058): mapped to free-surface kinematic residual `K_near`/`K_far` (`Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:85`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1320`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3729`).
- Eq 079 `(unlabeled)` (Main.tex:2085): mapped to free-surface slip/stress residuals `S1_near`/`S1_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:84`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1120`, and far assembly around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3920`.
- Eq 080 `(unlabeled)` (Main.tex:2161): mapped to free-surface slip/stress residuals `S1_near`/`S1_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:84`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1120`, and far assembly around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3920`.
- Eq 081 `eqn:E1_re-arranged` (Main.tex:2241): mapped to rearranged free-surface exchange form by `E1_*` residual family with constants `Lg,Dg,Cg,...` passed in function signature (`Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:14`) and assembled at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3746`.
- Eq 082 `eqn:E1` (Main.tex:2268): mapped to free-surface exchange residuals `E1_near`/`E1_far` (`Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:86`, updates `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1126`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1338`).
- Eq 083 `(unlabeled)` (Main.tex:2387): mapped to free-surface exchange residuals `E1_near`/`E1_far` (`Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:86`, updates `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1126`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1338`).
- Eq 084 `eqn:D1` (Main.tex:2554): mapped to free-surface transport residual `D1_near`/`D1_far` (`Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:87`, updates `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1138`, `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1371`).
- Eq 085 `(unlabeled)` (Main.tex:2667): mapped to free-surface equation-of-state residual `T1_*` via `T1_near(ii)=sigma1(ii)+Cg*(rhos1(ii)-1)` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1525` and vector assembly at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3780`.
- Eq 086 `eqn:I_far` (Main.tex:2682): mapped to liquid-solid impermeability residual `I_near`/`I_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:80`, updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1970`, and assembly around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3665`/`3865`.
- Eq 087 `(unlabeled)` (Main.tex:2712): mapped to liquid-solid slip/stress residuals `S2_near`/`S2_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:79`, updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1723`, far assembly around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3839`.
- Eq 088 `(unlabeled)` (Main.tex:2772): mapped to liquid-solid slip/stress residuals `S2_near`/`S2_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:79`, updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1723`, far assembly around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3839`.
- Eq 089 `(unlabeled)` (Main.tex:2848): mapped to liquid-solid exchange residuals `E2_near`/`E2_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:81`, updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1730`, assembly around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3678`/`3865`.
- Eq 090 `(unlabeled)` (Main.tex:2967): mapped to liquid-solid exchange residuals `E2_near`/`E2_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:81`, updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1730`, assembly around `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3678`/`3865`.
- Eq 091 `(unlabeled)` (Main.tex:3134): mapped to liquid-solid transport residual `D2_near`/`D2_far` at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:82`, updates at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:1742`, assembly at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3691`.
- Eq 092 `(unlabeled)` (Main.tex:3245): mapped to liquid-solid equation-of-state residual `T2_*` via `T2_near(ii)=sigma2(ii)+Cs*(rhos2(ii)-1)` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:2150` and `R` assembly at `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3704`.
- Eq 093 `(unlabeled)` (Main.tex:3260): mapped directly to pressure-condition residual `Cp = p(press_lim_node_solid)-p(press_lim_node_gas)` in `Sp_01_relax_over_100/Res_finder_Euler_A_v43.m:3602`; nodes prepared in `Sp_01_relax_over_100/mesh_maker_split_v05.m:1552`.

## Intellectual-Honesty Note

This README reflects repository inspection and static reading of source files. It does **not** claim full validation of scientific results or numerical correctness by rerunning and reproducing all simulations/figures.
