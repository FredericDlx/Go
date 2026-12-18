# Frédéric Delcroix

**Data Science • Machine Learning • Deep Learning & IA Appliquée**  
*Executive Master Intelligence Artificielle & Sciences des Données (2026)*

[![GitHub](https://img.shields.io/badge/GitHub-FredericDlx-18181B?logo=github&logoColor=white)](https://github.com/FredericDlx)
[![Démo YC 2026](https://img.shields.io/badge/Live%20Demo-YC%202026%20Predictor-FF6600)](https://fredericdlx.github.io/yc-2026-success-predictor/)
[![Projet Go](https://img.shields.io/badge/Deep%20Learning-IA%20Jeu%20de%20Go%20(100k)-2563EB)](https://github.com/FredericDlx/Go)

Je conçois des modèles de Machine Learning et de Deep Learning rigoureux, évalués dans des conditions réalistes — de la **modélisation prédictive tabulaire/NLP anti-fuite** jusqu'aux **réseaux de neurones frugaux et compressés** sous contrainte matérielle stricte.

---

## Projets en Data Science & IA

| Projet | Domaine | Résultat Clé | Accès Direct |
| :--- | :--- | :--- | :--- |
| **[YC 2026 Success Predictor & Explorer](https://github.com/FredericDlx/yc-2026-success-predictor)** | ML Tabulaire & NLP • Calibration • Anti-Leakage | **Lift Top 10 % = 1.96×** *(ROC-AUC 0.6234 Scale-up / 0.6676 Survie en backtest temporel)* | [Démo Live](https://fredericdlx.github.io/yc-2026-success-predictor/) · [Code](https://github.com/FredericDlx/yc-2026-success-predictor) |
| **[IA Miniature au Jeu de Go (~100k paramètres)](https://github.com/FredericDlx/Go)** | Deep Learning • CNN Frugaux • Distillation & Pruning | **49,0 % de précision** *(élagage progressif à 66,6 % de sparsité)* · **47,2 %** *from scratch* (`SE+Swish`) | [Rapport PDF](https://github.com/FredericDlx/Go/blob/main/Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.pdf) · [Notebook](https://github.com/FredericDlx/Go/blob/main/Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.ipynb) |

---

### 1. Prévoir la réussite des startups Y Combinator 2026 (ML Anti-Fuite)

> **Dépôt :** [FredericDlx/yc-2026-success-predictor](https://github.com/FredericDlx/yc-2026-success-predictor)  
> **Explorateur interactif (GitHub Pages) :** [fredericdlx.github.io/yc-2026-success-predictor](https://fredericdlx.github.io/yc-2026-success-predictor/)

- **Objectif :** Construire un pipeline de Machine Learning calibré capable d'estimer à horizon 5+ ans les probabilités de réussite des **855 startups Y Combinator de 2026** (*Winter, Spring, Summer, Fall 2026*) sans aucun biais d'anticipation (*data leakage*), et restituer les résultats dans une interface web autonome et explicable.
- **Données & Environnement :** Exploitation de l'API publique [`yc-oss/api`](https://yc-oss.github.io/api/) (**6 408 startups** sur 51 promotions, de 2005 à 2026). Entraînement calibré sur les **3 197 cohortes matures (2005–2021)** avec mise à jour hebdomadaire automatisée via GitHub Actions.
- **Méthodologie & Stack Technique :**
  - **Protocole strict anti-fuite** : exclusion des variables post-hoc (`team_size`, `isHiring`, `partners`, `Remote`, `multi_location`) et purge textuelle des mentions rétrospectives (`acquired`, `IPO`, `raised $`, `Series A–F`, `leading`, `millions`).
  - **Feature Engineering** : TF-IDF nettoyé (unigrammes/bigrammes) + `TruncatedSVD` (30 axes), 14 signaux métier normalisés et **Target Encoding Bayésien Out-Of-Fold (5-folds)**.
  - **Modélisation (`scikit-learn`)** : Ensemble calibré par *Platt Scaling* combinant **Logistic Regression L2 (45 %)**, **Random Forest (30 %)** et **HistGradientBoosting (25 %)** avec explicabilité locale par startup.
- **Modélisation & Résultats (Backtests Temporels *Out-Of-Time*) :**
  - **Scale-up / Licorne / IPO (`Train 2005–2021 → Test 2022–2023`, 1 125 startups)** : **ROC-AUC = 0.6234**, précision Top 10 % de **21,4 %** vs 10,9 % de base (**Lift 1.96×**).
  - **Réussite Majeure — Exit ou Growth (`2022–2023`)** : **ROC-AUC = 0.5852**, précision Top 10 % de **33,9 %** (**Lift 1.68×**).
  - **Survie à 5+ ans (`Train 2005–2019 → Test 2020–2021`)** : **ROC-AUC = 0.6676**, précision Top 10 % de **91,4 %** *(94,6 % sur 2022–2023)*.
- **Perspectives :** Intégrer des signaux ex-ante complémentaires (activité open-source GitHub via `yc-oss/open-source-companies`, dynamique sectorielle fine) et enrichir le suivi longitudinal des promotions 2026 au fil du temps.

---

### 2. Atteindre 50 % de précision au Jeu de Go avec une IA miniature

> **Résumé (PDF) :** [Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.pdf](https://github.com/FredericDlx/Go/blob/main/Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.pdf)  
> **Rapport complet (Notebook) :** [Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.ipynb](https://github.com/FredericDlx/Go/blob/main/Frederic_Delcroix_Rapport_Jeu_de_Go_Executive_Master_IA_Sciences_Des_donnees_2026.ipynb)

- **Objectif :** Concevoir un réseau de neurones capable d'évaluer le plateau de Go et de prédire le meilleur coup tout en respectant une contrainte matérielle stricte limitant la taille du modèle à environ **100 000 paramètres**.
- **Données & Environnement :** Utilisation de la librairie **`golois`** pour encoder l'état du goban sous la forme de **31 plans spatiaux (19×19)**, intégrant des caractéristiques expertes complexes (*historique des coups, décompte des libertés, ladders*) pour guider l'apprentissage.
- **Méthodologie & Stack Technique :**
  - Évaluation comparative d'architectures convolutives économes en paramètres (**ResNet**, **MobileNetV2**, **SE + Swish**, **MixNet**).
  - Application de stratégies de compression avancées via la **Distillation de connaissances (*Knowledge Distillation*)** et l'**Élagage (*Pruning*)**.
- **Modélisation & Résultats :**
  - Parmi les modèles de ~100k paramètres entraînés *de zéro*, l'architecture **SE + Swish** domine avec **47,2 % de précision**.
  - La meilleure performance globale (**49,0 % de précision**) est atteinte par l'**Élagage progressif** d'un modèle Professeur réduit à une **sparsité de 66,6 %**.
- **Perspectives :** Maximiser la technique de distillation en exploitant un modèle Professeur beaucoup plus large et puissant, et explorer de nouvelles méthodes d'élagage comme le **Movement Pruning** pour repousser le plafond de précision actuel.

---

## Stack Technique & Compétences

- **Machine Learning & Modélisation** : `Python`, `scikit-learn`, `NumPy`, `SciPy`, validation temporelle, calibration probabiliste, explicabilité locale/globale, gestion anti-fuite (*data leakage*).
- **Deep Learning & Optimisation** : architectures CNN frugales (`ResNet`, `MobileNetV2`, `SE + Swish`, `MixNet`), *Knowledge Distillation*, *Pruning* progressif & sparsité, représentations spatiales (`golois`).
- **Ingénierie & Restitution** : pipelines reproductibles, `DuckDB` / JSON APIs, `GitHub Actions`, déploiement statique `GitHub Pages`, interfaces web analytiques épurées.
