# NRD Toolkit Starter

A starter repository for building a **numerical toolkit for nonlinear radiation diffusion (NRD)**, with emphasis on **2D two-temperature (2T)** and **three-temperature (3T)** models.

This starter repo is organized for three goals to evolve together:

1. **theory learning** from representative papers;
2. **baseline solver development** as a reusable toolkit;
3. **tutorial writing** that stays synchronized with the code.

## Initial scope

Version `v0.1` focuses on:

- 2D grey nonequilibrium radiation diffusion;
- 2T model first, then 3T extension;
- cell-centered finite volume on structured meshes;
- fully implicit time stepping;
- Picard baseline, then Newton / Picard-Newton;
- benchmark-driven validation.

## Recommended baseline methods

The first implementation wave is built around the following classical baselines:

- **B1:** structured mesh, cell-centered finite volume, backward Euler, Picard iteration;
- **B2:** same space discretization with second-order implicit time stepping and Newton-Krylov;
- **B3:** positivity-preserving / monotone finite volume on distorted or polygonal meshes;
- **B4:** finite volume element (FVE) on triangular or general 2D meshes.

## Repository layout

```text
nrd-toolkit-starter/
├─ AGENTS.md
├─ ROADMAP.md
├─ README.md
├─ pyproject.toml
├─ .gitignore
├─ docs/
│  ├─ theory/
│  ├─ tutorials/
│  └─ papers/
├─ papers/
│  ├─ pdf/
│  └─ bib/
├─ src/
│  └─ nrd_toolkit/
├─ tests/
│  ├─ unit/
│  ├─ integration/
│  └─ benchmarks/
├─ benchmarks/
├─ examples/
├─ notebooks/
└─ scripts/
```

## Suggested workflow

For each paper:

1. extract the PDE, unknowns, discretization, nonlinear solver, and benchmark cases;
2. decide what enters the toolkit now and what stays as theory reference;
3. implement the smallest reusable code unit;
4. add a numerical test or benchmark;
5. write or update a tutorial page.

## First papers to study

- Brown, Shumaker, Woodward (2005)
- Olson (2007)
- Yue, Yuan (2011)
- Sheng, Yue, Yuan (2009)
- Zhao et al. (2013)
- Dai, Scannapieco (2015)
- Gao, Zhao, Li (2016)
- Su, Tang, Wu (2021)

## Next action

Start with:

- `docs/theory/00_problem-definition.md`
- `docs/papers/_paper-note-template.md`
- `examples/README.md`
- `AGENTS.md`
- `ROADMAP.md`
