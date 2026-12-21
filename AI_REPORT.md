> 🌐 **Language / Idioma:** **English** | [Versão em Português (RELATORIO_IA.md)](RELATORIO_IA.md)

# Technical Report: Transparency and Use of Artificial Intelligence
**Course:** Numerical Calculus 2 / Advanced Numerical Calculus (`MAT019DMC8M`)  
**Institution:** São Paulo State University (UNESP)  
**Project:** SVD as an X-Ray and Stabilizer for Newton's Method (Gauss–Newton & Tikhonov Regularization)  
**Author:** Gabriel C. de Carvalho (`Gabriel-Ciriaco`)

---

## 1. Academic Integrity Declaration and Methodology

This document provides a transparent, detailed, and ethical account of how Generative Artificial Intelligence tools were utilized as a Socratic mentor and technical copilot in a **pair-programming** workflow during this individual assignment.

The goal was never to outsource the work to an unassisted generator. Instead, the project followed an **interactive, mentor-guided workflow** (`/grill-me` scoping + step-by-step study and coding): the student explored course lecture slides, selected the mathematical connection (originating from their own reading of the Nonlinear Optimization slides), coded the core numerical functions and iteration loops in [svd_newton.ipynb](svd_newton.ipynb), and drove every scope decision, while the AI acted as a tutor for derivations, bug diagnostics, visualization layout, and prose polishing.

---

## 2. Original Work Developed by the Student

Throughout the construction of [svd_newton.ipynb](svd_newton.ipynb), the student independently conceived, coded, and validated the core mathematical and experimental workflow:

1. **Topic Discovery & Conceptual Scoping:**
   * Originated the central question while reading the Nonlinear Optimization lecture slides (`SistemasNaoLinearesOtimizacao_Aula.pdf`), noticing the link between **SVD / singular values** (`Autovalores_Aula.pdf`) and **ill-conditioning in Newton / Gauss–Newton**.
   * Decided via interactive scoping (`/grill-me`) to frame the notebook itself as both the executable experiment and the 5-section report, focusing deeply on **Gauss–Newton vs. Levenberg–Marquardt / Tikhonov Regularization** rather than diluting attention across too many unrelated experiments.
2. **Mathematical Modeling & Synthetic Experiment Setup:**
   * Defined the ill-conditioned two-exponential sum $g(t; x) = x_1 e^{x_2 t} + x_3 e^{x_4 t}$, residual `residuo(t, b, x)`, and analytical Jacobian `jacobiana(t, x)` on a 60-point grid ($t \in [0, 3]$, `seed = 42`, Gaussian noise $\sigma = 0.01$).
   * Computed the reduced SVD (`np.linalg.svd(A, full_matrices=False)`), verified $K(A) = 4{,}940.88$ vs. $K(A^T A) = 24{,}412{,}322.02 \approx K(A)^2$, and wrote the initial `passo_gn_svd` and `passo_lm_svd` step functions, overflow guard (`evitar_overflow`), and iterative comparison loops (`x_0 = [1.0, -0.5, 2.0, -2.0]`, `mu = 1e-2`).

---

## 3. Technical Diagnostics and AI-Assisted Refinements

During Socratic study sessions and live code review of [svd_newton.ipynb](svd_newton.ipynb), the AI assistant identified specific bugs and helped structure the visualizations and report narrative:

### 3.1. Finite-Difference Jacobian Check Bug
* **Identified Bug:** When verifying `jacobiana`, the student initially tried `np.gradient(g(t[:4], x_test), x_test)`, which differentiates the 1D output vector against the spacing of `x_test` rather than perturbing each parameter $x_j$ independently.
* **Resolution:** Explained how `np.gradient` behaves and provided the centered finite-difference perturbation formula $\frac{g(t; x + he_j) - g(t; x - he_j)}{2h}$ so the student could validate the partial derivatives.

### 3.2. Global-Variable Scope Bug in `passo_gn_svd` and `passo_lm_svd`
* **Identified Bug:** In the first version of `passo_gn_svd(A, r)` and `passo_lm_svd(A, r, mu)`, both functions referenced global `U, s, Vt` computed once at `x_true` instead of decomposing the matrix `A` passed at each iteration $x^{(k)}$.
* **Resolution:** Moved `U, s, Vt = np.linalg.svd(A, full_matrices=False)` inside both functions so every Gauss–Newton and Levenberg–Marquardt step uses the current local Jacobian.

### 3.3. Iteration Loop Shape & Variable Bugs
* **Identified Bug:** In the first comparison loop, the residual was written as `A - g(t, x_gauss)` (raising `ValueError: operands could not be broadcast together with shapes (60,4) (60,)`), the LM branch called `x_0` instead of `x_lm`, `x_0[:]` created a view rather than `.copy()`, and a shared `break` on overflow stopped LM as soon as Gauss–Newton diverged.
* **Resolution:** Diagnosed all four issues clearly so the student separated the GN and LM loops using `residuo(t, b, ...)`, revealing GN's overflow at iteration 11 (`|p| = 9.23e+17`) and LM's convergence to `phi = 1.7871e-03`.

### 3.4. Visualization Splitting, Scaling, and Report Prose
* **Figure Generation & Polish:** Built the plotting cells (`fig1a_espectro.png`, `fig1b_filtro.png`, `fig2a_perda.png`, `fig2b_ajuste.png`), split a large combined plotting cell into four focused cells per the student's readability preference, fixed Python `SyntaxWarning` escape sequences (`r"..."`), and added the 3-value $\mu \in \{10^{-8}, 10^{-2}, 10\}$ Tikhonov transition experiment (`fig3_efeito_mu.png`) with `ylim(1e-3, 1e4)` so the extreme `10^100` overflow of $\mu = 10^{-8}$ did not squash the $\mu = 10^{-2}$ and $\mu = 10$ curves.
* **Academic Prose & Repo Hygiene:** Improved the cohesion, coherence, and flow of the student's drafted Introduction, section placeholders, and student-written Conclusion (adapting the Conclusion into continuous prose paragraphs at the student's request), added `.gitignore`, and prepared bilingual documentation (`README.md`, `README_PT.md`, `AI_REPORT.md`, `RELATORIO_IA.md`).

---

## 4. What Was NOT Done by AI

To preserve academic authorship integrity:

* **No Black-Box Optimizers:** `scipy.optimize.least_squares` or similar black-box solvers were never used; every SVD decomposition, spectral filter, and optimization loop runs on explicit `numpy` linear algebra.
* **No Unverified Claims:** All condition numbers, singular values, iteration counts, and loss values reported in the notebook and READMEs come directly from executed Python outputs.
* **Student-Driven Scope & Structure:** Every major structural choice (topic selection, notebook-as-report format, Tikhonov depth over a second experiment, cell splitting, and paragraph-style conclusion) was decided by the student.

---

## 5. Responsibility Matrix

| Component / Stage | Student Role | AI Assistant Role |
| :--- | :--- | :--- |
| **Topic & Scope** | Proposed SVD + Newton from lecture slides; chose Tikhonov focus via `/grill-me`. | Mapped course slides, explained SVD/$K(A)$/Tikhonov step-by-step, and structured scope. |
| **Model & Core Functions** | Coded `g`, `modelo`, `residuo`, `jacobiana`, synthetic data, and SVD step formulas. | Caught `np.gradient` misuse, global `U, s, Vt` scope bug, and loop shape/copy bugs. |
| **Visualizations** | Defined figure structure (Fig. 1a/1b, 2a/2b) and requested cell splitting for readability. | Wrote Matplotlib code, fixed `SyntaxWarning` strings, and added the $\mu$ sweep (`fig3`). |
| **Report Writing & Docs** | Drafted the Introduction, Conclusion, and initial notebook text; requested prose-style paragraphs; managed Git workflow. | Refined cohesion and coherence of the student's text, structured the 5 sections in `svd_newton.ipynb`, created `.gitignore`, and wrote bilingual docs. |

---

## 6. Critical Reflection and Key Learnings

Using AI in Socratic *pair-programming* mode reinforced three key lessons:
1. **Spectral analysis unifies Numerical Calculus:** Seeing $K(A^T A) = K(A)^2$ and $p_{\text{LM}} = \sum \frac{\sigma_i}{\sigma_i^2 + \mu}(u_i^T r)v_i$ side by side connected Eigenvalues, Iterative Methods, and Nonlinear Optimization into a single coherent picture.
2. **Code review catches silent numerical bugs early:** Catching global-variable capture in `passo_gn_svd` and `np.gradient` misuse prevented misleading results before plotting.
3. **Parameter identifiability matters in practice:** Observing `x_lm = [1.355, -0.949, 1.641, -1.219]` match the true curve despite differing from `x_true = [2.0, -1.0, 1.0, -1.3]` made the practical meaning of a tiny singular value ($\sigma_4 \approx 1.15 \times 10^{-3}$) concrete.
