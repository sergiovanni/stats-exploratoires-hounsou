# Les aéroports du monde

**Équipe :** Sergio Hounsou · Statistiques exploratoires · décembre 2026

**Jeu de données :** Aéroports du monde (catalogue/aeroports/FICHE.md)

## Question

Comment les terrains d'aviation diffèrent-ils dans le monde ?

1. Les pistes sont-elles plus longues dans les terrains avec des vols réguliers ?
2. L'altitude diffère-t-elle selon le continent ?
3. Le revêtement des pistes dépend-il du continent ?

## Jeu de données

[OurAirports](https://github.com/davidmegginson/ourairports-data), base collaborative du domaine public. Une ligne représente un terrain d'aviation en activité ; les 72 750 lignes sont conservées après la préparation.

## Reproduire l'analyse

```bash
git clone https://github.com/sergiovanni/stats-exploratoires-hounsou.git
cd stats-exploratoires-hounsou
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : _Noyau → Redémarrer et tout exécuter_.

## Résultats clés

_3 résultats, chacun avec son chiffre. Une figure, suivie d'une phrase de lecture._

1.
2.
3.

![Titre de la figure](figures/nom_de_la_figure.png)

_Lecture de la figure._

## Limites

-
-

## Répartition du travail

J'ai réalisé le travail seul

## Usage de l'IA

J'ai utilisé Claude (assistant IA) pour m'aider à décortiquer l'énoncé et à poser les bases du dépôt.
Il a rédigé un premier jet de la partie 0 (origine des données, unité d'observation, questions de départ, dictionnaire des variables) et pour le chiox du JEU je l'ai fait moi même.
Il m'a aussi proposé du code et des corrections (parties 1 à 4), ainsi que les textes d'interprétation,
En ce qui concerne les codes de la partie 1, ils ont été corrigé au fur et à mesure.

## Sources

- Données : OurAirports. _ourairports-data_, extraction du 15/12/2026. https://github.com/davidmegginson/ourairports-data. Domaine public.
