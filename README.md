# NetInfluence – Influenceurs et communautés d'un réseau social

Projet 6 du module Écosystème Big Data 2 (Pr. Soukaina Gouraguine) – EMSI, IIR.

Équipe : Douaa Ahmito, Mohamed Nacer Jouraai, Yassir Ouahla, Ahmed.

## Objectif

Une plateforme numérique veut savoir quels utilisateurs sont influents dans son réseau et quels groupes d'utilisateurs sont fortement connectés. Pour cela, on applique deux algorithmes de graphes avec Spark et GraphFrames :

- **PageRank** pour classer les utilisateurs selon leur influence ;
- **Label Propagation** pour détecter les communautés.

On compare ensuite les deux résultats.

## Données

Jeu de données **LastFM Asia** (Rozemberczki et Sarkar, 2020), réseau social de la plateforme musicale Last.fm :

| Fichier | Contenu |
|---|---|
| `data/lastfm_edges.csv` | 27 806 relations d'abonnement mutuel (`id_1`, `id_2`) |
| `data/lastfm_target.csv` | pays de chacun des 7 624 utilisateurs (`id`, `target`, 18 pays codés de 0 à 17) |

Le pays n'est pas donné aux algorithmes : il sert seulement à vérifier si les communautés trouvées ont un sens.

## Contenu du dépôt

```
NetInfluence/
├── NetInfluence_LastFM.ipynb   notebook commenté, déjà exécuté
├── NetInfluence_LastFM.html    même notebook, lisible dans un navigateur sans rien installer
├── requirements.txt            bibliothèques Python
├── data/                       données LastFM Asia
├── figures/                    graphiques produits par le notebook
└── resultats/                  résultats en CSV
    ├── pagerank.csv                classement PageRank de tous les utilisateurs
    ├── communautes.csv             communauté et pays de chaque utilisateur
    └── comparaison_partitions.csv  comparaison des exécutions de Label Propagation
```

## Exécution

Environnement utilisé : conteneur Docker Jupyter avec Spark 3.5.3.

1. Démarrer Docker Desktop, puis, depuis le dossier du dépôt (PowerShell, sur une seule ligne) :
   ```
   docker run -it --rm -p 8889:8888 -v "${PWD}:/home/jovyan/work" quay.io/jupyter/pyspark-notebook:spark-3.5.3
   ```
2. Ouvrir l'adresse affichée dans le terminal en remplaçant `8888` par `8889`, puis le dossier `work`.
3. Dans une cellule du notebook :
   ```
   !pip install graphframes-py==0.9.3 networkx
   ```
4. Redémarrer le kernel, puis exécuter toutes les cellules. La première cellule doit afficher `Moteur utilisé : Spark + GraphFrames`.

Remarques :
- la version du jar GraphFrames (`graphframes-spark3_2.12:0.9.3`) doit correspondre à Spark 3.5 et Scala 2.12 ; avec Spark 4 (Scala 2.13), GraphFrames ne se charge pas ;
- si Spark n'est pas disponible, le notebook utilise NetworkX pour les mêmes calculs.

## Résultats principaux

- **PageRank** : l'utilisateur 4811 est le plus influent, avec 24,9 fois le score moyen pour seulement 113 relations. Le top 1 % des utilisateurs détient 8,9 % de l'influence.
- **Label Propagation** : modularité de 0,72 avec GraphFrames (20 itérations) et de 0,74 à 0,76 avec NetworkX, sans communauté géante. Les communautés correspondent surtout aux pays (NMI ≈ 0,58).
- **Comparaison** : chaque communauté a son influenceur ; les 10 plus influents sont répartis sur 7 communautés. L'utilisateur 4811 est un pont : 46 % de ses relations vont vers d'autres communautés.

## Références

- Brin, S. et Page, L. (1998). *The Anatomy of a Large-Scale Hypertextual Web Search Engine.*
- Raghavan, U. N., Albert, R. et Kumara, S. (2007). *Near linear time algorithm to detect community structures in large-scale networks.*
- Rozemberczki, B. et Sarkar, R. (2020). *Characteristic Functions on Graphs: Birds of a Feather, from Statistical Descriptors to Parametric Models.*
