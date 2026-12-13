# Rapport comparatif — Kubeflow Pipelines vs Airflow (Lab 2)

**Binôme :** voir README · **Date :** 12/12/2026 · **Machine :** PC portable 8 cœurs, 7,8 Go de RAM,
Windows 10 + WSL2 Ubuntu 24.04 (6 Go alloués), cluster kind à 3 nœuds · **Dataset :** german-credit

## 1. Contexte

Le pipeline de credit scoring du Lab 1 (download → prepare → train → evaluate, piloté par
`dataset.yaml`) a été porté sur deux orchestrateurs, avec un gate de validation en plus :
ingest → validate → prepare → train → evaluate → register, soit **6 steps**. Dans les deux
cas, chaque step est un **pod** du cluster kind `mlops-lab`, lancé avec la **même image projet**
`localhost:5001/scoring-pipeline:1.0.0` (code `src/` + `dataset.yaml` + `params.yaml`, 1,09 Go)
qui exécute `python -m src.<étape>` via `pipelines/stage.py`. Le code métier n'est donc écrit
qu'une fois ; seule l'orchestration change. Les deux tracent dans le même MLflow (expérience
`scoring`, tag `launched_by=kfp` ou `airflow`) et enregistrent le modèle dans `scoring-model`.

## 2. Résultats quantitatifs

| Mesure | KFP | Airflow |
|---|---|---|
| Installation de zéro (min) | ≈ 30 (dont incidents DNS et init MySQL ; ≈ 10 sans incident) | 16 (dont ≈ 12 de téléchargement d'images) |
| Temps jusqu'au premier run réussi (min) | ≈ 15 (composants + image + test local + run) | 3,4 (DAG écrit, image réutilisée) |
| Durée d'un run complet (min) | 4,8 (287 s) | 2,7 (161 s) |
| Relance avec les mêmes paramètres (min) | 3,9 (232 s, ingest/validate/prepare en cache) | non mesurée : pas de cache, tout est rejoué (≈ 2,7) |
| Hot-reload : modifier un step et voir le résultat (min) | ≈ 1 si `components.py` (recompiler) ; ≈ 3 si `src/` (nouveau tag d'image) | ≈ 0,5 si le DAG (rescan) ; ≈ 3 si `src/` (nouveau tag d'image) |
| Lignes de code propres à l'orchestrateur | 284 (`components.py` 194 + `scoring_pipeline.py` 90) | 71 (`dags/scoring_dag.py`) |
| Mémoire consommée par l'outil (Go, `docker stats`) | ≈ 1,4 (14 pods KFP ; nœuds kind 4,0 au total) | ≈ 1,6 (7 conteneurs Compose) |

Les métriques du modèle sont identiques partout (ROC AUC 0,8094, seuil 0,318, coût 108) :
même code, même image, même split. Les durées KFP incluent la création de deux pods
*driver* par step, d'où un run plus long qu'Airflow sur un pipeline aussi court.

## 3. Analyse qualitative

### Developer experience

KFP demande plus de code (composants typés `Input`/`Output`, compilation en YAML, upload),
mais ce typage paie : les artefacts circulent sans code de transport, et `kfp.local` a permis
de tester tout le DAG en 2 minutes avant de toucher au cluster. Airflow s'écrit plus vite
(71 lignes, un opérateur générique) et un DAG est rechargé sans compilation, mais tout le
transport des fichiers repose sur notre `stage.py` et un préfixe S3 par run : c'est nous qui
écrivons ce que KFP fournit.

### Scaling

Dans les deux cas un step est un pod : les limites mémoire (`set_memory_limit` côté KFP,
`container_resources` du KubernetesPodOperator côté Airflow) et le parallélisme reposent sur
Kubernetes. KFP ajoute le **cache** par step (hash entrées + image + commande), utile dès que
les étapes data sont lourdes ; Airflow apporte un ordonnanceur (cron, backfill, capteurs)
bien plus mûr pour des traitements récurrents.

### Debugging

KFP montre le lineage complet en un clic : artefacts typés, métadonnées (md5 du dataset,
`mlflow_run_id`), matrice de confusion dans l'onglet Visualization. Airflow donne de bons
logs par task, mais l'historique d'un fichier se retrouve à la main dans S3. Les deux
outils ont posé des problèmes d'environnement réels sur ce poste (DNS du routeur, base MySQL
de KFP dont l'initialisation a été interrompue) : KFP a 14 composants qui peuvent casser,
Airflow 7.

## 4. Recommandation

Pour un **pipeline ML** (entraînement, évaluation, promotion) où l'on itère sur les
hyper-paramètres et où la traçabilité des artefacts compte, nous choisirions **KFP** : cache,
artefacts typés et lineage justifient sa complexité, à condition d'avoir un cluster avec
assez de RAM et une équipe à l'aise avec Kubernetes. Pour de l'**orchestration de données**
planifiée (ETL, rafraîchissement quotidien, dépendances vers d'autres systèmes), ou si
l'entreprise a déjà Airflow, nous garderions **Airflow** avec le KubernetesPodOperator et la
même image projet, qui rend le code portable entre les deux.

## 5. Limites de la comparaison

Une seule machine de 8 Go (6 Go pour WSL), là où le cours en demande 16 : KFP a dû être mis
en pause pendant les runs Airflow, et les durées incluent de la contention mémoire. Un seul
run Airflow a été mesuré (pas de relance), et le hot-reload est estimé, pas chronométré.
Nous n'avons testé ni KFP sur un vrai cluster managé (GKE, EKS), ni le mode multi-utilisateur,
ni le KubernetesExecutor ou le CeleryExecutor d'Airflow en charge, ni la planification
(cron, backfill). Le pipeline est petit (1 000 lignes) : les gains du cache et du
parallélisme seraient bien plus nets sur de vraies volumétries.
