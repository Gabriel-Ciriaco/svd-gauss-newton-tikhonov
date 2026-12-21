> 🌐 **Language / Idioma:** [English Version (AI_REPORT.md)](AI_REPORT.md) | **Português (Brasil)**

# Relatório Técnico de Transparência e Uso de Inteligência Artificial
**Disciplina:** Cálculo Numérico 2 / Cálculo Numérico Avançado (`MAT019DMC8M`)  
**Instituição:** Universidade Estadual Paulista (UNESP)  
**Projeto:** A SVD como Raio-X e Estabilizador do Método de Newton (Gauss–Newton e Regularização de Tikhonov)  
**Autor:** Gabriel C. de Carvalho (`Gabriel-Ciriaco`)

---

## 1. Declaração de Integridade Acadêmica e Metodologia

Este documento relata de forma transparente, detalhada e ética como ferramentas de Inteligência Artificial Generativa (atuando como mentor socrático e copiloto técnico em modo *pair programming*) foram utilizadas durante o desenvolvimento deste trabalho individual.

O objetivo nunca foi delegar o trabalho a um gerador automático sem compreensão humana. Pelo contrário, o projeto seguiu um **fluxo iterativo guiado por diálogo** (definição de escopo via `/grill-me`, estudo guiado dos slides e codificação passo a passo): o aluno explorou os materiais da disciplina, propôs a conexão matemática a partir da própria leitura dos slides de Otimização, implementou as funções numéricas e os laços iterativos em [svd_newton.ipynb](svd_newton.ipynb) e tomou todas as decisões de recorte, enquanto a IA atuou como tutora nas deduções, diagnóstico de bugs, formatação visual e revisão redacional.

---

## 2. O que foi Desenvolvido Originalmente pelo Aluno

Ao longo da construção de [svd_newton.ipynb](svd_newton.ipynb), o aluno concebeu, codificou e conduziu de forma autoral a estrutura do trabalho:

1. **Escolha do Tema e Recorte Conceitual:**
   * Levantou a ideia central ao ler os slides de Sistemas Não-Lineares e Otimização (`SistemasNaoLinearesOtimizacao_Aula.pdf`), conectando **SVD / valores singulares** (`Autovalores_Aula.pdf`) com **mal-condicionamento em Newton / Gauss–Newton**.
   * Decidiu, em alinhamento socrático (`/grill-me`), utilizar o próprio notebook como experimento e relatório completo nas 5 seções obrigatórias, aprofundando em **Gauss–Newton vs. Levenberg–Marquardt / Regularização de Tikhonov** em vez de dispersar o foco em múltiplos experimentos desconexos.
2. **Modelagem Matemática e Montagem do Experimento:**
   * Definiu o modelo exponencial mal condicionado $g(t; x) = x_1 e^{x_2 t} + x_3 e^{x_4 t}$, o resíduo `residuo(t, b, x)` e a Jacobiana analítica `jacobiana(t, x)` em 60 pontos ($t \in [0, 3]$, `seed = 42`, ruído gaussiano $\sigma = 0{,}01$).
   * Calculou a SVD reduzida (`np.linalg.svd(A, full_matrices=False)`), verificou $K(A) = 4.940{,}88$ vs. $K(A^T A) = 24.412.322{,}02 \approx K(A)^2$ e escreveu as funções iniciais `passo_gn_svd` e `passo_lm_svd`, a trava `evitar_overflow` e os laços de comparação (`x_0 = [1.0, -0.5, 2.0, -2.0]`, `mu = 1e-2`).

---

## 3. Diagnóstico Técnico de Falhas e Refinamentos Apoiados por IA

Durante o estudo guiado e a revisão de código de [svd_newton.ipynb](svd_newton.ipynb), a IA identificou bugs pontuais e apoiou a organização visual e textual:

### 3.1. Erro na Verificação por Diferenças Finitas (`np.gradient`)
* **Problema Identificado:** Ao testar a Jacobiana analítica, o aluno tentou usar `np.gradient(g(t[:4], x_test), x_test)`, que deriva o vetor 1D de saída pelo espaçamento de `x_test` em vez de perturbar cada parâmetro $x_j$ separadamente.
* **Resolução:** A IA explicou o funcionamento de `np.gradient` e mostrou a fórmula de diferenças finitas centradas $\frac{g(t; x + he_j) - g(t; x - he_j)}{2h}$ para validar cada coluna da Jacobiana.

### 3.2. Bug de Escopo Global em `passo_gn_svd` e `passo_lm_svd`
* **Problema Identificado:** Na primeira versão de `passo_gn_svd(A, r)` e `passo_lm_svd(A, r, mu)`, ambas as funções reutilizavam as variáveis globais `U, s, Vt` calculadas uma única vez em `x_true`, em vez de decompor a matriz `A` passada a cada iteração $x^{(k)}$.
* **Resolução:** Inclusão de `U, s, Vt = np.linalg.svd(A, full_matrices=False)` dentro de ambas as funções para garantir que cada passo utilize a Jacobiana local atualizada.

### 3.3. Bugs de Shape, Cópia e Condição de Parada no Loop
* **Problema Identificado:** No primeiro rascunho do loop comparativo, o resíduo foi escrito como `A - g(t, x_gauss)` (gerando `ValueError: shapes (60,4) (60,)`), o ramo LM chamava `x_0` em vez de `x_lm`, `x_0[:]` criava uma *view* em vez de `.copy()`, e o `break` conjunto interromperia o LM quando o Gauss–Newton sofresse *overflow*.
* **Resolução:** Diagnóstico dos quatro pontos para que o aluno separasse os laços de GN e LM usando `residuo(t, b, ...)`, evidenciando o *overflow* de GN na iteração 11 (`|p| = 9.23e+17`) e a convergência de LM para `phi = 1.7871e-03`.

### 3.4. Divisão de Figuras, Escala e Redação Final do Relatório
* **Gráficos e Polimento:** Criação das células de visualização (`fig1a_espectro.png`, `fig1b_filtro.png`, `fig2a_perda.png`, `fig2b_ajuste.png`), divisão da célula única em quatro células menores a pedido do aluno para facilitar a leitura, correção de `SyntaxWarning` em strings LaTeX (`r"..."`) e inclusão do comparativo de Tikhonov para $\mu \in \{10^{-8}, 10^{-2}, 10\}$ (`fig3_efeito_mu.png`) com ajuste de `ylim(1e-3, 1e4)` para que a explosão em $10^{100}$ ($\mu = 10^{-8}$) não achatasse as curvas de $\mu = 10^{-2}$ e $\mu = 10$.
* **Redação e Higiene de Repositório:** Aprimoramento de coesão, coerência e fluidez sobre os textos redigidos pelo aluno (Introdução, marcações intermediárias e Conclusão, adaptando a Conclusão escrita pelo aluno para parágrafos corridos conforme solicitado), criação do `.gitignore` e elaboração da documentação bilíngue (`README.md`, `README_PT.md`, `AI_REPORT.md`, `RELATORIO_IA.md`).

---

## 4. O que NÃO foi Feito pela IA

Para garantir a integridade da autoria acadêmica:

* **Zero uso de otimizadores caixa-preta:** Não foram usadas funções prontas como `scipy.optimize.least_squares`; toda decomposição SVD, filtro espectral e laço de otimização roda em álgebra linear explícita com `numpy`.
* **Nenhuma métrica fabricada:** Todos os números de condição, valores singulares, iterações e valores de perda citados no notebook e nos READMEs vêm diretamente das saídas executadas em Python.
* **Decisões de escopo conduzidas pelo aluno:** Todas as escolhas estruturais (tema, formato de notebook-relatório, foco em Tikhonov, divisão de células e estilo da conclusão) partiram do aluno.

---

## 5. Quadro Resumo de Atribuições

| Componente / Etapa | Papel do Aluno | Papel do Assistente de IA |
| :--- | :--- | :--- |
| **Tema e Escopo** | Propôs SVD + Newton a partir dos slides; escolheu foco em Tikhonov via `/grill-me`. | Mapeou os slides da disciplina, explicou SVD/$K(A)$/Tikhonov e ajudou a delimitar o escopo. |
| **Modelo e Funções Centrais** | Codificou `g`, `modelo`, `residuo`, `jacobiana`, dados sintéticos e passos SVD. | Diagnosticou uso indevido de `np.gradient`, escopo global de `U, s, Vt` e bugs no loop. |
| **Visualizações** | Definiu a estrutura das figuras (Fig. 1a/1b, 2a/2b) e pediu a divisão em células menores. | Escreveu o código Matplotlib, corrigiu `SyntaxWarning` e adicionou a varredura de $\mu$ (`fig3`). |
| **Relatório e Documentação** | Redigiu a Introdução, a Conclusão e os textos iniciais; pediu parágrafos corridos e conduziu o fluxo Git. | Melhorou coesão e coerência dos textos do aluno, organizou as 5 seções no `svd_newton.ipynb`, criou `.gitignore` e docs bilíngues. |

---

## 6. Reflexão Crítica e Aprendizados

O uso da IA em modo *pair programming* socrático consolidou três aprendizados principais:
1. **A análise espectral unifica o Cálculo Numérico:** Ver $K(A^T A) = K(A)^2$ e $p_{\text{LM}} = \sum \frac{\sigma_i}{\sigma_i^2 + \mu}(u_i^T r)v_i$ lado a lado conectou Autovalores, Métodos Iterativos e Otimização Não-Linear em uma única ideia coerente.
2. **Revisão de código evita erros numéricos silenciosos:** Detectar a captura global de `U, s, Vt` em `passo_gn_svd` e o uso incorreto de `np.gradient` evitou resultados enganosos antes mesmo da geração dos gráficos.
3. **Identificabilidade de parâmetros na prática:** Observar que `x_lm = [1.355, -0.949, 1.641, -1.219]` reproduz a curva verdadeira mesmo diferindo de `x_true = [2.0, -1.0, 1.0, -1.3]` tornou concreto o significado prático de um valor singular minúsculo ($\sigma_4 \approx 1{,}15 \times 10^{-3}$).
