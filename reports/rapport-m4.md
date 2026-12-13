# Rapport — Lab 4 : packaging du modèle

Binôme : Maher Mansour, Rayen Othmani · Dataset : german-credit (`name` de dataset.yaml) · Modèle : `scoring-model` v10
(alias `champion`, seuil 0,3182, ONNX opset 17)

Environnement : WSL2 Ubuntu 24.04 (au lieu de la VM du cours), Intel i5-1135G7, 6 vCPU,
5 Go de RAM pour WSL, Docker 29.1.3, Trivy 0.75.0.

## 1. Comparatif des tailles

| Image | Taille (`docker images`, décompressée) | CVE HIGH + CRITICAL (Trivy) |
|---|---|---|
| `scoring-api:naive` | 2,23 Go | 488 (HIGH 483, CRITICAL 5) |
| `scoring-api:optimized` | 535 Mo (125 Mo compressée dans le registry, mesurée par `make check-m4`) | 56 (HIGH 56, CRITICAL 0) |
| `scoring-api:bentoml` | 1,44 Go | 117 (HIGH 116, CRITICAL 1) |

L'image optimisée est poussée en `localhost:5001/scoring-api:1.0.0`, récupérable par
`docker pull`, et démarre dans le cluster kind (pod `scoring-smoke` : `Application startup complete`).

## 2. Comparatif des latences

Copie de `reports/benchmark.md` : 1000 appels par backend après 10 appels de chauffe, x86_64,
Python 3.12.15, en processus (sans HTTP).

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 4.170 | 5.693 | 12.342 |
| onnx_python | 0.085 | 0.141 | 0.170 |
| onnx_batch_100 | 0.350 | 0.452 | 0.571 |

Accélération ONNX vs scikit-learn (P50, une ligne) : ×49,3. Un lot de 100 lignes coûte 0,35 ms,
soit 3,5 µs par prédiction.

Charge HTTP sur le conteneur optimisé (Locust, 100 utilisateurs, montée de 10/s, 30 s,
`reports/locust_m4.txt`) : 22 064 requêtes `/predict`, **0 % d'erreur**, médiane 92 ms,
P95 160 ms, P99 200 ms, ≈ 730 requêtes/s. Le temps HTTP est dominé par le serveur (uvicorn,
validation pydantic, sérialisation JSON) et la saturation CPU, pas par l'inférence (< 0,2 ms).

## 3. Interprétation

- **Image optimisée plus petite (2,23 Go → 535 Mo)** : base `python:3.12-slim` au lieu de
  `python:3.12` (pas de compilateurs, en-têtes ni outils Debian complets) ; build multi-stage
  (dépendances installées dans un stage `builder`, seul `/deps` est copié dans le runtime) ;
  dépendances minimales du serving (`onnxruntime`, FastAPI, pydantic, numpy) au lieu de tout
  le projet (scikit-learn, MLflow, pandas…) ; `pip --no-cache-dir` ; `.dockerignore`.
  En bonus : utilisateur non-root, `HEALTHCHECK`, labels OCI (version, modèle).
- **ONNX plus rapide que scikit-learn** : le graphe ONNX est exécuté en C++ par ONNX Runtime,
  sans le coût Python du `Pipeline` scikit-learn (validation des entrées, `ColumnTransformer`,
  conversions pandas → numpy à chaque appel). Le préprocessing est fusionné dans le même graphe
  et le batch amortit le coût fixe par appel.
- **Trivy** : le nombre de CVE suit la quantité de paquets embarqués (469 paquets Debian dans
  l'image naïve contre 87 dans l'image slim). L'image optimisée n'a aucune CVE CRITICAL ; ses 56
  HIGH viennent de la base Debian 13 et de quelques paquets Python, pas de notre code.
  BentoML ajoute son propre runtime (1 CRITICAL, 117 au total).
- **ModelScan** : le modèle ONNX est sain (`No issues found`). Le pickle piégé de démonstration
  (`packaging/scan-demo`) est détecté (1 problème **CRITICAL** : appel système à la
  désérialisation). Le scan du modèle champion `.skops` produit des erreurs du scanner NumPy
  (`numpy.lib.format has no attribute '_check_version'`, incompatibilité ModelScan / NumPy 2) :
  il n'est donc pas concluant pour ce format.

## 4. Choix recommandé

`scoring-api:optimized` (FastAPI + ONNX Runtime) : la plus petite (4× moins que la naïve,
125 Mo à transférer), zéro CVE critique, non-root avec healthcheck, latence d'inférence
< 0,2 ms et 0 erreur sous 100 utilisateurs. Le modèle est figé dans l'image (aucun accès MLflow
au démarrage) et tracé par ses labels (version du modèle, sha256 ONNX dans `metadata.json`).
BentoML est plus rapide à écrire mais plus lourd (1,44 Go) et sert le modèle scikit-learn,
49× plus lent par prédiction.

## 5. Pistes d'amélioration

- Passer le runtime sur une base distroless (`gcr.io/distroless/python3`) ou `chainguard/python` :
  mesure = `docker images` (taille) et `trivy image --severity HIGH,CRITICAL` (objectif : moins de
  10 HIGH, 0 CRITICAL), avec le même test `/predict` et `make check-m4` vert.
- Lancer plusieurs workers uvicorn (ou gunicorn) : mesure = Locust à 100 utilisateurs, P99 et
  requêtes/s avant/après, sur la même machine.
- Bloquer le build en CI sur `trivy --exit-code 1 --severity CRITICAL` et sur ModelScan.

## Limites

- Mesures sur un portable partagé avec le cluster kind (WSL 5 Go) : valeurs absolues indicatives,
  seules les comparaisons relatives sont fiables.
- Le scan ModelScan du `.skops` champion n'aboutit pas (incompatibilité NumPy 2, voir §3).
