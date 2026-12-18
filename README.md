# Atteindre près de 50 % de précision au Jeu de Go avec une IA miniature (~100k paramètres)

**Frédéric Delcroix** · *Executive Master IA & Sciences des Données — Université Paris Dauphine (Août 2026)*

[![Rapport Interactif HTML](https://img.shields.io/badge/Rapport%20Web-GitHub%20Pages-1D4ED8?logo=github&logoColor=white)](https://fredericdlx.github.io/Go/)
[![Rapport PDF](https://img.shields.io/badge/Rapport-PDF-DC2626)](https://github.com/FredericDlx/Go/blob/main/Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.pdf)
[![Notebook](https://img.shields.io/badge/Code-Jupyter%20Notebook-F37626?logo=jupyter&logoColor=white)](https://github.com/FredericDlx/Go/blob/main/Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.ipynb)

> **Lire le rapport illustré en ligne :** **[https://fredericdlx.github.io/Go/](https://fredericdlx.github.io/Go/)**

---

## Résumé des résultats

L'objectif est d'évaluer le plateau de Go (*Value Head*) et de prédire le meilleur coup (*Policy Head*) à partir de **31 plans spatiaux (19×19)** encodés via `golois`, sous une contrainte stricte d'**environ 100 000 paramètres actifs**.

| Modèle / Stratégie | Paramètres actifs | Époques | Validation Loss | Policy Accuracy | Gain vs Baseline |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **A. ResNet + GAP** *(Baseline)* | ~100k | 2 000 | 2.2389 | 41,33 % | — |
| **B. MobileNetV2** *(6 blocs)* | ~100k | 2 000 | 2.1418 | 43,21 % | +1,88 pt |
| **D. MixNet** *(3×3 / 5×5 / 7×7)* | ~100k | 2 000 | 1.9638 | 46,66 % | +5,33 pts |
| **C. SE + Swish** *(Meilleur de zéro)* | ~100k | 2 000 | 1.9665 | **47,21 %** | +5,88 pts |
| **Distillation — Élève SE + Swish** | ~100k | 10 000 | 1.8523 | **48,60 %** | +7,27 pts |
| **Élagage Progressif (Sparsité 66,6 %)** | **~100k** *(sur 300k)* | 10 000 | **1.81** | **49,0 %** | **+7,67 pts** |
| *Professeur SE + Swish (référence hors budget)* | *~300k* | *10 000* | *1.7554* | *51,01 %* | *+9,68 pts* |

## Contenu du dépôt

- [`index.html`](index.html) : Version web interactive et imprimable du rapport (publiée sur GitHub Pages).
- [`Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.ipynb`](Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.ipynb) : Notebook expérimental complet (entraînement, courbes et évaluations).
- [`Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.pdf`](Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.pdf) : Rapport PDF original.
