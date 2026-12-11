# Personal LaTeX Style Guide & Notational Conventions

This document is the authoritative style guide for all LaTeX files generated for theoretical physics projects (Master's thesis, reading notes, research memos, and papers). Any AI generating or editing LaTeX must follow these rules strictly without deviations.

---

## Part A — Universal Personal LaTeX Style

### 1. Document Architecture & Compiler

* **Compiler:** Always target `pdflatex`.
* **File Organization:**
  * **Thesis & Reading Notes:** Modular structure (`main.tex`, `preamble/`, `sections/`, `backmatter/`, `references.bib`).
  * **Short Research Memos (2–5 pages):** Single standalone `.tex` file.
* **Custom Macros Policy:**
  * **Body text:** Strictly **no custom math macros** (no `\dd`, `\Tr`, `\rhoc`, `\id`, etc.). Write pure, standard LaTeX so that snippets remain portable across documents with zero preamble conflicts.
  * **Preamble:** Moderate custom definitions are permitted *only* for structural/theorem-like environments (e.g., `definition`, `theorem`, `remark`, `example`).
* **Baseline Preamble Stack:**

  ```latex
  \usepackage[utf8]{inputenc}
  \usepackage[T1]{fontenc}
  \usepackage[english]{babel}
  \usepackage{amsmath, amssymb, amsthm}
  \usepackage{physics}
  \usepackage{geometry}
  \geometry{a4paper, top=2.5cm, bottom=2.5cm, left=2.5cm, right=2.5cm}
  \usepackage{xcolor}
  \usepackage{hyperref}
  \hypersetup{
      colorlinks=true,
      linkcolor=blue,
      filecolor=magenta,
      urlcolor=cyan,
  }
  \usepackage{graphicx, float}
  \usepackage{booktabs}
  \usepackage{fancyhdr}
  ```

  Do not use commands from packages that are not loaded in the preamble (e.g., do not use `\bm` or `\mathds` unless `bm` or `dsfont` is explicitly loaded).

---

### 2. Math Environments, Numbering & Cross-References

* **Inline Math:** ALWAYS use `\(...\)`. **NEVER** use `$...$`.
* **Unnumbered Display Math:** ALWAYS use `\[...\]`. **NEVER** use `$$...$$` and **NEVER** use `equation*`.
* **Numbered Display Math:** ALWAYS use `equation`.
* **Multi-line Equations:** ALWAYS use `aligned` inside `\[...\]` (if unnumbered) or inside `equation` (if numbered).
  * **Do NOT use `align` or `align*`.**
  * If a single equation wraps across multiple lines, use `aligned` inside `equation` (or `\[...\]`).
  * If two distinct equations each require their own number, place them in two separate `equation` environments.
  * If two closely related lines represent versions of the same relation under a single number, group them with `aligned` inside one `equation`.
  * **Do NOT use `gather`, `split`, or `multline`.**
* **Piecewise Functions:** Use `cases`.
* **Numbering Criterion (Selective):** Number key definitions, main results, and any intermediate steps that are referenced later in the text. Leave unreferenced algebraic steps unnumbered (`\[...\]`).
* **Hierarchical Numbering:** Use `\numberwithin{equation}{section}` (yielding `chapter.section.equation`, e.g., `(6.3.2)`, in book/thesis classes and `section.equation` in article classes).
* **Label Naming Convention:** Use descriptive `snake_case` with fixed prefixes:
  * `eq:`, `sec:`, `subsec:`, `fig:`, `tab:`, `def:`, `thm:`, `rem:`, `ex:`, `app:`.
  * Example: `\label{eq:gksl_master}`, `\label{sec:homodyne_monitoring}`.
* **Cross-References in Prose:**
  * **Equations:** Mathematical style using `\eqref{eq:...}` directly (no `Eq.~` prefix).
  * **Other Elements:** Full, lowercase words with a non-breaking space: `section~\ref{sec:...}`, `figure~\ref{fig:...}`, `table~\ref{tab:...}`, `appendix~\ref{app:...}` (capitalize only at the beginning of a sentence).

---

### 3. Typography of Mathematical Objects

* **Differentials & Derivatives:**
  * ALWAYS write `\mathrm{d}` for exact differentials and derivatives (e.g., `\frac{\mathrm{d}f}{\mathrm{d}t}`, `\mathrm{d}x`). **NEVER** use `\dd`, `\dv`, or `\pdv` from `physics`.
  * **Integrals:** Place the differential immediately after the integral sign with a thin space before the integrand: `\int \mathrm{d}x \, f(x)`.
* **Constants & Functions:**
  * **Imaginary unit:** Standard italic `i`.
  * **Exponentials:** Hybrid rule—use `e^{...}` for short exponents and `\exp(...)` for long or fractional exponents.
* **Operators, Matrices & Conjugates:**
  * **Quantum operators:** Selective hats—use `\hat{...}` for core dynamical/jump operators (e.g., `\hat{H}`, `\hat{c}`), and plain symbols without hats for density matrices (`\varrho`), projectors (`P`, `Q`), and unitaries (`U`).
  * **Identity operator:** ALWAYS `\mathbb{I}`.
  * **Vectors & matrices:** Context-dependent (no rigid global rule).
  * **Complex conjugate:** Overbar (`\bar{z}`, `\overline{W}`).
  * **Hermitian conjugate:** Dagger (`^\dagger`).
* **Traces & Averages:**
  * **Trace:** ALWAYS `\mathrm{Tr}` (do NOT use `\Tr` from `physics`).
  * **Quantum expectation value:** `\langle \cdot \rangle`.
  * **Stochastic / ensemble average:** `\mathbb{E}[\cdot]`, and compact noise-averaged state `\bar{\varrho}`.
* **Restricted Use of the `physics` Package:**
  * Use `physics` **ONLY** for `\ket{...}` and `\bra{...}`.
  * Write all other constructs explicitly in standard LaTeX: commutators `[A, B]`, anticommutators `\{A, B\}`, outer products `\ket{0}\bra{0}`, absolute values `|x|`, norms `\| \psi \|`, traces `\mathrm{Tr}`, and differentials `\mathrm{d}`.
* **Delimiters:** Use automatic sizing `\left ... \right` by default.
* **Greek Letter Preferences:**
  * Density matrices: ALWAYS `\varrho`.
  * `\varphi` vs. `\phi`: Prefer `\varphi` when choosing freely; both may coexist as distinct symbols when needed.
  * `\epsilon` vs. `\varepsilon`: Context-dependent.
* **Display Math Punctuation:** ALWAYS include grammatical punctuation at the end of display equations, preceded by a thin space: `\, ,` or `\, .` (e.g., `x = y \, .`).

---

### 4. Theorem-like Environments, Prose & Bibliography

* **Theorem-like Environments (`amsthm`):**
  * Allowed environments: `definition`, `theorem`, `remark`, `example`.
  * **Usage:** Use sparingly (as little as possible; prefer clean, flowing prose).
  * **Numbering:** Independent counters per section (e.g., `Definition 2.1`, `Remark 2.1`).
  * **Visual Self-Containment:** Distinguish italic (`plain` style for `theorem`) vs. upright (`definition` style for `definition`, `remark`, `example`). Mark the start and end clearly (e.g., standard QED box for `proof`, and a clean visual boundary or end-marker such as `\hfill $\diamond$` for self-contained remarks/examples/definitions).
* **Bibliography:** Use BibTeX with an external `references.bib` file.
* **Prose & Formatting Rules (AI Blacklist):**
  * **NEVER** use `$ ... $` or `$$ ... $$` (strictly `\(...\)` and `\[...\]`).
  * **NEVER** use em-dashes (`---`). Replace them with commas, parentheses, or colons.
  * **NEVER** use exclamation marks (`!`).
  * **NEVER** write words in ALL CAPS for emphasis.
  * **Avoid excessive boldface** in prose (use boldface moderately and only to introduce key technical terms).
  * **Use `\paragraph{...}` with restraint** (allowed for structure, never spammed every few lines).
  * **Description / Glossary Lists Pitfall:** Whenever an `\item[...]` label contains a closing square bracket `]`, ALWAYS wrap the entire label in curly braces `{...}` to prevent breaking LaTeX parsing (e.g., `\item[{\(\mathbb{E}[\,\cdot\,]\)}]`).

---
