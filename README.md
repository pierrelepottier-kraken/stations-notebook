# Vélos disponibles dans trois stations

Le notebook additionne les vélos disponibles dans trois stations fictives. Avec 3, 0 et 7 vélos, la cellule affiche **10**.

- Sur une PR, Kraken exécute le notebook avec Papermill et garde `executed.ipynb` dans l’artefact GitHub Actions `notebook`.
- Après un push sur `main`, Kraken publie l’image et le DAG. Airflow lance le notebook tous les jours à **06 h 20 UTC**.
- Le notebook exécuté par Airflow se trouve dans le volume Docker du job. Dans Docker Desktop, ouvre **Volumes**, puis `kraken-stations-notebook-output` → **Data** → `executed.ipynb`.
