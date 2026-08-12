---
layout: post
title: "A Practical DFT Workflow: Moving Between CONQUEST, OpenMX, and VASP"
subtitle: Same physics, different input files — a checklist for setting up your first calculation
tags: [tutorial, DFT, first-principles]
author: Amran Yatmeidhy
---

First-principles calculations based on density functional theory (DFT) are the workhorse of
computational materials science, but every code package expects its inputs in a different shape.
Over the course of my work — pseudo-atomic-orbital calculations in
[CONQUEST](https://www.order-n.org/) and [OpenMX](https://www.openmx-square.org/), and
plane-wave calculations in [VASP](https://www.vasp.at/) — I've found it useful to think about
the setup in terms of a small number of physical choices that every code needs, regardless of
its specific keyword syntax. This post walks through that checklist.

### 1. Structure and pseudopotentials/basis

Every calculation starts with an atomic structure (lattice vectors + fractional or Cartesian
coordinates) and a description of each element's core/valence electrons:

- **VASP** uses PAW potentials shipped in the `POTCAR` library; you mostly just pick the
  right version (e.g. standard vs. "hard"/`_h`) for each element.
- **OpenMX** and **CONQUEST** use pseudo-atomic orbital (PAO) basis sets, where you additionally
  choose the number of radial basis functions per angular momentum channel (e.g. single-zeta vs.
  double-zeta polarized). This basis choice affects accuracy *and* cost much more directly than
  in a plane-wave code, so it's worth its own convergence test (Step 3).

### 2. Exchange-correlation functional

Pick a functional appropriate to the physics you're after — GGA-PBE is a reasonable default for
structural/magnetic properties, while systems with strong on-site correlation (e.g. transition-metal
oxides, some defect states) often need a Hubbard-U correction or a hybrid functional. Keep the
functional identical across codes if you intend to cross-check results between them; differences
in pseudopotential/basis construction alone are enough to introduce small discrepancies without
also changing the functional.

### 3. Convergence tests (do these before the "real" run)

Two convergence parameters matter in every code, even though they're named differently:

| Physical quantity | VASP | OpenMX / CONQUEST |
|---|---|---|
| Plane-wave / grid cutoff | `ENCUT` | grid cutoff (Ry) / integration grid spacing |
| Basis completeness | (built into PAW) | basis set size (SZ, DZP, ...) |
| Brillouin-zone sampling | `KSPACING` or explicit `KPOINTS` | k-point mesh in the input file |

Run a short series of single-point energy calculations sweeping each parameter until the total
energy (or the property you actually care about, e.g. magnetic anisotropy energy) changes by less
than your target tolerance. This is the single most common source of "my two codes disagree" bug
reports — always rule it out first.

### 4. SCF convergence and smearing

For metals or near-degenerate systems, choose an electronic smearing scheme (Methfessel-Paxton or
Gaussian smearing, e.g. `ISMEAR`/`SIGMA` in VASP) appropriate to whether you need accurate total
energies (small smearing, denser k-mesh) or just fast SCF convergence for geometry relaxation.
Set your SCF energy/density convergence threshold (e.g. `EDIFF` in VASP) tighter than the
precision you need in the final property — an order of magnitude tighter is a safe rule of thumb.

### 5. Relaxation vs. single-point

Decide up front whether you need a geometry relaxation (ionic + optionally cell relaxation) or a
single-point calculation on a fixed structure (e.g. for a rigid strain scan, which is how I set up
most of my Heusler-alloy strain-dependence calculations). Relaxation convergence criteria
(force tolerance, stress tolerance) should also be tightened relative to what you ultimately need,
for the same reason as SCF tolerance above.

### 6. Post-processing with ASE

I use the [Atomic Simulation Environment (ASE)](https://wiki.fysik.dtu.dk/ase/) as a common layer
on top of all three codes — it can read/write VASP `POSCAR`/`OUTCAR` files and has calculators or
I/O helpers for several other packages, so I keep structure generation, convergence-sweep
scripting, and result parsing in one Python codebase rather than rewriting it per code. This is
also where a lot of my more recent unsupervised-learning/dimensionality-reduction work on
simulation data starts — from ASE `Atoms` objects extracted straight out of the raw MD/relaxation
trajectories.

---

This is meant as a starting checklist, not a substitute for each code's manual — always check the
current documentation for exact keyword names and defaults, since these do change between
versions. I'll follow up with more specific posts (e.g. setting up a strain scan, or extracting
local structural descriptors for unsupervised defect analysis) under the
[Tutorials](/tutorials) tag.
