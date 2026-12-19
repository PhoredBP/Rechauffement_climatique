# Le réchauffement climatique vu par un Data Analyst

Projet d'analyse de données : que disent les données publiques sur le
changement climatique ? Trois angles : température, CO₂, conséquences.

## Questions

1. **Pas de changement ?** Les températures augmentent-elles de façon anormale ?
2. **Pas nous ?** Le CO₂ atmosphérique et les émissions suivent-ils l'activité humaine ?
3. **Pas grave ?** Les événements extrêmes sont-ils plus fréquents ou plus coûteux ?
4. **Pas définitif ?** Où en est la transition énergétique ?

Objectif final : une régression pour projeter température et/ou CO₂,
comparée aux projections existantes (GIEC).

## Données

Les fichiers bruts ne sont pas dans le repo. Placer dans `data/raw/` :

| Fichier | Contenu | Source |
|---|---|---|
| `global_temp.csv` | Anomalies de température (réf. 1951-1980) | NASA GISTEMP v4 |
| `concentration_CO_month.csv` | CO₂ mensuel, Mauna Loa (ppm) | Scripps Institution of Oceanography |
| `merged_ice_core_yearly.csv` | CO₂ carottes de glace | Scripps |
| `spline_merged_ice_core_yearly.csv` | Idem, interpolé (spline) | Scripps |
| `COgasdata.csv` | Émissions par pays | Our World in Data |
| `production_energie.csv` | Mix énergétique par pays | Our World in Data |
| `event_meteo_extreme.xlsx` | Catastrophes naturelles | EM-DAT, CRED / UCLouvain (inscription requise) |

Date de téléchargement : _à compléter_

## Structure

    data/raw/        données d'origine, jamais modifiées
    notebooks/       analyses (numérotées)
    docs/            decisions.md, comprehension_metier.md, log.md

## Reproduire

    python -m venv rechauffement_climatique
    .\rechauffement_climatique\Scripts\Activate.ps1
    pip install -r requirements.txt

## Avancement

- [x] Lecture des 7 sources
- [ ] Exploration et nettoyage
- [ ] Analyses par question
- [ ] Régression et comparaison GIEC
- [ ] Rapport et présentation

## Limites connues

- EM-DAT n'enregistre que les événements qui passent certains critères
  d'inclusion : une hausse du nombre d'événements peut venir en partie
  d'un meilleur enregistrement.
- L'année 2026 est incomplète dans les données de température.