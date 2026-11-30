# KNN Allocation Strategy

Gestion de portefeuille par apprentissage voisinage (k-NN) appliqué à l'allocation d'actifs financiers.

## Description

Ce projet implémente une stratégie d'allocation de portefeuille basée sur l'algorithme des k plus proches voisins (k-NN). L'approche consiste à :

1. **Modéliser l'état du marché** à chaque date à travers 34 caractéristiques (rendements, volatilités, ratios techniques et facteurs de style)
2. **Calculer les allocations optimales** historiques en utilisant la méthode de Markowitz (moyenne-variance) sur des fenêtres futures
3. **Prédire l'allocation optimale** pour la date courante en retrouvant les k situations historiques les plus similaires et en pondérant leurs allocations optimales

## Marchés étudiés

- **CAC 40** (10 actions françaises, 10 secteurs)
- **Chine** (10 actions cotées à Hong Kong, 10 secteurs)

Période d'étude : 2008-2025

## Utilisation

Le notebook `knn_allocation_strategy.ipynb` contient toute l'implémentation :

1. Chargement des prix (via yfinance, mis en cache dans `data/`)
2. Construction du vecteur d'état (30 caractéristiques par action + 4 facteurs macro)
3. Calcul des allocations cibles (Markowitz sur fenêtre future)
4. Algorithme k-NN avec 3 métriques (euclidienne, Manhattan, Mahalanobis)
5. Validation croisée pour le choix des hyperparamètres
6. Évaluation hors échantillon vs baselines (CRP 1/N, Markowitz glissant)
7. Étude d'ablation pour l'analyse des caractéristiques

## Résultats

Les résultats sont sauvegardés dans `results/` :

| Fichier | Description |
|---------|-------------|
| `grille_validation_*.csv` | Performance pour chaque combinaison k/métrique/H |
| `parametres_optimaux.csv` | Meilleurs paramètres retenus |
| `performances_test.csv` | Performance sur période de test |
| `ablation_*.csv` | Résultats de l'étude d'ablation |
| `courbes_capital_test.png` | Évolution du capital |
| `allocations_knn_test.png` | Évolution des allocations |
| `ablation_test.png` | Comparaison des variantes |

## Dépendances

- Python 3.8+
- numpy, pandas, matplotlib
- scipy, scikit-learn
- yfinance, openpyxl

## Licence

MIT
