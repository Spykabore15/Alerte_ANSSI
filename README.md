# ANSSI CVE Project

Projet Python pour analyser les avis et alertes ANSSI, extraire les CVE,
enrichir les données avec MITRE/FIRST EPSS, puis préparer les analyses,
visualisations, modèles ML et alertes personnalisées demandés dans le sujet.

## Structure

```text
anssi-cve-project/
  data.zip                           # données locales complètes du sujet
  data/                              # extraction optionnelle, non requise
  docs/                              # cahier des charges
  notebooks/                         # notebook fourni par l'équipe
  outputs/                           # CSV et résumés générés
  src/                               # pipelines reproductibles
```

## Installation

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```


## Générer le CSV consolidé

Depuis la racine du projet :

```powershell
python .\src\anssi_pipeline.py
```

Le pipeline lit `data.zip` à la racine du projet. Il accepte aussi
`data_archive/data.zip` si l'archive est rangée dans ce dossier.

Sorties attendues :


```text
outputs/anssi_cve_enriched.csv  # 125936 lignes, 37287 CVE uniques
outputs/build_summary.json      # résumé de génération
```

Le CSV complet pèse environ 362 Mo.

Le fichier de référence du projet est `outputs/anssi_cve_enriched.csv`. Il contient 125 936 lignes, 37 287 CVE uniques et 24 colonnes pour le CSV produit par notre pipeline.

Pour tester rapidement sur quelques bulletins :

```powershell
python .\src\anssi_pipeline.py --limit-per-type 3
```


## Notebook EDA

Les parties 1 et 2 demandées ont été réalisées dans :

```text
notebooks/ANSSI_CVE_Analyse_EDA.ipynb
outputs/figures/
outputs/eda_tables/
outputs/eda_summary.json
```

Si les graphiques ne s'affichent pas dans Jupyter, ouvrir le notebook puis utiliser
`Trust notebook` ou `Run All`. Les figures sont aussi intégrées comme sorties SVG dans
le fichier `.ipynb`.

## Livrable final consolidé

Le notebook final et son export HTML sont disponibles dans :

```text
notebooks/ANSSI_CVE_NOTEBOOK_FINAL.ipynb
outputs/ANSSI_CVE_NOTEBOOK_FINAL.html
```

Ce livrable regroupe le chargement du CSV, l'EDA, les visualisations, le Machine Learning,
la validation des modèles et les alertes personnalisées.

## Notebook ML

La partie Machine Learning est réalisée dans :

```text
notebooks/ANSSI_CVE_ML.ipynb
outputs/ml_figures/
outputs/ml_tables/
outputs/ml_summary.json
```

Elle contient un clustering non supervisé et un modèle supervisé avec validation.

Une version améliorée avec scikit-learn est aussi disponible :

```text
notebooks/ANSSI_CVE_ML_SKLEARN.ipynb
src/sklearn_ml_assets.py
```

Elle doit être exécutée avec le kernel Jupyter où `scikit-learn` est installé.

## Notebook Alertes

La génération d'alertes personnalisées et d'emails simulés est réalisée dans :

```text
notebooks/ANSSI_CVE_ALERTES.ipynb
config/alert_config.json
outputs/alert_tables/
outputs/alert_figures/
outputs/alert_emails/
outputs/alert_summary.json
```

L'envoi email réel est volontairement désactivé ; le sujet et le corps des emails sont
générés pour répondre au cahier des charges.
