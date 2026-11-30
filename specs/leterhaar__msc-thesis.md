# leterhaar/msc-thesis — Reimplementation Specification

- **Rank**: 62
- **Repository**: `leterhaar/msc-thesis`
- **URL**: https://github.com/leterhaar/msc-thesis
- **Commit / Snapshot**: `549b16456872510003acd7b1e54e59769aa8d10b` (`git_blobless`, branch `master`)

## 1. Purpose and Scope

This repository implements the MATLAB optimization framework and experimental suite for the MSc thesis *"Distributed Stochastic Reserve Scheduling in AC Power Grids with Uncertain Generation"* (`README.md`). It solves scenario-based chance-constrained Optimal Power Flow (OPF) problems—both linear DC approximations and semidefinite programming (SDP) relaxations of non-convex AC power flow—where wind power forecast mismatches are compensated by scheduled up-spinning and down-spinning reserves with affine distribution vectors.

Core capabilities include:
- **Distributed Scenario-Based Solvers**: Active Constraint Consensus (`ACC`) and Accelerated `ACCA` (with an asynchronous variant), Consensus Penalty Algorithm (`CPA`), Consensus Alternating Direction Method of Multipliers (`ADMM_consensus_agent`), and Incremental Aggregated Proximal Gradient (`IAPG` and `BIAPG`).
- **Network Sparsity & Multi-Area Decomposition**: Chordal graph fill-in, maximal clique decomposition, sparse P1 SDP reformulations, and positive semidefinite (PSD) matrix completion for large IEEE and Polish grids.
- **Modeling & Benchmarking**: Power network models (`AC_model`, `DC_model`), stochastic wind-forecast scenario generators, synthetic linear-constraint SVM benchmarks, and the 92-problem SDPLIB 1.2 sparse SDP suite (`sdplib/README`).

**Explicit Scope and Non-Goals**: The system is an offline numerical research codebase executed interactively or in batch MATLAB sessions. It intentionally excludes real-time SCADA integration, network transport protocols, HTTP or RPC servers, persistent relational databases, and standalone compiled binaries.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is written in MATLAB (`5.71 MB` across `.m` source files; repository statistics report minor Objective-C `137` bytes and Mathematica `70` bytes snippets, and automated language scanners classify `.m` files as Objective-C by extension). No package manifest exists; module resolution relies on explicit `addpath` calls at script startup. Licensed under MIT (`LICENSE`).

| Component | Role | Observed Symbols & Interfaces |
| :--- | :--- | :--- |
| MATLAB Runtime | Core interpreter, handle-class OOP (`classdef < handle`), `functiontests`, plotting, MAT serialization | `varargin`, `nargin`, `tic`, `toc`, `assert`, `save`, `functiontests`, `localfunctions` |
| YALMIP | Symbolic convex, QP, and SDP modeling layer and solver dispatch | `sdpvar`, `sdpsettings`, `optimize`, `optimizer`, `value`, `assign`, `check`, `yalmip`, `lmi`, `constraint` |
| Gurobi | Commercial LP and QP backend for DC-OPF, SVM, and IAPG experiments | `sdpsettings('solver', 'gurobi', ...)` in `ACC/SVM_ACC.m`, `ACC/time_ACC.m`, `IAPG/DC.m` |
| MOSEK | Commercial conic and SDP backend for AC-OPF SDP relaxations and ACCA tests | `sdpsettings('solver', 'mosek')` in `ACC/testAACC.m` |
| MATPOWER Case Format | Bus, branch, generator, and cost network definitions (`case5`, `case14`, `case14a`, `case118`, `case2383wp`) | `OPF_Solver/test_cases/case14.m`, `OPF_Solver/test_cases/case118.m`, `OPF_Solver/test_cases/case2383wp.m`, `zz_Vahab/CodingOPF/OPFMatpower.m` |
| SDPLIB 1.2 | 92 sparse SDP benchmark problems in SDPA sparse format with reference optimal values | `sdplib/README`, `sdplib/FORMAT`, `sdplib/CHANGELOG`, `sdplib/read_sdpa.m`, `sdplib/arch0.dat-s` |

## 3. Architecture, Directory Layout, and Module Structure

The repository follows a flat, experiment-oriented layered architecture: low-level numerical utilities and data loaders feed physical network and wind models, which feed convex AC, DC, and SVM problem formulations, which are consumed by independent distributed algorithm packages and thesis figure generators.

| Subsystem | Primary Files (`referenced_paths`) | Responsibilities & Symbols |
| :--- | :--- | :--- |
| Active Constraint Consensus (`ACC` & `ACCA`) | `ACC/ACC.m`, `ACC/ACCA.m`, `ACC/ACCA_fcn.m`, `ACC/ACCA_fcn2.m`, `ACC/ACCA_add_initial.m`, `ACC/ACCA_fcn_cell.m`, `ACC/ACC_fcn_cell.m`, `ACC/ACC_agent.m`, `ACC/AC_agent.m`, `ACC/DC_agent.m`, `ACC/AC_f_ineq.m`, `ACC/AC_f_check.m`, `ACC/DC_f_0.m`, `ACC/DC_f_obj.m`, `ACC/DC_f_ineq.m`, `ACC/DC_f_ineq_delta.m`, `ACC/DC_f_check.m` | Generic functional solvers (`ACC`, `ACCA`, `ACCA_fcn`, `ACCA_fcn2`, `ACCA_fcn_cell`, `ACC_fcn_cell`), agent handle classes (`ACC_agent`, `AC_agent`, `DC_agent`), constraint and residual evaluators (`AC_f_ineq`, `AC_f_check`, `DC_f_0`, `DC_f_obj`, `DC_f_ineq`, `DC_f_ineq_delta`, `DC_f_check`). |
| ACC Runners, Benchmarks & Tests | `ACC/AC_main.m`, `ACC/DC_main.m`, `ACC/SVM_ACC.m`, `ACC/AC_MWE.m`, `ACC/DC_checkcheck.m`, `ACC/randomSDP.m`, `ACC/check_and_plot.m`, `ACC/time_ACC.m`, `ACC/testAACC.m`, `ACC/test_ACCA_ACOPF.m`, `ACC/test_ACCA_DC.m`, `ACC/test_ACCA_SDP.m`, `ACC/test_ACCA_SVM.m`, `ACC/old/AACC_old.m` | End-to-end ACC experiments, timing benchmarks, unit test suite (`testAACC`, `setupOnce`, `testLessConstraintsThenACC`, `teardownOnce`), random SDP generator (`randomSDP`, `cons_fcn`, `randsymmatrix`, `residuals_fcn`), and diagnostics (`check_and_plot`). |
| Asynchronous ACC (`aACC`) | `aACC/AC_agent.m`, `aACC/AC_f_0.m`, `aACC/AC_f_check.m`, `aACC/AC_f_ineq.m`, `aACC/figs/accvscacc.m` | Asynchronous AC active-constraint agent variant and comparison plotting against synchronous ACC. |
| Consensus ADMM | `ADMM_consensus/ADMM_consensus_agent.m`, `ADMM_consensus/main.m` | Pre-compiled YALMIP `optimizer` ADMM agent (`ADMM_consensus_agent`) and scenario-consensus AC-OPF driver. |
| Consensus Penalty Algorithm (`CPA`) | `CPA/AC_agent.m`, `CPA/AC_agent_P1.m`, `CPA/AC_consensus.m`, `CPA/DC_agent.m`, `CPA/DC_consensus.m`, `CPA/figs/disagreement.m`, `CPA/figs/fig_AC_dispatch.m`, `CPA/figs/fig_DC_dispatch.m` | Synchronous primal averaging consensus agents (`AC_agent`, `AC_agent_P1`, `DC_agent`) with diminishing quadratic penalty weights and dispatch visualizers. |
| Incremental Proximal Gradient (`IAPG`) | `IAPG/BIAPG.m`, `IAPG/IAPG.m`, `IAPG/IAPG2.m`, `IAPG/IAPG_batch.m`, `IAPG/IAPG_light.m`, `IAPG/IAPG_light2.m`, `IAPG/IAPG_light_register.m`, `IAPG/DC.m`, `IAPG/DC_batch.m`, `IAPG/figs/iapg_ipg.m` | Incremental and batched proximal gradient solvers (`BIAPG` and `IAPG` variants) plus 24-hour multi-period DC-OPF benchmarks. |
| Chordal Sparsity & Multi-Area | `P1_sparse/P1_sparse.m`, `P1_sparse/agent.m`, `P1_sparse/check_sparsity.m`, `P1_sparse/completeW.m`, `admm_sparse/P1_admm.m`, `admm_sparse/P1_normal.m`, `admm_sparse/prepare_OPF.m`, `admm_sparse/prepare_OPF_RS.m`, `admm_sparse/figs/sparsity_pattern.m`, `multiarea/agent.m`, `multiarea/check_completeW.m`, `multiarea/main.m`, `multiarea/main_single.m` | Clique-decomposed P1 SDP formulations, sparse ADMM for OPF and reserve scheduling, multi-area coordination, and PSD matrix completion (`completeW`). |
| Formulations & Models | `formulation/AC_OPF.m`, `formulation/AC_OPF_complex.m`, `formulation/AC_active.m`, `formulation/AC_check.m`, `formulation/p4/feasible_set.m`, `formulation_dc/DC.m`, `formulation_dc/DC_check.m`, `formulation_dc/DC_cons_det.m`, `formulation_dc/DC_cons_scen.m`, `formulation_SVM/create_SVM.m`, `formulation_SVM/SVM_f.m`, `formulation_SVM/SVM_gradient_f.m`, `formulation_SVM/SVM_compare.m`, `networks/AC_model.m`, `networks/AC_dry_model.m`, `networks/DC_model.m`, `networks/Deg.m`, `wind/create_wind.m`, `wind/getScaleWP.m`, `wind/getSystemData.m`, `wind/moves_TrM_forecast.m` | AC, DC, and SVM problem builders, physical network objects, wind penetration scaling, and Markov transition-matrix forecast models (legacy equivalents in `zz_dc_old/DC_model.m`, `zz_dc_old/DC_opf.m`, `zz_dc_old/DC_opf_rs.m`). |
| Harness, Reference OPF, SDPLIB & Utilities | `experiments/experiment.m`, `experiments/init_experiment.m`, `misc/Ac.m`, `misc/ELSclique.m`, `misc/FrobInProd.m`, `misc/all_close.m`, `OPF_Solver/Data_Reader.m`, `OPF_Solver/Deg.m`, `OPF_Solver/Feasibility_Check.m`, `OPF_Solver/Fill_In.m`, `OPF_Solver/test_cases/case118cap_mod.m`, `sdplib/read_sdpa.m`, `speeltuin/chordal_problem.m`, `speeltuin/psd_cone.m`, `speeltuin/psd_constraints.m`, `speeltuin/psdness.m`, `images/sensitivityN.m`, `images/up_down.m`, `images/upperboundHelly.m`, `images/wind_scenarios.m` | Experiment initialization, Frobenius inner product, Bron-Kerbosch-style clique extraction (`ELSclique`), tolerance comparison (`all_close`), reference OPF chordal tools (`zz_Vahab/CodingOPF/OPFprogram30.m`, `zz_Vahab/CodingOPF/OPFprogramJ.m`), SDPA parser, SDP sandbox scripts, and thesis plots. |

## 4. Entry Points and Execution Flow

All execution starts by running a MATLAB driver script, invoking a functional solver, or executing the MATLAB unit test runner after adding sibling module directories to the MATLAB search path.

| Entry Point | Invocation Mode | Primary Purpose |
| :--- | :--- | :--- |
| `ACC/DC_main.m` | Top-level script | Runs distributed DC-OPF ACC (`case14a`, `N = 100`, `m = 5`, `dm = 2`) and validates against centralized solution. |
| `ACC/AC_main.m` | Top-level script | Runs distributed AC-OPF P3 SDP ACC (`case14a`, `N = 5`, `Nm = 2`, `t_wind = 17`) with a-posteriori `AC_check`. |
| `ACC/SVM_ACC.m` | Top-level script | Benchmarks generic `ACC` on synthetic SVM constraints using Gurobi (`m_svm = 5`). |
| `ACC/time_ACC.m` | Top-level script | Times `ACCA_fcn2` against `ACC` across `N in {1000, 2000, 5000, 10000}` (`d = 100`, complete graph). |
| `ACC/testAACC.m` | `runtests` suite | Verifies `ACCA` solves with fewer active constraints than `ACC` (`testLessConstraintsThenACC`). |
| `ACC/AC_MWE.m`, `ACC/DC_checkcheck.m`, `ACC/randomSDP.m` | Validation scripts & function | Minimal active-set invariance check (random, 3x3, and SDPLIB), analytical vs YALMIP residual check, and cell-SDP test. |
| `ADMM_consensus/main.m` | Top-level script | Runs consensus ADMM on 5-bus AC-OPF (`case5`, extreme scenarios, `mu = 10`) with PSD rank and power-flow verification. |
| `CPA/AC_consensus.m`, `CPA/DC_consensus.m` | Top-level scripts | Runs synchronous primal penalty consensus on `case14` AC and DC grids and saves agent plus centralized results. |
| `IAPG/DC.m`, `IAPG/DC_batch.m` | Top-level scripts | Benchmarks `IAPG`, `IAPG_light`, `IAPG_light_register`, and batched variants on 24-hour DC-OPF (`N = 50`). |
| `experiments/experiment.m`, `P1_sparse/P1_sparse.m`, `admm_sparse/P1_admm.m`, `multiarea/main.m` | Top-level scripts | Parameterized thesis experiments, chordal sparse P1 SDP, sparse ADMM, and multi-area decomposition runs. |

### End-to-End Execution Call Flow

1. **Workspace & Path Initialization**: Drivers clear workspace state (`clear`, `yalmip('clear')`) and register sibling subsystems via `addpath`. ACC runners delegate setup to `experiments/init_experiment.m`, which instantiates network (`ac` or `dc`), `wind`, and scenario partition index table `cut` (`m x 2`).
2. **Model & Scenario Construction**: Network models (`networks/AC_model.m`, `networks/DC_model.m`) load MATPOWER grid data and assign a wind bus via `set_WPG_bus(bus_id)`. `wind_model(net, N_t, penetration)` generates `N` scenarios via `generate(N)` (Markov forecast) or `dummy(N)` (synthetic), optionally filtered by `use_extremes(t)`.
3. **Agent or Solver Setup**: Scenarios are partitioned into disjoint blocks (`cut(i, 1):cut(i, 2)` or fixed chunks of size `SPA`). Agent constructors (`ACC/AC_agent.m`, `ACC/DC_agent.m`, `ADMM_consensus/ADMM_consensus_agent.m`, `CPA/AC_agent.m`, `CPA/DC_agent.m`) build deterministic constraints `C_0`, objective expressions, and local scenario constraints or pre-compiled YALMIP `optimizer` instances.
4. **Iterative Distributed Loop**: The coordinator steps through synchronous rounds—exchanging active constraint sets (`ACC` and `ACCA`), global mean vectors `Z` (`CPA`), primal averages (`ADMM_consensus`), or incremental subproblem gradients (`IAPG` and `BIAPG`)—until convergence tolerance, persistence threshold, infeasibility, or `max_its` is reached.
5. **Centralized Verification & Plotting**: Scripts solve the full centralized problem for reference `x_star`, audit a-posteriori constraint residuals across all `N` scenarios (`DC_f_check`, `AC_check`, `check(C_cent)`), check SDP exactness (`is_psd`, `svd_rank`) and nonlinear AC feasibility (`simulate_network`), persist MAT outputs, and plot convergence via `ACC/check_and_plot.m` or `initfig`.

## 5. Core Data Models, Schemas, and State

All runtime state resides in MATLAB structs, handle-class instances, numeric arrays, and YALMIP `sdpvar` symbolic containers.

### Decision Variable Layouts

```matlab
% 1. DC-OPF Reserve Scheduling (ACC/DC_f_0.m, ACC/DC_f_ineq.m, IAPG/DC.m)
%    Single-period: x in R^(5*N_G x 1); Multi-period: x in R^(5*N_G x N_t)
PG_idx  = 1 : N_G;                 % Scheduled generator active power P_G
Rus_idx = N_G + 1 : 2 * N_G;       % Up-spinning reserve capacity R_us
Rds_idx = 2 * N_G + 1 : 3 * N_G;   % Down-spinning reserve capacity R_ds
dus_idx = 3 * N_G + 1 : 4 * N_G;   % Upward reserve distribution vector d_us
dds_idx = 4 * N_G + 1 : 5 * N_G;   % Downward reserve distribution vector d_ds

% 2. AC-OPF SDP Relaxations (2*N_b real-imaginary lifted bus-voltage matrices)
%    ACC P3 (ACC/AC_main.m):        x = {W_f, W_mus, W_mds, [R_us; R_ds]}  -> 3*(2*N_b)^2 + 2*N_G
%    ACC ineq (ACC/AC_f_ineq.m):    x = {W_f, W_m, [R_us; R_ds]}           -> 2*(2*N_b)^2 + 2*N_G
%    CPA (CPA/AC_consensus.m):      Z = {Wf_g, Wm_g, Rus_g, Rds_g}         -> 8*N_b^2 + 2*N_G
%    ADMM (ADMM_consensus/main.m):  x = [vec(Wf); dus; dds; ...]           -> 4*N_b^2 + 4*N_G
```

### Domain, Agent, and Benchmark Schemas

| Entity & Defining File | Core Fields & Properties | Invariants & Semantics |
| :--- | :--- | :--- |
| `DC_model` (`networks/DC_model.m`) | `N_G`, `N_l`, `C_G` (gen-bus incidence), `C_w` (wind-bus incidence), `P_D` (`N_t x N_b` demand), `c_li`, `c_qu` (linear and quadratic costs) | Single wind bus bound via `set_WPG_bus(bus)`; deterministic injection `P_injf = C_G * P_G - P_D(t, :)' + C_w * P_wf(t)`. |
| `AC_model` (`networks/AC_model.m`) | `N_b` (buses), `N_G` (generators), admittance and limit matrices, `set_WPG_bus(bus)` | Real lifted SDP matrix `W` has dimension `2*N_b x 2*N_b`; exact AC recovery requires `W >= 0` (`is_psd`) and `svd_rank(W, 10) == 1`. |
| `wind_model` (`wind/create_wind.m`) | `P_wf` (`N_t x 1` forecast), `P_w` (`N_t x N` realizations), `P_m` (`N_t x N` mismatch) | `P_m = P_w - P_wf * ones(1, N)`; `slice(i)` extracts scenario `i`; `delta = [P_w, max(0, -P_m), max(0, P_m)]` in `ACC/DC_f_ineq_delta.m`. |
| `ACC_agent` (`ACC/ACC_agent.m`) | `obj`, `x_sdp`, `constraints` | Handle-class base container for generic ACC local optimization state. |
| `AC_agent`, `DC_agent` (`ACC/AC_agent.m`, `ACC/DC_agent.m`) | `Obj`, `ac` or `dc`, `wind`, `C_0`, `C_1_params`, `A` (cell history of active constraints), `J` (cost vector history), `x`, `x_hist` | Monotonically non-decreasing local objective `J(t+1) >= J(t)` as active constraints accumulate; `J(t+1) = Inf` signals local infeasibility. |
| `ADMM_consensus_agent` (`ADMM_consensus/ADMM_consensus_agent.m`) | `dv` (decision variables), `it` (iteration history struct array with `.x`, `.residual`), `solver` (YALMIP `optimizer`), `k`, `mu` | Augmented Lagrangian penalty `mu > 0`; `it(k+1).x` stores vectorized iterate of length `4*N_b^2 + 4*N_G`. |
| `CPA` Agents (`CPA/AC_agent.m`, `CPA/AC_agent_P1.m`, `CPA/DC_agent.m`) | `X`, `problem`, `info`; `AC_agent_P1` adds `Transient = true` properties `cons`, `obj` and `Transient = false` `ac` | Marking YALMIP `sdpvar` constraints and objectives `Transient = true` prevents unserializable symbolic handles from failing MAT-file `save`. |
| `svm` Struct (`formulation_SVM/create_SVM.m`) | `B` (`sdpvar`), `delta` (`sdpvar`), `deltas` (`N x d_delta`), `f`, `cons_delta`, `cons_fcn`, `cons`, `Bstar`, `residuals`, `residual_delta` | Synthetic convex QP benchmark with known centralized optimum `Bstar` and direct residual callbacks for ACCA verification. |
| `sdp` Struct (`sdplib/read_sdpa.m`) | `X` (`sdpvar` PSD matrix), `As` (`1 x m` symmetric matrix cell), `bs` (`m x 1` RHS), `C` (symmetric cost matrix) | Parsed from SDPA sparse format (`sdplib/FORMAT`); standard objective `trace(C * X)` with `X >= 0` and trace constraints `trace(As{i} * X)`. |

**Key Domain Invariants**:
- Reserve deployment under scenario `i` follows asymmetric piecewise-linear response `R = d_us * max(0, -P_m(t, i)) - d_ds * max(0, P_m(t, i))`.
- Per-scenario DC inequality count is fixed at `N_j = 4 * dc.N_G + 2 * dc.N_l` scalar constraints (`ACC/DC_checkcheck.m`, `ACC/DC_main.m`).
- Functional `ACC` and `ACCA` solvers return `agents(i).iterations(k)` structs containing `.x` (solution), `.J` (objective), and `.time` (iteration duration), consumed by `ACC/SVM_ACC.m` and `ACC/check_and_plot.m`.

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

Because this repository is a MATLAB optimization library and experimental suite, it exposes no HTTP endpoints, network RPC routes, or standalone OS CLI binaries. Its external interface consists strictly of MATLAB function signatures, handle-class method contracts, `varargin` option pairs, and file-format parsers.

### Core Solver Function Signatures

| Symbol & File | Signature | Input Contract & Output |
| :--- | :--- | :--- |
| `ACC` (`ACC/ACC.m`) | `[xstar, agents] = ACC(x_sdp, delta_sdp, deltas, f, constraints, varargin)` | Symbolic `sdpvar` `x_sdp`, `delta_sdp`, scenario matrix `deltas` (`N x d_delta`), handle `f`, YALMIP `lmi` or `constraint` `constraints`. Returns consensus solution `xstar` and `agents` array. |
| `ACCA` (`ACC/ACCA.m`) | `[xstar, agents] = ACCA(x_sdp, delta_sdp, deltas, f, constraints, varargin)` | Same signature as `ACC`; adds active-constraint filtering and reduced basis updates. |
| `ACCA_fcn` (`ACC/ACCA_fcn.m`, `ACC/ACCA_fcn2.m`) | `[xstar, agents] = ACCA_fcn(x_sdp, deltas, f, cons_fcn, varargin)` | Replaces symbolic `delta_sdp` substitution with constraint generator handle `cons_fcn(x_sdp, delta)`. |
| `ACCA_fcn2` (`ACC/ACCA_add_initial.m`) | `[xstar, agents] = ACCA_fcn2(x_sdp, deltas, f, cons_fcn, varargin)` | Functional ACCA variant initializing agents with initial constraint set and evaluating `Ncons = length(cons_fcn)`. |
| `ACCA_fcn_cell`, `ACC_fcn_cell` (`ACC/ACCA_fcn_cell.m`, `ACC/ACC_fcn_cell.m`) | `[xstar, agents] = ACCA_fcn_cell(x_cell, deltas, f, cons_fcn, varargin)` | Multi-block `x_cell` (`cell` of `sdpvar` matrices and vectors, e.g., `{W_f, W_mus, W_mds, R}`) variant of `ACCA` and `ACC`. |
| `BIAPG` (`IAPG/BIAPG.m`) | `[xstar, its] = BIAPG(x_sdp, f, gradient_f, constraints, varargin)` | Batched Incremental Aggregated Proximal Gradient accepting `x_sdp`, handles `f`, `gradient_f`, and cell array `constraints` of `lmi` or `constraint`. |
| `IAPG`, `IAPG_light`, `IAPG_light_register` (`IAPG/IAPG.m`, `IAPG/IAPG_light.m`, `IAPG/IAPG_light_register.m`) | `[xstar, its] = IAPG(x_sdp, fs, grad_fs, constraints, varargin)` | Cell arrays `fs`, `grad_fs`, `constraints` indexed `1..N`; returns iteration telemetry array `its` with `.x`, `.f`, `.time`. |

### Formulation, Agent, and Utility Contracts

| Symbol & File | Signature | Behavior |
| :--- | :--- | :--- |
| `DC_f_0` (`ACC/DC_f_0.m`) | `C = DC_f_0(x, dc, wind, t_wind)` | Builds deterministic power-balance and capacity constraints at timestep `t_wind`. |
| `DC_f_obj` (`ACC/DC_f_obj.m`) | `Obj = DC_f_obj(x, dc, wind, t_wind)` | Returns quadratic generation cost `c_li' * P_G + P_G' * diag(c_qu) * P_G` plus reserve cost (`lambda = 1`). |
| `DC_f_ineq` (`ACC/DC_f_ineq.m`) | `[C, params] = DC_f_ineq(x, i, dc, wind, t_wind, j_des)` | Builds scenario `i` inequality constraints (all if `j_des == 0` or omitted, else constraint index `j_des`). |
| `DC_f_ineq_delta` (`ACC/DC_f_ineq_delta.m`) | `C = DC_f_ineq_delta(x, delta, dc, t_wind)` | Builds DC scenario inequalities directly from 3-vector `delta = [Pw, max(0, -Pm), max(0, Pm)]`. |
| `DC_f_check` (`ACC/DC_f_check.m`) | `[params_act, residuals] = DC_f_check(x, i, dc, wind, t_wind, j_des)` | Analytically computes residuals and active constraint parameter tuples at tolerance `tol = 1e-8`. |
| `AC_f_ineq`, `AC_f_check` (`ACC/AC_f_ineq.m`, `ACC/AC_f_check.m`) | `[C, params] = AC_f_ineq(x, i, ac, wind, t, j_des)` and `[params_act, residuals] = AC_f_check(x, i, ac, wind, t, j_des)` | AC SDP scenario inequality builder and residual evaluator (`tol = 1e-6`, `j_des = 0` checks all). |
| Agent Methods (`ACC/AC_agent.m`, `ACC/DC_agent.m`, `CPA/AC_agent.m`, `CPA/DC_agent.m`, `ADMM_consensus/ADMM_consensus_agent.m`) | `build(A_in, J_in)`, `update()`, `update(Z, c)`, `update(previous_averages)` | Uniform agent-update protocol for ACC message merging, CPA penalized local solves, and ADMM primal-dual steps. |
| `check_and_plot` (`ACC/check_and_plot.m`) | `[f1, f2, f3] = check_and_plot(agents, optimal_objective, residual_fcn)` | Evaluates per-iteration optimality gap, violation rate, solver calls, active constraint counts, and returns three figure handles. |
| `read_sdpa` (`sdplib/read_sdpa.m`) | `sdp = read_sdpa(filepath)` | Parses SDPA sparse text files (`sdplib/arch0.dat-s`, format in `sdplib/FORMAT`) into `{X, As, bs, C}`. |

### Data Formats & File Input and Output

- **SDPA Sparse Format**: Text benchmark files (`sdplib/FORMAT`, `sdplib/arch0.dat-s`) specifying number of constraints `m`, block structure, right-hand-side vector `bs`, and sparse upper-triangular matrix entries for `C` and `As{1..m}`.
- **MATPOWER Case Files**: Standard MATLAB functions (`OPF_Solver/test_cases/case14.m`, `OPF_Solver/test_cases/case118.m`, `OPF_Solver/test_cases/case118cap_mod.m`, `OPF_Solver/test_cases/case2383wp.m`) returning `mpc` structs (`bus`, `gen`, `branch`, `gencost`).
- **Result Persistence**: Scripts persist MATLAB figures (e.g., `ACC/figs/ACC_ACCA_2000.fig`, `IAPG/results/svm-iapg.fig`) and serialize `agents`, `central`, and network models via MATLAB `save` into local result archives.

## 7. Core Behaviors, Algorithms, and Control Flow

### 7.1 Scenario Sampling & Partitioning

Chance-constrained reserve scheduling approximates probabilistic constraint satisfaction (`epsilon = 5e-2` violation level, `beta = 1e-5` confidence) using the Calafiore-Campi scenario bound (`CPA/AC_consensus.m`, `CPA/DC_consensus.m`, `images/upperboundHelly.m`):

```matlab
zeta = 5 * net.N_G;                                      % Helly dimension upper bound
N    = ceil((2 / epsilon) * (zeta - 1 + log(1 / beta))); % Required scenario count
```

Scenarios are partitioned across `m` (or `N_a`) agents using contiguous index ranges `cut(i, 1):cut(i, 2)` or block size `SPA = ceil(N / N_a)`. For small AC tests (`ADMM_consensus/main.m`), `wind.use_extremes(t)` collapses `N` realizations to extreme boundary wind scenarios (`N = 2`).

### 7.2 Active Constraint Consensus (`ACC` and `ACCA`)

Agents sit on a strongly connected directed graph `G` (`m x m` adjacency matrix) of diameter `dm` (generated by `random_graph(m, dm, 'rand')` or complete graph `ones(m) - eye(m)` with `diam = 1`). Because a convex program with Helly dimension `zeta` is determined by at most `zeta` active constraints, agents exchange only their active basis `A{t}` and objective value `J(t)` rather than raw scenario datasets:

```matlab
ngc = ones(m, 1); t = 1; infeasible = false;
while any(ngc < 2 * dm + 1) && ~infeasible
    for i = 1:m
        for j = find(G(:, i))'
            agents(i).build(agents(j).A{t}, agents(j).J(t));
        end
        agents(i).update();                         % Solve local convex problem & prune inactive basis
        if isinf(agents(i).J(t + 1))
            infeasible = true; break;
        end
        if all_close(agents(i).J(t + 1), agents(i).J(t), 1e-9)
            ngc(i) = ngc(i) + 1;
        else
            ngc(i) = 1;
        end
    end
    t = t + 1;
end
```

- **Active Basis Pruning**: After solving with YALMIP, each agent evaluates constraint residuals (`DC_f_check` at `tol = 1e-8`, `AC_f_check` at `tol = 1e-6`, or YALMIP `check` at `1e-3` in `ACC/AC_MWE.m`) and retains only near-zero active constraints for transmission in `A{t+1}`.
- **Accelerated `ACCA` Optimization**: Whereas `ACC` constructs all local constraints on every solve, `ACCA`, `ACCA_fcn`, `ACCA_fcn2`, and `ACCA_fcn_cell` evaluate the user-supplied `'residuals'` function handle against the current candidate solution and only insert violated constraints into the YALMIP subproblem, substantially lowering solver matrix assembly and interior-point time (benchmarked in `ACC/time_ACC.m` and asserted in `ACC/testAACC.m`).
- **Consensus Stopping Rule**: Requiring `2 * dm + 1` consecutive iterations with `|J_i(t+1) - J_i(t)| <= 1e-9` guarantees network-wide propagation of any newly discovered binding constraint across graph diameter `dm`.

### 7.3 Consensus Penalty Algorithm (`CPA`)

Implemented in `CPA/AC_consensus.m` and `CPA/DC_consensus.m`, `CPA` performs synchronous primal averaging with a diminishing quadratic disagreement weight `c`:

1. Initialize local decision columns `X` to zeros (`5*N_G x N_a` for DC; `(8*N_b^2 + 2*N_G) x N_a` for AC).
2. Compute global average `Zvec = mean(X, 2)` (for AC, unpack into `{Wf_g, Wm_g, Rus_g, Rds_g}` using `mat`).
3. Set penalty scalar `c = 1e99` at `k = 1` (decoupled local warm start); for `k > 1`, set `c = 4 / (2 * (k + 1)^2)` in `CPA/AC_consensus.m` and `c = 2 / (2 * (k + 1)^2)` in `CPA/DC_consensus.m`.
4. For `k > 1`, check pairwise primal disagreement `norm(X(:, i) - Zvec) <= eps` (`eps = 1e-2` AC, `1e-1` DC).
5. Update each agent `X(:, i) = agents(i).update(Z, c)` and terminate when all agents agree or `k >= 50`.

### 7.4 Consensus ADMM (`ADMM_consensus`)

In `ADMM_consensus/main.m` and `ADMM_consensus/ADMM_consensus_agent.m`:
1. Each scenario agent `i = 1..N` compiles a parametric YALMIP `optimizer` (`solver`) encoding its scenario AC-OPF SDP constraints and quadratic augmented Lagrangian penalty `mu = 10` around the consensus average.
2. Each iteration `k = 1..max_its` (`500`) computes `residuals(i) = norm(previous_averages - agents(i).it(k+1).x)^2`, calls `agents(i).update(previous_averages)` to perform the local primal-dual update, and averages the returned vectors (`averages = averages / N`).
3. Loop stops when `sum(residuals) < 1e-4`.
4. Post-solve validation reconstructs `Wf = mat(x(1:4*N_b^2))`, checks `is_psd(Wf)` and `svd_rank(Wf, 10)`, and verifies AC physical feasibility via `simulate_network(ac, wind.slice(1), Wf, dus, dds, t, 1e-5)`.

### 7.5 Incremental Aggregated Proximal Gradient (`IAPG` & `BIAPG`)

In `IAPG/DC.m` and `IAPG/BIAPG.m`:
1. Compute feasible warm start `x0` by solving `optimize(C_cent, [], opt_settings)` (zero objective) and centralized reference `x_star` with full `Obj`.
2. Pass deterministic base constraints via `'default_constraint'`, scenario constraint cells `constraints{1..N}`, component objectives `fs`, and gradients `grad_fs` to `IAPG`, `IAPG_light`, `IAPG_light_register`, or `BIAPG`.
3. Each iteration performs proximal projection onto a subset or single scenario constraint block using aggregated historical gradients (`IAPG`), reduced-memory updates (`IAPG_light`), or register-indexed gradient storage (`IAPG_light_register`) with batch size `'b'`.
4. Post-run evaluation assigns every iterate `its(k).x` back into YALMIP and records violated-constraint percentage (`sum(check(C_cent) < -1e-6) / Ncons * 100`).

### 7.6 Chordal Sparsity Decomposition & PSD Completion

For large grids (`case118`, `case2383wp`), dense `2*N_b x 2*N_b` PSD variables become intractable. Modules `OPF_Solver/Deg.m`, `networks/Deg.m`, `OPF_Solver/Fill_In.m`, and `misc/ELSclique.m` compute minimum-degree elimination orderings, chordal extensions, and maximal cliques. `P1_sparse/P1_sparse.m`, `admm_sparse/P1_admm.m`, `admm_sparse/prepare_OPF_RS.m`, and `multiarea/main.m` replace the global `W >= 0` constraint with smaller coupled clique PSD blocks enforced via overlapping-entry consensus, then reconstruct a valid global PSD matrix via `P1_sparse/completeW.m` and verify it in `multiarea/check_completeW.m`.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters

| Parameter | Consumers | Default & Observed Values | Purpose |
| :--- | :--- | :--- | :--- |
| `opt_settings` | `ACC`, `ACCA*`, `IAPG*`, `BIAPG` | `sdpsettings('verbose', 0)` (also `'solver', 'gurobi'` or `'mosek'`) | YALMIP solver selection and logging verbosity. |
| `verbose`, `debug` | `ACC`, `ACCA*`, `IAPG*`, `BIAPG` | `verbose = 0`; `debug = 1` in benchmarks | Controls console progress bars (`progress`) and full iteration history recording. |
| `n_agents`, `connectivity`, `diameter` | `ACC`, `ACCA*` | `n_agents = m`, `G = random_graph(m, diam, 'rand')`, `diam = 1..4` | Multi-agent count, directed communication adjacency matrix, and graph diameter. |
| `max_its`, `x0`, `default_constraint`, `b` | `ACCA`, `IAPG*`, `BIAPG` | `max_its = 500` (`6` in `testAACC`), `x0 = []`, `b = N` | Iteration cap, feasible starting iterate, shared deterministic constraints, and batch parameter. |
| `residuals` | `ACC`, `ACCA_fcn2` (`ACC/time_ACC.m`) | `svm.residual_delta` | Fast numerical residual evaluator bypassing symbolic YALMIP `check`. |
| `init_experiment` options | `experiments/init_experiment.m` (`ACC/AC_main.m`, `ACC/DC_main.m`) | `model_name` (`'case14a'`), `model_formulation` (`'DC'`, `'P3'`), `model_windbus` (`9`), `wind_N`, `wind_Nm`, `algorithm`, `wind_dummy` | Unified workspace initializer creating `ac` or `dc`, `wind`, and `cut`. |
| `mu`, `SPA`, `eps`, `max_iter`, `penetration` | `ADMM_consensus/main.m`, `CPA/AC_consensus.m`, `CPA/DC_consensus.m` | `mu = 10`, `SPA = 2` or `100`, `eps = 1e-1` or `1e-2`, `max_iter = 50`, `penetration = 0.2` | ADMM step size, scenarios per agent, consensus stopping tolerance, and wind share. |

### Error Handling Taxonomy

- **Input Contract Assertions**: Entry functions (`ACC`, `ACCA`, `ACCA_fcn`, `ACCA_fcn2`, `ACCA_fcn_cell`, `ACC_fcn_cell`, `BIAPG`) enforce strict runtime `assert(isa(...))` checks for `'sdpvar'`, `'function_handle'`, `'cell'`, `'constraint'`, and `'lmi'`.
- **Solver Diagnostics**: Centralized solves assert `assert(not(info.problem), info.info)` (`IAPG/DC.m`). ACC loops halt immediately when `isinf(agents(i).J(t+1))`, reporting infeasibility.
- **Numerical Verification Tolerances**: Cost consensus `1e-9` (`all_close`), DC active-constraint residual `1e-8` (`DC_f_check`), AC active-constraint and violation check `1e-6` (`AC_f_check`, `IAPG/DC.m`, `ACC/time_ACC.m`), optimality and nonlinear AC check `1e-5` (`ACC/time_ACC.m`, `ADMM_consensus/main.m`), and inter-agent solution agreement `1e-3` (`ACC/AC_main.m`, `ACC/DC_main.m`, `ACC/AC_MWE.m`).

### Observed Edge Cases & Implementation Quirks

- **Filename vs Function Name Mismatches**: `ACC/ACCA_add_initial.m` declares `function [xstar, agents] = ACCA_fcn2(...)`, `ACC/ACCA_fcn2.m` declares `ACCA_fcn`, and `ACC/ACC_agent.m` declares a constructor named `DC_agent`. MATLAB resolves external calls by filename; a clean reimplementation should align filenames and symbols.
- **Relative Path Spelling**: `ACC/AC_main.m` and `ACC/DC_main.m` invoke `addpath` targeting a singular `experiment` sibling folder, whereas the tracked script lives at `experiments/init_experiment.m`.
- **Convergence Condition Discrepancy**: `ACC/DC_main.m` loops `while any(ngc < 2*dm+1)` (every agent must stabilize), whereas `ACC/AC_main.m` loops `while all(ngc < 2*dm+1) && t < 10` (stops once any single agent reaches `2*dm+1` or at `t = 10`). Reimplementations should standardize on `any(ngc < 2*dm+1)` with a configurable iteration ceiling.
- **Post-Solve Indexing Bugs in Driver Scripts**: In `ACC/DC_main.m`, the a-posteriori feasibility audit calls `DC_f_check(xstar(:, i), i, dc, wind, t_wind)` using agent index `i` instead of scenario loop variable `j`; in `ACC/AC_main.m`, centralized extraction assigns `Wmds_c = xstar_cell_c{2}` and mixes `xstar_cell{3}` with `xstar_cell_c`. Correct these indices in a clean reimplementation.
- **CPA Iteration-1 Workaround**: Because `X` and `Z` both start at zero, `CPA/AC_consensus.m` and `CPA/DC_consensus.m` explicitly force `all_agents_agree = 0` during `k == 1` to prevent immediate false convergence.

### Packaging & Deployment

No build artifacts, containers, or deployment manifests exist. Execution requires placing the repository root alongside YALMIP, MATPOWER, and at least one LP, QP, and SDP solver (Gurobi or MOSEK) on the MATLAB path.

## 9. Build, Run, Test, and Reimplementation Guide

### Run & Test Commands (MATLAB)

```matlab
% 1. Register repository subsystems on the MATLAB path (from repo root)
addpath(genpath(pwd));

% 2. Execute MATLAB unit test suite (requires YALMIP + MOSEK)
results = runtests('ACC/testAACC.m');

% 3. Run analytical vs YALMIP residual cross-check and SDP active-set MWE
run('ACC/DC_checkcheck.m');
run('ACC/AC_MWE.m');

% 4. Run distributed algorithm benchmarks
run('ACC/DC_main.m');             % DC-OPF Active Constraint Consensus
run('ACC/time_ACC.m');            % ACC vs ACCA scalability timing (Gurobi)
run('CPA/DC_consensus.m');        % DC-OPF Consensus Penalty Algorithm
run('ADMM_consensus/main.m');     % 5-bus AC-OPF Consensus ADMM
run('IAPG/DC.m');                 % 24-hour DC-OPF IAPG comparison (Gurobi)
```

### Ordered Clean-Room Reimplementation Steps

1. **Core Utilities & Data Parsers**: Implement tolerance checks (`misc/all_close.m`), Frobenius inner products (`misc/FrobInProd.m`), vector-matrix reshaping (`vec`, `mat`), PSD and rank diagnostics (`is_psd`, `svd_rank`), directed random graph generator (`random_graph`), SDPA sparse parser (`sdplib/read_sdpa.m`), and MATPOWER case loader (`OPF_Solver/Data_Reader.m`).
2. **Power Grid & Wind Models**: Implement `networks/DC_model.m`, `networks/AC_model.m`, and `wind_model` (`wind/create_wind.m`, `wind/moves_TrM_forecast.m`, `wind/getScaleWP.m`) supporting `set_WPG_bus`, `generate`, `dummy`, `use_extremes`, and `slice`, plus `experiments/init_experiment.m`.
3. **Convex Formulations & Benchmarks**: Implement deterministic and scenario constraint builders, objectives, and analytical residual evaluators for DC-OPF (`ACC/DC_f_0.m`, `ACC/DC_f_obj.m`, `ACC/DC_f_ineq.m`, `ACC/DC_f_ineq_delta.m`, `ACC/DC_f_check.m`, `formulation_dc/DC_cons_det.m`, `formulation_dc/DC_cons_scen.m`), AC-OPF SDP (`ACC/AC_f_ineq.m`, `ACC/AC_f_check.m`, `formulation/AC_OPF.m`, `formulation/AC_check.m`), and synthetic SVM (`formulation_SVM/create_SVM.m`). Validate analytical residuals against solver checks as in `ACC/DC_checkcheck.m`.
4. **ACC & ACCA Solvers**: Implement `ACC/ACC.m`, `ACC/ACCA.m`, functional and cell-array variants (`ACC/ACCA_fcn.m`, `ACC/ACCA_fcn_cell.m`, `ACC/ACC_fcn_cell.m`), and stateful handle agents (`ACC/DC_agent.m`, `ACC/AC_agent.m`, `aACC/AC_agent.m`). Verify constraint-count reduction with `ACC/testAACC.m` and centralized equivalence on `ACC/DC_main.m` and `ACC/AC_main.m`.
5. **Alternative Distributed Algorithms**: Implement `CPA/DC_agent.m`, `CPA/AC_agent.m`, `CPA/AC_agent_P1.m`, `ADMM_consensus/ADMM_consensus_agent.m` (pre-compiled parametric solver), and incremental proximal methods (`IAPG/BIAPG.m`, `IAPG/IAPG.m`, `IAPG/IAPG_light.m`, `IAPG/IAPG_light_register.m`).
6. **Chordal Sparsity & Diagnostics**: Implement minimum-degree ordering (`OPF_Solver/Deg.m`), chordal fill-in (`OPF_Solver/Fill_In.m`), clique extraction (`misc/ELSclique.m`), sparse P1 SDP and ADMM (`P1_sparse/P1_sparse.m`, `admm_sparse/P1_admm.m`), PSD completion (`P1_sparse/completeW.m`, `multiarea/check_completeW.m`), and plotting diagnostics (`ACC/check_and_plot.m`).

### Grounded Source Provenance

- **Directly Inspected Files (37)**: `README.md`, `sdplib/README`, `ACC/ACC.m`, `ACC/ACCA.m`, `ACC/ACCA_add_initial.m`, `ACC/ACCA_fcn.m`, `ACC/ACCA_fcn2.m`, `ACC/ACCA_fcn_cell.m`, `ACC/ACC_agent.m`, `ACC/ACC_fcn_cell.m`, `ACC/AC_MWE.m`, `ACC/AC_agent.m`, `ACC/AC_f_check.m`, `ACC/AC_f_ineq.m`, `ACC/AC_main.m`, `ACC/DC_agent.m`, `ACC/DC_checkcheck.m`, `ACC/DC_f_0.m`, `ACC/DC_f_check.m`, `ACC/DC_f_ineq.m`, `ACC/DC_f_ineq_delta.m`, `ACC/DC_f_obj.m`, `ACC/DC_main.m`, `ACC/SVM_ACC.m`, `ACC/check_and_plot.m`, `ACC/randomSDP.m`, `ACC/testAACC.m`, `ACC/time_ACC.m`, `ADMM_consensus/ADMM_consensus_agent.m`, `ADMM_consensus/main.m`, `CPA/AC_agent.m`, `CPA/AC_agent_P1.m`, `CPA/AC_consensus.m`, `CPA/DC_agent.m`, `CPA/DC_consensus.m`, `IAPG/BIAPG.m`, `IAPG/DC.m`.
- **Tree-Indexed Supporting Files Cited**: `LICENSE`, `ACC/test_ACCA_ACOPF.m`, `ACC/test_ACCA_DC.m`, `ACC/test_ACCA_SDP.m`, `ACC/test_ACCA_SVM.m`, `ACC/old/AACC_old.m`, `ACC/figs/ACC_ACCA_2000.fig`, `aACC/AC_agent.m`, `aACC/AC_f_0.m`, `aACC/AC_f_check.m`, `aACC/AC_f_ineq.m`, `aACC/figs/accvscacc.m`, `CPA/figs/disagreement.m`, `CPA/figs/fig_AC_dispatch.m`, `CPA/figs/fig_DC_dispatch.m`, `IAPG/DC_batch.m`, `IAPG/IAPG.m`, `IAPG/IAPG2.m`, `IAPG/IAPG_batch.m`, `IAPG/IAPG_light.m`, `IAPG/IAPG_light2.m`, `IAPG/IAPG_light_register.m`, `IAPG/figs/iapg_ipg.m`, `IAPG/results/svm-iapg.fig`, `OPF_Solver/Data_Reader.m`, `OPF_Solver/Deg.m`, `OPF_Solver/Feasibility_Check.m`, `OPF_Solver/Fill_In.m`, `OPF_Solver/test_cases/case14.m`, `OPF_Solver/test_cases/case118.m`, `OPF_Solver/test_cases/case118cap_mod.m`, `OPF_Solver/test_cases/case2383wp.m`, `P1_sparse/P1_sparse.m`, `P1_sparse/agent.m`, `P1_sparse/check_sparsity.m`, `P1_sparse/completeW.m`, `admm_sparse/P1_admm.m`, `admm_sparse/P1_normal.m`, `admm_sparse/prepare_OPF.m`, `admm_sparse/prepare_OPF_RS.m`, `admm_sparse/figs/sparsity_pattern.m`, `experiments/experiment.m`, `experiments/init_experiment.m`, `formulation/AC_OPF.m`, `formulation/AC_OPF_complex.m`, `formulation/AC_active.m`, `formulation/AC_check.m`, `formulation/p4/feasible_set.m`, `formulation_SVM/SVM_compare.m`, `formulation_SVM/SVM_f.m`, `formulation_SVM/SVM_gradient_f.m`, `formulation_SVM/create_SVM.m`, `formulation_dc/DC.m`, `formulation_dc/DC_check.m`, `formulation_dc/DC_cons_det.m`, `formulation_dc/DC_cons_scen.m`, `images/sensitivityN.m`, `images/up_down.m`, `images/upperboundHelly.m`, `images/wind_scenarios.m`, `misc/Ac.m`, `misc/ELSclique.m`, `misc/FrobInProd.m`, `misc/all_close.m`, `multiarea/agent.m`, `multiarea/check_completeW.m`, `multiarea/main.m`, `multiarea/main_single.m`, `networks/AC_dry_model.m`, `networks/AC_model.m`, `networks/DC_model.m`, `networks/Deg.m`, `sdplib/CHANGELOG`, `sdplib/FORMAT`, `sdplib/arch0.dat-s`, `sdplib/read_sdpa.m`, `speeltuin/chordal_problem.m`, `speeltuin/psd_cone.m`, `speeltuin/psd_constraints.m`, `speeltuin/psdness.m`, `wind/create_wind.m`, `wind/getScaleWP.m`, `wind/getSystemData.m`, `wind/moves_TrM_forecast.m`, `zz_Vahab/CodingOPF/OPFMatpower.m`, `zz_Vahab/CodingOPF/OPFprogram30.m`, `zz_Vahab/CodingOPF/OPFprogramJ.m`, `zz_dc_old/DC_model.m`, `zz_dc_old/DC_opf.m`, `zz_dc_old/DC_opf_rs.m`.
- **Referenced Symbols (28)**: `ACC`, `ACCA`, `ACCA_fcn2`, `ACCA_fcn`, `ACCA_fcn_cell`, `ACC_agent`, `ACC_fcn_cell`, `AC_agent`, `AC_f_check`, `AC_f_ineq`, `DC_agent`, `DC_f_0`, `DC_f_check`, `DC_f_ineq`, `DC_f_ineq_delta`, `DC_f_obj`, `check_and_plot`, `randomSDP`, `cons_fcn`, `randsymmatrix`, `residuals_fcn`, `testAACC`, `setupOnce`, `testLessConstraintsThenACC`, `teardownOnce`, `ADMM_consensus_agent`, `AC_agent_P1`, `BIAPG`.