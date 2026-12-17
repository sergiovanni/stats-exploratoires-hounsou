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

1. **Les pistes sont plus longues avec des vols réguliers** : 2 301 m en médiane, contre 900 m sans (hors héliports). Le type d'aéroport explique une bonne partie de cet écart.
2. **L'altitude change selon le continent** : la médiane est de 629 m en Afrique, contre 84 m en Océanie. Cet écart n'a pas été testé statistiquement.
3. **Le revêtement dépend du continent** : le dur représente 84,2 % des pistes renseignées en Asie, contre 47,8 % en Amérique du Nord (V de Cramér = 0,31).

![Longueur de piste selon les vols réguliers](figures/piste_service_regulier.png)

_Hors héliports, les pistes des terrains avec vols réguliers sont nettement plus longues : les deux boîtes ne se chevauchent pas._

## Limites

- La base est collaborative : certains pays sont sans doute mieux renseignés, et il y a des erreurs de saisie.
- La longueur et le revêtement des pistes ne sont connus que pour environ un terrain sur deux.
- Un lien observé ne prouve pas une cause, et il manque des variables comme le trafic.

## Répartition du travail

J'ai réalisé le travail seul

## Usage de l'IA

J'ai utilisé Claude assistant IA pour m'aider à décortiquer l'énoncé et à poser les bases du dépôt.
Il a rédigé un premier jet de la partie 0 (origine des données, unité d'observation, questions de départ, dictionnaire des variables) et pour le choix du jeu, je l'ai fait moi-même.
Il m'a aussi proposé du code et des corrections (parties 1 à 6), ainsi que les textes d'interprétation. 
En ce qui concerne les codes de la partie 1, ils ont été corrigés au fur et à mesure.

## Sources

- Données : OurAirports. _ourairports-data_, extraction du 15/12/2026. https://github.com/davidmegginson/ourairports-data. Domaine public.
