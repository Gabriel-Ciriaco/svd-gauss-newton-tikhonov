> 🌐 **Language / Idioma:** **English** | [Versão em Português (README_PT.md)](README_PT.md)

<div align="center">
	<h1>SVD as an X-Ray &amp; Stabilizer for Newton's Method
		<br/>
		<sub>Gauss–Newton, Conditioning K(A^T A) = K(A)^2, and Tikhonov Spectral Filtering</sub>
	</h1>
	<h4>A pure NumPy/Matplotlib numerical investigation connecting Eigenvalues/SVD, Iterative Conditioning, and Nonlinear Optimization — showing why Gauss–Newton explodes on ill-conditioned fits and how Levenberg–Marquardt (Tikhonov) cures it direction by direction.</h4>
</div>

---

* **Pure From-Scratch Implementation (`numpy`, `matplotlib`)**: Implements analytical Jacobians, reduced SVD steps (`passo_gn_svd` and `passo_lm_svd`), overflow guards, and spectral filter diagnostics without `scipy` or black-box optimizers.
* **Exact Mathematical Bridge**: Proves why forming normal equations $A^T A$ squares the condition number ($K(A^T A) = K(A)^2$) and decomposes the Gauss–Newton step as $p_{\text{GN}} = \sum_{i=1}^n \frac{u_i^T r}{\sigma_i} v_i$, exposing why a single tiny singular value ($\sigma_4 \approx 1.15 \times 10^{-3}$) blows up the step.
* **Levenberg–Marquardt = Tikhonov Regularization**: Derives $(A^T A + \mu I)p = A^T r$ from the Tikhonov-regularized linearized subproblem $\min_p \|Ap - r\|_2^2 + \mu\|p\|_2^2$, yielding the spectral filter $\frac{\sigma_i}{\sigma_i^2 + \mu}$ that continuously interpolates between **Gauss–Newton** ($\mu \to 0$) and **Gradient Descent** (large $\mu$).
* **Concrete Numerical Evidence**: On a 60-point ill-conditioned two-exponential fit ($K(A) \approx 4{,}941 \implies K(A^T A) \approx 2.44 \times 10^7$), Gauss–Newton diverges with overflow at iteration 11 (`|p| = 9.23e+17`), while LM ($\mu = 10^{-2}$) converges smoothly to `phi = 1.7871e-03`.
* **AI Methodology & Transparency**: Full Socratic pair-programming workflow, technical bug diagnostics, and authorship matrix documented in [English (AI_REPORT.md)](AI_REPORT.md) and [Português (RELATORIO_IA.md)](RELATORIO_IA.md).

---

### Usage

#### 1. Environment Setup
Install the two lightweight libraries used in the notebook:

```bash
pip install numpy matplotlib
```

#### 2. Running the Report & Experiments Notebook
Open and execute [svd_newton.ipynb](svd_newton.ipynb) top-to-bottom (all explanatory report sections and Python experiments live in the same executable notebook, and figures are saved automatically to `figuras/`):

1. **Sections 1–3 (Theory & Connection)**: Unified notation table, reduced SVD vs. normal equations ($K(A^T A) = K(A)^2$), and derivation of the Tikhonov spectral filter $\frac{\sigma_i}{\sigma_i^2 + \mu}$.
2. **Sections 4.1–4.2 (GN vs. LM Experiment)**: Generates noisy synthetic data ($m = 60$, $t \in [0, 3]$, $\sigma_{\text{noise}} = 0.01$) for $g(t; x) = x_1 e^{x_2 t} + x_3 e^{x_4 t}$ with close decay rates ($x^* = [2.0, -1.0, 1.0, -1.3]$), inspects the SVD spectrum, and runs Gauss–Newton vs. Levenberg–Marquardt ($\mu = 10^{-2}$).
3. **Section 4.3 ($\mu$ Transition Sweep)**: Compares weak ($\mu = 10^{-8}$), balanced ($\mu = 10^{-2}$), and strong ($\mu = 10$) Tikhonov regularization from the same starting point $x^{(0)} = [1.0, -0.5, 2.0, -2.0]$.

---

### Pipeline & Mathematical Overview

| Stage | Concept / Input | Key Method & Formula | Observed Output |
| :--- | :--- | :--- | :--- |
| **1. Ill-Conditioned Model** | $g(t; x) = x_1 e^{x_2 t} + x_3 e^{x_4 t}$ | Analytical Jacobian $A(x) \in \mathbb{R}^{60\times 4}$ | Close rates make columns nearly collinear |
| **2. SVD X-Ray** | `np.linalg.svd(A, full_matrices=False)` | $K(A) = \sigma_1/\sigma_4$, $K(A^T A) = K(A)^2$ | $\sigma_4 \approx 1.15 \times 10^{-3}$; $K(A) = 4{,}940.88$, $K(A^T A) = 2.44 \times 10^7$ |
| **3. Gauss–Newton (SVD)** | $p_{\text{GN}} = \sum \frac{u_i^T r}{\sigma_i} v_i$ | $1/\sigma_4 \approx 870\times$ noise amplification | Overflow at iteration 11 (`\|p\| = 9.23e+17`) |
| **4. LM / Tikhonov ($\mu=10^{-2}$)** | $p_{\text{LM}} = \sum \frac{\sigma_i}{\sigma_i^2 + \mu}(u_i^T r)v_i$ | Gain at $\sigma_4$ drops to $\approx 0.115$ (>7,500× smaller) | Smooth convergence (`phi = 1.7871e-03`) |
| **5. Tikhonov Sweep** | $\mu \in \{10^{-8}, 10^{-2}, 10\}$ | Continuous bridge: GN $\leftrightarrow$ Gradient Descent | `1e-8` overflows (it. 18); `1e-2` optimal; `10` slow (`5.4973e-03`) |

---

### Key Results & Visualizations

| Figure | Description |
| :--- | :--- |
| [fig1a_espectro.png](figuras/fig1a_espectro.png) | Singular values $\sigma_1 \dots \sigma_4$ of $A(x^*)$ on log scale showing $\sigma_4 \approx 1.15 \times 10^{-3}$ and $K(A^T A) \approx K(A)^2$. |
| [fig1b_filtro.png](figuras/fig1b_filtro.png) | Spectral filter curves: $1/\sigma$ (GN) vs. $\frac{\sigma}{\sigma^2 + \mu}$ (LM, $\mu = 10^{-2}$) with the 4 real singular values marked. |
| [fig2a_perda.png](figuras/fig2a_perda.png) | Loss history $\varphi(x^{(k)})$: GN oscillates wildly until overflow at iteration 11 while LM stabilizes in ~4 steps. |
| [fig2b_ajuste.png](figuras/fig2b_ajuste.png) | Curve fit: $x_{\text{LM}} \approx [1.355, -0.949, 1.641, -1.219]$ differs from $x^*$ yet matches the true curve (identifiability). |
| [fig3_efeito_mu.png](figuras/fig3_efeito_mu.png) | Tikhonov transition across $\mu \in \{10^{-8}, 10^{-2}, 10\}$ showing instability, optimal damping, and Gradient-like slowness. |

> **Key Takeaway:** The same SVD used for image compression and PCA acts as a precision diagnostic and stabilizer for nonlinear optimization: when $\sigma_n$ is tiny, forming $A^T A$ squares the conditioning loss, while Tikhonov regularization ($\mu I$) selectively suppresses only the ill-conditioned directions without distorting well-conditioned ones.

---

### Project Structure

```text
.
├── svd_newton.ipynb              # Complete executable report & experiments (5 required sections)
├── figuras/                      # High-resolution (300 dpi) plots generated by the notebook
├── README.md                     # Project documentation (English)
├── README_PT.md                  # Documentação do projeto (Português)
├── AI_REPORT.md                  # AI Transparency & Methodology Report (English)
├── RELATORIO_IA.md               # Relatório de Transparência e Metodologia de IA (Português)
├── Trabalho_Conexoes_CN2.pdf     # Official assignment specification
└── .gitignore                    # Excludes Python/Jupyter/OS/LaTeX temporary artifacts
```

---

### AI Transparency & Methodology

This project includes a transparent academic report detailing how Generative AI was used in Socratic *pair-programming* mode for conceptual guidance, bug diagnostics, and text refinement.

Read the full report in [English (AI_REPORT.md)](AI_REPORT.md) or in [Português (RELATORIO_IA.md)](RELATORIO_IA.md).

---

## Author ✨

<table>
	<tr>
		<td align="center">
			<a href="https://github.com/Gabriel-Ciriaco">
				<img src="https://avatars.githubusercontent.com/u/66225865" width="100px;" alt=""/>
				<br>
				<sub>
					<b>Gabriel C. de Carvalho</b>
				</sub>
		</td>
	</tr>
</table>
