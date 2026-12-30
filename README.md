# IA26_P02 — Projeto 02 de Inteligência Artificial (UPCA, 2026-27)

Aplicação de três abordagens de Machine Learning a um dataset de **crédito à habitação** (*Housing / Home credit*).

| Notebook | Conteúdo |
|---|---|
| `01_eda.ipynb` | Análise exploratória, metadados e objetivos de negócio |
| `02_classify.ipynb` | Classificação — **árvore de decisão implementada do zero** (5 hiperparâmetros, CV + grid search) |
| `03_clusters.ipynb` | Clustering — **K-Means implementado do zero** (k-means++, elbow, silhouette, Davies-Bouldin) |
| `04_assoc_rules.ipynb` | Regras de associação — **Apriori** (suporte, confiança, lift, leverage, conviction) |

**Dataset:** [Loan Prediction Problem Dataset (Kaggle)](https://www.kaggle.com/datasets/altruistdelhite04/loan-prediction-problem-dataset) — 614 pedidos de crédito da Dream Housing Finance, em `data/loan_housing.csv`.

## Grupo
| Estudante | Número |
|---|---|
| Octavio Rodrigues Schwab | a51239 |
| Kauã Deja da Silva | a51231 |

## Como executar
```bash
pip install -r requirements.txt
jupyter notebook
```
Abrir os notebooks pela ordem (01 → 04) e executar todas as células. Os algoritmos de ML usam apenas `numpy`/`pandas`.
# Projeto_02_IA26_P02
