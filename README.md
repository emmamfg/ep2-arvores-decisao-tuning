# Exercício Prático 2 — Árvores de Decisão e Tuning de Hiperparâmetros

**Autor:** Emmanuel Magalhães Figueiredo  
**Instituição:** Universidade Federal de Minas Gerais (UFMG) — Ciência de Dados  

> **[Acesse o notebook completo renderizado em HTML (com código e gráficos)](https://SEU-USUARIO.github.io/ep2-arvores-decisao-tuning/)**

---

## Visão Geral

Este projeto está dividido em duas etapas principais:
1. **Implementação de Árvore de Decisão do Zero:** Construção de um classificador binário baseado no índice de impureza de Gini utilizando apenas `numpy`, `pandas` e `matplotlib`.
2. **Tuning de Hiperparâmetros:** Otimização de uma `DecisionTreeClassifier` (`scikit-learn`) com divisão estratificada 70/30 e validação cruzada estratificada *4-fold* implementadas manualmente, comparando Busca em Grade (*Grid Search*), Busca Aleatória (*Random Search*) e Otimização Bayesiana (`Optuna`/TPE).

---

## Parte 1 — Árvore de Decisão do Zero (`secao1.csv`)

* **Conjunto de dados:** 500 amostras, 2 atributos (`x1`, `x2`) e alvo binário (`y`).
* **Melhor Split Inicial (Critério de Gini):**
  * **Atributo escolhido:** `x1`
  * **Limiar ($t$):** `0.622826`
  * **Ganho de Informação (Gini):** `0.119508`
  * **Distribuição nos nós filhos:** Nó esquerdo ($x_1 < t$) com 248 amostras da Classe 0 e 59 da Classe 1; nó direito ($x_1 \ge t$) com 59 amostras da Classe 0 e 134 da Classe 1.
* **Fronteiras de Decisão:** Visualização das regiões de classificação para profundidades máximas $D \in \{1, 2, 3\}$.
* **Desempenho no Conjunto de Teste (30% estratificado, `profundidade_maxima=5`, `min_amostras_folha=5`):**
  * **Acurácia:** `98.67%` (92 verdadeiros negativos, 56 verdadeiros positivos, 2 falsos negativos e 0 falsos positivos).

---

## Parte 2 — Tuning de Hiperparâmetros (`dados_tuning.csv`)

* **Conjunto de dados:** 1.500 amostras e 5 atributos (`x1` a `x5`), com classes balanceadas (748 da Classe 0 e 752 da Classe 1).
* **Protocolo Experimental:** Divisão estratificada treino/teste 70/30 (1.050 treino / 450 teste) e validação cruzada estratificada *4-fold* (`seed=42`) sobre o espaço:
  * `D` $\in \{1, 2, 3, 4, 5, 6\}$
  * `nmin` $\in \{5, 10, 20, 30, 50\}$
  * `min_gain` $\in [0.0, 0.05]$
* **Busca em Grade (*Grid Search*):** 180 configurações avaliadas (720 treinamentos em `1.019 s`), alcançando acurácia média de validação cruzada de **`84.57%`** com `D=6`, `nmin=30` e `min_gain=0.0`.