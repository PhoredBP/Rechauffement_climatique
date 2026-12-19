# Journal de bord

## 2026-12-18 – Lecture des données

**Fait**
- Structure : un dictionnaire `clim_data` (fichier → nom court), un dictionnaire
  `dfs` (nom court → DataFrame), fonction `lire_csv(nom, **kwargs)`.
- Fonction `explorer(nom, df)` : info + describe.
- Repo GitHub créé, données brutes retirées du suivi.

**Problèmes rencontrés**
- Mauna Loa et carottes de glace : en-têtes de commentaires (`skiprows`),
  noms de colonnes sur 3 lignes → `header=None` + `names=[...]`.
- `lire_csv` ignorait les options : `**kwargs` manquait dans `read_csv`.
- `-99.99` = valeur manquante (Mauna Loa) → `na_values`.
- `global_temp` : ligne de titre avant l'en-tête → `skiprows=1`, `'***'` = manquant.
- Excel EM-DAT : `openpyxl` à installer, 2 feuilles, `sheet_name="EM-DAT Data"`.
- `info()` n'affiche pas les colonnes au-delà de 100 → `verbose=True`.

**Décisions**
- Les fichiers qui ont besoin d'options sont lus à part, hors de la boucle.
- Exploration une table à la fois (la boucle sur 7 tables est tronquée).

**À faire**
- Finir la lecture de `global_temp`, vérifier shape (~147, 19) et dtypes.
- Vérifier les nulls (`event_meteo_xtrm`, `production_energie`).
- Choisir les colonnes utiles de `co_gas_data` et `production_energie`.
- Séparer pays et agrégats (World, Europe...) via `iso_code`.
- Exclure ou traiter 2026 (année incomplète).