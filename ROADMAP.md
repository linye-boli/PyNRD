# ROADMAP.md

## Purpose

This file tracks what the project is building now, what comes next, and what is intentionally postponed.

---

## Phase 0 — Repository setup

### Goal

Create a stable repository skeleton that supports theory notes, implementation, tests, benchmarks, and tutorials.

### Deliverables

- repository structure finalized;
- `AGENTS.md` created;
- `ROADMAP.md` created;
- paper note template created;
- first tutorial placeholders created.

### Exit condition

A new contributor or coding agent can open the repository and understand where to place theory notes, solver code, tests, and tutorial content.

---

## Phase 1 — Minimal 2D 2T solver

### Goal

Implement the smallest meaningful baseline solver for 2D nonequilibrium grey radiation diffusion.

### Method target

- structured rectangular mesh;
- cell-centered finite volume;
- backward Euler;
- Picard iteration;
- simple stopping rule;
- benchmark-oriented output.

### Deliverables

- model definition for a 2T system;
- mesh and field containers;
- residual assembly for the implicit step;
- Picard solver driver;
- at least one simple benchmark case;
- tutorial: `01_first_2T_solver.md`.

### Exit condition

The repository can run one 2D 2T example end-to-end and produce a reproducible result.

---

## Phase 2 — Stronger nonlinear and linear solver stack

### Goal

Upgrade the minimal solver into a classical implicit baseline suitable for more serious tests.

### Method target

- same spatial discretization as Phase 1;
- second-order implicit time stepping;
- Newton or Picard-Newton;
- Krylov linear solver interface;
- optional damping or time-step control.

### Deliverables

- nonlinear residual/Jacobian interface;
- Newton or Picard-Newton driver;
- linear solver abstraction;
- benchmark comparison against Phase 1;
- tutorial: `02_picard_vs_newton.md`.

### Exit condition

The repository can compare Picard and Newton-type solves on the same benchmark problem.

---

## Phase 3 — Positivity and distorted mesh support

### Goal

Add a baseline that is more reliable on difficult 2D geometries and stronger nonlinear regimes.

### Method target

- monotone or positivity-preserving finite volume;
- distorted quadrilateral or polygonal meshes;
- physically admissible states enforced or checked.

### Deliverables

- distorted mesh data support;
- positivity-related flux or limiter implementation;
- regression tests for non-negativity or extremum behavior;
- tutorial: `03_positivity_preserving_baseline.md`.

### Exit condition

At least one distorted-mesh benchmark runs without obvious nonphysical negative states.

---

## Phase 4 — 3T extension

### Goal

Extend the code architecture from 2T to 3T without rewriting the repository from scratch.

### Method target

- 3T variable blocks;
- energy exchange terms among temperatures;
- benchmark cases that expose coupling stiffness.

### Deliverables

- 3T model class;
- 3T residual assembly;
- at least one 3T benchmark;
- tutorial: `04_first_3T_solver.md`.

### Exit condition

A minimal 3T case runs with the shared solver infrastructure.

---

## Phase 5 — Advanced features

### Candidate topics

- finite volume element (FVE);
- adaptive mesh refinement (AMR);
- moving mesh methods;
- multimaterial interface-aware schemes;
- multigroup radiation diffusion.

### Rule

No advanced feature enters the mainline before Phases 1–4 are stable and benchmarked.

---

## Reference papers by phase

### Phase 1–2

- Brown, Shumaker, Woodward (2005)
- Olson (2007)
- Yue, Yuan (2011)

### Phase 3

- Sheng, Yue, Yuan (2009)
- Su, Tang, Wu (2021)

### Phase 4

- Dai, Scannapieco (2015)
- Gao, Zhao, Li (2016)

### Phase 5

- Pernice, Philip (2006)
- Yang, Huang, Qiu (2015, 2019)
- Zhao et al. (2013)

---

## Explicitly postponed for now

- GPU optimization;
- distributed parallelism;
- GUI or web visualization;
- public API stabilization;
- packaging for PyPI;
- extensive performance tuning.

These are useful later, but they are not version `v0.x` priorities.
