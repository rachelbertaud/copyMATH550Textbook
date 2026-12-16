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
