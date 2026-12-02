# Stations Notebook

Le notebook additionne les vélos disponibles dans trois stations. Avec 3, 0 et 7 vélos, `sum(bikes_available)` affiche **10**. [Notebook source](main.ipynb)

En CI, nbQA lance Ruff sur le code des cellules. Papermill exécute ensuite le notebook dans un noyau Python. Une cellule en erreur bloque la CI. Ouvre l’artefact `notebook` dans GitHub Actions pour lire `executed.ipynb` avec ses résultats.

## Sortie Airflow

Les DAG tournent à **6 h 20 UTC**. Dans Docker Desktop, ouvre le volume de l’environnement puis **Data → executed.ipynb**.

| DAG | Volume Docker |
|---|---|
| `stations-notebook-dev` | `kraken-stations-notebook-dev-output` |
| `stations-notebook-prod` | `kraken-stations-notebook-output-prod` |
