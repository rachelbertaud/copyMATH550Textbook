# CONTEXT — Numerical Solutions to Partial Differential Equations

LaTeX source for a zero-textbook-cost textbook, *Numerical Solutions to Partial
Differential Equations*, by Brennan Sprinkle and Rachel Bertaud (MATH 550,
publication year 2026). Compiled with `latexmk main.tex`; also builds on
Overleaf with no extra configuration.

## File organization

- `main.tex` — entry point; declares packages, a custom `remark` box, and
  `\include`s each chapter in order.
- `tstextbook.cls` — custom document class (based on the Typesetters.se free
  textbook template; `book` class, 11pt, twoside). Defines the color palette
  (`tsorange2`, `tssteelblue`, etc.), chapter banner graphics, per-chapter
  minitoc, TOC styling, and boxed theorem environments.
- `bibliography.bib` — biblatex/biber references.
- **Each chapter lives in its own top-level folder** with three sub-parts:
  - `text.tex` — the chapter content
  - `images/` — all figures (PDF/PNG/JPG) referenced by that chapter
  - `code/` — companion scripts in **both Python and MATLAB**
    (e.g. `FDM/code/laplacian_2d_assembly.{py,m}`)
- Chapter order: `Plots` → `FDM` → `StaggeredGrids` → `GMRES` → `IBM` →
  `timeStepping`, then appendix, bibliography, index.

## Structural conventions inside chapters

- `\chapter{Title}` + `\label{chpt:xxx}`, then `\section`/`\subsection` with
  labels like `sec:...`; cross-references via `Chapter~\ref{...}`,
  `Section~\ref{...}`, `Equation~\eqref{...}`.
- Boxed environments from the class: `theorem`, `definition`, `lemma`,
  `example`, `exercise`, `problem`, `programming` (computer exercise),
  `engapps`, `newproof`, plus `remark` (orange-tinted mdframed box defined in
  `main.tex`).
- Heavy use of `\index{...}` (makeidx) for the back-of-book index.
- Math style: `amsmath` `equation`/`align`, `\mathcal{O}` for truncation
  error, bold vectors (`\mathbf{u}`), and a consistent "compass notation"
  (P, E, W, N, S, T, B for stencil neighbors).
- Figures use `\includegraphics` with `page=` for multi-page PDFs;
  placeholders via `\TSfigplaceholder` / `\IBfigplaceholder` where figures
  are not yet made.
- Code listings via `lstlisting` (custom `mystyle` for Python) and
  `matlab-prettifier` with `"` as inline shorthand.

## Diction and pedagogical style

- Conversational but precise second-person plural ("we"): "Let's consider…",
  "In this chapter, we will…".
- Motivation-first: each chapter opens with why the topic matters (e.g. time
  stepping opens with the accuracy vs. stability trade-off; GMRES opens with
  why direct solvers fail in 3D), often with a concrete physical analogy
  (drunk random walk → diffusion equation).
- Accessible and inclusive: the Plots chapter devotes real estate to
  colorblind-safe colormaps, grayscale, alt-text, font matching, and
  symbol-vs-curve conventions, framed as class standards.
- Cross-referenced and cumulative: later chapters explicitly reuse earlier
  machinery ("Everything we need… has appeared in earlier chapters").
- Exercise-embedded: short `exercise` boxes appear inline, and code files ship
  with `### IMPLEMENT: …` stubs for students.
- Short paragraphs, frequent display equations, and `remark` boxes for
  clarifications (e.g. defining "immersed boundary" vs. domain boundary).

## Reference notes (uploaded PDFs)

Six informal lecture-note PDFs were uploaded as source material. They are
handwritten/lecture-style (MATH 550, Colorado School of Mines, plus one
Bayesian statistics lecture) — use them for derivations, examples, and
intuition when writing chapter text, not as prose to copy verbatim.

- **Core MATH 550 lecture notes** (20 pp.) — the full course arc: collocation
  vs. Galerkin; finite difference on periodic grids (circulant Laplacian),
  2D via Kronecker products, GMRES solves; finite elements (weak form, `S α =
  M f`, locally supported basis); pseudo-spectral/FFT methods; staggered
  (type-2) grids for Neumann BCs; Poisson/electrostatics with regularized
  delta functions and immersed-boundary kernel properties; time integration
  (FE/BE/CN, `τ = Δt/Δx² ≤ 1/2` explicit limit, LU/Cholesky, multigrid,
  sparse permutations); truncation vs. global error, 0-stability, Lax
  equivalence, absolute stability regions, FE vs. BE modified equations,
  operator splitting, exponential integrators (ETDRK4, Kassam–Trefethen
  Cauchy-integral trick). → supports `FDM/`, `StaggeredGrids/`, `GMRES/`,
  `IBM/`, `timeStepping/`.
- **Intro PDE overview "Paul's notes"** (10 pp.) — the three classic PDEs
  (wave/heat/Laplace), reaction-diffusion and pattern formation, FD stencil
  `{u(N)+u(S)+u(E)+u(W)−4u(0)} h⁻²`, FEM on arbitrary meshes,
  Kuramoto–Sivashinsky. → supports `Plots/` and `FDM/` background.
- **Time-integration notes** (4 pp.) — side-by-side FE/BE/CN/predictor-
  corrector/explicit midpoint; exponential integrators for `u̇ = Au + B(u)`
  (KdV via FFT), `A⁻¹(e^{ΔtA} − I)` by Taylor series or Cauchy integral.
  → `timeStepping/`.
- **Fourier/spectral details** (5 pp.) — aliasing and the Nyquist mode
  (`Y_{N/2} cos(Nx/2)`), trig projection vs. interpolation, dealiasing by
  zero-padding to `2N` (or `3N/2`), FFT convolution property.
  → `timeStepping/` pseudo-spectral sections and FFT conventions in `code/`.
- **IMEX "threat level" notes** (2 pp.) — nonlinear PDEs ranked for IMEX
  treatment: KPP, Allen-Cahn, Gray-Scott (low); KdV, NLS, Monge-Ampère,
  Eikonal (medium/high). → `timeStepping/` motivation for IMEX/splitting.
- **Bayesian model comparison lecture** (7 pp.) — ELPD via LOO
  cross-validation, posterior predictive checks, MAE metrics, MLR with
  categorical predictors and interaction terms, bias-variance tradeoff.
  → not tied to a PDE chapter; reference only if a stats appendix is added.

When adding new content from these notes, map it to the closest existing
chapter folder first, and keep the chapter's `text.tex` and `code/` scripts
in sync.
