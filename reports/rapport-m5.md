# Rapport — Lab 5 : serving avec KServe

Binôme : Maher Mansour, Rayen Othmani · Dataset : german-credit (`name` de dataset.yaml) · Modèle : `scoring-model` v10 ·
Seuil de décision servi : 0,3182 (`decision_threshold` du champion MLflow)

Environnement : WSL2 Ubuntu 24.04 (au lieu de la VM du cours), cluster kind 3 nœuds, Intel
i5-1135G7, **5 Go de RAM pour tout WSL** (cluster + Locust sur la même machine), Kubeflow arrêté
pendant le lab pour libérer la mémoire.

## 1. Résumé

InferenceService `scoring-model` (namespace `scoring`) en mode **Knative serverless** : image
`localhost:5001/scoring-api` (FastAPI + ONNX Runtime du Lab 4), exposée par la passerelle
**Kourier** sur le NodePort 30080 (routage par en-tête `Host: scoring-model-predictor.scoring.example.com`).
Autoscaling **KPA** sur les requêtes/s (`scaleMetric: rps`, cible 200 req/s par pod,
`minReplicas: 0` → scale-to-zero, `maxReplicas: 5`, `scale-down-delay: 30s`). La v2.0.0 (endpoint
`/version`) a été déployée en canary à 10 %, puis promue : **2.0.0 est en production à la fin du
lab** (révision `scoring-model-predictor-00003`, 100 % du trafic). `make check-m5` : 13/14 avant ce
rapport.

## 2. Benchmark de latence

Sortie de `uv run python serving/locust_report.py` (requêtes `/predict` seulement) :

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---|---|---|---|---|---|
| run_100 | 39468 | 325.9 | 33 | 250 | 1200 | 0.00 |
| run_500 | 14554 | 81.5 | 960 | 11000 | 40000 | 0.01 |
| run_1000 | 6384 | 26.9 | 2300 | 146000 | 214000 | 0.03 |

(run_100 : 2 min, montée 20/s ; run_500 et run_1000 : 3 min, montée 50/s et 100/s.)

**Point de saturation** : dès 100 utilisateurs, le P99 décroche déjà (1,2 s pour un P50 de 33 ms).
Le débit maximal observé est **≈ 326 req/s** (run_100). Au-delà, le débit **s'effondre** au lieu de
plafonner (81 puis 27 req/s) et la latence explose (P99 40 s puis 214 s). Les erreurs restent
faibles (quelques 502 Bad Gateway) car Locust attend les réponses au lieu d'échouer.

Ce n'est pas le modèle qui sature (inférence ONNX < 0,2 ms, Lab 4) : c'est **la machine**. Locust
(500 à 1000 utilisateurs Python), la passerelle Kourier, l'activator Knative et les pods partagent
les mêmes 6 vCPU et 5 Go de RAM. Pendant run_500/run_1000, le CPU des pods de scoring tombe à
quelques millicores (tableau 3) : les requêtes restent bloquées en amont (Locust, Kourier,
activator), pas dans le modèle.

## 3. Scale-up observé

Mesures toutes les ~10-15 s pendant les runs (`kubectl get pods` + `kubectl top pods`,
`reports/m5/pods_timeline.txt`) :

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | 4 | ≈ 420 m (350-630 m) | ≈ 50 s (3 pods au départ → 4 à +50 s) |
| run_500 | 5 (= maxReplicas) | ≈ 300 m au pic, puis < 25 m | ≈ 65 s (0 → 1 à +10 s, 3 à +35 s, 5 à +65 s) |
| run_1000 | 3 | ≈ 400-700 m au pic, puis < 20 m | ≈ 45 s (1 → 3) ; redescend ensuite à 0-2 pods |

Lecture : le KPA monte bien jusqu'à `maxReplicas: 5` à 500 utilisateurs. Mais comme la machine sature,
les pods reçoivent de moins en moins de requêtes (le RPS mesuré par Knative baisse). Le KPA, qui
suit le RPS, **réduit** alors les pods pendant run_1000, jusqu'à 0 pod à un moment (17:06:26) avant
de remonter. Une métrique `rps` est trompeuse quand le goulot est en amont des pods.

Scale-to-zero (étape 5, sans trafic) : 0 pod atteint en **moins de 3 min** (boucle de 36 × 5 s du
script ; délai exact non chronométré) · démarrage à froid (`curl -w`) : **3,22 s** (HTTP 200),
contre 3,7 ms à chaud. Après le canary, `minReplicas: 1` (`serving/scoring-isvc-canary.yaml`) : un
pod reste chaud, il n'y a plus de scale-to-zero (vérifié : 1 pod toujours là 5 min après la dernière
requête).

## 4. Analyse canary

- Répartition observée sur 200 requêtes `/metadata` : **180 × 1.0.0 / 20 × 2.0.0**
  (`reports/m5/canary_split.txt`).
- Cohérent avec 90/10 : attendu 20 ± 4,2 (écart-type binomial √(200 × 0,1 × 0,9)) ; observé
  exactement 20, soit 10,0 %. Les URL dédiées confirment les deux révisions : `latest-…` répond
  `{"version":"2.0.0","model_version":"10"}`, `prev-…` répond `api_version 1.0.0`.
- Décision : **promotion** (`canaryTrafficPercent: 100`). La 2.0.0 ne change que l'API (endpoint
  `/version`, version de l'image exposée) avec le même modèle v10 et le même seuil. Elle répond en
  HTTP 200 sur `/health`, `/predict` et `/version` sans erreur pendant le canary. Après promotion,
  `/version` renvoie 2.0.0 sur l'URL principale. Rollback possible :
  `canaryTrafficPercent: 0` (la révision 00002 reste connue de Knative).

## 5. Points d'amélioration

- **Générer la charge depuis une autre machine** (ou limiter Locust à un nœud dédié) : mesure = le
  RPS doit plafonner (et non s'effondrer) entre run_500 et run_1000, avec un CPU par pod qui reste
  élevé pendant tout le run.
- **Autoscaler sur la concurrence** (`scaleMetric: concurrency`, cible ≈ 10) plutôt que sur le RPS :
  quand le débit chute à cause d'un goulot en amont, la concurrence reste élevée et le KPA ne
  réduit pas les pods. Mesure = nombre de pods pendant run_1000 (doit rester à 5) et P99.
- **`minScale: 1` en production** pour supprimer le démarrage à froid de 3,2 s sur la première
  requête. Mesure = `curl -w` après 10 min d'inactivité.
- Plusieurs workers uvicorn par pod (1 vCPU) : mesure = RPS par pod à run_100.

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Non réalisé : l'étape 8 (Triton et BentoML sur KServe) a été sautée. Elle n'est pas vérifiée par
`make check-m5` et ces images ne tiennent pas dans les 5 Go de RAM de ce poste en même temps que le
cluster.

## Limites

- Toutes les mesures viennent d'un seul portable qui fait tourner le cluster et le générateur de
  charge : les valeurs absolues de run_500 et run_1000 mesurent surtout la saturation de la machine.
- CPU par pod échantillonné toutes les ~10-15 s par `kubectl top` (fenêtre metrics-server) :
  valeurs approximatives, parfois vides juste après la création d'un pod.
