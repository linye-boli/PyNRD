# AGENTS.md

## Project identity

This repository is for building a **numerical toolkit for nonlinear radiation diffusion (NRD)**, especially **2D two-temperature (2T)** and **three-temperature (3T)** models.

The project has three coupled outputs:

1. reusable solver code;
2. benchmark and validation cases;
3. tutorial-style documentation for learning.

## Current stage

The repository is in the **starter phase**.

Current priority order:

1. make the repository structure stable;
2. implement a minimal 2D 2T solver;
3. validate the minimal solver on simple benchmark cases;
4. expand to stronger nonlinear solvers and then to 3T.

## Near-term numerical focus

Until the roadmap changes, prefer the following baseline sequence:

### Baseline B1

- 2D grey nonequilibrium radiation diffusion;
- structured rectangular mesh;
- cell-centered finite volume;
- backward Euler time discretization;
- Picard iteration for nonlinear terms.

### Baseline B2

- same spatial discretization as B1;
- higher-order implicit time discretization;
- Newton or Picard-Newton nonlinear solver;
- Krylov-based linear solve.

### Baseline B3

- positivity-preserving or monotone finite volume;
- distorted, polygonal, or multimaterial meshes.

### Baseline B4

- finite volume element (FVE) for general 2D meshes;
- used after B1 and B2 are stable.

## Working rules

1. Keep the code **modular**. Do not couple PDE definition, discretization, nonlinear iteration, and linear solve into one file.
2. Prefer **small, reviewable changes**.
3. Do not add new third-party dependencies unless clearly justified in the task summary.
4. When changing numerical behavior, update:
   - at least one test;
   - one example or benchmark;
   - one tutorial or theory note if the behavior affects learning material.
5. Do not silently change notation. Keep symbols and variable names consistent with repository docs.
6. Preserve a clean path from theory to code:
   - model definition -> discrete residual -> nonlinear solver -> benchmark.
7. Favor clarity over premature optimization.

## File responsibilities

- `docs/theory/`: stable concept notes and model definitions.
- `docs/tutorials/`: learner-facing walkthroughs.
- `docs/papers/`: implementation-oriented paper notes, not generic summaries.
- `examples/`: small runnable demonstrations.
- `benchmarks/`: reproducible validation cases and comparison scripts.
- `tests/`: automated correctness checks.
- `src/nrd_toolkit/models/`: PDE and constitutive model definitions.
- `src/nrd_toolkit/discretization/`: spatial discretizations and discrete operators.
- `src/nrd_toolkit/time_integrators/`: backward Euler and later higher-order implicit methods.
- `src/nrd_toolkit/nonlinear/`: Picard, Newton, Picard-Newton, damping, and stopping rules.
- `src/nrd_toolkit/linear/`: linear solver wrappers and preconditioner interfaces.
- `src/nrd_toolkit/cases/`: benchmark case setup and parameter packs.

## Expected development pattern

For feature work, follow this order when possible:

1. define or update the mathematical model;
2. add or update the discrete residual interface;
3. implement the solver component;
4. add a minimal benchmark or regression test;
5. update tutorial or theory docs.

## Paper note format

When creating a paper note in `docs/papers/`, use the repository template and keep it implementation-oriented. Every paper note should answer:

1. What PDE or PDE system is solved?
2. What are the unknowns?
3. What is the space discretization?
4. What is the time discretization?
5. How is nonlinearity handled?
6. How are linear subproblems solved?
7. What physical properties are preserved?
8. Which benchmark cases are relevant to this repository?
9. What should enter the toolkit now?
10. What should remain only as a later reference?

## Guardrails for generated code

- Avoid placeholder numerics that look finished but are not mathematically meaningful.
- Prefer explicit TODO markers over fake completeness.
- If a method is only scaffolded, state clearly what is missing.
- Do not claim convergence, stability, or positivity unless the implementation really enforces or tests it.

## Documentation style

- Write concise technical English in repository files.
- Distinguish clearly between **implemented**, **planned**, and **reference-only** methods.
- Tutorials should explain: problem, motivation, algorithm chain, code location, and validation steps.

## Priority when conflicts appear

Use this order:

1. numerical correctness;
2. reproducibility;
3. repository clarity;
4. convenience.
