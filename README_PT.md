> 🌐 **Language / Idioma:** [English Version (README.md)](README.md) | **Português (Brasil)**

<div align="center">
	<h1>A SVD como Raio-X e Estabilizador do Método de Newton
		<br/>
		<sub>Gauss–Newton, Condicionamento $K(A^T A) = K(A)^2$ e Filtro Espectral de Tikhonov</sub>
	</h1>
	<h4>Uma investigação numérica em NumPy/Matplotlib conectando Autovalores/SVD, Condicionamento de Métodos Iterativos e Otimização Não-Linear — mostrando por que Gauss–Newton explode em ajustes mal condicionados e como Levenberg–Marquardt (Tikhonov) estabiliza cada direção seletivamente.</h4>
</div>

---

* **Implementação Pura em Python (`numpy`, `matplotlib`)**: Implementa Jacobiana analítica, passos reduzidos via SVD (`passo_gn_svd` e `passo_lm_svd`), proteção contra *overflow* e diagnóstico do filtro espectral sem depender de `scipy` ou otimizadores prontos.
* **Ponte Matemática Exata**: Prova por que montar as equações normais $A^T A$ eleva o condicionamento ao quadrado ($K(A^T A) = K(A)^2$) e decompõe o passo de Gauss–Newton como $p_{\text{GN}} = \sum_{i=1}^n \frac{u_i^T r}{\sigma_i} v_i$, expondo como um único valor singular pequeno ($\sigma_4 \approx 1{,}15 \times 10^{-3}$) explode o passo.
* **Levenberg–Marquardt = Regularização de Tikhonov**: Deriva $(A^T A + \mu I)p = A^T r$ a partir do subproblema linearizado regularizado $\min_p \|Ap - r\|_2^2 + \mu\|p\|_2^2$, chegando ao filtro $\frac{\sigma_i}{\sigma_i^2 + \mu}$ que interpola continuamente entre **Gauss–Newton** ($\mu \to 0$) e **Gradiente Descendente** ($\mu$ grande).
* **Evidência Numérica Concreta**: Em um ajuste exponencial de 60 pontos ($K(A) \approx 4.941 \implies K(A^T A) \approx 2{,}44 \times 10^7$), Gauss–Newton diverge com *overflow* na iteração 11 (`|p| = 9.23e+17`), enquanto LM ($\mu = 10^{-2}$) converge suavemente para `phi = 1.7871e-03`.
* **Metodologia e Transparência no Uso de IA**: Processo completo de *pair programming* socrático, diagnóstico de bugs e matriz de autoria documentados em [Português (RELATORIO_IA.md)](RELATORIO_IA.md) e [English (AI_REPORT.md)](AI_REPORT.md).

---

### Uso e Execução

#### 1. Configuração do Ambiente
Instale as duas bibliotecas utilizadas no projeto:

```bash
pip install numpy matplotlib
```

#### 2. Executando o Notebook-Relatório
Abra e execute [svd_newton.ipynb](svd_newton.ipynb) de cima para baixo (todas as seções exigidas pelo relatório e os experimentos em Python estão integrados no mesmo notebook, salvando as figuras em `figuras/`):

1. **Seções 1–3 (Teoria e Conexão)**: Tabela de notação unificada, SVD reduzida vs. equações normais ($K(A^T A) = K(A)^2$) e dedução do filtro espectral de Tikhonov $\frac{\sigma_i}{\sigma_i^2 + \mu}$.
2. **Seções 4.1–4.2 (Experimento GN vs. LM)**: Gera dados sintéticos ruidosos ($m = 60$, $t \in [0, 3]$, $\sigma_{\text{ruído}} = 0{,}01$) para $g(t; x) = x_1 e^{x_2 t} + x_3 e^{x_4 t}$ com taxas próximas ($x^* = [2{,}0, -1{,}0, 1{,}0, -1{,}3]$), analisa o espectro SVD e compara Gauss–Newton vs. Levenberg–Marquardt ($\mu = 10^{-2}$).
3. **Seção 4.3 (Varredura de $\mu$)**: Compara regularização fraca ($\mu = 10^{-8}$), ideal ($\mu = 10^{-2}$) e forte ($\mu = 10$) a partir do mesmo chute inicial $x^{(0)} = [1{,}0, -0{,}5, 2{,}0, -2{,}0]$.

---

### Visão Geral do Pipeline e Resultados

| Etapa | Conceito / Entrada | Método e Fórmula Principal | Resultado Observado |
| :--- | :--- | :--- | :--- |
| **1. Modelo Mal Condicionado** | $g(t; x) = x_1 e^{x_2 t} + x_3 e^{x_4 t}$ | Jacobiana analítica $A(x) \in \mathbb{R}^{60\times 4}$ | Taxas próximas deixam colunas quase colineares |
| **2. Raio-X via SVD** | `np.linalg.svd(A, full_matrices=False)` | $K(A) = \sigma_1/\sigma_4$, $K(A^T A) = K(A)^2$ | $\sigma_4 \approx 1{,}15 \times 10^{-3}$; $K(A) = 4.940{,}88$, $K(A^T A) = 2{,}44 \times 10^7$ |
| **3. Gauss–Newton (SVD)** | $p_{\text{GN}} = \sum \frac{u_i^T r}{\sigma_i} v_i$ | Amplificação de $1/\sigma_4 \approx 870\times$ no ruído | *Overflow* na iteração 11 (`\|p\| = 9.23e+17`) |
| **4. LM / Tikhonov ($\mu=10^{-2}$)** | $p_{\text{LM}} = \sum \frac{\sigma_i}{\sigma_i^2 + \mu}(u_i^T r)v_i$ | Ganho em $\sigma_4$ cai para $\approx 0{,}115$ (>7.500× menor) | Convergência suave (`phi = 1.7871e-03`) |
| **5. Transição em $\mu$** | $\mu \in \{10^{-8}, 10^{-2}, 10\}$ | Ponte contínua: GN $\leftrightarrow$ Gradiente Descendente | `1e-8` explode (it. 18); `1e-2` ideal; `10` lento (`5.4973e-03`) |

---

### Figuras Geradas

| Figura | Descrição |
| :--- | :--- |
| [fig1a_espectro.png](figuras/fig1a_espectro.png) | Valores singulares $\sigma_1 \dots \sigma_4$ de $A(x^*)$ em escala log, destacando $\sigma_4 \approx 1{,}15 \times 10^{-3}$ e $K(A^T A) \approx K(A)^2$. |
| [fig1b_filtro.png](figuras/fig1b_filtro.png) | Curvas do filtro espectral: $1/\sigma$ (GN) vs. $\frac{\sigma}{\sigma^2 + \mu}$ (LM, $\mu = 10^{-2}$) com os 4 valores singulares reais marcados. |
| [fig2a_perda.png](figuras/fig2a_perda.png) | Histórico da perda $\varphi(x^{(k)})$: GN oscila até o *overflow* na iteração 11 enquanto LM estabiliza em ~4 passos. |
| [fig2b_ajuste.png](figuras/fig2b_ajuste.png) | Ajuste da curva: $x_{\text{LM}} \approx [1{,}355, -0{,}949, 1{,}641, -1{,}219]$ difere de $x^*$, mas reproduz a curva verdadeira (identificabilidade). |
| [fig3_efeito_mu.png](figuras/fig3_efeito_mu.png) | Transição de Tikhonov para $\mu \in \{10^{-8}, 10^{-2}, 10\}$ mostrando instabilidade, amortecimento ideal e lentidão tipo Gradiente. |

> **Conclusão Central:** A mesma SVD usada em compressão de imagens e PCA funciona como bisturi de diagnóstico e estabilização na otimização não-linear: quando $\sigma_n$ é pequeno, montar $A^T A$ eleva a perda de condicionamento ao quadrado, enquanto a regularização de Tikhonov ($\mu I$) filtra seletivamente apenas as direções críticas sem distorcer as direções bem condicionadas.

---

### Estrutura do Projeto

```text
.
├── svd_newton.ipynb              # Notebook-relatório executável completo (5 seções obrigatórias)
├── figuras/                      # Gráficos em alta resolução (300 dpi) gerados pelo notebook
├── README.md                     # Documentação do projeto (Inglês)
├── README_PT.md                  # Documentação do projeto (Português)
├── AI_REPORT.md                  # Relatório de Transparência e Metodologia de IA (Inglês)
├── RELATORIO_IA.md               # Relatório de Transparência e Metodologia de IA (Português)
├── Trabalho_Conexoes_CN2.pdf     # Enunciado oficial do trabalho
└── .gitignore                    # Exclui arquivos temporários de Python/Jupyter/SO/LaTeX
```

---

### Metodologia e Transparência no Uso de IA

Este projeto inclui um relatório acadêmico detalhando como ferramentas de Inteligência Artificial Generativa foram utilizadas em modo *pair programming* socrático para orientação teórica, diagnóstico de bugs e revisão de texto.

Leia o relatório completo em [Português (RELATORIO_IA.md)](RELATORIO_IA.md) ou em [English (AI_REPORT.md)](AI_REPORT.md).

---

## Autor ✨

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
