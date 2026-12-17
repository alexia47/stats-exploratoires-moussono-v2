<!--
MODE D'EMPLOI DU MODÈLE : supprimez ce bloc quand votre README est rempli.

1. Sur la page GitHub du modèle, cliquez sur « Use this template » puis « Create a new repository ».
   Nom : stats-exploratoires-nom1-nom2 (vos deux noms de famille ; un seul si vous êtes seul).
   Visibilité : Public. Une seule personne de l'équipe crée le dépôt.
2. En équipe : Settings > Collaborators > Add people, et invitez votre binôme. Chacun fait des commits.
3. Envoyez le lien du dépôt par le formulaire du cours, avec vos noms, votre jeu et vos questions.
4. Récupérez le dépôt sur votre ordinateur (git clone, GitHub Desktop, ou « Code > Download ZIP »),
   installez les bibliothèques (pip install -r requirements.txt) et ouvrez notebooks/analyse.ipynb.
   Sur Google Colab : ouvrez le notebook depuis GitHub, puis exécutez dans une première cellule
   !git clone <lien de votre dépôt> et %cd <nom du dépôt>/notebooks ; supprimez cette cellule à la fin.
5. Un commit à la fin de chaque partie. Remplissez ce README à la fin du jour 2.
   Les figures à montrer ici s'enregistrent dans figures/ avec sauver_figure(fig, "nom") dans le notebook.
-->

# Titre de votre projet: Analyse exploratoire des centrales électriques dans le monde

**Équipe :** Alexia MOUSSONO · Statistiques exploratoires · Décembre 2026

**Jeu de données :** centrales électriques mondiales(http://catalogue/centrales/FICHE.md) 

## Question

J’ai voulu comprendre comment les centrales électriques sont réparties dans le monde et quelles sont les principales sources d’énergie utilisées. Quelles centrales possèdent les puissances installées les plus élevées ? Existe-t-il une relation entre la puissance installée d’une centrale et sa production électrique annuelle ?.

## Jeu de données

Le jeu de données provient de la Global Power Plant Database, publiée par le World Resources Institute (WRI), sous licence CC BY 4.0. Chaque ligne représente une centrale électrique et, après préparation, nous avons conservé 34 936 lignes sur les 34 936 centrales du fichier préparé.

## Reproduire l'analyse

```bash
git clone https://github.com/alexia47/stats-exploratoires-moussono-v2.git
cd stats-exploratoires-moussono-v2
pip install -r requirements.txt
```
Ouvrir ensuite le notebook notebooks/Analyse_exploratoire_centrales_electriques.ipynb dans Google Colab ou Jupyter Notebook, puis exécuter toutes les cellules.
Dans Google Colab : sélectionner Exécution → Tout exécuter.


## Résultats clés

1. Production électrique : la puissance installée et la production électrique présentent une forte corrélation positive de 0,854.
2. Données manquantes : sur 34 936 centrales, 9 659 disposent d’une production renseignée, soit 27,65 % des données.
3. Centrales les plus puissantes : Three Gorges Dam, en Chine, arrive en tête avec une puissance installée de 22 500 MW.


![Matrice de corrélation](figures/matrice_correlation.png)

La matrice de corrélation montre une forte relation positive entre la puissance installée et la production électrique de 2019 (0,85). Cela signifie que les centrales ayant une puissance installée élevée produisent généralement davantage d’électricité.

On observe également une forte corrélation entre la production électrique de 2019 et la production estimée de 2017 (0,93).

En revanche, la latitude, la longitude et l’année de mise en service présentent des corrélations faibles avec la plupart des autres variables.

Cette analyse permet de constater que la puissance installée est un facteur important pour expliquer la production électrique des centrales.

## Limites

- Certaines centrales ne disposent pas de données de production électrique pour 2019.
- Les valeurs manquantes limitent certaines comparaisons entre les centrales.

## Répartition du travail

Projet réalisé individuellement par Alexia MOUSSONO. J'ai réalisé la préparation des données, l'analyse exploratoire, les visualisations et la rédaction du README.

## Usage de l'IA

ChatGPT a été utilisé pour aider à comprendre certaines étapes de l'analyse

## Sources

- Données : Global Power Plant Database, World Resources Institute (WRI), licence CC BY 4.0.
- Code : Python, Pandas, Matplotlib et Seaborn.
