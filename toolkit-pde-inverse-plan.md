# PDE-Inverse Toolkit Implementation Plan

## Status: Not Started

**Prerequisite:** SciAi framework must be tested end-to-end before building this toolkit.

## Context

First domain-specific toolkit for SciAi, demonstrating the plugin system. Provides vocabulary, methods, diagnostics, and experiment templates for PDE-constrained inverse problems (specifically electrochemical systems with Poisson-Nernst-Planck equations).

## Files (7)

```
toolkits/pde-inverse/
├── TOOLKIT.md                         # Index file — loaded by agents for domain context
├── vocabulary.md                      # Domain terms (Debye length, Butler-Volmer, adjoint, overpotential, etc.)
├── methods.md                         # Standard methods (FEM, adjoint-gradient, L-BFGS-B, MMS, POD-RBF surrogates)
├── diagnostics.md                     # Common checks (convergence order, gradient verification via FD, identifiability analysis)
└── templates/
    ├── convergence-study.md           # Experiment template for mesh/h-convergence studies
    └── parameter-recovery.md          # Experiment template for synthetic parameter recovery
```

## Installation

After framework is built:
```bash
sci-tools.py toolkit install pde-inverse --source sciai/toolkits/pde-inverse/
```

This copies the toolkit to `.research/toolkits/pde-inverse/` and registers it in MANIFEST.json.

## Content Outline

### TOOLKIT.md
- Domain: PDE-constrained inverse problems for electrochemical systems
- Key equations: PNP (Poisson-Nernst-Planck), Butler-Volmer kinetics
- Forward solver: Firedrake (FEM)
- Inverse method: Adjoint-based gradient + L-BFGS-B
- Surrogate: POD-RBF and neural network ensembles
- Links to vocabulary.md, methods.md, diagnostics.md

### vocabulary.md
- Debye length, Butler-Volmer, overpotential, exchange current density
- Adjoint state, reduced gradient, Tikhonov regularization
- POD (Proper Orthogonal Decomposition), RBF (Radial Basis Function)
- IV curve, cathodic/anodic branch, limiting current

### methods.md
- FEM discretization (Firedrake, CG elements)
- Adjoint-gradient computation
- L-BFGS-B optimization with bounds
- Method of Manufactured Solutions (MMS) for verification
- POD-RBF surrogate construction
- Neural network ensemble surrogate

### diagnostics.md
- Mesh convergence order verification (expected rates for CG1, CG2)
- Gradient consistency check (adjoint vs finite difference)
- Parameter identifiability analysis
- Multi-start basin analysis
- Surrogate fidelity assessment (worst-case IV overlay)

### templates/convergence-study.md
- Pre-filled experiment template for h-refinement studies
- Parameters: mesh levels, element order, manufactured solution
- Success criteria: observed rate matches theoretical rate within tolerance

### templates/parameter-recovery.md
- Pre-filled experiment template for synthetic data recovery
- Parameters: true parameters, noise levels, optimizer settings, multi-start count
- Success criteria: relative error < threshold, gradient consistency, basin coverage
