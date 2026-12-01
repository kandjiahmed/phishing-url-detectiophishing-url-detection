# Détection d'URL de phishing par apprentissage supervisé

Projet du cours *Algorithmes en apprentissage artificiel*, Master 2 Recherche Opérationnelle et Optimisation (Université Paul Sabatier / ENAC), 2025-2026.

**Objectif :** classer automatiquement une URL comme **légitime** ou **frauduleuse (phishing)** à partir de ses caractéristiques (structure de l'URL, contenu de la page), et analyser de façon critique la fiabilité des résultats obtenus.

## Données

Jeu de données public **PhiUSIIL Phishing URL Dataset** (UCI Machine Learning Repository) : 235 795 URL décrites par 56 variables, dont 134 850 URL de phishing et 100 945 URL légitimes.

Le fichier n'est pas inclus dans le dépôt. Téléchargez-le depuis l'UCI Machine Learning Repository et placez-le dans `data/PhiUSIIL_Phishing_URL_Dataset.csv`.

## Démarche

1. **Exploration des données** : dimensions, types de variables, équilibre des classes, exemples d'URL.
2. **Feature engineering** : 3 nouvelles variables interprétables (nombre de sous-domaines, ratio longueur URL / domaine, proportion de chiffres dans le domaine).
3. **Analyse des corrélations** : repérage des variables quasi déterministes (`URLSimilarityIndex`, `HasSocialNet`, `HasCopyrightInfo`, `IsHTTPS`…).
4. **Pipeline scikit-learn** : encodage One-Hot du domaine de premier niveau (TLD), séparation entraînement / test.
5. **Modèles** : régression logistique (référence) et Random Forest, avec réglage des hyperparamètres par `GridSearchCV`.
6. **Analyse des erreurs** : matrices de confusion, avec une attention particulière aux faux négatifs (phishing non détecté).
7. **Interprétation** : importance des variables et mesure du niveau de bruit du jeu de données.

## Résultats

| Modèle | Accuracy | Précision | Rappel | F1 |
|---|---|---|---|---|
| Régression logistique | 0,9998 | 0,9997 | 1,0000 | 0,9999 |
| Random Forest (réglé) | 1,0000 | 1,0000 | 1,0000 | 1,0000 |

![Matrice de confusion – régression logistique](figures/confusion_matrix_logreg.png)

**Lecture critique :** ces scores quasi parfaits ne viennent pas d'un modèle exceptionnel. Plusieurs variables du jeu de données (`URLSimilarityIndex`, `HasSocialNet`, `HasCopyrightInfo`…) séparent presque totalement les deux classes. Le notebook quantifie ce phénomène avec un score de séparation par variable et discute les limites du jeu de données : sur des données réelles plus bruitées, les performances seraient nettement plus faibles.

## Lancer le projet

```bash
pip install -r requirements.txt
jupyter notebook phishing_url_detection.ipynb
```

## Technologies

Python · pandas · scikit-learn · matplotlib · seaborn

## Auteurs

Ahmed Kandji, Abbe Kokou Xolagna Gerome, Cyrille Akakpo de Zolou
