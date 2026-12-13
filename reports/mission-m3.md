# Mission autonome — Lab 3 : un défaut que le contrat laissait passer

Binôme : Maher Mansour, Rayen Othmani · Dataset : credit-g · Suite : `scoring_contract`

## 1. Le problème

Un fournisseur exporte le montant du crédit **en milliers de DM** au lieu de DM (`1169` devient
`1.169`). Le fichier est réaliste (mêmes colonnes, mêmes types, aucune valeur manquante, aucune
valeur négative) mais faux d'un facteur 1000 : la suite Great Expectations l'acceptait, car les
bornes numériques du contrat ne vérifient que le signe et un maximum (`0 ≤ x ≤ max + étendue`).

## 2. La démarche

- Relecture de `build_expectations` : la règle « bornes larges » (point 3) attrape un signe
  inversé ou une unité *plus grande* (×1000 dépasse le maximum), mais pas une unité *plus
  petite* (÷1000 reste dans `[0, max + étendue]`).
- Fabrication du fichier fautif à partir de `data/raw/dataset.csv` (montant ÷ 1000) : moyenne
  3,27 au lieu de ≈ 3 271 ; `validate_data` répond `success: true`.
- Piste écartée : resserrer les bornes min/max (min observé de la référence). Trop fragile : un
  seul crédit plus petit que ceux de l'entraînement suffirait à bloquer un lot légitime.
- Piste écartée : une règle écrite pour la seule colonne du montant. Le contrat est généré
  depuis `dataset.yaml` et ne doit contenir aucun nom de colonne en dur.
- Solution retenue : une règle **générique d'ordre de grandeur** dans `build_expectations`
  (point « 3 bis »). Pour chaque colonne numérique de moyenne positive, la moyenne du lot doit
  rester entre la moitié et le double de la moyenne d'entraînement
  (`ExpectColumnMeanToBeBetween`). Un facteur ×2 laisse passer les variations naturelles et le
  drift simulé (×1,4 ; âge −8 ans), qui relèvent de `detect_drift`, mais bloque tout changement
  d'unité (÷10, ÷1000, ×100…). Suite régénérée : 67 → 74 expectations.

## 3. La preuve

Fichier fautif :

```bash
python - <<'PY'
import pandas as pd
df = pd.read_csv("data/raw/dataset.csv")
df["credit_amount"] = (df["credit_amount"] / 1000).round(3)
df.to_csv("/tmp/mission/dataset_unit_error.csv", index=False)
PY
```

**Avant** (suite d'origine, 67 expectations) :

```text
$ python -m src.validate_data                                   → success: true,  n_failed: 0, code 0
$ python -m src.validate_data /tmp/mission/dataset_unit_error.csv → success: true,  n_failed: 0, code 0   ← accepté à tort
```

**Changement** : point « 3 bis » ajouté dans `src/validate_data.py` (`build_expectations`), puis
`python -m src.validate_data --build-suite` (74 expectations, suite `gx/` régénérée depuis
`data/processed/train.csv`, jamais depuis les données à valider).

**Après** (74 expectations) :

```text
$ python -m src.validate_data /tmp/mission/dataset_unit_error.csv → success: false, n_failed: 1, code 1   ← refusé
$ python -m src.validate_data                                   → success: true,  n_failed: 0, code 0   (propre)
$ python -m src.validate_data /tmp/mission/test_drifted.csv       → success: true,  n_failed: 0, code 0   (drift simulé : reste du ressort de detect_drift)
$ python -m src.validate_data /tmp/mission/dataset_corrupted.csv  → success: false, n_failed: 4, code 1   (corruption toujours bloquée)
$ python -m pytest -q tests                                      → 17 passed
```

## 4. Les limites

- Contrôle **sur la moyenne** : une erreur d'unité sur une petite partie des lignes (quelques
  pourcents) déplace peu la moyenne et passe encore. Il faudrait un contrôle par ligne
  (quantiles, ou rapport à la médiane) pour ce cas.
- Facteur ×2 choisi à la main : une erreur d'unité de rapport < 2 (mois ↔ « 4 semaines »,
  DM ↔ euro ≈ ×0,51) n'est pas détectée.
- Colonnes à moyenne nulle ou négative : pas de règle (pas d'ordre de grandeur défini).
- Petits lots : la moyenne d'un lot de quelques lignes varie beaucoup ; risque de faux positif
  sur un lot de scoring minuscule.
- L'image du pipeline `scoring-pipeline:1.2.0` contient la suite **d'avant** : pour que le gate
  Kubeflow applique cette règle, il faut reconstruire et pousser un nouveau tag
  (ex. `1.2.1`), mettre à jour `PIPELINE_IMAGE` et recompiler les pipelines (non fait ici).
